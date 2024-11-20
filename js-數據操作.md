# js 數據操作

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

* **splice**

```
items.value.splice(index, 1)
```
index 是数组中要移除的元素的索引。

1 表示只移除一个元素。

这个方法会直接修改原数组。