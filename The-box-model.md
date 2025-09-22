請直接複製以下 Markdown 格式的內容，貼上到您需要的地方。

---

### **CSS `box-sizing`**

#### **概念**
`box-sizing` 是一個 CSS 屬性，用來控制元素的**寬度**（width）和**高度**（height）的計算方式。它決定了 `width` 和 `height` 的值是否包含：

* 內容區域（content）
* 內距（padding）
* 邊框（border）

---

#### **屬性值**

1.  **`content-box`**（預設值）
    * **寬度/高度**只包含**內容**，不包含 `padding` 和 `border`。
    * **實際渲染寬度** = `content` 寬度 + `padding` + `border`
    * 這可能導致元素的實際大小**超過**設定值。

2.  **`border-box`**
    * **寬度/高度**包含**內容**、`padding` 和 `border`。
    * **實際渲染寬度** = `width` 設定值
    * 這個值對響應式設計非常友好，能方便地控制元素的總寬高。

3.  **`padding-box`**（較少使用）
    * **寬度/高度**包含**內容**和 `padding`，但**不包含** `border`。
    * 這個屬性值的瀏覽器支援度有限。