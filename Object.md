# Object

* 取得 ojbect 長度

```
Object.keys(aprule).length
```

* **Object.keys(obj)**

```
Object.keys(service.aprule)[0]
```

Object.keys(...) 會回傳陣列


[0] 代表取這個陣列的第一個元素，也就是「第一個 key」

例子：

如果你只需要 第一個 key，並且希望它是陣列形式，就可以直接這樣做：

```
if (service?.aprule && typeof service.aprule === 'object') {
    const firstKeyArray = [Object.keys(service.aprule)[0]] // 取得第一個 key，包成陣列
    return firstKeyArray
}
return []
```
說明：

**Object.keys(service.aprule)[0] → 取第一個 key（字串）**

**[ ... ] → 包成陣列**

如果 aprule 是空物件或不存在，回傳空陣列 []，避免報錯

這樣回傳結果就是：

```
["ezs"] // 如果第一個 key 是 "ezs"
```


完全符合你說的「key 陣列就好」的需求。


* **範例: 不為空值，再加入資料**

```
//data 空值判斷

const { img, action } = noticeForm.data;
let result = {};
if (img?.[0] !== "") {
    result.img = img;
}

// 按鍵判斷
if (action?.[0]?.url !== "") {
    result.action = action;
}

// 都為空字串，則設空字串
if (img?.[0] === "" && action?.[0]?.url === "") {
    requestData.value.data = "";
} else {
    requestData.value.data = JSON.stringify(result); // 序列化成 JSON 字串
}
```


***

* 基本格式
```
const data = {
  sub: "a",
  title: "MyTitle",
  body: "Hello World",
};
```

## Mapping 的方法

```
// 定義中介函式
const mapItemToGeoFormat = (item ) => {
    return {
        countryId: item.countryId || "TW", // 默認為 "TW"
        provinceId: item.provinceId || null, // 默認為 null
        cityId: item.cityId || "30", // 默認為 "30"
        type: item.type // 使用 item.type 的值
    };
};
```


***

**在 JavaScript 中，如果 item 是一个对象，你可以使用以下几种方法查看对象中有多少元素（键值对）：**

## 方法 1：Object.keys

Object.keys 方法会返回对象中所有可枚举属性的键，并以数组的形式返回。通过检查数组的长度即可得知有多少元素。

```
const item = { a: 1, b: 2, c: 3 };
const elementCount = Object.keys(item).length;
console.log(elementCount); // 输出 3
```

## 方法 2：Object.entries

Object.entries 返回一个数组，其中包含对象的键值对。你也可以用数组的长度来查看有多少元素。

```
const item = { a: 1, b: 2, c: 3 };
const elementCount = Object.entries(item).length;
console.log(elementCount); // 输出 3
```
## 方法 3：for...in 计数

通过 for...in 循环遍历对象属性，同时手动计数。

```
const item = { a: 1, b: 2, c: 3 };
let count = 0;
for (const key in item) {
  if (item.hasOwnProperty(key)) {
    count++;
  }
}
console.log(count); // 输出 3
```

## 注意事项

**如果对象包含不可枚举属性（enumerable: false），Object.keys 和 for...in 不会包含这些属性。**

**如果对象有原型链上的属性，for...in 会遍历到原型链上的属性，但你可以使用 hasOwnProperty 来过滤。**

**你可以根据实际需求选择适合的方式来获取对象的元素个数。**