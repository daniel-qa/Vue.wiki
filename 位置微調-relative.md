**往上移 5px**

relative; top: -5px;

```
style="width: 240px; margin-left: 10px; vertical-align: middle;position: relative; top: -5px;">
```


***

**手動換行**

```
 <div style="width: 100%;"></div>  <!-- 換行 -->
```


```
<div class="school-name">
  <img :src="schoolInfo.schoolLogo">
  <span class="schoolbox-name">{{ schoolInfo.schoolName }}</span>
  <div class="school-name-break"></div>  <!-- 換行 -->
  <Select v-model="semesterValue" ...>
    ...
  </Select>

</div>
```

CSS 新增：

```
less.school-name-break {
  width: 100%;  // 佔滿整行，強制後面的元素換行
}
```