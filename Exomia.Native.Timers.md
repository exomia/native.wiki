## `Timer`

A timer. This class cannot be inherited.
```csharp
public class Exomia.Native.Timers.Timer
    : IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | Timer(`UInt32` delay, `EventType` eventType = Periodic) | Initializes a new instance of the [Exomia.Native.Timers.Timer](Exomia.Native.Timers#timer) class. | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `ElapsedEventHandler` | Elapsed | Occurs when the interval elapses. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Releases the unmanaged resources used by the Exomia.Native.Timers.Timer and optionally  releases the managed resources. | 
| `void` | Restart() | Restart the current timer instance. | 
| `void` | Start() | Start the current timer instance. | 
| `void` | Stop() | Stop the current timer instance (if any) | 


