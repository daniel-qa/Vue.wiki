CSS 優先級順序（由高到低）

### 1. !important 聲明

```
class { color: red !important; }
```

### 2. 內聯樣式（Inline Styles）

```
<div style="color: blue;">內容</div>
```

### 3. ID 選擇器

```
#myId { color: green; }
```

### 4. 類別選擇器、屬性選擇器、偽類

```
.myClass { color: yellow; }
[type="text"] { color: purple; }
:hover { color: orange; }
```

### 5. 元素選擇器、偽元素

```
div { color: black; }
::before { color: gray; }
```