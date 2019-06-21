## `ByteArrayAllocator`

A byte array allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayAllocator
    : IDisposable

```

Constructors

| Type | Name | Summary |
| --- | --- | --- |
| `.ctor` | <details><summary>ByteArrayAllocator(`Int32` size, `Byte` capacity = 64)</summary><br />Parameters:<ul><li>`size` - size.</li><li>`capacity` - (Optional) capacity.</li></ul></details> | Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayAllocator](Exomia.Native.Allocator#bytearrayallocator) class. |


Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Byte*` | Allocate() | Allocate a new byte array. |
| `void` | <details><summary>Dispose()</summary><br />Parameter:<ul><li>`disposing` - True to release both managed and unmanaged resources; false to<br />                release only unmanaged resources.</li></ul></details> | Releases the unmanaged resources used by the Exomia.Native.Allocator.ByteArrayAllocator  and optionally releases the managed resources. |
| `void` | <details><summary>Free(`Byte*` ptr)</summary><br />Parameter:<ul><li>`ptr` - [in,out] ptr.</li></ul></details> | free a byte array. |


## `ByteArrayPool2Allocator`

A byte array pool 2 allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayPool2Allocator
    : IDisposable

```

Constructors

| Type | Name | Summary |
| --- | --- | --- |
| `.ctor` | <details><summary>ByteArrayPool2Allocator(`Byte[]` bucketCapacity, `Int32` shift)</summary><br />Parameters:<ul><li>`bucketCapacity` - bucketCapacity.</li><li>`shift` - shift.</li></ul></details> | Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayPool2Allocator](Exomia.Native.Allocator#bytearraypool2allocator) class. |


Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Byte*` | <details><summary>Allocate(`Int32` size)</summary><br />Parameter:<ul><li>`size` - size to allocate.</li></ul></details> | Allocate a new byte array. |
| `void` | <details><summary>Dispose()</summary><br />Parameter:<ul><li>`disposing` - True to release both managed and unmanaged resources; false to<br />                release only unmanaged resources.</li></ul></details> | Releases the unmanaged resources used by the  Exomia.Native.Allocator.ByteArrayPool2Allocator and optionally releases the managed  resources. |
| `void` | <details><summary>Free(`Byte*` ptr, `Int32` size)</summary><br />Parameters:<ul><li>`ptr` - [in,out] ptr.</li><li>`size` - size of ptr.</li></ul></details> | free a byte array. |


## `ByteArrayPoolAllocator`

A byte array pool allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayPoolAllocator
    : IDisposable

```

Constructors

| Type | Name | Summary |
| --- | --- | --- |
| `.ctor` | <details><summary>ByteArrayPoolAllocator(`Byte[]` bucketCapacity, `Int32` shift)</summary><br />Parameters:<ul><li>`bucketCapacity` - bucketCapacity.</li><li>`shift` - shift.</li></ul></details> | Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayPoolAllocator](Exomia.Native.Allocator#bytearraypoolallocator) class. |


Methods

| Type | Name | Summary |
| --- | --- | --- |
| `Byte*` | <details><summary>Allocate(`Int32` size)</summary><br />Parameter:<ul><li>`size` - size to allocate.</li></ul></details> | Allocate a new byte array. |
| `void` | <details><summary>Dispose()</summary><br />Parameter:<ul><li>`disposing` - True to release both managed and unmanaged resources; false to<br />                release only unmanaged resources.</li></ul></details> | Releases the unmanaged resources used by the  Exomia.Native.Allocator.ByteArrayPoolAllocator and optionally releases the managed  resources. |
| `void` | <details><summary>Free(`Byte*` ptr, `Int32` size)</summary><br />Parameters:<ul><li>`ptr` - [in,out] ptr.</li><li>`size` - size of ptr.</li></ul></details> | free a byte array. |


