# Map

## map

Keyword used to explicitly declare the "map" type of a variable or a parameter. Map objects (or IDs) can be created with the [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E) function.

Example

```
//@version=6
indicator("map", overlay=true)
map<int, float> a = na
a := map.new<int, float>()
a.put(bar_index, close)
label.new(bar_index, a.get(bar_index), "Current close")
```

Remarks

Map objects are always of [series](https://www.tradingview.com/pine-script-docs/language/type-system/#series) form.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Enums 4](../user manual/language/enums.md) | [Loops 5](../user manual/language/loops.md) | [Maps 6](../user manual/language/maps.md) | [Methods 7](../user manual/language/methods.md) | [Objects 8](../user manual/language/objects.md) | [Type system 9](../user manual/language/type_system.md) | [Variable declarations 10](../user manual/language/variable_declarations.md) | [Debugging 11](../user manual/writing_scripts/debugging.md) | [Limitations 12](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 13](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E)  



---

## map.clear()

Clears the map, removing all key-value pairs from it.

Syntax

```
map.clear(id) → void
```

Arguments

id (any map type) A map object.

Example

```
//@version=6
indicator("map.clear example")
oddMap = map.new<int, bool>()
oddMap.put(1, true)
oddMap.put(2, false)
oddMap.put(3, true)
map.clear(oddMap)
plot(oddMap.size())
```

### See also

Related terms: [map.contains](#map.contains), [map.copy](#map.copy), [map.get](#map.get), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.put_all](#map.put_all), [map.remove](#map.remove)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Maps 2](../user manual/language/maps.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put_all()](#map.put_all), [map.keys()](#map.keys), [map.values()](#map.values), [map.remove()](#map.remove)  



---

## map.contains()

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the `key` was found in the `id` map, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

Syntax

```
map.contains(id, key) → series bool
```

Arguments

id (any map type) A map object.

key (series <type of the map's elements>) The key to search in the map.

Example

```
//@version=6
indicator("map.includes example")
a = map.new<string, float>()
a.put("open", open)
p = close
if map.contains(a, "open")
    p := a.get("open")
plot(p)
```

### See also

Related terms: [map.clear](#map.clear), [map.copy](#map.copy), [map.get](#map.get), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.put_all](#map.put_all), [map.remove](#map.remove)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Maps 2](../user manual/language/maps.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put()](#map.put), [map.keys()](#map.keys), [map.values()](#map.values), [map.size()](#map.size)  



---

## map.copy()

Creates a copy of an existing map.

Syntax

```
map.copy(id) → map<keyType, valueType>
```

Arguments

id (any map type) A map object to copy.

Example

```
//@version=6
indicator("map.copy example")
a = map.new<string, int>()
a.put("example", 1)
b = map.copy(a)
a := map.new<string, int>()
a.put("example", 2)
plot(a.get("example"))
plot(b.get("example"))
```

Returns

A copy of the `id` map.

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.get](#map.get), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.put_all](#map.put_all), [map.remove](#map.remove)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Maps 2](../user manual/language/maps.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put()](#map.put), [map.keys()](#map.keys), [map.values()](#map.values), [map.get()](#map.get), [map.size()](#map.size)  



---

## map.get()

Returns the value associated with the specified `key` in the `id` map.

Syntax

```
map.get(id, key) → <value_type>
```

Arguments

id (any map type) A map object.

key (series <type of the map's elements>) The key of the value to retrieve.

Example

```
//@version=6
indicator("map.get example")
a = map.new<int, int>()
size = 10
for i = 0 to size
    a.put(i, size-i)
plot(map.get(a, 1))
```

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.copy](#map.copy), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.put_all](#map.put_all), [map.remove](#map.remove)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Loops 2](../user manual/language/loops.md) | [Maps 3](../user manual/language/maps.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put()](#map.put), [map.keys()](#map.keys), [map.values()](#map.values), [map.contains()](#map.contains)  



---

## map.keys()

Returns an array of all the keys in the `id` map. The resulting array is a copy and any changes to it are not reflected in the original map.

Syntax

```
map.keys(id) → array<type>
```

Arguments

id (any map type) A map object.

Example

```
//@version=6
indicator("map.keys example")
a = map.new<string, float>()
a.put("open", open)
a.put("high", high)
a.put("low", low)
a.put("close", close)
keys = map.keys(a)
ohlc = 0.0
for key in keys
    ohlc += a.get(key)
plot(ohlc/4)
```

Remarks

Maps maintain insertion order. The elements within the array returned by this function will also be in the insertion order.

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.copy](#map.copy), [map.get](#map.get), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.put_all](#map.put_all), [map.remove](#map.remove)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Loops 2](../user manual/language/loops.md) | [Maps 3](../user manual/language/maps.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put()](#map.put), [map.get()](#map.get), [map.values()](#map.values), [map.size()](#map.size)  



---

## map.new<type,type>()

Creates a new map object: a collection that consists of key-value pairs, where all keys are of the `keyType`, and all values are of the `valueType`.

`keyType` can be a primitive type or enum. For example: [int](https://www.tradingview.com/pine-script-reference/v6/#type_int), [float](https://www.tradingview.com/pine-script-reference/v6/#type_float), [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool), [string](https://www.tradingview.com/pine-script-reference/v6/#type_string), [color](https://www.tradingview.com/pine-script-reference/v6/#type_color).

`valueType` can be of any type except `array<>`, `matrix<>`, and `map<>`. User-defined types are allowed, even if they have `array<>`, `matrix<>`, or `map<>` as one of their fields.

Syntax

```
map.new<keyType, valueType>() → map<keyType, valueType>
```

Example

```
//@version=6
indicator("map.new<string, int> example")
a = map.new<string, int>()
a.put("example", 1)
label.new(bar_index, close, str.tostring(a.get("example")))
```

Returns

The ID of a map object which may be used in other map.\*() functions.

Remarks

Each key is unique and can only appear once. When adding a new value with a key that the map already contains, that value replaces the old value associated with the key.

Maps maintain insertion order. Note that the order does not change when inserting a pair with a `key` that's already in the map. The new pair replaces the existing pair with the `key` in such cases.

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.copy](#map.copy), [map.get](#map.get), [map.keys](#map.keys), [map.put](#map.put), [map.put_all](#map.put_all), [map.remove](#map.remove)  

References: [map.put()](#map.put), [map.keys()](#map.keys), [map.values()](#map.values), [map.get()](#map.get), [array.new<type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_array.new%3Ctype%3E)  



---

## map.put()

Puts a new key-value pair into the `id` map.

Syntax

```
map.put(id, key, value) → <value_type>
```

Arguments

id (any map type) A map object.

key (series <type of the map's elements>) The key to put into the map.

value (series <type of the map's elements>) The key value to put into the map.

Example

```
//@version=6
indicator("map.put example")
a = map.new<string, float>()
map.put(a, "first", 10)
map.put(a, "second", 15)
prevFirst = map.put(a, "first", 20)
currFirst = a.get("first")
plot(prevFirst)
plot(currFirst)
```

Returns

The previous value associated with `key` if the key was already present in the map, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the key is new.

Remarks

Maps maintain insertion order. Note that the order does not change when inserting a pair with a `key` that's already in the map. The new pair replaces the existing pair with the `key` in such cases.

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.copy](#map.copy), [map.get](#map.get), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put_all](#map.put_all), [map.remove](#map.remove)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Enums 4](../user manual/language/enums.md) | [Loops 5](../user manual/language/loops.md) | [Maps 6](../user manual/language/maps.md) | [Debugging 7](../user manual/writing_scripts/debugging.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put_all()](#map.put_all), [map.keys()](#map.keys), [map.values()](#map.values), [map.remove()](#map.remove)  



---

## map.put_all()

Puts all key-value pairs from the `id2` map into the `id` map.

Syntax

```
map.put_all(id, id2) → void
```

Arguments

id (any map type) A map object to append to.

id2 (any map type) A map object to be appended.

Example

```
//@version=6
indicator("map.put_all example")
a = map.new<string, float>()
b = map.new<string, float>()
a.put("first", 10)
a.put("second", 15)
b.put("third", 20)
map.put_all(a, b)
plot(a.get("third"))
```

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.copy](#map.copy), [map.get](#map.get), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.remove](#map.remove)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Maps 2](../user manual/language/maps.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put()](#map.put), [map.keys()](#map.keys), [map.values()](#map.values), [map.remove()](#map.remove)  



---

## map.remove()

Removes a key-value pair from the `id` map.

Syntax

```
map.remove(id, key) → <value_type>
```

Arguments

id (any map type) A map object.

key (series <type of the map's elements>) The key of the pair to remove from the map.

Example

```
//@version=6
indicator("map.remove example")
a = map.new<string, color>()
a.put("firstColor", color.green)
oldColorValue = map.remove(a, "firstColor")
plot(close, color = oldColorValue)
```

Returns

The previous value associated with `key` if the key was present in the map, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if there was no such key.

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.copy](#map.copy), [map.get](#map.get), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.put_all](#map.put_all)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Maps 2](../user manual/language/maps.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put()](#map.put), [map.keys()](#map.keys), [map.values()](#map.values), [map.clear()](#map.clear)  



---

## map.size()

Returns the number of key-value pairs in the `id` map.

Syntax

```
map.size(id) → series int
```

Arguments

id (any map type) A map object.

Example

```
//@version=6
indicator("map.size example")
a = map.new<int, int>()
size = 10
for i = 0 to size
    a.put(i, size-i)
plot(map.size(a))
```

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.copy](#map.copy), [map.get](#map.get), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.put_all](#map.put_all)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Maps 2](../user manual/language/maps.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put()](#map.put), [map.keys()](#map.keys), [map.values()](#map.values), [map.get()](#map.get)  



---

## map.values()

Returns an array of all the values in the `id` map. The resulting array is a copy and any changes to it are not reflected in the original map.

Syntax

```
map.values(id) → array<type>
```

Arguments

id (any map type) A map object.

Example

```
//@version=6
indicator("map.values example")
a = map.new<string, float>()
a.put("open", open)
a.put("high", high)
a.put("low", low)
a.put("close", close)
values = map.values(a)
ohlc = 0.0
for value in values
    ohlc += value
plot(ohlc/4)
```

Remarks

Maps maintain insertion order. The elements within the array returned by this function will also be in the insertion order.

### See also

Related terms: [map.clear](#map.clear), [map.contains](#map.contains), [map.copy](#map.copy), [map.get](#map.get), [map.keys](#map.keys), [map.new_type_type](#map.new_type_type), [map.put](#map.put), [map.put_all](#map.put_all)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Maps 2](../user manual/language/maps.md) | [Debugging 3](../user manual/writing_scripts/debugging.md)  

References: [map.new<type,type>()](https://www.tradingview.com/pine-script-reference/v6/#fun_map.new%3Ctype,type%3E), [map.put()](#map.put), [map.get()](#map.get), [map.keys()](#map.keys), [map.size()](#map.size)  



---
