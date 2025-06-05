# Node全域和專案套件

* **查詢/移除全域套件**

```
npm list -g --depth=0   
npm uninstall -g @babel/types
```

* **查詢/移除專案套件**

```
npm list  --depth=0
npm uninstall @babel/types
```

只列出最上層，以 @babel/types 套件為例