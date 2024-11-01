# Aside 側邊欄


构建一个 Vue 项目的侧边栏组件（Aside）可以使用 Vue 的单文件组件结构。下面是一个基本的示例：

* 1 . 創建 Sidebar 組件

在 **src/components** 目錄下創建一個名為 Sidebar.vue 的文件，並將以下代碼放入其中：

```
<template>
  <aside class="sidebar">
    <h2>側邊欄</h2>
    <ul>
      <li v-for="item in items" :key="item.id">
        {{ item.name }}
      </li>
    </ul>
  </aside>
</template>

<script>
export default {
  data() {
    return {
      items: [
        { id: 1, name: '項目 1' },
        { id: 2, name: '項目 2' },
        { id: 3, name: '項目 3' },
      ],
    };
  },
};
</script>

<style scoped>
.sidebar {
  width: 250px;
  background-color: #f4f4f4;
  padding: 20px;
  box-shadow: 2px 0 5px rgba(0, 0, 0, 0.1);
}
</style>
```