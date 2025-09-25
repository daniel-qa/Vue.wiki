
* ex

呼叫主要程序後，再刷新畫面

```
methods: {
  async runMainTask() {
    try {
      const res = await this.$api.mainTask(params)
      if (res.success) {
        this.refreshViewData()
      }
    } catch (e) {
      this.$message.error('操作失敗')
    }
  },
  async refreshViewData() {
    const refreshRes = await this.$api.refreshView()
    this.tableData = refreshRes.data
  }
}
```

**「在 async 裡面，能用 await 就不要用 .then()」**