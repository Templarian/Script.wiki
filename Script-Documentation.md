A new instance of the scripting engine is created as shown below. This will contain no predefined data, so any functionality including logging will need to be handled by your code.

```csharp
var engine = new ScriptEngine();
```

## Adding a Method

There are 3 different types of methods that can be added. These are `Action`, `Function`, and `Condition`.

### Action

[[Actions|AddAction]] give the ability to add methods that do not return a value. A very common example is the log method.

```csharp
engine.AddAction<string>("log", Log);
```

```csharp
static void Log(string message)
{
    Console.WriteLine(message);
}
```

### Function

[[Functions|AddFunction]] work like a `action`, but they must return a value.

```csharp
engine.AddFunction<string, double>("formatCurrency", FormatCurrency);
```

### Condition

[[Condition|AddCondition]] is simply a `Function` with the assumption that it will be a `boolean` return type.

```csharp
engine.AddCondition<string>("isString", IsString);
engine.AddFunction<bool, string>("isString", IsString); // Equivalent to the above
```

### Adding a Property

Properties are static values.

```csharp
var math = engine.AddClass("Math");
math.AddProperty<double>("pie", 3.14159);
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

