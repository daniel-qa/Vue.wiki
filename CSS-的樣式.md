# CSS 的樣式

< style scoped> 是 Vue.js 中的一种样式作用域策略，用于确保组件的样式只应用于该组件，而不会影响到全局或其他组件的样式。

```
<style scoped>

.msgbox {
  width: 100%;
  padding: 1%;
  display: flex;
  flex-direction: column;
  flex: 0 0 auto;
  line-height: 20px;
}


</style>
```