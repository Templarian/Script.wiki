A new instance of the scripting engine will contain no predefined data, so the first steps are to define a method.

```
var engine = new ScriptEngine();
```

## Adding a Method

[AddAction](internal-AddAction) gives you the ability to add methods that do not return a value.

```
engine.AddAction<string>("log");
```