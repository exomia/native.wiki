# `Timer`

A timer. This class cannot be inherited.
```csharp
public class Exomia.Native.Timers.Timer
    : IDisposable

```

### Constructors

<details><summary>`.ctor` Timer(`UInt32` delay, `EventType` eventType = Periodic)</summary><h5>Summary:</h5><p>Initializes a new instance of the [Exomia.Native.Timers.Timer](Exomia.Native.Timers#timer) class.</p><h5>Parameter:</h5><p><ul><li>`delay` - The delay.</li><li>`eventType` - (Optional) Type of the event.</li></ul></p><hr /></details>

___
### Events

<details><summary>`ElapsedEventHandler` Elapsed</summary><h5>Summary:</h5><p>Occurs when the interval elapses.</p><hr /></details>

___
### Methods

&nbsp;&nbsp;&nbsp;&nbsp;`void` Dispose()<br />
<details><summary>`void` Restart()</summary><h5>Summary:</h5><p>Restart the current timer instance.</p><hr /></details>
<details><summary>`void` Start()</summary><h5>Summary:</h5><p>Start the current timer instance.</p><hr /></details>
<details><summary>`void` Stop()</summary><h5>Summary:</h5><p>Stop the current timer instance (if any)</p><hr /></details>

___
