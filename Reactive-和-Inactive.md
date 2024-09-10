# Reactive 和 Inactive

## 1 . 响应式（Reactive）

响应式 是一种编程范式，用于描述数据的变化如何自动地触发界面的更新。这个概念在像 Vue.js 和 React 这样的前端框架中非常常见。


## 2 .非活动（Inactive）

Inactive 状态可以帮助减少更新频率，从而提高应用程序的效率。

* **1. 条件渲染**

在前端框架（如 Vue.js 和 React）中，可以使用条件渲染来控制哪些组件或部分应当被渲染和更新。

**通过条件渲染，非活动的组件或部分不会被创建或更新，从而减少不必要的渲染和计算，提升性能**。

> Vue.js:
```
<template>
  <div v-if="isActive">这个部分只有在 isActive 为 true 时才会渲染</div>
</template>

<script>
export default {
  data() {
    return {
      isActive: false
    };
  }
}
</script>
```
在这个例子中，只有当 isActive 为 true 时，<div> 元素才会被渲染。当 isActive 为 false 时，<div> 不会被渲染，从而减少了不必要的 DOM 操作。