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

## 安装

你可以通过 npm 或 yarn 安装 Axios：

```bash
npm install axios
