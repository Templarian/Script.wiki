In some cases it may be useful to add properties to a [[class|AddClass]].

```csharp
AddProperty(string name, string value)
AddProperty(string name, int value)
AddProperty(string name, double value)
AddProperty(string name, bool value)
AddProperty(string name, Regex value)
AddProperty(string name, List<string> value)
AddProperty(string name, List<int> value)
AddProperty(string name, List<double> value)
AddProperty(string name, List<bool> value)
```

## Example

```csharp
script.AddProperty("pie", 3.14); // Yea that's enough digits
```

## Related

