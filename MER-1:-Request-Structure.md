# Request Body
The request body begins with a declaration of the request type `request` or `contract`.

```
request {

}
```

All `inject` declaration should be done at the top of the `request`.

Incorrect:
```
request {
    inject helloWorldService: HelloWorldService
    
    const name = "Bob"

    helloWorldService.sayHello(name)

    inject widgetProvider: WidgetProvider
}
```

Correct:
```
request {
    inject helloWorldService: HelloWorldService
    inject widgetProvider: WidgetProvider

    const name = "Bob"

    helloWorldService.sayHello(name)
}
```

The request contains built-in objects and functions that can be manipulated.

## Output
The `output` keyword is used to add a value to the output that is sent with a successful response. The output is in JSON format.

```
output $OUTPUT_NAME = $OUTPUT_VALUE
```

Example:
```
output name = "Bob"
```

Response Body on success:
```json
{
    "output": {
        "name": "Bob"
    }
}
```

If the output value is a variable and the variable name would match the output name, the output name can be omitted:
```
const name = "Bob"

output name
```

Response Body on success:
```json
{
    "output": {
        "name": "Bob"
    }
}
```

The output can be added to at any point in the request code.

## Errors
The `error` keyword is used to add errors to be sent on an unsuccessful response. Teh error s