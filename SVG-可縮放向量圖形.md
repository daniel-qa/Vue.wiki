SVG 有自己的一套 DOM 元素：

有 fill 的，就是 svg

* **文字**

```
<text x="50" y="50" fill="black" font-size="16">Hello</text>
```

* **基本形狀**

```
<!-- 矩形 -->
<rect x="10" y="10" width="100" height="50" fill="blue" />

<!-- 圓形 -->
<circle cx="50" cy="50" r="30" fill="red" />

<!-- 橢圓 -->
<ellipse cx="50" cy="50" rx="80" ry="40" fill="green" />

<!-- 直線 -->
<line x1="0" y1="0" x2="100" y2="100" stroke="black" />

<!-- 折線 -->
<polyline points="0,0 50,50 100,0" stroke="blue" fill="none" />

<!-- 多邊形 -->
<polygon points="50,0 100,100 0,100" fill="orange" />
```