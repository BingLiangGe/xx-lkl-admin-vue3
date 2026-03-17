<template>
  <!-- 空白首页容器：不显示任何业务内容 -->
  <div class="blank-home-page"></div>
</template>

<script setup lang="ts">
/**
 * 当前页面改为空白首页
 * 原来的欢迎语、项目数、快捷入口、通知公告、图表等内容已全部移除
 */
defineOptions({
  name: 'Index'
})
</script>

<style scoped>
/* 空白首页样式 */
.blank-home-page {
  width: 100%;
  min-height: calc(100vh - 84px);
  background-color: #ffffff;
  box-sizing: border-box;
}
</style>
