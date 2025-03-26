# UI元件的陰影

```
<!-- 篩選條件-->
<el-row>
	<!-- 左边部分，三分之二 -->
	<el-col :span="16">
		<div>篩選條件設定</div>
	</el-col>

	<!-- 右边部分，三分之一 -->
	<el-col :span="8" style="background-color:white;" class="shadow-box">
		<div>篩選條件清單</div>
	</el-col>
</el-row>

```

```
/* 陰影 */    
.shadow-box {
    background-color: white;
    padding: 16px;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    margin: 8px; /* 加上間距，確保 shadow 不被邊界擋住 */
}
```