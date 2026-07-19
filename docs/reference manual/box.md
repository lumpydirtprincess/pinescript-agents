# Box

## box()

Casts na to box.

Syntax

```
box(x) → series box
```

Arguments

x (series box) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to box.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 9](../user manual/concepts/strategies.md) | [Strategies 10](../user manual/concepts/strategies.md) | [Time 11](built_in_variables.md#time) | [Time 12](built_in_variables.md#time) | [Alerts 13](../user manual/faq/alerts.md) | [Alerts 14](../user manual/faq/alerts.md) | [Data structures 15](../user manual/faq/data_structures.md) | [Data structures 16](../user manual/faq/data_structures.md) | [Indicators 17](../user manual/faq/indicators.md) | [Indicators 18](../user manual/faq/indicators.md) | [Strings and formatting 19](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 20](../user manual/faq/strings_and_formatting.md) | [Techniques 21](../user manual/faq/techniques.md) | [Techniques 22](../user manual/faq/techniques.md) | [Declaration statements 23](../user manual/language/declaration_statements.md) | [Declaration statements 24](../user manual/language/declaration_statements.md) | [Loops 25](../user manual/language/loops.md) | [Loops 26](../user manual/language/loops.md) | [Maps 27](../user manual/language/maps.md) | [Maps 28](../user manual/language/maps.md) | [Matrices 29](../user manual/language/matrices.md) | [Matrices 30](../user manual/language/matrices.md) | [Methods 31](../user manual/language/methods.md) | [Methods 32](../user manual/language/methods.md) | [Objects 33](../user manual/language/objects.md) | [Objects 34](../user manual/language/objects.md) | [Type system 35](../user manual/language/type_system.md) | [Type system 36](../user manual/language/type_system.md) | [Variable declarations 37](../user manual/language/variable_declarations.md) | [Variable declarations 38](../user manual/language/variable_declarations.md) | [First steps 39](../user manual/primer/first_steps.md) | [First steps 40](../user manual/primer/first_steps.md) | [Release notes 41](../user manual/release_notes/release_notes.md) | [Release notes 42](../user manual/release_notes/release_notes.md) | [Fills 43](../user manual/visuals/fills.md) | [Fills 44](../user manual/visuals/fills.md) | [Lines and boxes 45](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 46](../user manual/visuals/lines_and_boxes.md) | [Overview 47](../user manual/visuals/overview.md) | [Overview 48](../user manual/visuals/overview.md) | [Plots 49](../user manual/visuals/plots.md) | [Plots 50](../user manual/visuals/plots.md) | [Text and shapes 51](../user manual/visuals/text_and_shapes.md) | [Text and shapes 52](../user manual/visuals/text_and_shapes.md) | [Debugging 53](../user manual/writing_scripts/debugging.md) | [Debugging 54](../user manual/writing_scripts/debugging.md) | [Limitations 55](../user manual/writing_scripts/limitations.md) | [Limitations 56](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 57](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 58](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 59](../user manual/writing_scripts/publishing.md) | [Publishing scripts 60](../user manual/writing_scripts/publishing.md)  

References: [float()](types.md#float), [int()](types.md#int), [bool()](types.md#bool), [color()](color.md#color), [string()](types.md#string), [line()](line.md#line), [label()](types.md#label)  



---

## box

Keyword used to explicitly declare the "box" type of a variable or a parameter. Box objects (or IDs) can be created with the [box.new()](#box.new) function.

Example

```
//@version=6
indicator("box")
// Empty `box1` box ID.
var box box1 = na
// `box` type is unnecessary because `box.new()` returns a "box" type.
var box2 = box.new(na, na, na, na)
box3 = box.new(time, open, time + 60 * 60 * 24, close, xloc=xloc.bar_time)
```

Remarks

Box objects are always of "series" form.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 9](../user manual/concepts/strategies.md) | [Strategies 10](../user manual/concepts/strategies.md) | [Time 11](built_in_variables.md#time) | [Time 12](built_in_variables.md#time) | [Alerts 13](../user manual/faq/alerts.md) | [Alerts 14](../user manual/faq/alerts.md) | [Data structures 15](../user manual/faq/data_structures.md) | [Data structures 16](../user manual/faq/data_structures.md) | [Indicators 17](../user manual/faq/indicators.md) | [Indicators 18](../user manual/faq/indicators.md) | [Strings and formatting 19](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 20](../user manual/faq/strings_and_formatting.md) | [Techniques 21](../user manual/faq/techniques.md) | [Techniques 22](../user manual/faq/techniques.md) | [Declaration statements 23](../user manual/language/declaration_statements.md) | [Declaration statements 24](../user manual/language/declaration_statements.md) | [Loops 25](../user manual/language/loops.md) | [Loops 26](../user manual/language/loops.md) | [Maps 27](../user manual/language/maps.md) | [Maps 28](../user manual/language/maps.md) | [Matrices 29](../user manual/language/matrices.md) | [Matrices 30](../user manual/language/matrices.md) | [Methods 31](../user manual/language/methods.md) | [Methods 32](../user manual/language/methods.md) | [Objects 33](../user manual/language/objects.md) | [Objects 34](../user manual/language/objects.md) | [Type system 35](../user manual/language/type_system.md) | [Type system 36](../user manual/language/type_system.md) | [Variable declarations 37](../user manual/language/variable_declarations.md) | [Variable declarations 38](../user manual/language/variable_declarations.md) | [First steps 39](../user manual/primer/first_steps.md) | [First steps 40](../user manual/primer/first_steps.md) | [Release notes 41](../user manual/release_notes/release_notes.md) | [Release notes 42](../user manual/release_notes/release_notes.md) | [Fills 43](../user manual/visuals/fills.md) | [Fills 44](../user manual/visuals/fills.md) | [Lines and boxes 45](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 46](../user manual/visuals/lines_and_boxes.md) | [Overview 47](../user manual/visuals/overview.md) | [Overview 48](../user manual/visuals/overview.md) | [Plots 49](../user manual/visuals/plots.md) | [Plots 50](../user manual/visuals/plots.md) | [Text and shapes 51](../user manual/visuals/text_and_shapes.md) | [Text and shapes 52](../user manual/visuals/text_and_shapes.md) | [Debugging 53](../user manual/writing_scripts/debugging.md) | [Debugging 54](../user manual/writing_scripts/debugging.md) | [Limitations 55](../user manual/writing_scripts/limitations.md) | [Limitations 56](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 57](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 58](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 59](../user manual/writing_scripts/publishing.md) | [Publishing scripts 60](../user manual/writing_scripts/publishing.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), [box.new()](#box.new)  



---

## box.all

Returns an array filled with all the current boxes drawn by the script.

Type

array<box>

Example

```
//@version=6
indicator("box.all")
//delete all boxes
box.new(time, open, time + 60 * 60 * 24, close, xloc=xloc.bar_time, border_style=line.style_dashed)
a_allBoxes = box.all
if array.size(a_allBoxes) > 0
    for i = 0 to array.size(a_allBoxes) - 1
        box.delete(array.get(a_allBoxes, i))
```

Remarks

The array is read-only. Index zero of the array is the ID of the oldest object on the chart.

### See also

Related terms: [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new), [box.set_bgcolor](#box.set_bgcolor)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [line.all](https://www.tradingview.com/pine-script-reference/v6/#var_line.all), [label.all](https://www.tradingview.com/pine-script-reference/v6/#var_label.all), [table.all](https://www.tradingview.com/pine-script-reference/v6/#var_table.all)  



---

## box.copy()

Clones the box object.

Syntax

```
box.copy(id) → series box
```

Arguments

id (series box) Box object.

Example

```
//@version=6
indicator('Last 50 bars price ranges', overlay = true)
LOOKBACK = 50
highest = ta.highest(LOOKBACK)
lowest = ta.lowest(LOOKBACK)
if barstate.islastconfirmedhistory
    var BoxLast = box.new(bar_index[LOOKBACK], highest, bar_index, lowest, bgcolor = color.new(color.green, 80))
    var BoxPrev = box.copy(BoxLast)
    box.set_lefttop(BoxPrev, bar_index[LOOKBACK * 2], highest[50])
    box.set_rightbottom(BoxPrev, bar_index[LOOKBACK], lowest[50])
    box.set_bgcolor(BoxPrev, color.new(color.red, 80))
```

### See also

Related terms: [box.all](#box.all), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new), [box.set_bgcolor](#box.set_bgcolor)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.delete()](#box.delete)  



---

## box.delete()

Deletes the specified box object. If it has already been deleted, does nothing.

Syntax

```
box.delete(id) → void
```

Arguments

id (series box) A box object to delete.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new), [box.set_bgcolor](#box.set_bgcolor)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 3](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [box.new()](#box.new)  



---

## box.get_bottom()

Returns the price value of the bottom border of the box.

Syntax

```
box.get_bottom(id) → series float
```

Arguments

id (series box) A box object.

Returns

The price value.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new), [box.set_bgcolor](#box.set_bgcolor)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.set_bottom()](#box.set_bottom)  



---

## box.get_left()

Returns the bar index or the UNIX time (depending on the last value used for 'xloc') of the left border of the box.

Syntax

```
box.get_left(id) → series int
```

Arguments

id (series box) A box object.

Returns

A bar index or a UNIX timestamp (in milliseconds).

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new), [box.set_bgcolor](#box.set_bgcolor)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.set_left()](#box.set_left)  



---

## box.get_right()

Returns the bar index or the UNIX time (depending on the last value used for 'xloc') of the right border of the box.

Syntax

```
box.get_right(id) → series int
```

Arguments

id (series box) A box object.

Returns

A bar index or a UNIX timestamp (in milliseconds).

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_top](#box.get_top), [box.new](#box.new), [box.set_bgcolor](#box.set_bgcolor)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.set_right()](#box.set_right)  



---

## box.get_top()

Returns the price value of the top border of the box.

Syntax

```
box.get_top(id) → series float
```

Arguments

id (series box) A box object.

Returns

The price value.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.new](#box.new), [box.set_bgcolor](#box.set_bgcolor)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.set_top()](#box.set_top)  



---

## box.new()

2 overloads

Creates a new box object.

Syntax & Overloads

[```\\
box.new(top_left, bottom_right, border_color, border_width, border_style, extend, xloc, bgcolor, text, text_size, text_color, text_halign, text_valign, text_wrap, text_font_family, force_overlay, text_formatting) → series box\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new-0) [```\\
box.new(left, top, right, bottom, border_color, border_width, border_style, extend, xloc, bgcolor, text, text_size, text_color, text_halign, text_valign, text_wrap, text_font_family, force_overlay, text_formatting) → series box\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_box.new-1)

Arguments

top_left (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object that specifies the top-left corner location of the box.

bottom_right (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object that specifies the bottom-right corner location of the box.

border_color (series color) Color of the four borders. Optional. The default is [color.blue](https://www.tradingview.com/pine-script-reference/v6/#const_color.blue).

border_width (series int) Width of the four borders, in pixels. Optional. The default is 1 pixel.

border_style (series string) Style of the four borders. Possible values: [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed). Optional. The default value is [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid).

extend (series string) When [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none) is used, the horizontal borders start at the left border and end at the right border. With [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left) or [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right), the horizontal borders are extended indefinitely to the left or right of the box, respectively. With [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both), the horizontal borders are extended on both sides. Optional. The default value is [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none).

xloc (series string) Determines whether the arguments to 'left' and 'right' are a bar index or a time value. If xloc = [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index), the arguments must be a bar index. If xloc = [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time), the arguments must be a UNIX time. Possible values: [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) and [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time). Optional. The default is [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index).

bgcolor (series color) Background color of the box. Optional. The default is [color.blue](https://www.tradingview.com/pine-script-reference/v6/#const_color.blue).

text (series string) The text to be displayed inside the box. Optional. The default is empty string.

text_size (series int/string) Optional. Size of the box's text. The size can be any positive integer, or one of the `size.*` built-in constant strings. The constant strings and their equivalent integer values are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto) (0), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny) (8), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small) (10), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal) (14), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large) (20), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge) (36). The default value is [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto) or 0.

text_color (series color) The color of the text. Optional. The default is [color.black](https://www.tradingview.com/pine-script-reference/v6/#const_color.black).

text_halign (series string) The horizontal alignment of the box's text. Optional. The default value is [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center). Possible values: [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right).

text_valign (series string) The vertical alignment of the box's text. Optional. The default value is [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center). Possible values: [text.align_top](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_top), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_bottom](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_bottom).

text_wrap (series string) Optional. Whether to wrap text. Wrapped text starts a new line when it reaches the side of the box. Wrapped text lower than the bottom of the box is not displayed. Unwrapped text stays on a single line and _is displayed_ past the width of the box if it is too long. If the `text_size` is 0 or [text.wrap_auto](https://www.tradingview.com/pine-script-reference/v6/#const_text.wrap_auto), this setting has no effect. The default value is [text.wrap_none](https://www.tradingview.com/pine-script-reference/v6/#const_text.wrap_none). Possible values: [text.wrap_none](https://www.tradingview.com/pine-script-reference/v6/#const_text.wrap_none), [text.wrap_auto](https://www.tradingview.com/pine-script-reference/v6/#const_text.wrap_auto).

text_font_family (series string) The font family of the text. Optional. The default value is [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default). Possible values: [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace).

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the drawing will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

text_formatting (series text_format) The formatting of the displayed text. Formatting options support addition. For example, `text.format_bold + text.format_italic` will make the text both bold and italicized. Possible values: [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none), [text.format_bold](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_bold), [text.format_italic](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_italic). Optional. The default is [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none).

Example

```
//@version=6
indicator("box.new")
var b = box.new(time, open, time + 60 * 60 * 24, close, xloc=xloc.bar_time, border_style=line.style_dashed)
box.set_lefttop(b, time, 100)
box.set_rightbottom(b, time + 60 * 60 * 24, 500)
box.set_bgcolor(b, color.green)
```

Returns

The ID of a box object which may be used in box.set_\*() and box.get_\*() functions.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.set_bgcolor](#box.set_bgcolor)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Time 3](built_in_variables.md#time) | [Strings and formatting 4](../user manual/faq/strings_and_formatting.md) | [Loops 5](../user manual/language/loops.md) | [Type system 6](../user manual/language/type_system.md) | [Release notes 7](../user manual/release_notes/release_notes.md) | [Fills 8](../user manual/visuals/fills.md) | [Lines and boxes 9](../user manual/visuals/lines_and_boxes.md) | [Overview 10](../user manual/visuals/overview.md) | [Text and shapes 11](../user manual/visuals/text_and_shapes.md) | [Limitations 12](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 13](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [box.delete()](#box.delete), [box.get_left()](#box.get_left), [box.get_top()](#box.get_top), [box.get_right()](#box.get_right), [box.get_bottom()](#box.get_bottom), [box.set_top_left_point()](#box.set_top_left_point), [box.set_left()](#box.set_left), [box.set_top()](#box.set_top), [box.set_bottom_right_point()](#box.set_bottom_right_point), [box.set_right()](#box.set_right), [box.set_bottom()](#box.set_bottom), [box.set_border_color()](#box.set_border_color), [box.set_bgcolor()](#box.set_bgcolor), [box.set_border_width()](#box.set_border_width), [box.set_border_style()](#box.set_border_style), [box.set_extend()](#box.set_extend), [box.set_text()](#box.set_text), [box.set_text_formatting()](#box.set_text_formatting), [box.set_xloc()](#box.set_xloc)  



---

## box.set_bgcolor()

Sets the background color of the box.

Syntax

```
box.set_bgcolor(id, color) → void
```

Arguments

id (series box) A box object.

color (series color) New background color.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new)  



---

## box.set_border_color()

Sets the border color of the box.

Syntax

```
box.set_border_color(id, color) → void
```

Arguments

id (series box) A box object.

color (series color) New border color.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new)  



---

## box.set_border_style()

Sets the border style of the box.

Syntax

```
box.set_border_style(id, style) → void
```

Arguments

id (series box) A box object.

style (series string) New border style.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed)  



---

## box.set_border_width()

Sets the border width of the box.

Syntax

```
box.set_border_width(id, width) → void
```

Arguments

id (series box) A box object.

width (series int) Width of the four borders, in pixels.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new)  



---

## box.set_bottom()

Sets the bottom coordinate of the box.

Syntax

```
box.set_bottom(id, bottom) → void
```

Arguments

id (series box) A box object.

bottom (series int/float) Price value of the bottom border.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.get_bottom()](#box.get_bottom)  



---

## box.set_bottom_right_point()

Sets the bottom-right corner location of the `id` box to `point`.

Syntax

```
box.set_bottom_right_point(id, point) → void
```

Arguments

id (series box) A [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) object.

point (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  



---

## box.set_extend()

Sets extending type of the border of this box object. When [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none) is used, the horizontal borders start at the left border and end at the right border. With [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left) or [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right), the horizontal borders are extended indefinitely to the left or right of the box, respectively. With [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both), the horizontal borders are extended on both sides.

Syntax

```
box.set_extend(id, extend) → void
```

Arguments

id (series box) A box object.

extend (series string) New extending type.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none), [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right), [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left), [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both)  



---

## box.set_left()

Sets the left coordinate of the box.

Syntax

```
box.set_left(id, left) → void
```

Arguments

id (series box) A box object.

left (series int) Bar index or bar time of the left border. Note that objects positioned using [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) cannot be drawn further than 500 bars into the future.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.get_left()](#box.get_left)  



---

## box.set_lefttop()

Sets the left and top coordinates of the box.

Syntax

```
box.set_lefttop(id, left, top) → void
```

Arguments

id (series box) A box object.

left (series int) Bar index or bar time of the left border.

top (series int/float) Price value of the top border.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 4](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [box.new()](#box.new), [box.get_left()](#box.get_left), [box.get_top()](#box.get_top)  



---

## box.set_right()

Sets the right coordinate of the box.

Syntax

```
box.set_right(id, right) → void
```

Arguments

id (series box) A box object.

right (series int) Bar index or bar time of the right border. Note that objects positioned using [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) cannot be drawn further than 500 bars into the future.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.get_right()](#box.get_right)  



---

## box.set_rightbottom()

Sets the right and bottom coordinates of the box.

Syntax

```
box.set_rightbottom(id, right, bottom) → void
```

Arguments

id (series box) A box object.

right (series int) Bar index or bar time of the right border.

bottom (series int/float) Price value of the bottom border.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 4](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [box.new()](#box.new), [box.get_right()](#box.get_right), [box.get_bottom()](#box.get_bottom)  



---

## box.set_text()

The function sets the text in the box.

Syntax

```
box.set_text(id, text) → void
```

Arguments

id (series box) A box object.

text (series string) The text to be displayed inside the box.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.set_text_color()](#box.set_text_color), [box.set_text_size()](#box.set_text_size), [box.set_text_valign()](#box.set_text_valign), [box.set_text_halign()](#box.set_text_halign), [box.set_text_formatting()](#box.set_text_formatting)  



---

## box.set_text_color()

The function sets the color of the text inside the box.

Syntax

```
box.set_text_color(id, text_color) → void
```

Arguments

id (series box) A box object.

text_color (series color) The color of the text.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.set_text()](#box.set_text), [box.set_text_size()](#box.set_text_size), [box.set_text_valign()](#box.set_text_valign), [box.set_text_halign()](#box.set_text_halign)  



---

## box.set_text_font_family()

The function sets the font family of the text inside the box.

Syntax

```
box.set_text_font_family(id, text_font_family) → void
```

Arguments

id (series box) A box object.

text_font_family (series string) The font family of the text. Possible values: [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace).

Example

```
//@version=6
indicator("Example of setting the box font")
if barstate.islastconfirmedhistory
    b = box.new(bar_index, open-ta.tr, bar_index-50, open-ta.tr*5, text="monospace")
    box.set_text_font_family(b, font.family_monospace)
```

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace)  



---

## box.set_text_formatting()

Sets the formatting attributes the drawing applies to displayed text.

Syntax

```
box.set_text_formatting(id, text_formatting) → void
```

Arguments

id (series box) A box object.

text_formatting (series text_format) The formatting of the displayed text. Formatting options support addition. For example, `text.format_bold + text.format_italic` will make the text both bold and italicized. Possible values: [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none), [text.format_bold](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_bold), [text.format_italic](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_italic). Optional. The default is [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none).

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.set_text_color()](#box.set_text_color), [box.set_text_size()](#box.set_text_size), [box.set_text_valign()](#box.set_text_valign), [box.set_text_halign()](#box.set_text_halign), [box.set_text()](#box.set_text)  



---

## box.set_text_halign()

The function sets the horizontal alignment of the box's text.

Syntax

```
box.set_text_halign(id, text_halign) → void
```

Arguments

id (series box) A box object.

text_halign (series string) The horizontal alignment of a box's text. Possible values: [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right).

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [box.set_text()](#box.set_text), [box.set_text_size()](#box.set_text_size), [box.set_text_valign()](#box.set_text_valign), [box.set_text_color()](#box.set_text_color)  



---

## box.set_text_size()

The function sets the size of the box's text.

Syntax

```
box.set_text_size(id, text_size) → void
```

Arguments

id (series box) A box object.

text_size (series int/string) Size of the box's text. The size can be any positive integer, or one of the `size.*` built-in constant strings. The constant strings and their equivalent integer values are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto) (0), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny) (8), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small) (10), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal) (14), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large) (20), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge) (36).

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.set_text()](#box.set_text), [box.set_text_color()](#box.set_text_color), [box.set_text_valign()](#box.set_text_valign), [box.set_text_halign()](#box.set_text_halign)  



---

## box.set_text_valign()

The function sets the vertical alignment of a box's text.

Syntax

```
box.set_text_valign(id, text_valign) → void
```

Arguments

id (series box) A box object.

text_valign (series string) The vertical alignment of the box's text. Possible values: [text.align_top](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_top), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_bottom](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_bottom).

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.set_text()](#box.set_text), [box.set_text_size()](#box.set_text_size), [box.set_text_color()](#box.set_text_color), [box.set_text_halign()](#box.set_text_halign)  



---

## box.set_text_wrap()

The function sets the mode of wrapping of the text inside the box.

Syntax

```
box.set_text_wrap(id, text_wrap) → void
```

Arguments

id (series box) A box object.

text_wrap (series string) Whether to wrap text. Wrapped text starts a new line when it reaches the side of the box. Wrapped text lower than the bottom of the box is not displayed. Unwrapped text stays on a single line and _is displayed_ past the width of the box if it is too long. If the `text_size` is 0 or [text.wrap_auto](https://www.tradingview.com/pine-script-reference/v6/#const_text.wrap_auto), this setting has no effect. Possible values: [text.wrap_none](https://www.tradingview.com/pine-script-reference/v6/#const_text.wrap_none), [text.wrap_auto](https://www.tradingview.com/pine-script-reference/v6/#const_text.wrap_auto).

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.set_text()](#box.set_text), [box.set_text_size()](#box.set_text_size), [box.set_text_valign()](#box.set_text_valign), [box.set_text_halign()](#box.set_text_halign), [box.set_text_color()](#box.set_text_color)  



---

## box.set_top()

Sets the top coordinate of the box.

Syntax

```
box.set_top(id, top) → void
```

Arguments

id (series box) A box object.

top (series int/float) Price value of the top border.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [box.get_top()](#box.get_top)  



---

## box.set_top_left_point()

Sets the top-left corner location of the `id` box to `point`.

Syntax

```
box.set_top_left_point(id, point) → void
```

Arguments

id (series box) A [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) object.

point (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object.

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  



---

## box.set_xloc()

Sets the left and right borders of a [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) and updates its `xloc` property.

Syntax

```
box.set_xloc(id, left, right, xloc) → void
```

Arguments

id (series box) The ID of the box object to update.

left (series int) The bar index or timestamp for the left border of the box.

right (series int) The bar index or timestamp for the right border of the box.

xloc (series string) Determines whether the box treats the `left` and `right` arguments as bar indices or timestamps. Possible values: [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) and [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time). If the value is [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index), the arguments represent bar indices. If [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time), the arguments represent [UNIX timestamps](https://www.tradingview.com/pine-script-docs/concepts/time/#unix-timestamps).

### See also

Related terms: [box.all](#box.all), [box.copy](#box.copy), [box.delete](#box.delete), [box.get_bottom](#box.get_bottom), [box.get_left](#box.get_left), [box.get_right](#box.get_right), [box.get_top](#box.get_top), [box.new](#box.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md)  

References: [box.new()](#box.new), [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index), [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time)  



---
