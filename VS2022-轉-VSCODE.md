# VS2022 轉 VSCODE

1 . 先確認有安 .NET SDK

```
dotnet --verison
9.0.300
```
p.s .NET SDK，裡面就有安裝 ASP.NET CORE

2 . 在專案資料夾 ( 有 .csproj ) 執行

```
dotnet build
```

成功，再執行 

```
dotnet run
```

執行 **dotnet run** 命令時，預設會使用 **launchSettings.json 中的 Project 配置**，這通常是**專案的主要啟動配置**。

在這個文件中，您可以看到多個配置（如 IIS Express、TEAMModelBI 和 WSL），但 **dotnet run 會針對 Project 配置進行執行。**

ex:

```
"TEAMModelBI": {
      "commandName": "Project",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "applicationUrl": "https://localhost:5001;http://localhost:5000"
    },
```

***

dotnet run 有問題的話，

一樣先執行 **npm run build** 檢查

或執行 **npm run serve**