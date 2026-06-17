## Vue + JavaScript 開發 Map

### 0. [軟體架構與程式分析](https://github.com/daniel-qa/Vue/wiki/%E8%BB%9F%E9%AB%94%E6%9E%B6%E6%A7%8B%E8%88%87%E7%A8%8B%E5%BC%8F%E5%88%86%E6%9E%90)

### 1. 語言基礎

* **變數與作用域**
  - var / let / const (ES6)
  - 區塊作用域 vs 函式作用域

* **資料型別**
  - 基本型別 (string, number, boolean, null, undefined, symbol, bigint)
   
   - **String (字串) 進階處理**

   - -  [Unicode 支援與轉義序列](https://github.com/daniel-qa/Vue/wiki/Unicode-%E6%94%AF%E6%8F%B4%E8%88%87%E8%BD%89%E7%BE%A9%E5%BA%8F%E5%88%97)

   - - 二進位資料流處理 (Uint8Array, ArrayBuffer)

   - - 文字編碼與解碼 (TextDecoder, TextEncoder, UTF-8)

   - - [Hex (十六進位) 字串與 Byte 陣列轉換](https://github.com/daniel-qa/Vue/wiki/Hex-(%E5%8D%81%E5%85%AD%E9%80%B2%E4%BD%8D)-%E5%AD%97%E4%B8%B2%E8%88%87-Byte-%E9%99%A3%E5%88%97%E8%BD%89%E6%8F%9B)


* **物件 / 陣列**
  - 物件屬性存取 → Vue props 綁定時常用
   
  - [Array 數據操作](https://github.com/daniel-qa/Vue/wiki/Array)

  - [Object數據操作](https://github.com/daniel-qa/Vue/wiki/Object%E6%95%B8%E6%93%9A%E6%93%8D%E4%BD%9C)

* **運算子**

  - [邏輯運算子](https://github.com/daniel-qa/Vue/wiki/%E9%82%8F%E8%BC%AF%E9%81%8B%E7%AE%97%E5%AD%90)
   
  - [算術、比較、邏輯](https://github.com/daniel-qa/Vue/wiki/%E7%AE%97%E8%A1%93%E3%80%81%E6%AF%94%E8%BC%83%E3%80%81%E9%82%8F%E8%BC%AF)
  - [展開運算子 ...](https://github.com/daniel-qa/Vue/wiki/%E5%B1%95%E9%96%8B%E9%81%8B%E7%AE%97%E5%AD%90-...) → 常用於 Vue props 傳遞、合併物件
  - 三元運算子 → Vue :class、:style 常搭配

```
運算子 (Operators)
    ├─ 算術運算子 (+ - * / %)
    ├─ 比較運算子 (== === != > <)
    ├─ 邏輯運算子 (! && ||)
    ├─ 位元運算子 (& | ^ << >>)
    ├─ 條件運算子 (?: 三元運算子)
    ├─ 展開 / 剩餘運算子 (...spread / ...rest)
    └─ 型別轉換運算子技巧 (!!, +value, Boolean(value))
```

---

### 2. 函式與結構 (邏輯核心)

* **函式**
  - 傳統函式 vs 箭頭函式 ()=>{}
  - 剩餘參數 (...args) / 展開運算子
  - 回呼函式 (callback) → Vue 事件回調

* **解構賦值**
  - 陣列解構 → const [a, b] = arr
  - 物件解構 → const { name } = obj
  - Vue 常見場景：從 props 或 store 解構資料

---

### 3. 非同步處理

* [Promise](https://github.com/daniel-qa/Vue/wiki/Promise-%E7%9A%84%E7%89%B9%E9%BB%9E)

* [async / await](https://github.com/daniel-qa/Vue/wiki/async---await) 

* 瀏覽器網絡通訊 API (Web APIs for Networking)

  - [XMLHttpRequest (傳統 XHR 物件、Axios 的瀏覽器端底層實作)](https://github.com/daniel-qa/Vue/wiki/XMLHttpRequest-(%E5%82%B3%E7%B5%B1-XHR-%E7%89%A9%E4%BB%B6%E3%80%81Axios-%E7%9A%84%E7%80%8F%E8%A6%BD%E5%99%A8%E7%AB%AF%E5%BA%95%E5%B1%A4%E5%AF%A6%E4%BD%9C))

  - Fetch API (現代瀏覽器內建、基於 Promise 的 API)

* **Vue 常見場景**
  
  - [串接後端API](https://github.com/daniel-qa/Vue/wiki/%E4%B8%B2%E6%8E%A5%E5%BE%8C%E7%AB%AF-API)
   
  - [API 請求 (axios)](https://github.com/daniel-qa/Vue/wiki/API-%E8%AB%8B%E6%B1%82)
  - 組件初始化 onMounted(async ()=>{})

---

### 4. 模組化

* ES Modules
  - import / export (ES6)

* **Vue 常見場景**
  - 匯入組件、工具函式
  - [Vue Router 設定](https://github.com/daniel-qa/Vue/wiki/Vue-Router-%E8%A8%AD%E5%AE%9A)

---

### 5. 物件導向 & 擴充

* Class (ES6)
* 原型 / 繼承

* **Vue 常見場景**
  - 建立服務物件 (API Adapter, Data Model)
  - 封裝可重用邏輯 (class + Vue composition API)

---

### 6. Vue 特化整合

* **父子元件通訊（Props down / Events up）**

  [**$emit**](https://github.com/daniel-qa/Vue/wiki/$emit)


* [**狀態管理 (Vuex)**](https://github.com/daniel-qa/Vue/wiki/%E7%8B%80%E6%85%8B%E7%AE%A1%E7%90%86)

* [**$refs 取得元件高度**](https://github.com/daniel-qa/Vue/wiki/$refs-%E5%8F%96%E5%BE%97%E5%85%83%E4%BB%B6%E9%AB%98%E5%BA%A6)

* [**$nextTick**](https://github.com/daniel-qa/Vue/wiki/$nextTick)

* **強制刷新**
  - [**使用 :key 重新掛載組件**](https://github.com/daniel-qa/Vue/wiki/%E4%BD%BF%E7%94%A8-:key-%E9%87%8D%E6%96%B0%E6%8E%9B%E8%BC%89%E7%B5%84%E4%BB%B6)

  - ```this.$forceUpdate()```  // Vue 2 / Vue 3 Options API 可用

* [**響應式 (Reactivity)**](https://github.com/daniel-qa/Vue/wiki/%E9%9F%BF%E6%87%89%E5%BC%8F-(Reactivity))
  - [this.$set / Vue.set](https://github.com/daniel-qa/Vue/wiki/this.$set---Vue.set%5D) → 新增屬性保持響應式
  - ref / reactive / computed / watch (Vue 3 API)
  - 對應 JS 概念：物件/陣列的淺拷貝 vs 深拷貝


* **條件與迴圈渲染**
  - [Vue: v-if / v-for](https://github.com/daniel-qa/Vue/wiki/Vue:-v%E2%80%90if---v%E2%80%90for)
  - JS: filter / map / for...of

* **事件處理**
  - Vue: @click / @input
  - JS: 函式、事件物件 (event.target.value)

* **[樣式綁定](https://github.com/daniel-qa/Vue/wiki/Vue-%E7%89%B9%E5%8C%96%E6%95%B4%E5%90%88%E2%80%90%E6%A8%A3%E5%BC%8F%E7%B6%81%E5%AE%9A)**
  - Vue: :class / :style
  - JS: 三元運算子、展開運算子

* **全局 / 原型方法**
  - Vue 2: [`Vue.prototype.$xxx`](https://github.com/daniel-qa/Vue/wiki/Vue2-%E5%8E%9F%E5%9E%8B%E9%8D%8A%E6%96%B9%E6%B3%95) → 子組件使用 `this.$xxx`
  - Vue 3: `app.config.globalProperties.$xxx` / `provide/inject` → 全局可訪問
  - 用途：跨組件共用資料或方法、注入工具函式、配置物件

* [**除錯與開發輔助工具**](https://github.com/daniel-qa/Vue/wiki/%E9%99%A4%E9%8C%AF%E8%88%87%E9%96%8B%E7%99%BC%E8%BC%94%E5%8A%A9%E5%B7%A5%E5%85%B7)
  
  
---


### 7 . [**樣式與 UI 控制 (CSS / Vue 整合)**](https://github.com/daniel-qa/Vue/wiki/%E6%A8%A3%E5%BC%8F%E8%88%87-UI-%E6%8E%A7%E5%88%B6-(CSS---Vue-%E6%95%B4%E5%90%88))

* [**Web Layout (網頁排版)**](https://github.com/daniel-qa/Vue/wiki/Web-Layout-(%E7%B6%B2%E9%A0%81%E6%8E%92%E7%89%88))

* [**Responsive Web Design（RWD）**](https://github.com/daniel-qa/Vue/wiki/Responsive-Web-Design%EF%BC%88RWD%EF%BC%89) 

* [**Flexbox**](https://github.com/daniel-qa/Vue/wiki/Flexbox)

Flexbox (彈性盒子) 用於網頁排版佈局

* [**拖曳/排序元件**](https://github.com/daniel-qa/Vue/wiki/%E6%8B%96%E6%9B%B3-%E6%8E%92%E5%BA%8F%E5%85%83%E4%BB%B6)
 
 Vue.Draggable

### 8. 瀏覽器運行機制與底層控制 [#](https://developer.mozilla.org/en-US/docs/Web/API)

* DOM 與編輯器底層 API

> - DOM API

> - [Selection API](https://github.com/daniel-qa/Vue/wiki/Selection-API)

> - Range API

> - contenteditable

> - Text Node

> - MutationObserver


* DOM 事件模型

> - 事件冒泡（Event Bubbling）

> - 事件捕獲（Event Capturing）

> - [預設行為攔截（e.preventDefault()）](https://github.com/daniel-qa/Vue/wiki/%E9%A0%90%E8%A8%AD%E8%A1%8C%E7%82%BA%E6%94%94%E6%88%AA%EF%BC%88e.preventDefault()%EF%BC%89)

> - 事件委託（Event Delegation）

* [瀏覽器存儲](https://github.com/daniel-qa/Vue/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E5%AD%98%E5%84%B2)

> - LocalStorage

> - Cookie

* 渲染原理

> - 為什麼需要 this.$nextTick