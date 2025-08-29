用eventBus傳資料

* event 傳資料
```
// 將 teachersQuotaData 通過 EventBus 傳遞給 HiTeachQuotaOverview.vue
   if (this.$EventBus) {
          this.$EventBus.$emit('update-teachers-quota-data', this.teachersQuotaData);
   }
```
* 監聽 event 收資料

```
// 監聽 EventBus 事件，接收從 Product.vue 傳來的 teachersQuotaData
    if (this.$EventBus) {
      this.$EventBus.$on('update-teachers-quota-data', (data) => {
        console.log('接收到 teachersQuotaData:', data);
        this.quotaData = data;
      });
    }
    
    // 如果沒有 quotaData，則呼叫 API 獲取
    if (!this.quotaData) {
      this.getTeachersQuota(); // 取得授權服務(service), 和授權教師(techers)
    }
```

* 註消 eventBus 的監聽組件
```
beforeDestroy() {
    // 重點是這裡的清理
    if (this.$EventBus) {
      this.$EventBus.$off('switch-to-quota-tab', this.handleQuotaTab)
      this.$EventBus.$off('switch-to-auth-overview-tab', this.handleAuthOverview)
    }
  },
```