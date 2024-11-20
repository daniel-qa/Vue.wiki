# el-list 增加按鍵選項


```
<el-scrollbar style="height: 300px;">
	<el-list>
		<el-list-item v-for="(school, index) in showData" :key="index" style="display: flex; justify-content: space-between; align-items: center; padding: 5px 10px; line-height: 1.5; height: auto;">
			<span>{{ school.name }}</span>
			<el-button type="primary" size="small" @click="addSchool(school)">加入</el-button>
		</el-list-item>
	</el-list>
</el-scrollbar>
```