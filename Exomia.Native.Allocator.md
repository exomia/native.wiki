# <code>ByteArrayAllocator</code>

A byte array allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayAllocator
    : IDisposable

```

## Constructors

<details><summary><code>.ctor</code> ByteArrayAllocator(<code>Int32</code> size, <code>Byte</code> capacity = 64)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Native.Allocator#bytearrayallocator">Exomia.Native.Allocator.ByteArrayAllocator</a> class.</p><h3>Parameter:</h3><p><ul><li><code>size</code> - size.</li><li><code>capacity</code> - (Optional) capacity.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>Byte*</code> Allocate()</summary><h3>Summary:</h3><p>Allocate a new byte array.</p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<details><summary><code>void</code> Free(<code>Byte*</code> ptr)</summary><h3>Summary:</h3><p>free a byte array.</p><h3>Parameter:</h3><p><ul><li><code>ptr</code> - [in,out] ptr.</li></ul></p><hr /></details>

___
# <code>ByteArrayPool2Allocator</code>

A byte array pool 2 allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayPool2Allocator
    : IDisposable

```

## Constructors

<details><summary><code>.ctor</code> ByteArrayPool2Allocator(<code>Byte[]</code> bucketCapacity, <code>Int32</code> shift)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Native.Allocator#bytearraypool2allocator">Exomia.Native.Allocator.ByteArrayPool2Allocator</a> class.</p><h3>Parameter:</h3><p><ul><li><code>bucketCapacity</code> - bucketCapacity.</li><li><code>shift</code> - shift.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>Byte*</code> Allocate(<code>Int32</code> size)</summary><h3>Summary:</h3><p>Allocate a new byte array.</p><h3>Parameter:</h3><p><ul><li><code>size</code> - size to allocate.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<details><summary><code>void</code> Free(<code>Byte*</code> ptr, <code>Int32</code> size)</summary><h3>Summary:</h3><p>free a byte array.</p><h3>Parameter:</h3><p><ul><li><code>ptr</code> - [in,out] ptr.</li><li><code>size</code> - size of ptr.</li></ul></p><hr /></details>

___
# <code>ByteArrayPoolAllocator</code>

A byte array pool allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayPoolAllocator
    : IDisposable

```

## Constructors

<details><summary><code>.ctor</code> ByteArrayPoolAllocator(<code>Byte[]</code> bucketCapacity, <code>Int32</code> shift)</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Native.Allocator#bytearraypoolallocator">Exomia.Native.Allocator.ByteArrayPoolAllocator</a> class.</p><h3>Parameter:</h3><p><ul><li><code>bucketCapacity</code> - bucketCapacity.</li><li><code>shift</code> - shift.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>Byte*</code> Allocate(<code>Int32</code> size)</summary><h3>Summary:</h3><p>Allocate a new byte array.</p><h3>Parameter:</h3><p><ul><li><code>size</code> - size to allocate.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>
<details><summary><code>void</code> Free(<code>Byte*</code> ptr, <code>Int32</code> size)</summary><h3>Summary:</h3><p>free a byte array.</p><h3>Parameter:</h3><p><ul><li><code>ptr</code> - [in,out] ptr.</li><li><code>size</code> - size of ptr.</li></ul></p><hr /></details>

___
