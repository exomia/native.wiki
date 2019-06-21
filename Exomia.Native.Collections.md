# <code>List2<T></code>

a faster list for unmanaged types.
```csharp
public class Exomia.Native.Collections.List2<T>

```

## Constructors

<details><summary><code>.ctor</code> List2`1()</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class.</p><hr /></details>
<details><summary><code>.ctor</code> List2`1(<code>Int32</code> capacity)</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class.</p><h3>Parameter:</h3><p><ul><li><code>capacity</code> - The capacity.</li></ul></p><hr /></details>
<details><summary><code>.ctor</code> List2`1(<code>IEnumerable<T></code> collection)</summary><h3>Summary:</h3><p>Initializes a new instance of the &lt;see cref="List2&lt;T&gt;"/&gt; class.</p><h3>Parameter:</h3><p><ul><li><code>collection</code> - The collection.</li></ul></p><hr /></details>

___
## Properties

<details><summary><code>Int32</code> Capacity</summary><h3>Summary:</h3><p>Sets the capacity.</p><hr /></details>
<details><summary><code>Int32</code> Count</summary><h3>Summary:</h3><p>returns the current number of items in this list.</p><hr /></details>
<details><summary><code>T</code> Item</summary><h3>Summary:</h3><p>returns the item at the specified index.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - index.</li></ul></p><hr /></details>
<details><summary><code>T</code> Item</summary><h3>Summary:</h3><p>returns the item at the specified index.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - index.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> Add(<code>T&</code> item)</summary><h3>Summary:</h3><p>Adds item.</p><h3>Parameter:</h3><p><ul><li><code>item</code> - The in T to test for containment.</li></ul></p><hr /></details>
<details><summary><code>void</code> Clear()</summary><h3>Summary:</h3><p>Clears this object to its blank/initial state.</p><hr /></details>
<details><summary><code>Boolean</code> Contains(<code>T&</code> item)</summary><h3>Summary:</h3><p>Query if this object contains the given item.</p><h3>Parameter:</h3><p><ul><li><code>item</code> - The in T to test for containment.</li></ul></p><hr /></details>
<details><summary><code>T&</code> Get(<code>Int32</code> index)</summary><h3>Summary:</h3><p>Gets a reference t using the given index.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the.</li></ul></p><hr /></details>
<details><summary><code>T&</code> Get(<code>UInt32</code> index)</summary><h3>Summary:</h3><p>Gets a reference t using the given index.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the.</li></ul></p><hr /></details>
<details><summary><code>List2<T></code> GetRange(<code>Int32</code> index, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Finds the range of the given arguments.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the.</li><li><code>count</code> - Returns the current number of items in this list.</li></ul></p><hr /></details>
<details><summary><code>Int32</code> IndexOf(<code>T&</code> item, <code>Int32</code> startIndex, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Searches for the first match.</p><h3>Parameter:</h3><p><ul><li><code>item</code> - The in T to test for containment.</li><li><code>startIndex</code> - The start index.</li><li><code>count</code> - Returns the current number of items in this list.</li></ul></p><hr /></details>
<details><summary><code>void</code> Insert(<code>Int32</code> index, <code>T&</code> item)</summary><h3>Summary:</h3><p>Inserts.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the.</li><li><code>item</code> - The in T to test for containment.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> Remove(<code>T&</code> item)</summary><h3>Summary:</h3><p>Removes the given item.</p><h3>Parameter:</h3><p><ul><li><code>item</code> - The in T to test for containment.</li></ul></p><hr /></details>
<details><summary><code>void</code> RemoveAt(<code>Int32</code> index)</summary><h3>Summary:</h3><p>Removes at described by index.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the.</li></ul></p><hr /></details>
<details><summary><code>void</code> RemoveRange(<code>Int32</code> index, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Removes the range.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the.</li><li><code>count</code> - Returns the current number of items in this list.</li></ul></p><hr /></details>
<details><summary><code>T[]</code> ToArray()</summary><h3>Summary:</h3><p>Convert this object into an array representation.</p><hr /></details>
<details><summary><code>T[]</code> ToArray(<code>Int32</code> index)</summary><h3>Summary:</h3><p>Convert this object into an array representation.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the.</li></ul></p><hr /></details>
<details><summary><code>T[]</code> ToArray(<code>Int32</code> index, <code>Int32</code> count)</summary><h3>Summary:</h3><p>Convert this object into an array representation.</p><h3>Parameter:</h3><p><ul><li><code>index</code> - Zero-based index of the.</li><li><code>count</code> - Returns the current number of items in this list.</li></ul></p><hr /></details>

___
