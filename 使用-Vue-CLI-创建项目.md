# 使用 Vue CLI 创建项目

如果你想使用 .vue 文件并享受其全部功能，建议**使用 Vue CLI 创建项目。这样可以自动处理所有构建和配置**：

```
npm install -g @vue/cli

vue create my-vue-app

cd my-vue-app

npm run serve
```

> npm install -g @vue/cli 是全局安装 Vue CLI。这意味着 Vue CLI 将被安装到你的系统。


**项目的 src/components 目录下创建 Index.vue 文件**，内容如下：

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

修改 App.vue

**在 src/App.vue 中引入 Index.vue 组件并使用它**：

> import Index from './components/Index.vue';

```
<template>
  <div id="app">
    <Index />
  </div>
</template>

<script>
import Index from './components/Index.vue';

export default {
  name: 'App',
  components: {
    Index
  }
};
</script>

<style>
/* 全局样式 */
</style>
```

启动开发服务器
在项目目录中，使用以下命令启动开发服务器：

```
npm run serve
```