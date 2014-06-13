The `ScriptTypes` enum contains definitions for the different [[data types|Types]].

| Enum          | Script        | Value                |
| ------------- |---------------| ---------------------|
| Integer       | `int`         | 42                   |
| Double        | `double`      | 4.2                  |
| String        | `string`      | 'text'               |
| Boolean       | `bool`        | true                 |
| ListInteger   | `int[]`       | int[4, 2]            |
| ListDouble    | `double[]`    | double[4.2, 5.2]     |
| ListString    | `string[]`    | string['foo', "bar"] |
| ListBoolean   | `bool[]`      | bool[true, false]    |
| Null          |               | null                 |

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

Arrays can be defined in the function definitions or passed in with a variable.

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