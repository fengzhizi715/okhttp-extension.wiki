Coroutines 是 Kotlin 的特性，我们使用`okhttp-extension`也可以很好地利用 Coroutines。

## Coroutines

例如，最基本的使用

```kotlin
   "https://baidu.com".asyncGet()
       .await()
       .use {
           println(it)
       }
```

亦或者

```kotlin
        httpClient.asyncGet{

            url{
                url = "/response-headers-queries"

                "param1" to "value1"
                "param2" to "value2"
            }

            header {
                "key1" to "value1"
                "key2" to "value2"
            }
        }.await().use {
            println(it)
        }
```

## Flow