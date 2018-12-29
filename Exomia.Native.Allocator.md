## `ByteArrayAllocator`

UnsafeByteArrayAllocator class
```csharp
public class Exomia.Native.Allocator.ByteArrayAllocator
    : IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte*` | Allocate() | Allocate a new byte array | 
| `void` | Dispose() |  | 
| `void` | Free(`Byte*` ptr) | free a byte array | 


## `ByteArrayPool2Allocator`

UnsafeByteArrayAllocator2 class
```csharp
public class Exomia.Native.Allocator.ByteArrayPool2Allocator
    : IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte*` | Allocate(`Int32` size) | Allocate a new byte array | 
| `void` | Dispose() |  | 
| `void` | Free(`Byte*` ptr, `Int32` size) | free a byte array | 


## `ByteArrayPoolAllocator`

UnsafeByteArrayAllocator2 class
```csharp
public class Exomia.Native.Allocator.ByteArrayPoolAllocator
    : IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte*` | Allocate(`Int32` size) | Allocate a new byte array | 
| `void` | Dispose() |  | 
| `void` | Free(`Byte*` ptr, `Int32` size) | free a byte array | 


