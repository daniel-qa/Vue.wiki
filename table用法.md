table用法


## 名單，鉤選的功能


名單勾選功能的實現是通**過 Vue 組件和事件機制**來完成的。讓我詳細解釋這個流程：

* 在 TeacherList.vue 中的實現

表格勾選功能：

```
<Table stripe ref="selection" :columns="tableColumns" :data="tableDataShow" @on-selection-change="selectTeachers" :height="380">
```