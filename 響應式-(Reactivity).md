

* **Vue 2 限制與技巧**

```
  Vue 2 對陣列內部物件屬性改變不敏感

  透過 [...array] 或 Vue.set 替換整個陣列 → 強制模板更新

  this.integratedQuotaService = [...this.integratedQuotaService]（淺拷貝產生新 reference）
```