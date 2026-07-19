# Polyline

## polyline

Keyword to explicitly declare the type of a variable or parameter as `polyline`. Scripts can produce `polyline` instances using the [polyline.new()](#polyline.new) function.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Indicators 4](../user manual/faq/indicators.md) | [Visuals 5](../user manual/faq/visuals.md) | [Declaration statements 6](../user manual/language/declaration_statements.md) | [Enums 7](../user manual/language/enums.md) | [Maps 8](../user manual/language/maps.md) | [Matrices 9](../user manual/language/matrices.md) | [Methods 10](../user manual/language/methods.md) | [Objects 11](../user manual/language/objects.md) | [Type system 12](../user manual/language/type_system.md) | [Variable declarations 13](../user manual/language/variable_declarations.md) | [Fills 14](../user manual/visuals/fills.md) | [Lines and boxes 15](../user manual/visuals/lines_and_boxes.md) | [Overview 16](../user manual/visuals/overview.md) | [Limitations 17](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 18](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point)  



---

## polyline.all

Returns an array containing all current [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) instances drawn by the script.

Type

array<polyline>

Remarks

The array is read-only. Index zero of the array references the ID of the oldest polyline object on the chart.

### See also

Related terms: [polyline.delete](#polyline.delete), [polyline.new](#polyline.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md) | [Overview 4](../user manual/visuals/overview.md)  



---

## polyline.delete()

Deletes the specified [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) object. It has no effect if the `id` doesn't exist.

Syntax

```
polyline.delete(id) → void
```

Arguments

id (series polyline) The polyline ID to delete.

### See also

Related terms: [polyline.all](#polyline.all), [polyline.new](#polyline.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 3](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## polyline.new()

Creates a new [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) instance and displays it on the chart, sequentially connecting all of the points in the `points` array with line segments. The segments in the drawing can be straight or curved depending on the `curved` parameter.

Syntax

```
polyline.new(points, curved, closed, xloc, line_color, fill_color, line_style, line_width, force_overlay) → series polyline
```

Arguments

points (array<chart.point>) An array of [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) objects for the drawing to sequentially connect.

curved (series bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the drawing will connect all points from the `points` array using curved line segments. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

closed (series bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the drawing will also connect the first point to the last point from the `points` array, resulting in a closed polyline. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

xloc (series string) Determines the field of the [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) objects in the `points` array that the polyline will use for its x-coordinates. If [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index), the polyline will use the `index` field from each point. If [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time), it will use the `time` field. Optional. The default is [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index).

line_color (series color) The color of the line segments. Optional. The default is [color.blue](https://www.tradingview.com/pine-script-reference/v6/#const_color.blue).

fill_color (series color) The fill color of the polyline. Optional. The default is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

line_style (series string) The style of the polyline. Possible values: [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid), [line.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dotted), [line.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_dashed), [line.style_arrow_left](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_left), [line.style_arrow_right](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_right), [line.style_arrow_both](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_arrow_both). Optional. The default is [line.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_line.style_solid).

line_width (series int) The width of the line segments, expressed in pixels. Optional. The default is 1.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the drawing will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("Polylines example", overlay = true)

//@variable If `true`, connects all points in the polyline with curved line segments.
bool curvedInput = input.bool(false, "Curve Polyline")
//@variable If `true`, connects the first point in the polyline to the last point.
bool closedInput = input.bool(true, "Close Polyline")
//@variable The color of the space filled by the polyline.
color fillcolor = input.color(color.new(color.blue, 90), "Fill Color")

// Time and price inputs for the polyline's points.
p1x = input.time(0,  "p1", confirm = true, inline = "p1")
p1y = input.price(0, "  ", confirm = true, inline = "p1")
p2x = input.time(0,  "p2", confirm = true, inline = "p2")
p2y = input.price(0, "  ", confirm = true, inline = "p2")
p3x = input.time(0,  "p3", confirm = true, inline = "p3")
p3y = input.price(0, "  ", confirm = true, inline = "p3")
p4x = input.time(0,  "p4", confirm = true, inline = "p4")
p4y = input.price(0, "  ", confirm = true, inline = "p4")
p5x = input.time(0,  "p5", confirm = true, inline = "p5")
p5y = input.price(0, "  ", confirm = true, inline = "p5")

if barstate.islastconfirmedhistory
    //@variable An array of `chart.point` objects for the new polyline.
    var points = array.new<chart.point>()
    // Push new `chart.point` instances into the `points` array.
    points.push(chart.point.from_time(p1x, p1y))
    points.push(chart.point.from_time(p2x, p2y))
    points.push(chart.point.from_time(p3x, p3y))
    points.push(chart.point.from_time(p4x, p4y))
    points.push(chart.point.from_time(p5x, p5y))
    // Add labels for each `chart.point` in `points`.
    l1p1 = label.new(points.get(0), text = "p1", xloc = xloc.bar_time, color = na)
    l1p2 = label.new(points.get(1), text = "p2", xloc = xloc.bar_time, color = na)
    l2p1 = label.new(points.get(2), text = "p3", xloc = xloc.bar_time, color = na)
    l2p2 = label.new(points.get(3), text = "p4", xloc = xloc.bar_time, color = na)
    // Create a new polyline that connects each `chart.point` in the `points` array, starting from the first.
    polyline.new(points, curved = curvedInput, closed = closedInput, fill_color = fillcolor, xloc = xloc.bar_time)
```

Returns

The ID of a new polyline object that a script can use in other `polyline.*()` functions.

### See also

Related terms: [polyline.all](#polyline.all), [polyline.delete](#polyline.delete)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Visuals 3](../user manual/faq/visuals.md) | [Type system 4](../user manual/language/type_system.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Fills 6](../user manual/visuals/fills.md) | [Lines and boxes 7](../user manual/visuals/lines_and_boxes.md) | [Overview 8](../user manual/visuals/overview.md) | [Profiling and optimization 9](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [chart.point.new()](chart.md#chart.point.new)  



---
