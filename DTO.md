**DTO（Data Transfer Object）＝專門用來「搬資料」的物件**

| 面向         | DTO   | Domain Model |
| ---------- | ----- | ------------ |
| 關心什麼       | 資料長怎樣 | 意義是什麼        |
| 是否有業務規則    | ❌ 沒有  | ✅ 有          |
| 是否綁 API    | ✅ 綁   | ❌ 不綁         |
| 是否穩定       | ❌ 常變  | ✅ 很穩         |
| AI / 規則適合度 | 低     | 高            |


* API 回來的 DTO

```
export interface ShareRequestDto {
  id: string
  sourceCode: string
  targetCode: string
  shareType: string
  status: string
  trust: boolean
}
```