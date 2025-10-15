```
if (irsItem) {
  if (!irsItem.aprule) {
    this.$set(irsItem, 'aprule', {}) // ✅ 防止 null，確保是 reactive
  }
  this.$set(irsItem.aprule, 'irs', 'true') // ✅ 動態新增 irs 屬性
}
```
### 執行邏輯：

if (irsItem)
→ 確保你真的有找到那一筆資料。

if (!irsItem.aprule)
→ 如果 aprule 是 null 或 undefined，先幫它補上一個空物件。

this.$set(irsItem, 'aprule', {})
→ Vue 會把這個新的 aprule 屬性設成「響應式」，畫面會跟著更新。

this.$set(irsItem.aprule, 'irs', 'true')
→ 再安全地新增一個 key：irs: 'true'，同樣具備響應能力。

