There are five supported data types and `null`. Each mapping directly to a C# data type.

### Integer (`int`)

Integers are represented with a whole number. For example `42`.

```text
int foo = 42
```

### Double (`double`)

Doubles contain a decimal place. For example `4.2`.

```text
double foo = 4.2
```

### String (`string`)

Strings are represented with single or double quotes.

```text
string foo = "Hello World!"
string bar = 'That\'s escaped'
```

### Boolean (`bool`)

Booleans are represented as a `true` or `false`.

```text
bool foo = true
```

### List (`List<Type>`)

Lists are represented as `type[]`. All values contained must be of the same data type.

```text
int[] foo = int[1, 2, 3]
double[] foo = double[1.0, 2.0, 3.0]
string[] foo = string['foo', 'bar']
bool[] foo = bool[true, false]
```

The list types contain several helpful methods. You can even extend types with additional methods [read more](Extend-Types)).

```text
var list = int[1, 2]   # [1, 2]
list.add(3)            # [1, 2, 3]
list.remove(3)         # [1, 2]
list.contains(3)       # false
list.count()           # 2
```

### Null (`null`)

This data type represents a `null` value.

```text
if (foo == null):
    log('foo is undefined')
```

### Using the `var` Keyword

The var keyword allows you define variables without typing out the full data type. This syntax is considered to be more readable.

```text
var foo = 1 // Integer
var foo = 1.0 // Double
var foo = 'Hello World!' // String
var foo = true // Boolean
var foo = int[1, 2, 3] // Integer Array
var foo = double[1.0, 2.0, 3.0] // Double Array
var foo = string['foo', 'bar'] // String Array
var foo = bool[true, false] // Boolean Array
```