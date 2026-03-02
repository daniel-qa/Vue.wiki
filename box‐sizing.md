原本超框

```
<input v-model="title" style="width: 100%; padding: 8px; margin-top: 6px;" /> 
```
修正後: 


```
<input v-model="title" style="width: 100%; padding: 8px; margin-top: 6px; box-sizing: border-box;" />
```