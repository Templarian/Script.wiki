Add a class namespace.

```csharp
Exception(ScriptError error)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.Exception(Error);
    engine.Execute("log('Hello World!')");
    Console.ReadLine();
}
static void Error(ScriptError error)
{
    Console.WriteLine(error.Message);
}
```

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddFunction]]
* [[AddCondition]]
* [[Exception]]
* [[Execute]]
* [[Evaluate]]