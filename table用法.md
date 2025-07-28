table用法


## 名單，鉤選的功能


名單勾選功能的實現是通**過 Vue 組件和事件機制**來完成的。讓我詳細解釋這個流程：

* 在 TeacherList.vue 中的實現

表格勾選功能：

```
<Table stripe ref="selection" :columns="tableColumns" :data="tableDataShow" @on-selection-change="selectTeachers" :height="380">
```

使用 **View Design (iView) 的 Table 組件**

**:columns="tableColumns"** 定義表格列，其中包含 **type: 'selection' 的列來啟用勾選功能**

**@on-selection-change="selectTeachers"** 監聽勾選變更事件


**表格列定義：**
```
tableColumns() {
  return [
    {
      type: 'selection',
      width: 60,
      align: 'center'
    },
    // 其他列定義...
  ]
}
type: 'selection' 創建勾選框列
```
