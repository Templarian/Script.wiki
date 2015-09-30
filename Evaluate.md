Evaluating a script that returns a value is useful when unit testing complex scripts, but can be used outside of unit testing to return a value. Note an exception will be raised if the script does not return a expected return type.

```csharp
Evaluate<TResult>(string script)
```

### Example

```csharp
static void Main()
{
    var engine = new ScriptEngine();
    engine.AddFunction<string, string, string>("combine", Combine);
    Console.WriteLine(engine.Evaluate<string>("combine('hello', 'world')"));
    Console.ReadLine();
}
static int Combine(string val1, string val2)
{
    return string.Format("{0} {1}!", val1, val2);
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