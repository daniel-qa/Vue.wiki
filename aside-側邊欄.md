# Aside 側邊欄


构建一个 Vue 项目的侧边栏组件（Aside）可以使用 Vue 的单文件组件结构。下面是一个基本的示例：

* 1. 创建 Aside 组件

首先，创建一个新的 Vue 文件，比如 **Aside.vue**：

vue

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