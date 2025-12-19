[iVew Table](https://v4.iviewui.com/components/table) 


* **1 . 要先制定欄位 Data Schema ，(:columns="columns1")**

* **2 . 設定資料  (:data="data1")**


* **title** 是表頭文字
**key** 是 預設情況下，用來**對應 row 資料的欄位名稱**

* **columns 是 View Schema（顯示結構），不是 Data Schema**
columns 定義的是

```
「這個表格要顯示哪些欄位、怎麼顯示」
```

**columns 決定「畫面怎麼畫」，data 決定「資料長怎樣」**

**colums 中，title 和 key 是固定的欄位**

**key 定義的第一欄顯示的內容**

**在 data 中，除了 key 定義的欄位外，其他都是資料欄位**


```
<Table stripe
	   :columns="shareListColumns"
	   :data="shareListData"
	   border
	   style="width: 100%;"
	   :row-class-name="() => 'share-list-row'">
</Table>
```

```
shareListColumns: [
{
  title: '學校名稱',
  key: 'schoolName',
  align: 'center',
  minWidth: 200,
  render: (h, params) => {
	return h('span', {
	  style: {
		fontWeight: 'bold'
	  }
	}, params.row.schoolName);
  }
},
```


```
shareListData: [
  {
    id: 1,
    schoolName: '西宁市明光小学',
    english: { count: 10, unit: '冊', status: '全冊' },
    math: { count: 15, unit: '冊', status: '全冊' },
    chinese: { count: 8, unit: '冊', status: '全冊' }
  },
  {
    id: 2,
    schoolName: '成都市盐道街小学',
    english: { count: 5, unit: '冊', status: '5冊' },
    math: { count: 0, unit: '冊', status: '全科' },
    chinese: { count: 6, unit: '冊', status: '6冊' }
  },
```




***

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