# Request Body
The request body begins with a declaration of the `run` block and the name of the request:

```
run myRequestName {

}
```

Dependencies are imported before the `run` block.

Incorrect:
```
import helloWorldService: HelloWorldService

run helloWorld {    
    const name = "Bob"

    helloWorldService.sayHello(name)
}

import widgetProvider: WidgetProvider
```

Correct:
```
import helloWorldService: HelloWorldService
import widgetProvider: WidgetProvider

run correctHelloWorld {
    const name = "Bob"

    helloWorldService.sayHello(name)
}
```

The request contains built-in objects and functions that can be manipulated.

## Output
The `run` block is different from a normal function in that its return value is cascaded. The `output` keyword is used to add a value to that cascading output. In a server request that output is sent with a successful response. The output is in JSON format.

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

### Handled Errors
The `error` keyword is used to add errors to be sent on an unsuccessful response. The built-in `fail()` function is used alongside it to immediately exit the request and return all errors on the response.

```
const errorMessage = "Name not found!"

error message = errorMessage

const anotherError = "Yep. Another error happened!"

error otherMessage = anotherError

fail()
```

Response Body:
```json
{
    "errors": {
        "messsage": "Name not found!",
        "anotherMessage": "Yep. Another error happened!"
    }
}
```

`errors` is a built-in `var` `object` and therefore has list functions like checking the size to see if errors have been added previously in the request.

```
if (errors.size() > 0) {
    helloWorldService.sayHello()
} else {
    fail()
}
```

> The `error` keyword is a wrapper for `errors["errorName"] = errorValue`

If `fail()` is not called and there are no other request errors, then the request is assumed to be successful, even if errors have been added to the `errors` object.

### Unhandled Errors
Unhandled errors are errors created by the implementation server due to invalid syntax, dependency execution, authorization, step limit, pretty much any error not explicitly set by the request. Unhandled errors will supersede handled errors if handled errors were set before the `fail()` function is called.

## Headers
Headers can be retrieved with the built-in `headers` `const` `object`. All headers are `string` and `nullable` if not built-in to Merideum.

```
// `correlationId` will be a `string?`.
const correlationId = headers.correlationId
```

```
// This is better because `correlationId` will not be `nullable`.
const correlationId = headers.correlationId ?: uuid.gen4().string()
```