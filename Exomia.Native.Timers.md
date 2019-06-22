# <code>Timer</code>

A timer. This class cannot be inherited.
```csharp
public class Exomia.Native.Timers.Timer
    : IDisposable

```

## Constructors

<details><summary><code>.ctor</code> Timer(<code>UInt32</code> delay, <code>EventType</code> eventType = Periodic)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Native.Timers#timer">Exomia.Native.Timers.Timer</a> class.</p><h3>Parameter:</h3><p><ul><li><code>delay</code> - The delay.</li><li><code>eventType</code> - (Optional) Type of the event.</li></ul></p><hr /></details>

___
## Events

<details><summary><code>ElapsedEventHandler</code> Elapsed</summary><h3>Summary:</h3><p>Occurs when the interval elapses.</p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<details><summary><code>void</code> Restart()</summary><h3>Summary:</h3><p>Restart the current timer instance.</p><hr /></details>
<details><summary><code>void</code> Start()</summary><h3>Summary:</h3><p>Start the current timer instance.</p><hr /></details>
<details><summary><code>void</code> Stop()</summary><h3>Summary:</h3><p>Stop the current timer instance (if any)</p><hr /></details>

___
