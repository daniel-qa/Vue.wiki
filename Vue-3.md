# Vue 3

## **< script setup >**

< script setup > 是 Vue 3 中引入的一种新的语法，可以**更简洁地编写组件的逻辑**。

组件的逻辑会被更直接地定义在 <script setup> 块中，而**不需要使用 export default**

```
<template>
  <div>
    <h1>{{ title }}</h1>
    <button @click="increment">增加</button>
    <p>计数: {{ count }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// 定义响应式变量
const title = '欢迎使用 Vue 3';
const count = ref(0);

// 定义方法
const increment = () => {
  count.value++;
};
</script>
```