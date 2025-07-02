# Watch

*  **直接對變數 watch**

```
watch(teacherIds, (newList) => {
    noticeForm.target.tmid = newList
})
```

* 用函式 watch(() => xxx) 的方式監看表達式

```
// 監看變換挑選方式
watch(() => noticeForm.method, (newVal, oldVal) => {
    column3Items.value = []; // 清空接收名單
});
```