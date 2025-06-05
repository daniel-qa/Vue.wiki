# npm 全域安裝造成的環境污染

你抓到了超關鍵的線索！
```
C:\Users\你的帳號\AppData\Roaming\npm
```

**是 npm 全域安裝（-g）套件的預設執行路徑。**

裡面放的 .cmd 和 .exe 會被加入 PATH，所以：

* **你跑 npm run build 時，有很高機率是呼叫了全域的 vue-cli-service.cmd，而不是你專案裡的版本。**

這就像你明明想用小王的工具，卻拿到小明上週留下來的版本一樣

## 解法方法: 穩定專案環境這樣做：

### 1. 砍掉全域的 vue-cli 或 vue-cli-service

```
npm uninstall -g @vue/cli
npm uninstall -g @vue/cli-service
```
如果你也曾裝過 vue-cli 的 GUI，可以一併移除。

### 2. 確認你的專案本地有裝 @vue/cli-service

```
npm list @vue/cli-service
```
沒看到？立刻補裝：

```
npm install -D @vue/cli-service
```

**!!** **Vue CLI 項目裡的 vue-cli-service 是透過 node_modules/.bin/vue-cli-service 執行的，千萬別靠全域！**

## 3. 重建乾淨環境（推薦）

```
rd /s /q node_modules
del package-lock.json
npm install
```
接著再試：

```
npm run build
```
* 小建議（防未來踩雷）

如果你日後要切換多種 Vue 專案（CLI、Vite 混合），強烈建議使用 nvm 管理 Node.js 版本，並**在每個專案根目錄加上 .nvmrc 來指明版本**，例如：

```
14.21.3
```
然後用：

```
nvm use
```
保持乾淨穩定的環境 👌

***

## 補充說明

### nvm use
```
nvm use
```
**它會去讀你資料夾裡的 .nvmrc 檔案，裡面通常只寫一行版本號，例如：**

```
16.20.2
```
然後 nvm 就會切換到對應版本的 Node.js 

## @vue/cli 和 @vue/cli-service

| 指令                 | 用途             | 為何建議移除                                  |
|----------------------|------------------|------------------------------------------------|
| `@vue/cli`           | 全域 CLI 工具    | 會污染 `PATH`，可能導致版本不一致與衝突        |
| `@vue/cli-service`   | CLI 執行核心     | 不應全域安裝，應隨專案本地版本安裝與執行       |

你真正需要的是「在你的專案目錄內」安裝：

```
npm install -D @vue/cli-service
```

這樣你才能確保：

**本地版 CLI 和專案相容**

**不會亂跑到全域版本**

