# Chart

## chart.bg_color

Returns the color of the chart's background from the "Chart settings/Appearance/Background" field. When a gradient is selected, the middle point of the gradient is returned.

Type

input color

### See also

Related terms: [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko), [chart.is_standard](#chart.is_standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Time 3](built_in_variables.md#time) | [Techniques 4](../user manual/faq/techniques.md) | [Visuals 5](../user manual/faq/visuals.md) | [Enums 6](../user manual/language/enums.md) | [Type system 7](../user manual/language/type_system.md) | [User-defined functions 8](../user manual/language/user_defined_functions.md) | [Debugging 9](../user manual/writing_scripts/debugging.md)  

References: [chart.fg_color](https://www.tradingview.com/pine-script-reference/v6/#var_chart.fg_color)  



---

## chart.fg_color

Returns a color providing optimal contrast with [chart.bg_color](https://www.tradingview.com/pine-script-reference/v6/#var_chart.bg_color).

Type

input color

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko), [chart.is_standard](#chart.is_standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 4](../user manual/concepts/sessions.md) | [Strategies 5](../user manual/concepts/strategies.md) | [Strings 6](../user manual/concepts/strings.md) | [Time 7](built_in_variables.md#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 8](../user manual/errors_and_warnings/CW10003.md) | [Alerts 9](../user manual/faq/alerts.md) | [Data structures 10](../user manual/faq/data_structures.md) | [Functions 11](../user manual/faq/functions.md) | [Other data and timeframes 12](../user manual/faq/other_data_and_timeframes.md) | [Programming 13](../user manual/faq/programming.md) | [Strategies 14](../user manual/faq/strategies.md) | [Strings and formatting 15](../user manual/faq/strings_and_formatting.md) | [Techniques 16](../user manual/faq/techniques.md) | [Times, dates, and sessions 17](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 18](../user manual/faq/variables_and_operators.md) | [Visuals 19](../user manual/faq/visuals.md) | [Arrays 20](../user manual/language/arrays.md) | [Enums 21](../user manual/language/enums.md) | [Execution model 22](../user manual/language/execution_model.md) | [Loops 23](../user manual/language/loops.md) | [Type system 24](../user manual/language/type_system.md) | [User-defined functions 25](../user manual/language/user_defined_functions.md) | [Release notes 26](../user manual/release_notes/release_notes.md) | [Lines and boxes 27](../user manual/visuals/lines_and_boxes.md) | [Debugging 28](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 29](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [chart.bg_color](https://www.tradingview.com/pine-script-reference/v6/#var_chart.bg_color)  



---

## chart.is_heikinashi

Type

simple bool

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the chart type is Heikin Ashi, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko), [chart.is_standard](#chart.is_standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md)  

References: [chart.is_renko](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_renko), [chart.is_linebreak](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_linebreak), [chart.is_kagi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_kagi), [chart.is_pnf](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_pnf), [chart.is_range](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_range)  



---

## chart.is_kagi

Type

simple bool

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the chart type is Kagi, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko), [chart.is_standard](#chart.is_standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md)  

References: [chart.is_renko](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_renko), [chart.is_linebreak](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_linebreak), [chart.is_heikinashi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_heikinashi), [chart.is_pnf](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_pnf), [chart.is_range](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_range)  



---

## chart.is_linebreak

Type

simple bool

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the chart type is Line break, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko), [chart.is_standard](#chart.is_standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md)  

References: [chart.is_renko](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_renko), [chart.is_heikinashi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_heikinashi), [chart.is_kagi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_kagi), [chart.is_pnf](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_pnf), [chart.is_range](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_range)  



---

## chart.is_pnf

Type

simple bool

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the chart type is Point & figure, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko), [chart.is_standard](#chart.is_standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md)  

References: [chart.is_renko](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_renko), [chart.is_linebreak](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_linebreak), [chart.is_kagi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_kagi), [chart.is_heikinashi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_heikinashi), [chart.is_range](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_range)  



---

## chart.is_range

Type

simple bool

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the chart type is Range, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_renko](#chart.is_renko), [chart.is_standard](#chart.is_standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md)  

References: [chart.is_renko](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_renko), [chart.is_linebreak](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_linebreak), [chart.is_kagi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_kagi), [chart.is_pnf](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_pnf), [chart.is_heikinashi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_heikinashi)  



---

## chart.is_renko

Type

simple bool

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the chart type is Renko, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_standard](#chart.is_standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md)  

References: [chart.is_heikinashi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_heikinashi), [chart.is_linebreak](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_linebreak), [chart.is_kagi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_kagi), [chart.is_pnf](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_pnf), [chart.is_range](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_range)  



---

## chart.is_standard

Type

simple bool

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the chart type is not one of the following: Renko, Kagi, Line break, Point & figure, Range, Heikin Ashi; [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [Type system 3](../user manual/language/type_system.md) | [Variable declarations 4](../user manual/language/variable_declarations.md) | [Debugging 5](../user manual/writing_scripts/debugging.md)  

References: [chart.is_renko](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_renko), [chart.is_linebreak](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_linebreak), [chart.is_kagi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_kagi), [chart.is_pnf](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_pnf), [chart.is_range](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_range), [chart.is_heikinashi](https://www.tradingview.com/pine-script-reference/v6/#var_chart.is_heikinashi)  



---

## chart.left_visible_bar_time

The [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) of the leftmost bar currently visible on the chart.

Type

input int

Remarks

Scripts using this variable will automatically re-execute when its value updates to reflect changes in the chart, which can be caused by users scrolling the chart, or new real-time bars.

Alerts created on a script that includes this variable will only use the value assigned to the variable at the moment of the alert's creation, regardless of whether the value changes afterward, which may lead to repainting.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Time 3](built_in_variables.md#time) | [Type system 4](../user manual/language/type_system.md) | [Fills 5](../user manual/visuals/fills.md) | [Debugging 6](../user manual/writing_scripts/debugging.md)  

References: [chart.right_visible_bar_time](https://www.tradingview.com/pine-script-reference/v6/#var_chart.right_visible_bar_time)  



---

## chart.point

Keyword to explicitly declare the type of a variable or parameter as `chart.point`. Scripts can produce `chart.point` instances using the [chart.point.from_time()](#chart.point.from_time), [chart.point.from_index()](#chart.point.from_index), [chart.point.now()](#chart.point.now), and [chart.point.new()](#chart.point.new) functions.

Fields

index (series int) The x-coordinate of the point, expressed as a bar index value.

time (series int) The x-coordinate of the point, expressed as a UNIX time value, in milliseconds.

price (series float) The y-coordinate of the point.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Visuals 4](../user manual/faq/visuals.md) | [Arrays 5](../user manual/language/arrays.md) | [Loops 6](../user manual/language/loops.md) | [Maps 7](../user manual/language/maps.md) | [Matrices 8](../user manual/language/matrices.md) | [Methods 9](../user manual/language/methods.md) | [Objects 10](../user manual/language/objects.md) | [Type system 11](../user manual/language/type_system.md) | [Variable declarations 12](../user manual/language/variable_declarations.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Fills 14](../user manual/visuals/fills.md) | [Lines and boxes 15](../user manual/visuals/lines_and_boxes.md) | [Overview 16](../user manual/visuals/overview.md) | [Profiling and optimization 17](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline)  



---

## chart.point.copy()

Creates a copy of a [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object with the specified `id`.

Syntax

```
chart.point.copy(id) → chart.point
```

Arguments

id (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object.

### See also

Related terms: [chart.point.from_index](#chart.point.from_index), [chart.point.from_time](#chart.point.from_time), [chart.point.new](#chart.point.new), [chart.point.now](#chart.point.now)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md)  



---

## chart.point.from_index()

Returns a [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object with `index` as its x-coordinate and `price` as its y-coordinate.

Syntax

```
chart.point.from_index(index, price) → chart.point
```

Arguments

index (series int) The x-coordinate of the point, expressed as a bar index value.

price (series int/float) The y-coordinate of the point.

Remarks

The `time` field values of [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) instances returned from this function will be [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), meaning drawing objects with `xloc` values set to `xloc.bar_time` will not work with them.

### See also

Related terms: [chart.point.copy](#chart.point.copy), [chart.point.from_time](#chart.point.from_time), [chart.point.new](#chart.point.new), [chart.point.now](#chart.point.now)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Visuals 2](../user manual/faq/visuals.md) | [Arrays 3](../user manual/language/arrays.md) | [Loops 4](../user manual/language/loops.md) | [Type system 5](../user manual/language/type_system.md) | [Fills 6](../user manual/visuals/fills.md) | [Lines and boxes 7](../user manual/visuals/lines_and_boxes.md) | [Overview 8](../user manual/visuals/overview.md) | [Profiling and optimization 9](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## chart.point.from_time()

Returns a [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object with `time` as its x-coordinate and `price` as its y-coordinate.

Syntax

```
chart.point.from_time(time, price) → chart.point
```

Arguments

time (series int) The x-coordinate of the point, expressed as a UNIX time value, in milliseconds.

price (series int/float) The y-coordinate of the point.

Remarks

The `index` field values of [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) instances returned from this function will be [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), meaning drawing objects with `xloc` values set to `xloc.bar_index` will not work with them.

### See also

Related terms: [chart.point.copy](#chart.point.copy), [chart.point.from_index](#chart.point.from_index), [chart.point.new](#chart.point.new), [chart.point.now](#chart.point.now)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Visuals 4](../user manual/faq/visuals.md) | [Type system 5](../user manual/language/type_system.md) | [Lines and boxes 6](../user manual/visuals/lines_and_boxes.md) | [Overview 7](../user manual/visuals/overview.md)  



---

## chart.point.new()

Creates a new [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object with the specified `time`, `index`, and `price`.

Syntax

```
chart.point.new(time, index, price) → chart.point
```

Arguments

time (series int) The x-coordinate of the point, expressed as a UNIX time value, in milliseconds.

index (series int) The x-coordinate of the point, expressed as a bar index value.

price (series int/float) The y-coordinate of the point.

Remarks

Whether a drawing object uses a point's `time` or `index` field as an x-coordinate depends on the `xloc` type used in the function call that returned the drawing.

It's important to note that this function does not verify that the `time` and `index` values refer to the same bar.

### See also

Related terms: [chart.point.copy](#chart.point.copy), [chart.point.from_index](#chart.point.from_index), [chart.point.from_time](#chart.point.from_time), [chart.point.now](#chart.point.now)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Visuals 2](../user manual/faq/visuals.md) | [Type system 3](../user manual/language/type_system.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Fills 5](../user manual/visuals/fills.md) | [Profiling and optimization 6](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [polyline.new()](polyline.md#polyline.new)  



---

## chart.point.now()

Returns a [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object with `price` as the y-coordinate

Syntax

```
chart.point.now(price) → chart.point
```

Arguments

price (series int/float) The y-coordinate of the point. Optional. The default is [close](https://www.tradingview.com/pine-script-reference/v6/#var_close).

Remarks

The [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) instance returned from this function records values for its `index` and `time` fields on the bar it executed on, making it suitable for use with drawing objects of any `xloc` type.

### See also

Related terms: [chart.point.copy](#chart.point.copy), [chart.point.from_index](#chart.point.from_index), [chart.point.from_time](#chart.point.from_time), [chart.point.new](#chart.point.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md) | [Variable declarations 4](../user manual/language/variable_declarations.md) | [Lines and boxes 5](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 6](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## chart.right_visible_bar_time

The [time](https://www.tradingview.com/pine-script-reference/v6/#var_time) of the rightmost bar currently visible on the chart.

Type

input int

Remarks

Scripts using this variable will automatically re-execute when its value updates to reflect changes in the chart, which can be caused by users scrolling the chart, or new real-time bars.

Alerts created on a script that includes this variable will only use the value assigned to the variable at the moment of the alert's creation, regardless of whether the value changes afterward, which may lead to repainting.

### See also

Related terms: [chart.bg_color](#chart.bg_color), [chart.fg_color](#chart.fg_color), [chart.is_heikinashi](#chart.is_heikinashi), [chart.is_kagi](#chart.is_kagi), [chart.is_linebreak](#chart.is_linebreak), [chart.is_pnf](#chart.is_pnf), [chart.is_range](#chart.is_range), [chart.is_renko](#chart.is_renko)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strings 3](../user manual/concepts/strings.md) | [Time 4](built_in_variables.md#time) | [Indicators 5](../user manual/faq/indicators.md) | [Type system 6](../user manual/language/type_system.md) | [Fills 7](../user manual/visuals/fills.md) | [Debugging 8](../user manual/writing_scripts/debugging.md)  

References: [chart.left_visible_bar_time](https://www.tradingview.com/pine-script-reference/v6/#var_chart.left_visible_bar_time)  



---
