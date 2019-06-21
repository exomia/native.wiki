# `ByteArrayAllocator`

A byte array allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayAllocator
    : IDisposable

```

### Constructors

<details><summary>`.ctor` ByteArrayAllocator(`Int32` size, `Byte` capacity = 64)</summary><h5>Summary:</h5><p>Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayAllocator](Exomia.Native.Allocator#bytearrayallocator) class.</p><h5>Parameter:</h5><p><ul><li>`size` - size.</li><li>`capacity` - (Optional) capacity.</li></ul></p><hr /></details>

___
### Methods

<details><summary>`Byte*` Allocate()</summary><h5>Summary:</h5><p>Allocate a new byte array.</p><hr /></details>
&nbsp;&nbsp;&nbsp;&nbsp;`void` Dispose()<br />
<details><summary>`void` Free(`Byte*` ptr)</summary><h5>Summary:</h5><p>free a byte array.</p><h5>Parameter:</h5><p><ul><li>`ptr` - [in,out] ptr.</li></ul></p><hr /></details>

___
# `ByteArrayPool2Allocator`

A byte array pool 2 allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayPool2Allocator
    : IDisposable

```

### Constructors

<details><summary>`.ctor` ByteArrayPool2Allocator(`Byte[]` bucketCapacity, `Int32` shift)</summary><h5>Summary:</h5><p>Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayPool2Allocator](Exomia.Native.Allocator#bytearraypool2allocator) class.</p><h5>Parameter:</h5><p><ul><li>`bucketCapacity` - bucketCapacity.</li><li>`shift` - shift.</li></ul></p><hr /></details>

___
### Methods

<details><summary>`Byte*` Allocate(`Int32` size)</summary><h5>Summary:</h5><p>Allocate a new byte array.</p><h5>Parameter:</h5><p><ul><li>`size` - size to allocate.</li></ul></p><hr /></details>
&nbsp;&nbsp;&nbsp;&nbsp;`void` Dispose()<br />
<details><summary>`void` Free(`Byte*` ptr, `Int32` size)</summary><h5>Summary:</h5><p>free a byte array.</p><h5>Parameter:</h5><p><ul><li>`ptr` - [in,out] ptr.</li><li>`size` - size of ptr.</li></ul></p><hr /></details>

___
# `ByteArrayPoolAllocator`

A byte array pool allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayPoolAllocator
    : IDisposable

```

### Constructors

<details><summary>`.ctor` ByteArrayPoolAllocator(`Byte[]` bucketCapacity, `Int32` shift)</summary><h5>Summary:</h5><p>Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayPoolAllocator](Exomia.Native.Allocator#bytearraypoolallocator) class.</p><h5>Parameter:</h5><p><ul><li>`bucketCapacity` - bucketCapacity.</li><li>`shift` - shift.</li></ul></p><hr /></details>

___
### Methods

<details><summary>`Byte*` Allocate(`Int32` size)</summary><h5>Summary:</h5><p>Allocate a new byte array.</p><h5>Parameter:</h5><p><ul><li>`size` - size to allocate.</li></ul></p><hr /></details>
&nbsp;&nbsp;&nbsp;&nbsp;`void` Dispose()<br />
<details><summary>`void` Free(`Byte*` ptr, `Int32` size)</summary><h5>Summary:</h5><p>free a byte array.</p><h5>Parameter:</h5><p><ul><li>`ptr` - [in,out] ptr.</li><li>`size` - size of ptr.</li></ul></p><hr /></details>

___
