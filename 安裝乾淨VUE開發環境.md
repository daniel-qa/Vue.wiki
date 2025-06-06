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