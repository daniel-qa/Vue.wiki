# Component Basic

vue3 cdn ```<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script> ```

一个应用需要被挂载到一个 DOM 元素中。

以下实例我们将 Vue 应用挂载到 <div id="app"></div>,应该传入 #app：

```
const RootComponent = { /* 选项 */ }
const app = Vue.createApp(RootComponent)
const vm = app.mount('#app')
```
注册一个全局组件语法格式如下：

```
const app = Vue.createApp({...})

app.component('my-component-name', {
  /* ... */
})
```

我们可以使用以下方式来调用组件：

```
<my-component-name></my-component-name>
```