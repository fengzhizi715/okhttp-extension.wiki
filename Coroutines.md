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

以及

```kotlin
        httpClient.asyncPost{

            url {
                url = "/response-body"
            }

            header {
                "key1" to "value1"
                "key2" to "value2"
            }

            body("application/json") {
                json {
                    "key1" to "value1"
                    "key2" to "value2"
                    "key3" to "value3"
                }
            }
        }.await().use{
            println(it)
        }
```

asyncGet\asyncPost\asyncPut\asyncDelete\asyncHead\asyncPatch 函数在`coroutines`模块中，都是 HttpClient 的扩展函数，会返回`Deferred<Response>`对象。

同样，他们也是基于 DSL 的。

## Flow

`coroutines`模块也提供了 flowGet\flowPost\flowPut\flowDelete\flowHead\flowPatch 函数，也是 HttpClient 的扩展函数，会返回`Flow<Response>`对象。

例如：

```kotlin
        httpClient.flowGet{

            url{
                url = "/response-headers-queries"

                "param1" to "value1"
                "param2" to "value2"
            }

            header {
                "key1" to "value1"
                "key2" to "value2"
            }
        }.collect {
            println(it)
        }
```

或者

```kotlin
        httpClient.flowPost{

            url {
                url = "/response-body"
            }

            header {
                "key1" to "value1"
                "key2" to "value2"
            }

            body("application/json") {
                json {
                    "key1" to "value1"
                    "key2" to "value2"
                    "key3" to "value3"
                }
            }
        }.collect{
            println(it)
        }
```
