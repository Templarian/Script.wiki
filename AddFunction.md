Add a method that returns a value.

```csharp
AddFunction<TResult>(name, method)
AddFunction<T1, TResult>(name, method)
AddFunction<T1, T2, TResult,T1,T2>(name, method)
AddFunction<T1, T2, ..., TResult>(name, method)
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
    return String.Format("Hello {0}!", input);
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
* [[Process]]
* [[Trigger]]