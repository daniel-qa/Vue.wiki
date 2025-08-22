接收api的方式


### 1 .基礎 Promise 寫法：

函式後面加 **.then( 接收值 )**

```
this.getTeacherCount(serviceId).then(count => {
    this.assignedTeacherCount = count;
});
```