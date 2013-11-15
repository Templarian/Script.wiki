If you want to build a basic console application for testing single line scripts.

```csharp
using Script;
using System;

namespace ScriptConsole
{
    class Program
    {
        static void Main()
        {
            var engine = new ScriptEngine();
            engine.AddAction<string>("log", Log);
            engine.Exception(Error);
            engine.Execute(Console.ReadLine());
            Main();
        }

        static void Log(string message)
        {
            Console.WriteLine(message);
        }

        static void Error(ScriptError error)
        {
            Console.WriteLine(error.Message);
        }
    }
}
```