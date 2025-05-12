# ref 的複製

先宣告，再複製(加入)值

```
// 原始物件
const message = {
  msgType: 'mail',         // 發送類型
  selType: 'batch',        // 挑選方式
  theme: 'Important Update',  // 主題
  subject: 'Subject',      // 標題
  content: 'Message Content', // 內容
  searchContent: ['keyword1', 'keyword2'], // 搜尋關鍵字
  sendTime: '2025-05-12T10:00:00', // 發送時間
  deliveryTime: 1683888000    // 發送時間的 UNIX 時間戳
};

// 定義 form 物件
const form = ref({});

// 複製 message 物件的屬性到 form 物件
form.value = { ...message };

console.log(form.value);
```

## 淺拷貝

```
const form = ref({
  msgType: '',
  selType: '',
  theme: '',
  subject: '',
  content: '',
  searchContent: [],
  sendTime: '',
  deliveryTime: null
});

const message = {
  msgType: 'mail',
  selType: 'batch',
  theme: 'Important Update',
  subject: 'Subject',
  content: 'Message Content',
  searchContent: ['keyword1', 'keyword2'],
  sendTime: '2025-05-12T10:00:00',
  deliveryTime: 1683888000,
  extraField: 'I should not be here!' // 👈 不應該被加進 form
};

// ✅ 只更新 form 裡已有的欄位
Object.keys(form.value).forEach(key => {
  if (message.hasOwnProperty(key)) {
    form.value[key] = message[key];
  }
});

console.log(form.value);
```