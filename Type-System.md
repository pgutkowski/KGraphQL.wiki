Type system in KGraphQL schema is based on Kotlin classes and interfaces. KGraphQL is able to introspect operations return types, so client code does not have to explicitly declare every type (but it may if needed).

## Built in types 
By default, every schema has following built in types:

### Scalars

* String - represents textual data, represented as UTF‐8 character sequences
* Int - represents a signed 32‐bit numeric non‐fractional value
* Long - represents a signed 64‐bit numeric non‐fractional value. Long type is not part of GraphQL specification, but it is built in primitive type in Kotlin language.
* Float - represents signed double‐precision fractional values as specified by IEEE 754. KGraphQL represents Kotlin primitive Double and Float values as GraphQL Float. 
* Boolean - represents true or false

### Introspection types

Introspection interface aligns to [GraphQL specification](http://facebook.github.io/graphql/#sec-Schema-Introspection).