Add a method that returns a value.

```csharp
AddAction(name, method)
AddAction<T1>(name, method)
AddAction<T1,T2>(name, method)
AddAction<T1,T2, ...>(name, method)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddFunction<string, string>("log", Foo);
    Console.WriteLine(engine.Evaluate<string>("foo('Hello World!')"));
    Console.ReadLine();
}
static string Foo(string input)
{
    return String.Format("Hello {}!", input);
}
```

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddCondition]]
* [[AddClass]]
* [[Exception]]
* [[Execute]]
* [[Evaluate]]