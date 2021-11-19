`okhttp-extension`框架带有很多常用的拦截器

## CurlLoggingInterceptor

将网络请求转换成 curl 命令的拦截器，便于后端同学调试排查问题。

以下面的代码为例：

```kotlin
    httpClient.get{

        url {
            url = "/response-headers-queries"

            "param1" to "value1"
            "param2" to "value2"
        }

        header {
            "key1" to "value1"
            "key2" to "value2"
        }
    }.use {
        println(it)
    }
```

添加了 CurlLoggingInterceptor 之后，打印结果如下：

```
curl:
╔══════════════════════════════════════════════════════════════════════════════════════════════════
║ curl -X GET -H "key1: value1" -H "key2: value2" "http://localhost:8080/response-headers-queries?param1=value1&param2=value2"
╚══════════════════════════════════════════════════════════════════════════════════════════════════
```

## SigningInterceptor

## TraceIdInterceptor

## LoggingInterceptor