# VS2022 轉 VSCODE

scripts 裡面的這幾行代表你專案在執行開發、建置與檢查語法時所使用的指令：

- serve：使用 vue-cli-service serve，這是 Vue CLI 的啟動方式，會啟動本地開發伺服器（通常在 localhost:8080）。

- build：用來建置專案，這裡特別加上了 NODE_OPTIONS=--openssl-legacy-provider，通常是為了解決 Node.js 與某些依賴庫在加密模組方面的相容性問題。

- lint：進行程式碼風格與錯誤檢查，依賴 ESLint 設定。

這些腳本就是你在終端機裡輸入 npm run serve 時，背後實際執行的命令。它們清楚地指出你這個專案是 使用 Vue CLI 的建構流程，不是 Vite。

```
"scripts": {
        "serve": "vue-cli-service serve",
        "build": "set NODE_OPTIONS=--openssl-legacy-provider && vue-cli-service build",
        "lint": "vue-cli-service lint"
    },
```

**所以當你點擊「Run」時，IDE 幫你執行的是 npm run serve，也就是 Vue CLI 的開發伺服器。**

***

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