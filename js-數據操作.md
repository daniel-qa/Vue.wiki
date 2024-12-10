# js 數據操作

## Map

```
items.value = result.map((area) => area.name);
```
result: 假设是一个包含多个对象的数组，每个对象都表示一个“学区”。

```
result = [
  { id: 1, name: "学区A" },
  { id: 2, name: "学区B" },
  { id: 3, name: "学区C" },
];
```

* map 方法:

**map 是 JavaScript 数组的方法，用于对数组中的每个元素执行一次指定的回调函数，并返回一个新数组。**
示例运行

* 假设 result 是以下数据：

```
result = [
  { id: 1, name: "学区A" },
  { id: 2, name: "学区B" },
  { id: 3, name: "学区C" },
];
```
执行这段代码后，items.value 的值会变成：

```
items.value = ["学区A", "学区B", "学区C"];
```
## Array 

* **push**

```
    const addSchool = (school) => {
      // 添加新的学校
      items.value.push(school.name);
      ElMessage({
        message: `已加入 ${school.name}`,
        type: "success",
      });
    };
```

### splice() 方法

**splice() 用于添加、删除或替换数组中的元素，会直接修改原数组。**


* 語法

```
array.splice(start, deleteCount, item1, item2, ...)
```

start：

起始索引，从哪里开始操作。
如果为负值，从数组末尾开始计算。

deleteCount：

要删除的元素个数。
如果为 0，则不会删除任何元素。

item1, item2, ...：

要插入的新元素（可选）。

**如果没有提供这些参数，splice 只会删除元素。**

```
items.value.splice(index, 1)
```
index 是数组中要移除的元素的索引。

1 表示只移除一个元素。

这个方法会直接修改原数组。



* 1 . 删除元素

```
const arr = [1, 2, 3, 4];
arr.splice(1, 2); // 从索引 1 开始删除 2 个元素
console.log(arr); // [1, 4]
```

* 2 . 插入元素

```
const arr = [1, 4];
arr.splice(1, 0, 2, 3); // 从索引 1 开始，不删除元素，插入 2 和 3
console.log(arr); // [1, 2, 3, 4]
```

* 3 . 替换元素

```
const arr = [1, 2, 4];
arr.splice(2, 1, 3); // 从索引 2 开始删除 1 个元素，并插入 3
console.log(arr); // [1, 2, 3]
```

* **slice() 方法**

slice() 用于提取数组的一部分，返回一个新的数组，不会改变原数组。