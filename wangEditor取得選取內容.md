### 如何捕捉選取事件並處理


```
用戶操作（拖曳/Shift+方向鍵）
    ↓
mouseup / keyup 事件觸發
    ↓
setTimeout 50ms 延遲
    ↓
檢查 isZhuyinMode && !isSelectionEmpty
    ↓
editor.selection.getSelectionText()  ← 這裡取得選取文字
    ↓
取得第一個字元 & Unicode
    ↓
await lookupPhonic(firstChar)  ← 查詢注音
    ↓
顯示候選浮層

```

***

* 1 .初始化階段（mounted 生命週期）

```
mounted() {
    this.initEditor()
    // 註冊外部點擊關閉浮層的監聽器
    this._closeOnOutsideClick = (e) => {
      if (!this.popoverVisible) return
      const popover = this.$el.querySelector('.phonic-popover')
      if (popover && !popover.contains(e.target)) {
        this.closePopover()
      }
    }
    document.addEventListener('mousedown', this._closeOnOutsideClick)
}
```
### wangEditor取得選取內容

* 1 .檢查是否有選取內容

```
const isSelectEmpty = editor.selection.isSelectionEmpty()
```
回傳 true：沒有選取任何內容

回傳 false：有選取內容

* 2 . 取得選取的文字

```
const selectText = editor.selection.getSelectionText()
```

回傳純文字內容（不含 HTML 標籤）

3. 取得選取的 DOM 元素

```
const selectDom = editor.selection.getSelectionStartElem()
```
回傳 wangEditor 包裝的 DOM 元素物件


可透過 .elems[0] 取得原生 DOM 元素

可透過 .localName 取得標籤名稱