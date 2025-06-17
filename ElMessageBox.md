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

## 範例

```
ElMessageBox.confirm(
  '此操作將無法復原，確定要發送嗎？',
  '不可逆操作',
  {
    type: 'error',
    confirmButtonText: '我已確認，繼續發送',
    cancelButtonText: '取消',
    customClass: 'reverse-btn-order'
  }
)
  .then(() => {
    // 使用者按下「確認」
    console.log('已確認，開始發送！');
    // TODO: 執行發送動作
  })
  .catch(() => {
    // 使用者按下「取消」或關閉視窗
    console.log('取消發送');
    return;  // 一般會中斷程序
  });
```

```
<style scoped>
:deep(.reverse-btn-order .el-message-box__btns) {
  flex-direction: row-reverse;
}
</style>
```