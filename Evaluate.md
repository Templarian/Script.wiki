Evaluate an a script that returns a value.

```csharp
Evaluate<TResult>(string script)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddFunction<int, int, int>("add", Add);
    Console.WriteLine(engine.Evaluate<int>("add(1, 2)"));
    Console.ReadLine();
}
static int Add(int val1, int val2)
{
    return val1 + val2;
}
```

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddFunction]]
* [[AddCondition]]
* [[AddClass]]
* [[Exception]]
* [[Evaluate]]
* [[Process]]
* [[Trigger]]