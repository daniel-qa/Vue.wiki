**過濾主要分三層：**

```
貼上事件 pasteEvent
   ↓
normalizeSpacing（主要清洗）
   ↓
normalizeSafariSpaceSpans（空白修正）
   ↓
regex replace（Word / Office 污染清理）
```
👉 核心目標就三個：

1 .移除 Word / Office 垃圾 HTML

2 .修正空白（特別是 Safari + Word）

3 .保留乾淨結構 + 圖片