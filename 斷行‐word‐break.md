# 斷行-word-break

[#](https://developer.mozilla.org/en-US/docs/Web/CSS/word-break)

主要用於讓長單詞可以在必要時斷行

## 範例

```
    <!-- 標題 -->
    <div
      class="head-text"
      style="
        text-align: left;
        height: auto;
        font-size: 24px;
        color: blue;
        word-break: break-word;
        line-height: 1.4;
        margin: 0;
        padding: 0;
      "
    >
```

一般調整這兩個參數設定就可以了

```
word-break: break-word;
line-height: 1.4;
```
不行，再調整 margin,padding

上面如果有高度限制，記得不要寫死，要設成 "height: auto"