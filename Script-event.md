The keyword `event` allows you to segment a script into sections that can be called with the `Trigger` method.

### Example

```text
log('This will not be called.')
event name:
    log('Hello World!')
```

```csharp
engine.Trigger("name");
```