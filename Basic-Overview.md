# Introduction
Merideum is a protocol and framework for accessing web APIs. The user writes requests using a dynamically typed programming language instead of a simple query language (in the case of GraphQL) or instead of routing and HTTP Methods (REST). The language is intended to mirror the API implementation such that accessing the API matches the same behavior (and similar syntax) used within its implementation. This allows the requester to do math operations, conditions, loops, and manipulate the response within the body of the request.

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
Requests can be "saved" to the Merideum server to be reused later. These are called `contracts`. Contracts are immutable, can have parameters, and can be "trusted" by the server. This lets the server offload some of its logic (like input parsing and validation) to this new `contract layer` and reduce duplication and requests by telling clients to use the contracts instead.

# Injectables
`Injectables` are APIs that can be "injected" into the request to fulfill a function. `Injectables` are fulfilled by the language-specific implementation of Merideum. This could be anything from retrieving data to evaluating complex business logic to saving data. An `injectable` can come from anywhere which makes community extensions and federation simple and easy.

# Federation
Merideum's abstract nature makes federation easy and federation is built-in to the framework. This makes the usage of libraries even more powerful--a library could exist in one language (dotnet, java, etc.) but is usable in any request.

Example:
> Someone has written a GraphQL client. They add it to the schema of a Merideum sub-service. Now the GraphQL client can be injected into a request to the federated server. The federated server will make a call to the sub-service to use that GraphQL client.

Going one step further, federation gives Merideum the power to federate requests to REST APIs, SOAP services, GraphQL services, RPCs, and any other web service since `Injectables` can live on any sub-service. This effectively allows teams to connect APIs that were previously disparate.

Example:
```
{
    inject oldWidgetService: WidgetService                                   // 1
    inject newGraphQLWidgetQuery: GraphQLWidgetQuery                         // 2
 
    val oldId: String = oldWidgetApiWrapper.getEntityByName("Joe")           // 3
    val entityGraph: Object = newGraphQLWidgetQuery.getWidgetByOldId(oldId)  // 4

    if (entityGraph.data != null) {                                          // 5
        output widget = entityGraph.data                                     // 6
    } else {
        error message = "The Widget could not be found by oldId: $oldId"     // 7
        fail()                                                               // 8
    }
}
```

1. The `WidgetService` is injected into the request body. It is a wrapper for a call to an old REST API:
```kotlin
class WidgetService(client: WebClient) {

    fun getEntityByName(name: String): HttpResponse {
        val response = client.execute("http://localhost:9090/widget?name=$name", HttpMethod.POST)

        return response
    }
}
```
2. The `GraphQLWidgetQuery` is injected into the request body. It is a wrapper for a query to an Apollo Federated GraphQL Gateway:
```kotlin
class GraphQLWidgetQuery(client: GraphQLClient) {
    
    fun getWidgetByOldId(id: String): Widget? {
        val response = client.execute("query { getWidgetByOldId(id:$id) { id } }")

        return response.data
    }
}
```

3. Calls the `getEntityById` function from the injected `oldWidgetService` and sets the result to an immutable variable `oldId`.
4. Calls the `getWidgetByOldId` function from the injected `newGraphQLWidgetQuery` and sets the result to an immutable variable `entityGraph`.
5. Use an `if` statement to check if the `entityGraph` response is `null`.
6. If the `entityGraph` is not `null`, output the value.
7. If the `entityGraph` is `null`, send an error back on the response.
8. The built-in `fail()` function stops the execution of the request immediately and sends a response with all errors.

Example successful response:
```json
{
    "widget": {
        "id": "123456789"
    }
}
```

Example unsuccessful response:

```json
{
    "errors": [
        "message": "The Widget could not be found by oldId: 123456789"
    ]
}