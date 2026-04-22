
[#](https://v4.iviewui.com/components/list)


```
<List bordered>
  <ListItem
    v-for="item in list"
    :key="item"
    @click="handleClick(item)"
    class="item"
  >
    {{ item }}
  </ListItem>
</List>
```


```
export default {
  data() {
    return {
      list: [
        '玉山學校',
        '醒吾學校',
        '市立敦化國中',
        '智連環學校',
        '龍騰文化'
      ]
    }
  },
  methods: {
    handleClick(item) {
      console.log('選到:', item)
    }
  }
}
.item {
  cursor: pointer;
}
.item:hover {
  background: #f5f7fa;
}
```