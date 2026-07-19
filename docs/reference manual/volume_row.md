# Volume Row

## volume_row

A keyword that explicitly declares the type of a variable or parameter as `volume_row`. All `footprint.*()` functions that retrieve row data from a [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint) object return an ID of the `volume_row` type. Scripts can use IDs of this type with the built-in `volume_row.*()` functions to retrieve information about a requested footprint row, including the row's price levels, categorized volume, volume delta, and imbalances.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [footprint](https://www.tradingview.com/pine-script-reference/v6/#type_footprint), [volume_row.up_price()](#volume_row.up_price), [volume_row.down_price()](#volume_row.down_price), [volume_row.total_volume()](#volume_row.total_volume), [volume_row.buy_volume()](#volume_row.buy_volume), [volume_row.sell_volume()](#volume_row.sell_volume), [volume_row.delta()](#volume_row.delta), [volume_row.has_buy_imbalance()](#volume_row.has_buy_imbalance), [volume_row.has_sell_imbalance()](#volume_row.has_sell_imbalance)  



---

## volume_row.buy_volume()

Calculates the total "buy" volume for the volume footprint row represented by a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object.

Syntax

```
volume_row.buy_volume(id) → series float
```

Arguments

id (volume_row) The reference (ID) of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object to analyze.

Returns

The total "buy" volume for the footprint row.

### See also

Related terms: [volume_row.delta](#volume_row.delta), [volume_row.down_price](#volume_row.down_price), [volume_row.has_buy_imbalance](#volume_row.has_buy_imbalance), [volume_row.has_sell_imbalance](#volume_row.has_sell_imbalance), [volume_row.sell_volume](#volume_row.sell_volume), [volume_row.total_volume](#volume_row.total_volume), [volume_row.up_price](#volume_row.up_price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---

## volume_row.delta()

Calculates the volume delta for the volume footprint row represented by a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object. The value represents the difference between the row's "buy" volume and "sell" volume. A positive value indicates that the "buy" volume for the row exceeds the "sell" volume, and a negative value indicates the opposite.

Syntax

```
volume_row.delta(id) → series float
```

Arguments

id (volume_row) The reference (ID) of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object to analyze.

Returns

The volume delta for the footprint row.

### See also

Related terms: [volume_row.buy_volume](#volume_row.buy_volume), [volume_row.down_price](#volume_row.down_price), [volume_row.has_buy_imbalance](#volume_row.has_buy_imbalance), [volume_row.has_sell_imbalance](#volume_row.has_sell_imbalance), [volume_row.sell_volume](#volume_row.sell_volume), [volume_row.total_volume](#volume_row.total_volume), [volume_row.up_price](#volume_row.up_price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---

## volume_row.down_price()

Retrieves the lower price level of the volume footprint row represented by a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object.

Syntax

```
volume_row.down_price(id) → series float
```

Arguments

id (volume_row) The reference (ID) of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object to analyze.

Returns

The lower boundary of the footprint row's price range.

### See also

Related terms: [volume_row.buy_volume](#volume_row.buy_volume), [volume_row.delta](#volume_row.delta), [volume_row.has_buy_imbalance](#volume_row.has_buy_imbalance), [volume_row.has_sell_imbalance](#volume_row.has_sell_imbalance), [volume_row.sell_volume](#volume_row.sell_volume), [volume_row.total_volume](#volume_row.total_volume), [volume_row.up_price](#volume_row.up_price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---

## volume_row.has_buy_imbalance()

Checks whether the volume footprint row represented by a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object has a "buy" imbalance, based on the `imbalance_percent` argument of the [request.footprint()](request.md#request.footprint) call that the object depends on. Returns `true` if the row's "buy" volume exceeds the "sell" volume of the row below it in the footprint by the specified percentage, and `false` otherwise.

Syntax

```
volume_row.has_buy_imbalance(id) → series bool
```

Arguments

id (volume_row) The reference (ID) of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object to analyze.

Returns

A value of `true` if the footprint row has a detected buy imbalance, and `false` otherwise.

### See also

Related terms: [volume_row.buy_volume](#volume_row.buy_volume), [volume_row.delta](#volume_row.delta), [volume_row.down_price](#volume_row.down_price), [volume_row.has_sell_imbalance](#volume_row.has_sell_imbalance), [volume_row.sell_volume](#volume_row.sell_volume), [volume_row.total_volume](#volume_row.total_volume), [volume_row.up_price](#volume_row.up_price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md)  



---

## volume_row.has_sell_imbalance()

Checks whether the volume footprint row represented by a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object has a sell imbalance, based on the `imbalance_percent` argument of the [request.footprint()](request.md#request.footprint) call that the object depends on. Returns `true` if the row's "sell" volume exceeds the "buy" volume of the row above it in the footprint by the specified percentage, and `false` otherwise.

Syntax

```
volume_row.has_sell_imbalance(id) → series bool
```

Arguments

id (volume_row) The reference (ID) of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object to analyze.

Returns

A value of `true` if the footprint row has a detected sell imbalance, and `false` otherwise.

### See also

Related terms: [volume_row.buy_volume](#volume_row.buy_volume), [volume_row.delta](#volume_row.delta), [volume_row.down_price](#volume_row.down_price), [volume_row.has_buy_imbalance](#volume_row.has_buy_imbalance), [volume_row.sell_volume](#volume_row.sell_volume), [volume_row.total_volume](#volume_row.total_volume), [volume_row.up_price](#volume_row.up_price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md)  



---

## volume_row.sell_volume()

Calculates the total "sell" volume for the volume footprint row represented by a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object.

Syntax

```
volume_row.sell_volume(id) → series float
```

Arguments

id (volume_row) The reference (ID) of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object to analyze.

Returns

The total "sell" volume for the footprint row.

### See also

Related terms: [volume_row.buy_volume](#volume_row.buy_volume), [volume_row.delta](#volume_row.delta), [volume_row.down_price](#volume_row.down_price), [volume_row.has_buy_imbalance](#volume_row.has_buy_imbalance), [volume_row.has_sell_imbalance](#volume_row.has_sell_imbalance), [volume_row.total_volume](#volume_row.total_volume), [volume_row.up_price](#volume_row.up_price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---

## volume_row.total_volume()

Calculates the sum of the "buy" and "sell" volume for the volume footprint row represented by a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object.

Syntax

```
volume_row.total_volume(id) → series float
```

Arguments

id (volume_row) The reference (ID) of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object to analyze.

Returns

The total volume for the footprint row.

### See also

Related terms: [volume_row.buy_volume](#volume_row.buy_volume), [volume_row.delta](#volume_row.delta), [volume_row.down_price](#volume_row.down_price), [volume_row.has_buy_imbalance](#volume_row.has_buy_imbalance), [volume_row.has_sell_imbalance](#volume_row.has_sell_imbalance), [volume_row.sell_volume](#volume_row.sell_volume), [volume_row.up_price](#volume_row.up_price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---

## volume_row.up_price()

Retrieves the upper price level of the volume footprint row represented by a [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object.

Syntax

```
volume_row.up_price(id) → series float
```

Arguments

id (volume_row) The reference (ID) of the [volume_row](https://www.tradingview.com/pine-script-reference/v6/#type_volume_row) object to analyze.

Returns

The upper boundary of the footprint row's price range.

### See also

Related terms: [volume_row.buy_volume](#volume_row.buy_volume), [volume_row.delta](#volume_row.delta), [volume_row.down_price](#volume_row.down_price), [volume_row.has_buy_imbalance](#volume_row.has_buy_imbalance), [volume_row.has_sell_imbalance](#volume_row.has_sell_imbalance), [volume_row.sell_volume](#volume_row.sell_volume), [volume_row.total_volume](#volume_row.total_volume)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---
