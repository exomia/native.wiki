## `ByteArrayAllocator`

A byte array allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayAllocator
    : IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | ByteArrayAllocator(`Int32` size, `Byte` capacity = 64) | Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayAllocator](Exomia.Native.Allocator#bytearrayallocator) class. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte*` | Allocate() | Allocate a new byte array. | 
| `void` | Dispose() | Releases the unmanaged resources used by the Exomia.Native.Allocator.ByteArrayAllocator  and optionally releases the managed resources. | 
| `void` | Free(`Byte*` ptr) | free a byte array. | 


## `ByteArrayPool2Allocator`

A byte array pool 2 allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayPool2Allocator
    : IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | ByteArrayPool2Allocator(`Byte[]` bucketCapacity, `Int32` shift) | Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayPool2Allocator](Exomia.Native.Allocator#bytearraypool2allocator) class. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte*` | Allocate(`Int32` size) | Allocate a new byte array. | 
| `void` | Dispose() | Releases the unmanaged resources used by the  Exomia.Native.Allocator.ByteArrayPool2Allocator and optionally releases the managed  resources. | 
| `void` | Free(`Byte*` ptr, `Int32` size) | free a byte array. | 


## `ByteArrayPoolAllocator`

A byte array pool allocator. This class cannot be inherited.
```csharp
public class Exomia.Native.Allocator.ByteArrayPoolAllocator
    : IDisposable

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | ByteArrayPoolAllocator(`Byte[]` bucketCapacity, `Int32` shift) | Initializes a new instance of the [Exomia.Native.Allocator.ByteArrayPoolAllocator](Exomia.Native.Allocator#bytearraypoolallocator) class. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte*` | Allocate(`Int32` size) | Allocate a new byte array. | 
| `void` | Dispose() | Releases the unmanaged resources used by the  Exomia.Native.Allocator.ByteArrayPoolAllocator and optionally releases the managed  resources. | 
| `void` | Free(`Byte*` ptr, `Int32` size) | free a byte array. | 


