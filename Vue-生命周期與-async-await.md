Vue 生命周期與 async/await


在 Vue 2 的生命周期中：

* **created(), mounted() 等：只能用 Promise 鏈式或直接調用**

* 普通 methods：可以用 async/await

* Vue 3：生命周期可以用 async/await
