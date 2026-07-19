# Line

## line()

Casts na to line

Syntax

```
line(x) → series line
```

Arguments

x (series line) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to line.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Libraries 7](../user manual/concepts/libraries.md) | [Libraries 8](../user manual/concepts/libraries.md) | [Non-standard charts data 9](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 10](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 11](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 12](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 13](../user manual/concepts/repainting.md) | [Repainting 14](../user manual/concepts/repainting.md) | [Sessions 15](../user manual/concepts/sessions.md) | [Sessions 16](../user manual/concepts/sessions.md) | [Strategies 17](../user manual/concepts/strategies.md) | [Strategies 18](../user manual/concepts/strategies.md) | [Strings 19](../user manual/concepts/strings.md) | [Strings 20](../user manual/concepts/strings.md) | [Time 21](built_in_variables.md#time) | [Time 22](built_in_variables.md#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 23](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 24](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 25](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 26](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 27](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 28](../user manual/errors_and_warnings/RE10143.md) | [Data structures 29](../user manual/faq/data_structures.md) | [Data structures 30](../user manual/faq/data_structures.md) | [FAQ 31](../user manual/faq/general.md) | [FAQ 32](../user manual/faq/general.md) | [Indicators 33](../user manual/faq/indicators.md) | [Indicators 34](../user manual/faq/indicators.md) | [Strategies 35](../user manual/faq/strategies.md) | [Strategies 36](../user manual/faq/strategies.md) | [Strings and formatting 37](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 38](../user manual/faq/strings_and_formatting.md) | [Techniques 39](../user manual/faq/techniques.md) | [Techniques 40](../user manual/faq/techniques.md) | [Times, dates, and sessions 41](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 42](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 43](../user manual/faq/variables_and_operators.md) | [Variables and operators 44](../user manual/faq/variables_and_operators.md) | [Visuals 45](../user manual/faq/visuals.md) | [Visuals 46](../user manual/faq/visuals.md) | [Arrays 47](../user manual/language/arrays.md) | [Arrays 48](../user manual/language/arrays.md) | [Built-ins 49](../user manual/language/built_ins.md) | [Built-ins 50](../user manual/language/built_ins.md) | [Declaration statements 51](../user manual/language/declaration_statements.md) | [Declaration statements 52](../user manual/language/declaration_statements.md) | [Enums 53](../user manual/language/enums.md) | [Enums 54](../user manual/language/enums.md) | [Execution model 55](../user manual/language/execution_model.md) | [Execution model 56](../user manual/language/execution_model.md) | [Loops 57](../user manual/language/loops.md) | [Loops 58](../user manual/language/loops.md) | [Maps 59](../user manual/language/maps.md) | [Maps 60](../user manual/language/maps.md) | [Matrices 61](../user manual/language/matrices.md) | [Matrices 62](../user manual/language/matrices.md) | [Methods 63](../user manual/language/methods.md) | [Methods 64](../user manual/language/methods.md) | [Objects 65](../user manual/language/objects.md) | [Objects 66](../user manual/language/objects.md) | [Operators 67](../user manual/language/operators.md) | [Operators 68](../user manual/language/operators.md) | [Script structure 69](../user manual/language/script_structure.md) | [Script structure 70](../user manual/language/script_structure.md) | [Type system 71](../user manual/language/type_system.md) | [Type system 72](../user manual/language/type_system.md) | [User-defined functions 73](../user manual/language/user_defined_functions.md) | [User-defined functions 74](../user manual/language/user_defined_functions.md) | [Variable declarations 75](../user manual/language/variable_declarations.md) | [Variable declarations 76](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 77](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 3 78](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 6 79](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 80](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 81](../user manual/primer/first_indicator.md) | [First indicator 82](../user manual/primer/first_indicator.md) | [Release notes 83](../user manual/release_notes/release_notes.md) | [Release notes 84](../user manual/release_notes/release_notes.md) | [Backgrounds 85](../user manual/visuals/backgrounds.md) | [Backgrounds 86](../user manual/visuals/backgrounds.md) | [Colors 87](../user manual/visuals/colors.md) | [Colors 88](../user manual/visuals/colors.md) | [Fills 89](../user manual/visuals/fills.md) | [Fills 90](../user manual/visuals/fills.md) | [Levels 91](../user manual/visuals/levels.md) | [Levels 92](../user manual/visuals/levels.md) | [Lines and boxes 93](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 94](../user manual/visuals/lines_and_boxes.md) | [Overview 95](../user manual/visuals/overview.md) | [Overview 96](../user manual/visuals/overview.md) | [Plots 97](../user manual/visuals/plots.md) | [Plots 98](../user manual/visuals/plots.md) | [Tables 99](../user manual/visuals/tables.md) | [Tables 100](../user manual/visuals/tables.md) | [Text and shapes 101](../user manual/visuals/text_and_shapes.md) | [Text and shapes 102](../user manual/visuals/text_and_shapes.md) | [Debugging 103](../user manual/writing_scripts/debugging.md) | [Debugging 104](../user manual/writing_scripts/debugging.md) | [Limitations 105](../user manual/writing_scripts/limitations.md) | [Limitations 106](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 107](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 108](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 109](../user manual/writing_scripts/publishing.md) | [Publishing scripts 110](../user manual/writing_scripts/publishing.md) | [Style guide 111](../user manual/writing_scripts/style_guide.md) | [Style guide 112](../user manual/writing_scripts/style_guide.md)  

References: [float()](types.md#float), [int()](types.md#int), [bool()](types.md#bool), [color()](color.md#color), [string()](types.md#string), [label()](types.md#label)  



---

## line

Keyword used to explicitly declare the "line" type of a variable or a parameter. Line objects (or IDs) can be created with the [line.new()](#line.new) function.

Example

```
//@version=6
indicator("line")
// Empty `line1` line ID.
var line line1 = na
// `line` type is unnecessary because `line.new()` returns "line" type.
var line2 = line.new(na, na, na, na)
line3 = line.new(bar_index - 1, high, bar_index, high, extend = extend.right)
```

Remarks

Line objects are always of "series" form.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Libraries 7](../user manual/concepts/libraries.md) | [Libraries 8](../user manual/concepts/libraries.md) | [Non-standard charts data 9](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 10](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 11](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 12](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 13](../user manual/concepts/repainting.md) | [Repainting 14](../user manual/concepts/repainting.md) | [Sessions 15](../user manual/concepts/sessions.md) | [Sessions 16](../user manual/concepts/sessions.md) | [Strategies 17](../user manual/concepts/strategies.md) | [Strategies 18](../user manual/concepts/strategies.md) | [Strings 19](../user manual/concepts/strings.md) | [Strings 20](../user manual/concepts/strings.md) | [Time 21](built_in_variables.md#time) | [Time 22](built_in_variables.md#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 23](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 24](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 25](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 26](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 27](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 28](../user manual/errors_and_warnings/RE10143.md) | [Data structures 29](../user manual/faq/data_structures.md) | [Data structures 30](../user manual/faq/data_structures.md) | [FAQ 31](../user manual/faq/general.md) | [FAQ 32](../user manual/faq/general.md) | [Indicators 33](../user manual/faq/indicators.md) | [Indicators 34](../user manual/faq/indicators.md) | [Strategies 35](../user manual/faq/strategies.md) | [Strategies 36](../user manual/faq/strategies.md) | [Strings and formatting 37](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 38](../user manual/faq/strings_and_formatting.md) | [Techniques 39](../user manual/faq/techniques.md) | [Techniques 40](../user manual/faq/techniques.md) | [Times, dates, and sessions 41](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 42](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 43](../user manual/faq/variables_and_operators.md) | [Variables and operators 44](../user manual/faq/variables_and_operators.md) | [Visuals 45](../user manual/faq/visuals.md) | [Visuals 46](../user manual/faq/visuals.md) | [Arrays 47](../user manual/language/arrays.md) | [Arrays 48](../user manual/language/arrays.md) | [Built-ins 49](../user manual/language/built_ins.md) | [Built-ins 50](../user manual/language/built_ins.md) | [Declaration statements 51](../user manual/language/declaration_statements.md) | [Declaration statements 52](../user manual/language/declaration_statements.md) | [Enums 53](../user manual/language/enums.md) | [Enums 54](../user manual/language/enums.md) | [Execution model 55](../user manual/language/execution_model.md) | [Execution model 56](../user manual/language/execution_model.md) | [Loops 57](../user manual/language/loops.md) | [Loops 58](../user manual/language/loops.md) | [Maps 59](../user manual/language/maps.md) | [Maps 60](../user manual/language/maps.md) | [Matrices 61](../user manual/language/matrices.md) | [Matrices 62](../user manual/language/matrices.md) | [Methods 63](../user manual/language/methods.md) | [Methods 64](../user manual/language/methods.md) | [Objects 65](../user manual/language/objects.md) | [Objects 66](../user manual/language/objects.md) | [Operators 67](../user manual/language/operators.md) | [Operators 68](../user manual/language/operators.md) | [Script structure 69](../user manual/language/script_structure.md) | [Script structure 70](../user manual/language/script_structure.md) | [Type system 71](../user manual/language/type_system.md) | [Type system 72](../user manual/language/type_system.md) | [User-defined functions 73](../user manual/language/user_defined_functions.md) | [User-defined functions 74](../user manual/language/user_defined_functions.md) | [Variable declarations 75](../user manual/language/variable_declarations.md) | [Variable declarations 76](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 77](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 3 78](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 6 79](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 80](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 81](../user manual/primer/first_indicator.md) | [First indicator 82](../user manual/primer/first_indicator.md) | [Release notes 83](../user manual/release_notes/release_notes.md) | [Release notes 84](../user manual/release_notes/release_notes.md) | [Backgrounds 85](../user manual/visuals/backgrounds.md) | [Backgrounds 86](../user manual/visuals/backgrounds.md) | [Colors 87](../user manual/visuals/colors.md) | [Colors 88](../user manual/visuals/colors.md) | [Fills 89](../user manual/visuals/fills.md) | [Fills 90](../user manual/visuals/fills.md) | [Levels 91](../user manual/visuals/levels.md) | [Levels 92](../user manual/visuals/levels.md) | [Lines and boxes 93](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 94](../user manual/visuals/lines_and_boxes.md) | [Overview 95](../user manual/visuals/overview.md) | [Overview 96](../user manual/visuals/overview.md) | [Plots 97](../user manual/visuals/plots.md) | [Plots 98](../user manual/visuals/plots.md) | [Tables 99](../user manual/visuals/tables.md) | [Tables 100](../user manual/visuals/tables.md) | [Text and shapes 101](../user manual/visuals/text_and_shapes.md) | [Text and shapes 102](../user manual/visuals/text_and_shapes.md) | [Debugging 103](../user manual/writing_scripts/debugging.md) | [Debugging 104](../user manual/writing_scripts/debugging.md) | [Limitations 105](../user manual/writing_scripts/limitations.md) | [Limitations 106](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 107](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 108](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 109](../user manual/writing_scripts/publishing.md) | [Publishing scripts 110](../user manual/writing_scripts/publishing.md) | [Style guide 111](../user manual/writing_scripts/style_guide.md) | [Style guide 112](../user manual/writing_scripts/style_guide.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [line.new()](#line.new)  



---

## line.all

Returns an array filled with all the current lines drawn by the script.

Type

array<line>

Example

```
//@version=6
indicator("line.all")
//delete all lines
line.new(bar_index - 10, close, bar_index, close)
a_allLines = line.all
if array.size(a_allLines) > 0
    for i = 0 to array.size(a_allLines) - 1
        line.delete(array.get(a_allLines, i))
```

Remarks

The array is read-only. Index zero of the array is the ID of the oldest object on the chart.

### See also

Related terms: [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2), [line.new](#line.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [Declaration statements 3](../user manual/language/declaration_statements.md) | [Variable declarations 4](../user manual/language/variable_declarations.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Lines and boxes 6](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new), [label.all](https://www.tradingview.com/pine-script-reference/v6/#var_label.all), [box.all](https://www.tradingview.com/pine-script-reference/v6/#var_box.all), [table.all](https://www.tradingview.com/pine-script-reference/v6/#var_table.all)  



---

## line.copy()

Clones the line object.

Syntax

```
line.copy(id) → series line
```

Arguments

id (series line) Line object.

Example

```
//@version=6
indicator('Last 100 bars price range', overlay = true)
LOOKBACK = 100
highest = ta.highest(LOOKBACK)
lowest = ta.lowest(LOOKBACK)
if barstate.islastconfirmedhistory
    var lineTop = line.new(bar_index[LOOKBACK], highest, bar_index, highest, color = color.green)
    var lineBottom = line.copy(lineTop)
    line.set_y1(lineBottom, lowest)
    line.set_y2(lineBottom, lowest)
    line.set_color(lineBottom, color.red)
```

Returns

New line ID object which may be passed to line.setXXX and line.getXXX functions.

### See also

Related terms: [line.all](#line.all), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2), [line.new](#line.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md) | [Release notes 3](../user manual/release_notes/release_notes.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new), [line.delete()](#line.delete)  



---

## line.delete()

Deletes the specified line object. If it has already been deleted, does nothing.

Syntax

```
line.delete(id) → void
```

Arguments

id (series line) Line object to delete.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2), [line.new](#line.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Memory limits exceeded 2](../user manual/errors_and_warnings/RE10139.md) | [Times, dates, and sessions 3](../user manual/faq/times_dates_and_sessions.md) | [Visuals 4](../user manual/faq/visuals.md) | [Declaration statements 5](../user manual/language/declaration_statements.md) | [Loops 6](../user manual/language/loops.md) | [Type system 7](../user manual/language/type_system.md) | [Variable declarations 8](../user manual/language/variable_declarations.md) | [Lines and boxes 9](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new)  



---

## line.get_price()

Returns the price level of a line at a given bar index.

Syntax

```
line.get_price(id, x) → series float
```

Arguments

id (series line) Line object.

x (series int) Bar index for which price is required.

Example

```
//@version=6
indicator("GetPrice", overlay=true)
var line l = na
if bar_index == 10
    l := line.new(0, high[5], bar_index, high)
plot(line.get_price(l, bar_index), color=color.green)
```

Returns

Price value of line 'id' at bar index 'x'.

Remarks

The line is considered to have been created using 'extend=extend.both'.

This function can only be called for lines created using 'xloc.bar_index'. If you try to call it for a line created with 'xloc.bar_time', it will generate an error.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2), [line.new](#line.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new)  



---

## line.get_x1()

Returns UNIX time or bar index (depending on the last xloc value set) of the first point of the line.

Syntax

```
line.get_x1(id) → series int
```

Arguments

id (series line) Line object.

Example

```
//@version=6
indicator("line.get_x1")
my_line = line.new(time, open, time + 60 * 60 * 24, close, xloc=xloc.bar_time)
a = line.get_x1(my_line)
plot(time - line.get_x1(my_line)) //draws zero plot
```

Returns

UNIX timestamp (in milliseconds) or bar index.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2), [line.new](#line.new)  

References: [line.new()](#line.new)  



---

## line.get_x2()

Returns UNIX time or bar index (depending on the last xloc value set) of the second point of the line.

Syntax

```
line.get_x2(id) → series int
```

Arguments

id (series line) Line object.

Returns

UNIX timestamp (in milliseconds) or bar index.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2), [line.new](#line.new)  

References: [line.new()](#line.new)  



---

## line.get_y1()

Returns price of the first point of the line.

Syntax

```
line.get_y1(id) → series float
```

Arguments

id (series line) Line object.

Returns

Price value.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y2](#line.get_y2), [line.new](#line.new)  

References: [line.new()](#line.new)  



---

## line.get_y2()

Returns price of the second point of the line.

Syntax

```
line.get_y2(id) → series float
```

Arguments

id (series line) Line object.

Returns

Price value.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.new](#line.new)  

References: [line.new()](#line.new)  



---

## line.new()

2 overloads

Creates new line object.

Syntax & Overloads

[```\\
line.new(first_point, second_point, xloc, extend, color, style, width, force_overlay) → series line\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new-0) [```\\
line.new(x1, y1, x2, y2, xloc, extend, color, style, width, force_overlay) → series line\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_line.new-1)

Arguments

first_point (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object that specifies the line's starting coordinate.

second_point (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object that specifies the line's ending coordinate.

xloc (series string) See description of **x1** argument. Possible values: [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) and [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time). Default is [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index).

extend (series string) If extend= [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none), draws segment starting at point (x1, y1) and ending at point (x2, y2). If extend is equal to [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right) or [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left), draws a ray starting at point (x1, y1) or (x2, y2), respectively. If extend= [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both), draws a straight line that goes through these points. Default value is [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none).

color (series color) Line color.

style (series string) Line style. Possible values: [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed), [line.style_arrow_left](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_left), [line.style_arrow_right](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_right), [line.style_arrow_both](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_both).

width (series int) Line width in pixels.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the drawing will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("line.new")
var line1 = line.new(0, low, bar_index, high, extend=extend.right)
var line2 = line.new(time, open, time + 60 * 60 * 24, close, xloc=xloc.bar_time, style=line.style_dashed)
line.set_x2(line1, 0)
line.set_xloc(line1, time, time + 60 * 60 * 24, xloc.bar_time)
line.set_color(line2, color.green)
line.set_width(line2, 5)
```

Returns

Line ID object which may be passed to line.setXXX and line.getXXX functions.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Time 4](built_in_variables.md#time) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 5](../user manual/errors_and_warnings/RE10143.md) | [Data structures 6](../user manual/faq/data_structures.md) | [Indicators 7](../user manual/faq/indicators.md) | [Strategies 8](../user manual/faq/strategies.md) | [Techniques 9](../user manual/faq/techniques.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Visuals 11](../user manual/faq/visuals.md) | [Loops 12](../user manual/language/loops.md) | [Objects 13](../user manual/language/objects.md) | [Script structure 14](../user manual/language/script_structure.md) | [Type system 15](../user manual/language/type_system.md) | [Variable declarations 16](../user manual/language/variable_declarations.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Fills 18](../user manual/visuals/fills.md) | [Lines and boxes 19](../user manual/visuals/lines_and_boxes.md) | [Debugging 20](../user manual/writing_scripts/debugging.md) | [Limitations 21](../user manual/writing_scripts/limitations.md)  

References: [line.delete()](#line.delete), [line.set_x1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_x1), [line.set_y1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_y1), [line.set_xy1()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_xy1), [line.set_x2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_x2), [line.set_y2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_y2), [line.set_xy2()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_xy2), [line.set_xloc()](#line.set_xloc), [line.set_color()](#line.set_color), [line.set_extend()](#line.set_extend), [line.set_style()](#line.set_style), [line.set_width()](#line.set_width)  



---

## line.set_color()

Sets the line color

Syntax

```
line.set_color(id, color) → void
```

Arguments

id (series line) Line object.

color (series color) New line color

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Visuals 3](../user manual/faq/visuals.md) | [Type system 4](../user manual/language/type_system.md) | [Lines and boxes 5](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new)  



---

## line.set_extend()

Sets extending type of this line object. If extend= [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none), draws segment starting at point (x1, y1) and ending at point (x2, y2). If extend is equal to [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right) or [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left), draws a ray starting at point (x1, y1) or (x2, y2), respectively. If extend= [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both), draws a straight line that goes through these points.

Syntax

```
line.set_extend(id, extend) → void
```

Arguments

id (series line) Line object.

extend (series string) New extending type.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none), [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right), [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left), [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both), [line.new()](#line.new)  



---

## line.set_first_point()

Sets the first point of the `id` line to `point`.

Syntax

```
line.set_first_point(id, point) → void
```

Arguments

id (series line) A [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) object.

point (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  



---

## line.set_second_point()

Sets the second point of the `id` line to `point`.

Syntax

```
line.set_second_point(id, point) → void
```

Arguments

id (series line) A [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) object.

point (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  



---

## line.set_style()

Sets the line style

Syntax

```
line.set_style(id, style) → void
```

Arguments

id (series line) Line object.

style (series string) New line style.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed), [line.style_arrow_left](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_left), [line.style_arrow_right](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_right), [line.style_arrow_both](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_both), [line.new()](#line.new)  



---

## line.set_width()

Sets the line width.

Syntax

```
line.set_width(id, width) → void
```

Arguments

id (series line) Line object.

width (series int) New line width in pixels.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new)  



---

## line.set_x1()

Sets bar index or bar time (depending on the xloc) of the first point.

Syntax

```
line.set_x1(id, x) → void
```

Arguments

id (series line) Line object.

x (series int) Bar index or bar time. Note that objects positioned using [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) cannot be drawn further than 500 bars into the future.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

References: [line.new()](#line.new)  



---

## line.set_x2()

Sets bar index or bar time (depending on the xloc) of the second point.

Syntax

```
line.set_x2(id, x) → void
```

Arguments

id (series line) Line object.

x (series int) Bar index or bar time. Note that objects positioned using [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) cannot be drawn further than 500 bars into the future.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

References: [line.new()](#line.new)  



---

## line.set_xloc()

Sets x-location and new bar index/time values.

Syntax

```
line.set_xloc(id, x1, x2, xloc) → void
```

Arguments

id (series line) Line object.

x1 (series int) Bar index or bar time of the first point.

x2 (series int) Bar index or bar time of the second point.

xloc (series string) New x-location value.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index), [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time), [line.new()](#line.new)  



---

## line.set_xy1()

Sets bar index/time and price of the first point.

Syntax

```
line.set_xy1(id, x, y) → void
```

Arguments

id (series line) Line object.

x (series int) Bar index or bar time. Note that objects positioned using [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) cannot be drawn further than 500 bars into the future.

y (series int/float) Price.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Techniques 3](../user manual/faq/techniques.md) | [Visuals 4](../user manual/faq/visuals.md) | [Limitations 5](../user manual/writing_scripts/limitations.md)  

References: [line.new()](#line.new)  



---

## line.set_xy2()

Sets bar index/time and price of the second point

Syntax

```
line.set_xy2(id, x, y) → void
```

Arguments

id (series line) Line object.

x (series int) Bar index or bar time.

y (series int/float) Price.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Techniques 3](../user manual/faq/techniques.md) | [Limitations 4](../user manual/writing_scripts/limitations.md)  

References: [line.new()](#line.new)  



---

## line.set_y1()

Sets price of the first point

Syntax

```
line.set_y1(id, y) → void
```

Arguments

id (series line) Line object.

y (series int/float) Price.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

References: [line.new()](#line.new)  



---

## line.set_y2()

Sets price of the second point.

Syntax

```
line.set_y2(id, y) → void
```

Arguments

id (series line) Line object.

y (series int/float) Price.

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Visuals 2](../user manual/faq/visuals.md)  

References: [line.new()](#line.new)  



---

## line.style_arrow_both

Line style for [line.new()](#line.new) and [line.set_style()](#line.set_style) functions. Solid line with arrows on both points.

Type

const string

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new), [line.set_style()](#line.set_style), [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed), [line.style_arrow_left](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_left), [line.style_arrow_right](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_right)  



---

## line.style_arrow_left

Line style for [line.new()](#line.new) and [line.set_style()](#line.set_style) functions. Solid line with arrow on the first point.

Type

const string

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/faq/strategies.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new), [line.set_style()](#line.set_style), [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed), [line.style_arrow_right](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_right), [line.style_arrow_both](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_both)  



---

## line.style_arrow_right

Line style for [line.new()](#line.new) and [line.set_style()](#line.set_style) functions. Solid line with arrow on the second point.

Type

const string

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new), [line.set_style()](#line.set_style), [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed), [line.style_arrow_left](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_left), [line.style_arrow_both](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_both)  



---

## line.style_dashed

Line style for [line.new()](#line.new) and [line.set_style()](#line.set_style) functions.

Type

const string

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Loops 3](../user manual/language/loops.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new), [line.set_style()](#line.set_style), [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_arrow_left](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_left), [line.style_arrow_right](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_right), [line.style_arrow_both](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_both)  



---

## line.style_dotted

Line style for [line.new()](#line.new) and [line.set_style()](#line.set_style) functions.

Type

const string

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Visuals 3](../user manual/faq/visuals.md) | [Loops 4](../user manual/language/loops.md) | [Lines and boxes 5](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new), [line.set_style()](#line.set_style), [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed), [line.style_arrow_left](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_left), [line.style_arrow_right](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_right), [line.style_arrow_both](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_both)  



---

## line.style_solid

Line style for [line.new()](#line.new) and [line.set_style()](#line.set_style) functions.

Type

const string

### See also

Related terms: [line.all](#line.all), [line.copy](#line.copy), [line.delete](#line.delete), [line.get_price](#line.get_price), [line.get_x1](#line.get_x1), [line.get_x2](#line.get_x2), [line.get_y1](#line.get_y1), [line.get_y2](#line.get_y2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](#line.new), [line.set_style()](#line.set_style), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed), [line.style_arrow_left](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_left), [line.style_arrow_right](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_right), [line.style_arrow_both](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_both)  



---
