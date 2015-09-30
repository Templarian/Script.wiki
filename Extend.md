Scripts often needs ways to easily work with the [[Data Types|DataTypes]]. ExtendFunction allows for a period(`.`) to quickly access a function that can return a new value. This value can even return a different data type.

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

# Related

 * [[ExtendProperty]]