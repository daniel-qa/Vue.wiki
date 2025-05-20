# 雙重map處理

```
items.value = data.map((unit) => ({
    id: unit.id,
    name: unit.name,
    scCnt: unit.scCnt,
    tchCnt: unit.tchCnt,
    receiveType: 3, // 教育機構類型
    showID_Tag: false,
    geoPrefix: false,
    schools: (unit.lists || []).map((school) => ({
        ...school,
        receiveType: 4, // 固定加入 receiveType: 4
    })),
}));
```

...school 這邊是淺拷貝原本的學校物件，以避免直接修改原資料（養成好習慣）。

如果 unit.lists 為空或 undefined，還是會安全回傳空陣列。