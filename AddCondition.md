Add a method that returns a boolean value.

```csharp
AddCondition(name, method)
AddCondition<T1>(name, method)
AddCondition<T1, T2>(name, method)
AddCondition<T1, T2, ...>(name, method)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddAction<string>("log", Log);
    engine.AddCondition<int>("isGreaterThan10", IsGreaterThan10);
    var script = new StringBuilder();
    script.AppendLine("if (isGreaterThan10(20)):");
    script.AppendLine("    log('Done')");
    engine.Execute(script.ToString());
    Console.ReadLine();
}
static bool IsGreaterThan10(int input)
{
    return input > 10;
}
static void Log(string input)
{
    Console.WriteLine(input);
}
```

Input

```text
if (isGreaterThan10(20)):
    log('Done')
```

Output

```text
Done
```

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddFunction]]
* [[AddClass]]
* [[Exception]]
* [[Execute]]
* [[Evaluate]]
* [[Process]]
* [[Trigger]]