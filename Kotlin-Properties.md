Kotlin properties are automatically inspected during schema creation. Schema DSL allows ignoring and [deprecation](https://github.com/pgutkowski/KGraphQL/wiki/Deprecation) of kotlin properties

_Example_
```kotlin
data class Person(val name: String, val age: Int)

KGraphQL.schema {
    type<Person>{
        property(Person::age){
            ignore = true
        }
        property(Person::name){
            deprecate("Person need no name")
        }
    }
}
```