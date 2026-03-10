**transfer 的意思是**「傳送、轉移」**。**

在 iView/ViewUI 的組件中，transfer 控制的是下拉層（日曆面板）要渲染到哪裡：

```
transfer="true"（預設）
```

把日曆面板轉移到 body 的最底部渲染

好處是不會被父容器的 overflow: hidden 或 z-index 影響

適合一般頁面使用

```
:transfer="false"
```
日曆面板就渲染在組件本身的位置，不轉移

適合全螢幕模式，因為不會被全螢幕層蓋住

你可以想像成：

```
transfer="true" → 把日曆「搬家」到 body 下
:transfer="false" → 日曆就待在原地不動
```
全螢幕模式下，日曆搬到 body 後反而被全螢幕元素蓋住，所以要讓它「待在原地」才能正常顯示。