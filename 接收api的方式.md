接收api的方式


### 1 .基礎 Promise 寫法：

函式後面加 **.then( 接收值 )**

```
this.getTeacherCount(serviceId).then(count => {
    this.assignedTeacherCount = count;
});
```

### 2 .使用 async/await 寫法（更簡潔）：

直接用 await, 在函式前面加上 await

```
async updateHiTeachQuotaProduct() {
    // ... 其他代碼 ...
    if (serviceId) {
        this.assignedTeacherCount = await this.getTeacherCount(serviceId);
    }
}
```