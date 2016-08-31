Source: https://jeffknupp.com/blog/2015/08/30/python-dictionaries/

# Dictionary

## AKA

"Associate Array", "Map", "Hash Map", "Unordered Map"

## Library

_built-in_

## Description

Contains a series of key -> value mappings where the "key" is of any type that is _hashable_ (meaning it has both a `__eq__()` and a `__hash__()` method). The "value" may be of any type and value types need not be homogeneous.

That means, for example, we can have a dictionary where some keys map to strings and others to ints. Probably not a great idea in practice, but there's nothing stopping you from doing it.

### What Makes it Special

The conceptual implementation is that of a hash table, so checks for existence are quite fast. That means we can determine if a specific `key` is present in the dictionary without needing to examine every element (which gets slower as the dictionary gets bigger). The Python interpreter can just go to the location `key` "should be" at (if it's in the dictionary) and see if `key` is actually there.

## Construction

### Literal

*   `{}`: pair of braces for empty dictionary
*   `{1:2, 3:4}`: comma-separated list of the form `key: value` enclosed by braces

    #### Constructor

*   `dict(one=2, three=4)`: using `dict()` with _keyword arguments_ mapping keys to values (where `one` and `two` are valid identifiers)

*   `dict([(1, 2), (3, 4)])`: using `dict()` with an iterable containing iterables with exactly two objects, the key and value
*   `dict(zip([1, 3], [2, 4]))`: using `dict()` with two iterables of equal length; the first contains a list of keys and the second contains their associated values.
*   `dict({1:2, 3:4})`: using `dict()` with the literal form as an argument. This is silly. Why would you want this?

## Mutability

`mutable`

## Ordering

`undefined`

## When to Use It

When describing what you want to do, if you use the word "map" (or "match"), chances are good you need a dictionary. Use whenever a mapping from a key to a value is required.

## Example Usage

<div class="codehilite">

<pre><span class="n">state_capitals</span><span class="o">=</span><span class="p">{</span>
    <span class="err">'</span><span class="n">New</span> <span class="n">York</span><span class="err">'</span><span class="o">:</span> <span class="err">'</span><span class="n">Albany</span><span class="err">'</span><span class="p">,</span>
    <span class="err">'</span><span class="n">New</span> <span class="n">Jersey</span><span class="err">'</span><span class="o">:</span> <span class="err">'</span><span class="n">Trenton</span><span class="err">'</span><span class="p">,</span>
    <span class="p">}</span>
</pre>

</div>

"New York" is a _key_ and "Albany" is a _value_. This allows us to retrieve a state's capital if we have the state's name by doing `capital = state_capitals[state]`

### How **Not** to Use It

_Remember, the great thing about dictionaries is we can find a value instantly, without needing to search through the whole dictionary manually, using the form `value = my_dict['key']` or `value = my_dict.get('key', None)`._

**If you're searching for a value in a dictionary and you use a `for` loop, you're doing it wrong. Stop, go back, and read the previous statement.**

All too often in beginner code I see the equivalent of the following (continuing the previous example):

<div class="codehilite">

<pre><span class="n">state_im_looking_for</span> <span class="o">=</span> <span class="err">'</span><span class="n">New</span> <span class="n">Jersey</span><span class="err">'</span>
<span class="n">my_capital</span> <span class="o">=</span> <span class="err">''</span>

<span class="k">for</span> <span class="n">state</span> <span class="n">in</span> <span class="n">state_capitals</span><span class="o">:</span>
    <span class="k">if</span> <span class="n">state</span> <span class="o">==</span> <span class="n">state_im_looking_for</span><span class="o">:</span>
        <span class="n">my_capital</span> <span class="o">=</span> <span class="n">state_capitals</span><span class="p">[</span><span class="n">state</span><span class="p">]</span>
</pre>

</div>

**Or like this:**

<div class="codehilite">

<pre><span class="n">state_im_looking_for</span> <span class="o">=</span> <span class="err">'</span><span class="n">New</span> <span class="n">Jersey</span><span class="err">'</span>
<span class="n">my_capital</span> <span class="o">=</span> <span class="err">''</span>

<span class="k">for</span> <span class="n">state</span><span class="p">,</span> <span class="n">capital</span> <span class="n">in</span> <span class="n">state_capitals</span><span class="p">.</span><span class="n">items</span><span class="p">()</span><span class="o">:</span>
    <span class="k">if</span> <span class="n">state</span> <span class="o">==</span> <span class="n">state_im_looking_for</span><span class="o">:</span>
        <span class="n">my_capital</span> <span class="o">=</span> <span class="n">capital</span>
</pre>

</div>

## Methods and Uses

### `d.clear()`

Remove all entries in `d`

#### Returns

N/A

#### Raises

N/A

#### Examples

Delete all items in a dictionary

<div class="codehilite">

<pre><span class="n">d</span><span class="p">.</span><span class="n">clear</span><span class="p">()</span>
</pre>

</div>

### `d.copy()`

Make a _shallow_ copy of `d`. The dictionary returned by `d.copy()` will have the same references as `d`, not copies of the items.

#### Returns

A new `dict`, representing a _shallow_ copy of `d`

#### Raises

N/A

#### Examples

Create copy of a dictionary

<div class="codehilite">

<pre><span class="n">d</span> <span class="o">=</span> <span class="p">{</span><span class="mi">1</span><span class="o">:</span> <span class="sc">'a'</span><span class="p">,</span> <span class="mi">2</span><span class="o">:</span> <span class="sc">'b'</span><span class="p">,</span> <span class="mi">3</span><span class="o">:</span> <span class="sc">'c'</span><span class="p">}</span>
<span class="n">copied_dict</span> <span class="o">=</span> <span class="n">d</span><span class="p">.</span><span class="n">copy</span><span class="p">()</span>
<span class="n">copied_dict</span> <span class="err">#</span> <span class="p">{</span><span class="mi">1</span><span class="o">:</span> <span class="sc">'a'</span><span class="p">,</span> <span class="mi">2</span><span class="o">:</span> <span class="sc">'b'</span><span class="p">,</span> <span class="mi">3</span><span class="o">:</span> <span class="sc">'c'</span><span class="p">}</span>
<span class="n">d</span><span class="p">[</span><span class="mi">1</span><span class="p">]</span> <span class="o">=</span> <span class="sc">'z'</span>
<span class="n">copied_dict</span> <span class="err">#</span> <span class="p">{</span><span class="mi">1</span><span class="o">:</span> <span class="sc">'a'</span><span class="p">,</span> <span class="mi">2</span><span class="o">:</span> <span class="sc">'b'</span><span class="p">,</span> <span class="mi">3</span><span class="o">:</span> <span class="sc">'c'</span><span class="p">}</span>
</pre>

</div>

### `del k[d]`

Used to remove a value from a dictionary

#### Returns

N/A

#### Raises

`KeyError` if key is not in dictionary

#### Examples

Delete entry with key 'hello'

<div class="codehilite">

<pre><span class="n">my_dictionary</span> <span class="o">=</span> <span class="p">{</span><span class="err">'</span><span class="n">hello</span><span class="err">'</span><span class="o">:</span> <span class="mi">1</span><span class="p">,</span> <span class="err">'</span><span class="n">goodbye</span><span class="err">'</span><span class="o">:</span> <span class="mi">2</span><span class="p">}</span>
<span class="n">del</span> <span class="n">my_dictionary</span><span class="p">[</span><span class="err">'</span><span class="n">hello</span><span class="err">'</span><span class="p">]</span>
<span class="n">print</span><span class="p">(</span><span class="n">my_dictionary</span><span class="p">)</span>
<span class="cp"># {'goodbye': 2}</span>
</pre>

</div>

### `dict.fromkeys(seq[, value])`

Create a new dictionary with the same keys as `seq`. If `value` is provided, each item's value is set to `value`. If `value` is not set, all item values are set to `None`

#### Returns

N/A

#### Raises

N/A

#### Examples

Create a dictionary from a list with all values initialized to 0

<div class="codehilite">

<pre><span class="n">my_list</span> <span class="o">=</span> <span class="p">[</span><span class="mi">1</span><span class="p">,</span> <span class="mi">2</span><span class="p">,</span> <span class="mi">3</span><span class="p">]</span>
<span class="n">my_dictionary</span> <span class="o">=</span> <span class="n">dict</span><span class="p">.</span><span class="n">fromkeys</span><span class="p">(</span><span class="n">my_list</span><span class="p">,</span> <span class="mi">0</span><span class="p">)</span>
<span class="n">my_dictionary</span> <span class="err">#</span> <span class="p">{</span><span class="mi">1</span><span class="o">:</span> <span class="mi">0</span><span class="p">,</span> <span class="mi">2</span><span class="o">:</span> <span class="mi">0</span><span class="p">,</span> <span class="mi">3</span><span class="o">:</span> <span class="mi">0</span><span class="p">}</span>
</pre>

</div>

Create a dictionary from a dictionary with all values automatically initialized to `None`

<div class="codehilite">

<pre><span class="n">my_dictionary</span> <span class="o">=</span> <span class="p">{</span><span class="mi">1</span><span class="o">:</span> <span class="mi">1</span><span class="p">,</span> <span class="mi">2</span><span class="o">:</span> <span class="mi">2</span><span class="p">,</span> <span class="mi">3</span><span class="o">:</span> <span class="mi">3</span><span class="p">}</span>
<span class="n">new_dictionary</span> <span class="o">=</span> <span class="n">dict</span><span class="p">.</span><span class="n">fromkeys</span><span class="p">(</span><span class="n">my_dictionary</span><span class="p">)</span>
<span class="n">my_dictionary</span> <span class="err">#</span> <span class="p">{</span><span class="mi">1</span><span class="o">:</span> <span class="n">None</span><span class="p">,</span> <span class="mi">2</span><span class="o">:</span> <span class="n">None</span><span class="p">,</span> <span class="mi">3</span><span class="o">:</span> <span class="n">None</span><span class="p">}</span>
</pre>

</div>

### `d.get(key[, default)`

Used to retrieve the value associated with key `key`. The value of `default` is returned if `key` is not in `d` (rather than raising a `KeyError`). The default value of `default` is `None`.

#### Returns

Roughly equivalent to:

<div class="codehilite">

<pre><span class="n">def</span> <span class="n">get</span><span class="p">(</span><span class="n">key</span><span class="p">,</span> <span class="k">default</span><span class="o">=</span><span class="n">None</span><span class="p">)</span><span class="o">:</span>
    <span class="k">if</span> <span class="n">key</span> <span class="n">in</span> <span class="n">d</span><span class="o">:</span>
        <span class="k">return</span> <span class="n">d</span><span class="p">[</span><span class="n">k</span><span class="p">]</span>
    <span class="nl">else:</span>
        <span class="k">return</span> <span class="k">default</span>
</pre>

</div>

#### Raises

N/A

#### Examples

Get a key's value or `None` if the key isn't present

<div class="codehilite">

<pre><span class="p">{</span><span class="mi">1</span><span class="o">:</span> <span class="sc">'a'</span><span class="p">,</span> <span class="mi">2</span><span class="o">:</span> <span class="sc">'b'</span><span class="p">}.</span><span class="n">get</span><span class="p">(</span><span class="mi">3</span><span class="p">)</span>
</pre>

</div>

### `k in d`

Used to iterate over the keys, values, or both of the dictionary.

#### Returns

N/A

#### Raises

N/A

#### Examples

Iterate over keys

<div class="codehilite">

<pre><span class="k">for</span> <span class="n">key</span> <span class="n">in</span> <span class="n">my_dictionary</span><span class="o">:</span>
</pre>

</div>

Iterate over `(key, value)` tuples

<div class="codehilite">

<pre><span class="k">for</span> <span class="n">key</span><span class="p">,</span> <span class="n">value</span> <span class="n">in</span> <span class="n">my_dictionary</span><span class="p">.</span><span class="n">items</span><span class="p">()</span><span class="o">:</span>
</pre>

</div>

Iterate over values

<div class="codehilite">

<pre><span class="k">for</span> <span class="n">value</span> <span class="n">in</span> <span class="n">my_dictionary</span><span class="p">.</span><span class="n">values</span><span class="p">()</span><span class="o">:</span>
</pre>

</div>

Check for existence

<div class="codehilite">

<pre><span class="n">haystack</span> <span class="o">=</span> <span class="p">{}</span>
<span class="cp"># ...</span>
<span class="k">if</span> <span class="err">'</span><span class="n">needle</span><span class="err">'</span> <span class="n">in</span> <span class="n">haystack</span><span class="o">:</span>
</pre>

</div>

### `iter(d)`

Used to iterate over the keys of `d`

#### Returns

An `iterator` which iterates over the keys of `d`

#### Raises

`StopIteration` when `d` has no more keys

#### Examples

Iterate over keys

<div class="codehilite">

<pre><span class="k">for</span> <span class="n">key</span> <span class="n">in</span> <span class="n">my_dictionary</span><span class="o">:</span>
</pre>

</div>

### `d[key]`

Used to access the value corresponding to the key `key` in `d`.

#### Returns

Value associated with the key (heterogeneous)

#### Raises

`KeyError` when `key` is not a member of `d`.

#### Examples

<div class="codehilite">

<pre><span class="n">capitals</span> <span class="o">=</span> <span class="p">{</span><span class="err">'</span><span class="n">New</span> <span class="n">York</span><span class="err">'</span><span class="o">:</span> <span class="err">'</span><span class="n">Albany</span><span class="err">'</span><span class="p">}</span><span class="err">`</span>
<span class="n">capital_of_ny</span> <span class="o">=</span> <span class="n">capitals</span><span class="p">[</span><span class="err">'</span><span class="n">New</span> <span class="n">York</span><span class="err">'</span><span class="p">]</span><span class="err">`</span>
<span class="n">print</span> <span class="n">capital_of_ny</span><span class="err">`</span>
<span class="err">'</span><span class="n">Albany</span><span class="err">'</span>
</pre>

</div>

### `len(d)`

Used to determine the number of entries in a dictionary

#### Returns

Length of dictionary `d`

#### Raises

N/A

#### Examples

<div class="codehilite">

<pre><span class="n">print</span> <span class="err">'</span><span class="n">dictionary</span> <span class="n">has</span> <span class="p">{}</span> <span class="n">entries</span><span class="err">'</span><span class="p">.</span><span class="n">format</span><span class="p">(</span><span class="n">len</span><span class="p">(</span><span class="n">d</span><span class="p">))</span>
</pre>

</div>

### `k not in d`

Used for negative existence check. Equivalent to `not key in value`

#### Returns

`True` if `key` is not in `value`, `False` otherwise

#### Raises

N/A

#### Examples

Check for negative existence

<div class="codehilite">

<pre><span class="n">haystack</span> <span class="o">=</span> <span class="p">{}</span>
<span class="cp"># ...</span>
<span class="k">if</span> <span class="err">'</span><span class="n">needle</span><span class="err">'</span> <span class="n">not</span> <span class="n">in</span> <span class="n">haystack</span><span class="o">:</span>
</pre>

</div>

### `d.keys()`

Iterate over the keys in a dictionary

#### Returns

An iterable over all of the _keys_ in `d` (in an unspecified order)

#### Raises

`StopIteration` when `d` has no more keys

#### Examples

Iterate over keys:

<div class="codehilite">

<pre><span class="k">for</span> <span class="n">key</span> <span class="n">in</span> <span class="n">d</span><span class="p">.</span><span class="n">keys</span><span class="p">()</span><span class="o">:</span>
</pre>

</div>

### `d.values()`

Iterate over the values in a dictionary

#### Returns

An iterable over all of the _values_ in `d` (in an unspecified order)

#### Raises

`StopIteration` when `d` has no more values

#### Examples

Iterate over values:

<div class="codehilite">

<pre><span class="k">for</span> <span class="n">value</span> <span class="n">in</span> <span class="n">d</span><span class="p">.</span><span class="n">values</span><span class="p">()</span><span class="o">:</span>
</pre>

</div>

### `d.items()`

Iterate over the elements ((key, value) pairs) in a dictionary

#### Returns

An iterable over all of the (key, value) pairs in `d` (in an unspecified order). Each (key, value) pairs is represented as a `tuple`.

#### Raises

`StopIteration` when `d` has no more elements

#### Examples

Iterate over items:

<div class="codehilite">

<pre><span class="k">for</span> <span class="n">key</span><span class="p">,</span> <span class="n">value</span> <span class="n">in</span> <span class="n">d</span><span class="p">.</span><span class="n">items</span><span class="p">()</span><span class="o">:</span>
</pre>

</div>

Note that, in the example, we can use multiple assignment to assign `key` to the key and `value` to the value of each item directly in the `for` loop.

### `d.pop(key[, default])`

Used to remove an item from a dictionary and return its associated value

#### Returns

`d[key]` if `key` is in `d`. If `key` is not in `d` but `default` is specified, the `default` value is returned instead.

#### Raises

`KeyError` if `key` is not in dictionary and no `default` is specified

#### Examples

Delete entry with key 'hello' and print its value

<div class="codehilite">

<pre><span class="n">my_dictionary</span> <span class="o">=</span> <span class="p">{</span><span class="err">'</span><span class="n">hello</span><span class="err">'</span><span class="o">:</span> <span class="mi">1</span><span class="p">,</span> <span class="err">'</span><span class="n">goodbye</span><span class="err">'</span><span class="o">:</span> <span class="mi">2</span><span class="p">}</span>
<span class="n">hello_value</span> <span class="o">=</span> <span class="n">my_dictionary</span><span class="p">.</span><span class="n">pop</span><span class="p">(</span><span class="err">'</span><span class="n">hello</span><span class="err">'</span><span class="p">)</span>
<span class="n">print</span><span class="p">(</span><span class="n">hello_value</span><span class="p">)</span>
<span class="cp"># 1</span>
<span class="n">print</span><span class="p">(</span><span class="n">my_dictionary</span><span class="p">)</span>
<span class="cp"># {'goodbye': 2}</span>
</pre>

</div>

With `default` specified

<div class="codehilite">

<pre><span class="n">my_dictionary</span> <span class="o">=</span> <span class="p">{</span><span class="err">'</span><span class="n">hello</span><span class="err">'</span><span class="o">:</span> <span class="mi">1</span><span class="p">,</span> <span class="err">'</span><span class="n">goodbye</span><span class="err">'</span><span class="o">:</span> <span class="mi">2</span><span class="p">}</span>
<span class="n">foo_value</span> <span class="o">=</span> <span class="n">my_dictionary</span><span class="p">.</span><span class="n">pop</span><span class="p">(</span><span class="err">'</span><span class="n">foo</span><span class="err">'</span><span class="p">,</span> <span class="n">None</span><span class="p">)</span>
<span class="n">print</span><span class="p">(</span><span class="n">foo_value</span><span class="p">)</span>
<span class="cp"># None</span>
<span class="n">print</span><span class="p">(</span><span class="n">my_dictionary</span><span class="p">)</span>
<span class="cp"># {'goodbye': 2}</span>
</pre>

</div>

With no `default` specified

<div class="codehilite">

<pre><span class="n">my_dictionary</span> <span class="o">=</span> <span class="p">{</span><span class="err">'</span><span class="n">hello</span><span class="err">'</span><span class="o">:</span> <span class="mi">1</span><span class="p">,</span> <span class="err">'</span><span class="n">goodbye</span><span class="err">'</span><span class="o">:</span> <span class="mi">2</span><span class="p">}</span>
<span class="n">foo_value</span> <span class="o">=</span> <span class="n">my_dictionary</span><span class="p">.</span><span class="n">pop</span><span class="p">(</span><span class="err">'</span><span class="n">foo</span><span class="err">'</span><span class="p">)</span>
<span class="cp"># KeyError: 'foo'</span>
</pre>

</div>

### `d.popitem()`

Pop (i.e. delete and return) a random element from the dictionary

#### Returns

A `(key, value)` tuple if `d` is not empty.

#### Raises

`KeyError` if `d` is empty. I personally think that's a stupid exception to raise since no key was ever specified, but, hey, I didn't write the language.

#### Examples

Destructively iterate over values:

<div class="codehilite">

<pre><span class="k">try</span><span class="o">:</span>
    <span class="n">key</span><span class="o">,</span> <span class="n">value</span> <span class="o">=</span> <span class="n">d</span><span class="o">.</span><span class="na">popitem</span><span class="o">():</span>
    <span class="n">print</span> <span class="s1">'Got {}: {}'</span><span class="o">.</span><span class="na">format</span><span class="o">(</span><span class="n">key</span><span class="o">,</span> <span class="n">value</span><span class="o">)</span>
<span class="n">except</span> <span class="n">KeyError</span><span class="o">:</span>
    <span class="n">print</span> <span class="s1">'Done'</span>
</pre>

</div>

### `d.setdefault(key[, default])`

Get a `key` from the dictionary or, if it's not there, insert it with a default value and return that. `default`, erm, defaults to `None`

#### Returns

`d[key]` if `key` is in `d`.

If not, do `d[key] = default` and _then_ return `d[key]` (which will always return `default`).

#### Raises

N/A

#### Examples

Count the number of times each word is seen in a file:

<div class="codehilite">

<pre><span class="n">words</span> <span class="o">=</span> <span class="p">{}</span>

<span class="k">for</span> <span class="n">word</span> <span class="n">in</span> <span class="n">file</span><span class="o">:</span>
    <span class="n">occurrences</span> <span class="o">=</span> <span class="n">words</span><span class="p">.</span><span class="n">setdefault</span><span class="p">(</span><span class="n">word</span><span class="p">,</span> <span class="mi">0</span><span class="p">)</span>
    <span class="n">words</span><span class="p">[</span><span class="n">word</span><span class="p">]</span> <span class="o">=</span> <span class="n">occurrences</span> <span class="o">+</span> <span class="mi">1</span>
</pre>

</div>

### `d.update(other)`

Update a dictionary with the keys and values in `other`, overwriting existing keys and values if there is any overlap.

#### Returns

`None`

#### Raises

N/A

#### Examples

Merge two dictionaries:

<div class="codehilite">

<pre><span class="n">first</span> <span class="o">=</span> <span class="p">{</span><span class="sc">'a'</span><span class="o">:</span> <span class="mi">1</span><span class="p">}</span>
<span class="n">second</span> <span class="o">=</span> <span class="p">{</span><span class="sc">'b'</span><span class="o">:</span> <span class="mi">2</span><span class="p">}</span>
<span class="n">first</span><span class="p">.</span><span class="n">update</span><span class="p">(</span><span class="n">second</span><span class="p">)</span>
<span class="n">print</span> <span class="n">first</span>
<span class="cp"># {'a': 1, 'b': 2}</span>
<span class="n">print</span> <span class="n">second</span>
<span class="cp"># {'b': 2}</span>
</pre>

</div>

Using keyword arguments for `other`:

<div class="codehilite">

<pre><span class="n">first</span> <span class="o">=</span> <span class="p">{</span><span class="sc">'a'</span><span class="o">:</span> <span class="mi">1</span><span class="p">}</span>
<span class="n">first</span><span class="p">.</span><span class="n">update</span><span class="p">(</span><span class="n">b</span><span class="o">=</span><span class="mi">2</span><span class="p">,</span> <span class="n">c</span><span class="o">=</span><span class="mi">3</span><span class="p">)</span>
<span class="n">print</span> <span class="n">first</span>
<span class="cp"># {'a': 1, 'c': 3, 'b': 2}</span>
</pre>

</div>