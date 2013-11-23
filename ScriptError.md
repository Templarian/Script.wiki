The `ScriptError` contains information that is needed when a syntax error is found.

```text
string Message
string MethodName
int LineNumber
int Position
```

The script

```csharp
engine.Exception(Error);
```
```csharp
static void Error(ScriptError error)
{
    // Handle exception.
}
```