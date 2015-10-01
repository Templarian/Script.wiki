Scripts may often need a way to easily work with a [[Data Type's|Types]] value. Extend allows for a period(`.`) to quickly access a action that not return a value.

```csharp
engine.TypeAction<InputT>(ScriptTypes extendType, string methodName, Action<InputT> method)
engine.TypeAction<InputT, T1>(ScriptTypes extendType, string methodName, Action<InputT, T1> method)
engine.TypeAction<InputT, T1, T2>(ScriptTypes extendType, string methodName, Action<InputT, T1, T2> method)
engine.TypeAction<InputT, T1, T2, ...>(ScriptTypes extendType, string methodName, Action<InputT, T1, T2, ...> method)
```

## Code

A common example is a method to sort a list ascending.

```csharp
engine.TypeAction<List<string>, string, string>("sortAscending", ListStringSortAscending);
```
```csharp
static string ListStringSortAscending(List<string> list)
{
    list.Sort();
}
```

### Example

```text
string[] list = ['Hello', 'world', '!']  # Create List
string combined = list.join(' ')         # join list
log(combined)                            # Hello world !
```

# Related

 * [[TypeAction]]
 * [[TypeCondition]]
 * [[TypeProperty]]