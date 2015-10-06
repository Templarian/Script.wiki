The `ScriptTypes` enum contains definitions for the different [[data types|Types]].

| Enum          | Type          | Value Example        | C# Type        |
|-------------- |---------------|----------------------|----------------|
| Integer       | `int`         | 42                   | `int`          |
| Double        | `double`      | 4.2                  | `double`       |
| String        | `string`      | 'text'               | `string`       |
| Boolean       | `bool`        | true                 | `bool`         |
| ListInteger   | `int[]`       | int[4, 2]            | `List<int>`    |
| ListDouble    | `double[]`    | double[4.2, 5.2]     | `List<double>` |
| ListString    | `string[]`    | string['foo', "bar"] | `List<string>` |
| ListBoolean   | `bool[]`      | bool[true, false]    | `List<bool>`   |
| Null          | n/a           | null                 | `null`         |
| Regex         | `regex`       | /example/            | `Regex`        |

**Note:** Using lists must always have a data type. [[Read More|Types]]

### Overloads

```text
addPerson('Joe Smith', null)
```

```csharp
static void addPerson(string name) { }
static void addPerson(string name, int[] friendIds) { }
static void addPerson(string name, string[] friends) { } // Matched
```

### Null (`null`)

The `null` value represents the absence of data.

### Regex (`/example/`)

Regex is used when matching parts of strings or parsing values out of strings.

## Formatting for Readability

Arrays can be defined in the function call or passed in with a variable.

```text
addPerson('Joe Smith', [
    'John Smith',
    'Robert'
])
// vs
var friends = [
    'John Smith',
    'Robert'
]
addPerson('Joe Smith', friends)
```