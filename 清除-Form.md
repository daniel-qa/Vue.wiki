## 清除 Form

* **resetFields**

**resetFields 是 el-form 的內建方法，可安全用於重置表單。**

**resetFields 只會重設 v-model 綁定的欄位**

```
const resetForm = (formEl) => {
    if (!formEl) return;
    formEl.resetFields();
    // 這裡可加上自訂欄位重設
};
```
