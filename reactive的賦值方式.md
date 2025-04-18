# reactive的賦值方式


## Object.assign

| 操作方式                    | 是否保留 reactive？ | 畫面會更新嗎？ | 用途                             |
|-----------------------------|---------------------|----------------|----------------------------------|
| `Object.assign(target, source)` | ✅ 是               | ✅ 會           | 更新 reactive 的內容              |
| `target = source`           | ❌ 否               | ❌ 不會         | 替換整個物件，不推薦在 reactive 上用 |
