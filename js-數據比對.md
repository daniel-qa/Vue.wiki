# js 數據比對


假設有 ref 和 reactive 的數據如下:

```
const refObj = ref({ name: 'paul' });
const reactiveObj = reactive({ name: 'paul' });
```



* 進行的比較分析：

| 比較條件                     | 結果  | 解釋                                                       |
|----------------------------|-------|----------------------------------------------------------|
| refObj.value === reactiveObj.value | 錯誤  | reactiveObj 沒有 .value，會導致執行錯誤。                 |
| refObj.value === reactiveObj | false | refObj.value 是普通對象，reactiveObj 是代理對象，引用不同。 |
| refObj === reactiveObj      | false | refObj 和 reactiveObj 是不同的響應式類型，引用不同。         |
