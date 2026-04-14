### 現在筆電常見解析度, 比例

* [現在筆電常見解析度, 比例](https://github.com/daniel-qa/Vue/wiki/%E7%8F%BE%E5%9C%A8%E7%AD%86%E9%9B%BB%E5%B8%B8%E8%A6%8B%E8%A7%A3%E6%9E%90%E5%BA%A6,-%E6%AF%94%E4%BE%8B)

* [流體設計(Fluid Design)](https://github.com/daniel-qa/Vue/wiki/%E6%B5%81%E9%AB%94%E8%A8%AD%E8%A8%88(Fluid-Design))

* 流體方法（自動適應）

```
<template>
  <div class="card">
    <h2>標題</h2>
    <p>內容</p>
  </div>
</template>

<style scoped>
.card {
  width: clamp(320px, 90%, 1200px);  /* 最小320，最大1200，佔90%寬度 */
  padding: clamp(10px, 5vw, 40px);   /* 補齊：10px ~ 40px，自動跟著螢幕調整 */
  font-size: clamp(14px, 2.5vw, 20px); /* 字體大小跟著螢幕變 */
  margin: 0 auto;
}
</style>
```

* 敏感度對比

clamp(24px, 5vw, 48px) 的含義：

```
5vw 部分 = 「敏感度」
├─ 螢幕 320px  → 5vw = 16px   ← 會用最小值 24px（clamp 限住）
├─ 螢幕 1000px → 5vw = 50px   ← 會用最大值 48px（clamp 限住）
└─ 螢幕 480px  → 5vw = 24px   ← 自由範圍內，隨螢幕變
```

結論：5vw 的「敏感度」被 clamp 的 min/max「馴服」了


