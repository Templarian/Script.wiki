While scripts contain basic methods you can add your own or overwrite built in methods.

```csharp
engine.Extend<InputT, ReturnT>(ScriptTypes extendType, string methodName, Func<InputT, ReturnT> method)
engine.Extend<InputT, T1, ReturnT>(ScriptTypes extendType, string methodName, Func<InputT, T1, ReturnT> method)
engine.Extend<InputT, T1, T2, ReturnT>(ScriptTypes extendType, string methodName, Func<InputT, T1, T2, ReturnT> method)
engine.Extend<InputT, T1, T2, ..., ReturnT>(ScriptTypes extendType, string methodName, Func<InputT, T1, T2, ..., ReturnT> method)
```

## Code

A common example is a method to join a list of strings with a delimited character.

```csharp
engine.Extend<List<string>, string, string>("join", ListStringJoin);
```
```csharp
static string ListStringJoin(List<string> list, string separator = ",")
{
    return string.Join(separator, list.ToArray());
}
```

### Example

```text
string[] list = ['Hello', 'world', '!']  # Create List
string combined = list.join(' ')         # join list
log(combined)                            # Hello world !
```