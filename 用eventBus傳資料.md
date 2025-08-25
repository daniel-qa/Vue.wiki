用eventBus傳資料


```
// 將 teachersQuotaData 通過 EventBus 傳遞給 HiTeachQuotaOverview.vue
   if (this.$EventBus) {
          this.$EventBus.$emit('update-teachers-quota-data', this.teachersQuotaData);
   }
```