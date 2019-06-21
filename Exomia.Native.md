## `Debugger`

Debugger utils.
```csharp
public static class Exomia.Native.Debugger

```

Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Boolean` | <details><summary>CheckRemoteDebuggerPresent(`IntPtr` hProcess, `Boolean&` isDebuggerPresent)</summary><br />Parameters:<ul><li>`hProcess` - process handle.</li><li>`isDebuggerPresent` - [in,out] true if a native debugger is attached;<br />                                             false otherwise.</li></ul></details> | detects if a native debugger is attached. |


## `Diagnostic`

A diagnostic.
```csharp
public static class Exomia.Native.Diagnostic

```

Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Boolean` | <details><summary>GetSystemTimes(`FILETIME&` lpIdleTime, `FILETIME&` lpKernelTime, `FILETIME&` lpUserTime)</summary><br />Parameters:<ul><li>`lpIdleTime` - [out] The idle time.</li><li>`lpKernelTime` - [out] The kernel time.</li><li>`lpUserTime` - [out] The user time.</li></ul></details> | &lt;see href="&gt;https://msdn.microsoft.com/en-us/library/ms724400(VS.85).aspx" /&gt; |


## `Mem`

Memory utils.
```csharp
public static class Exomia.Native.Mem

```

Static Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Int32` | <details><summary>Cmp(`Void*` ptr1, `Void*` ptr2, `Int32` count)</summary><br />Parameters:<ul><li>`ptr1` - [in,out] ptr b1.</li><li>`ptr2` - [in,out] ptr 2.</li><li>`count` - bytes to compare.</li></ul></details> | memcmp call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char). |
| `void` | <details><summary>Cpy(`Void*` dest, `Void*` src, `UInt64` count)</summary><br />Parameters:<ul><li>`dest` - [in,out] destination ptr.</li><li>`src` - [in,out] source ptr.</li><li>`count` - count of bytes to copy.</li></ul></details> | memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination. |
| `void` | <details><summary>Cpy(`IntPtr` dest, `IntPtr` src, `UInt64` count)</summary><br />Parameters:<ul><li>`dest` - [in,out] destination ptr.</li><li>`src` - [in,out] source ptr.</li><li>`count` - count of bytes to copy.</li></ul></details> | memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination. |
| `void` | <details><summary>Cpy(`Void*` dest, `Void*` src, `Int32` count)</summary><br />Parameters:<ul><li>`dest` - [in,out] destination ptr.</li><li>`src` - [in,out] source ptr.</li><li>`count` - count of bytes to copy.</li></ul></details> | memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination. |
| `void` | <details><summary>Cpy(`IntPtr` dest, `IntPtr` src, `Int32` count)</summary><br />Parameters:<ul><li>`dest` - [in,out] destination ptr.</li><li>`src` - [in,out] source ptr.</li><li>`count` - count of bytes to copy.</li></ul></details> | memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination. |
| `IntPtr` | <details><summary>Set(`IntPtr` dest, `Int32` value, `Int32` count)</summary><br />Parameters:<ul><li>`dest` - destination addr.</li><li>`value` - value to be set.</li><li>`count` - count of bytes.</li></ul></details> | memset call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char). |
| `Void*` | <details><summary>Set(`Void*` dest, `Int32` value, `Int32` count)</summary><br />Parameters:<ul><li>`dest` - destination addr.</li><li>`value` - value to be set.</li><li>`count` - count of bytes.</li></ul></details> | memset call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char). |


## `String`

native String class.
```csharp
public class Exomia.Native.String
    : IDisposable

```

Constructors

| Type | Name | Summary |
| --- | --- | --- |
| `.ctor` | String(`String` value) |  |
| `.ctor` | String(`String` value, `Int32` offset, `Int32` length) |  |


Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Int32` | Length | return the length of the current string. |


Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | <details><summary>Dispose()</summary><br />Parameter:<ul><li>`disposing` - True to release both managed and unmanaged resources; false to<br />                                     release only unmanaged resources.</li></ul></details> | Releases the unmanaged resources used by the Exomia.Native.String and optionally releases  the managed resources. |


