https://www.runoob.com/vue3/vue3-v-for.html

* v-for

v-for 实例

index 为列表项的索引值：

```
<div id="app">
  <ol>
    <li v-for="(site, index) in sites">
      {{ index }} -{{ site.text }}
    </li>
  </ol>
</div>
<script>
const app = {
  data() {
    return {
      sites: [
        { text: 'Google' },
        { text: 'Runoob' },
        { text: 'Taobao' }
      ]
    }
  }
}

Vue.createApp(app).mount('#app')
</script>
```
* key - vaule

```
<div id="app">
  <ul>
    <li v-for="(value, key) in object">
    {{ key }} : {{ value }}
    </li>
  </ul>
</div>
 
<script>
const app = {
  data() {
    return {
      object: {
        name: '菜鸟教程',
        url: 'http://www.runoob.com',
        slogan: '学的不仅是技术，更是梦想！'
      }
    }
  }
}
 
Vue.createApp(app).mount('#app')
</script>
```


***

* template

> template 可以把想額外想加入的元件加入迴圈中

使用 <template>

```
<ul>
  <template v-for="site in sites">
    <li>{{ site.text }}</li>
    <li>--------------</li>
  </template>
</ul>
```

不使用 <template>

如果直接写成这样，将会导致语法错误：

```
<ul>
  <li v-for="site in sites">{{ site.text }}</li>
  <li>--------------</li> <!-- 这样是不允许的 -->
</ul>
```
使用 < template > 可以在循环中包裹多个元素，而不增加额外的 DOM 元素。
在需要进行条件渲染或循环渲染的场合，<template> 是非常有用的工具。