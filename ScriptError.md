The `ScriptError` contains information that is needed when a syntax error is found.

```text
string Message
string MethodName
int LineNumber
int Position
```

The only place `ScriptError` is used is during an exception.

```csharp
engine.Exception(Error);
```
```csharp
static void Error(ScriptError error)
{
    // Handle exception.
}
```