# ElMessageBox

* **基本語法**


ElMessageBox 會阻斷式對話框（需使用者操作）

```
ElMessageBox.confirm(message, title?, options?)
  .then(() => {
    // 使用者按下「確認」後會執行這段
  })
  .catch(() => {
    // 使用者按下「取消」或關閉視窗時會執行這段
  });

```
