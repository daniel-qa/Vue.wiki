# Vite

它由 Vue 的作者尤雨溪開發，現在已經是一個框架無關的主流工具

Vite 是一個超快、現代、開箱即用的前端建構工具，專為開發體驗而生！ (快速)


* **技術原理簡述**

**開發階段：**

使用原生 ES 模組 + 快速的 dev server（基於 esbuild）。

改了某個檔案, Vite 只更新那一個模組。

**生產建構階段：**

使用 Rollup，產出優化過的靜態資源（bundle）。


* **適用框架**

Vue（Vue 官方推薦）

React

Svelte

Preact

Lit

原生 JS 專案也 OK

