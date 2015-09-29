Add a method that does not return a value. Define parameter data types will be passed with a 

```csharp
AddAction(name, method)
AddAction<T1>(name, method)
AddAction<T1, T2>(name, method)
AddAction<T1, T2, ...>(name, method)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddAction<string>("log", Log);
    engine.Execute("log('Hello World!')");
    Console.In.Read();
}
static void Log(string message)
{
    Console.WriteLine(message);
}
```

### Related

* [[ScriptEngine]]
* [[AddFunction]]
* [[AddCondition]]
* [[AddClass]]
* [[Exception]]
* [[Execute]]
* [[Evaluate]]
* [[Process]]
* [[Trigger]]