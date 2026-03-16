# 常用 CSS

### [位置微調 relative](https://github.com/daniel-qa/Vue/wiki/%E4%BD%8D%E7%BD%AE%E5%BE%AE%E8%AA%BF-relative)

### [box-sizing](https://github.com/daniel-qa/Vue/wiki/box%E2%80%90sizing)

### [寬度設定](https://github.com/daniel-qa/Vue/wiki/%E5%AF%AC%E5%BA%A6%E8%A8%AD%E5%AE%9A)

### [自動滾動 overflow](https://github.com/daniel-qa/Vue/wiki/CSS:-Overflow) 


* 將 DOM 固定在右上角

```
style="position: fixed; top: 50px; right: 10px;
```


### [凍結 Header](https://github.com/daniel-qa/Vue/wiki/%E5%87%8D%E7%B5%90-Header)

### [用物件方式綁定行內樣式](https://github.com/daniel-qa/Vue/wiki/%E7%94%A8%E7%89%A9%E4%BB%B6%E6%96%B9%E5%BC%8F%E7%B6%81%E5%AE%9A%E8%A1%8C%E5%85%A7%E6%A8%A3%E5%BC%8F)


### Flex Box

* [flex 排滿自動換行](https://github.com/daniel-qa/Vue/wiki/flex-%E6%8E%92%E6%BB%BF%E8%87%AA%E5%8B%95%E6%8F%9B%E8%A1%8C)

### [換行 flex-wrap](https://github.com/daniel-qa/Vue/wiki/%E6%8F%9B%E8%A1%8C-flex%E2%80%90wrap)

### [陰影 (Shadow)](https://github.com/daniel-qa/Vue/wiki/UI%E5%85%83%E4%BB%B6%E7%9A%84%E9%99%B0%E5%BD%B1)

### 按鍵靠右

```
  <!-- 發送履歷-->
  <div style="position: relative; font-size: 10px; line-height: 1.2;">
      <el-button  type="primary" @click="mytest" style="position: absolute; right: 20px; top: -45px;">發送履歷</el-button>
  </div>
```

## 靠上

直接加在 DOM 的 style 裡

```
display: flex; flex-direction: column; align-items: flex-start;
```

**讓內容垂直排列，並靠左對齊。**


```
<div style="display: flex; flex-direction: column; align-items: flex-start">
  Sample
</div>
```
使用 display: flex; flex-direction: column; align-items: flex-start;



## [Top Bar](https://github.com/daniel-qa/Vue/wiki/Top-Bar)

## [斷行-word-break](https://github.com/daniel-qa/Vue/wiki/%E6%96%B7%E8%A1%8C%E2%80%90word%E2%80%90break)

## [文章](https://github.com/daniel-qa/Vue/wiki/CSS_%E6%96%87%E7%AB%A0) 

< p>

```
<p>
  內文
</p>
```

## 字體

最重要的，只要調 font-size,font-weight

```
 font-size: 23px;
 font-weight: bold;
```
> 通常會搭配 text-align:left; 靠左，或靠上 margin-top: 0;   

## 相對定位 : relative 

relative 是 CSS 中的定位属性之一，用於設定一個元素相對於其正常位置的定位方式。當一個元素被設定為 **position: relative**; 時，這個元素仍然保留在文檔流中，但是可以使用 **top、right、bottom 和 left** 這些屬性進行偏移，讓元素的位置相對於它原來的位置進行調整。

* 為後代元素提供參照：

**當一個父元素設置為 position: relative; 時，它可以作為子元素的定位參照，這對於使用 position: absolute; 的子元素來說尤其有用，因為子元素會相對於最近的 position: relative; 的父元素進行定位。**


```
<div class="parent">
  <div class="child">這是子元素</div>
</div>
```
```
.parent {
  position: relative; /* 父元素設置為 relative */
}

.child {
  position: absolute; /* 子元素設置為 absolute */
  top: 10px;
  left: 20px;
}
```


## 加框線

```
border: 2px solid #ccc;
```

## margin 套用規則

![](https://github.com/daniel-qa/Vue/blob/main/PIC/DOM%20%E9%96%93%E8%B7%9D%E8%AA%AA%E6%98%8E.png?raw=true)

* **間距，不是調 margin, 就是調 padding  (外距，內距)**

* **如果調不動，就是 element plus 已經寫死，要調 element plus 的參數**

```
margin: 10px;
```

* **如果只指定 1 个值，则上下、左右的 margin 都设置为相同的值。**

* **如果指定 2 个值，第 1 个值用于上下（top 和 bottom），第 2 个值用于左右（left 和 right）。**

* **如果指定 3 个值：**

第 1 个值用于 top（上）。

第 2 个值用于 left 和 right（左右相同）。

第 3 个值用于 bottom（下）。

示例：
```
margin: 5px 10px 15px;
```
```
margin-top: 5px;
margin-right: 10px;
margin-bottom: 15px;
margin-left: 10px;
```

* **4 个值**

第 1 个值用于 top（上）。

第 2 个值用于 right（右）。

第 3 个值用于 bottom（下）。

第 4 个值用于 left（左）。

示例：

```
margin: 5px 10px 15px 20px;
```
```
margin-top: 5px;
margin-right: 10px;
margin-bottom: 15px;
margin-left: 20px;
```
## 套用預設，及使用自定義

```
<div class="list">
    <!-- 使用默认高度 680px -->
</div>
<div class="list" style="height: 700px;">
    <!-- 自定义高度为 700px -->
</div>
```
```
.list {
    width: 100%;
    height: 680px; /* 默认高度 */
    border: 1px solid #ccc;
    padding: 10px;
    overflow-y: auto;
}
```

没有 style 时：使用 .list 的默认高度（例如 height: 680px;）。

有 style 时：以 style 的值为准，覆盖默认高度。



## 滑鼠懸停色

* **hover** 
```
<template>
    <div>
        <div class="list-item">項目 1</div>
        <div class="list-item">項目 2</div>
        <div class="list-item">項目 3</div>
    </div>
</template>

<style scoped>
.list-item {
    padding: 10px;
    margin: 5px;
    background-color: #f5f5f5; /* 默認背景顏色 */
    cursor: pointer; /* 改變鼠標樣式 */
    transition: background-color 0.3s ease; /* 添加背景顏色變化的過渡效果 */
}

.list-item:hover {
    background-color: #e0f0ff; /* 懸停時的背景顏色 */
}
</style>
```

## 增加空白

```
&nbsp;
```

## 設置內置間距

```
padding: 5px 10px;
```
5px（垂直內邊距）

設置元素內容距離上邊和下邊的間距為 5px。

10px（水平內邊距）

設置元素內容距離左邊和右邊的間距為 10px。

**這是 padding 的簡寫形式，分別對垂直（上下）和水平（左右）的內邊距進行設置。**

## 強制套用

**!important 是一個 CSS 關鍵字，用於強制覆蓋其他樣式規則。無論樣式的優先級如何，帶有 !important 的規則都會優先應用**

```
.element {
  padding: 10px !important;
  color: red !important;
}
```

## DOM 靠左

```
text-align: left;
```
```
<span style="display: block; font-size: 10px; line-height: 1.2;text-align: left;">
    <el-button @click="mytest">測試</el-button>
</span>
```



## 限制文字高度

```
<div style="margin: 5px 0;">
  <!-- 內容放這裡 -->
</div>
```

**margin: 5px 0; 是用來設置元素上下邊距的 CSS 屬性。**

margin: 5px 0; 是一個簡寫形式，等價於：

> 上 右 下 左

```
margin-top: 5px;
margin-right: 0;
margin-bottom: 5px;
margin-left: 0;
```

```
<div class="text-content">
      <p>Column 1</p>
</div>
```
```
.text-content p {
  margin: 5px 0;
}
```

### 小按鍵

```
<span style="display: block; font-size: 10px; line-height: 1.2; text-align: left;">
    <el-button @click="mytest" size="mini">測試</el-button>
</span>
```

## 佔空間

```
<span style="display: block; font-size: 10px; line-height: 1.2; text-align: left;">
    <br>  <!-- 暫時排版用-->
</span>
```
 
## 邊框

* div 加邊框
```
.bordered-div {
  border: 2px solid #000000; /* 邊框寬度 2px，實線，顏色為黑色 */
}
```

## 背景色

```
.element {
  background-color: #FFFFFF; /* 背景白色 */
}
```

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
* 靠上

```
<div class="form-container">

</div>
```
```
.form-container {
  display: flex;
  align-items: flex-start; /* 靠上 */
}
```

## 自定義標題

### 自定义标题组件

可以封装一个通用的标题组件，根据需求灵活扩展。

```
<template>
  <div class="custom-title">
    <h2>{{ title }}</h2>
    <slot></slot>
  </div>
</template>
```
```
<style scoped>
.custom-title {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 15px;
}
</style>
```
### 隔絕父容器的影響

包裹 .custom-title 的单独容器

可以为 .custom-title 单独添加一层容器，并设置适当的样式。

```
<div style="width: 100%; text-align: left;">
  <div class="custom-title">
    <h1>端外通知</h1>
  </div>
</div>
```
通过给父容器设置 width: 100%; 和 text-align: left;，确保标题容器不会被 Flex 布局影响。


## 水平置中

```
margin: 0 auto;
```
```
<div style="width: 50vh; margin: 0 auto;">
```

| 屬性                     | 作用                                | 適用對象                          | 影響方向               |
|-------------------------|--------------------------------|--------------------------------|------------------|
| `justify-content: center;` | 讓子元素在容器內**主軸方向**置中   | 只有 `display: flex;` 的父元素 | **主軸（水平方向或垂直方向）** |
| `text-align: center;`    | 讓文字或行內元素在區塊內**水平置中** | 任何 `block` 元素（如 `<div>`） | **水平方向**           |

* flex-direction: column; /* 讓內容垂直排列 */

* flex-direction: row;  /* 讓內容水平排列 */

***

## 文字靠右

```
<div style="display: flex; justify-content: flex-end;">
    123
</div>
```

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

* ex: row 的 Button 置中

你可以给 el-row **添加 display: flex 并设置 justify-content: center** 来使其中的按钮水平居中。
```
  <el-row style="height: 15vh; display: flex; justify-content: center; align-items: center;">
    <!-- 上一步按钮，触发父组件事件，将 active 设置为 0 -->
    <el-button type="primary" @click="goPreviousStep">上一步</el-button>
    <el-button type="primary" @click="goNextStep">下一步</el-button>
  </el-row>
```

## 動態高度

```
min-height：让容器在内容较少时看起来更统一（比如保持基本占位）。
max-height：控制内容过多时，限制高度并启用滚动条。
```

