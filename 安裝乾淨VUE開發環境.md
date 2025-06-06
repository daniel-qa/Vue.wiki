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

這個指令會：

幫你加一條 @vue/cli-service 到 package.json 的 devDependencies

**自動建立新的 node_modules/ 和 package-lock.json**

**把所有在 package.json 裡列出來的依賴 一次裝好**

✅ 好處是：一次搞定，加完就可以跑 npm run serve 或 build。