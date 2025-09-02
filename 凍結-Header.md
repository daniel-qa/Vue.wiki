凍結 Header
```
<div class="auth-tab-wrap sticky-header">
```
* css 設定

```
/* 基础 sticky 设置 */
.sticky-header {
  position: sticky;
  top: 0;
  z-index: 1000;
  background-color: var(--bg-color, #fff);
}
```

* 註解版

```
/* 基础 sticky 设置 */
.sticky-header {
  /* 粘性定位：滚动时元素会"粘"在指定位置 */
  position: sticky;
  
  /* 距离容器顶部 0px 的位置开始粘性定位 */
  top: 0;
  
  /* 层级索引：确保元素显示在其他元素之上 */
  z-index: 1000;
  
  /* 背景色：使用CSS变量，fallback为白色 */
  /* var(--bg-color, #fff) = 优先使用--bg-color变量，如果未定义则使用#fff */
  background-color: var(--bg-color, #fff);
}
```