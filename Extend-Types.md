While scripts contain basic methods you can add your own or overwrite built in methods.

```csharp
engine.Extend<ReturnT>(ScriptTypes extendType, string methodName, Func<ReturnT> method)
engine.Extend<ReturnT, T1>(ScriptTypes extendType, string methodName, Func<ReturnT, T1> method)
engine.Extend<ReturnT, T1, T2>(ScriptTypes extendType, string methodName, Func<ReturnT, T1, T2> method)
engine.Extend<ReturnT, T1, T2, ...>(ScriptTypes extendType, string methodName, Func<ReturnT, T1, T2, ...> method)
```

## Code

A common example is a method to join a list of strings with a delimited character.

```csharp
engine.Extend<string, string>(ScriptTypes.ListString, "join", ListStringJoin);
```
```csharp
static string ListStringJoin(List<string> list, string separator = "")
{
    return string.Join(separator, list.ToArray());
}
```

### Example

```text
string[] list = ['Hello', 'world', '!']  # Create List
string combined = list.join(' ')         # join list
log(combined)                            # Hello world!
```