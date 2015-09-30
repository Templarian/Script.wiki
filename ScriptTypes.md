The `ScriptTypes` enum contains definitions for the different [[data types|Types]].

| Enum          | Script        | Value                | C# Type        |
|-------------- |---------------|----------------------|----------------|
| Integer       | `int`         | 42                   | `int`          |
| Double        | `double`      | 4.2                  | `double`       |
| String        | `string`      | 'text'               | `string`       |
| Boolean       | `bool`        | true                 | `bool`         |
| ListInteger   | `int[]`       | int[4, 2]            | `List<int>`    |
| ListDouble    | `double[]`    | double[4.2, 5.2]     | `List<double>` |
| ListString    | `string[]`    | string['foo', "bar"] | `List<string>` |
| ListBoolean   | `bool[]`      | bool[true, false]    | `List<bool>`   |
| Null          |               | null                 | `null`         |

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