# 加不加 const 的差異

## 為什麼需要 const：

**1. 在 setup 中，使用 const 可以確保該變數不會被重新賦值，並且它與響應式系統兼容。**

**2. setup 中的變數如果不加 const 或 let，會成為全域變數，這是 Vue 不推薦的做法。**


***

## 会导致的问题

### 1 .未定义变量报错：

**JavaScript 中，未使用 var、let 或 const 声明的变量，会被默认声明为全局变量（严格模式下会报错）。**

如果代码运行在严格模式（Vue 默认开启严格模式），这会直接导致 ReferenceError。

### 2 .变量污染风险：

如果变量被意外声明为全局变量（非严格模式），容易被其他地方的代码覆盖，造成难以发现的 bug。

### 3 .代码可读性差：

明确声明变量（const 或 let）可以让代码更加规范，便于维护。不加声明的变量容易让开发者误解为已有变量


* 範例

```
// 计算属性：根据关键字过滤列表
const filteredItems = computed(() => {
  return items.value.filter((item) => item.includes(query.value));
});
```
