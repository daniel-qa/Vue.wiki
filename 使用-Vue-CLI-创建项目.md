# 使用 Vue CLI 创建项目

如果你想使用 .vue 文件并享受其全部功能，建议**使用 Vue CLI 创建项目。这样可以自动处理所有构建和配置**：

```
npm install -g @vue/cli

vue create my-vue-app

cd my-vue-app

npm run serve
```

> npm install -g @vue/cli 是全局安装 Vue CLI。这意味着 Vue CLI 将被安装到你的系统中，可以在任何目录中使用，而不是仅限于当前文件夹。

然后**在 src/components 目录下创建 Index.vue 文件**，使用上面的 .vue 代码。

* 总结

在没有构建工具的情况下，你可以直接在 index.html 中编写 Vue 组件。

**为了更好地利用 Vue 的特性，建议使用 Vue CLI 来管理和构建项目**。如果你有更多问题或需要帮助，请随时告诉我！



