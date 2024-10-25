# Vue3 的排版

https://ithelp.ithome.com.tw/articles/10314313?sc=rss.qu


所以整個 Vue3 的程式邏輯的流程就是：

在 src/main.js 內引用 App.vue ，然後渲染到 public/index.html 。

接下來直接打開 App.vue，先不要理會裡面的程式結構，一開始看一定看不懂，只要先了解每個 .vue 檔案都有主要的標籤，分成三個部分：

```
<template>
...
</template>

<script>
...
</script>

<style>
...
</style>
template：相關 html 標籤語法放置的地方

script：程式邏輯放置的地方

style：相關 css 標籤語法放置的地方
```

在 Vue3 的設計上，每一個網頁可以當作一個 .vue 檔案，而這一個 .vue 檔案要顯示的頁面內容，會放在 < template> < /template> 裡面，相關的程式邏輯語法會放在 < script></script > 裡面，最後如果有相關的 css 樣式，則放在 <style></style>。