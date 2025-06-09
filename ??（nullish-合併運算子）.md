# ??（nullish 合併運算子）


**stats?.scCnt ?? 0**   ==> 這個可以防 undefined 報錯，加上預設值

| 語句                  | 說明                                                                                                                                     |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `stats?.scCnt ?? 0`   | **使用 optional chaining（`?.`）**：如果 `stats` 是 `null` 或 `undefined`，整個表達式會變成 `undefined`，再用 `?? 0` 補上預設值。                |
| `item.tchCnt ?? 0`    | **沒用 `?.`**：如果 `item` 是 `undefined`，這行會直接拋出錯誤（`TypeError: Cannot read properties of undefined`）！因為它嘗試存取 `undefined.tchCnt`。 |
