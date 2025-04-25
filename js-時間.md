# js 時間

```
 //debugger;
 // 設定發送時間  (檢查是否是未來的時間)        
 if (noticeForm.send !== 0) { // 如果不是立即發送
     const now = dayjs(); // 取得當前時間
     const sendTime = dayjs(noticeForm.send); // 將發送時間轉為 dayjs 格式

     if (sendTime.isBefore(now)) {
         ElMessage.error('預約發送時間必須是未來的時間！');
         return; // 停止執行，避免發送
     }
     else {
         requestData.value.send = noticeForm.send; // 設定發送時間
     }

 }
```