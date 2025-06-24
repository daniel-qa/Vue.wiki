# 設定 task.json

```
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build-dotnet-backend",
      "command": "dotnet build TEAMModelOS/TEAMModelOS.csproj",
      "type": "shell",
      "group": "build",
      "problemMatcher": "$msCompile"
    },
    {
      "label": "serve-vue",
      "type": "shell",
      "command": "cd TEAMModelBI/ClientApp && npm install && npm run serve",
      "isBackground": true,
      "problemMatcher": [
        {
          "pattern": {
            "regexp": ".*",
            "file": 1,
            "location": 2,
            "message": 3
          },
          "background": {
            "activeOnStart": true,
            "beginsPattern": ".*Starting development server.*",
            "endsPattern": ".*Compiled successfully.*"
          }
        }
      ]
    }
  ]
}
```