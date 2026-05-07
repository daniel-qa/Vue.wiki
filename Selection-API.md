
* EX

```
// 將 range 縮小為只涵蓋第一個字元，避免 deleteContents 刪除整個選取
const firstCharRange = selection.getRangeAt(0).cloneRange() // 取得選取的第一個字
firstCharRange.collapse(true)                               // 把游標移到開始位置( Select start )
firstCharRange.setEnd(firstCharRange.startContainer, firstCharRange.startOffset + 1)   // 把選取範圍的「結尾」往後推一個位置
firstCharRange._firstChar = firstChar
savedRange = firstCharRange
```

* **collapse(true) 的意思是把「選取範圍」縮成一個點。**  [#](https://developer.mozilla.org/en-US/docs/Web/API/Range/collapse)

想像你在 Word 裡用滑鼠拖曳選了一段文字：

```
你好世界，這是測試文字。
    ^^^^^^^^^^^^
```
    你選了這一段

這個選取範圍有起點和終點。

**collapse(true) 就是說：「把這個選取範圍縮成只剩起點那個游標位置」**

```
你好世界，這是測試文字。
    |
    游標在這，沒有選任何東西
```
**true = 縮到起點**

**false = 縮到終點**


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