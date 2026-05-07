
* EX

```
// 將 range 縮小為只涵蓋第一個字元，避免 deleteContents 刪除整個選取
const firstCharRange = selection.getRangeAt(0).cloneRange() // 取得選取的第一個字
firstCharRange.collapse(true)                               // 
firstCharRange.setEnd(firstCharRange.startContainer, firstCharRange.startOffset + 1)
firstCharRange._firstChar = firstChar
savedRange = firstCharRange
```



***

瀏覽器底層 DOM APISelection API


**取得使用者目前選取的內容**


包含：

```
游標位置
反白範圍
選取方向
```

* **取得 Selection**
```
const selection = window.getSelection()
```

常用屬性

```
selection.anchorNode
selection.anchorOffset

selection.focusNode
selection.focusOffset
```