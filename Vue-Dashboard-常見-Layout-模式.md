Vue Dashboard 常見 Layout 模式（5 種）

* **1 .左右對齊（Header / Toolbar 最常見）**

**先用 flex, 設成水平排列，再分成 左 ， 右，兩個元件，就會分別貼齊左，右**

用途

標題 + 控制元件

標題 + 篩選器

標題 + 按鈕

```
[Title]                         [Filter] [Button]
```
```
<div class="row">
  <div class="left">基礎數據</div>

  <div class="right">
    <Select />
    <Select />
  </div>
</div>
```
```
.row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.right {
  display: flex;
  gap: 8px;
}
```

關鍵其實只有 兩個 CSS 機制在運作：

```
1️⃣ flex 讓元素變成一條「水平排列的彈性盒子」
2️⃣ justify-content: space-between 把左右元素推到兩端
```
我們一步一步拆。

1️⃣ .row 變成 flex container

```
.row {
  display: flex;
}
```

這一行會讓 .row 的 子元素：

```
.left

.right
```

變成 flex items，排列方式從原本的：

```
block
↓
上下排列
```
變成：

```
flex
↓
左右排列
```
效果：
```
[ left ] [ right ]
```