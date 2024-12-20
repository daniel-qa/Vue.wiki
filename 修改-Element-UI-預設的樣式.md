# 修改 Element UI 預設的樣式

* **按 F12 查看原始碼**

![](https://github.com/daniel-qa/Vue/blob/main/PIC/%E6%9F%A5%E7%9C%8Bel%E6%A8%A3%E5%BC%8F.png?raw=true)

* **修改 El Element 樣式**

![](https://github.com/daniel-qa/Vue/blob/main/PIC/%E4%BF%AE%E6%94%B9el%E6%A8%A3%E5%BC%8F.png?raw=true)




## 深度選擇器

* **为什么需要 deep 选择器？**

Vue 的样式通常是有作用域的（使用 scoped 属性时）。这意味着父组件的样式规则不会直接影响子组件的 DOM 结构。为了覆盖子组件内部的样式或针对内部特定元素应用样式，deep 选择器是一个重要工具。


简写形式（组合样式）：

```
:deep(.class-name) {
  /* 样式 */
}
```