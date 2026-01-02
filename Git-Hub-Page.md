
* 1 . 在 root 目錄，修改 vue.config.js

```
const { defineConfig } = require('@vue/cli-service')
module.exports = defineConfig({

  // 加上這一段，確保部署到 GitHub Pages 時路徑正確
  publicPath: process.env.NODE_ENV === 'production'
    ? '/vue2-hello-world/'
    : '/',	
	
  transpileDependencies: true,
  configureWebpack: config => {
    if (process.env.NODE_ENV !== 'production') {
      return {
        devtool: 'cheap-module-source-map'
      }
    }
  }
})
```