AST 是程式碼在「被理解之後」形成的一種樹狀結構。

它不是原始文字，而是：

**「程式語意」的結構化表示。**

簡單說：

```
const a = 1 + 2
```

**人類看到的是文字。**

**但編譯器、Linter、AI 工具、IDE 看到的其實是 AST。**

AST 的核心概念

程式碼：

```
const a = 1 + 2
```

**會被 Parser（語法解析器）轉成：**

```
VariableDeclaration
├── kind: const
├── Identifier(a)
└── BinaryExpression(+)
    ├── Literal(1)
    └── Literal(2)
```

這就是 AST。

它把：

```
關鍵字
變數
運算
函式
if / for
class
import
```

**全部轉成「節點（Node）」。**
