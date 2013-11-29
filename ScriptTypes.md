The `ScriptTypes` enum contains definitions for the different [[data types|Types]].

```charp
Integer        int             42
Double         double          4.2
String         string          'text'
Boolean        bool            true
ListInteger    int[]           [4, 2]
ListDouble     double[]        [4.2, 5.2]
ListString     string[]        ['text', "text"]
ListBoolean    bool[]          [true, false]
ListEmpty                      []
Null                           null
```

**Note:** The `ListEmpty` property is only possible when passing anonymous empty lists. Ex: `foo([])`.