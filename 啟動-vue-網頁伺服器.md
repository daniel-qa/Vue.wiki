# 啟動 vue 網頁伺服器

```
http-server
```

## **使用简单的本地服务器**

如果你只是需要一个简单的方式来运行你的网页，你可以使用一个本地服务器。这里有几种方法可以启动一个本地服务器：

* **使用 Node.js 的 http-server**

1 .安装 http-server：

首先，确保你已经安装了 Node.js 和 npm（Node 包管理器）。然后，在终端中运行以下命令来全局安装 http-server：

```
npm install -g http-server
```

2 . 启动服务器：

进入你的项目目录，然后启动 http-server：

```
cd /path/to/your-project-directory
http-server
```
默认情况下，http-server 会在 **http://localhost:8080 上启动服务器**。你可以在浏览器中访问这个地址来查看你的网页。
