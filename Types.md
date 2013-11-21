There are five supported data types and `null`. Each mapping directly to a C# data type.

### Integer (int)

Integers are represented with a whole number. For example `42`.

```text
int foo = 42
```

### Double (double)

Doubles contain a decimal place. For example `4.2`.

```text
double foo = 4.2
```

### String (string)

Strings are represented with single or double quotes.

```text
string foo = "Hello World!"
string bar = 'That\'s escaped'
```

### Boolean (bool)

Booleans are represented as a `true` or `false`.

```text
bool foo = true
```

### List<Type> (List<Type>)

Arrays are lists of other data types.

```text
list<int> foo = [1, 2, 3]
list<double> foo = [1.0, 2.0, 3.0]
list<string> foo = ['foo', 'bar']
list<bool> foo = [true, false]
```

### Null (null)

This data type represents a `null` value.

```text
if (foo == null):
    log('foo is undefined')
```