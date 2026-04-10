👉 wangEditor v4 官方文檔( for Vue2 )： [🌐](https://www.wangeditor.com/v4/)

[**demo**](https://codepen.io/collection/DNmPQV)


* ex

```
const editor = new E(this.$refs.testEditor) // 建立 editor 並綁定 DOM
editor.config.height = 300                  // 設定編輯器高度
editor.config.uploadImgShowBase64 = true    // 圖片使用 base64（測試模式）
editor.config.placeholder = '測試編輯器...'  // 空白提示文字
this.$editorTools.initMyEditor(editor, this) // 初始化自訂 editor 工具
editor.create()                              // 建立並渲染 editor
this.editor = editor                         // 保存 editor instance
editor.txt.html('<p>🧪 測試編輯器</p>')       // 設定初始內容
```

最基本儲存（只存內容）
```
{
  content: "<p>使用者輸入的 HTML 內容</p>"
}
```
獲取方式：

```
const htmlContent = this.editor.txt.html()  // HTML 格式
const textContent = this.editor.txt.text()  // 純文字格式
```
