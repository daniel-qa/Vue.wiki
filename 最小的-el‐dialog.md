# 最小的 el-dialog

```
<style>
    /* 全域生效，非 scoped */

    .dialogModifyTimeStyle {
        border-radius: 12px;
        background-color: #f9f9f9;
        height:150px; /* 不要強制固定高度，讓內容自適應 */ 
        width: 600px;
        padding-left:10px;
    }
        .dialogModifyTimeStyle .el-dialog__header {
            padding:0px;
            margin:0px;
            height: 1px; /* 不要強制固定高度，讓內容自適應 */            
        }

        .dialogModifyTimeStyle .el-dialog__body {
            padding: 0px;
            margin: 0px;
            height: 1px; /* 不要強制固定高度，讓內容自適應 */
        }
</style>
```