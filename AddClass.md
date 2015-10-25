Add a class namespace.

```csharp
AddClass(name)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    var debug = engine.AddClass("Debug");
    debug.AddFunction<string>("log", DebugLog);
    engine.Execute("Debug.log('Hello World!')");
    Console.ReadLine();
}
static void DebugLog(string input)
{
    Console.WriteLine(input);
}
```

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddFunction]]
* [[AddCondition]]
* [[AddProperty]]
* [[Exception]]
* [[Execute]]
* [[Evaluate]]
* [[Process]]
* [[Trigger]]