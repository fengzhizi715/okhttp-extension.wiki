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

CurlLoggingInterceptor 默认使用 println 函数打印，可以使用相应的日志框架进行替换。

## SigningInterceptor

请求签名的拦截器，支持对 query 参数进行签名。

```kotlin
const val TIME_STAMP = "timestamp"
const val NONCE = "nonce"
const val SIGN = "sign"

private val extraMap:MutableMap<String,String> = mutableMapOf<String,String>().apply {
    this[TIME_STAMP] = System.currentTimeMillis().toString()
    this[NONCE]  = UUID.randomUUID().toString()
}

private val signingInterceptor = SigningInterceptor(SIGN, extraMap, signer = {
    val paramMap = TreeMap<String, String>()
    val url = this.url

    for (name in url.queryParameterNames) {
        val value = url.queryParameterValues(name)[0]?:""
        paramMap[name] = value
    }

    //增加公共参数
    paramMap[TIME_STAMP] = extraMap[TIME_STAMP].toString()
    paramMap[NONCE]  = extraMap[NONCE].toString()

    //所有参数自然排序后拼接
    var paramsStr = join("",paramMap.entries
        .filter { it.key!= SIGN }
        .map { entry -> String.format("%s", entry.value) })

    //生成签名
    sha256HMAC(updateAppSecret,paramsStr)
})
```

## TraceIdInterceptor

需要实现`TraceIdProvider`接口

```kotlin
interface TraceIdProvider {

    fun getTraceId():String
}
```

TraceIdInterceptor 会将 traceId 放入 http header 中。

## OAuth2Interceptor

需要实现`OAuth2Provider`接口

```kotlin
interface OAuth2Provider {

    fun getOauthToken():String

    /**
     * 刷新token
     * @return String?
     */
    fun refreshToken(): String?
}
```

OAuth2Interceptor 会将 token 放入 http header 中，如果 token 过期，会调用 refreshToken() 方法进行刷新 token。

## JWTInterceptor

需要实现`JWTProvider`接口

```kotlin
interface JWTProvider {

    fun getJWTToken():String

    /**
     * 刷新token
     * @return String?
     */
    fun refreshToken(): String?
}
```

JWTInterceptor 会将 token 放入 http header 中，如果 token 过期，会调用 refreshToken() 方法进行刷新 token。

## LoggingInterceptor
可以使用我开发的[okhttp-logging-interceptor](https://github.com/fengzhizi715/okhttp-logging-interceptor)将 http request、response 的数据格式化的输出。