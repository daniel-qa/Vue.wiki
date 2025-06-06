# 安裝乾淨VUE開發環境

## 1 . 移除全域的 vue-cli, vue/cli-service

```
npm list -g @vue/cli-service
npm uninstall -g @vue/cli-service
```
```
npm list -g @vue/cli-service
npm uninstall -g @vue/cli-service
```

PS. 移除全域 CLI 的好處是避免「全域版本」和「專案本地版本」不一致，導致 npm run serve、npm run build 時跑錯版。

## 2 .在專案資料夾內刪除舊有的依賴與鎖檔

```
rm -rf node_modules
rm package-lock.json
```

## 3 確保 @vue/cli-service 在專案裡

檢查：
```
npm list @vue/cli-service
```
沒有，則補裝，（一定要加 -D，讓它放到 **devDependencies**）：
```
npm install -D @vue/cli-service
```