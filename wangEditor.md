👉 wangEditor v4 官方文檔( for Vue2 )： [🌐](https://www.wangeditor.com/v4/)

[**demo**](https://codepen.io/collection/DNmPQV)


* ex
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