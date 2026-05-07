**tryChangeActive 是 wangEditor（v4 及以前版本）的一個 自訂 Menu 介面方法。**

說明

tryChangeActive 是在**每次編輯區域的 selection 發生變化時（例如滑鼠點擊、鍵盤操作），wangEditor 會自動呼叫每個 menu 的 tryChangeActive()，重新計算該 menu 的「啟用狀態」（active/inactive）。**

 [Programmer All](https://www.programmerall.com/article/94782133030/)

**簡單來說，它的用途是：判斷目前游標所在位置，決定工具列按鈕要不要顯示為「已啟用」狀態（例如游標在粗體文字內，B 按鈕就會亮起）。**