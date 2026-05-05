## iView

 [官方連結](https://v4.iviewui.com/docs/introduce)

for vue2 版本


**iView 3.x → 套件名是 iview（Vue 2）**。 iView 改名 → **view-design 4.x（Vue 2）**。

**版本 view-design 4.7.0，屬於 Vue 2 的最後一代版本**，算是相對穩定的。

### [Vue Dashboard 常見 Layout 模式](https://github.com/daniel-qa/Vue/wiki/Vue-Dashboard-%E5%B8%B8%E8%A6%8B-Layout-%E6%A8%A1%E5%BC%8F)

### [ES6 基本用法](https://github.com/daniel-qa/Vue/wiki/ES6-%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95)

* [iView 元件調整樣式](https://github.com/daniel-qa/Vue/wiki/iView-%E5%85%83%E4%BB%B6%E8%AA%BF%E6%95%B4%E6%A8%A3%E5%BC%8F)

* [局部註冊](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90%E5%B1%80%E9%83%A8%E8%A8%BB%E5%86%8A)

### [Breakpoint（斷點）](https://github.com/daniel-qa/Vue/wiki/Breakpoint%EF%BC%88%E6%96%B7%E9%BB%9E%EF%BC%89)
簡單說就是「畫面寬度的分界線」
當視窗寬度跨過這條線時，版面就切換成不同的排版。

## [Dropdown](https://github.com/daniel-qa/Vue/wiki/iViewDropdown)

## [Breadcrumb](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Breadcrumb)

## [List](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90List)

## [Select](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Select)

## [Tabs](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Tabs)

## [Tree](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Tree)

## [Button](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Button)

## [Radio-group](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Radio-Button)

## [Modal](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Modal)

## [Table](https://github.com/daniel-qa/Vue/wiki/iVew-Table)

## [Icon](https://github.com/daniel-qa/Vue/wiki/iVew-Icon)

## [Tag](https://github.com/daniel-qa/Vue/wiki/View-UI-Tag)

## [Input](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Input)

## [Tooltip](https://github.com/daniel-qa/Vue/wiki/iView%E2%80%90Tooltip)

##  iView 訊息通知

屬於 浮動式 toast / alert 訊息，會短暫顯示在畫面右上角或指定位置

```
this.$Message.info('資訊訊息');
this.$Message.success('成功訊息');
this.$Message.error('錯誤訊息');
this.$Message.warning('警告訊息');
```

## Table

* **_disabled: true**

當 iView Table 元件在渲染每一行 (row) 時，它會檢查綁定到這一行的那筆資料物件。

  **如果那筆資料物件含有 `_disabled: true` 這個屬性，那麼 Table 元件就會把這一行最前面的複選框 (checkbox) 渲染為禁用狀態。**    

  所以，用「唯讀」來形容這個複選框的狀態是很貼切的：

   * 你看得到它 (通常會以灰化的外觀呈現)。

   * 你無法與它互動 (無法點擊勾選或取消勾選)。

  這個機制是**逐行獨立判斷的**。這也意味著你可以只讓列表中的某幾行被禁用，只要為對應的資料物件加上 _disabled: true

  即可。在我們的案例中，我們是為所有行都加上了這個屬性，從而達成了整個列表的勾選功能都被禁用的效果。

***

```
<Table border :columns="tableColumns" :data="tableData" @on-select="handleSelect"></Table>
```



```
:columns="tableColumns" 定義表格的列結構
:data="tableData" 提供表格數據
border 屬性添加邊框
@on-select 監聽選擇事件
```
這比使用原生 HTML table 要簡潔得多，如果用原生 HTML 實現相同功能，需要寫很多重複的標籤和處理邏輯。


* code
```
<template>
  <div class="iview-test-container">
    <h2>iView 表格組件示例</h2>
    
    <div class="section">
      <h3>教師表格 (Table)</h3>
      <div class="demo-item">
        <Table border :columns="tableColumns" :data="tableData" @on-select="handleSelect"></Table>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'iViewTest',
  data() {
    return {
      // 教師表格數據
      tableColumns: [
        {
          type: 'selection',
          width: 60,
          align: 'center'
        },
        {
          title: '照片',
          slot: 'picture',
          width: 80,
          align: 'center',
          render: (h, params) => {
            return h('div', {
              style: {
                width: '40px',
                height: '40px',
                borderRadius: '50%',
                background: '#ccc',
                textAlign: 'center',
                lineHeight: '40px',
                color: '#fff'
              }
            }, params.row.name.substr(0, 1));
          }
        },
        {
          title: '姓名',
          key: 'name',
          sortable: true
        },
        {
          title: 'ID',
          key: 'id',
          width: 150
        },
        {
          title: '學科',
          key: 'subject',
          width: 150
        },
        {
          title: '分組',
          key: 'group',
          width: 150
        }
      ],
      tableData: [
        {
          id: 'T001',
          name: '王小明',
          subject: '數學',
          group: 'A組'
        },
        {
          id: 'T002',
          name: '張小剛',
          subject: '英文',
          group: 'B組'
        },
        {
          id: 'T003',
          name: '李小紅',
          subject: '科學',
          group: 'A組'
        },
        {
          id: 'T004',
          name: '陳大文',
          subject: '歷史',
          group: 'C組'
        }
      ]
    }
  },
  methods: {
    // 表格選擇事件
    handleSelect(selection, row) {
      console.log('已選擇:', selection);
    }
  }
}
</script>
```

***
* **render 說明**

```
render: (h, params) => {
  return h('div', {
    style: {
      width: '40px',
      height: '40px',
      borderRadius: '50%',
      background: '#ccc',
      textAlign: 'center',
      lineHeight: '40px',
      color: '#fff'
    }
  }, params.row.name.substr(0, 1));
}
```

這個 render 的確就是回傳一個虛擬 DOM 物件，用來渲染畫面上的內容（在 Vue 2 的虛擬 DOM 系統裡）。這是動態自訂內容的一種寫法。

**h 是 Vue 2 中的「createElement」函數（Hyperscript function）。**

建立一個 div 元素，設定樣式為圓形、有背景色、置中對齊。

params.row.name.substr(0, 1) 取的是該列的名字的第一個字，顯示在圈圈裡。