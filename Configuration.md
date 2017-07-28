KGraphQL schema allows configuration of following properties:

|    Property     | Description      | Default value  |
| ------------- |:-------------:| -----:|
| useDefaultPrettyPrinter       | Schema pretty prints JSON reponses               | false |
| useCachingDocumentParser      | Schema caches parsed query documents             | true  |
| documentParserCacheMaximumSize| Schema document cache maximum size               | 1000  |
| objectMapper                  | Schema is using Jackson [ObjectMapper](https://fasterxml.github.io/jackson-databind/javadoc/2.7/com/fasterxml/jackson/databind/ObjectMapper.html) from this property      | result of `jacksonObjectMapper()` from [jackson-kotlin-module](https://github.com/FasterXML/jackson-module-kotlin) |
| acceptSingleValueAsArray      | Schema accepts single argument values as singleton list | true  |
| coroutineDispatcher           | Schema is using [CoroutineDispatcher](https://github.com/Kotlin/kotlinx.coroutines/blob/master/kotlinx-coroutines-core/src/main/kotlin/kotlinx/coroutines/experimental/CoroutineDispatcher.kt) from this property | [CommonPool](https://github.com/Kotlin/kotlinx.coroutines/blob/master/kotlinx-coroutines-core/src/main/kotlin/kotlinx/coroutines/experimental/CommonPool.kt)  |

_Example_

```kotlin
KGraphQL.schema {
    configure {
        useDefaultPrettyPrinter = true
        objectMapper = jacksonObjectMapper()
        useCachingDocumentParser = false
    }
}
```