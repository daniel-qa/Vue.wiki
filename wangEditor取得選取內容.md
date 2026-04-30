### 如何捕捉選取事件並處理

* **真正偵測選取的地方**

```
editorElem.addEventListener('mouseup', handleSelection)
editorElem.addEventListener('keyup', handleSelection)
```

綁在編輯器容器上的 mouseup / keyup，用戶拖曳選取文字放開滑鼠或用鍵盤 Shift 選取時觸發。

* 1 .在 mounted 的，在 initEditor，綁定

```
  mounted() {
    this.initEditor()
    this._closeOnOutsideClick = (e) => {
      if (!this.popoverVisible) return
      const popover = this.$el.querySelector('.phonic-popover')
      if (popover && !popover.contains(e.target)) {
        this.closePopover()
      }
    }
    document.addEventListener('mousedown', this._closeOnOutsideClick)
  },
```
**initEditor()**

```
    initEditor() {
      const editor = new E(this.$refs.editor)
      
      editor.config.onchange = (html) => {
        this.content = html
      }
      
      editor.config.uploadImgShowBase64 = true
      
      this.$editorTools.initMyEditor(editor, this)
      
      editor.create()
      this.editor = editor
      
      // 監聽選取事件（注音模式下自動取得第一個字）
      this.addSelectionListener()
    },
```


```
initEditor() {
  // 建立 wangEditor 編輯器實例，綁定至 DOM ref
  const editor = new E(this.$refs.editor)
  
  // 監聽內容變更，同步更新 content 資料
  editor.config.onchange = (html) => {
    this.content = html
  }
  
  // 啟用圖片以 Base64 格式上傳（不需後端接口）
  editor.config.uploadImgShowBase64 = true
  
  // 套用自訂編輯器工具設定（toolbar、選單等）
  this.$editorTools.initMyEditor(editor, this)
  
  // 初始化並掛載編輯器至 DOM
  editor.create()
  
  // 將編輯器實例存入 data，供其他方法存取
  this.editor = editor
  
  // 註冊文字選取事件監聽（注音模式下自動擷取第一個字）
  this.addSelectionListener()
},
```

***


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