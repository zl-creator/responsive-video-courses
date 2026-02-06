<script setup lang="ts">
import { defineOptions, onMounted, onUnmounted, ref } from 'vue';
import { useRouter } from 'vue-router';

import { LOGIN_PATH } from '@vben/constants';
import { resetAllStores, useAccessStore } from '@vben/stores';

defineOptions({ name: 'BigScreen' });

const router = useRouter();
const accessStore = useAccessStore();
const showDropdown = ref(false);

// 切换下拉菜单显示状态
const toggleDropdown = () => {
  showDropdown.value = !showDropdown.value;
};
// 跳转到后台管理
const goToAdmin = () => {
  router.push('/analytics');
  showDropdown.value = false;
};
// 退出登录
const logout = async (redirect: boolean = true) => {
  resetAllStores();
  accessStore.setLoginExpired(false);

  // 回登录页带上当前路由地址
  await router.replace({
    path: LOGIN_PATH,
    query: redirect
      ? {
          redirect: encodeURIComponent(router.currentRoute.value.fullPath),
        }
      : {},
  });
};
// 点击其他地方关闭下拉菜单
const handleClickOutside = (event: MouseEvent) => {
  const dropdown = document.querySelector('.dropdown-container');
  const menuButton = document.querySelector('.menu-button');

  if (
    dropdown &&
    !dropdown.contains(event.target as Node) &&
    menuButton &&
    !menuButton.contains(event.target as Node)
  ) {
    showDropdown.value = false;
  }
};
onMounted(() => {
  document.addEventListener('click', handleClickOutside);
});

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside);
});
</script>
<template>
  <div class="big-screen-container">
    <!-- 标题区域 -->
    <div class="title-section">
      <h1 class="main-title">潼南油菜产业大脑</h1>

      <!-- 功能按钮区域 -->
      <div class="function-buttons">
        <!-- 下拉菜单按钮 -->
        <div class="dropdown-container">
          <button class="menu-button" @click="toggleDropdown" title="菜单">
            <img src="/public/images/menu.png" class="button-icon" />
          </button>

          <!-- 下拉菜单 -->
          <div v-show="showDropdown" class="dropdown-menu">
            <div class="dropdown-item" @click="goToAdmin">
              <lucide:settings class="h-4 w-4" />
              <span>后台管理</span>
            </div>
          </div>
        </div>

        <!-- 退出登录按钮 -->
        <button class="logout-button" @click="logout" title="退出登录">
          <img src="/public/images/logout.png" class="button-icon" />
        </button>
      </div>
    </div>

    <!-- 网格布局 -->
    <div class="grid-container">
      <!-- 左侧列 -->
      <div class="left-column">
        <div class="module variety-selection">
          <div class="module-icon">
            <lucide:seedling class="h-8 w-8" />
          </div>
          <div class="module-content">
            <h3 class="module-title">品种选用</h3>
            <p class="module-desc">智能选种推荐</p>
          </div>
        </div>

        <div class="module production-management">
          <div class="module-icon">
            <lucide:factory class="h-8 w-8" />
          </div>
          <div class="module-content">
            <h3 class="module-title">生产管理</h3>
            <p class="module-desc">全流程生产监控</p>
          </div>
        </div>

        <div class="module product-processing">
          <div class="module-icon">
            <lucide:cog class="h-8 w-8" />
          </div>
          <div class="module-content">
            <h3 class="module-title">产品加工</h3>
            <p class="module-desc">智能加工管理</p>
          </div>
        </div>
      </div>

      <!-- 中央列 -->
      <div class="center-column">
        <div class="module operation-indicators">
          <div class="module-icon">
            <lucide:bar-chart-3 class="h-8 w-8" />
          </div>
          <div class="module-content">
            <h3 class="module-title">运行指标</h3>
            <p class="module-desc">实时数据监控</p>
          </div>
        </div>

        <div class="module main-display">
          <div class="module-icon">
            <lucide:map class="h-12 w-12" />
          </div>
          <div class="module-content">
            <h2 class="module-title">产业地图/产业链图谱/未来农场</h2>
            <p class="module-desc">智能化产业全景展示</p>
          </div>
        </div>

        <div class="module risk-warning">
          <div class="module-icon">
            <lucide:alert-triangle class="h-8 w-8" />
          </div>
          <div class="module-content">
            <h3 class="module-title">风险预警</h3>
            <p class="module-desc">智能风险识别</p>
          </div>
        </div>
      </div>

      <!-- 右侧列 -->
      <div class="right-column">
        <div class="module storage-logistics">
          <div class="module-icon">
            <lucide:truck class="h-8 w-8" />
          </div>
          <div class="module-content">
            <h3 class="module-title">仓储物流</h3>
            <p class="module-desc">智能物流管理</p>
          </div>
        </div>

        <div class="module marketing-sales">
          <div class="module-icon">
            <lucide:trending-up class="h-8 w-8" />
          </div>
          <div class="module-content">
            <h3 class="module-title">市场销售</h3>
            <p class="module-desc">市场数据分析</p>
          </div>
        </div>

        <div class="module industrial-services">
          <div class="module-icon">
            <lucide:users class="h-8 w-8" />
          </div>
          <div class="module-content">
            <h3 class="module-title">产业服务</h3>
            <p class="module-desc">全方位产业服务</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<style scoped>
/* 响应式设计 */
@media (max-width: 1200px) {
  .grid-container {
    grid-template-rows: auto;
    grid-template-columns: 1fr;
    gap: 10px;
    padding: 100px 10px 10px;
  }

  .left-column,
  .center-column,
  .right-column {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
  }

  .main-title {
    font-size: 2rem;
  }
}

@media (max-width: 768px) {
  .left-column,
  .center-column,
  .right-column {
    grid-template-columns: 1fr;
  }

  .main-title {
    font-size: 1.5rem;
  }

  .module {
    padding: 15px;
  }

  .module-title {
    font-size: 1rem;
  }

  .main-display .module-title {
    font-size: 1.2rem;
  }
}

.big-screen-container {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
  color: white;
  background: linear-gradient(135deg, #1e3a8a 0%, #1e40af 100%);
}

.title-section {
  position: relative;
  top: 5px;
  left: 50%;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: space-around;
  width: 100%;
  transform: translateX(-50%);
}

.main-title {
  margin: 0;
  font-size: 2.5rem;
  font-weight: bold;
  text-align: center;
  text-shadow: 0 2px 4px rgb(0 0 0 / 30%);
}

.grid-container {
  display: grid;
  grid-template-rows: 1fr 2fr 1fr;
  grid-template-columns: 1fr 2fr 1fr;
  gap: 16px;
  height: 100vh;
  padding: 36px 20px 20px;
}

.left-column,
.right-column {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.center-column {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.module {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 70px 20px;
  overflow: hidden;
  text-align: center;
  background: rgb(255 255 255 / 10%);
  border: 1px solid rgb(255 255 255 / 20%);
  border-radius: 12px;
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
}

.module::before {
  position: absolute;
  inset: 0;
  content: '';
  background: linear-gradient(
    45deg,
    transparent 30%,
    rgb(255 255 255 / 10%) 50%,
    transparent 70%
  );
  transform: translateX(-100%);
  transition: transform 0.6s ease;
}

.module:hover::before {
  transform: translateX(100%);
}

.module:hover {
  background: rgb(255 255 255 / 15%);
  border-color: rgb(255 255 255 / 30%);
  box-shadow: 0 8px 25px rgb(0 0 0 / 20%);
  transform: translateY(-2px);
}

.module-icon {
  margin-bottom: 12px;
  opacity: 0.9;
}

.module-content {
  z-index: 1;
}

.module-title {
  margin: 0 0 8px;
  font-size: 1.2rem;
  font-weight: 600;
  color: white;
}

.main-display .module-title {
  font-size: 1.2rem;
  font-weight: 700;
}

.module-desc {
  margin: 0;
  font-size: 0.9rem;
  color: rgb(255 255 255 / 90%);
  opacity: 0.8;
}

/* 特殊模块样式 */
.main-display {
  background: rgb(255 255 255 / 15%);

  /* border: 2px solid rgb(255 255 255 / 30%); */
}

.main-display:hover {
  background: rgb(255 255 255 / 20%);

  /* border-color: rgb(255 255 255 / 40%); */
}

/* 功能按钮样式 */
.function-buttons {
  position: absolute;
  top: 20px;
  right: 20px;
  z-index: 100;
  display: flex;
  gap: 10px;
}

.menu-button,
.logout-button {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  padding: 8px;
  color: white;
  cursor: pointer;
  background: rgb(255 255 255 / 10%);
  border: 1px solid rgb(255 255 255 / 20%);
  border-radius: 6px;
  transition: all 0.3s ease;
}

.menu-button:hover,
.logout-button:hover {
  background: rgb(255 255 255 / 20%);
  transform: scale(1.05);
}

.menu-button:active,
.logout-button:active {
  transform: scale(0.95);
}

/* 下拉菜单样式 */
.dropdown-container {
  position: relative;
}

.dropdown-menu {
  position: absolute;
  top: 50px;
  right: 0;
  z-index: 1000;
  min-width: 150px;
  background: rgb(30 58 138 / 95%);
  border: 1px solid rgb(255 255 255 / 20%);
  border-radius: 6px;
  box-shadow: 0 4px 12px rgb(0 0 0 / 30%);
  backdrop-filter: blur(10px);
}

.dropdown-item {
  display: flex;
  gap: 8px;
  align-items: center;
  padding: 12px 16px;
  color: white;
  cursor: pointer;
  transition: background 0.2s;
}

.dropdown-item:hover {
  background: rgb(255 255 255 / 10%);
}
</style>
