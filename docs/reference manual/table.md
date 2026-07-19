# Table

## table()

Casts na to table

Syntax

```
table(x) → series table
```

Arguments

x (series table) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to table.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strategies 12](../user manual/concepts/strategies.md) | [Strings 13](../user manual/concepts/strings.md) | [Strings 14](../user manual/concepts/strings.md) | [Time 15](built_in_variables.md#time) | [Time 16](built_in_variables.md#time) | [Timeframes 17](../user manual/concepts/timeframes.md) | [Timeframes 18](../user manual/concepts/timeframes.md) | [Overview 19](../user manual/errors_and_warnings/overview.md) | [Overview 20](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 21](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 22](../user manual/errors_and_warnings/RE10139.md) | [Data structures 23](../user manual/faq/data_structures.md) | [Data structures 24](../user manual/faq/data_structures.md) | [Functions 25](../user manual/faq/functions.md) | [Functions 26](../user manual/faq/functions.md) | [Other data and timeframes 27](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 28](../user manual/faq/other_data_and_timeframes.md) | [Strings and formatting 29](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 30](../user manual/faq/strings_and_formatting.md) | [Techniques 31](../user manual/faq/techniques.md) | [Techniques 32](../user manual/faq/techniques.md) | [Times, dates, and sessions 33](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 34](../user manual/faq/times_dates_and_sessions.md) | [Visuals 35](../user manual/faq/visuals.md) | [Visuals 36](../user manual/faq/visuals.md) | [Arrays 37](../user manual/language/arrays.md) | [Arrays 38](../user manual/language/arrays.md) | [Conditional structures 39](../user manual/language/conditional_structures.md) | [Conditional structures 40](../user manual/language/conditional_structures.md) | [Declaration statements 41](../user manual/language/declaration_statements.md) | [Declaration statements 42](../user manual/language/declaration_statements.md) | [Enums 43](../user manual/language/enums.md) | [Enums 44](../user manual/language/enums.md) | [Loops 45](../user manual/language/loops.md) | [Loops 46](../user manual/language/loops.md) | [Maps 47](../user manual/language/maps.md) | [Maps 48](../user manual/language/maps.md) | [Matrices 49](../user manual/language/matrices.md) | [Matrices 50](../user manual/language/matrices.md) | [Methods 51](../user manual/language/methods.md) | [Methods 52](../user manual/language/methods.md) | [Objects 53](../user manual/language/objects.md) | [Objects 54](../user manual/language/objects.md) | [Operators 55](../user manual/language/operators.md) | [Operators 56](../user manual/language/operators.md) | [Type system 57](../user manual/language/type_system.md) | [Type system 58](../user manual/language/type_system.md) | [Variable declarations 59](../user manual/language/variable_declarations.md) | [Variable declarations 60](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 61](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 62](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 63](../user manual/release_notes/release_notes.md) | [Release notes 64](../user manual/release_notes/release_notes.md) | [Backgrounds 65](../user manual/visuals/backgrounds.md) | [Backgrounds 66](../user manual/visuals/backgrounds.md) | [Colors 67](../user manual/visuals/colors.md) | [Colors 68](../user manual/visuals/colors.md) | [Lines and boxes 69](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 70](../user manual/visuals/lines_and_boxes.md) | [Overview 71](../user manual/visuals/overview.md) | [Overview 72](../user manual/visuals/overview.md) | [Plots 73](../user manual/visuals/plots.md) | [Plots 74](../user manual/visuals/plots.md) | [Tables 75](../user manual/visuals/tables.md) | [Tables 76](../user manual/visuals/tables.md) | [Text and shapes 77](../user manual/visuals/text_and_shapes.md) | [Text and shapes 78](../user manual/visuals/text_and_shapes.md) | [Debugging 79](../user manual/writing_scripts/debugging.md) | [Debugging 80](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 81](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 82](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [float()](types.md#float), [int()](types.md#int), [bool()](types.md#bool), [color()](color.md#color), [string()](types.md#string), [line()](line.md#line), [label()](types.md#label)  



---

## table

Keyword used to explicitly declare the "table" type of a variable or a parameter. Table objects (or IDs) can be created with the [table.new()](#table.new) function.

Example

```
//@version=6
indicator("table")
// Empty `table1` table ID.
var table table1 = na
// `table` type is unnecessary because `table.new()` returns "table" type.
var table2 = table.new(position.top_left, na, na)

if barstate.islastconfirmedhistory
    var table3 = table.new(position = position.top_right, columns = 1, rows = 1, bgcolor = color.yellow, border_width = 1)
    table.cell(table_id = table3, column = 0, row = 0, text = "table3 text")
```

Remarks

Table objects are always of "series" form.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strategies 12](../user manual/concepts/strategies.md) | [Strings 13](../user manual/concepts/strings.md) | [Strings 14](../user manual/concepts/strings.md) | [Time 15](built_in_variables.md#time) | [Time 16](built_in_variables.md#time) | [Timeframes 17](../user manual/concepts/timeframes.md) | [Timeframes 18](../user manual/concepts/timeframes.md) | [Overview 19](../user manual/errors_and_warnings/overview.md) | [Overview 20](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 21](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 22](../user manual/errors_and_warnings/RE10139.md) | [Data structures 23](../user manual/faq/data_structures.md) | [Data structures 24](../user manual/faq/data_structures.md) | [Functions 25](../user manual/faq/functions.md) | [Functions 26](../user manual/faq/functions.md) | [Other data and timeframes 27](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 28](../user manual/faq/other_data_and_timeframes.md) | [Strings and formatting 29](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 30](../user manual/faq/strings_and_formatting.md) | [Techniques 31](../user manual/faq/techniques.md) | [Techniques 32](../user manual/faq/techniques.md) | [Times, dates, and sessions 33](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 34](../user manual/faq/times_dates_and_sessions.md) | [Visuals 35](../user manual/faq/visuals.md) | [Visuals 36](../user manual/faq/visuals.md) | [Arrays 37](../user manual/language/arrays.md) | [Arrays 38](../user manual/language/arrays.md) | [Conditional structures 39](../user manual/language/conditional_structures.md) | [Conditional structures 40](../user manual/language/conditional_structures.md) | [Declaration statements 41](../user manual/language/declaration_statements.md) | [Declaration statements 42](../user manual/language/declaration_statements.md) | [Enums 43](../user manual/language/enums.md) | [Enums 44](../user manual/language/enums.md) | [Loops 45](../user manual/language/loops.md) | [Loops 46](../user manual/language/loops.md) | [Maps 47](../user manual/language/maps.md) | [Maps 48](../user manual/language/maps.md) | [Matrices 49](../user manual/language/matrices.md) | [Matrices 50](../user manual/language/matrices.md) | [Methods 51](../user manual/language/methods.md) | [Methods 52](../user manual/language/methods.md) | [Objects 53](../user manual/language/objects.md) | [Objects 54](../user manual/language/objects.md) | [Operators 55](../user manual/language/operators.md) | [Operators 56](../user manual/language/operators.md) | [Type system 57](../user manual/language/type_system.md) | [Type system 58](../user manual/language/type_system.md) | [Variable declarations 59](../user manual/language/variable_declarations.md) | [Variable declarations 60](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 61](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 62](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 63](../user manual/release_notes/release_notes.md) | [Release notes 64](../user manual/release_notes/release_notes.md) | [Backgrounds 65](../user manual/visuals/backgrounds.md) | [Backgrounds 66](../user manual/visuals/backgrounds.md) | [Colors 67](../user manual/visuals/colors.md) | [Colors 68](../user manual/visuals/colors.md) | [Lines and boxes 69](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 70](../user manual/visuals/lines_and_boxes.md) | [Overview 71](../user manual/visuals/overview.md) | [Overview 72](../user manual/visuals/overview.md) | [Plots 73](../user manual/visuals/plots.md) | [Plots 74](../user manual/visuals/plots.md) | [Tables 75](../user manual/visuals/tables.md) | [Tables 76](../user manual/visuals/tables.md) | [Text and shapes 77](../user manual/visuals/text_and_shapes.md) | [Text and shapes 78](../user manual/visuals/text_and_shapes.md) | [Debugging 79](../user manual/writing_scripts/debugging.md) | [Debugging 80](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 81](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 82](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [table.new()](#table.new)  



---

## table.all

Returns an array filled with all the current tables drawn by the script.

Type

array<table>

Example

```
//@version=6
indicator("table.all")
//delete all tables
table.new(position = position.top_right, columns = 2, rows = 1, bgcolor = color.yellow, border_width = 1)
a_allTables = table.all
if array.size(a_allTables) > 0
    for i = 0 to array.size(a_allTables) - 1
        table.delete(array.get(a_allTables, i))
```

Remarks

The array is read-only. Index zero of the array is the ID of the oldest object on the chart.

### See also

Related terms: [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting), [table.cell_set_text_halign](#table.cell_set_text_halign)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [table.new()](#table.new), [line.all](https://www.tradingview.com/pine-script-reference/v6/#var_line.all), [label.all](https://www.tradingview.com/pine-script-reference/v6/#var_label.all), [box.all](https://www.tradingview.com/pine-script-reference/v6/#var_box.all)  



---

## table.cell()

The function defines a cell in the table and sets its attributes.

Syntax

```
table.cell(table_id, column, row, text, width, height, text_color, text_halign, text_valign, text_size, bgcolor, tooltip, text_font_family, text_formatting) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

text (series string) The text to be displayed inside the cell. Optional. The default is empty string.

width (series int/float) The width of the cell as a % of the indicator's visual space. Optional. By default, auto-adjusts the width based on the text inside the cell. Value 0 has the same effect.

height (series int/float) The height of the cell as a % of the indicator's visual space. Optional. By default, auto-adjusts the height based on the text inside of the cell. Value 0 has the same effect.

text_color (series color) The color of the text. Optional. The default is [color.black](https://www.tradingview.com/pine-script-reference/v6/#const_color.black).

text_halign (series string) The horizontal alignment of the cell's text. Optional. The default value is [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center). Possible values: [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right).

text_valign (series string) The vertical alignment of the cell's text. Optional. The default value is [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center). Possible values: [text.align_top](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_top), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_bottom](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_bottom).

text_size (series int/string) Size of the object. The size can be any positive integer, or one of the size.\* built-in constant strings. The constant strings and their equivalent integer values are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto) (0), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny) (8), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small) (10), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal) (14), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large) (20), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge) (36). The default value is [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal) or 14.

bgcolor (series color) The background color of the text. Optional. The default is no color.

tooltip (series string) The tooltip to be displayed inside the cell. Optional.

text_font_family (series string) The font family of the text. Optional. The default value is [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default). Possible values: [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace).

text_formatting (series text_format) The formatting of the displayed text. Formatting options support addition. For example, `text.format_bold + text.format_italic` will make the text both bold and italicized. Possible values: [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none), [text.format_bold](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_bold), [text.format_italic](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_italic). Optional. The default is [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none).

Remarks

This function does not create the table itself, but defines the table’s cells. To use it, you first need to create a table object with [table.new()](#table.new).

Each [table.cell()](#table.cell) call overwrites all previously defined properties of a cell. If you call [table.cell()](#table.cell) twice in a row, e.g., the first time with text='Test Text', and the second time with text_color= [color.red](https://www.tradingview.com/pine-script-reference/v6/#const_color.red) but without a new text argument, the default value of the 'text' being an empty string, it will overwrite 'Test Text', and your cell will display an empty string. If you want, instead, to modify any of the cell's properties, use the table.cell_set_\*() functions.

A single script can only display one table in each of the possible locations. If [table.cell()](#table.cell) is used on several bars to change the same attribute of a cell (e.g. change the background color of the cell to red on the first bar, then to yellow on the second bar), only the last change will be reflected in the table, i.e., the cell’s background will be yellow. Avoid unnecessary setting of cell properties by enclosing function calls in an [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast) block whenever possible, to restrict their execution to the last bar of the series.

### See also

Related terms: [table.all](#table.all), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting), [table.cell_set_text_halign](#table.cell_set_text_halign)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strings 4](../user manual/concepts/strings.md) | [Timeframes 5](../user manual/concepts/timeframes.md) | [Memory limits exceeded 6](../user manual/errors_and_warnings/RE10139.md) | [Data structures 7](../user manual/faq/data_structures.md) | [Functions 8](../user manual/faq/functions.md) | [Other data and timeframes 9](../user manual/faq/other_data_and_timeframes.md) | [Strings and formatting 10](../user manual/faq/strings_and_formatting.md) | [Techniques 11](../user manual/faq/techniques.md) | [Times, dates, and sessions 12](../user manual/faq/times_dates_and_sessions.md) | [Arrays 13](../user manual/language/arrays.md) | [Conditional structures 14](../user manual/language/conditional_structures.md) | [Release notes 15](../user manual/release_notes/release_notes.md) | [Backgrounds 16](../user manual/visuals/backgrounds.md) | [Plots 17](../user manual/visuals/plots.md) | [Tables 18](../user manual/visuals/tables.md) | [Text and shapes 19](../user manual/visuals/text_and_shapes.md) | [Debugging 20](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 21](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text()](#table.cell_set_text), [table.cell_set_text_formatting()](#table.cell_set_text_formatting), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip)  



---

## table.cell_set_bgcolor()

The function sets the background color of the cell.

Syntax

```
table.cell_set_bgcolor(table_id, column, row, bgcolor) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

bgcolor (series color) The background color of the cell.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting), [table.cell_set_text_halign](#table.cell_set_text_halign)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Times, dates, and sessions 2](../user manual/faq/times_dates_and_sessions.md) | [Profiling and optimization 3](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text()](#table.cell_set_text), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip)  



---

## table.cell_set_height()

The function sets the height of cell.

Syntax

```
table.cell_set_height(table_id, column, row, height) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

height (series int/float) The height of the cell as a % of the chart window. Passing 0 auto-adjusts the height based on the text inside of the cell.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting), [table.cell_set_text_halign](#table.cell_set_text_halign)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_text()](#table.cell_set_text), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip)  



---

## table.cell_set_text()

The function sets the text in the specified cell.

Syntax

```
table.cell_set_text(table_id, column, row, text) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

text (series string) The text to be displayed inside the cell.

Example

```
//@version=6
indicator("TABLE example")
var tLog = table.new(position = position.top_left, rows = 1, columns = 2, bgcolor = color.yellow, border_width=1)
table.cell(tLog, row = 0, column = 0, text = "sometext", text_color = color.blue)
table.cell_set_text(tLog, row = 0, column = 0, text = "sometext")
```

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting), [table.cell_set_text_halign](#table.cell_set_text_halign)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Timeframes 3](../user manual/concepts/timeframes.md) | [Strings and formatting 4](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Profiling and optimization 6](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip), [table.cell_set_text_formatting()](#table.cell_set_text_formatting)  



---

## table.cell_set_text_color()

The function sets the color of the text inside the cell.

Syntax

```
table.cell_set_text_color(table_id, column, row, text_color) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

text_color (series color) The color of the text.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting), [table.cell_set_text_halign](#table.cell_set_text_halign)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings and formatting 2](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 3](../user manual/faq/times_dates_and_sessions.md) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text()](#table.cell_set_text), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip)  



---

## table.cell_set_text_font_family()

The function sets the font family of the text inside the cell.

Syntax

```
table.cell_set_text_font_family(table_id, column, row, text_font_family) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

text_font_family (series string) The font family of the text. Possible values: [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace).

Example

```
//@version=6
indicator("Example of setting the table cell font")
var t = table.new(position.top_left, rows = 1, columns = 1)
table.cell(t, 0, 0, "monospace", text_color = color.blue)
table.cell_set_text_font_family(t, 0, 0, font.family_monospace)
```

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_formatting](#table.cell_set_text_formatting), [table.cell_set_text_halign](#table.cell_set_text_halign)  

References: [table.new()](#table.new), [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace)  



---

## table.cell_set_text_formatting()

Sets the formatting attributes the drawing applies to displayed text.

Syntax

```
table.cell_set_text_formatting(table_id, column, row, text_formatting) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

text_formatting (series text_format) The formatting of the displayed text. Formatting options support addition. For example, `text.format_bold + text.format_italic` will make the text both bold and italicized. Possible values: [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none), [text.format_bold](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_bold), [text.format_italic](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_italic). Optional. The default is [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none).

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_halign](#table.cell_set_text_halign)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Tables 2](../user manual/visuals/tables.md)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip), [table.cell_set_text()](#table.cell_set_text)  



---

## table.cell_set_text_halign()

The function sets the horizontal alignment of the cell's text.

Syntax

```
table.cell_set_text_halign(table_id, column, row, text_halign) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

text_halign (series string) The horizontal alignment of a cell's text. Possible values: [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right).

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text()](#table.cell_set_text), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip)  



---

## table.cell_set_text_size()

The function sets the size of the cell's text.

Syntax

```
table.cell_set_text_size(table_id, column, row, text_size) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

text_size (series int/string) Size of the object. The size can be any positive integer, or one of the size.\* built-in constant strings. The constant strings and their equivalent integer values are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto) (0), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny) (8), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small) (10), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal) (14), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large) (20), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge) (36). The default value is [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal) or 14.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text()](#table.cell_set_text), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip)  



---

## table.cell_set_text_valign()

The function sets the vertical alignment of a cell's text.

Syntax

```
table.cell_set_text_valign(table_id, column, row, text_valign) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

text_valign (series string) The vertical alignment of the cell's text. Possible values: [text.align_top](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_top), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_bottom](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_bottom).

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text()](#table.cell_set_text), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_tooltip()](#table.cell_set_tooltip)  



---

## table.cell_set_tooltip()

The function sets the tooltip in the specified cell.

Syntax

```
table.cell_set_tooltip(table_id, column, row, tooltip) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

tooltip (series string) The tooltip to be displayed inside the cell.

Example

```
//@version=6
indicator("TABLE example")
var tLog = table.new(position = position.top_left, rows = 1, columns = 2, bgcolor = color.yellow, border_width=1)
table.cell(tLog, row = 0, column = 0, text = "sometext", text_color = color.blue)
table.cell_set_tooltip(tLog, row = 0, column = 0, tooltip = "sometext")
```

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_width()](#table.cell_set_width), [table.cell_set_text()](#table.cell_set_text)  



---

## table.cell_set_width()

The function sets the width of the cell.

Syntax

```
table.cell_set_width(table_id, column, row, width) → void
```

Arguments

table_id (series table) A table object.

column (series int) The index of the cell's column. Numbering starts at 0.

row (series int) The index of the cell's row. Numbering starts at 0.

width (series int/float) The width of the cell as a % of the chart window. Passing 0 auto-adjusts the width based on the text inside of the cell.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.cell_set_bgcolor()](#table.cell_set_bgcolor), [table.cell_set_height()](#table.cell_set_height), [table.cell_set_text()](#table.cell_set_text), [table.cell_set_text_color()](#table.cell_set_text_color), [table.cell_set_text_halign()](#table.cell_set_text_halign), [table.cell_set_text_size()](#table.cell_set_text_size), [table.cell_set_text_valign()](#table.cell_set_text_valign), [table.cell_set_tooltip()](#table.cell_set_tooltip)  



---

## table.clear()

The function removes a cell or a sequence of cells from the table. The cells are removed in a rectangle shape where the start_column and start_row specify the top-left corner, and end_column and end_row specify the bottom-right corner.

Syntax

```
table.clear(table_id, start_column, start_row, end_column, end_row) → void
```

Arguments

table_id (series table) A table object.

start_column (series int) The index of the column of the first cell to delete. Numbering starts at 0.

start_row (series int) The index of the row of the first cell to delete. Numbering starts at 0.

end_column (series int) The index of the column of the last cell to delete. Optional. The default is the argument used for start_column. Numbering starts at 0.

end_row (series int) The index of the row of the last cell to delete. Optional. The default is the argument used for start_row. Numbering starts at 0.

Example

```
//@version=6
indicator("A donut", overlay=true)
if barstate.islast
    colNum = 8, rowNum = 8
    padding = "◯"
    donutTable = table.new(position.middle_right, colNum, rowNum)
    for c = 0 to colNum - 1
        for r = 0 to rowNum - 1
            table.cell(donutTable, c, r, text=padding, bgcolor=#face6e, text_color=color.new(color.black, 100))
    table.clear(donutTable, 2, 2, 5, 5)
```

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Tables 2](../user manual/visuals/tables.md)  

References: [table.delete()](#table.delete), [table.new()](#table.new)  



---

## table.delete()

The function deletes a table.

Syntax

```
table.delete(table_id) → void
```

Arguments

table_id (series table) A table object.

Example

```
//@version=6
indicator("table.delete example")
var testTable = table.new(position = position.top_right, columns = 2, rows = 1, bgcolor = color.yellow, border_width = 1)
if barstate.islast
    table.cell(table_id = testTable, column = 0, row = 0, text = "Open is " + str.tostring(open))
    table.cell(table_id = testTable, column = 1, row = 0, text = "Close is " + str.tostring(close), bgcolor=color.teal)
if barstate.isrealtime
    table.delete(testTable)
```

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Tables 2](../user manual/visuals/tables.md)  

References: [table.new()](#table.new), [table.clear()](#table.clear)  



---

## table.merge_cells()

The function merges a sequence of cells in the table into one cell. The cells are merged in a rectangle shape where the start_column and start_row specify the top-left corner, and end_column and end_row specify the bottom-right corner.

Syntax

```
table.merge_cells(table_id, start_column, start_row, end_column, end_row) → void
```

Arguments

table_id (series table) A table object.

start_column (series int) The index of the column of the first cell to merge. Numbering starts at 0.

start_row (series int) The index of the row of the first cell to merge. Numbering starts at 0.

end_column (series int) The index of the column of the last cell to merge. Numbering starts at 0.

end_row (series int) The index of the row of the last cell to merge. Numbering starts at 0.

Example

```
//@version=6
indicator("table.merge_cells example")
SMA50  = ta.sma(close, 50)
SMA100 = ta.sma(close, 100)
SMA200 = ta.sma(close, 200)
if barstate.islast
    maTable = table.new(position.bottom_right, 3, 3, bgcolor = color.gray, border_width = 1, border_color = color.black)
    // Header
    table.cell(maTable, 0, 0, text = "SMA Table")
    table.merge_cells(maTable, 0, 0, 2, 0)
    // Cell Titles
    table.cell(maTable, 0, 1, text = "SMA 50")
    table.cell(maTable, 1, 1, text = "SMA 100")
    table.cell(maTable, 2, 1, text = "SMA 200")
    // Values
    table.cell(maTable, 0, 2, bgcolor = color.white, text = str.tostring(SMA50))
    table.cell(maTable, 1, 2, bgcolor = color.white, text = str.tostring(SMA100))
    table.cell(maTable, 2, 2, bgcolor = color.white, text = str.tostring(SMA200))
```

Remarks

This function will merge cells, even if their properties are not yet defined with [table.cell()](#table.cell).

The resulting merged cell inherits all of its values from the cell located at `start_column`:`start_row`, except width and height. The width and height of the resulting merged cell are based on the width/height of other cells in the neighboring columns/rows and cannot be set manually.

To modify the merged cell with any of the `table.cell_set_*` functions, target the cell at the `start_column`:`start_row` coordinates.

An attempt to merge a cell that has already been merged will result in an error.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md)  

References: [table.delete()](#table.delete), [table.new()](#table.new)  



---

## table.new()

The function creates a new table.

Syntax

```
table.new(position, columns, rows, bgcolor, frame_color, frame_width, border_color, border_width, force_overlay) → series table
```

Arguments

position (series string) Position of the table. Possible values are: [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right).

columns (series int) The number of columns in the table.

rows (series int) The number of rows in the table.

bgcolor (series color) The background color of the table. Optional. The default is no color.

frame_color (series color) The color of the outer frame of the table. Optional. The default is no color.

frame_width (series int) The width of the outer frame of the table. Optional. The default is 0.

border_color (series color) The color of the borders of the cells (excluding the outer frame). Optional. The default is no color.

border_width (series int) The width of the borders of the cells (excluding the outer frame). Optional. The default is 0.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the drawing will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("table.new example")
var testTable = table.new(position = position.top_right, columns = 2, rows = 1, bgcolor = color.yellow, border_width = 1)
if barstate.islast
    table.cell(table_id = testTable, column = 0, row = 0, text = "Open is " + str.tostring(open))
    table.cell(table_id = testTable, column = 1, row = 0, text = "Close is " + str.tostring(close), bgcolor=color.teal)
```

Returns

The ID of a table object that can be passed to other table.\*() functions.

Remarks

This function creates the table object itself, but the table will not be displayed until its cells are populated. To define a cell and change its contents or attributes, use [table.cell()](#table.cell) and other table.cell_\*() functions.

One [table.new()](#table.new) call can only display one table (the last one drawn), but the function itself will be recalculated on each bar it is used on. For performance reasons, it is wise to use [table.new()](#table.new) in conjunction with either the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword (so the table object is only created on the first bar) or in an [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast) block (so the table object is only created on the last bar).

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 5](../user manual/concepts/sessions.md) | [Strategies 6](../user manual/concepts/strategies.md) | [Strings 7](../user manual/concepts/strings.md) | [Time 8](built_in_variables.md#time) | [Timeframes 9](../user manual/concepts/timeframes.md) | [Memory limits exceeded 10](../user manual/errors_and_warnings/RE10139.md) | [Data structures 11](../user manual/faq/data_structures.md) | [Functions 12](../user manual/faq/functions.md) | [Other data and timeframes 13](../user manual/faq/other_data_and_timeframes.md) | [Strings and formatting 14](../user manual/faq/strings_and_formatting.md) | [Techniques 15](../user manual/faq/techniques.md) | [Times, dates, and sessions 16](../user manual/faq/times_dates_and_sessions.md) | [Arrays 17](../user manual/language/arrays.md) | [Conditional structures 18](../user manual/language/conditional_structures.md) | [Declaration statements 19](../user manual/language/declaration_statements.md) | [Enums 20](../user manual/language/enums.md) | [Loops 21](../user manual/language/loops.md) | [Maps 22](../user manual/language/maps.md) | [Matrices 23](../user manual/language/matrices.md) | [Operators 24](../user manual/language/operators.md) | [Type system 25](../user manual/language/type_system.md) | [To Pine Script® version 6 26](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 27](../user manual/release_notes/release_notes.md) | [Backgrounds 28](../user manual/visuals/backgrounds.md) | [Overview 29](../user manual/visuals/overview.md) | [Plots 30](../user manual/visuals/plots.md) | [Tables 31](../user manual/visuals/tables.md) | [Text and shapes 32](../user manual/visuals/text_and_shapes.md) | [Debugging 33](../user manual/writing_scripts/debugging.md) | [Limitations 34](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 35](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [table.cell()](#table.cell), [table.clear()](#table.clear), [table.delete()](#table.delete), [table.set_bgcolor()](#table.set_bgcolor), [table.set_border_color()](#table.set_border_color), [table.set_border_width()](#table.set_border_width), [table.set_frame_color()](#table.set_frame_color), [table.set_frame_width()](#table.set_frame_width), [table.set_position()](#table.set_position)  



---

## table.set_bgcolor()

The function sets the background color of a table.

Syntax

```
table.set_bgcolor(table_id, bgcolor) → void
```

Arguments

table_id (series table) A table object.

bgcolor (series color) The background color of the table. Optional. The default is no color.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.clear()](#table.clear), [table.delete()](#table.delete), [table.new()](#table.new), [table.set_border_color()](#table.set_border_color), [table.set_border_width()](#table.set_border_width), [table.set_frame_color()](#table.set_frame_color), [table.set_frame_width()](#table.set_frame_width), [table.set_position()](#table.set_position)  



---

## table.set_border_color()

The function sets the color of the borders (excluding the outer frame) of the table's cells.

Syntax

```
table.set_border_color(table_id, border_color) → void
```

Arguments

table_id (series table) A table object.

border_color (series color) The color of the borders. Optional. The default is no color.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.clear()](#table.clear), [table.delete()](#table.delete), [table.new()](#table.new), [table.set_frame_color()](#table.set_frame_color), [table.set_border_width()](#table.set_border_width), [table.set_bgcolor()](#table.set_bgcolor), [table.set_frame_width()](#table.set_frame_width), [table.set_position()](#table.set_position)  



---

## table.set_border_width()

The function sets the width of the borders (excluding the outer frame) of the table's cells.

Syntax

```
table.set_border_width(table_id, border_width) → void
```

Arguments

table_id (series table) A table object.

border_width (series int) The width of the borders. Optional. The default is 0.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.clear()](#table.clear), [table.delete()](#table.delete), [table.new()](#table.new), [table.set_frame_color()](#table.set_frame_color), [table.set_frame_width()](#table.set_frame_width), [table.set_bgcolor()](#table.set_bgcolor), [table.set_border_color()](#table.set_border_color), [table.set_position()](#table.set_position)  



---

## table.set_frame_color()

The function sets the color of the outer frame of a table.

Syntax

```
table.set_frame_color(table_id, frame_color) → void
```

Arguments

table_id (series table) A table object.

frame_color (series color) The color of the frame of the table. Optional. The default is no color.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.clear()](#table.clear), [table.delete()](#table.delete), [table.new()](#table.new), [table.set_border_color()](#table.set_border_color), [table.set_border_width()](#table.set_border_width), [table.set_bgcolor()](#table.set_bgcolor), [table.set_frame_width()](#table.set_frame_width), [table.set_position()](#table.set_position)  



---

## table.set_frame_width()

The function set the width of the outer frame of a table.

Syntax

```
table.set_frame_width(table_id, frame_width) → void
```

Arguments

table_id (series table) A table object.

frame_width (series int) The width of the outer frame of the table. Optional. The default is 0.

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.clear()](#table.clear), [table.delete()](#table.delete), [table.new()](#table.new), [table.set_frame_color()](#table.set_frame_color), [table.set_border_width()](#table.set_border_width), [table.set_bgcolor()](#table.set_bgcolor), [table.set_border_color()](#table.set_border_color), [table.set_position()](#table.set_position)  



---

## table.set_position()

The function sets the position of a table.

Syntax

```
table.set_position(table_id, position) → void
```

Arguments

table_id (series table) A table object.

position (series string) Position of the table. Possible values are: [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right).

### See also

Related terms: [table.all](#table.all), [table.cell](#table.cell), [table.cell_set_bgcolor](#table.cell_set_bgcolor), [table.cell_set_height](#table.cell_set_height), [table.cell_set_text](#table.cell_set_text), [table.cell_set_text_color](#table.cell_set_text_color), [table.cell_set_text_font_family](#table.cell_set_text_font_family), [table.cell_set_text_formatting](#table.cell_set_text_formatting)  

References: [table.clear()](#table.clear), [table.delete()](#table.delete), [table.new()](#table.new), [table.set_bgcolor()](#table.set_bgcolor), [table.set_border_color()](#table.set_border_color), [table.set_border_width()](#table.set_border_width), [table.set_frame_color()](#table.set_frame_color), [table.set_frame_width()](#table.set_frame_width)  



---
