# axios 非同步和同步

在 Vue 3 中使用 Axios 進行 POST 請求時，預設是非同步的。如果要同步操作，通常需要等待 async/await 來確保順序執行。以下是最簡單的範例。

## 1. 非同步 (Promise) 方式

這是最常見的寫法，**使用 .then() 和 .catch() 處理請求**。

```
<template>
  <el-button @click="postData">發送非同步請求</el-button>
</template>

<script setup>
import axios from 'axios';

const postData = () => {
  axios.post('/api/example', { name: 'John Doe' })
    .then(response => {
      console.log('非同步回應：', response.data);
    })
    .catch(error => {
      console.error('發生錯誤：', error);
    });
};
</script>
```
## 2. 同步 (async/await) 方式

這種方式讓程式碼看起來像同步操作，但仍然是非同步執行的。

```
<template>
  <el-button @click="postData">發送同步風格請求</el-button>
</template>

<script setup>
import axios from 'axios';

const postData = async () => {
  try {
    const response = await axios.post('/api/example', { name: 'Jane Doe' });
    console.log('同步風格回應：', response.data);
  } catch (error) {
    console.error('發生錯誤：', error);
  }
};
</script>
```