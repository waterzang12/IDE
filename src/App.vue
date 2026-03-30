<template>
  <a-config-provider :theme="{ token: { colorPrimary: '#3d69d9' } }">
    <div class="ide-container">
      <!-- 顶部菜单栏 -->
      <a-layout-header class="top-bar">
        <div class="top-bar-left">
          <div class="logo">
            <img src="/.figma/image/mncukdes-kacde68.svg" alt="logo" />
          </div>
          <a-menu mode="horizontal" theme="dark" class="top-menu">
            <a-menu-item key="file">文件</a-menu-item>
            <a-menu-item key="edit">编辑</a-menu-item>
            <a-menu-item key="select">选择</a-menu-item>
            <a-menu-item key="view">查看</a-menu-item>
            <a-menu-item key="goto">转到</a-menu-item>
            <a-menu-item key="run">运行</a-menu-item>
            <a-menu-item key="terminal">终端</a-menu-item>
            <a-menu-item key="help">帮助</a-menu-item>
          </a-menu>
        </div>
        <div class="top-bar-center">
          <span class="project-title">Project20260209-01WS (工作区)</span>
        </div>
        <div class="top-bar-right">
          <img src="/.figma/image/mncukdes-0bd0gv2.svg" alt="window options" class="window-options" />
        </div>
      </a-layout-header>

      <!-- 主内容区 -->
      <a-layout class="main-content">
        <!-- 左侧图标栏 -->
        <div class="icon-sidebar">
          <div class="icon-group top">
            <a-tooltip placement="right" title="文件夹">
              <div class="icon-item active">
                <img src="/.figma/image/mncukdes-2mejzuq.svg" alt="folder" />
              </div>
            </a-tooltip>
            <a-tooltip placement="right" title="搜索">
              <div class="icon-item">
                <img src="/.figma/image/mncukdes-xbb17uy.svg" alt="search" />
              </div>
            </a-tooltip>
            <a-tooltip placement="right" title="分类">
              <div class="icon-item">
                <img src="/.figma/image/mncukdes-hzylifq.svg" alt="category" />
              </div>
            </a-tooltip>
          </div>
          <div class="icon-group bottom">
            <a-tooltip placement="right" title="设置">
              <div class="icon-item">
                <img src="/.figma/image/mncukdes-g7awm5n.svg" alt="settings" />
              </div>
            </a-tooltip>
          </div>
        </div>

        <!-- 左侧文件树 -->
        <a-layout-sider width="240" class="file-sidebar" theme="light">
          <div class="sidebar-section">
            <div class="section-header">
              <span class="section-title">QSemOS-IDE StudiO</span>
              <a-dropdown>
                <a-button type="text" class="more-btn">
                  <MoreOutlined />
                </a-button>
                <template #overlay>
                  <a-menu>
                    <a-menu-item>新建文件</a-menu-item>
                    <a-menu-item>新建文件夹</a-menu-item>
                  </a-menu>
                </template>
              </a-dropdown>
            </div>
            <a-menu mode="inline" theme="dark" class="file-menu" :selectedKeys="selectedFile" @select="handleFileSelect" :openKeys="['cogs']">
              <a-sub-menu key="cogs">
                <template #title>
                  <span class="menu-text">cogs</span>
                </template>
                <a-menu-item key="bot.py">
                  <span class="menu-text">bot.py</span>
                </a-menu-item>
                <a-menu-item key=".env">
                  <span class="menu-text">.env</span>
                </a-menu-item>
              </a-sub-menu>
            </a-menu>
          </div>

          <div class="sidebar-section tools-section">
            <a-menu mode="inline" theme="dark" class="file-menu tools-menu" :selectedKeys="['模型转换']">
              <a-sub-menu key="模型工具" :expandIcon="null">
                <template #title>
                  <span class="menu-text">模型工具</span>
                </template>
                <a-menu-item key="模型转换" class="sub-menu-active">
                  <span class="menu-text">模型转换</span>
                </a-menu-item>
                <a-menu-item key="模型验证">
                  <span class="menu-text text-muted">模型验证</span>
                </a-menu-item>
                <a-menu-item key="一次性校验">
                  <span class="menu-text text-muted">一次性校验</span>
                </a-menu-item>
                <a-menu-item key="性能评估">
                  <span class="menu-text text-muted">性能评估</span>
                </a-menu-item>
              </a-sub-menu>
            </a-menu>
          </div>
        </a-layout-sider>

        <!-- 右侧工作区 -->
        <a-layout-content class="workspace">
          <!-- 标签栏 -->
          <div class="tabs-bar">
            <div class="tab-item inactive">
              <span>模型转换</span>
              <img src="/.figma/image/mncyjfcf-v9f8hye.svg" class="tab-close-icon" alt="close" />
            </div>
            <div class="tab-item tab-item-active">
              <span>模型工具</span>
            </div>
          </div>

          <!-- 设置面板 -->
          <a-card class="settings-panel" :bordered="false">
            <template #title>
              <div class="panel-header">
                <span class="panel-title">设置</span>
                <img src="/.figma/image/mncukdes-7s0clyv.svg" class="frame-icon" alt="frame" />
              </div>
            </template>

            <div class="panel-content">
              <!-- 第一行：模型路径、测试集路径、结果输出路径 -->
              <a-row :gutter="14" class="form-row">
                <a-col :span="8">
                  <a-form-item label="模型路径 *" class="form-item">
                    <a-input placeholder="请选择" class="form-input" v-model:value="modelPath" readonly>
                      <template #suffix>
                        <img src="/.figma/image/mncukdes-ysrojji.svg" class="input-icon" alt="folder" @click="openFilePicker('modelPath')" />
                      </template>
                    </a-input>
                  </a-form-item>
                </a-col>
                <a-col :span="8">
                  <a-form-item label="测试集路径 *" class="form-item">
                    <a-input placeholder="请选择" class="form-input" v-model:value="testSetPath" readonly>
                      <template #suffix>
                        <img src="/.figma/image/mncukdes-ysrojji.svg" class="input-icon" alt="folder" @click="openFilePicker('testSetPath')" />
                      </template>
                    </a-input>
                  </a-form-item>
                </a-col>
                <a-col :span="8">
                  <a-form-item label="结果输出路径 *" class="form-item">
                    <a-input placeholder="请选择" class="form-input" v-model:value="outputPath" readonly>
                      <template #suffix>
                        <img src="/.figma/image/mncukdes-ysrojji.svg" class="input-icon" alt="folder" @click="openFilePicker('outputPath')" />
                      </template>
                    </a-input>
                  </a-form-item>
                </a-col>
              </a-row>
              
              <!-- 隐藏的文件输入框 -->
              <input type="file" ref="fileInput" style="display: none" @change="handleFileSelected" />

              <!-- 第二行：目标板卡、目标测试IP、设备密码 -->
              <!-- 第二行：目标板卡、目标测试IP、设备密码 -->
              <a-row :gutter="14" class="form-row">
                <a-col :span="8">
                  <a-form-item label="目标板卡 *" class="form-item">
                    <a-select placeholder="请选择" class="form-select">
                      <template #suffixIcon>
                        <img src="/.figma/image/mncukdes-hkewydd.svg" class="select-icon" alt="dropdown" />
                      </template>
                      <a-select-option value="option1">选项1</a-select-option>
                      <a-select-option value="option2">选项2</a-select-option>
                    </a-select>
                  </a-form-item>
                </a-col>
                <a-col :span="8">
                  <a-form-item label="目标测试IP *" class="form-item">
                    <a-input placeholder="请输入" class="form-input" allow-clear />
                  </a-form-item>
                </a-col>
                <a-col :span="8">
                  <a-form-item label="设备密码 *" class="form-item">
                    <a-input-password placeholder="请输入" class="form-input" allow-clear />
                  </a-form-item>
                </a-col>
              </a-row>

              <!-- 第三行：推理模式 -->
              <a-row :gutter="14" class="form-row">
                <a-col :span="8">
                  <a-form-item label="推理模式 *" class="form-item">
                    <a-select placeholder="请选择" class="form-select">
                      <template #suffixIcon>
                        <img src="/.figma/image/mncukdes-hkewydd.svg" class="select-icon" alt="dropdown" />
                      </template>
                      <a-select-option value="option1">选项1</a-select-option>
                      <a-select-option value="option2">选项2</a-select-option>
                    </a-select>
                  </a-form-item>
                </a-col>
              </a-row>

              <!-- 按钮组 -->
              <div class="form-actions">
                <button class="btn-cancel" type="button">取消</button>
                <button class="btn-primary" type="button">完成</button>
              </div>
            </div>
          </a-card>

          <!-- 终端区域 -->
          <a-card class="terminal-panel" :bordered="false">
            <template #title>
              <div class="terminal-header">
                <a-tabs v-model:activeKey="activeTab" class="terminal-tabs">
                  <a-tab-pane key="terminal" tab="Terminal" />
                  <a-tab-pane key="output" tab="Output" />
                </a-tabs>
                <CloseOutlined class="close-icon" />
              </div>
            </template>
            <div class="terminal-content">
              <pre>Microsoft Windows [Version 10.0.19044.2728]    
(c) Microsoft Corporation. All rights reserved.

C:\Users\koll&gt;</pre>
            </div>
          </a-card>
        </a-layout-content>
      </a-layout>
    </div>
  </a-config-provider>
</template>

<script>
import { ref } from 'vue'
import { MoreOutlined, CloseOutlined } from '@ant-design/icons-vue'

export default {
  name: 'App',
  components: {
    MoreOutlined,
    CloseOutlined
  },
  setup() {
    const activeTab = ref('terminal')
    const modelPath = ref('')
    const testSetPath = ref('')
    const outputPath = ref('')
    const fileInput = ref(null)
    const currentPicker = ref('')
    const selectedFile = ref(['bot.py'])

    const openFilePicker = (type) => {
      currentPicker.value = type
      fileInput.value?.click()
    }

    const handleFileSelected = (event) => {
      const file = event.target.files[0]
      if (file) {
        const path = file.path || file.name
        switch (currentPicker.value) {
          case 'modelPath':
            modelPath.value = path
            break
          case 'testSetPath':
            testSetPath.value = path
            break
          case 'outputPath':
            outputPath.value = path
            break
        }
      }
      // 清空 input 以便下次选择同一文件
      event.target.value = ''
    }

    const handleFileSelect = ({ key }) => {
      selectedFile.value = [key]
    }

    return {
      activeTab,
      modelPath,
      testSetPath,
      outputPath,
      fileInput,
      currentPicker,
      selectedFile,
      openFilePicker,
      handleFileSelected,
      handleFileSelect
    }
  }
}
</script>

<style>
/* 基础样式 - 全部使用 Inter 字体 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'PingFang SC', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: #181718;
  color: #c4cbda;
}

/* IDE 容器 */
.ide-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: #181718;
  overflow: hidden;
}

/* 顶部菜单栏 */
.top-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 48px !important;
  background: #181718 !important;
  border-bottom: 2px solid #3c3c4a;
  padding: 0 14px;
  line-height: 48px !important;
}

.top-bar-left {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo {
  display: flex;
  align-items: center;
  padding: 3px 2px 2px;
}

.logo img {
  width: 21px;
  height: 19px;
}

.top-menu {
  background: transparent !important;
  border-bottom: none !important;
  line-height: 48px !important;
}

.top-menu .ant-menu-item {
  color: #c4cbda !important;
  font-family: 'PingFang SC', sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 0 12px !important;
  margin: 0 !important;
}

.top-menu .ant-menu-item-selected {
  background: transparent !important;
}

.top-bar-center {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
}

.project-title {
  font-family: 'PingFang SC', sans-serif;
  font-size: 16px;
  font-weight: 500;
  color: #c4cbda;
}

.window-options {
  width: 163px;
  height: 12px;
}

/* 主内容区 */
.main-content {
  display: flex;
  flex: 1;
  background: #181718 !important;
  overflow: hidden;
}

/* 左侧图标栏 */
.icon-sidebar {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  width: 64px;
  background: #181718;
  border-right: 2px solid #3c3c4a;
  padding: 18px 0;
  flex-shrink: 0;
}

.icon-group {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.icon-item {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  cursor: pointer;
  position: relative;
}

.icon-item.active::before {
  content: '';
  position: absolute;
  left: -18px;
  top: 50%;
  transform: translateY(-50%);
  width: 2px;
  height: 16px;
  background: #c4cbda;
  border-radius: 3px;
}

.icon-item img {
  width: 28px;
  height: 28px;
}

/* 左侧文件树 */
.file-sidebar {
  background: #181718 !important;
  border-right: 2px solid #3c3c4a !important;
  padding: 14px 0 !important;
  min-height: 100% !important;
}

.file-sidebar .ant-layout-sider-children {
  background: #181718 !important;
  min-height: 100% !important;
}

/* 确保侧边栏内容填满 */
.file-sidebar .ant-layout-sider-children > div {
  min-height: 100% !important;
}

.sidebar-section {
  margin-bottom: 20px;
}

.tools-section {
  border-top: 1px solid #3c3c4a;
  padding-top: 9px;
  margin-bottom: 0;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 12px 8px;
}

.section-title {
  font-family: 'PingFang SC', sans-serif;
  font-size: 16px;
  font-weight: 700;
  color: #59ffd0;
}

.more-btn {
  color: #9099ac !important;
  padding: 0 4px !important;
  height: 24px !important;
}

/* 文件菜单样式 */
.file-menu {
  background: #181718 !important;
  border-right: none !important;
}

/* 展开箭头放在左边，上下居中 */
.file-menu .ant-menu-submenu-arrow {
  position: absolute !important;
  left: 16px !important;
  right: auto !important;
  width: 20px !important;
  height: 20px !important;
  font-size: 20px !important;
  top: 50% !important;
  transform: translateY(-50%) !important;
  margin: 0 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
}

/* 父菜单标题 */
.file-menu .ant-menu-submenu-title {
  padding-left: 44px !important;
  padding-right: 16px !important;
  font-family: 'PingFang SC', sans-serif;
  color: #9099ac !important;
  font-size: 16px;
  font-weight: 400;
  display: flex !important;
  align-items: center !important;
  height: 32px !important;
  line-height: 1 !important;
}

/* 菜单项通用样式 */
.file-menu .ant-menu-item {
  font-family: 'PingFang SC', sans-serif;
  color: #9099ac !important;
  font-size: 16px;
  font-weight: 400;
  margin: 0 10px !important;
  padding: 0 16px 0 44px !important;
  border-radius: 0;
  height: 32px !important;
  line-height: 32px !important;
  background: transparent !important;
  position: relative;
  width: calc(100% - 20px) !important;
}

.file-menu .ant-menu-item:hover,
.file-menu .ant-menu-submenu-title:hover {
  background: transparent !important;
  color: #9099ac !important;
}

/* 选中项样式 */
.file-menu .ant-menu-item-selected {
  background: #20273A !important;
  color: #FBFCFF !important;
}

.file-menu .ant-menu-item-selected::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  width: 3px;
  height: 100%;
  background: #59FFD0;
  border-radius: 0 2px 2px 0;
}

/* 子菜单ul背景色 */
.file-menu .ant-menu-sub {
  background: #181718 !important;
}

/* 子菜单项 */
.file-menu .ant-menu-submenu .ant-menu-item {
  padding-left: 44px !important;
  margin: 0 10px !important;
  height: 32px !important;
  line-height: 32px !important;
  background: #181718 !important;
  width: calc(100% - 20px) !important;
  border-radius: 4px;
}

.file-menu .ant-menu-submenu .ant-menu-item:hover,
.file-menu .ant-menu-submenu .ant-menu-item:active,
.file-menu .ant-menu-submenu .ant-menu-item:focus {
  background: #181718 !important;
  color: #9099ac !important;
}

.file-menu .ant-menu-submenu .ant-menu-item-selected {
  background: #222D48 !important;
  color: #FBFCFF !important;
}

.file-menu .ant-menu-submenu .ant-menu-item-selected:hover,
.file-menu .ant-menu-submenu .ant-menu-item-selected:active,
.file-menu .ant-menu-submenu .ant-menu-item-selected:focus {
  background: #222D48 !important;
  color: #FBFCFF !important;
}

.file-menu .ant-menu-submenu .ant-menu-item-selected::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  width: 2px;
  height: 100%;
  background: #59FFD0;
  border-radius: 0;
}

.file-menu .sub-menu-active {
  background: #222D48 !important;
  color: #FBFCFF !important;
}

/* 模型工具菜单特殊样式 */
.tools-menu .ant-menu-submenu .ant-menu-item {
  background: #181718 !important;
}

.tools-menu .ant-menu-submenu .ant-menu-item:hover {
  background: #181718 !important;
}

.tools-menu .ant-menu-submenu-selected > .ant-menu-submenu-title {
  background: transparent !important;
  color: #9099ac !important;
}

.tools-menu .ant-menu-submenu-selected > .ant-menu-submenu-title::before {
  display: none;
}

.menu-text {
  font-family: 'PingFang SC', sans-serif;
}

.text-muted {
  color: #9099ac !important;
  font-family: 'PingFang SC', sans-serif;
}

/* 右侧工作区 */
.workspace {
  display: flex;
  flex-direction: column;
  background: #181718 !important;
  min-width: 640px;
  overflow: hidden;
  padding: 0;
}

/* 标签栏 */
.tabs-bar {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 20px 12px;
  flex-shrink: 0;
}

.tab-item {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  padding: 0 14px !important;
  border-radius: 8px;
  background: #202228 !important;
  border: none !important;
  color: #667087 !important;
  font-family: 'PingFang SC', sans-serif;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  height: 40px !important;
  min-width: auto !important;
  width: fit-content !important;
}

.tab-item.inactive {
  background: #202228 !important;
  color: #BDC3D1 !important;
  opacity: 1 !important;
  min-width: auto !important;
  width: fit-content !important;
}

.tab-item-active {
  min-width: auto !important;
  width: fit-content !important;
}

.tab-close-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
  cursor: pointer;
}

.tab-close-icon:hover {
  opacity: 0.8;
}

/* 设置面板 */
.settings-panel {
  margin: 0 auto 16px;
  border-radius: 6px;
  background: #1e202b !important;
  flex: 0 0 auto;
  width: 80%;
  max-width: 900px;
}

.settings-panel .ant-card-head {
  background: #1e202b !important;
  border-bottom: 1px solid #2a2f3c !important;
  padding: 0 !important;
  min-height: auto !important;
}

.settings-panel .ant-card-body {
  background: #1e202b !important;
  padding: 0 20px 20px !important;
}

.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: calc(100% - 40px);
  margin: 0 20px;
  padding: 15px 0 15px 0;
  border-bottom: 1px solid #2A2F3C;
}

.panel-title {
  font-family: 'PingFang SC', sans-serif;
  font-size: 16px;
  font-weight: bold;
  color: #ced8f3;
  line-height: 20px;
}

.frame-icon {
  width: 16px;
  height: 16px;
}

.panel-content {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding-top: 20px;
}

/* 表单样式 */
.form-row {
  margin: 0 !important;
}

.form-item {
  margin-bottom: 0 !important;
}

.form-item .ant-form-item-row {
  flex-direction: column !important;
}

.form-item .ant-form-item-label {
  padding-bottom: 10px !important;
}

.form-item .ant-form-item-control {
  width: 100% !important;
}

.form-item .ant-form-item-label {
  text-align: left !important;
}

.form-item .ant-form-item-label > label {
  font-family: 'PingFang SC', sans-serif;
  font-size: 14px;
  color: #DDE7FF !important;
  line-height: 20px;
}

.form-item .ant-form-item-label > label::after {
  display: none !important;
}

.form-input {
  background: #191a22 !important;
  border: none !important;
  border-radius: 4px !important;
  color: #374975 !important;
  font-family: 'PingFang SC', sans-serif;
  font-size: 14px;
  height: 38px !important;
  display: flex !important;
  align-items: center !important;
}

.form-input::placeholder {
  color: #374975 !important;
}

.form-input .ant-input::placeholder {
  color: #374975 !important;
}

.form-input .ant-input {
  background: transparent !important;
  color: #7084B4 !important;
  font-family: 'PingFang SC', sans-serif;
}

.form-input .ant-input-clear-icon {
  color: #303D5D !important;
  margin: 0 5px !important;
}

.form-input .ant-input-clear-icon:hover {
  color: #4a5a7d !important;
}

.form-select {
  width: 100%;
}

.form-select .ant-select-selector {
  background: #191a22 !important;
  border: none !important;
  border-radius: 4px !important;
  color: #374975 !important;
  font-family: 'PingFang SC', sans-serif;
  font-size: 14px;
  height: 38px !important;
  display: flex !important;
  align-items: center !important;
}

.form-select .ant-select-selection-placeholder {
  color: #374975 !important;
  font-family: 'PingFang SC', sans-serif;
}

.form-select .ant-select-arrow {
  color: #8AADFF !important;
}

/* 下拉选项列表样式 - 使用全局选择器 */
.ant-select-dropdown {
  background: #20223A !important;
}

.ant-select-dropdown .ant-select-item {
  color: #8AADFF !important;
  background: transparent !important;
}

.ant-select-dropdown .ant-select-item:hover {
  background: #232743 !important;
}

.ant-select-dropdown .ant-select-item-option-selected {
  background: #262A48 !important;
  color: #8AADFF !important;
}

.select-icon {
  width: 18px;
  height: 18px;
}

.input-icon {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.input-icon:hover {
  opacity: 0.8;
}

/* 密码输入框图标 */
.ant-input-password-icon {
  color: #4E79D8 !important;
  font-size: 18px !important;
  margin-left: 5px !important;
}

/* 按钮组 */
.form-actions {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 12px;
  padding: 10px 0 0 0;
  margin-top: 0;
}

.btn-cancel {
  background: transparent !important;
  border: 1px solid #314b8e !important;
  color: #4a6dc8 !important;
  font-family: 'PingFang SC', sans-serif;
  font-size: 14px;
  height: 32px !important;
  padding: 5px 11px !important;
  min-width: 70px;
  box-shadow: none !important;
  outline: none !important;
  transition: none !important;
  letter-spacing: 0 !important;
  border-radius: 4px !important;
}

.btn-cancel span {
  letter-spacing: 0 !important;
}

.btn-cancel:hover {
  background: #1A2646 !important;
  border-color: #314b8e !important;
  box-shadow: none !important;
  outline: none !important;
}

.btn-cancel:active {
  background: transparent !important;
  border-color: #314b8e !important;
  box-shadow: none !important;
  outline: none !important;
}

.btn-primary {
  background: #3d69d9 !important;
  border: none !important;
  color: #fffefb !important;
  font-family: 'PingFang SC', sans-serif;
  font-size: 14px;
  height: 32px !important;
  padding: 6px 12px !important;
  min-width: 70px;
  box-shadow: none !important;
  outline: none !important;
  transition: none !important;
  letter-spacing: 0 !important;
  border-radius: 4px !important;
}

.btn-primary span {
  letter-spacing: 0 !important;
}

.btn-primary:hover {
  background: #1C3C8E !important;
  box-shadow: none !important;
  outline: none !important;
}

.btn-primary:active {
  background: #3d69d9 !important;
  box-shadow: none !important;
  outline: none !important;
}

/* 移除按钮点击时的 wave 动画效果 */
.btn-cancel .ant-wave,
.btn-primary .ant-wave {
  display: none !important;
}

/* 终端面板 */
.terminal-panel {
  min-height: 240px;
  background: #181718 !important;
  border-top: 2px solid #3c3c4a;
  margin: 0;
  border-radius: 0 !important;
  display: flex;
  flex-direction: column;
}

.terminal-panel .ant-card-head {
  background: #181718 !important;
  border-bottom: none !important;
  padding: 18px 28px 0 !important;
  min-height: auto !important;
  flex-shrink: 0;
}

.terminal-panel .ant-card-body {
  background: #181718 !important;
  padding: 10px 28px 20px !important;
  flex: 1;
  overflow: visible !important;
}

.terminal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.terminal-tabs {
  flex: 1;
}

.terminal-tabs .ant-tabs-nav {
  margin-bottom: 0 !important;
}

.terminal-tabs .ant-tabs-tab {
  font-family: 'PingFang SC', sans-serif;
  font-size: 16px;
  font-weight: 500;
  color: #9099ac !important;
  padding: 0 0 4px !important;
  margin: 0 24px 0 0 !important;
  overflow: visible !important;
}

.terminal-tabs .ant-tabs-tab-btn {
  overflow: visible !important;
  text-overflow: clip !important;
  white-space: nowrap;
}

.terminal-tabs .ant-tabs-tab-active .ant-tabs-tab-btn {
  color: #c4cbda !important;
}

.terminal-tabs .ant-tabs-ink-bar {
  background: #c4cbda !important;
  height: 2px !important;
  border-radius: 12px;
}

.close-icon {
  color: #9099ac;
  font-size: 14px;
  cursor: pointer;
}

.terminal-content {
  padding: 12px 0;
}

.terminal-content pre {
  font-family: 'Consolas', monospace;
  font-size: 14px;
  color: #c4cbda;
  line-height: 1.4;
  white-space: pre-wrap;
  margin: 0;
}
</style>
