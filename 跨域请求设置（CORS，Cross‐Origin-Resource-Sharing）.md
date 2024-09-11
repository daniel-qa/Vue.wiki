# 跨域请求设置（CORS，Cross-Origin Resource Sharing）


**在 ASP.NET Core 中，跨域请求设置（CORS，Cross-Origin Resource Sharing）允许你指定哪些外部域可以访问你的应用程序**。

这对于支持跨域的 API 请求和资源共享非常重要。以下是你提供的代码中的 CORS 设置的详细解释，以及如何根据需要配置和管理 CORS 策略。

* CORS 配置代码

在你提供的 Startup 类中，CORS 配置代码如下：

```
public void ConfigureServices(IServiceCollection services)
{
    // 设置 CORS 策略
    services.AddCors(options =>
    {
        options.AddPolicy(MyAllowSpecificOrigins,
        builder =>
        {
            builder.WithOrigins("http://teammodelos-test.chinacloudsites.cn",
                                "https://www.teammodel.cn", "https://localhost:5001",
                                "http://localhost:5000", "http://localhost:64524",
                                "https://localhost:44341", "https://localhost:8888", "http://localhost:8888")
                   .AllowAnyHeader()
                   .AllowAnyMethod();
        });
    });

    // 其他服务配置...
}
```

* CORS 配置解释

1 .添加 CORS 策略

```
services.AddCors(options =>
{
    options.AddPolicy(MyAllowSpecificOrigins,
    builder =>
    {
        builder.WithOrigins("http://teammodelos-test.chinacloudsites.cn",
                            "https://www.teammodel.cn", "https://localhost:5001",
                            "http://localhost:5000", "http://localhost:64524",
                            "https://localhost:44341", "https://localhost:8888", "http://localhost:8888")
               .AllowAnyHeader()
               .AllowAnyMethod();
    });
});
```
**AddCors**: 通过 IServiceCollection 的 AddCors 方法注册 CORS 服务。

**AddPolicy**: 定义一个名为 MyAllowSpecificOrigins 的 CORS 策略。策略中指定了允许的源（WithOrigins）、允许的请求头（AllowAnyHeader）和允许的方法（AllowAnyMethod）。