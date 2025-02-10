# el-table 

[#](https://element.eleme.io/#/zh-CN/component/table#table-column-attributes)


## 範例1: 最單純簡單的表格

```
<template>
  <el-table :data="tableData" border style="width: 100%">
    <el-table-column prop="name" label="姓名" width="180" />
    <el-table-column prop="age" label="年龄" width="100" />
    <el-table-column prop="address" label="地址" />
  </el-table>
</template>

<script setup>
import { ref } from "vue";

const tableData = ref([
  { name: "张三", age: 28, address: "北京市朝阳区" },
  { name: "李四", age: 32, address: "上海市浦东新区" },
  { name: "王五", age: 25, address: "广州市天河区" },
]);
</script>
```

## 说明：

:data="tableData" 绑定数据列表。

border 属性让表格带有边框。

el-table-column 通过 prop 绑定数据字段，并指定 label 作为表头标题。

## 範例2 : 最後有一個按鍵

```
<template>
    <el-table :data="tableData" border style="width: 100%">
        <el-table-column prop="name" label="姓名" width="180" />
        <el-table-column prop="age" label="年龄" width="100" />
        <el-table-column prop="address" label="地址" />
        <el-table-column label="操作" width="120" align="center">
            <template #default="{ row }">
                <el-button type="primary" size="small" @click="handleView(row)">
                    查看
                </el-button>
            </template>
        </el-table-column>
    </el-table>
</template>

<script setup>
    import { ref } from "vue";
    import { ElMessage } from "element-plus";

    const tableData = ref([
        { id: 1, name: "张三", age: 28, address: "北京市朝阳区" },
        { id: 2, name: "李四", age: 32, address: "上海市浦东新区" },
        { id: 3, name: "王五", age: 25, address: "广州市天河区" },
    ]);

    const handleView = (row) => {
        ElMessage.info(`查看用户：${row.name}`);
    };
</script>
```