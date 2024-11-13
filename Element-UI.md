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

* Vue 和 Element Plus CDN  ( 如果只想用一般 HTML 網頁空間 )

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

**src/main.js**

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
  <div>
    <img alt="Vue logo" src="./assets/logo.png">
    <HelloWorld msg="Welcome to Your Vue.js App"/>

    <!-- Element Plus 按鈕，並綁定 click 事件 -->
    <el-button type="primary" @click="handleClick">這是 Element Plus 按鈕</el-button>
  </div>
</template>

<script setup>
import HelloWorld from './components/HelloWorld.vue'
import { ElButton } from 'element-plus'
import 'element-plus/dist/index.css'

// 定義點擊事件的處理函數
const handleClick = () => {
  console.log("按鈕被點擊了！")
  alert("按鈕被點擊了！")
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
```

* 接著，就可以用 **npm run serve** 看執行結果

***

* [icon](https://github.com/daniel-qa/Vue/wiki/Element-Icon)