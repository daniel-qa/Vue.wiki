原本超框

```
<input v-model="title" style="width: 100%; padding: 8px; margin-top: 6px;" /> 
```
修正後: 


```
<input v-model="title" style="width: 100%; padding: 8px; margin-top: 6px; box-sizing: border-box;" />
```

為什麼你加了 box-sizing: border-box; 就正常？

原本：

```
width: 100%;
padding: 8px;
```

在 預設 content-box 下實際寬度會變成：

```
實際寬度 = 100% + padding(16px)
```
所以 input 會 撐出父層（這就是你看到的對不齊）。

**改成 border-box 後：**

**100% 已經包含 padding**

寬度才會乖乖貼齊。


* **但逐個 inline 修不是好做法**

你現在這樣：

```
<input v-model="title"
       style="width: 100%; padding: 8px; margin-top: 6px; box-sizing: border-box;" />
```
問題：

**每個 input 都要寫一次（會漏）**

inline style 無法被覆蓋

**未來改 spacing 會變災難**

Vue template 會越來越髒