# Footprint

## footprint

A keyword that explicitly declares the type of a variable or parameter as `footprint`. Scripts create objects of the `footprint` type by calling the [request.footprint()](request.md#request.footprint) function. Scripts can use IDs of this type with the built-in `footprint.*()` functions to retrieve [volume footprint](https://www.tradingview.com/support/solutions/43000726164/) data, including footprint rows, categorized volume sums, and volume delta.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Arrays 3](../user manual/language/arrays.md) | [Maps 4](../user manual/language/maps.md) | [Matrices 5](../user manual/language/matrices.md) | [Methods 6](../user manual/language/methods.md) | [Objects 7](../user manual/language/objects.md) | [Type system 8](../user manual/language/type_system.md) | [Variable declarations 9](../user manual/language/variable_declarations.md) | [Release notes 10](../user manual/release_notes/release_notes.md)  

References: [request.footprint()](request.md#request.footprint), [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row), [footprint.total_volume()](#footprint.total_volume), [footprint.buy_volume()](#footprint.buy_volume), [footprint.sell_volume()](#footprint.sell_volume), [footprint.delta()](#footprint.delta), [footprint.poc()](#footprint.poc), [footprint.vah()](#footprint.vah), [footprint.val()](#footprint.val), [footprint.rows()](#footprint.rows), [footprint.get_row_by_price()](#footprint.get_row_by_price)  



---

## footprint.buy_volume()

Calculates the total "buy" volume for the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object.

Syntax

```
footprint.buy_volume(id) → series float
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

Returns

The total "buy" volume measured by the footprint.

### See also

Related terms: [footprint.delta](#footprint.delta), [footprint.get_row_by_price](#footprint.get_row_by_price), [footprint.poc](#footprint.poc), [footprint.rows](#footprint.rows), [footprint.sell_volume](#footprint.sell_volume), [footprint.total_volume](#footprint.total_volume), [footprint.vah](#footprint.vah), [footprint.val](#footprint.val)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md)  



---

## footprint.delta()

Calculates the overall volume delta for the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object. The value represents the difference between the footprint's total "buy" volume and "sell" volume. A positive value indicates that the total "buy" volume in the footprint exceeds the total "sell" volume, and a negative value indicates the opposite.

Syntax

```
footprint.delta(id) → series float
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

Returns

The overall volume delta for the footprint.

### See also

Related terms: [footprint.buy_volume](#footprint.buy_volume), [footprint.get_row_by_price](#footprint.get_row_by_price), [footprint.poc](#footprint.poc), [footprint.rows](#footprint.rows), [footprint.sell_volume](#footprint.sell_volume), [footprint.total_volume](#footprint.total_volume), [footprint.vah](#footprint.vah), [footprint.val](#footprint.val)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md)  



---

## footprint.get_row_by_price()

Analyzes the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to find the row whose price range includes the specified price level. If the price belongs to one of the rows, the function returns the ID of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object that contains the data for that row. Otherwise, it returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Syntax

```
footprint.get_row_by_price(id, price) → volume_row
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

price (series int/float) The price value for which to find the corresponding footprint row.

Returns

The ID of a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object representing the footprint row that contains the specified price, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the price is outside the footprint's price range.

### See also

Related terms: [footprint.buy_volume](#footprint.buy_volume), [footprint.delta](#footprint.delta), [footprint.poc](#footprint.poc), [footprint.rows](#footprint.rows), [footprint.sell_volume](#footprint.sell_volume), [footprint.total_volume](#footprint.total_volume), [footprint.vah](#footprint.vah), [footprint.val](#footprint.val)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---

## footprint.poc()

Finds the Point of Control (POC) row for the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object, then returns the ID of a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object containing the data for that row.

Syntax

```
footprint.poc(id) → volume_row
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

Returns

The ID of a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object representing the footprint's POC row.

### See also

Related terms: [footprint.buy_volume](#footprint.buy_volume), [footprint.delta](#footprint.delta), [footprint.get_row_by_price](#footprint.get_row_by_price), [footprint.rows](#footprint.rows), [footprint.sell_volume](#footprint.sell_volume), [footprint.total_volume](#footprint.total_volume), [footprint.vah](#footprint.vah), [footprint.val](#footprint.val)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md)  



---

## footprint.rows()

Creates an array containing all [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) IDs from a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object. Each [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object referenced in the array contains data for one row in the calculated volume footprint, where the first object represents the lowest row and the last one represents the highest row.

Syntax

```
footprint.rows(id) → array<volume_row>
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

Returns

The ID of an array containing a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) ID for each row in the footprint.

### See also

Related terms: [footprint.buy_volume](#footprint.buy_volume), [footprint.delta](#footprint.delta), [footprint.get_row_by_price](#footprint.get_row_by_price), [footprint.poc](#footprint.poc), [footprint.sell_volume](#footprint.sell_volume), [footprint.total_volume](#footprint.total_volume), [footprint.vah](#footprint.vah), [footprint.val](#footprint.val)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md)  



---

## footprint.sell_volume()

Calculates the total "sell" volume for the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object.

Syntax

```
footprint.sell_volume(id) → series float
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

Returns

The total "sell" volume measured by the footprint.

### See also

Related terms: [footprint.buy_volume](#footprint.buy_volume), [footprint.delta](#footprint.delta), [footprint.get_row_by_price](#footprint.get_row_by_price), [footprint.poc](#footprint.poc), [footprint.rows](#footprint.rows), [footprint.total_volume](#footprint.total_volume), [footprint.vah](#footprint.vah), [footprint.val](#footprint.val)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md)  



---

## footprint.total_volume()

Calculates the sum of the total "buy" volume and "sell" volume for the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object.

Syntax

```
footprint.total_volume(id) → series float
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

Returns

The total volume measured by the footprint.

### See also

Related terms: [footprint.buy_volume](#footprint.buy_volume), [footprint.delta](#footprint.delta), [footprint.get_row_by_price](#footprint.get_row_by_price), [footprint.poc](#footprint.poc), [footprint.rows](#footprint.rows), [footprint.sell_volume](#footprint.sell_volume), [footprint.vah](#footprint.vah), [footprint.val](#footprint.val)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md)  



---

## footprint.vah()

Finds the Value Area High (VAH) row for the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object, then returns the ID of a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object containing the data for that row.

Syntax

```
footprint.vah(id) → volume_row
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

Returns

The ID of a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object representing the footprint's VAH row.

### See also

Related terms: [footprint.buy_volume](#footprint.buy_volume), [footprint.delta](#footprint.delta), [footprint.get_row_by_price](#footprint.get_row_by_price), [footprint.poc](#footprint.poc), [footprint.rows](#footprint.rows), [footprint.sell_volume](#footprint.sell_volume), [footprint.total_volume](#footprint.total_volume), [footprint.val](#footprint.val)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---

## footprint.val()

Finds the Value Area Low (VAL) row for the volume footprint represented by a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object, then returns the ID of a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object containing the data for that row.

Syntax

```
footprint.val(id) → volume_row
```

Arguments

id (footprint) The reference (ID) of the [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object to analyze.

Returns

The ID of a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object representing the footprint's VAL row.

### See also

Related terms: [footprint.buy_volume](#footprint.buy_volume), [footprint.delta](#footprint.delta), [footprint.get_row_by_price](#footprint.get_row_by_price), [footprint.poc](#footprint.poc), [footprint.rows](#footprint.rows), [footprint.sell_volume](#footprint.sell_volume), [footprint.total_volume](#footprint.total_volume), [footprint.vah](#footprint.vah)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---
