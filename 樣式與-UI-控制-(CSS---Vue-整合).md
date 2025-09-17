 樣式與 UI 控制 (CSS / Vue 整合)


**基礎樣式操作**

* 靜態 CSS

 [::after 偽元素 (Pseudo-element)](https://github.com/daniel-qa/Vue/wiki/::after-%E5%81%BD%E5%85%83%E7%B4%A0-(Pseudo%E2%80%90element))

* **內聯樣式**

[style="overflow:auto;"](https://github.com/daniel-qa/Vue/wiki/CSS:-Overflow) → 靜態 CSS

:style="{ overflow: 'auto', height: '200px' }" → Vue 綁定物件

:style="[ baseStyle, extraStyle ]" → Vue 綁定陣列

* **class 綁定**

:class="{ active: isActive }" → 條件樣式

:class="[classA, classB]" → 動態組合
