A new instance of the scripting engine will contain no predefined data, so the first steps are to define a method.

```csharp
var engine = new ScriptEngine();
```

## Adding a Method

[AddAction](AddAction) gives you the ability to add methods that do not return a value. A very common example is the log method.

```csharp
engine.AddAction<string>("log", LOG);
```

```csharp
static void Log(string message)
{
    Console.WriteLine(message);
}
```