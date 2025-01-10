# api調用












***

* 調用 api 的路徑

```
@/api/http 是 Vue 项目中用于路径别名的简写，具体含义如下：

含义
@：指向项目的根目录（通常是 src 文件夹）。
@/api/http：表示 src/api/http.js 文件。
```
* https.js

部分內容

```
...
export function post(url, params, timeout) {
    //params['id_token'] = localStorage.getItem('id_token')
    let data = {}
    data.method = url
    data.params = params
    data.lang = localStorage.getItem('local')
    return new Promise((resolve, reject) => {
        if(timeout){
            axios.defaults.timeout = timeout // 设置超时时长
        }
        axios.post(url, params)
            .then(response => {
                if (response) {
                    resolve(response.data)
                }
            }, err => {
                reject(err)
            })
    })
}
```
