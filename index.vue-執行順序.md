# index.vue 執行順序

下面是一个基本的 Vue 2 组件的 .vue 示例，并描述了执行顺序。

示例 .vue 文件
vue


```
<template>
  <div>
    <h1>{{ title }}</h1>
    <input v-model="searchTerm" placeholder="Search..." />
    <button @click="performSearch">Search</button>
    <ul>
      <li v-for="item in searchResults" :key="item.id">{{ item.name }}</li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      title: 'Search Example',
      searchTerm: '',
      searchResults: []
    };
  },
  methods: {
    performSearch() {
      // 模拟 API 请求
      const results = [
        { id: 1, name: 'Item 1' },
        { id: 2, name: 'Item 2' },
        { id: 3, name: 'Item 3' }
      ];
      this.searchResults = results.filter(item =>
        item.name.toLowerCase().includes(this.searchTerm.toLowerCase())
      );
    }
  },
  mounted() {
    console.log('Component is mounted.');
  }
};
</script>

<style scoped>
h1 {
  color: blue;
}
</style>
```

## 执行顺序

* 1 . 组件初始化：

Vue 解析 .vue 文件，准备挂载组件。

* 2 .数据定义：

data 函数执行，返回初始状态：
title 为 "Search Example"
searchTerm 为空字符串
searchResults 为一个空数组

* 3 .生命周期钩子：

beforeCreate：数据未初始化，组件实例尚未创建。
created：数据已初始化，但 DOM 尚未挂载。
beforeMount：即将挂载到 DOM。
mounted：组件已挂载，DOM 可以操作，输出 "Component is mounted." 到控制台。

* 4 .用户交互：

用户在输入框中输入内容，**v-model 绑定会自动更新 searchTerm**。

* 5 . 方法调用：


用户**点击 "Search" 按钮，触发 performSearch 方法**：
模拟 API 请求，使用一个静态数组过滤结果。
根据 searchTerm 更新 searchResults。

* 6 .数据更新与视图渲染：

当 searchResults 更新时，组件会重新渲染，显示匹配的结果。

* 7 .样式应用：

使用 scoped 样式，确保样式仅影响当前组件。

* 总结

这个示例展示了 Vue 2 组件的基本结构和执行顺序。通过用户交互，组件状态和视图会动态更新。