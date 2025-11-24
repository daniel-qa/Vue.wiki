* 先看 API wiki  [#](http://163.228.141.122:4963/TEAMMODEL/TEAMModelOS/wiki/%25E5%2588%2586%25E4%25BA%25AB%25E8%25AA%25B2%25E7%25B6%25B1)


* **取得被分享的課綱**


```
URL：{IES5 Domain}/common/volume/find-share
```

由前面的字串會找到 Router ( 後端 CS)，後面的字串找到 HttpPost

```
/common/volume/find-share
```

CS 中 Router 的定義

```
[Route("common/volume")]
```

再用最後字串 (**find-share**)，找到 ROUTER 範圍中對應的 HttpPost 

```
 [HttpPost("find-share")]
```


* 找到定義的 js post，沒有則新增,(要注意有沒有重覆名稱) (這是是定義在 **syllabus.js** 中)


取有意義的名稱


```
	// 取得被分享的課綱
	FindSchoolShare: function (data) {
		return post('/common/volume/find-share', data)
	},

```


* 呼叫會像是這樣的方式


```
 this.$api.syllabus.FindSharedTeacher()
```



this.$api.syllabus  ==> 這是指 **syllabus.js**

**api 後面會接 js 檔名**




