偽元素（Pseudo-element）

**偽元素 = 用 CSS「生成出來的虛擬元素」**

它不是 HTML 裡真的存在的節點，而是瀏覽器在渲染時幫你畫出來的一個額外盒子，讓你可以多控制一層樣式。

你可以把它想成：

**沒改 HTML，卻偷偷多長出一個可以 styling 的元素。**

**最常見的兩個：::before、::after**

**它們會在元素內容的 前面 / 後面 生成一個虛擬節點。**

HTML
```
<button class="btn">送出</button>
```
CSS
```
.btn::before {
  content: "★";
  margin-right: 4px;
}
```
畫面看起來會像：

★ 送出

**但實際 DOM 根本沒有那顆星星。**