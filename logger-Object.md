
Allows to add a trace message to the log output via the `Log` method.
It works like `Console.WriteLine`, accepting a format string followed by optional arguments.
If you do not specify the importance, the message will be logged at `Verbose` level.

### Examples

```
logger.Log("Hello, World from {1} #{0}!", self.Id, self.TypeName);

logger.Log(LogLevel.Warning, "Unexpected work item state!");
```

Possible values are:
 * Critical
 * Error
 * Warning
 * Information
 * Verbose
 * Diagnostic

______

Previous topic: [store](store-Object)
Next topic: [Library](library-Objects)
Up: [Objects Reference](Object-Model)