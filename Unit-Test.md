Unit Tests are an important mechanism to ensure as you expand your script engine none of your previous functionality breaks.

## Example

For instance lets look at a simple example of joining an array and returning a delimited string with the [[TypeFunction]] ability. In this example the [[Evaluate]] feature is used to assert the returned value.

```csharp
[TestMethod]
public void StringListJoin()
{
    var script = new ScriptEngine();
    script.TypeFunction<List<string>, string, string>("join", (list, separator) =>
    {
        return string.Join(separator, list.ToArray());
    });
    Assert.AreEqual("foo,bar", script.Evaluate<string>("['foo', 'bar'].join(',')"));
}
```

It is important while unit testing your script to only test one script feature at a time so that breaking changes can more quickly be found.