git設定忽略開發環境設定檔


## 解法 1：assume-unchanged（本機忽略變動）

```
git update-index --assume-unchanged appsettings.Development.json
```


這樣做之後：

**Git 會「假裝」這個檔案沒有改動。**

**你本機怎麼改，都不會出現在 git status。**

**push/pull 完全不會影響 repo 上的 appsettings.Development.json。**



⚠️ 缺點：

如果團隊真的更新了 repo 裡的 appsettings.Development.json，你 pull 下來也不會更新到（因為你本機已經被標記忽略）。