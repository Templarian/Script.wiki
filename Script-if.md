The if statement allows for conditional operations. This means if a value is `true` the code indented below will execute.

### `if` Example

```text
bool foo = true

if (foo)      # foo is true so execute below
    log('foo is true')
```

### `if` / `else` Example

```text
bool foo = false

if (foo)
    log('foo is true')        # This will be skipped
else
    log('foo is still false') # This line will be called
```

### `if` / `else` / `elseif` Example

```text
bool foo = false

if (foo)
    log('foo is true')        # This will be skipped
elseif (foo)
    log('foo is true')        # This will be skipped
else
    log('foo is still false') # This line will be called
```