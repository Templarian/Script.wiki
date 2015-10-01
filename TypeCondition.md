Scripts may often need a way to easily work with a [[Data Type's|Types]] value. `TypeCondition` allows for a period(`.`) to quickly access a condition on a value.

```csharp
engine.TypeCondition<InputT>(ScriptTypes extendType, string methodName, Action<InputT> method)
engine.TypeCondition<InputT, T1>(ScriptTypes extendType, string methodName, Action<InputT, T1> method)
engine.TypeCondition<InputT, T1, T2>(ScriptTypes extendType, string methodName, Action<InputT, T1, T2> method)
engine.TypeCondition<InputT, T1, T2, ...>(ScriptTypes extendType, string methodName, Action<InputT, T1, T2, ...> method)
```

## Code

A common example is a method to see if a value is in a list.

```csharp
engine.TypeCondition<List<int>, int>("contains", ListStringContains);
```
```csharp
static string ListStringContains(List<string> list, int value)
{
    return list.Contains(value);
}
```

### Example

```text
int[] list = [1, 2, 3]  # Create List
list.contains(3)        # true
```

# Related

 * [[TypeAction]]
 * [[TypeFunction]]
 * [[TypeProperty]]