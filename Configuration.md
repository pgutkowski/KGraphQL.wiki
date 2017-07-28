KGraphQL schema allows configuration of following properties:

|    Property     | Description      | Default value  |
| ------------- |:-------------:| -----:|
| useDefaultPrettyPrinter       | Schema pretty prints JSON reponses when enabled  | false |
| useCachingDocumentParser      | Schema caches parsed query documents when enabled| true  |
| documentParserCacheMaximumSize| Schema document cache maximum size               | 1000  |
| objectMapper                  | Schema is using Jackson [ObjectMapper](https://fasterxml.github.io/jackson-databind/javadoc/2.7/com/fasterxml/jackson/databind/ObjectMapper.html) from this property      | result of `jacksonObjectMapper()` from [jackson-kotlin-module](https://github.com/FasterXML/jackson-module-kotlin) |