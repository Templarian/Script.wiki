Process code for future interaction such as [[Trigger]].

```csharp
Process(string script)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddAction<string>("log", Log);
    var script = new StringBuilder();
    script.AppendLine("event name:");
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

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddFunction]]
* [[AddCondition]]
* [[AddClass]]
* [[Exception]]
* [[Execute]]
* [[Evaluate]]
* [[Trigger]]