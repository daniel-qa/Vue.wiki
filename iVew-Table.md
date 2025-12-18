[iVew Table](https://v4.iviewui.com/components/table) 


* **1 . 要先制定欄位 Data Schema ，(:columns="columns1")**

* **2 . 設定資料  (:data="data1")**

columns 的 key，定義了 data 的排列依據

```
<template>
    <Table :columns="columns1" :data="data1"></Table>
</template>
<script>
    export default {
        data () {
            return {
                columns1: [
                    {
                        title: 'Name',
                        key: 'name'
                    },
                    {
                        title: 'Age',
                        key: 'age'
                    },
                    {
                        title: 'Address',
                        key: 'address'
                    }
                ],
                data1: [
                    {
                        name: 'John Brown',
                        age: 18,
                        address: 'New York No. 1 Lake Park',
                        date: '2016-10-03'
                    },
                    {
                        name: 'Jim Green',
                        age: 24,
                        address: 'London No. 1 Lake Park',
                        date: '2016-10-01'
                    },
                    {
                        name: 'Joe Black',
                        age: 30,
                        address: 'Sydney No. 1 Lake Park',
                        date: '2016-10-02'
                    },
                    {
                        name: 'Jon Snow',
                        age: 26,
                        address: 'Ottawa No. 2 Lake Park',
                        date: '2016-10-04'
                    }
                ]
            }
        }
    }
</script>
```

* 欄寬

width: 固定寬度

minWidth: 最小寬度（比較常用）

```
columns: [
  {
    title: '姓名',
    key: 'name',
    width: 120
  },
```

* 寬度滿版

**table width: 100% + 欄位 minWidth = 自動滿版** 

* **设置属性 stripe ，表格会间隔显示不同颜色，用于区分不同行数据。**