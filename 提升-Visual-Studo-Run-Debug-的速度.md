# 提升 Visual Studo Run Debug 的速度

## 關閉 git enable

[#](https://learn.microsoft.com/zh-tw/visualstudio/version-control/git-settings?view=vs-2022)


* 如何使用 git.enabled

開啟設定檔：

在 VS Code 中，打開設定界面（可以通過點擊右下角的齒輪圖標然後選擇「Settings」來打開）。
切換到 JSON 設定：

在設定界面中，點擊右上角的 {} 圖標來進入 settings.json 視圖，這樣可以手動編輯 JSON 配置文件。

在 settings.json 文件中添加以下行以禁用 Git：


```
"git.enabled": false
```
保存設定：

保存 settings.json 文件。這樣 VS Code 將會禁用 Git 功能。


* 為何要禁用 Git

性能問題：在某些情況下，特別是當專案非常大或 Git 庫有大量歷史記錄時，VS Code 可能會因為 Git 操作而變得緩慢。禁用 Git 可以提高編輯器的性能。
不需要版本控制功能：如果你在一個不使用版本控制系統的環境中工作，或者使用的是其他版本控制工具，可以禁用內建的 Git 支援。

*注意

如果需要 Git 功能：如果你需要重新啟用 Git 功能，只需將 settings.json 文件中的 "git.enabled" 設置為 true 或刪除該行，然後重啟 VS Code。

* 配置範例

如果你希望快速修改 **settings.json**，以下是完整的示例配置：

```
{
  "git.enabled": false
}
```