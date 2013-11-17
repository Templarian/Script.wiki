Handle any errors that arise inside of the ScriptEngine instance.

```csharp
Exception(ScriptError error)
```
```text
ScriptError {
    string Message
    string FunctionName
    int LineNumber
    int Position
}
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.Exception(Error);
    engine.Execute("log('Hello World!')"); // log is not defined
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
* [[AddClass]]
* [[Execute]]
* [[Evaluate]]
* [[Process]]
* [[Trigger]]