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

* 2 . 修改 App.vue

然後在 src/App.vue 文件中，將其內容修改為以下代碼：

```
<template>
  <div id="app">
    <Sidebar />
    <main class="content">
      <h1>主內容區域</h1>
      <p>這裡是主內容的文本。</p>
    </main>
  </div>
</template>

<script>
import Sidebar from './components/Sidebar.vue';

export default {
  components: {
    Sidebar,
  },
};
</script>

<style>
#app {
  display: flex;
}

.content {
  flex: 1;
  padding: 20px;
}
</style>


```
