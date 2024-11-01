# hash 模式


Vue 預設是使用 hash 模式，但可選擇使用 history 模式。hash 模式時的 URL 會帶 # 符號，例如 https://example.com/#/about 跳轉時不會發出 HTTP 請求，只會按 # 後的內容來顯示相應的元件。

history 模式不會帶 #，例如 https://example.com/about。跳轉頁面時會發 HTTP 請求。背後原理是使用 Web History API 和 建構 Router 來避免重刷頁面。但注意，history 模式需配合後端設定，把找不到的路由全都指向 index.html，才不會出現 404 的問題。