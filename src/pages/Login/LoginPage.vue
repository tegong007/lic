<template>
  <div class="h-full w-full">
    <TheHeader />
    <div class="bgT mt-2vh h-full flex items-center justify-center font-[siyuan]">
      <img class="absolute bottom-0 z-1 h-80vh w-full" src="@/assets/image/ico_bottom.png" />
      <div class="z-2 mb-6.5vh flex justify-center">
        <div class="w-60vw rounded-lg py-2vh">
          <!-- 标题 -->
          <div class="mb-10vh text-center text-3.4vw text-white font-bold tracking-wider" @dblclick="handleDoubleClick">用户登录</div>

          <!-- 两种登录方式 -->
          <div class="mb-12vh flex justify-center gap-8vw">
            <!-- 指纹识别登录 -->
            <div class="relative flex flex-col cursor-pointer items-center transition-transform duration-300 hover:scale-105" @click="handleLogin('fingerprint')">
              <div class="h-22vh w-20vh flex items-center justify-center">
                <img class="h-22vh w-20vh object-contain" src="@/assets/image/login_left.png" alt="指纹识别" />
              </div>
              <span class="absolute bottom-4vh whitespace-nowrap text-1.8vw text-white">指纹识别登录</span>
            </div>

            <!-- 人脸识别登录 -->
            <div class="relative flex flex-col cursor-pointer items-center transition-transform duration-300 hover:scale-105" @click="handleLogin('face')">
              <div class="test h-22vh w-20vh flex items-center justify-center">
                <img class="h-22vh w-20vh object-contain" src="@/assets/image/login_right.png" alt="人脸识别" />
              </div>
              <span class="absolute bottom-4vh whitespace-nowrap text-1.8vw text-white">人脸识别登录</span>
            </div>
          </div>

          <!-- 底部按钮 -->
          <div class="flex justify-center gap-13vw">
            <a-button type="link" class="btn_search" @click="handleEnroll">录入登录信息</a-button>
            <a-button type="link" class="btn_search" @click="handleExit">退出系统</a-button>
          </div>
        </div>
      </div>
    </div>

    <TheConfirm
      v-if="modal.open"
      ref="faceConfirmRef"
      :open="modal.open"
      :title="modal.title"
      :desc="modal.desc"
      :data="modal.data"
      :handle-ok="modal.handleOk"
      :handle-cancel="
        () => {
          setModal(-1);
          stop();
        }
      "
    />
    <TheExit v-if="pwdShow" :open="pwdShow" title="请输入密码" :handle-ok="onPwdOk" :handle-cancel="() => (pwdShow = false)" />
  </div>
</template>

<script setup lang="ts">
import { App } from 'ant-design-vue';
import { loginModule } from '@/apis/loginApi';
import TheConfirm from '@/components/TheConfirm.vue';
import TheExit from '@/components/TheExit.vue';
import TheHeader from '@/components/TheHeader.vue';
import router from '@/router';
import useCustomTimer from '@/utils/useCustomTimer';

const { notification } = App.useApp();
const { start, stop } = useCustomTimer();
const faceConfirmRef = ref<InstanceType<typeof TheConfirm> | null>(null);
const modal: any = ref({ open: false, title: '', key: -1 });
const pwdShow = ref(false);

function handleDoubleClick() {
  // 处理双击事件的逻辑
  router.replace({
    path: '/home',
  });
}

// 弹窗控制
let faceTimeout: ReturnType<typeof setTimeout> | null = null;
let faceActive = false;

function clearFaceTimeout() {
  if (faceTimeout) {
    clearTimeout(faceTimeout);
    faceTimeout = null;
  }
}

function setModal(value: number) {
  if (value === -1) {
    faceActive = false;
    clearFaceTimeout();
    modal.value = { open: false, title: '', key: -1 };
  }
}

function handleLogin(type: string) {
  if (type === 'fingerprint') {
    modal.value = { open: true, title: '指纹识别', key: -1, desc: '请把手指放到采集器上' };
    startFingerprintLogin();
  } else {
    modal.value = { open: true, title: '人脸识别', desc: '请把人脸移动到框内', key: -1 };
    startFaceRecognition();
  }
}

// 指纹识别登录轮询
let scanFailed = false;

async function startFingerprintLogin() {
  scanFailed = false;

  start(async () => {
    try {
      const pressedData: any = await loginModule.checkPressed();
      if (pressedData.respData.isPressed === 1) {
        stop();
        const matchData: any = await loginModule.templateMatch();
        if (matchData.respData.isSame === 1) {
          modal.value = { open: true, title: '登录成功', key: -1, desc: '登录成功' };
          localStorage.setItem('account', matchData.respData.account);
        } else {
          setModal(-1);
          notification.error({ message: '指纹识别失败', description: '没有找到该指纹特征', placement: 'bottomRight', class: 'notificationE-custom-class' });
        }
      }
    } catch (error) {
      if (scanFailed) return;
      scanFailed = true;
      stop();
      modal.value = { open: false, title: '', key: -1 };
      notification.error({ message: '指纹识别失败', description: String(error), placement: 'bottomRight', class: 'notificationE-custom-class' });
    }
  }, 1);
}

// 人脸识别轮询（6130 定时轮询方案）：60 秒内失败只在识别框下方提示并继续轮询，超时则关弹窗报错
const FACE_TIMEOUT_MS = 60 * 1000;

async function startFaceRecognition() {
  faceActive = true;
  clearFaceTimeout();
  faceTimeout = setTimeout(() => {
    stop();
    setModal(-1);
    notification.error({ message: '人脸识别超时，请重试', placement: 'bottomRight', class: 'notificationE-custom-class' });
  }, FACE_TIMEOUT_MS);

  start(async () => {
    if (!faceActive) return;
    try {
      const faceImg = faceConfirmRef.value?.captureFaceImg() || '';
      const data: any = await loginModule.faceIdentifyResult(faceImg);
      if (!faceActive) return;
      if (data.respData) {
        const { isAlive, isSamePerson } = data.respData;
        if (isSamePerson === 1 && (isAlive === undefined || isAlive === 1)) {
          clearFaceTimeout();
          stop();
          setModal(-1);
          localStorage.setItem('account', data.respData.account || '');
          modal.value = { open: true, title: '登录成功', key: -1, desc: '登录成功' };
          return;
        }
        if (isAlive === -1) {
          modal.value.desc = '活体检测未通过，请正视摄像头';
        } else if (isSamePerson === -1) {
          modal.value.desc = '未找到该人脸特征，请重试';
        } else {
          modal.value.desc = '人员未注册';
        }
      } else {
        modal.value.desc = '正在获取人脸照片，请保持人脸在框内…';
      }
    } catch (error: any) {
      if (!faceActive) return;
      // 不弹通知、不停轮询：把失败原因直接写在识别框下方
      modal.value.desc = `人脸识别失败：${error?.message || String(error)}`;
    }
  }, 1);
}

function handleEnroll() {
  pwdShow.value = true;
}

function onPwdOk() {
  pwdShow.value = false;
  modal.value = { open: true, title: '身份证识别', key: -1, desc: '请把身份证放到阅读器上' };
  startIdCardRead();
}

// 读身份证轮询
let idCardFailed = false;

async function startIdCardRead() {
  idCardFailed = false;

  start(async () => {
    try {
      const data: any = await loginModule.idCardRead();
      if (data.respData.sName || data.respData.sIDNumber) {
        stop();
        setModal(-1);
        router.replace({
          path: '/register',
          query: {
            sName: data.respData.sName || '',
            sPhoto: data.respData.sPhoto || '',
            sIDNumber: data.respData.sIDNumber || '',
          },
        });
      }
    } catch (error) {
      if (idCardFailed) return;
      idCardFailed = true;
      stop();
      setModal(-1);
      notification.error({ message: '身份证识别失败', description: String(error), placement: 'bottomRight', class: 'notificationE-custom-class' });
    }
  }, 1);
}

function handleExit() {
  modal.value = {
    open: true,
    title: '退出系统',
    key: -1,
    handleOk: () => {
      setModal(-1);
      window.electron.send('quit-app');
    },
  };
}

onUnmounted(() => {
  clearFaceTimeout();
  stop();
});
</script>

<style>
.glow-on-hover {
  @apply transition-shadow duration-500 ease-in-out;
  @keyframes glow {
    0% {
      box-shadow: 0 0 0 0 rgba(255, 255, 255, 0.5);
    }
    50% {
      box-shadow: 0 0 20px 10px rgba(255, 255, 255, 0.5);
    }
    100% {
      box-shadow: 0 0 0 0 rgba(255, 255, 255, 0.5);
    }
  }
  animation: glow 1s ease-in-out infinite;
}
.bgT {
  background-image: url('@/assets/image/tmp_lr.png');
  background-size: contain;
  background-repeat: no-repeat;
}
</style>
