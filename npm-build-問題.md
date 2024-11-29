
# npm build 問題

## 1 . 缓存问题

* 可能原因：

构建工具缓存或浏览器缓存导致问题。

* 解决方法：

清理缓存：

```
rm -rf node_modules dist
npm cache clean --force
npm install
```