# await 是 Promise 的語法糖

你可以只選一種用：await 或 Promise.then()，但不能混用不當。

 解釋一下：

##  1. await 是 Promise 的語法糖

其實它們**本質上是一樣的東西，只是語法不同、可讀性不同：**

* 使用 **await**（建議在 **async** 函式內使用）

```
async function sendMessage() {
    const result = await doSomethingAsync();
    console.log(result);
}
```
* **使用 .then()（回調方式）**

```
function sendMessage() {
    doSomethingAsync().then(result => {
        console.log(result);
    });
}
```

可以混用，但要小心這些狀況：
❌ 不建議這樣寫（混得亂會讓程式難讀）

```
await doSomethingAsync().then(result => {
    console.log(result); // ⚠️ 這樣多此一舉
});
```
**你已經用 await 了，就不需要再 .then()。**