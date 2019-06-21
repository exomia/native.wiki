# `Debugger`

Debugger utils.
```csharp
public static class Exomia.Native.Debugger

```

### Static Methods

<details><summary>`Boolean` CheckRemoteDebuggerPresent(`IntPtr` hProcess, `Boolean&` isDebuggerPresent)</summary><h5>Summary:</h5><p>detects if a native debugger is attached.</p><h5>Parameter:</h5><p><ul><li>`hProcess` - process handle.</li><li>`isDebuggerPresent` - [in,out] true if a native debugger is attached;                                              false otherwise.</li></ul></p><hr /></details>

___
# `Diagnostic`

A diagnostic.
```csharp
public static class Exomia.Native.Diagnostic

```

### Static Methods

<details><summary>`Boolean` GetSystemTimes(`FILETIME&` lpIdleTime, `FILETIME&` lpKernelTime, `FILETIME&` lpUserTime)</summary><h5>Summary:</h5><p>&lt;see href="&gt;https://msdn.microsoft.com/en-us/library/ms724400(VS.85).aspx" /&gt;</p><h5>Parameter:</h5><p><ul><li>`lpIdleTime` - [out] The idle time.</li><li>`lpKernelTime` - [out] The kernel time.</li><li>`lpUserTime` - [out] The user time.</li></ul></p><hr /></details>

___
# `Mem`

Memory utils.
```csharp
public static class Exomia.Native.Mem

```

### Static Methods

<details><summary>`Int32` Cmp(`Void*` ptr1, `Void*` ptr2, `Int32` count)</summary><h5>Summary:</h5><p>memcmp call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char).</p><h5>Parameter:</h5><p><ul><li>`ptr1` - [in,out] ptr b1.</li><li>`ptr2` - [in,out] ptr 2.</li><li>`count` - bytes to compare.</li></ul></p><hr /></details>
<details><summary>`void` Cpy(`Void*` dest, `Void*` src, `UInt64` count)</summary><h5>Summary:</h5><p>memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination.</p><h5>Parameter:</h5><p><ul><li>`dest` - [in,out] destination ptr.</li><li>`src` - [in,out] source ptr.</li><li>`count` - count of bytes to copy.</li></ul></p><hr /></details>
<details><summary>`void` Cpy(`IntPtr` dest, `IntPtr` src, `UInt64` count)</summary><h5>Summary:</h5><p>memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination.</p><h5>Parameter:</h5><p><ul><li>`dest` - [in,out] destination ptr.</li><li>`src` - [in,out] source ptr.</li><li>`count` - count of bytes to copy.</li></ul></p><hr /></details>
<details><summary>`void` Cpy(`Void*` dest, `Void*` src, `Int32` count)</summary><h5>Summary:</h5><p>memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination.</p><h5>Parameter:</h5><p><ul><li>`dest` - [in,out] destination ptr.</li><li>`src` - [in,out] source ptr.</li><li>`count` - count of bytes to copy.</li></ul></p><hr /></details>
<details><summary>`void` Cpy(`IntPtr` dest, `IntPtr` src, `Int32` count)</summary><h5>Summary:</h5><p>memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination.</p><h5>Parameter:</h5><p><ul><li>`dest` - [in,out] destination ptr.</li><li>`src` - [in,out] source ptr.</li><li>`count` - count of bytes to copy.</li></ul></p><hr /></details>
<details><summary>`IntPtr` Set(`IntPtr` dest, `Int32` value, `Int32` count)</summary><h5>Summary:</h5><p>memset call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char).</p><h5>Parameter:</h5><p><ul><li>`dest` - destination addr.</li><li>`value` - value to be set.</li><li>`count` - count of bytes.</li></ul></p><hr /></details>
<details><summary>`Void*` Set(`Void*` dest, `Int32` value, `Int32` count)</summary><h5>Summary:</h5><p>memset call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char).</p><h5>Parameter:</h5><p><ul><li>`dest` - destination addr.</li><li>`value` - value to be set.</li><li>`count` - count of bytes.</li></ul></p><hr /></details>

___
# `String`

native String class.
```csharp
public class Exomia.Native.String
    : IDisposable

```

### Constructors

&nbsp;&nbsp;&nbsp;&nbsp;`.ctor` String(`String` value)<br />
<details><summary>`.ctor` String(`String` value, `Int32` offset, `Int32` length)</summary><h5>Summary:</h5><p>Initializes a new instance of the `Exomia.Network.Native.String` class.</p><h5>Parameter:</h5><p><ul><li>`value` - The managed string value.</li><li>`offset` - The offset.</li><li>`length` - The length.</li></ul></p><hr /></details>

___
### Properties

<details><summary>`Int32` Length</summary><h5>Summary:</h5><p>return the length of the current string.</p><hr /></details>

___
### Methods

&nbsp;&nbsp;&nbsp;&nbsp;`void` Dispose()<br />

___
