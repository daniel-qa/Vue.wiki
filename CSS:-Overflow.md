
## 自動滾動 overflow 

overflow 定義了當元素的內容超出其容器邊界時應如何處理，選項如下：

visible: 預設值，內容不會被剪裁，會溢出容器。

hidden: 溢出部分會被隱藏。

scroll: 始終提供滾動條（即使內容沒有超出）。

auto: 根據需要自動提供滾動條。


```
overflow : auto;
```

***

### 父子組件都設有 overflow

**CSS overflow 是一層一層生效的，每個元素自己管自己的「可視範圍」**

