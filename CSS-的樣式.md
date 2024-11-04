# CSS 的樣式

## margin




***
**< style scoped>** 是 Vue.js 中的一种样式作用域策略，用于确保组件的样式只应用于该组件，而不会影响到全局或其他组件的样式。

**< style> 全局样式**：不使用 scoped 的样式会影响整个应用程序。适用于需要全局共享的样式。

例如：你在这段代码中定义的 .header .el-date-editor .el-range-separator 等选择器将应用于所有使用这些类的地方。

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