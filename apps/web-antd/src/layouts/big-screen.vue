<script lang="ts" setup>
import { useRouter } from 'vue-router';

import { resetRoutes } from '#/router';
import { useAuthStore } from '#/store';

const router = useRouter();
const authStore = useAuthStore();

// 退出登录
async function handleLogout() {
  await authStore.logout(false);
  resetRoutes();
}

// 跳转到后台管理系统
function goToBackend() {
  router.push('/analytics');
}

// 下拉菜单选项
const dropdownItems = [
  {
    key: 'backend',
    label: '后台管理系统',
    icon: 'lucide:settings',
    onClick: goToBackend,
  },
  {
    key: 'logout',
    label: '退出',
    icon: 'lucide:log-out',
    onClick: handleLogout,
  },
];
</script>

<template>
  <div class="big-screen-layout">
    <!-- 右上角控制区域 -->
    <div class="top-right-controls">
      <a-dropdown :trigger="['click']" placement="bottomRight">
        <a-button type="text" class="control-button">
          <template #icon>
            <lucide:settings class="h-5 w-5" />
          </template>
          后台管理系统
          <template #suffixIcon>
            <lucide:chevron-down class="h-4 w-4" />
          </template>
        </a-button>
        <template #overlay>
          <a-menu
            @click="
              ({ key }) =>
                dropdownItems.find((item) => item.key === key)?.onClick?.()
            "
          >
            <a-menu-item key="backend">
              <template #icon>
                <lucide:settings class="h-4 w-4" />
              </template>
              后台管理系统
            </a-menu-item>
            <a-menu-divider />
            <a-menu-item key="logout" class="text-red-500">
              <template #icon>
                <lucide:log-out class="h-4 w-4" />
              </template>
              退出
            </a-menu-item>
          </a-menu>
        </template>
      </a-dropdown>
    </div>

    <!-- 主要内容区域 -->
    <div class="big-screen-content">
      <slot></slot>
    </div>
  </div>
</template>

<style scoped>
.big-screen-layout {
  position: fixed;
  top: 0;
  left: 0;
  z-index: 1000;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: linear-gradient(135deg, #1e3a8a 0%, #1e40af 100%);
}

.top-right-controls {
  position: absolute;
  top: 20px;
  right: 20px;
  z-index: 1001;
}

.control-button {
  height: auto;
  padding: 8px 16px;
  font-size: 14px;
  font-weight: 500;
  color: white;
  background: rgb(255 255 255 / 10%);
  border: 1px solid rgb(255 255 255 / 20%);
  border-radius: 8px;
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
}

.control-button:hover {
  color: white;
  background: rgb(255 255 255 / 20%);
  border-color: rgb(255 255 255 / 30%);
  transform: translateY(-1px);
}

.big-screen-content {
  width: 100%;
  height: 100%;
  padding: 0;
  margin: 0;
}

/* 下拉菜单样式 */
:deep(.ant-dropdown-menu) {
  background: rgb(30 58 138 / 95%);
  border: 1px solid rgb(255 255 255 / 10%);
  border-radius: 8px;
  box-shadow: 0 8px 32px rgb(0 0 0 / 30%);
  backdrop-filter: blur(10px);
}

:deep(.ant-dropdown-menu-item) {
  padding: 12px 16px;
  color: white;
  transition: all 0.3s ease;
}

:deep(.ant-dropdown-menu-item:hover) {
  color: white;
  background: rgb(255 255 255 / 10%);
}

:deep(.ant-dropdown-menu-item.text-red-500) {
  color: #ef4444;
}

:deep(.ant-dropdown-menu-item.text-red-500:hover) {
  color: #ef4444;
  background: rgb(239 68 68 / 10%);
}

:deep(.ant-dropdown-menu-divider) {
  margin: 4px 0;
  background: rgb(255 255 255 / 10%);
}
</style>
