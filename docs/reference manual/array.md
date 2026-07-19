# Array

## array

Keyword used to explicitly declare the "array" type of a variable or a parameter. Array objects (or IDs) can be created with the [array.new<type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.new%3Ctype%3E), [array.from()](#array.from) function.

Example

```
//@version=6
indicator("array", overlay=true)
array<float> a = na
a := array.new<float>(1, close)
plot(array.get(a, 0))
```

Remarks

Array objects are always of "series" form.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 6](../user manual/concepts/repainting.md) | [Strings 7](../user manual/concepts/strings.md) | [Time 8](built_in_variables.md#time) | [Memory limits exceeded 9](../user manual/errors_and_warnings/RE10139.md) | [Data structures 10](../user manual/faq/data_structures.md) | [Functions 11](../user manual/faq/functions.md) | [Other data and timeframes 12](../user manual/faq/other_data_and_timeframes.md) | [Strings and formatting 13](../user manual/faq/strings_and_formatting.md) | [Techniques 14](../user manual/faq/techniques.md) | [Visuals 15](../user manual/faq/visuals.md) | [Arrays 16](../user manual/language/arrays.md) | [Declaration statements 17](../user manual/language/declaration_statements.md) | [Enums 18](../user manual/language/enums.md) | [Loops 19](../user manual/language/loops.md) | [Maps 20](../user manual/language/maps.md) | [Matrices 21](../user manual/language/matrices.md) | [Methods 22](../user manual/language/methods.md) | [Objects 23](../user manual/language/objects.md) | [Type system 24](../user manual/language/type_system.md) | [Variable declarations 25](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 26](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 27](../user manual/release_notes/release_notes.md) | [Fills 28](../user manual/visuals/fills.md) | [Lines and boxes 29](../user manual/visuals/lines_and_boxes.md) | [Overview 30](../user manual/visuals/overview.md) | [Tables 31](../user manual/visuals/tables.md) | [Text and shapes 32](../user manual/visuals/text_and_shapes.md) | [Debugging 33](../user manual/writing_scripts/debugging.md) | [Limitations 34](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 35](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 36](../user manual/writing_scripts/style_guide.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [array.new<type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.new%3Ctype%3E), [array.from()](#array.from)  



---

## array.abs()

2 overloads

Returns an array containing the absolute value of each element in the original array.

Syntax & Overloads

[```\\
array.abs(id) → array<float>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.abs-0) [```\\
array.abs(id) → array<int>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.abs-1)

Arguments

id (array<int/float>) An array object.

### See also

Related terms: [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy), [array.covariance](#array.covariance)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.avg()

2 overloads

The function returns the mean of an array's elements.

Syntax & Overloads

[```\\
array.avg(id) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.avg-0) [```\\
array.avg(id) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.avg-1)

Arguments

id (array<int/float>) An array object.

Example

```
//@version=6
indicator("array.avg example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
plot(array.avg(a))
```

Returns

Mean of array's elements.

Remarks

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy), [array.covariance](#array.covariance)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Functions 3](../user manual/faq/functions.md) | [Arrays 4](../user manual/language/arrays.md) | [Matrices 5](../user manual/language/matrices.md) | [Methods 6](../user manual/language/methods.md) | [To Pine Script® version 6 7](../user manual/migration_guides/to_pine_version_6.md) | [Profiling and optimization 8](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.new_float()](#array.new_float), [array.max()](#array.max), [array.min()](#array.min), [array.stdev()](#array.stdev)  



---

## array.binary_search()

The function returns the index of the value, or -1 if the value is not found. The array to search must be sorted in ascending order.

Syntax

```
array.binary_search(id, val) → series int
```

Arguments

id (array<int/float>) An array object.

val (series int/float) The value to search for in the array.

Example

```
//@version=6
indicator("array.binary_search")
a = array.from(5, -2, 0, 9, 1)
array.sort(a) // [-2, 0, 1, 5, 9]
position = array.binary_search(a, 0) // 1
plot(position)
```

Remarks

A binary search works on arrays pre-sorted in ascending order. It begins by comparing an element in the middle of the array with the target value. If the element matches the target value, its position in the array is returned. If the element's value is greater than the target value, the search continues in the lower half of the array. If the element's value is less than the target value, the search continues in the upper half of the array. By doing this recursively, the algorithm progressively eliminates smaller and smaller portions of the array in which the target value cannot lie.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy), [array.covariance](#array.covariance)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.binary_search_leftmost()

The function returns the index of the value if it is found. When the value is not found, the function returns the index of the next smallest element to the left of where the value would lie if it was in the array. The array to search must be sorted in ascending order.

Syntax

```
array.binary_search_leftmost(id, val) → series int
```

Arguments

id (array<int/float>) An array object.

val (series int/float) The value to search for in the array.

Example

```
//@version=6
indicator("array.binary_search_leftmost")
a = array.from(5, -2, 0, 9, 1)
array.sort(a) // [-2, 0, 1, 5, 9]
position = array.binary_search_leftmost(a, 3) // 2
plot(position)
```

Example

```
//@version=6
indicator("array.binary_search_leftmost, repetitive elements")
a = array.from(4, 5, 5, 5)
// Returns the index of the first instance.
position = array.binary_search_leftmost(a, 5)
plot(position) // Plots 1
```

Remarks

A binary search works on arrays pre-sorted in ascending order. It begins by comparing an element in the middle of the array with the target value. If the element matches the target value, its position in the array is returned. If the element's value is greater than the target value, the search continues in the lower half of the array. If the element's value is less than the target value, the search continues in the upper half of the array. By doing this recursively, the algorithm progressively eliminates smaller and smaller portions of the array in which the target value cannot lie.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy), [array.covariance](#array.covariance)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.binary_search_rightmost()

The function returns the index of the value if it is found. When the value is not found, the function returns the index of the element to the right of where the value would lie if it was in the array. The array must be sorted in ascending order.

Syntax

```
array.binary_search_rightmost(id, val) → series int
```

Arguments

id (array<int/float>) An array object.

val (series int/float) The value to search for in the array.

Example

```
//@version=6
indicator("array.binary_search_rightmost")
a = array.from(5, -2, 0, 9, 1)
array.sort(a) // [-2, 0, 1, 5, 9]
position = array.binary_search_rightmost(a, 3) // 3
plot(position)
```

Example

```
//@version=6
indicator("array.binary_search_rightmost, repetitive elements")
a = array.from(4, 5, 5, 5)
// Returns the index of the last instance.
position = array.binary_search_rightmost(a, 5)
plot(position) // Plots 3
```

Remarks

A binary search works on sorted arrays in ascending order. It begins by comparing an element in the middle of the array with the target value. If the element matches the target value, its position in the array is returned. If the element's value is greater than the target value, the search continues in the lower half of the array. If the element's value is less than the target value, the search continues in the upper half of the array. By doing this recursively, the algorithm progressively eliminates smaller and smaller portions of the array in which the target value cannot lie.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy), [array.covariance](#array.covariance)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.clear()

The function removes all elements from an array.

Syntax

```
array.clear(id) → void
```

Arguments

id (any array type) An array object.

Example

```
//@version=6
indicator("array.clear example")
a = array.new_float(5,high)
array.clear(a)
array.push(a, close)
plot(array.get(a,0))
plot(array.size(a))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.concat](#array.concat), [array.copy](#array.copy), [array.covariance](#array.covariance)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.push()](#array.push), [array.remove()](#array.remove), [array.pop()](#array.pop)  



---

## array.concat()

The function is used to merge two arrays. It pushes all elements from the second array to the first array, and returns the first array.

Syntax

```
array.concat(id1, id2) → array<type>
```

Arguments

id1 (any array type) The first array object.

id2 (any array type) The second array object.

Example

```
//@version=6
indicator("array.concat example")
a = array.new_float(0,0)
b = array.new_float(0,0)
for i = 0 to 4
    array.push(a, high[i])
    array.push(b, low[i])
c = array.concat(a,b)
plot(array.size(a))
plot(array.size(b))
plot(array.size(c))
```

Returns

The first array with merged elements from the second array.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.copy](#array.copy), [array.covariance](#array.covariance)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice)  



---

## array.copy()

The function creates a copy of an existing array.

Syntax

```
array.copy(id) → array<type>
```

Arguments

id (any array type) An array object.

Example

```
//@version=6
indicator("array.copy example")
length = 5
a = array.new_float(length, close)
b = array.copy(a)
a := array.new_float(length, open)
plot(array.sum(a) / length)
plot(array.sum(b) / length)
```

Returns

A copy of an array.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.covariance](#array.covariance)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice), [array.sort()](#array.sort)  



---

## array.covariance()

The function returns the covariance of two arrays.

Syntax

```
array.covariance(id1, id2, biased) → series float
```

Arguments

id1 (array<int/float>) An array object.

id2 (array<int/float>) An array object.

biased (series bool) Determines which estimate should be used. Optional. The default is true.

Example

```
//@version=6
indicator("array.covariance example")
a = array.new_float(0)
b = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
    array.push(b, open[i])
plot(array.covariance(a, b))
```

Returns

The covariance of two arrays.

Remarks

If `biased` is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), function will calculate using a biased estimate of the entire population, if [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) \- unbiased estimate of a sample. Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if both arrays are empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Debugging 3](../user manual/writing_scripts/debugging.md)  

References: [array.new_float()](#array.new_float), [array.max()](#array.max), [array.stdev()](#array.stdev), [array.avg()](#array.avg), [array.variance()](#array.variance)  



---

## array.every()

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if all elements of the `id` array are [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

Syntax

```
array.every(id) → series bool
```

Arguments

id (array<bool>) An array object.

Remarks

This function also works with arrays of [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) and [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) types, in which case zero values are considered [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), and all others [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [array.some()](#array.some), [array.get()](#array.get)  



---

## array.fill()

The function sets elements of an array to a single value. If no index is specified, all elements are set. If only a start index (default 0) is supplied, the elements starting at that index are set. If both index parameters are used, the elements from the starting index up to but not including the end index (default na) are set.

Syntax

```
array.fill(id, value, index_from, index_to) → void
```

Arguments

id (any array type) An array object.

value (series <type of the array's elements>) Value to fill the array with.

index_from (series int) Start index, default is 0.

index_to (series int) End index, default is na. Must be one greater than the index of the last element to set.

Example

```
//@version=6
indicator("array.fill example")
a = array.new_float(10)
array.fill(a, close)
plot(array.sum(a))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Methods 3](../user manual/language/methods.md)  

References: [array.new_float()](#array.new_float), [array.set()](#array.set), [array.slice()](#array.slice)  



---

## array.first()

Returns the array's first element. Throws a runtime error if the array is empty.

Syntax

```
array.first(id) → series <type>
```

Arguments

id (any array type) An array object.

Example

```
//@version=6
indicator("array.first example")
arr = array.new_int(3, 10)
plot(array.first(arr))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Visuals 3](../user manual/faq/visuals.md) | [To Pine Script® version 6 4](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Debugging 6](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 7](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.last()](#array.last), [array.get()](#array.get)  



---

## array.from()

12 overloads

The function takes a variable number of arguments with one of the types: int, float, bool, string, label, line, color, box, table, linefill, and returns an array of the corresponding type.

Syntax & Overloads

[```\\
array.from(arg0, arg1, ...) → array<type>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-0) [```\\
array.from(arg0, arg1, ...) → array<enum>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-1) [```\\
array.from(arg0, arg1, ...) → array<label>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-2) [```\\
array.from(arg0, arg1, ...) → array<line>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-3) [```\\
array.from(arg0, arg1, ...) → array<box>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-4) [```\\
array.from(arg0, arg1, ...) → array<table>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-5) [```\\
array.from(arg0, arg1, ...) → array<linefill>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-6) [```\\
array.from(arg0, arg1, ...) → array<string>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-7) [```\\
array.from(arg0, arg1, ...) → array<color>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-8) [```\\
array.from(arg0, arg1, ...) → array<int>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-9) [```\\
array.from(arg0, arg1, ...) → array<float>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-10) [```\\
array.from(arg0, arg1, ...) → array<bool>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.from-11)

Arguments

arg0, arg1, ... (<arg..._type>) Array arguments.

Example

```
//@version=6
indicator("array.from_example", overlay = false)
arr = array.from("Hello", "World!") // arr (array<string>) will contain 2 elements: {Hello}, {World!}.
plot(close)
```

Returns

The array element's value.

Remarks

This function can accept up to 4,000 'int', 'float', 'bool', or 'color' arguments. For all other types, including user-defined types, the limit is 999.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strings 4](../user manual/concepts/strings.md) | [Data structures 5](../user manual/faq/data_structures.md) | [Visuals 6](../user manual/faq/visuals.md) | [Arrays 7](../user manual/language/arrays.md) | [Loops 8](../user manual/language/loops.md) | [Maps 9](../user manual/language/maps.md) | [Matrices 10](../user manual/language/matrices.md) | [Type system 11](../user manual/language/type_system.md) | [To Pine Script® version 6 12](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Lines and boxes 14](../user manual/visuals/lines_and_boxes.md) | [Style guide 15](../user manual/writing_scripts/style_guide.md)  



---

## array.get()

The function returns the value of the element at the specified index.

Syntax

```
array.get(id, index) → series <type>
```

Arguments

id (any array type) An array object.

index (series int) The index of the element whose value is to be returned.

Example

```
//@version=6
indicator("array.get example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i] - open[i])
plot(array.get(a, 9))
```

Returns

The array element's value.

Remarks

If the index is positive, the function counts forwards from the beginning of the array to the end. The index of the first element is 0, and the index of the last element is `array.size() - 1`. If the index is negative, the function counts backwards from the end of the array to the beginning. In this case, the index of the last element is -1, and the index of the first element is negative `array.size()`. For example, for an array that contains three elements, all of the following are valid arguments for the `index` parameter: 0, 1, 2, -1, -2, -3.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 4](../user manual/faq/data_structures.md) | [Visuals 5](../user manual/faq/visuals.md) | [Arrays 6](../user manual/language/arrays.md) | [Loops 7](../user manual/language/loops.md) | [Methods 8](../user manual/language/methods.md) | [Variable declarations 9](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 10](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 11](../user manual/release_notes/release_notes.md) | [Text and shapes 12](../user manual/visuals/text_and_shapes.md)  

References: [array.new_float()](#array.new_float), [array.set()](#array.set), [array.slice()](#array.slice), [array.sort()](#array.sort)  



---

## array.includes()

The function returns true if the value was found in an array, false otherwise.

Syntax

```
array.includes(id, value) → series bool
```

Arguments

id (any array type) An array object.

value (series <type of the array's elements>) The value to search in the array.

Example

```
//@version=6
indicator("array.includes example")
a = array.new_float(5,high)
p = close
if array.includes(a, high)
    p := open
plot(p)
```

Returns

True if the value was found in the array, false otherwise.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md) | [Maps 4](../user manual/language/maps.md)  

References: [array.new_float()](#array.new_float), [array.indexof()](#array.indexof), [array.shift()](#array.shift), [array.remove()](#array.remove), [array.insert()](#array.insert)  



---

## array.indexof()

The function returns the index of the first occurrence of the value, or -1 if the value is not found.

Syntax

```
array.indexof(id, value) → series int
```

Arguments

id (any array type) An array object.

value (series <type of the array's elements>) The value to search in the array.

Example

```
//@version=6
indicator("array.indexof example")
a = array.new_float(5,high)
index = array.indexof(a, high)
plot(index)
```

Returns

The index of an element.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Visuals 3](../user manual/faq/visuals.md) | [Arrays 4](../user manual/language/arrays.md) | [Profiling and optimization 5](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.lastindexof()](#array.lastindexof), [array.get()](#array.get), [array.lastindexof()](#array.lastindexof), [array.remove()](#array.remove), [array.insert()](#array.insert)  



---

## array.insert()

The function changes the contents of an array by adding new elements in place.

Syntax

```
array.insert(id, index, value) → void
```

Arguments

id (any array type) An array object.

index (series int) The index at which to insert the value.

value (series <type of the array's elements>) The value to add to the array.

Example

```
//@version=6
indicator("array.insert example")
a = array.new_float(5, close)
array.insert(a, 0, open)
plot(array.get(a, 5))
```

Remarks

If the index is positive, the function counts forwards from the beginning of the array to the end. The index of the first element is 0, and the index of the last element is `array.size() - 1`. If the index is negative, the function counts backwards from the end of the array to the beginning. In this case, the index of the last element is -1, and the index of the first element is negative `array.size()`. For example, for an array that contains three elements, all of the following are valid arguments for the `index` parameter: 0, 1, 2, -1, -2, -3.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md) | [To Pine Script® version 6 4](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.set()](#array.set), [array.push()](#array.push), [array.remove()](#array.remove), [array.pop()](#array.pop), [array.unshift()](#array.unshift)  



---

## array.join()

The function creates and returns a new string by concatenating all the elements of an array, separated by the specified separator string.

Syntax

```
array.join(id, separator) → series string
```

Arguments

id (array<int/float/string>) An array object.

separator (series string) The string used to separate each array element.

Example

```
//@version=6
indicator("array.join example")
a = array.new_float(5, 5)
label.new(bar_index, close, array.join(a, ","))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Arrays 3](../user manual/language/arrays.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.set()](#array.set), [array.insert()](#array.insert), [array.remove()](#array.remove), [array.pop()](#array.pop), [array.unshift()](#array.unshift)  



---

## array.last()

Returns the array's last element. Throws a runtime error if the array is empty.

Syntax

```
array.last(id) → series <type>
```

Arguments

id (any array type) An array object.

Example

```
//@version=6
indicator("array.last example")
arr = array.new_int(3, 10)
plot(array.last(arr))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Variable declarations 4](../user manual/language/variable_declarations.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Debugging 6](../user manual/writing_scripts/debugging.md)  

References: [array.first()](#array.first), [array.get()](#array.get)  



---

## array.lastindexof()

The function returns the index of the last occurrence of the value, or -1 if the value is not found.

Syntax

```
array.lastindexof(id, value) → series int
```

Arguments

id (any array type) An array object.

value (series <type of the array's elements>) The value to search in the array.

Example

```
//@version=6
indicator("array.lastindexof example")
a = array.new_float(5,high)
index = array.lastindexof(a, high)
plot(index)
```

Returns

The index of an element.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.set()](#array.set), [array.push()](#array.push), [array.remove()](#array.remove), [array.insert()](#array.insert)  



---

## array.max()

2 overloads

The function returns the greatest value, or the nth greatest value in a given array.

Syntax & Overloads

[```\\
array.max(id, nth) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.max-0) [```\\
array.max(id, nth) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.max-1)

Arguments

id (array<int/float>) An array object.

nth (series int) The nth greatest value to return, where zero is the greatest. Optional. The default is zero.

Example

```
//@version=6
indicator("array.max")
a = array.from(5, -2, 0, 9, 1)
thirdHighest = array.max(a, 2) // 1
plot(thirdHighest)
```

Returns

The greatest or the nth greatest value in the array.

Remarks

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Techniques 4](../user manual/faq/techniques.md) | [Visuals 5](../user manual/faq/visuals.md) | [Arrays 6](../user manual/language/arrays.md) | [Release notes 7](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.min()](#array.min), [array.sum()](#array.sum)  



---

## array.median()

2 overloads

The function returns the median of an array's elements.

Syntax & Overloads

[```\\
array.median(id) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.median-0) [```\\
array.median(id) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.median-1)

Arguments

id (array<int/float>) An array object.

Example

```
//@version=6
indicator("array.median example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
plot(array.median(a))
```

Returns

The median of the array's elements.

Remarks

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md)  

References: [array.median()](#array.median), [array.avg()](#array.avg), [array.variance()](#array.variance), [array.min()](#array.min)  



---

## array.min()

2 overloads

The function returns the smallest value, or the nth smallest value in a given array.

Syntax & Overloads

[```\\
array.min(id, nth) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.min-0) [```\\
array.min(id, nth) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.min-1)

Arguments

id (array<int/float>) An array object.

nth (series int) The nth smallest value to return, where zero is the smallest. Optional. The default is zero.

Example

```
//@version=6
indicator("array.min")
a = array.from(5, -2, 0, 9, 1)
secondLowest = array.min(a, 1) // 0
plot(secondLowest)
```

Returns

The smallest or the nth smallest value in the array.

Remarks

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Arrays 4](../user manual/language/arrays.md) | [Matrices 5](../user manual/language/matrices.md) | [Methods 6](../user manual/language/methods.md) | [Release notes 7](../user manual/release_notes/release_notes.md) | [Profiling and optimization 8](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.new_float()](#array.new_float), [array.max()](#array.max), [array.sum()](#array.sum)  



---

## array.mode()

2 overloads

The function returns the mode of an array's elements. If there are several values with the same frequency, it returns the smallest value.

Syntax & Overloads

[```\\
array.mode(id) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.mode-0) [```\\
array.mode(id) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.mode-1)

Arguments

id (array<int/float>) An array object.

Example

```
//@version=6
indicator("array.mode example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
plot(array.mode(a))
```

Returns

The most frequently occurring value from the `id` array. If none exists, returns the smallest value instead.

Remarks

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [ta.mode()](ta.md#ta.mode), [matrix.mode()](matrix.md#matrix.mode), [array.avg()](#array.avg), [array.variance()](#array.variance), [array.min()](#array.min)  



---

## array.new_bool()

The function creates a new array object of bool type elements.

Syntax

```
array.new_bool(size, initial_value) → array<bool>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series bool) Initial value of all array elements. Optional. The default is 'false'.

Example

```
//@version=6
indicator("array.new_bool example")
length = 5
a = array.new_bool(length, close > open)
plot(array.get(a, 0) ? close : open)
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Arrays 1](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice), [array.sort()](#array.sort)  



---

## array.new_box()

The function creates a new array object of box type elements.

Syntax

```
array.new_box(size, initial_value) → array<box>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series box) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("array.new_box example")
boxes = array.new_box()
array.push(boxes, box.new(time, close, time+2, low, xloc=xloc.bar_time))
plot(1)
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Arrays 1](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice)  



---

## array.new_color()

The function creates a new array object of color type elements.

Syntax

```
array.new_color(size, initial_value) → array<color>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series color) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("array.new_color example")
length = 5
a = array.new_color(length, color.red)
plot(close, color = array.get(a, 0))
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Arrays 1](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice), [array.sort()](#array.sort)  



---

## array.new_float()

The function creates a new array object of float type elements.

Syntax

```
array.new_float(size, initial_value) → array<float>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series int/float) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("array.new_float example")
length = 5
a = array.new_float(length, close)
plot(array.sum(a) / length)
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Type system 3](../user manual/language/type_system.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [array.new_color()](#array.new_color), [array.new_bool()](#array.new_bool), [array.get()](#array.get), [array.slice()](#array.slice), [array.sort()](#array.sort)  



---

## array.new_int()

The function creates a new array object of int type elements.

Syntax

```
array.new_int(size, initial_value) → array<int>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series int) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("array.new_int example")
length = 5
a = array.new_int(length, int(close))
plot(array.sum(a) / length)
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Arrays 1](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice), [array.sort()](#array.sort)  



---

## array.new_label()

The function creates a new array object of label type elements.

Syntax

```
array.new_label(size, initial_value) → array<label>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series label) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("array.new_label example", overlay = true, max_labels_count = 500)

//@variable The number of labels to show on the chart.
int labelCount = input.int(50, "Labels to show", 1, 500)

//@variable An array of `label` objects.
var array<label> labelArray = array.new_label()

//@variable A `chart.point` for the new label.
labelPoint = chart.point.from_index(bar_index, close)
//@variable The text in the new label.
string labelText = na
//@variable The color of the new label.
color labelColor = na
//@variable The style of the new label.
string labelStyle = na

// Set the label attributes for rising bars.
if close > open
    labelText  := "Rising"
    labelColor := color.green
    labelStyle := label.style_label_down
// Set the label attributes for falling bars.
else if close < open
    labelText  := "Falling"
    labelColor := color.red
    labelStyle := label.style_label_up

// Add a new label to the `labelArray` when the chart bar closed at a new value.
if close != open
    labelArray.push(label.new(labelPoint, labelText, color = labelColor, style = labelStyle))
// Remove the first element and delete its label when the size of the `labelArray` exceeds the `labelCount`.
if labelArray.size() > labelCount
    label.delete(labelArray.shift())
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice)  



---

## array.new_line()

The function creates a new array object of line type elements.

Syntax

```
array.new_line(size, initial_value) → array<line>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series line) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("array.new_line example")
// draw last 15 lines
var a = array.new_line()
array.push(a, line.new(bar_index - 1, close[1], bar_index, close))
if array.size(a) > 15
    ln = array.shift(a)
    line.delete(ln)
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice)  



---

## array.new_linefill()

The function creates a new array object of linefill type elements.

Syntax

```
array.new_linefill(size, initial_value) → array<linefill>
```

Arguments

size (series int) Initial size of an array.

initial_value (series linefill) Initial value of all array elements.

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Arrays 1](../user manual/language/arrays.md)  



---

## array.new_string()

The function creates a new array object of string type elements.

Syntax

```
array.new_string(size, initial_value) → array<string>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series string) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("array.new_string example")
length = 5
a = array.new_string(length, "text")
label.new(bar_index, close, array.get(a, 0))
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice)  



---

## array.new_table()

The function creates a new array object of table type elements.

Syntax

```
array.new_table(size, initial_value) → array<table>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (series table) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("table array")
tables = array.new_table()
array.push(tables, table.new(position = position.top_left, rows = 1, columns = 2, bgcolor = color.yellow, border_width=1))
plot(1)
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Arrays 1](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice)  



---

## array.new<type>()

The function creates a new array object of <type> elements.

Syntax

```
array.new<type>(size, initial_value) → array<type>
```

Arguments

size (series int) Initial size of an array. Optional. The default is 0.

initial_value (<array_type>) Initial value of all array elements. Optional. The default is 'na'.

Example

```
//@version=6
indicator("array.new<string> example")
a = array.new<string>(1, "Hello, World!")
label.new(bar_index, close, array.get(a, 0))
```

Example

```
//@version=6
indicator("array.new<color> example")
a = array.new<color>()
array.push(a, color.red)
array.push(a, color.green)
plot(close, color = array.get(a, close > open ? 1 : 0))
```

Example

```
//@version=6
indicator("array.new<float> example")
length = 5
var a = array.new<float>(length, close)
if array.size(a) == length
    array.remove(a, 0)
    array.push(a, close)
plot(array.sum(a) / length, "SMA")
```

Example

```
//@version=6
indicator("array.new<line> example")
// draw last 15 lines
var a = array.new<line>()
array.push(a, line.new(bar_index - 1, close[1], bar_index, close))
if array.size(a) > 15
    ln = array.shift(a)
    line.delete(ln)
```

Returns

The ID of an array object which may be used in other array.\*() functions.

Remarks

An array index starts from 0.

If you want to initialize an array and specify all its elements at the same time, then use the function array.from.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

References: [array.from()](#array.from), [array.push()](#array.push), [array.get()](#array.get), [array.size()](#array.size), [array.remove()](#array.remove), [array.shift()](#array.shift), [array.sum()](#array.sum)  



---

## array.percentile_linear_interpolation()

2 overloads

Returns the value for which the specified percentage of array values (percentile) are less than or equal to it, using linear interpolation.

Syntax & Overloads

[```\\
array.percentile_linear_interpolation(id, percentage) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.percentile_linear_interpolation-0) [```\\
array.percentile_linear_interpolation(id, percentage) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.percentile_linear_interpolation-1)

Arguments

id (array<int/float>) An array object.

percentage (series int/float) The percentage of values that must be equal or less than the returned value.

Remarks

In statistics, the percentile is the percent of ranking items that appear at or below a certain score. This measurement shows the percentage of scores within a standard frequency distribution that is lower than the percentile rank being measured. Linear interpolation estimates the value between two ranks.

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.percentile_nearest_rank()

2 overloads

Returns the value for which the specified percentage of array values (percentile) are less than or equal to it, using the nearest-rank method.

Syntax & Overloads

[```\\
array.percentile_nearest_rank(id, percentage) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.percentile_nearest_rank-0) [```\\
array.percentile_nearest_rank(id, percentage) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.percentile_nearest_rank-1)

Arguments

id (array<int/float>) An array object.

percentage (series int/float) The percentage of values that must be equal or less than the returned value.

Remarks

In statistics, the percentile is the percent of ranking items that appear at or below a certain score. This measurement shows the percentage of scores within a standard frequency distribution that is lower than the percentile rank you're measuring.

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.percentrank()

2 overloads

Returns the percentile rank of the element at the specified `index`.

Syntax & Overloads

[```\\
array.percentrank(id, index) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.percentrank-0) [```\\
array.percentrank(id, index) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.percentrank-1)

Arguments

id (array<int/float>) An array object.

index (series int) The index of the element for which the percentile rank should be calculated.

Remarks

Percentile rank is the number of elements in the array that are less than or equal to the reference value, expressed as a percentage.

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.pop()

The function removes the last element from an array and returns its value.

Syntax

```
array.pop(id) → series <type>
```

Arguments

id (any array type) An array object.

Example

```
//@version=6
indicator("array.pop example")
a = array.new_float(5,high)
removedEl = array.pop(a)
plot(array.size(a))
plot(removedEl)
```

Returns

The value of the removed element.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md) | [Built-ins 4](../user manual/language/built_ins.md)  

References: [array.new_float()](#array.new_float), [array.set()](#array.set), [array.push()](#array.push), [array.remove()](#array.remove), [array.insert()](#array.insert), [array.shift()](#array.shift)  



---

## array.push()

The function appends a value to an array.

Syntax

```
array.push(id, value) → void
```

Arguments

id (any array type) An array object.

value (series <type of the array's elements>) The value of the element added to the end of the array.

Example

```
//@version=6
indicator("array.push example")
a = array.new_float(5, 0)
array.push(a, open)
plot(array.get(a, 5))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Strings 5](../user manual/concepts/strings.md) | [Data structures 6](../user manual/faq/data_structures.md) | [Arrays 7](../user manual/language/arrays.md) | [Methods 8](../user manual/language/methods.md) | [Objects 9](../user manual/language/objects.md) | [Variable declarations 10](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 11](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 12](../user manual/release_notes/release_notes.md) | [Lines and boxes 13](../user manual/visuals/lines_and_boxes.md) | [Debugging 14](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 15](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.new_float()](#array.new_float), [array.set()](#array.set), [array.insert()](#array.insert), [array.remove()](#array.remove), [array.pop()](#array.pop), [array.unshift()](#array.unshift)  



---

## array.range()

2 overloads

The function returns the difference between the min and max values from a given array.

Syntax & Overloads

[```\\
array.range(id) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.range-0) [```\\
array.range(id) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.range-1)

Arguments

id (array<int/float>) An array object.

Example

```
//@version=6
indicator("array.range example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
plot(array.range(a))
```

Returns

The difference between the min and max values in the array.

Remarks

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Methods 3](../user manual/language/methods.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Profiling and optimization 5](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.new_float()](#array.new_float), [array.min()](#array.min), [array.max()](#array.max), [array.sum()](#array.sum)  



---

## array.remove()

The function changes the contents of an array by removing the element with the specified index.

Syntax

```
array.remove(id, index) → series <type>
```

Arguments

id (any array type) An array object.

index (series int) The index of the element to remove.

Example

```
//@version=6
indicator("array.remove example")
a = array.new_float(5,high)
removedEl = array.remove(a, 0)
plot(array.size(a))
plot(removedEl)
```

Returns

The value of the removed element.

Remarks

If the index is positive, the function counts forwards from the beginning of the array to the end. The index of the first element is 0, and the index of the last element is `array.size() - 1`. If the index is negative, the function counts backwards from the end of the array to the beginning. In this case, the index of the last element is -1, and the index of the first element is negative `array.size()`. For example, for an array that contains three elements, all of the following are valid arguments for the `index` parameter: 0, 1, 2, -1, -2, -3.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md) | [To Pine Script® version 6 4](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.set()](#array.set), [array.push()](#array.push), [array.insert()](#array.insert), [array.pop()](#array.pop), [array.shift()](#array.shift)  



---

## array.reverse()

The function reverses an array. The first array element becomes the last, and the last array element becomes the first.

Syntax

```
array.reverse(id) → void
```

Arguments

id (any array type) An array object.

Example

```
//@version=6
indicator("array.reverse example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
plot(array.get(a, 0))
array.reverse(a)
plot(array.get(a, 0))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.sort()](#array.sort), [array.push()](#array.push), [array.set()](#array.set), [array.avg()](#array.avg)  



---

## array.set()

The function sets the value of the element at the specified index.

Syntax

```
array.set(id, index, value) → void
```

Arguments

id (any array type) An array object.

index (series int) The index of the element to be modified.

value (series <type of the array's elements>) The new value to be set.

Example

```
//@version=6
indicator("array.set example")
a = array.new_float(10)
for i = 0 to 9
    array.set(a, i, close[i])
plot(array.sum(a) / 10)
```

Remarks

If the index is positive, the function counts forwards from the beginning of the array to the end. The index of the first element is 0, and the index of the last element is `array.size() - 1`. If the index is negative, the function counts backwards from the end of the array to the beginning. In this case, the index of the last element is -1, and the index of the first element is negative `array.size()`. For example, for an array that contains three elements, all of the following are valid arguments for the `index` parameter: 0, 1, 2, -1, -2, -3.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Arrays 4](../user manual/language/arrays.md) | [Matrices 5](../user manual/language/matrices.md) | [Type system 6](../user manual/language/type_system.md) | [To Pine Script® version 6 7](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 8](../user manual/release_notes/release_notes.md) | [Profiling and optimization 9](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.slice()](#array.slice)  



---

## array.shift()

The function removes an array's first element and returns its value.

Syntax

```
array.shift(id) → series <type>
```

Arguments

id (any array type) An array object.

Example

```
//@version=6
indicator("array.shift example")
a = array.new_float(5,high)
removedEl = array.shift(a)
plot(array.size(a))
plot(removedEl)
```

Returns

The value of the removed element.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Visuals 4](../user manual/faq/visuals.md) | [Arrays 5](../user manual/language/arrays.md) | [Methods 6](../user manual/language/methods.md) | [Lines and boxes 7](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 8](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.unshift()](#array.unshift), [array.set()](#array.set), [array.push()](#array.push), [array.remove()](#array.remove), [array.includes()](#array.includes)  



---

## array.size()

The function returns the number of elements in an array.

Syntax

```
array.size(id) → series int
```

Arguments

id (any array type) An array object.

Example

```
//@version=6
indicator("array.size example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
// note that changes in slice also modify original array
slice = array.slice(a, 0, 5)
array.push(slice, open)
// size was changed in slice and in original array
plot(array.size(a))
plot(array.size(slice))
```

Returns

The number of elements in the array.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Other data and timeframes 4](../user manual/faq/other_data_and_timeframes.md) | [Arrays 5](../user manual/language/arrays.md) | [Loops 6](../user manual/language/loops.md) | [Matrices 7](../user manual/language/matrices.md) | [Variable declarations 8](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 9](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 10](../user manual/release_notes/release_notes.md) | [Lines and boxes 11](../user manual/visuals/lines_and_boxes.md) | [Overview 12](../user manual/visuals/overview.md) | [Text and shapes 13](../user manual/visuals/text_and_shapes.md) | [Profiling and optimization 14](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [array.new_float()](#array.new_float), [array.sum()](#array.sum), [array.slice()](#array.slice), [array.sort()](#array.sort)  



---

## array.slice()

Creates an array representing a slice of an existing array. Setting a slice's element to a new value changes the corresponding element in the original array to that value. Likewise, inserting or removing an element in the slice inserts or removes an element in the original array at the index range covered by the slice.

Syntax

```
array.slice(id, index_from, index_to) → array<type>
```

Arguments

id (any array type) The reference (ID) of the array from which to create a new slice.

index_from (series int) The `id` array index corresponding to the start of the slice.

index_to (series int) The `id` array index corresponding to the end of the slice. The index is non-inclusive; the resulting slice contains all the original array's elements from `index_from` to `index_to - 1`.

Example

```
//@version=6
indicator("array.slice example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
// take elements from 0 to 4
// *note that changes in slice also modify original array
slice = array.slice(a, 0, 5)
plot(array.sum(a) / 10)
plot(array.sum(slice) / 5)
```

Returns

The ID of an array representing a slice of the `id` array.

Remarks

The indices in the resulting slice range from zero to one less than the slice's size. These indices do not directly represent the same element indices as the original array. For example, if the `index_from` value is 5, the slice's element at index 1 refers to the `id` array's element at index 6.

Scripts cannot modify the elements of a historical array. Therefore, they cannot modify historical array slices created by this function. Instead of modifying an array referenced by an ID retrieved with the [\[\]](https://www.tradingview.com/pine-script-reference/v6/#op_[]) operator, use [array.copy()](#array.copy) to create a shallow copy of the historical array, then modify the copy or a slice of that copy instead.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md)  

References: [array.new_float()](#array.new_float), [array.get()](#array.get), [array.sort()](#array.sort)  



---

## array.some()

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if at least one element of the `id` array is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

Syntax

```
array.some(id) → series bool
```

Arguments

id (array<bool>) An array object.

Remarks

This function also works with arrays of [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) and [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) types, in which case zero values are considered [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), and all others [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [array.every()](#array.every), [array.get()](#array.get)  



---

## array.sort()

2 overloads

The function sorts the elements of an array.

Syntax & Overloads

[```\\
array.sort(id, order) → void\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.sort-0) [```\\
array.sort(id, order, sort_field) → void\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.sort-1)

Arguments

id (array<int/float/string>) An array object.

order (series sort_order) The sort order: order.ascending (default) or order.descending.

Example

```
//@version=6
indicator("array.sort example")
a = array.new_float(0,0)
for i = 0 to 5
    array.push(a, high[i])
array.sort(a, order.descending)
if barstate.islast
    label.new(bar_index, close, str.tostring(a))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.sort_indices()

2 overloads

Returns an array of indices which, when used to index the original array, will access its elements in their sorted order. It does not modify the original array.

Syntax & Overloads

[```\\
array.sort_indices(id, order) → array<int>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.sort_indices-0) [```\\
array.sort_indices(id, order, sort_field) → array<int>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.sort_indices-1)

Arguments

id (array<int/float/string>) An array object.

order (series sort_order) The sort order: order.ascending or order.descending. Optional. The default is order.ascending.

Example

```
//@version=6
indicator("array.sort_indices")
a = array.from(5, -2, 0, 9, 1)
sortedIndices = array.sort_indices(a) // [1, 2, 4, 0, 3]
indexOfSmallestValue = array.get(sortedIndices, 0) // 1
smallestValue = array.get(a, indexOfSmallestValue) // -2
plot(smallestValue)
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.insert()](#array.insert), [array.slice()](#array.slice), [array.reverse()](#array.reverse), [order.ascending](https://www.tradingview.com/pine-script-reference/v6/#const_order.ascending), [order.descending](https://www.tradingview.com/pine-script-reference/v6/#const_order.descending)  



---

## array.standardize()

2 overloads

The function returns the array of standardized elements.

Syntax & Overloads

[```\\
array.standardize(id) → array<float>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.standardize-0) [```\\
array.standardize(id) → array<int>\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.standardize-1)

Arguments

id (array<int/float>) An array object.

Example

```
//@version=6
indicator("array.standardize example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
b = array.standardize(a)
plot(array.min(b))
plot(array.max(b))
```

Returns

The array of standardized elements.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md)  

References: [array.max()](#array.max), [array.min()](#array.min), [array.mode()](#array.mode), [array.avg()](#array.avg), [array.variance()](#array.variance), [array.stdev()](#array.stdev)  



---

## array.stdev()

2 overloads

The function returns the standard deviation of an array's elements.

Syntax & Overloads

[```\\
array.stdev(id, biased) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.stdev-0) [```\\
array.stdev(id, biased) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.stdev-1)

Arguments

id (array<int/float>) An array object.

biased (series bool) Determines which estimate should be used. Optional. The default is true.

Example

```
//@version=6
indicator("array.stdev example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
plot(array.stdev(a))
```

Returns

The standard deviation of the array's elements.

Remarks

If `biased` is true, the function calculates using a biased estimate of the entire population. If `biased` is false, it uses an unbiased estimate of a sample.

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Methods 3](../user manual/language/methods.md)  

References: [array.new_float()](#array.new_float), [array.max()](#array.max), [array.min()](#array.min), [array.avg()](#array.avg)  



---

## array.sum()

2 overloads

The function returns the sum of an array's elements.

Syntax & Overloads

[```\\
array.sum(id) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.sum-0) [```\\
array.sum(id) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.sum-1)

Arguments

id (array<int/float>) An array object.

Example

```
//@version=6
indicator("array.sum example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
plot(array.sum(a))
```

Returns

The sum of the array's elements.

Remarks

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Matrices 3](../user manual/language/matrices.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [array.new_float()](#array.new_float), [array.max()](#array.max), [array.min()](#array.min)  



---

## array.unshift()

The function inserts the value at the beginning of the array.

Syntax

```
array.unshift(id, value) → void
```

Arguments

id (any array type) An array object.

value (series <type of the array's elements>) The value to add to the start of the array.

Example

```
//@version=6
indicator("array.unshift example")
a = array.new_float(5, 0)
array.unshift(a, open)
plot(array.get(a, 0))
```

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Arrays 3](../user manual/language/arrays.md)  

References: [array.shift()](#array.shift), [array.set()](#array.set), [array.insert()](#array.insert), [array.remove()](#array.remove), [array.indexof()](#array.indexof)  



---

## array.variance()

2 overloads

The function returns the variance of an array's elements.

Syntax & Overloads

[```\\
array.variance(id, biased) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.variance-0) [```\\
array.variance(id, biased) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_array.variance-1)

Arguments

id (array<int/float>) An array object.

biased (series bool) Determines which estimate should be used. Optional. The default is true.

Example

```
//@version=6
indicator("array.variance example")
a = array.new_float(0)
for i = 0 to 9
    array.push(a, close[i])
plot(array.variance(a))
```

Returns

The variance of the array's elements.

Remarks

If `biased` is true, function will calculate using a biased estimate of the entire population, if false - unbiased estimate of a sample.

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `id` array is empty.

### See also

Related terms: [array.abs](#array.abs), [array.avg](#array.avg), [array.binary_search](#array.binary_search), [array.binary_search_leftmost](#array.binary_search_leftmost), [array.binary_search_rightmost](#array.binary_search_rightmost), [array.clear](#array.clear), [array.concat](#array.concat), [array.copy](#array.copy)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Debugging 3](../user manual/writing_scripts/debugging.md)  

References: [array.new_float()](#array.new_float), [array.stdev()](#array.stdev), [array.min()](#array.min), [array.avg()](#array.avg), [array.covariance()](#array.covariance)  



---
