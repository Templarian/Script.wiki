Adding properties allows for quick reference to attributes of a type.

```csharp
TypeProperty<InputT, ReturnT>(string propertyName, Func<InputT, ReturnT> method)
```

## Code

```csharp
engine.TypeFunction<List<string>, int>("join", ListStringLength);
```
```csharp
static int ListStringJoin(List<string> list)
{
    return list.Count();
}
```

## Related

 * [[TypeAction]]
 * [[TypeFunction]]
 * [[TypeCondition]]