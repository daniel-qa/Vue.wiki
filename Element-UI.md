# [Element UI](https://element-plus.org/en-US/component/checkbox.html)

```
element-ui：是舊版本，僅支持 Vue 2.x。
element-plus：是針對 Vue 3 重新設計的版本，支持 Vue 3.x。
```
* 安裝 Element Plus

```
npm install element-plus # 安裝 Emement Plus

npm list element-plus    # 檢查 Emement Plus
```

* Vue 和 Element Plus CDN  (==>如果只想用一般 HTML 網頁空間)

```
<!-- 引入 Vue 3 -->
<script src="https://cdn.jsdelivr.net/npm/vue@3.2.37/dist/vue.global.js"></script>

<!-- 引入 Element Plus CSS -->
<link rel="stylesheet" href="https://unpkg.com/element-plus/dist/index.css">

<!-- 引入 Element Plus JS -->
<script src="https://unpkg.com/element-plus/dist/index.full.js"></script>
```

## 在项目中使用 Element Plus

现在，我们可以在 Vue 项目中使用 Element Plus。打开 src/main.js，并在其中进行如下修改：

**src/main.js 示例代码：**

```
import { createApp } from 'vue'
import App from './App.vue'

// 导入 Element Plus 和样式
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

const app = createApp(App)

// 使用 Element Plus 插件
app.use(ElementPlus)

// 挂载应用
app.mount('#app')
```

## 在组件中使用 Element Plus 组件

现在，Element Plus 已经成功集成到项目中。你可以在任意组件中使用 Element Plus 提供的 UI 组件。下面是一个使用 Element Plus 按钮组件的示例。

* **src/App.vue 示例代码：**

```
<template>
  <div id="app">
    <el-button type="primary" @click="handleClick">点击我</el-button>
    <el-alert title="这是一条消息" type="success" show-icon></el-alert>
  </div>
</template>

<script>
export default {
  name: 'App',
  methods: {
    handleClick() {
      this.$message.success('你点击了按钮！');
    }
  }
}
</script>

<style>
#app {
  text-align: center;
  padding: 50px;
}
</style>
```

* 接著，就可以用 **npm run serve** 看執行結果

***

* [icon](https://github.com/daniel-qa/Vue/wiki/Element-Icon)