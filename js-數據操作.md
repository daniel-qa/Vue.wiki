# js 數據操作

[#](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Guide)

## [Defensive(防呆)](https://github.com/daniel-qa/Vue/wiki/Defensive)

## [Object](https://github.com/daniel-qa/Vue/wiki/Object)

## [Ref Object 的複製](https://github.com/daniel-qa/Vue/wiki/ref-%E7%9A%84%E8%A4%87%E8%A3%BD)

## [filter 方法](https://github.com/daniel-qa/Vue/wiki/filter-%E6%96%B9%E6%B3%95)

## [js 時間](https://github.com/daniel-qa/Vue/wiki/js-%E6%99%82%E9%96%93)

## [使用 WEB API 的 sessionStorage 儲存](https://github.com/daniel-qa/Vue/wiki/%E4%BD%BF%E7%94%A8-WEB-API-%E7%9A%84-sessionStorage-%E5%84%B2%E5%AD%98)

## [Vue3 數據](https://github.com/daniel-qa/Vue/wiki/Vue3-%E6%95%B8%E6%93%9A)

## [json字串序列化](https://github.com/daniel-qa/Vue/wiki/json%E5%AD%97%E4%B8%B2%E5%BA%8F%E5%88%97%E5%8C%96)

## [Map](https://github.com/daniel-qa/Vue/wiki/JS_Map)

## [Array](https://github.com/daniel-qa/Vue/wiki/Array) 



## [js Loop: For Of](https://github.com/daniel-qa/Vue/wiki/js-%E7%9A%84-For_Of)

## [三元運算式](https://github.com/daniel-qa/Vue/wiki/%E4%B8%89%E5%85%83%E9%81%8B%E7%AE%97%E5%BC%8F)

## [js 常見邏輯運算符](https://github.com/daniel-qa/Vue/wiki/jS-%E5%B8%B8%E8%A6%8B%E9%82%8F%E8%BC%AF%E9%81%8B%E7%AE%97%E7%AC%A6)

## [js 數據比對](https://github.com/daniel-qa/Vue/wiki/js-%E6%95%B8%E6%93%9A%E6%AF%94%E5%B0%8D)

## [簡單字串處理](https://github.com/daniel-qa/Vue/wiki/%E7%B0%A1%E5%96%AE%E5%AD%97%E4%B8%B2%E8%99%95%E7%90%86)

* [正則運算式](https://github.com/daniel-qa/Vue/wiki/%E6%AD%A3%E5%89%87%E9%81%8B%E7%AE%97%E5%BC%8F)

***

## Ref 變數類型

| 初始值            | 內部值型態 (`typeof`) | 例子                          |
|-------------------|-----------------------|-------------------------------|
| 數字 (number)     | `"number"`            | `const num = ref(0);`         |
| 字串 (string)     | `"string"`            | `const text = ref("hello");`  |
| 布林值 (boolean)  | `"boolean"`           | `const isTrue = ref(false);`  |
| 陣列 (array)      | `"object"`            | `const list = ref([]);`       |
| 物件 (object)     | `"object"`            | `const obj = ref({});`        |
| `null`            | `"object"`            | `const nullable = ref(null);` |
| 未定義 (undefined)| `"undefined"`         | `const undef = ref(undefined);` |
