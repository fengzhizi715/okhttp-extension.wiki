DSL 是`okhttp-extension`框架的特色。

## HTTP Request

使用 DSL 创建 HTTP Request 请求

### get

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

> 这里的 url 需要和 baseUrl 组成完整的 url。比如：http://localhost:8080/response-headers-queries 
  当然，也可以使用 customUrl 替代 baseUrl + url 作为完整的 url

### post

```kotlin
    httpClient.post{

        url {
            url = "/response-body"
        }

        header {
            "key1" to "value1"
            "key2" to "value2"
        }

        body("application/json") {
            string("content")
        }
    }.use {
        println(it)
    }
```

支持 request body 为 json 字符串

```kotlin
    httpClient.post{

        url {
            url = "/response-body"
        }

        body("application/json") {
            json {
                "key1" to "value1"
                "key2" to "value2"
                "key3" to "value3"
            }
        }
    }.use {
        println(it)
    }
```

支持单个/多个文件的上传

```kotlin
    val file = File("/Users/tony/Downloads/xxx.png")

    httpClient.post{

        url {
            url = "/upload"
        }

        multipartBody {
            +part("file", file.name) {
                file(file)
            }
        }
    }.use {
        println(it)
    }
```

### put

```kotlin
    httpClient.put{

        url {
            url = "/response-body"
        }

        header {
            "key1" to "value1"
            "key2" to "value2"
        }

        body("application/json") {
            string("content")
        }
    }.use {
        println(it)
    }
```

### delete

```kotlin
    httpClient.delete{

        url {
            url = "/users/tony"
        }
    }.use {
        println(it)
    }
```

### head

### patch


## Declarative

结合 DSL 使用声明式编程。
