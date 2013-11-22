While scripts contain basic methods you can add your own or overwrite built in methods.

A common example is a method to join a list of string types.

```csharp
engine.Extend<string, string>(ScriptTypes.ListString, "join", ListStringJoin);

static string ListStringJoin(List<string> list, string separator = "")
{
    return string.Join(separator, list.ToArray());
}
```

```text
string[] list = ['Hello', 'world']
string combined = list.join(' ')
log(combined)
```