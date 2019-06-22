# <code>Debugger</code>

Debugger utils.
```csharp
public static class Exomia.Native.Debugger

```

## Static Methods

<details><summary><code>Boolean</code> CheckRemoteDebuggerPresent(<code>IntPtr</code> hProcess, <code>Boolean&</code> isDebuggerPresent)</summary><h3>Summary:</h3><p>detects if a native debugger is attached.</p><h3>Parameter:</h3><p><ul><li><code>hProcess</code> - process handle.</li><li><code>isDebuggerPresent</code> - [in,out] true if a native debugger is attached;                                              false otherwise.</li></ul></p><hr /></details>

___
# <code>Diagnostic</code>

A diagnostic.
```csharp
public static class Exomia.Native.Diagnostic

```

## Static Methods

<details><summary><code>Boolean</code> GetSystemTimes(<code>FILETIME&</code> lpIdleTime, <code>FILETIME&</code> lpKernelTime, <code>FILETIME&</code> lpUserTime)</summary><h3>Summary:</h3><p>see <a href="https://msdn.microsoft.com/en-us/library/ms724400(VS.85).aspx">https://msdn.microsoft.com/en-us/library/ms724400(VS.85).aspx</a></p><h3>Parameter:</h3><p><ul><li><code>lpIdleTime</code> - [out] The idle time.</li><li><code>lpKernelTime</code> - [out] The kernel time.</li><li><code>lpUserTime</code> - [out] The user time.</li></ul></p><hr /></details>

___
# <code>Mem</code>

Memory utils.
```csharp
public static class Exomia.Native.Mem

```

## Static Methods

<details><summary><code>Int32</code> Cmp(<code>Void*</code> ptr1, <code>Void*</code> ptr2, <code>Int32</code> count)</summary><h3>Summary:</h3><p>memcmp call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char).</p><h3>Parameter:</h3><p><ul><li><code>ptr1</code> - [in,out] ptr b1.</li><li><code>ptr2</code> - [in,out] ptr 2.</li><li><code>count</code> - bytes to compare.</li></ul></p><hr /></details>
<details><summary><code>void</code> Cpy(<code>Void*</code> dest, <code>Void*</code> src, <code>UInt64</code> count)</summary><h3>Summary:</h3><p>memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination.</p><h3>Parameter:</h3><p><ul><li><code>dest</code> - [in,out] destination ptr.</li><li><code>src</code> - [in,out] source ptr.</li><li><code>count</code> - count of bytes to copy.</li></ul></p><hr /></details>
<details><summary><code>void</code> Cpy(<code>IntPtr</code> dest, <code>IntPtr</code> src, <code>UInt64</code> count)</summary><h3>Summary:</h3><p>memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination.</p><h3>Parameter:</h3><p><ul><li><code>dest</code> - [in,out] destination ptr.</li><li><code>src</code> - [in,out] source ptr.</li><li><code>count</code> - count of bytes to copy.</li></ul></p><hr /></details>
<details><summary><code>void</code> Cpy(<code>Void*</code> dest, <code>Void*</code> src, <code>Int32</code> count)</summary><h3>Summary:</h3><p>memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination.</p><h3>Parameter:</h3><p><ul><li><code>dest</code> - [in,out] destination ptr.</li><li><code>src</code> - [in,out] source ptr.</li><li><code>count</code> - count of bytes to copy.</li></ul></p><hr /></details>
<details><summary><code>void</code> Cpy(<code>IntPtr</code> dest, <code>IntPtr</code> src, <code>Int32</code> count)</summary><h3>Summary:</h3><p>memcpy call Copies the values of num bytes from the location pointed to by source  directly to the memory block pointed to by destination.</p><h3>Parameter:</h3><p><ul><li><code>dest</code> - [in,out] destination ptr.</li><li><code>src</code> - [in,out] source ptr.</li><li><code>count</code> - count of bytes to copy.</li></ul></p><hr /></details>
<details><summary><code>IntPtr</code> Set(<code>IntPtr</code> dest, <code>Int32</code> value, <code>Int32</code> count)</summary><h3>Summary:</h3><p>memset call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char).</p><h3>Parameter:</h3><p><ul><li><code>dest</code> - destination addr.</li><li><code>value</code> - value to be set.</li><li><code>count</code> - count of bytes.</li></ul></p><hr /></details>
<details><summary><code>Void*</code> Set(<code>Void*</code> dest, <code>Int32</code> value, <code>Int32</code> count)</summary><h3>Summary:</h3><p>memset call Sets the first num bytes of the block of memory pointed by ptr to the  specified value (interpreted as an unsigned char).</p><h3>Parameter:</h3><p><ul><li><code>dest</code> - destination addr.</li><li><code>value</code> - value to be set.</li><li><code>count</code> - count of bytes.</li></ul></p><hr /></details>

___
# <code>String</code>

native String class.
```csharp
public class Exomia.Native.String
    : IDisposable

```

## Constructors

<details><summary><code>.ctor</code> String(<code>String</code> value)</summary><h3>Summary:</h3><p>Initializes a new instance of the `Exomia.Network.Native.String` class.</p><h3>Parameter:</h3><p><ul><li><code>value</code> - The managed string value.</li></ul></p><hr /></details>
<details><summary><code>.ctor</code> String(<code>String</code> value, <code>Int32</code> offset, <code>Int32</code> length)</summary><h3>Summary:</h3><p>Initializes a new instance of the `Exomia.Network.Native.String` class.</p><h3>Parameter:</h3><p><ul><li><code>value</code> - The managed string value.</li><li><code>offset</code> - The offset.</li><li><code>length</code> - The length.</li></ul></p><hr /></details>

___
## Properties

<details><summary><code>Int32</code> Length</summary><h3>Summary:</h3><p>return the length of the current string.</p><hr /></details>

___
## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>

___
