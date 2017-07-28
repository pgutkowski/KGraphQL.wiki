GraphQL Objects and Interfaces represent a list of named fields, each of which yield a value of a specific type. KGraphQL inspects defined operations to create type system, but schema creator is able to explicitly declare and customize types.

## type { }

`type` method is entry point to Type DSL.

_Example_
```kotlin
data class Person(val name: String, val age: Int)

KGraphQL.schema {
    type<Person>{
        description = "Human"
    }
}
```

### KProperty1\<T, R\>.ignore

extension function `ignore()` makes KGraphQL ignore its receiver property. 

_Example_
```kotlin
data class Person(val name: String, val age: Int)

KGraphQL.schema {
    type<Person>{
        Person::age.ignore()
    }
}
```

### transformation {}

See Transformations(TBD)

### property {  }

See Extension Properties(TBD

### property(KProperty1\<T, R\>) { }

See Kotlin Properties(TBD)

### unionProperty

See Union Properties(TBD)