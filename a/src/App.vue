<script setup lang="ts">
import { ref } from 'vue';
import { RouterView, useRoute, useRouter } from 'vue-router';
import { ElMenu, ElMenuItem } from 'element-plus';
import 'element-plus/dist/index.css';

const route = useRoute();
const router = useRouter();

const isCollapsed = ref(true);

const menuItems = [
  { index: '/', label: '首页', icon: '🏠' },
  { index: '/about', label: '数据透视', icon: '📊' },
];

const handleSelect = (index: string) => {
  if (index !== route.path) {
    router.push(index);
  }
};

const toggleCollapse = () => {
  isCollapsed.value = !isCollapsed.value;
};
</script>

<template>
  <div class="layout">
    <aside class="sidebar" :class="{ 'sidebar--collapsed': isCollapsed }">
      <el-menu
        :default-active="route.path"
        class="sidebar-menu"
        :collapse="isCollapsed"
        :collapse-transition="true"
        @select="handleSelect"
      >
        <el-menu-item
          v-for="item in menuItems"
          :key="item.index"
          :index="item.index"
        >
          <span class="menu-icon">{{ item.icon }}</span>
          <template #title>{{ item.label }}</template>
        </el-menu-item>
      </el-menu>

      <!-- 右侧边缘垂直居中的收起/展开按钮 -->
      <div class="collapse-btn" @click="toggleCollapse">
        <span class="collapse-btn__arrow" :class="{ 'collapse-btn__arrow--collapsed': isCollapsed }">‹</span>
      </div>
    </aside>

    <main class="content">
      <header class="header">
        <span class="header-title">随便写写</span>
      </header>
      <div class="content-main">
        <RouterView />
      </div>
    </main>
  </div>
</template>

<style scoped lang="less">
.layout {
  display: flex;
  height: 100vh;
  overflow: hidden;
}

.sidebar {
  width: 180px;
  background: #fff;
  border-right: 1px solid #e5e7eb;
  transition: width 0.3s ease;
  position: relative;
  flex-shrink: 0;

  &--collapsed {
    width: 64px;
  }
}

.sidebar-menu {
  border-right: none;
  width: 100% !important;

  :deep(.el-menu-item) {
    height: 48px;
    line-height: 48px;
  }

  :deep(.el-menu-item.is-active) {
    color: #409eff;
    background-color: #ecf5ff;
  }
}

.menu-icon {
  margin-right: 8px;
  font-size: 16px;
}

// 右侧边缘垂直居中的按钮
.collapse-btn {
  position: absolute;
  right: -12px;
  top: 50%;
  transform: translateY(-50%);
  width: 24px;
  height: 48px;
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 0 6px 6px 0;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  box-shadow: 2px 0 6px rgba(0, 0, 0, 0.08);
  transition: background 0.2s, color 0.2s;
  color: #909399;

  &:hover {
    background: #ecf5ff;
    color: #409eff;
    border-color: #c6e2ff;
  }

  &__arrow {
    display: inline-block;
    font-size: 18px;
    font-weight: bold;
    line-height: 1;
    transition: transform 0.3s ease;
    transform: rotate(0deg);

    &--collapsed {
      transform: rotate(180deg);
    }
  }
}

.content {
  flex: 1;
  display: flex;
  flex-direction: column;
  background: #f5f7fa;
  overflow: hidden;
}

.header {
  height: 48px;
  padding: 0 20px;
  background: #fff;
  border-bottom: 1px solid #e5e7eb;
  display: flex;
  align-items: center;
  flex-shrink: 0;
}

.header-title {
  font-size: 16px;
  font-weight: 500;
  color: #303133;
}

.content-main {
  flex: 1;
  padding: 16px;
  overflow-y: auto;
}
</style>
