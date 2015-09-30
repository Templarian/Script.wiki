The `ScriptTypes` enum contains definitions for the different [[data types|Types]].

| Enum          | Script        | Value Example        | C# Type        |
|-------------- |---------------|----------------------|----------------|
| Integer       | `int`         | 42                   | `int`          |
| Double        | `double`      | 4.2                  | `double`       |
| String        | `string`      | 'text'               | `string`       |
| Boolean       | `bool`        | true                 | `bool`         |
| ListInteger   | `int[]`       | int[4, 2]            | `List<int>`    |
| ListDouble    | `double[]`    | double[4.2, 5.2]     | `List<double>` |
| ListString    | `string[]`    | string['foo', "bar"] | `List<string>` |
| ListBoolean   | `bool[]`      | bool[true, false]    | `List<bool>`   |
| Null          | `null`        | null                 | `null`         |

## var

```text
var foo = 42            # int 42
int foo = 4.2           # exception: invalid double assigned to int
var foo = null          # null
null foo = null         # exception: null is not a valid data type
var foo = [1, 2, 3]     # int[1, 2, 3]
var foo = []            # exception: ambiguous data type
var foo = int([])       # int[]
int foo = []            # int[]
bar(int([]))            # Always cast empty arrays
```
**Note:** Using var with a null default (`var foo = null`) will map to the last defined overload.

```text
addPerson('Joe Smith', null)
```

```csharp
static void addPerson(string name) { }
static void addPerson(string name, int[] friendIds) { }
static void addPerson(string name, string[] friends) { } // Matched
```

## Formatting for Readability

Arrays can be defined in the function call or passed in with a variable.

```text
addPerson('Joe Smith', string[
    'John Smith',
    'Robert'
])
// vs
var friends = string[
    'John Smith',
    'Robert'
]
addPerson('Joe Smith', friends)
```