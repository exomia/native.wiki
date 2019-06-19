## `Timer`

A timer. This class cannot be inherited.
```csharp
public class Exomia.Native.Timers.Timer
    : IDisposable

```

Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `ElapsedEventHandler` | Elapsed | Occurs when the interval elapses. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Releases the unmanaged resources used by the Exomia.Native.Timers.Timer and optionally  releases the managed resources. | 
| `void` | Finalize() | inheritdoc | 
| `void` | Restart() | Restart the current timer instance. | 
| `void` | Start() | Start the current timer instance. | 
| `void` | Stop() | Stop the current timer instance (if any) | 


