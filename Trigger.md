Trigger code that has been passed into the [[Process]] method.

```csharp
Trigger(string eventName)
Trigger(string eventName, object arg1)
Trigger(string eventName, object arg1, object arg2, ...)
```

### Example

An example where trigger is called with no arguments.

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddAction<string>("log", Log);
    var script = new StringBuilder();
    script.AppendLine("event name");
    script.AppendLine("    log('Triggered Event')");
    engine.Process(script.ToString());
    engine.Trigger("name");
    Console.ReadLine();
}
static void Log(string input)
{
    Console.WriteLine(input);
}
```

Trigger can also pass any data type it wants into an event.

```
engine.Trigger("name", 10);
```

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddFunction]]
* [[AddCondition]]
* [[AddClass]]
* [[Exception]]
* [[Execute]]
* [[Evaluate]]
* [[Process]]