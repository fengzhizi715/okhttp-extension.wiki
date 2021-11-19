在 example 模块下，包含了一些常用的例子。

# Basic

无需额外配置 OKHttp 即可使用，仅限于 Get 请求。

```kotlin
    "https://baidu.com".httpGet().use {
        println(it)
    }
```

```kotlin
    runBlocking {
        "https://baidu.com".asyncGet()
            .await()
            .use {
                println(it)
        }
    }
```