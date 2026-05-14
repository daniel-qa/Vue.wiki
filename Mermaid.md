Mermaid 既是一套工具（渲染引擎），也是一種格式（語法規範），它是兩者的結合。

要精確理解它，可以拆解為以下兩個層面：

* 1 . 它是一種「語法格式」 (Format / Syntax)定義了一套特定、輕量級的文字書寫規則。就像 Markdown 用 # 代表標題，Mermaid 用 graph TD 或 mindmap 來代表圖表類型。這種格式是純文字的，任何記事本都能編寫，副檔名通常儲存為 .mmd。

* 2 . 它是一套「開源工具」 (Tool / Rendering Engine)本體是一個基於 JavaScript 的解析與繪圖庫。它的工作是扮演「翻譯官」：讀取你寫的 Mermaid 文字格式，然後自動將它渲染（畫）成 SVG 或 PNG 圖片。

💡 總結比喻Markdown：是一套文字格式，需要瀏覽器或編輯器（工具）把它渲染成漂亮的網頁。Mermaid：也是相同的道理。你寫的是 Mermaid 格式的文字，背後運作並把圖畫出來的是 Mermaid 這套工具。