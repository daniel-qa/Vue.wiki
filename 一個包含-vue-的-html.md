# 一個包含 vue 的 html

* index.html

會寫在 log 
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vue 3 Demo</title>
    <script src="https://unpkg.com/vue@3"></script>
</head>
<body>
    <div id="app"></div>

    <script>
        const { createApp, ref } = Vue;

        // 定义你的组件
        const HelloWorld = {
            template: `
                <div class="hello">
                    <h1>欢迎来到 Vue 3!</h1>
                    <button @click="sayHello">点击我</button>
                </div>
            `,
            setup() {
                const sayHello = () => {
                    console.log('Hello, 世界!');
                };
                return { sayHello };
            }
        };

        // 创建 Vue 应用并挂载
        createApp(HelloWorld).mount('#app');
    </script>

    <style>
        .hello {
            text-align: center;
            margin-top: 50px;
        }

        button {
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</body>
</html>
```

* 會顯示在頁面

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vue 3 Demo</title>
    <script src="https://unpkg.com/vue@3"></script>
</head>
<body>
    <div id="app"></div>

    <script>
        const { createApp, ref } = Vue;

        // 定义你的组件
        const HelloWorld = {
            template: `
                <div class="hello">
                    <h1>欢迎来到 Vue 3!</h1>
                    <button @click="sayHello">点击我</button>
                    <div v-if="logMessage" class="log">{{ logMessage }}</div>
                </div>
            `,
            setup() {
                const logMessage = ref('');

                const sayHello = () => {
                    logMessage.value = 'Hello, 世界!';
                    console.log(logMessage.value);
                };

                return { sayHello, logMessage };
            }
        };

        // 创建 Vue 应用并挂载
        createApp(HelloWorld).mount('#app');
    </script>

    <style>
        .hello {
            text-align: center;
            margin-top: 50px;
        }

        button {
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
        }

        .log {
            margin-top: 20px;
            font-size: 16px;
            color: #333;
        }
    </style>
</body>
</html>
```