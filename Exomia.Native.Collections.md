## `List2<T>`

a faster list for unmanaged types.
```csharp
public class Exomia.Native.Collections.List2<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Capacity | Sets the capacity. | 
| `Int32` | Count | returns the current number of items in this list. | 
| `T` | Item | returns the item at the specified index. | 
| `T` | Item | returns the item at the specified index. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`T&` item) | Adds item. | 
| `void` | Clear() | Clears this object to its blank/initial state. | 
| `Boolean` | Contains(`T&` item) | Query if this object contains the given item. | 
| `T&` | Get(`Int32` index) | Gets a reference t using the given index. | 
| `T&` | Get(`UInt32` index) | Gets a reference t using the given index. | 
| `List2<T>` | GetRange(`Int32` index, `Int32` count) | Finds the range of the given arguments. | 
| `Int32` | IndexOf(`T&` item, `Int32` startIndex, `Int32` count) | Searches for the first match. | 
| `void` | Insert(`Int32` index, `T&` item) | Inserts. | 
| `Boolean` | Remove(`T&` item) | Removes the given item. | 
| `void` | RemoveAt(`Int32` index) | Removes at described by index. | 
| `void` | RemoveRange(`Int32` index, `Int32` count) | Removes the range. | 
| `T[]` | ToArray() | Convert this object into an array representation. | 
| `T[]` | ToArray(`Int32` index) | Convert this object into an array representation. | 
| `T[]` | ToArray(`Int32` index, `Int32` count) | Convert this object into an array representation. | 


