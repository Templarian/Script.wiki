This is a document of random thoughts that will be incorporated into version 2.0.

## 2.1 Regex

```text
var foo = /^regex$/i # match regex
```

```csharp
engine.AddCondition<string, Regex>("match", StringConditionMatch);

static bool StringConditionMatch(string value, Regex regex) {
    return regex.Match(value).Success;
}
```
## Defining Custom Class

```text
class Foo
    void Foo(int default)
        this.test = default
    int test = 0
    int custom()
        this.test = this.test++
        return this.test
```

## Instance a Custom Class

```text
var foo = new Foo(2)
foo.custom() # 3
```

### Define Methods and Properties

Ability to define methods that can be used later in scripts.

```text
type name(type parameter, ...)
    ...
```

Example...

```text
void foo(string message)
    log(message)

string excitement(string text)
    return text + '!'
```

### Include keyword

The `include` keyword allows external files to be imported.

```text
# Any string can be passed. This is handled by the user.
include 'file.txt'
```

```csharp
engine.Include(Include)

static string Include(string input)
{
    return System.IO.File.ReadAllText(input);
}
```