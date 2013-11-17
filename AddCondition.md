Add a method that returns either a true or false value.

```csharp
AddCondition<BoolResult>(name, method)
AddCondition<BoolResult,T1>(name, method)
AddCondition<BoolResult,T1,T2>(name, method)
AddCondition<BoolResult,T1,T2, ...>(name, method)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddFunction<string, string>("log", Foo);
    Console.WriteLine(engine.Evaluate<string>("foo('Hello World!')"));
    var script = new StringBuilder();
    script.AppendLine('');
    engine.Execute('awesome');
    Console.ReadLine();
}
static string Foo(string input)
{
    return String.Format("Hello {0}!", input);
}
```

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddFunction]]
* [[AddClass]]
* [[Exception]]
* [[Execute]]
* [[Evaluate]]