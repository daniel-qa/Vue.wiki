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

## import { ref, h } from 'vue';


* **响应式数据：ref** 创建的响应式数据在模板中使用时会自动更新。

* **虚拟节点：h** 允许你在 JavaScript 中以编程的方式创建组件和元素，适用于需要动态生成的复杂情况。


Vue 3 中，h 函数用于创建虚拟节点（VNode）, 可以**在 JavaScript 直接构建组件和元素，而不需要依赖于模板**。

### h 函数的基本语法如下：

```
h(type, props, children)
```
type：可以是一个 HTML 标签名（如 'div'、'span'），也可以是一个组件对象。

props：一个对象，包含传递给组件或元素的属性。

children：可以是一个 VNode、字符串或数组，表示子元素。


* 以下是一个使用 h 函数创建简单组件的示例：

vue
```
<template>
  <div id="app"></div>
</template>

<script setup>
import { h, ref } from 'vue';

const count = ref(0);

const renderCounter = () => {
  return h('div', { style: { textAlign: 'center' } }, [
    h('h1', `计数: ${count.value}`),
    h('button', {
      onClick: () => count.value++,
      style: { padding: '10px', fontSize: '16px' }
    }, '增加')
  ]);
};

// 将生成的 VNode 渲染到 #app
const app = document.getElementById('app');
app.appendChild(renderCounter().el);
</script>
```