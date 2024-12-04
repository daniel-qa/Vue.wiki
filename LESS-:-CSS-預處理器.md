# LESS : CSS 預處理器

LESS 就是把 css 的設定值，改為變數，統一管理的方式

* 範例

```
LESS 文件：styles.less
less
複製程式碼
// 定义变量
@primary-color: #4CAF50;

// 使用嵌套规则和变量
button {
  color: white;
  background-color: @primary-color;
  border: none;
  padding: 10px 20px;

  &:hover {
    background-color: darken(@primary-color, 10%);
  }
}

// 使用混合 (Mixin)
.rounded-corners(@radius: 5px) {
  border-radius: @radius;
}

div {
  .rounded-corners(10px);
  padding: 20px;
  background-color: lighten(@primary-color, 30%);
}
```