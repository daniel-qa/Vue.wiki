# 使用 Vue CLI 创建项目

如果你想使用 .vue 文件并享受其全部功能，建议**使用 Vue CLI 创建项目。这样可以自动处理所有构建和配置**：

```
npm install -g @vue/cli

vue create my-vue-app

cd my-vue-app

npm run serve
```

> npm install -g @vue/cli 是全局安装 Vue CLI。这意味着 Vue CLI 将被安装到你的系统。

然后**在 src/components 目录下创建 Index.vue 文件**，

项目的 src/components 目录下创建 Index.vue 文件，内容如下：

```
<template>
  <div>
    <h1>Hello from Index Component</h1>
    <p>This is a single file component example.</p>
  </div>
</template>

<script>
export default {
  name: 'Index',
  data() {
    return {
      // 这里可以定义数据
    };
  },
  methods: {
    // 这里可以定义方法
  },
  created() {
    // 这里可以添加组件创建时的逻辑
  }
};
</script>

<style scoped>
h1 {
  color: blue;
}
</style>
```



* 总结

在没有构建工具的情况下，你可以直接在 index.html 中编写 Vue 组件。

**为了更好地利用 Vue 的特性，建议使用 Vue CLI 来管理和构建项目**。如果你有更多问题或需要帮助，请随时告诉我！



