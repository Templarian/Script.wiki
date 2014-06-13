The `ScriptTypes` enum contains definitions for the different [[data types|Types]].

| Enum          | Script        | Value               |
| ------------- |---------------| --------------------|
| Integer       | `int`         | 42                  |
| Double        | `double`      | 4.2                 |
| String        | `string`      | 'text'              |
| Boolean       | `bool`        | true                |
| List          | `var`         | []                  |
| ListInteger   | `int[]`       | [4, 2]              |
| ListDouble    | `double[]`    | [4.2, 5.2]          |
| ListString    | `string[]`    | ['foo', "bar"]    |
| ListBoolean   | `bool[]`      | [true, false]       |
| Null          |               | null                |

**Note:** Anonymous lists with no items are considered `null` when interpreted. This may affect overloaded methods.

```text
int[] exampleList = [] // Maps to List enum.
```

```csharp
static void addPerson(string name, int[] items) { }
static void addPerson(string name, string[] friends) { }
```

The script below will throw an error _"Could not determine overload, please pass an explicit type on Line 1 Column 18"_

```text
addPerson('John', [])  # 'John', Null
```

Ideally you would not overload a script in this way, but to solve while keeping the overload define the property explicitly.

```text
int[] items = []
addPerson('John', items)  # 'John', []
```