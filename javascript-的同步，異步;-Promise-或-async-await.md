# javascript 的同步，異步; Promise 或 async/await

## Promise 

**Promise 和 .then() 是 JavaScript 中用來處理異步操作的常見方式**。

**Promise 是一個表示異步操作最終完成（或失敗）並返回結果的對象。.then() 是 Promise 的一個方法，用來處理成功結果或錯誤。**

### 1. Promise 是什麼？

Promise 代表一個異步操作的最終完成（或失敗）及其結果。它會處於以下三個狀態之一：

1 **Pending（待定）**：初始狀態，表示 Promise 尚未完成。

2 **Resolved / Fulfilled（已解決）**：表示操作成功完成，並有結果返回。

3 **Rejected（已拒絕）**：表示操作失敗，並有錯誤返回。