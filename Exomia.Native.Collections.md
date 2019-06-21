## `List2<T>`

a faster list for unmanaged types.
```csharp
public class Exomia.Native.Collections.List2<T>

```

Constructors

| Type | Name | Summary |
| --- | --- | --- |
| `.ctor` | List2`1() | Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class. |
| `.ctor` | List2`1(`Int32` capacity) | Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class. |
| `.ctor` | List2`1(`IEnumerable<T>` collection) | Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class. |


Properties

| Type | Name | Summary |
| --- | --- | --- |
| `Int32` | Capacity | Sets the capacity. |
| `Int32` | Count | returns the current number of items in this list. |
| `T` | <details><summary>Item</summary><br />Parameter:<ul><li>`index` - index.</li></ul></details> | returns the item at the specified index. |
| `T` | <details><summary>Item</summary><br />Parameter:<ul><li>`index` - index.</li></ul></details> | returns the item at the specified index. |


Methods

| Type | Name | Summary |
| --- | --- | --- |
| `void` | <details><summary>Add(`T&` item)</summary><br />Parameter:<ul><li>`item` - The in T to test for containment.</li></ul></details> | Adds item. |
| `void` | Clear() | Clears this object to its blank/initial state. |
| `Boolean` | <details><summary>Contains(`T&` item)</summary><br />Parameter:<ul><li>`item` - The in T to test for containment.</li></ul></details> | Query if this object contains the given item. |
| `T&` | <details><summary>Get(`Int32` index)</summary><br />Parameter:<ul><li>`index` - Zero-based index of the.</li></ul></details> | Gets a reference t using the given index. |
| `T&` | <details><summary>Get(`UInt32` index)</summary><br />Parameter:<ul><li>`index` - Zero-based index of the.</li></ul></details> | Gets a reference t using the given index. |
| `List2<T>` | <details><summary>GetRange(`Int32` index, `Int32` count)</summary><br />Parameters:<ul><li>`index` - Zero-based index of the.</li><li>`count` - Returns the current number of items in this list.</li></ul></details> | Finds the range of the given arguments. |
| `Int32` | <details><summary>IndexOf(`T&` item, `Int32` startIndex, `Int32` count)</summary><br />Parameters:<ul><li>`item` - The in T to test for containment.</li><li>`startIndex` - The start index.</li><li>`count` - Returns the current number of items in this list.</li></ul></details> | Searches for the first match. |
| `void` | <details><summary>Insert(`Int32` index, `T&` item)</summary><br />Parameters:<ul><li>`index` - Zero-based index of the.</li><li>`item` - The in T to test for containment.</li></ul></details> | Inserts. |
| `Boolean` | <details><summary>Remove(`T&` item)</summary><br />Parameter:<ul><li>`item` - The in T to test for containment.</li></ul></details> | Removes the given item. |
| `void` | <details><summary>RemoveAt(`Int32` index)</summary><br />Parameter:<ul><li>`index` - Zero-based index of the.</li></ul></details> | Removes at described by index. |
| `void` | <details><summary>RemoveRange(`Int32` index, `Int32` count)</summary><br />Parameters:<ul><li>`index` - Zero-based index of the.</li><li>`count` - Returns the current number of items in this list.</li></ul></details> | Removes the range. |
| `T[]` | ToArray() | Convert this object into an array representation. |
| `T[]` | ToArray(`Int32` index) | Convert this object into an array representation. |
| `T[]` | ToArray(`Int32` index, `Int32` count) | Convert this object into an array representation. |


