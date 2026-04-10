👉 wangEditor v4 官方文檔( for Vue2 )： [🌐](https://www.wangeditor.com/v4/)

[**demo**](https://codepen.io/collection/DNmPQV)


* ex

```
const editor = new E(this.$refs.testEditor) // 建立 editor 並綁定 DOM

editor.config.height = 300 // 設定編輯器高度

editor.config.uploadImgShowBase64 = true // 圖片使用 base64（測試模式）

editor.config.placeholder = '測試編輯器...' // 空白提示文字

this.$editorTools.initMyEditor(editor, this) // 初始化自訂 editor 工具

editor.create() // 建立並渲染 editor

this.editor = editor // 保存 editor instance

editor.txt.html('<p>🧪 測試編輯器</p>') // 設定初始內容
```

```
const editor = new E(this.$refs.testEditor)  // 建立 editor 並綁定 DOM
editor.config.height = 300
editor.config.uploadImgShowBase64 = true
editor.config.placeholder = '測試編輯器...'
this.$editorTools.initMyEditor(editor, this)
editor.create()
this.editor = editor
editor.txt.html('<p>🧪 測試編輯器</p>')
```