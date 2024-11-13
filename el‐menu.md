# el-menu

[#](https://element-plus.org/en-US/component/menu.html#menu)

```
<template>
  <el-menu
    :default-active="activeMenu"
    class="custom-menu"
    mode="vertical"
    @select="handleSelect"
  >
    <el-submenu index="1">
      <template #title>根据学区选择</template>
      <el-menu-item index="1-1">台北市</el-menu-item>
      <el-menu-item index="1-2">台中市</el-menu-item>
      <el-menu-item index="1-3">高雄市</el-menu-item>
    </el-submenu>

    <el-submenu index="2">
      <template #title>根据学校选择</template>
      <el-menu-item index="2-1">清华大学</el-menu-item>
      <el-menu-item index="2-2">交通大学</el-menu-item>
      <el-menu-item index="2-3">政治大学</el-menu-item>
    </el-submenu>

    <el-menu-item index="3">根据地理信息选择</el-menu-item>
    <el-menu-item index="4">根据机构类型选择</el-menu-item>
  </el-menu>

  <!-- 根据选择的菜单动态渲染内容 -->
  <div v-if="selectedMenu === '1-1'">台北市的内容</div>
  <div v-if="selectedMenu === '1-2'">台中市的内容</div>
  <div v-if="selectedMenu === '1-3'">高雄市的内容</div>
  <div v-if="selectedMenu === '2-1'">清华大学的内容</div>
  <div v-if="selectedMenu === '2-2'">交通大学的内容</div>
  <div v-if="selectedMenu === '2-3'">政治大学的内容</div>
</template>

<script setup>
import { ref } from 'vue';

const activeMenu = ref('1'); // 默认选中的菜单项
const selectedMenu = ref(''); // 存储当前选中的菜单项

// 处理菜单项选择的回调
const handleSelect = (index) => {
  selectedMenu.value = index; // 根据选中的菜单项更新 selectedMenu 的值
};
</script>

```