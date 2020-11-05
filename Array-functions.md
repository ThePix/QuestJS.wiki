JavaScript has some built in array functions; these use `Array` rather than `array`.

### function array.subtract(a, b)

Returns a new array, as a, but excluding any member that is in b.

### function array.compare(a, b)

Returns true if each element in a matches the corresponding element in b, in the same order.

### function array.compareUnordered(a, b)

Returns true if each element in a matches the elements in b, but not necessarily in the same order (assumes each element is unique; repeated elements may give spurious results).

### function array.filterByAttribute(a, name, value)

Returns a new array based on `a`, but including only those objects for which the attribute `name` is equal to `value`. To filter for objects that do not have the attribute you can filter for the value `undefined` (or just omit the third parameter).

### function array.remove(a, el)

Removes the element el from the array, a.  Unlike array.subtract, no new array is created; the original array is modified, and nothing is returned.

### function array.atts(a, name)

Returns a new array based on `a`, by extracting the value of the given attribute (which defaults to "name" if not specified). If an element has a function for the given attribute, the function is run and the return value used (`undefined` if none is returned). If an element does not have the attribute, `undefined` is used.

If you have an array of objects or exit, use this to get an array of names.

### function array.next(ary, el, circular)

Returns the next element after el from the array, ary. If el is present more than once, it goes with the first. If `el` is the last element, and circular is `true` it return the first element or `false` otherwise.

### function array.nextFlagged(ary, el, att, circular)

Returns the next element after el from the array, ary, for which the attribute, att, is true. If el is present more than once, it goes with the first. If `el` is the last element, and circular is `true` it return the first element and `false` otherwise.

### function array.clone(ary, options)

Returns a copy of the given array. Members of the array are not themselves cloned. If in the options you set "compress" to true, repeated elements will be omitted in the copy. If you set "reverse" to true, the order will be reversed. If "value" is set, the value of that attribute is used, and if "function" then the named attribute will be run and the result added to the array. If "attribute" is set, it will be run if a function, otherwise the value will be used.
