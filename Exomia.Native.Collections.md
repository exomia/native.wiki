# <code>List2<T></code>

a faster list for unmanaged types.
```csharp
public class Exomia.Native.Collections.List2<T>

```

## Constructors

<details><summary><code>.ctor</code> List2`1()</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class.</p><hr /></details>
<details><summary><code>.ctor</code> List2`1(`Int32` capacity)</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class.</p><h5>Parameter:</h5><p><ul><li><code>capacity</code> - The capacity.</li></ul></p><hr /></details>
<details><summary><code>.ctor</code> List2`1(`IEnumerable<T>` collection)</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class.</p><h5>Parameter:</h5><p><ul><li><code>collection</code> - The collection.</li></ul></p><hr /></details>

___
## Properties

<details><summary><code>Int32</code> Capacity</summary><h3>Summary:</h3><p>Sets the capacity.</p><hr /></details>
<details><summary><code>Int32</code> Count</summary><h3>Summary:</h3><p>returns the current number of items in this list.</p><hr /></details>
<details><summary><code>T</code> Item</summary><h3>Summary:</h3><p>returns the item at the specified index.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - index.</li></ul></p><hr /></details>
<details><summary><code>T</code> Item</summary><h3>Summary:</h3><p>returns the item at the specified index.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - index.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> Add(`T&` item)</summary><h3>Summary:</h3><p>Adds item.</p><h5>Parameter:</h5><p><ul><li><code>item</code> - The in T to test for containment.</li></ul></p><hr /></details>
<details><summary><code>void</code> Clear()</summary><h3>Summary:</h3><p>Clears this object to its blank/initial state.</p><hr /></details>
<details><summary><code>Boolean</code> Contains(`T&` item)</summary><h3>Summary:</h3><p>Query if this object contains the given item.</p><h5>Parameter:</h5><p><ul><li><code>item</code> - The in T to test for containment.</li></ul></p><hr /></details>
<details><summary><code>T&</code> Get(`Int32` index)</summary><h3>Summary:</h3><p>Gets a reference t using the given index.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - Zero-based index of the.</li></ul></p><hr /></details>
<details><summary><code>T&</code> Get(`UInt32` index)</summary><h3>Summary:</h3><p>Gets a reference t using the given index.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - Zero-based index of the.</li></ul></p><hr /></details>
<details><summary><code>List2<T></code> GetRange(`Int32` index, `Int32` count)</summary><h3>Summary:</h3><p>Finds the range of the given arguments.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - Zero-based index of the.</li><li><code>count</code> - Returns the current number of items in this list.</li></ul></p><hr /></details>
<details><summary><code>Int32</code> IndexOf(`T&` item, `Int32` startIndex, `Int32` count)</summary><h3>Summary:</h3><p>Searches for the first match.</p><h5>Parameter:</h5><p><ul><li><code>item</code> - The in T to test for containment.</li><li><code>startIndex</code> - The start index.</li><li><code>count</code> - Returns the current number of items in this list.</li></ul></p><hr /></details>
<details><summary><code>void</code> Insert(`Int32` index, `T&` item)</summary><h3>Summary:</h3><p>Inserts.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - Zero-based index of the.</li><li><code>item</code> - The in T to test for containment.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> Remove(`T&` item)</summary><h3>Summary:</h3><p>Removes the given item.</p><h5>Parameter:</h5><p><ul><li><code>item</code> - The in T to test for containment.</li></ul></p><hr /></details>
<details><summary><code>void</code> RemoveAt(`Int32` index)</summary><h3>Summary:</h3><p>Removes at described by index.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - Zero-based index of the.</li></ul></p><hr /></details>
<details><summary><code>void</code> RemoveRange(`Int32` index, `Int32` count)</summary><h3>Summary:</h3><p>Removes the range.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - Zero-based index of the.</li><li><code>count</code> - Returns the current number of items in this list.</li></ul></p><hr /></details>
<details><summary><code>T[]</code> ToArray()</summary><h3>Summary:</h3><p>Convert this object into an array representation.</p><hr /></details>
<details><summary><code>T[]</code> ToArray(`Int32` index)</summary><h3>Summary:</h3><p>Convert this object into an array representation.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - Zero-based index of the.</li></ul></p><hr /></details>
<details><summary><code>T[]</code> ToArray(`Int32` index, `Int32` count)</summary><h3>Summary:</h3><p>Convert this object into an array representation.</p><h5>Parameter:</h5><p><ul><li><code>index</code> - Zero-based index of the.</li><li><code>count</code> - Returns the current number of items in this list.</li></ul></p><hr /></details>

___
