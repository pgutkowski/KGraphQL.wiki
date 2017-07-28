Extension properties allow schema creator to easily attach additional field to any type. It is separately evaluated after main entity is resolved.

## property {  }
`property` method accepts [resolver](https://github.com/pgutkowski/KGraphQL/wiki/Resolver) and can be subject of [deprecation](https://github.com/pgutkowski/KGraphQL/wiki/Deprecation).

_Example_
```kotlin
data class Person(val name: String, val age: Int)

KGraphQL.schema {
    type<Person>{
        property<Boolean>("isChild"){
            resolver { person -> (person.age <= 18) }
        }
    }
}
```
