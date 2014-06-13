A new instance of the scripting engine is created as shown below. This will contain no predefined data, so any functionality including logging will need to be handled by your code.

```csharp
var engine = new ScriptEngine();
```

## Adding a Method

[AddAction](AddAction) gives you the ability to add methods that do not return a value. A very common example is the log method.

```csharp
engine.AddAction<string>("log", Log);
```

```csharp
static void Log(string message)
{
    Console.WriteLine(message);
}
```

### Handling Exceptions

It is very common for scripts to contain errors, so displaying these on the front end will allow for quicker debugging.

```csharp
engine.Exception(Error);
```
```csharp
static void Error(ScriptError error)
{
    Console.WriteLine(error.Message);
}
```

