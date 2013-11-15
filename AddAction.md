Add a method that does not return a value.

```
AddAction(name, method)
AddAction<T1>(name, method)
AddAction<T1,T2>(name, method)
AddAction<T1,T2, ...>(name, method)
```

### Example

```
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddAction("log", Log);
    Console.In.Read();
}
```