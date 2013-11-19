Evaluate an a script that returns a value.

```csharp
Evaluate<TResult>(string script)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddFunction<int, int, int>("combine", Combine);
    Console.WriteLine(engine.Evaluate<string>("combine('hello', 'world')"));
    Console.ReadLine();
}
static int Combine(int val1, int val2)
{
    return string.Format("{0} {1} !", val1, val2);
}
```

### Related

* [[ScriptEngine]]
* [[AddAction]]
* [[AddFunction]]
* [[AddCondition]]
* [[AddClass]]
* [[Exception]]
* [[Execute]]
* [[Process]]
* [[Trigger]]