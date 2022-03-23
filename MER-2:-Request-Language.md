Syntax for Merideum's request language "Meriad."

# Variables
Variables store information during the execution of a request. Variable behavior depends on its modifier type.
The basic structure of a variable declaration is as follows:
```
MODIFIER $VARIABLE_NAME: TYPE
```

Some variable types accept a value at declaration. If the value is provided, then the `TYPE` is optional.
```
MODIFIER $VARIABLE_NAME: TYPE = $VALUE
```

`TYPE` is optional:
```
MODIFIER $VARIABLE_NAME = $VALUE
```

## var
A modifier for a variable that is mutable. A `var` does not require a value at declaration time. If the `var` is referenced before a value is set, the request will fail.

```
var myAge: int

myAge = 11
// ...
myAge = 12
```

## const
A modifier for a variable that is immutable. A `const` must have a value at declaration time.
```
const myName: string = "Merideum"
```

## inject
`inject` is used to denote a variable should reference an `injectable`.
```
inject helloWorldService: HelloWorldService
```
`inject` variables are very powerful and explained in the [Injectables](https://github.com/merideum/merideum-spec/wiki/MER-4:-Injectables) page. `inject` variables are immutable.

# Types

## Int
Standard representation for a 32-bit integer.

Example:
```
const age: int = 33
```

## String
Standard representation for a string of characters.

Example:
```
const name: string = "Bob"
```

References can included in strings within `${}`
```
const firstName: "Bob"
const lastName: "Foo"
const firstAndLastName: string = "${firstName} ${lastName}"
```

The same works for objects:
```
const person = {
    firstName = "Bob",
    lastName = "Foo"
}

const firstAndLastName: string = "${person.firstName} ${person.lastName}"
```

Escape characters are referenced with the standard forward slash `\`.

## Boolean
Standard representation for a value that is `true` or `false`.

Example
```
const hungry: boolean = true
```

### Built-In Functions

The Not operator `!` can be used to invert a boolean:
```
var emptyPlate = true

var hungry = !emptyPlate
```
## Decimal

The decimal variable declaration must include the number of decimal places and rounding mode.

```
MODIFIER $NAME: Decimal($PLACES, $ROUNDING)
```

Due to the Decimal places requirement, the type declaration must always be included.

Example:
```
var money: decimal(2, "HALF_UP")
```

## List
A list can only take in one type.

```
MODIFIER $NAME: [TYPE]
```

Example:
```
const shapes: [string]
```

A list is initialized to empty, but elements can be added within the declaration:
```
MODIFIER $NAME: [TYPE] = []
```

Example:
```
const shapes: [string] = ["square", "circle", "rectangle"]
```

### Modification
A list can optionally declare whether list elements can be added, updated, or removed. Lists are mutable by default:
```
MODIFIER $NAME: [MODIFIER TYPE]
```


### Built-In Functions


List Size:
```
const names = ["Bob", "Foo", "Bar"]

output nameCount = names.size()
```

First:
```
output firstElement = names.first()
```

Last:
```
output lastElement = names.last()
```

Element at index:
```
output middleElement = names[1]
```

Copy Contents:
```
output copied = names.copy()
```

Example:
```
// `shapes` is a `const` so its value cannot be overridden, but the elements themselves can change.
const shapes: [var string]
```

If the `MODIFIER` of the element is `const` then the list's elements must be included in the declaration.
Correct:
```
const shapes: [const string] = ["square", "circle", "rectangle"]
```
Incorrect:
```
const shapes: [const string]
```

### Multi-dimensional lists
Since `list` is a type, multi-dimensional lists are simple:

```
const inventory: [const [var string]]
```

## Object
An object is a complex type made of primitive types, lists, and/or other `object` that are accessed by fields.

```
const person: object = {
    name: string = "Bob"
    age: int = 33
    children: [object] = []
}
```

The value of a field of an `object` can be obtained through dot-notation:

```
const age = person.age
```

The field value can also be obtained through array-notation:

```
const age = person["age"]
```

The structure of an `object` can be copied:
```
const otherPerson: object = person.copy("Mildred", 78, [person])
```

If the `object` is declared with a `var` identifier, its fields can be removed:
```
person.remove("name")
```
or fields can be added through dot notation or array notation:
```
person.height: int = 68
person["weight"] = 142
```

Fields can individually hold their own identifier type of `var` or `const`. This is useful for when an `object`'s fields should all be constant except for one.
```
const widget = {
    foo: string = "yoooooo"
    var bar: int = 344
}

widget.bar += 70
```

Fields of a `const` variable type cannot be removed or added, even if the field to be removed is a `var`.

## Nullability

# Output
The `output` keyword is used to capture a value that will be sent on the response of a successful request.

```
const message = "Hello World!"

output message = message
```

Response (in JSON):
```json
{
    "message": "Hello World!"
}
```
If the variable name can match the output field name, the `output` statement can be simplified:

```
const message = "Hello World!"

output message
```
All types will be converted to their JSON representation.
```
const person: object = {
    name = "Bob"
    age = 33
    children: [string] = ["Tommy"]
}

output person
```
Response Body:
```json
{
    "person": {
        "name": "Bob",
        "age": 33,
        "children": [
            "Tommy"
        ]
    }
}
```

# Equality
An Equality statement returns a `boolean`.
* Equal: `$LEFT == $RIGHT`
* Not Equal: `$LEFT != $RIGHT`
* Greater Than: `$LEFT > $RIGHT`
* Less Than: `$LEFT < $RIGHT`
* And: `$LEFT and $RIGHT`
* Or: `$LEFT or $RIGHT`
* Invert: `!$BOOLEAN`