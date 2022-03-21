Syntax for Merideum's request language "Meriad."

# Variables
Variables store information during the execution of a request. Variable behavior depends on its identifier type.
The basic structure of a variable declaration is as follows:
```
IDENTIFIER $VARIABLE_NAME: Type
```

Some variable types can take a default value:
```
IDENTIFIER $VARIABLE_NAME: Type = $VALUE
```
## var
An identifier for a variable that is mutable. A `var` does not require a value at declaration time. If the `var` is referenced before a value is set, the request will fail.

```
var myAge: Int

myAge = 11
// ...
myAge = 12
```

## const
An identifier for a variable that is immutable. A `const` must have a value at declaration time.
```
const myName: String = "Merideum"
```

## inject
`inject` is used to denote a variable should come from an `injectable`.
```
inject helloWorldService: HelloWorldService
```
`inject` variables are very powerful and explained in the [injectables](https://github.com/merideum/merideum-spec/wiki/MER-4:-Injectables) page.