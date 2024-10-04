# GET 和 POST 請求

这里是一个简单的 GET 和 POST 请求的示例:

## GET 请求 示例

javascript
```
axios.get('/api/userdatas', { params: data })
    .then(response => {
        console.log(response.data);
    });
```

## POST 请求 示例
javascript
```
axios.post('/api/userdatas', data)
    .then(response => {
        console.log(response.data);
    });
```
***

# [Axios](https://hackmd.io/@joe94113/ryIz7frKF) 

`Axios` 是一个基于 Promise 的 HTTP 客户端，用于浏览器和 Node.js。它提供了一种易于使用的方式来发送 HTTP 请求。

* 安装
```
npm install axios
```

axios是一種HTTP的請求工具，也是Vue的作者尤雨溪推薦使用，比起ajax更為輕量，跟 fetch 一樣使用 promise物件，卻不限至瀏覽器，只需要短短幾行程式碼即可，寫法更加直覺，以下為官方表明特點。

```
從瀏覽器發出 XMLHttpRequests
可以從 node.js 發出 http 請求
支持 Promise API
攔截請求和響應
轉換請求和響應數據
取消請求
JSON 數據的自動轉換
客戶端支持防止 XSRF
```

* 引入CDN

```
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```
## axios基本用法

* axios get方法

沒有參數時get請求

```
axios.get('https://example.com') // 放入要發出get請求網址
  .then(function (response) {
    // 當請求成功時
    console.log(response);
  })
  .catch(function (error) {
    // 請求失敗時
    console.log(error);
  })
  .then(function () {
    // 總是執行
  });
```

* 有參數
```
axios.get('https://example.com', {
    params: {
      ID: 123
    }
}) // 幫你組合成https://example.com?ID=123
  .then(function (response) {
    // 當請求成功時
    console.log(response);
  })
  .catch(function (error) {
    // 請求失敗時
    console.log(error);
  })
  .then(function () {
    // 總是執行
  });
```

* axios post方法

使用post請求，傳送name和eamil資料

```
axios.post('/signup', {
    name: 'Joe',
    email: 'joe94113@gmail.com'
  })
  .then(function (response) {
    console.log(response);
  })
  .catch(function (error) {
    console.log(error);
});
```

當然除了get，post之外還有其他HTTP請求可以使用，使用方式也是大同小異，就是路由以及HTTP method的改變而已。
