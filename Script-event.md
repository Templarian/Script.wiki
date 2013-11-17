The keyword `event` allows you to segment a script into sections that can be called with the `Trigger` method.

### Example

```text
log('This will not be called.')
event name:
    log('Hello World!')
```

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddFunction<string, string>("log", Log);
    var script = new StringBuilder();
    script.AppendLine("log('This will not be called.')");
    script.AppendLine("event name:");
    script.AppendLine("    log('Hello World!')");
    engine.Process(script.ToString());
    engine.Trigger("name");
    Console.ReadLine();
}
static void Log(string input)
{
    Console.WriteLine("Hello {0}!", input);
}
```