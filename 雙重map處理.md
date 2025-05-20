# 雙重map處理

程式從後端拿到了一筆資料 unit.lists，裡面是學校清單，每個學校是一個物件，我們希望：

保留每個學校原本的資訊（像是 schoolId, schoolName, studentCount 等等）。

另外再加上一個固定的欄位 receiveType: 4，代表這是「學校ID類型」。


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

**...school 這邊是淺拷貝原本的學校物件**，以避免直接修改原資料（養成好習慣）。

如果 unit.lists 為空或 undefined，還是會安全回傳空陣列。

**.map((school) => ({ ... }))**

這是在處理每一個學校的物件，把它轉換成一個「新物件」。

**也就是你原本每筆 school 資料，加上新的欄位 receiveType: 4。**

