JWT（JSON Web Token）可以把它想成一句話：

```
一種「可攜帶身分資訊、並可驗證真偽」的字串 token
```

**它常用在 SPA + API 架構的登入系統。**


## JWT 是什麼（核心概念）

JWT 是一段被「簽名過」的 JSON 資料：

```
xxxxx.yyyyy.zzzzz
```

**它不是亂碼，而是由三段組成：**

### 1️⃣ Header（標頭）

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```
👉 說明：

**用什麼演算法簽名（例如 HS256）**

### 2️⃣ Payload（內容）


**這是「真正放資料的地方」：**

```
{
  "userId": "U001",
  "role": "teacher",
  "exp": 1710000000
}
```
👉 常見內容：

```
userId（使用者身分）
role（角色）
exp（過期時間）
```
⚠️ 注意：

**這裡不是加密，只是 Base64，可以被解碼看到**

### 3️⃣ Signature（簽章）

```
HMACSHA256(
  base64(header) + "." + base64(payload),
  secretKey
)
```
👉 用途：

**確認 token 有沒有被改過**

**沒有 secret key 就無法偽造**