# javaScript 的數據觀念


在 JavaScript 裡，參數不是自動幫你處理的，所以：

「**你怎麼傳，函式就怎麼收；你不傳，它就 undefined，出錯了也不會幫你擋。**」

也就是說 —— **參數的驗證、預設值、資料類型通通要你自己負責。**


* 參數預設值

```
const fetchMsgHistory = async (requestData = {}) => {
  console.log(requestData); // 就算你什麼都沒傳進來，也會是 {}
};
```