# JS_Map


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