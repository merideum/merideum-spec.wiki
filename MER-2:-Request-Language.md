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

## import
`import` is used to denote a variable should reference a dependency.
```
import helloWorldService: HelloWorldService
```
`import` variables are very powerful and explained in the [Injectables](https://github.com/merideum/merideum-spec/wiki/MER-4:-Injectables) page. `import` variables are immutable and must be declared first at the top of the file.

# Types

## int
Standard representation for a 32-bit integer.

Example:
```
const age: int = 33
```

## string
Standard representation for a string of characters.

Example:
```
const name: string = "Bob"
```

References can included in strings when the string begins with `$`.
```
const firstName: "Bob"
const lastName: "Foo"
const firstAndLastName: string = $"{firstName} {lastName}"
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

### Built-In Functions

Strings can be combined with the `+` operator.

```
const red = "Red"

const orange = "Orange"

const redOrange = red + orange   // "RedOrange"
```

String length:

```
const longName = "Smitty Werbenmanjensen"

const length = longName.length()   // 22

```

Return the string with all alphabetical characters lowercased:

```
const camelName = "SmiTTy WErbeNmAnjEnSEn"

const lowered = camelName.lowercase()   // "smitty werbenmanjensen"
```

Return the string with all alphabetical characters uppercased:

```
const camelName = "SmiTTy WErbeNmAnjEnSEn"

const raised = camelName.uppercase()   // "SMITTY WERBENMANJENSEN"
```

Substring:

```
const spongebob = "Spongebob Squarepants"

const firstName = spongebob.substring(0, 8)   // "Spongebob"
```

Character at index:

```
const spongebob = "Spongebob Squarepants"

const lastNameFirstLetter = spongebob[10]   // "S"
```

## boolean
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
## decimal

The decimal variable declaration must include the number of decimal places and rounding mode.

```
MODIFIER $NAME: decimal($PLACES, $ROUNDING)
```

Due to the decimal places requirement, the type declaration must always be included.

Example:

```
var money: decimal(2, "HALF_UP")
```

## list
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

Filter out `null` values:

```
const names: [string?] = ["Bob", null, "Foo"]

// `filterNulls()` returns a non nullable list so `filtered` is type `[string]`
const filtered = names.filterNulls()   // ["Bob", "Foo"]
```

Is Empty

```
const isEmpty = names.isEmpty()   // false

const isNotEmpty = names.isNotEmpty()   // true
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
Since `list` is a type, multi-dimensional lists are straightforward:

```
const inventory: [const [var string]]
```

## object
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

## struct
A `struct` is a reusable representation of an `object`. A `struct` is not initialized itself.
```
struct person = {
    name: string
    age: int
    children: [person]
}
```

An `object` is created from a `struct`, similarly to `object.copy()`.

```
const bob = person.new("Bob", 33, [])
```

## Nullability
Any type can be marked `nullable` with `?` proceeding the type declaration. The type declaration is required on `nullable` variables.

```
var account: string?

const hasStorage: boolean? = null

const people: [string?] = ["Bob", null, "Foo"]
```

If a nullable value is passed into a function parameter that is not nullable, then the result of the function is nullable. If the parameter is null, the result will be null.

```
const definitelyNull: string? = null

// `result` will be `null`. If the type of `result` is `string` instead of `string?` there would be a syntax error.
const result: string? = helloWorldService.sayHello(definitelyNull)

```

The Elvis operator `?:` is used to guarantee a value is not nullable.

```
$NULLABLE ?: $NOTNULLABLE
```

```
const definitelyNull: string? = null

const result: string = helloWorldService.sayHello(definitelyNull) ?: "Hello!"

```

Nullable variables have access to the `isNull()` and `isNotNull()` functions to make conditions more expressive.

```
if (person.name != null) { }

// or 

if (person.name.isNotNull()) { }
```

# Output
The `output` keyword is used to capture a value that will be sent on the response of a successful request.

```
const message = "Hello World!"

output message = message
```

Response (in JSON):
```json
{
    "output": {
        "message": "Hello World!"
    }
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
    "output": {
        "person": {
            "name": "Bob",
            "age": 33,
            "children": [
                "Tommy"
            ]
        }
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