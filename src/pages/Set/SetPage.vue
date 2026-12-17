<template>
  <div class="set-page-root absolute top-10vh flex justify-start">
    <div class="flex justify-start">
      <!-- 左侧导航 -->
      <div class="ml-1vw w-20vw flex-shrink-0 text-1.5vw">
        <div class="bgNav animation" :class="actived === 1 ? 'actived' : ''" @click="switchTab(1)">
          <span>常规设置</span>
        </div>
        <div class="bgNav animation" :class="actived === 2 ? 'actived' : ''" @click="switchTab(2)">
          <span>喷墨设置</span>
        </div>
        <div class="bgNav animation" :class="actived === 3 ? 'actived' : ''" @click="switchTab(3)">
          <span>激光设置</span>
        </div>
        <div class="bgNav animation" :class="actived === 4 ? 'actived' : ''" @click="switchTab(4)">
          <span>工位内容设置</span>
        </div>
      </div>

      <!-- 右侧内容区 -->
      <div class="bgDefend ml-2vw h-71vh w-75vw overflow-auto">
        <!-- Tab 1: 常规设置 -->
        <div v-show="actived === 1">
          <SetGeneral ref="setGeneralRef" />
        </div>

        <!-- Tab 2: 喷墨设置 -->
        <div v-show="actived === 2">
          <SetInkjet ref="setInkjetRef" />
        </div>

        <!-- Tab 3: 激光设置 -->
        <div v-show="actived === 3">
          <SetLaser ref="setLaserRef" />
        </div>

        <!-- Tab 4: 工位内容设置 -->
        <div v-show="actived === 4">
          <SetStation ref="setStationRef" />
        </div>
      </div>
    </div>

    <!-- 底部按钮 -->
    <div class="fixed bottom-10vh left-3vw right-0vw flex justify-between py-2vh">
      <div>
        <a-button type="link" class="btn_normal mr-1vw w-12vw" @click="saveData">保存</a-button>
        <a-button type="link" class="btn_normal mr-1vw w-12vw" @click="getData">读取</a-button>
        <a-button type="link" class="btn_normal mr-1vw w-12vw" @click="exportConfig">导出</a-button>
        <a-button type="link" class="btn_normal w-12vw" @click="triggerImport">导入</a-button>
      </div>
      <div>
        <a-button type="link" class="btn_normal mr-1vw w-12vw" @click="setSuccessOpen(true)">密码设置</a-button>
        <a-button type="link" class="btn_normal w-12vw" @click="handleExit">退出系统</a-button>
      </div>
    </div>

    <!-- 导入配置用的隐藏文件选择器 -->
    <input ref="fileInputRef" type="file" accept=".json,application/json" class="hidden" @change="onImportFile" />

    <TheConfirm v-if="modal.open" :open="modal.open" :title="modal.title" :desc="modal.desc" :data="modal.data" :handle-ok="modal.handleOk" :handle-cancel="() => setModal(-1)" />
    <ThePass v-if="successOpen" :open="successOpen" :handle-ok="() => setSuccessOpen(false)" :handle-cancel="() => setSuccessOpen(false)" title="设置密码" />
  </div>
</template>

<script setup lang="ts">
import { App } from 'ant-design-vue';
import TheConfirm from '@/components/TheConfirm.vue';
import SetGeneral from '@/pages/Set/components/SetGeneral.vue';
import SetInkjet from '@/pages/Set/components/SetInkjet.vue';
import SetLaser from '@/pages/Set/components/SetLaser.vue';
import SetStation from '@/pages/Set/components/SetStation.vue';
import ThePass from '@/pages/Set/components/ThePass.vue';

const { notification } = App.useApp();

const modal: any = ref({ open: false, title: '', key: -1 });
const successOpen = ref<boolean>(false);
const actived = ref(1);
const fileInputRef = ref<HTMLInputElement | null>(null);

// 模块名，用于导出文件名与导入校验
const MODULE_NAMES: Record<number, string> = {
  1: '常规设置',
  2: '喷墨设置',
  3: '激光设置',
  4: '工位内容设置',
};

// 子组件引用
const setGeneralRef = ref<InstanceType<typeof SetGeneral>>();
const setInkjetRef = ref<InstanceType<typeof SetInkjet>>();
const setLaserRef = ref<InstanceType<typeof SetLaser>>();
const setStationRef = ref<InstanceType<typeof SetStation>>();

function getActiveComponent() {
  switch (actived.value) {
    case 1:
      return setGeneralRef.value;
    case 2:
      return setInkjetRef.value;
    case 3:
      return setLaserRef.value;
    case 4:
      return setStationRef.value;
    default:
      return undefined;
  }
}

function setModal(value: number) {
  if (value === -1) {
    modal.value = { open: false, title: '', key: -1 };
  }
}
function setSuccessOpen(value: boolean) {
  successOpen.value = value;
}

function handleExit() {
  modal.value = {
    open: true,
    title: '退出系统',
    key: -1,
    handleOk: () => {
      modal.value = { open: false, title: '', key: -1 };
      window.electron.send('quit-app');
    },
  };
}

function switchTab(tab: number) {
  if (tab !== actived.value) {
    // 关闭所有子组件的虚拟键盘
    setGeneralRef.value?.hideKeyboard?.();
    setInkjetRef.value?.hideKeyboard?.();
    setLaserRef.value?.hideKeyboard?.();
    setStationRef.value?.hideKeyboard?.();

    actived.value = tab;
    const comp = getActiveComponent();
    if (comp?.load) comp.load();
  }
}

function getData() {
  const comp = getActiveComponent();
  if (comp?.load) comp.load();
}

function saveData() {
  const comp = getActiveComponent();
  if (comp?.save) comp.save();
}

/** 导出当前模块配置为 JSON 文件（纯前端，不写设备） */
function exportConfig() {
  const comp = getActiveComponent() as any;
  if (!comp?.exportData) return;
  try {
    const data = comp.exportData();
    const payload = {
      module: MODULE_NAMES[actived.value],
      exportedAt: new Date().toISOString(),
      data,
    };
    const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    const date = new Date().toISOString().slice(0, 10);
    a.href = url;
    a.download = `${MODULE_NAMES[actived.value]}-${date}.json`;
    a.click();
    URL.revokeObjectURL(url);
    notification.success({ message: '导出成功', description: `已导出「${MODULE_NAMES[actived.value]}」配置`, class: 'notification-custom-class', placement: 'bottomRight' });
  } catch (error) {
    notification.error({ message: '导出失败', description: String(error), placement: 'bottomRight', class: 'notificationE-custom-class' });
  }
}

/** 触发隐藏文件选择器 */
function triggerImport() {
  fileInputRef.value?.click();
}

/** 读取 JSON 文件并填回当前模块表单（不写设备，需手动点保存） */
function onImportFile(event: Event) {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];
  // 清空 value，保证同一文件可重复选择
  input.value = '';
  if (!file) return;

  const comp = getActiveComponent() as any;
  if (!comp?.importData) return;

  const reader = new FileReader();
  reader.onload = () => {
    try {
      const parsed = JSON.parse(String(reader.result));
      // 兼容两种格式：本工具导出的 { module, data }，或直接的配置对象
      const payloadData = parsed && typeof parsed === 'object' && 'data' in parsed ? parsed.data : parsed;
      const matched = comp.importData(payloadData);
      if (matched > 0) {
        notification.success({
          message: '导入成功',
          description: `已填入「${MODULE_NAMES[actived.value]}」的 ${matched} 个字段，请确认后点「保存」写入设备`,
          class: 'notification-custom-class',
          placement: 'bottomRight',
        });
      } else {
        notification.warning({
          message: '未导入',
          description: '文件中的字段与当前模块不匹配，未做任何修改',
          placement: 'bottomRight',
          class: 'notificationE-custom-class',
        });
      }
    } catch (error) {
      notification.error({ message: '导入失败', description: `文件格式不正确：${String(error)}`, placement: 'bottomRight', class: 'notificationE-custom-class' });
    }
  };
  reader.onerror = () => {
    notification.error({ message: '导入失败', description: '读取文件失败', placement: 'bottomRight', class: 'notificationE-custom-class' });
  };
  reader.readAsText(file);
}
</script>

<style scoped lang="less">
.bgNav {
  background-image: url('@/assets/image/bg_navBtn.png');
  background-size: 100% 100%;
  background-repeat: no-repeat;
  cursor: pointer;
  width: 19.5vw;
  text-align: center;
  height: 10vh;
  line-height: 8vh;
  margin-bottom: 1vh;
  white-space: nowrap;
  &.actived {
    background-image: url('@/assets/image/bg_navBtn_hov.png');
  }
}
</style>

<style lang="less">
// 用唯一根类限定作用域，避免 .bgDefend 全局样式泄漏到「设备维护 / 质检设置」等其它页面
.set-page-root {
  .bgDefend {
    .bg_listItem {
      padding: 2vh 0;
      margin: 1vh 0;
      font-size: 1.4vw;
      // 隔行变色
      &:nth-of-type(odd) {
        background: linear-gradient(359deg, #ffffff13 1%, #008cff23 98%);
      }
      &:nth-of-type(even) {
        background: linear-gradient(91deg, #b9b9b933 0%, #b9b9b91f 34%, #b9b9b917 63%, #b9b9b900 99%);
      }
    }
    .bgDefend_item {
      margin-top: 2vh;
      margin-bottom: 3vh;
      .bgDefend_tit {
        font-size: 1.8vw;
        font-weight: bold;
        display: flex;
        align-items: center;
        justify-content: center;
        white-space: nowrap;
        &::before,
        &::after {
          content: '';
          flex: 1;
          height: 1px;
          min-width: 2vw;
        }
        &::before {
          background: linear-gradient(270deg, #ffffff 0%, #ffffff00 100%);
          margin-right: 1vw;
        }
        &::after {
          background: linear-gradient(90deg, #ffffff 0%, #ffffff00 100%);
          margin-left: 1vw;
        }
      }
      .bg_listItem {
        padding: 1vh 0;
        margin: 1vh 0;
        display: flex;
        font-size: 1.3vw;
        .bgDefend_itemIn {
          display: flex;
          align-items: center;
          margin-right: 2vw;
          .bgDefend_itemIn_tit {
            margin-left: 2vw;
            padding-right: 0.5vw;
            min-width: 7vw;
            white-space: nowrap;
          }
          &:first-of-type .bgDefend_itemIn_tit:first-of-type {
            position: relative;
            padding-left: 1.5vw;
            &::before {
              content: '';
              position: absolute;
              left: 0;
              top: 50%;
              transform: translateY(-50%);
              width: 6px;
              height: 1.2em;
              border-radius: 50px;
              background: #ffffff;
            }
          }
        }
        // 原 ::v-deep 写在全局块里不会被编译（死样式），改裸选择器；外层已用 .set-page-root 限定作用域
        .ant-form-item {
          margin-bottom: 0vh;
        }
        .ant-form-item-label {
          line-height: 3vh !important;
        }
        .ant-form-item-label label {
          color: #ffffff;
          font-size: 1.4vw;
        }
        .ant-input,
        .ant-select-selector {
          font-size: 1.1vw;
          background-color: transparent !important;
          color: #ffffff;
          border-width: 0px !important;
          background-color: #ffffff15 !important;
          height: 5vh !important;
          border-radius: 0;
          min-width: 15vw;
        }
        .ant-select-selector {
          min-width: 12vw !important;
        }
        .ant-select-selection-item {
          line-height: 5vh !important;
          font-size: 1.1vw;
          color: #ffffff !important;
        }
        .ant-input::placeholder,
        .ant-select-selection-placeholder {
          color: #989ca1;
        }
        .ant-select-arrow {
          right: 0.5vw !important;
        }
        .ant-switch-checked .ant-switch-inner {
          background: #3662ec;
        }
        .ant-switch-inner {
          background: #d8d8d8;
        }
        .keyInput {
          border-color: #3662ec;
        }
      }
      // 屏蔽默认小竖条，但不影响自定义小竖条（如 .inkjet-loc-tit）
      &.no-first-bar
        .bg_listItem
        .bgDefend_itemIn:first-of-type
        .bgDefend_itemIn_tit:first-of-type:not(.inkjet-loc-tit) {
        padding-left: 0;
        &::before {
          display: none;
        }
      }
    }
    &::-webkit-scrollbar {
      width: 4px;
      height: 4px;
    }
    &::-webkit-scrollbar-track {
      background: transparent;
    }
    &::-webkit-scrollbar-thumb {
      background: #3662ec;
      border-radius: 2px;
    }
  }
}
</style>

<style lang="less">
// 下拉菜单全局样式（teleported to body）
.ant-select-dropdown {
  .ant-select-item-option-content {
    font-size: 1.3vw;
  }
  .ant-select-item-option {
    min-height: unset !important;
    height: 3.5vh !important;
    padding: 0 12px !important;
    display: flex !important;
    align-items: center !important;
  }
}
</style>
