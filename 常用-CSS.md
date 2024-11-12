# 常用 CSS


## 標題

```
/* Card Header */
.outer-head-text {
	font-size: 23px; /* 外层卡片标题字体 */
	font-weight: bold;
	text-align: center;
	color: #333;
}
```

## 水平置中

**flexbox — 使用 display: flex 和 justify-content: center**

Flexbox 是一個非常強大的工具，能夠實現各種居中布局。

**對父元素設置 display: flex，然後使用 justify-content: center 來實現水平方向上的居中**。

```
.parent {
  display: flex;               /* 使父容器成為Flex容器 */
  justify-content: center;     /* 水平居中子元素 */
}
```
HTML：
```
<div class="parent">
  <div class="child">這是用Flexbox水平居中的元素</div>
</div>
```