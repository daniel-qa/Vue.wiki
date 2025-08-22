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

### 3. 如果需要錯誤處理：


```
// 使用 .catch()
this.getTeacherCount(serviceId)
    .then(count => {
        this.assignedTeacherCount = count;
    })
    .catch(error => {
        console.error('發生錯誤:', error);
    });

// 或使用 async/await 的 try/catch
async updateHiTeachQuotaProduct() {
    try {
        if (serviceId) {
            this.assignedTeacherCount = await this.getTeacherCount(serviceId);
        }
    } catch (error) {
        console.error('發生錯誤:', error);
    }
}
```
**建議使用 async/await 寫法，因為它更簡潔易讀，特別是在處理多個異步操作時。**


