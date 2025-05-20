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