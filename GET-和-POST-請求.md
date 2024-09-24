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
