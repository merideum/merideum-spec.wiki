A dependency is code within the implementation server. Dependencies are `injected` into the request or contract. A dependency can have fields and functions and return data back to the request. The make-up of an dependency is dependent on its language-specific implementation.

As described in the [Request Language]() page, a dependency is declared with the `inject` keyword.
```
request {
    inject helloWorldService: HelloWorldService

    output message = helloWorldService.sayHello("Foo")
}
```
Usually a dependency corresponds to a class in the implementing language (but this may vary).

Kotlin example:

```kotlin
class HelloWorldService {
    fun sayHello(name: String) = "Hello $name!"
}
```

# Parameters

## Objects
If a parameter of a dependency function is not a primitive or a list, then the `object` within the request must match its public fields if the implementation server requires it.

Kotlin Example:
```kotlin
data class Person(
    val name: String,
    val age: Int
)

class HelloWorldService {
    fun sayHello(person: Person) = "Hello ${person.name}!"
}
```

Correct Merideum Request:
```
request {
    inject helloWorldService: HelloWorldService

    const person = {
        name = "Foo",
        age = 33
    }

    output message = helloWorldService.sayHello(person)
}
```

Incorrect Merideum Request:
```
request {
    inject helloWorldService: HelloWorldService

    const person = {
        name = "Foo"
    }

    // This will fail because the `age` field is missing from the person `object`
    output message = helloWorldService.sayHello(person)
}
```