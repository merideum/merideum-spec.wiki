# Introduction
Merideum is a protocol and framework for accessing web APIs. The user writes requests using a dynamically typed programming language instead of a simple query language (in the case of GraphQL) or through routing and HTTP Methods (REST). The language is intended to mirror the API implementation such that accessing the API matches the same behavior (and similar syntax) used within its implementation. This allows the user to do math operations, conditions, loops, and manipulate the response within the body of the request.

Example:
```
{
    inject helloWorldService: HelloWorldService

    const message = helloWorldService.sayHello("Foo")

    output message = message
}
```

JSON Response:
```json
{
    "message": "Hello Foo!"
}
```

Kotlin implementation:
```kotlin
class HelloWorldService {
    fun sayHello(name: String) = "Hello $name!"
}
```

# Contracts
Requests can be "saved" to the Merideum server to be reused later. These are called `contracts`. Contracts are immutable and can be "trusted" by the server. This lets the server offload some of its logic (like input parsing and validation) to this new `contract layer` and reduce duplication and requests by telling clients to use the contracts instead.

# Injectables
`Injectables` are pieces of code that can be "injected" into the request to fulfill a function. This could be anything from retrieving data to evaluating complex business logic to saving data. An `injectable` can come from anywhere which makes community extensions and federation simple and easy.

# Federation
Merideum's abstract nature makes federation easy and federation is built-in to the framework. This makes the usage of libraries even more powerful--a library could exist in one language (dotnet, java, etc.) but is usable in any request.

Example:
> Someone has written a GraphQL client. They add it to the schema of a Merideum sub-service. Now the GraphQL client can be injected into a request to the federated server. The federated server will make a call to the sub-service to use that GraphQL client.

Going one step further, federation gives Merideum the power to federate requests to REST APIs, SOAP services, GraphQL services, RPCs, and any other web service since `Injectables` can live on any sub-service. This effectively allows teams to connect APIs that were previously disparate.

Example:
```
{
    inject oldWidgetApiWrapper: OldWidgetApiWrapper                          // 1
    inject newGraphQLWidgetQuery: NewGraphQLWidgetQuery                      // 2
 
    val oldId: String = oldWidgetApiWrapper.getEntityByName("Joe")           // 3
    val entityGraph: Object = newGraphQLWidgetQuery.getWidgetByOldId(oldId)  // 4

    if (entityGraph.response.status == 200) {                                // 5
        output widget = entityGraph.response.body                            // 6
    } else {
        error message = "The Widget could not be found by oldId: $oldId"     // 7
        fail()                                                               // 8
    }
}
