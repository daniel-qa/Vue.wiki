Vue2 的對話框


```
handleAuthModeChange(mode) {
  // 跳出確認對話框
  this.$confirm(
    this.$t('auth.confirmChangeMode'),   // 內容訊息
    this.$t('common.confirmTitle'),      // 標題
    {
      confirmButtonText: this.$t('common.confirm'),
      cancelButtonText: this.$t('common.cancel'),
      type: 'warning'
    }
  )
    .then(() => {
      // 使用者按下「確認」
      if (mode === 'auto') {
        const canUse = this.avaliable - this.allocated;

        if (canUse === 0 || this.unauthorizedTeachers.length > canUse) {
          this.$message.error(this.$t('auth.insufficientAuth'));
          this.$nextTick(() => {
            this.authMode = 'manual';
          });
          return;
        }

        // 執行自動授權邏輯
        this.executeAutoAuthorization();
      } else if (mode === 'manual') {
        // 執行手動授權模式
        this.handleManualMode();
      }
    })
    .catch(() => {
      // 使用者按下「取消」
      this.$message.info(this.$t('common.operationCancelled'));
      // 回復原本狀態
      this.$nextTick(() => {
        this.authMode = this.authMode === 'auto' ? 'manual' : 'auto';
      });
    });
}
```

* **補充小重點：**

this.$confirm() 是 Element UI 提供的 全域方法，回傳一個 Promise。

.then() → 點「確認」

.catch() → 點「取消」或關閉視窗
