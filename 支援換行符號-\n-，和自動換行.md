# 支援換行符號 \n ，和自動換行


* 支援換行符號 \n ，和自動換行

```
 <el-table-column label="寄送者" prop="createNameId" :min-width="60" />
```
```
 <el-table-column label="寄送者">
     <template #default="{ row }">
         <div class="multiline-text">{{ row.createNameId }}</div>
     </template>
 </el-table-column>
```

```
    .multiline-text {
        white-space: pre-line; /* 多行文字自動換行 + 支援 \n 手動換行 */
    }
```	