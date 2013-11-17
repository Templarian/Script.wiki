There are five supported data types and `null`. Each mapping directly to a C# data type.

### Integer (int)

Integers are represented with a whole number. For example `42`.

### Double (double)

Doubles contain a decimal place. For example `4.2`.

### String (string)

Strings are represented with single or double quotes.

```text
"Hello World!"
'That\'s escaped'
```

### Boolean (bool)

Booleans are represented as a `true` or `false`.

### Array (object[])

Arrays are lists of other data types.

```text
[42, 4.2, 'array', true, [42]]
```

### Null (null)

This data type represents a `null` value.

```text
if (foo == null):
    log('foo is undefined')
```