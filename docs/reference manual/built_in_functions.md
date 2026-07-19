# Built In Functions

## alert()

Creates an alert trigger for an indicator or strategy, with a specified frequency, when called on the latest realtime bar. To activate alerts for a script containing calls to this function, open the "Create Alert" dialog box, then select the script name and "Any alert() function call" in the "Condition" section.

Syntax

```
alert(message, freq) → void
```

Arguments

message (series string) The message to send when the alert occurs.

freq (input string) Optional. Determines the allowed frequency of the alert trigger. Possible values are: [[alert.freq_all]](allows an alert on any realtime update), [[[alert.freq_once_per_bar]](allows an alert only on the first execution for each realtime bar), or [[alert.freq_once_per_bar_close]](allows an alert only when a realtime bar closes). The default is [[alert.freq_once_per_bar]].

Example

```
//@version=6
indicator("`alert()` example", "", true)
ma = ta.sma(close, 14)
xUp = ta.crossover(close, ma)
if xUp
    // Trigger the alert the first time a cross occurs during the real-time bar.
    alert("Price (" + str.tostring(close) + ") crossed over MA (" + str.tostring(ma) + ").", alert.freq_once_per_bar)
plot(ma)
plotchar(xUp, "xUp", "▲", location.top, size = size.tiny)
```

Remarks

The `alert()` function does not display information on the chart.

In contrast to [[alertcondition]], calls to this function do not count toward a script's plot count. Additionally, `alert()` calls are allowed in local scopes, including the scopes of exported library functions.

See [this article](https://www.tradingview.com/chart/?solution=43000597494) in our Help Center to learn more about activating alerts from `alert()` calls.

### See also

Related terms: [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill), [fixnan](#fixnan)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Strategies 5](../user manual/concepts/strategies.md) | [Strings 6](../user manual/concepts/strings.md) | [Alerts 7](../user manual/faq/alerts.md) | [Strategies 8](../user manual/faq/strategies.md) | [Techniques 9](../user manual/faq/techniques.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 11](../user manual/language/built_ins.md) | [Declaration statements 12](../user manual/language/declaration_statements.md) | [Execution model 13](../user manual/language/execution_model.md) | [Script structure 14](../user manual/language/script_structure.md) | [Type system 15](../user manual/language/type_system.md) | [Next steps 16](../user manual/primer/next_steps.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Overview 18](../user manual/visuals/overview.md) | [Plots 19](../user manual/visuals/plots.md) | [Limitations 20](../user manual/writing_scripts/limitations.md) | [Publishing scripts 21](../user manual/writing_scripts/publishing.md)  



---

## alertcondition()

Creates alert condition, that is available in Create Alert dialog. Please note, that [[alertcondition]]does NOT create an alert, it just gives you more options in Create Alert dialog. Also,[[alertcondition]] effect is invisible on chart.

Syntax

```
alertcondition(condition, title, message) → void
```

Arguments

condition (series bool) Series of boolean values that is used for alert. True values mean alert fire, false - no alert. Required argument.

title (const string) Title of the alert condition. Optional argument.

message (const string) Message to display when alert fires. Optional argument.

Example

```
//@version=6
indicator("alertcondition", overlay=true)
alertcondition(close >= open, title='Alert on Green Bar', message='Green Bar!')
```

Remarks

Please note that an alertcondition call generates an additional plot. All such calls are taken into account when we calculate the number of the output series per script.

### See also

Related terms: [alert](#alert), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill), [fixnan](#fixnan)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Alerts 4](../user manual/faq/alerts.md) | [Indicators 5](../user manual/faq/indicators.md) | [Built-ins 6](../user manual/language/built_ins.md) | [Conditional structures 7](../user manual/language/conditional_structures.md) | [Declaration statements 8](../user manual/language/declaration_statements.md) | [User-defined functions 9](../user manual/language/user_defined_functions.md) | [Release notes 10](../user manual/release_notes/release_notes.md) | [Overview 11](../user manual/visuals/overview.md) | [Plots 12](../user manual/visuals/plots.md) | [Limitations 13](../user manual/writing_scripts/limitations.md)  

References: [alert()](#alert)  



---

## barcolor()

Set color of bars.

Syntax

```
barcolor(color, offset, editable, show_last, title, display) → void
```

Arguments

color (series color) Color of bars. You can use constants like 'red' or '#ff001a' as well as complex expressions like 'close >= open ? color.green : color.red'. Required argument.

offset (simple int) Shifts the color series to the left or to the right on the given number of bars. Default is 0.

editable (input bool) If true then barcolor style will be editable in Format dialog. Default is true.

show_last (input int) Optional. The number of bars, counting backwards from the most recent bar, on which the function can draw.

title (const string) Title of the barcolor. Optional argument.

display (input plot_simple_display) Controls where the barcolor is displayed. Possible values are: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

Example

```
//@version=6
indicator("barcolor example", overlay=true)
barcolor(close < open ? color.black : color.white)
```

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill), [fixnan](#fixnan)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [Indicators 3](../user manual/faq/indicators.md) | [Strategies 4](../user manual/faq/strategies.md) | [Arrays 5](../user manual/language/arrays.md) | [Conditional structures 6](../user manual/language/conditional_structures.md) | [Execution model 7](../user manual/language/execution_model.md) | [Loops 8](../user manual/language/loops.md) | [Script structure 9](../user manual/language/script_structure.md) | [Type system 10](../user manual/language/type_system.md) | [User-defined functions 11](../user manual/language/user_defined_functions.md) | [Variable declarations 12](../user manual/language/variable_declarations.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Bar coloring 14](../user manual/visuals/bar_coloring.md) | [Colors 15](../user manual/visuals/colors.md) | [Overview 16](../user manual/visuals/overview.md) | [Debugging 17](../user manual/writing_scripts/debugging.md) | [Limitations 18](../user manual/writing_scripts/limitations.md)  

References: [bgcolor()](#bgcolor), [plot()](#plot), [fill()](#fill)  



---

## bgcolor()

Fill background of bars with specified color.

Syntax

```
bgcolor(color, offset, editable, show_last, title, display, force_overlay) → void
```

Arguments

color (series color) Color of the filled background. You can use constants like 'red' or '#ff001a' as well as complex expressions like 'close >= open ? color.green : color.red'. Required argument.

offset (simple int) Shifts the color series to the left or to the right on the given number of bars. Default is 0.

editable (input bool) If true then bgcolor style will be editable in Format dialog. Default is true.

show_last (input int) Optional. The number of bars, counting backwards from the most recent bar, on which the function can draw.

title (const string) Title of the bgcolor. Optional argument.

display (input plot_simple_display) Controls where the bgcolor is displayed. Possible values are: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the plotted results will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("bgcolor example", overlay=true)
bgcolor(close < open ? color.new(color.red,70) : color.new(color.green, 70))
```

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill), [fixnan](#fixnan)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 6](../user manual/concepts/repainting.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Strategies 8](../user manual/concepts/strategies.md) | [Strings 9](../user manual/concepts/strings.md) | [Time 10](built_in_variables.md#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [Alerts 12](../user manual/faq/alerts.md) | [Data structures 13](../user manual/faq/data_structures.md) | [Functions 14](../user manual/faq/functions.md) | [FAQ 15](../user manual/faq/general.md) | [Strategies 16](../user manual/faq/strategies.md) | [Strings and formatting 17](../user manual/faq/strings_and_formatting.md) | [Techniques 18](../user manual/faq/techniques.md) | [Times, dates, and sessions 19](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 20](../user manual/faq/variables_and_operators.md) | [Visuals 21](../user manual/faq/visuals.md) | [Arrays 22](../user manual/language/arrays.md) | [Built-ins 23](../user manual/language/built_ins.md) | [Conditional structures 24](../user manual/language/conditional_structures.md) | [Declaration statements 25](../user manual/language/declaration_statements.md) | [Execution model 26](../user manual/language/execution_model.md) | [Loops 27](../user manual/language/loops.md) | [Maps 28](../user manual/language/maps.md) | [Matrices 29](../user manual/language/matrices.md) | [Methods 30](../user manual/language/methods.md) | [Operators 31](../user manual/language/operators.md) | [Script structure 32](../user manual/language/script_structure.md) | [Type system 33](../user manual/language/type_system.md) | [User-defined functions 34](../user manual/language/user_defined_functions.md) | [Variable declarations 35](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 36](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 5 37](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 38](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 39](../user manual/release_notes/release_notes.md) | [Backgrounds 40](../user manual/visuals/backgrounds.md) | [Colors 41](../user manual/visuals/colors.md) | [Fills 42](../user manual/visuals/fills.md) | [Lines and boxes 43](../user manual/visuals/lines_and_boxes.md) | [Overview 44](../user manual/visuals/overview.md) | [Plots 45](../user manual/visuals/plots.md) | [Tables 46](../user manual/visuals/tables.md) | [Text and shapes 47](../user manual/visuals/text_and_shapes.md) | [Debugging 48](../user manual/writing_scripts/debugging.md) | [Limitations 49](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 50](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [barcolor()](#barcolor), [plot()](#plot), [fill()](#fill)  



---

## bool()

4 overloads

Converts the `x` value to a [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool) value. Returns [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) if `x` is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), or an [int](https://www.tradingview.com/pine-script-reference/v6/#type_int)/ [float](https://www.tradingview.com/pine-script-reference/v6/#type_float) value equal to 0. Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) for all other possible values.

Syntax & Overloads

[```\\
bool(x) → const bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_bool-0) [```\\
bool(x) → input bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_bool-1) [```\\
bool(x) → simple bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_bool-2) [```\\
bool(x) → series bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_bool-3)

Arguments

x (simple int/float/bool) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to bool.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill), [fixnan](#fixnan)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Chart information 5](../user manual/concepts/chart_information.md) | [Chart information 6](../user manual/concepts/chart_information.md) | [Inputs 7](../user manual/concepts/inputs.md) | [Inputs 8](../user manual/concepts/inputs.md) | [Libraries 9](../user manual/concepts/libraries.md) | [Libraries 10](../user manual/concepts/libraries.md) | [Other timeframes and data 11](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 12](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 13](../user manual/concepts/sessions.md) | [Sessions 14](../user manual/concepts/sessions.md) | [Strategies 15](../user manual/concepts/strategies.md) | [Strategies 16](../user manual/concepts/strategies.md) | [Strings 17](../user manual/concepts/strings.md) | [Strings 18](../user manual/concepts/strings.md) | [Time 19](built_in_variables.md#time) | [Time 20](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 21](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 22](../user manual/errors_and_warnings/CE10101.md) | [Overview 23](../user manual/errors_and_warnings/overview.md) | [Overview 24](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 25](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 26](../user manual/errors_and_warnings/RE10139.md) | [Alerts 27](../user manual/faq/alerts.md) | [Alerts 28](../user manual/faq/alerts.md) | [Data structures 29](../user manual/faq/data_structures.md) | [Data structures 30](../user manual/faq/data_structures.md) | [Functions 31](../user manual/faq/functions.md) | [Functions 32](../user manual/faq/functions.md) | [Other data and timeframes 33](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 34](../user manual/faq/other_data_and_timeframes.md) | [Programming 35](../user manual/faq/programming.md) | [Programming 36](../user manual/faq/programming.md) | [Strategies 37](../user manual/faq/strategies.md) | [Strategies 38](../user manual/faq/strategies.md) | [Strings and formatting 39](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 40](../user manual/faq/strings_and_formatting.md) | [Techniques 41](../user manual/faq/techniques.md) | [Techniques 42](../user manual/faq/techniques.md) | [Times, dates, and sessions 43](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 44](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 45](../user manual/faq/variables_and_operators.md) | [Variables and operators 46](../user manual/faq/variables_and_operators.md) | [Visuals 47](../user manual/faq/visuals.md) | [Visuals 48](../user manual/faq/visuals.md) | [Arrays 49](../user manual/language/arrays.md) | [Arrays 50](../user manual/language/arrays.md) | [Conditional structures 51](../user manual/language/conditional_structures.md) | [Conditional structures 52](../user manual/language/conditional_structures.md) | [Declaration statements 53](../user manual/language/declaration_statements.md) | [Declaration statements 54](../user manual/language/declaration_statements.md) | [Execution model 55](../user manual/language/execution_model.md) | [Execution model 56](../user manual/language/execution_model.md) | [Loops 57](../user manual/language/loops.md) | [Loops 58](../user manual/language/loops.md) | [Matrices 59](../user manual/language/matrices.md) | [Matrices 60](../user manual/language/matrices.md) | [Methods 61](../user manual/language/methods.md) | [Methods 62](../user manual/language/methods.md) | [Objects 63](../user manual/language/objects.md) | [Objects 64](../user manual/language/objects.md) | [Operators 65](../user manual/language/operators.md) | [Operators 66](../user manual/language/operators.md) | [Script structure 67](../user manual/language/script_structure.md) | [Script structure 68](../user manual/language/script_structure.md) | [Type system 69](../user manual/language/type_system.md) | [Type system 70](../user manual/language/type_system.md) | [User-defined functions 71](../user manual/language/user_defined_functions.md) | [User-defined functions 72](../user manual/language/user_defined_functions.md) | [Variable declarations 73](../user manual/language/variable_declarations.md) | [Variable declarations 74](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 75](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 76](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 77](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 78](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 79](../user manual/release_notes/release_notes.md) | [Release notes 80](../user manual/release_notes/release_notes.md) | [Colors 81](../user manual/visuals/colors.md) | [Colors 82](../user manual/visuals/colors.md) | [Lines and boxes 83](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 84](../user manual/visuals/lines_and_boxes.md) | [Overview 85](../user manual/visuals/overview.md) | [Overview 86](../user manual/visuals/overview.md) | [Plots 87](../user manual/visuals/plots.md) | [Plots 88](../user manual/visuals/plots.md) | [Text and shapes 89](../user manual/visuals/text_and_shapes.md) | [Text and shapes 90](../user manual/visuals/text_and_shapes.md) | [Debugging 91](../user manual/writing_scripts/debugging.md) | [Debugging 92](../user manual/writing_scripts/debugging.md) | [Limitations 93](../user manual/writing_scripts/limitations.md) | [Limitations 94](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 95](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 96](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [float()](types.md#float), [int()](types.md#int), [color()](color.md#color), [string()](types.md#string), [line()](line.md#line), [label()](types.md#label)  



---

## dayofmonth()

Calculates the day number of the month, in a specified time zone, from a UNIX timestamp.

Syntax

```
dayofmonth(time, timezone) → series int
```

Arguments

time (series int) A UNIX timestamp in milliseconds.

timezone (series string) Optional. Specifies the time zone of the returned day number. The value can be a time zone string in UTC/GMT offset notation (e.g., "UTC-5") or IANA time zone database notation (e.g., "America/New_York"). The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Returns

The calculated day of the month, expressed in the specified time zone.

Remarks

A [UNIX timestamp](https://www.tradingview.com/pine-script-docs/concepts/time/#unix-timestamps) represents the number of milliseconds elapsed since 00:00 UTC on 1970-01-01. The meaning of a UNIX timestamp does not change relative to any time zone.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofweek](#dayofweek), [fill](#fill), [fixnan](#fixnan)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Time 3](built_in_variables.md#time) | [Time 4](built_in_variables.md#time) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md) | [Type system 7](../user manual/language/type_system.md) | [Type system 8](../user manual/language/type_system.md) | [Release notes 9](../user manual/release_notes/release_notes.md) | [Release notes 10](../user manual/release_notes/release_notes.md)  

References: [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek()](built_in_variables.md#dayofweek), [weekofyear()](built_in_variables.md#weekofyear), [time()](built_in_variables.md#time), [year()](built_in_variables.md#year), [month()](built_in_variables.md#month), [hour()](built_in_variables.md#hour), [minute()](built_in_variables.md#minute), [second()](built_in_variables.md#second)  



---

## dayofweek()

Calculates the day number of the week, in a specified time zone, from a UNIX timestamp.

Syntax

```
dayofweek(time, timezone) → series int
```

Arguments

time (series int) A UNIX timestamp in milliseconds.

timezone (series string) Optional. Specifies the time zone of the returned day number. The value can be a time zone string in UTC/GMT offset notation (e.g., "UTC-5") or IANA time zone database notation (e.g., "America/New_York"). The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Returns

The calculated day number, expressed in the specified time zone.

Remarks

A [UNIX timestamp](https://www.tradingview.com/pine-script-docs/concepts/time/#unix-timestamps) represents the number of milliseconds elapsed since 00:00 UTC on 1970-01-01. The meaning of a UNIX timestamp does not change relative to any time zone.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [fill](#fill), [fixnan](#fixnan)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Sessions 4](../user manual/concepts/sessions.md) | [Time 5](built_in_variables.md#time) | [Time 6](built_in_variables.md#time) | [FAQ 7](../user manual/faq/general.md) | [FAQ 8](../user manual/faq/general.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Type system 11](../user manual/language/type_system.md) | [Type system 12](../user manual/language/type_system.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Release notes 14](../user manual/release_notes/release_notes.md)  

References: [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [dayofmonth()](built_in_variables.md#dayofmonth), [weekofyear()](built_in_variables.md#weekofyear), [time()](built_in_variables.md#time), [year()](built_in_variables.md#year), [month()](built_in_variables.md#month), [hour()](built_in_variables.md#hour), [minute()](built_in_variables.md#minute), [second()](built_in_variables.md#second)  



---

## fill()

3 overloads

Fills background between two plots or hlines with a given color.

Syntax & Overloads

[```\\
fill(hline1, hline2, color, title, editable, fillgaps, display) → void\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_fill-0) [```\\
fill(plot1, plot2, color, title, editable, show_last, fillgaps, display) → void\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_fill-1) [```\\
fill(plot1, plot2, top_value, bottom_value, top_color, bottom_color, title, display, fillgaps, editable) → void\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_fill-2)

Arguments

hline1 (hline) The first hline object. Required argument.

hline2 (hline) The second hline object. Required argument.

color (series color) Color of the background fill. You can use constants like 'color=color.red' or 'color=#ff001a' as well as complex expressions like 'color = close >= open ? color.green : color.red'. Optional argument.

title (const string) Title of the created fill object. Optional argument.

editable (input bool) If true then fill style will be editable in Format dialog. Default is true.

fillgaps (const bool) Controls continuing fills on gaps, i.e., when one of the plot() calls returns an na value. When true, the last fill will continue on gaps. The default is false.

display (input plot_simple_display) Controls where the fill is displayed. Possible values are: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

Fill between two horizontal lines

Example

```
//@version=6
indicator("Fill between hlines", overlay = false)
h1 = hline(20)
h2 = hline(10)
fill(h1, h2, color = color.new(color.blue, 90))
```

Fill between two plots

Example

```
//@version=6
indicator("Fill between plots", overlay = true)
p1 = plot(open)
p2 = plot(close)
fill(p1, p2, color = color.new(color.green, 90))
```

Gradient fill between two horizontal lines

Example

```
//@version=6
indicator("Gradient Fill between hlines", overlay = false)
topVal = input.int(100)
botVal = input.int(0)
topCol = input.color(color.red)
botCol = input.color(color.blue)
topLine = hline(100, color = topCol, linestyle = hline.style_solid)
botLine = hline(0,   color = botCol, linestyle = hline.style_solid)
fill(topLine, botLine, topVal, botVal, topCol, botCol)
```

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fixnan](#fixnan)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Non-standard charts data 4](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 6](../user manual/concepts/strategies.md) | [Alerts 7](../user manual/faq/alerts.md) | [Strategies 8](../user manual/faq/strategies.md) | [Techniques 9](../user manual/faq/techniques.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Visuals 11](../user manual/faq/visuals.md) | [Arrays 12](../user manual/language/arrays.md) | [Built-ins 13](../user manual/language/built_ins.md) | [Conditional structures 14](../user manual/language/conditional_structures.md) | [Declaration statements 15](../user manual/language/declaration_statements.md) | [Execution model 16](../user manual/language/execution_model.md) | [Matrices 17](../user manual/language/matrices.md) | [Methods 18](../user manual/language/methods.md) | [Script structure 19](../user manual/language/script_structure.md) | [Type system 20](../user manual/language/type_system.md) | [User-defined functions 21](../user manual/language/user_defined_functions.md) | [Variable declarations 22](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 23](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 24](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 25](../user manual/release_notes/release_notes.md) | [Colors 26](../user manual/visuals/colors.md) | [Fills 27](../user manual/visuals/fills.md) | [Levels 28](../user manual/visuals/levels.md) | [Lines and boxes 29](../user manual/visuals/lines_and_boxes.md) | [Overview 30](../user manual/visuals/overview.md) | [Plots 31](../user manual/visuals/plots.md) | [Limitations 32](../user manual/writing_scripts/limitations.md)  

References: [plot()](#plot), [barcolor()](#barcolor), [bgcolor()](#bgcolor), [hline()](#hline), [color.new()](color.md#color.new)  



---

## fixnan()

3 overloads

For a given series replaces NaN values with previous nearest non-NaN value.

Syntax & Overloads

[```\\
fixnan(source) → series color\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_fixnan-0) [```\\
fixnan(source) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_fixnan-1) [```\\
fixnan(source) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_fixnan-2)

Arguments

source (series color) Source used for the calculation.

Returns

Series without na gaps.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [FAQ 2](../user manual/faq/general.md) | [Type system 3](../user manual/language/type_system.md) | [Variable declarations 4](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 5](../user manual/migration_guides/to_pine_version_6.md) | [Plots 6](../user manual/visuals/plots.md) | [Profiling and optimization 7](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [na()](built_in_variables.md#na), [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), [nz()](#nz)  



---

## float()

4 overloads

Casts na to float

Syntax & Overloads

[```\\
float(x) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_float-0) [```\\
float(x) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_float-1) [```\\
float(x) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_float-2) [```\\
float(x) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_float-3)

Arguments

x (const int/float) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to float.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Repainting 10](../user manual/concepts/repainting.md) | [Sessions 11](../user manual/concepts/sessions.md) | [Sessions 12](../user manual/concepts/sessions.md) | [Strategies 13](../user manual/concepts/strategies.md) | [Strategies 14](../user manual/concepts/strategies.md) | [Strings 15](../user manual/concepts/strings.md) | [Strings 16](../user manual/concepts/strings.md) | [Time 17](built_in_variables.md#time) | [Time 18](built_in_variables.md#time) | [Timeframes 19](../user manual/concepts/timeframes.md) | [Timeframes 20](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 21](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 22](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 23](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 24](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 25](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 26](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 27](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 28](../user manual/errors_and_warnings/RE10143.md) | [Alerts 29](../user manual/faq/alerts.md) | [Alerts 30](../user manual/faq/alerts.md) | [Data structures 31](../user manual/faq/data_structures.md) | [Data structures 32](../user manual/faq/data_structures.md) | [Functions 33](../user manual/faq/functions.md) | [Functions 34](../user manual/faq/functions.md) | [FAQ 35](../user manual/faq/general.md) | [FAQ 36](../user manual/faq/general.md) | [Indicators 37](../user manual/faq/indicators.md) | [Indicators 38](../user manual/faq/indicators.md) | [Other data and timeframes 39](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 40](../user manual/faq/other_data_and_timeframes.md) | [Programming 41](../user manual/faq/programming.md) | [Programming 42](../user manual/faq/programming.md) | [Strategies 43](../user manual/faq/strategies.md) | [Strategies 44](../user manual/faq/strategies.md) | [Strings and formatting 45](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 46](../user manual/faq/strings_and_formatting.md) | [Techniques 47](../user manual/faq/techniques.md) | [Techniques 48](../user manual/faq/techniques.md) | [Times, dates, and sessions 49](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 50](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 51](../user manual/faq/variables_and_operators.md) | [Variables and operators 52](../user manual/faq/variables_and_operators.md) | [Visuals 53](../user manual/faq/visuals.md) | [Visuals 54](../user manual/faq/visuals.md) | [Arrays 55](../user manual/language/arrays.md) | [Arrays 56](../user manual/language/arrays.md) | [Built-ins 57](../user manual/language/built_ins.md) | [Built-ins 58](../user manual/language/built_ins.md) | [Conditional structures 59](../user manual/language/conditional_structures.md) | [Conditional structures 60](../user manual/language/conditional_structures.md) | [Declaration statements 61](../user manual/language/declaration_statements.md) | [Declaration statements 62](../user manual/language/declaration_statements.md) | [Enums 63](../user manual/language/enums.md) | [Enums 64](../user manual/language/enums.md) | [Execution model 65](../user manual/language/execution_model.md) | [Execution model 66](../user manual/language/execution_model.md) | [Loops 67](../user manual/language/loops.md) | [Loops 68](../user manual/language/loops.md) | [Maps 69](../user manual/language/maps.md) | [Maps 70](../user manual/language/maps.md) | [Matrices 71](../user manual/language/matrices.md) | [Matrices 72](../user manual/language/matrices.md) | [Methods 73](../user manual/language/methods.md) | [Methods 74](../user manual/language/methods.md) | [Objects 75](../user manual/language/objects.md) | [Objects 76](../user manual/language/objects.md) | [Operators 77](../user manual/language/operators.md) | [Operators 78](../user manual/language/operators.md) | [Script structure 79](../user manual/language/script_structure.md) | [Script structure 80](../user manual/language/script_structure.md) | [Type system 81](../user manual/language/type_system.md) | [Type system 82](../user manual/language/type_system.md) | [User-defined functions 83](../user manual/language/user_defined_functions.md) | [User-defined functions 84](../user manual/language/user_defined_functions.md) | [Variable declarations 85](../user manual/language/variable_declarations.md) | [Variable declarations 86](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 87](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 3 88](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 89](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 90](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 91](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 92](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 93](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 94](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 95](../user manual/release_notes/release_notes.md) | [Release notes 96](../user manual/release_notes/release_notes.md) | [Colors 97](../user manual/visuals/colors.md) | [Colors 98](../user manual/visuals/colors.md) | [Fills 99](../user manual/visuals/fills.md) | [Fills 100](../user manual/visuals/fills.md) | [Levels 101](../user manual/visuals/levels.md) | [Levels 102](../user manual/visuals/levels.md) | [Lines and boxes 103](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 104](../user manual/visuals/lines_and_boxes.md) | [Overview 105](../user manual/visuals/overview.md) | [Overview 106](../user manual/visuals/overview.md) | [Plots 107](../user manual/visuals/plots.md) | [Plots 108](../user manual/visuals/plots.md) | [Tables 109](../user manual/visuals/tables.md) | [Tables 110](../user manual/visuals/tables.md) | [Text and shapes 111](../user manual/visuals/text_and_shapes.md) | [Text and shapes 112](../user manual/visuals/text_and_shapes.md) | [Debugging 113](../user manual/writing_scripts/debugging.md) | [Debugging 114](../user manual/writing_scripts/debugging.md) | [Limitations 115](../user manual/writing_scripts/limitations.md) | [Limitations 116](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 117](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 118](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 119](../user manual/writing_scripts/style_guide.md) | [Style guide 120](../user manual/writing_scripts/style_guide.md)  

References: [int()](types.md#int), [bool()](types.md#bool), [color()](color.md#color), [string()](types.md#string), [line()](line.md#line), [label()](types.md#label)  



---

## hline()

Renders a horizontal line at a given fixed price level.

Syntax

```
hline(price, title, color, linestyle, linewidth, editable, display) → hline
```

Arguments

price (input int/float) Price value at which the object will be rendered. Required argument.

title (const string) Title of the object.

color (input color) Color of the rendered line. Must be a constant value (not an expression). Optional argument.

linestyle (input hline_style) Style of the rendered line. Possible values are: [hline.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_solid), [hline.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_dotted), [hline.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_dashed). Optional argument.

linewidth (input int) Width of the rendered line. Default value is 1.

editable (input bool) If true then hline style will be editable in Format dialog. Default is true.

display (input plot_simple_display) Controls where the hline is displayed. Possible values are: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

Example

```
//@version=6
indicator("input.hline", overlay=true)
hline(3.14, title='Pi', color=color.blue, linestyle=hline.style_dotted, linewidth=2)

// You may fill the background between any two hlines with a fill() function:
h1 = hline(20)
h2 = hline(10)
fill(h1, h2, color=color.new(color.green, 90))
```

Returns

An hline object, that can be used in [fill()](#fill)

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Memory limits exceeded 4](../user manual/errors_and_warnings/RE10139.md) | [FAQ 5](../user manual/faq/general.md) | [Strategies 6](../user manual/faq/strategies.md) | [Techniques 7](../user manual/faq/techniques.md) | [Visuals 8](../user manual/faq/visuals.md) | [Built-ins 9](../user manual/language/built_ins.md) | [Conditional structures 10](../user manual/language/conditional_structures.md) | [Declaration statements 11](../user manual/language/declaration_statements.md) | [Type system 12](../user manual/language/type_system.md) | [User-defined functions 13](../user manual/language/user_defined_functions.md) | [Variable declarations 14](../user manual/language/variable_declarations.md) | [To Pine Script® version 4 15](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 16](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 17](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 18](../user manual/release_notes/release_notes.md) | [Backgrounds 19](../user manual/visuals/backgrounds.md) | [Colors 20](../user manual/visuals/colors.md) | [Fills 21](../user manual/visuals/fills.md) | [Levels 22](../user manual/visuals/levels.md) | [Overview 23](../user manual/visuals/overview.md) | [Plots 24](../user manual/visuals/plots.md) | [Limitations 25](../user manual/writing_scripts/limitations.md)  

References: [fill()](#fill)  



---

## hour()

Syntax

```
hour(time, timezone) → series int
```

Arguments

time (series int) UNIX time in milliseconds.

timezone (series string) Allows adjusting the returned value to a time zone specified in either UTC/GMT notation (e.g., "UTC-5", "GMT+0530") or as an IANA time zone database name (e.g., "America/New_York"). Optional. The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Returns

Hour (in exchange timezone) for provided UNIX time.

Remarks

UNIX time is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Time 9](built_in_variables.md#time) | [Time 10](built_in_variables.md#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [Timeframes 12](../user manual/concepts/timeframes.md) | [Other data and timeframes 13](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 14](../user manual/faq/other_data_and_timeframes.md) | [Times, dates, and sessions 15](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 16](../user manual/faq/times_dates_and_sessions.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Release notes 18](../user manual/release_notes/release_notes.md) | [Limitations 19](../user manual/writing_scripts/limitations.md) | [Limitations 20](../user manual/writing_scripts/limitations.md) | [Style guide 21](../user manual/writing_scripts/style_guide.md) | [Style guide 22](../user manual/writing_scripts/style_guide.md)  

References: [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [time()](built_in_variables.md#time), [year()](built_in_variables.md#year), [month()](built_in_variables.md#month), [dayofmonth()](built_in_variables.md#dayofmonth), [dayofweek()](built_in_variables.md#dayofweek), [minute()](built_in_variables.md#minute), [second()](built_in_variables.md#second)  



---

## indicator()

A declaration statement that identifies the script as an indicator and sets specific script-wide properties.

Syntax

```
indicator(title, shorttitle, overlay, format, precision, scale, max_bars_back, timeframe, timeframe_gaps, explicit_plot_zorder, max_lines_count, max_labels_count, max_boxes_count, calc_bars_count, max_polylines_count, dynamic_requests, behind_chart) → void
```

Arguments

title (const string) A string representing the script's title. The script displays the string's text in all possible locations if the declaration statement does not include a `shorttitle` argument. Additionally, the "Publish script" window uses the text as the default title for a [script publication](../user manual/writing_scripts/publishing.md).

shorttitle (const string) Optional. A string representing the script's display name on charts. If specified and not an empty string, the value's text replaces the `title` string in most chart locations, including the "Settings" window, the script's status line, the Data Window, and the "Create alert" dialog box. Otherwise, the `title` string appears as the script's title in all locations. The default is an empty string.

overlay (const bool) Optional. If `true`, the script's visuals appear on the main chart pane if the user adds it to the chart directly, or in another script's pane if the user applies it to that script. If `false`, the script's visuals appear in a separate pane. However, if a function call that creates [visuals](../user manual/visuals/overview.md) includes `force_overlay = true`, its output always appears on the main chart pane, even if the script occupies a separate pane. Changes to this argument apply only after the user adds the script to the chart again. Additionally, if the user moves the script to another pane by selecting a "Move to" option in the script's "More" menu, the script does not move back to its original pane after any updates to the source code. The default is `false`.

format (const string) Optional. Specifies the format of the script's plotted values. Possible values are [format.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_format.inherit), [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), and [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent). The default is [format.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_format.inherit).

precision (const int) Optional. Specifies the number of fractional digits that the script shows for plotted numbers. The value must be an integer from 0 to 16. If specified and the `format` argument is [format.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_format.inherit), the script uses [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price) as the formatting option instead. If the `format` argument is {format.volume}, the script ignores the `precision` value, because the decimal precision rules specified by [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume) supersede other precision settings. By default, the script inherits the precision settings of the chart.

scale (const scale_type) Optional. Determines the location of the script's price scale and the scaling behavior of the script's visuals. Possible values are [scale.right](https://www.tradingview.com/pine-script-reference/v6/#const_scale.right), [scale.left](https://www.tradingview.com/pine-script-reference/v6/#const_scale.left), and [scale.none](https://www.tradingview.com/pine-script-reference/v6/#const_scale.none). If specified and the script overlays on the main chart pane or another script's pane, the script scales its visuals independently to fit the pane's visual space. If the script occupies the same pane as the main chart or another script, [scale.right](https://www.tradingview.com/pine-script-reference/v6/#const_scale.right) or [scale.left](https://www.tradingview.com/pine-script-reference/v6/#const_scale.left) adds a separate price scale for the script to the left or right side of that pane. If the script occupies a separate pane, either argument positions the price scale for that pane on the left or right side without adding a new scale. If the argument is [scale.none](https://www.tradingview.com/pine-script-reference/v6/#const_scale.none), which is valid only if the `overlay` argument is `true`, the script displays plotted numbers directly on the scale of the existing pane, or displays values on a new price scale if the user moves it to a new pane. Changes to the argument apply only after the user adds the script to the chart again. If not specified, the script uses the main price scale for the pane it occupies, and it does not scale its visuals separately if it overlays on an existing pane.

max_bars_back (const int) Optional. Sets the minimum length of all the script's historical buffers, which determine the number of bars back that the script can reference for each series using the [\[\]](https://www.tradingview.com/pine-script-reference/v6/#op_[]) operator or the functions that retrieve history internally. The value must be an integer from 0 to 5000. By default, Pine's runtime system automatically calculates appropriate historical buffer sizes for each series while loading a script. Manually setting buffer sizes is necessary only in rare cases where automatic size detection fails. See the [Historical buffers](https://www.tradingview.com/pine-script-docs/language/execution-model/#historical-buffers) section of our User Manual for advanced details.

timeframe (const string) Optional. A valid [timeframe string](https://www.tradingview.com/pine-script-docs/concepts/timeframes/#timeframe-string-specifications) that determines the main timeframe the script uses for its calculations. If specified, the script automatically adds a "Timeframe" input to the "Settings/Inputs" tab. The input's displayed default in the tab represents the same timeframe as the specified argument. If the value is an empty string or not specified, the script uses the same timeframe as the chart. An argument is allowed for this parameter only if the script does not use [drawing types](https://www.tradingview.com/pine-script-docs/language/type-system/#drawing-types) or [alert()](#alert) function calls.

timeframe_gaps (const bool) Optional. Controls how the script displays plotted values if the `timeframe` value represents a higher timeframe than the chart's timeframe. An argument for this parameter is allowed only if the call includes a `timeframe` argument. If specified, the script adds a "Wait for timeframe closes" input, where users can change the setting, below the generated "Timeframe" input in the "Settings/Inputs" tab. If `true`, the indicator displays values only on the chart bars where new higher-timeframe data is available, and [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) on all other bars. If `false`, the indicator displays the last retrieved values on all chart bars where new data is not available. The default is `true`.

explicit_plot_zorder (const bool) Optional. Specifies which rules the script uses to determine the visual order of plots from `plot*()` calls, levels from [hline()](#hline) calls, and fills from [fill()](#fill) calls on the chart. If `true`, the indicator displays these visuals in the order of their function calls in the code. If `false`, the script uses the default [z-index](https://www.tradingview.com/pine-script-docs/visuals/overview/#z-index) rules to determine the order of the visuals. The default is `false`.

max_lines_count (const int) Optional. Determines the maximum number of [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) objects that remain available to the script. The system automatically deletes the oldest [line](https://www.tradingview.com/pine-script-reference/v6/#type_line) objects when the number of lines exceeds the limit. The limit specified by the argument is approximate; the script might display more drawings than specified. The default is ~50 lines.

max_labels_count (const int) Optional. Determines the maximum number of [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) objects that remain available to the script. The system automatically deletes the oldest [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) objects when the number of labels exceeds the limit. The limit specified by the argument is approximate; the script might display more drawings than specified. The default is ~50 labels.

max_boxes_count (const int) Optional. Determines the maximum number of [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) objects that remain available to the script. The system automatically deletes the oldest [box](https://www.tradingview.com/pine-script-reference/v6/#type_box) objects when the number of boxes exceeds the limit. The limit specified by the argument is approximate; the script might display more drawings than specified. The default is ~50 boxes.

calc_bars_count (const int) Optional. Determines how many of the most recent historical bars are available to the script. If specified, the script automatically adds a "Calculated bars" input to the "Settings/Inputs" tab. If the value is positive and less than the number of historical bars in the dataset, the script starts its calculations that number of bars before the most recent bar. If the value is 0, the script's calculations start on the dataset's first bar. The default is 0.

max_polylines_count (const int) Optional. Determines the maximum number of [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) objects that remain available to the script. The system automatically deletes the oldest [polyline](https://www.tradingview.com/pine-script-reference/v6/#type_polyline) objects when the number of polylines exceeds the limit. The limit specified by the argument is approximate; the script might display more drawings than specified. The default is ~50 polylines.

dynamic_requests (const bool) Optional. Specifies whether the script can use dynamic `request.*()` function calls. Dynamic `request.*()` calls are allowed within the local scopes of conditional structures (e.g., [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if)), loops (e.g., [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for)), and exported functions. Additionally, such calls allow "series" arguments for several parameters that otherwise require values with "simple" or weaker qualifiers. See the [Dynamic requests](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/#dynamic-requests) section of our User Manual for more information. The default is `true`.

behind_chart (const bool) Optional. Controls whether all plots and drawings appear behind the chart display (if `true`) or in front of it (if `false`). This parameter takes effect only when the `overlay` argument is `true`. Changes to the argument apply only after the user adds the script to the chart again. The default is `true`.

Example

```
//@version=6
indicator("My script", shorttitle="Script")
plot(close)
```

Remarks

Every indicator script must include exactly one [indicator()](#indicator) statement in the code.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](built_in_variables.md#time) | [Timeframes 14](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 15](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 16](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 17](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 18](../user manual/errors_and_warnings/RE10143.md) | [Alerts 19](../user manual/faq/alerts.md) | [Data structures 20](../user manual/faq/data_structures.md) | [Functions 21](../user manual/faq/functions.md) | [FAQ 22](../user manual/faq/general.md) | [Indicators 23](../user manual/faq/indicators.md) | [Other data and timeframes 24](../user manual/faq/other_data_and_timeframes.md) | [Programming 25](../user manual/faq/programming.md) | [Strategies 26](../user manual/faq/strategies.md) | [Strings and formatting 27](../user manual/faq/strings_and_formatting.md) | [Techniques 28](../user manual/faq/techniques.md) | [Times, dates, and sessions 29](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 30](../user manual/faq/variables_and_operators.md) | [Visuals 31](../user manual/faq/visuals.md) | [Arrays 32](../user manual/language/arrays.md) | [Built-ins 33](../user manual/language/built_ins.md) | [Conditional structures 34](../user manual/language/conditional_structures.md) | [Declaration statements 35](../user manual/language/declaration_statements.md) | [Enums 36](../user manual/language/enums.md) | [Execution model 37](../user manual/language/execution_model.md) | [Loops 38](../user manual/language/loops.md) | [Maps 39](../user manual/language/maps.md) | [Matrices 40](../user manual/language/matrices.md) | [Methods 41](../user manual/language/methods.md) | [Objects 42](../user manual/language/objects.md) | [Operators 43](../user manual/language/operators.md) | [Script structure 44](../user manual/language/script_structure.md) | [Type system 45](../user manual/language/type_system.md) | [User-defined functions 46](../user manual/language/user_defined_functions.md) | [Variable declarations 47](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 48](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 49](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 50](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 51](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 52](../user manual/primer/first_indicator.md) | [First steps 53](../user manual/primer/first_steps.md) | [Next steps 54](../user manual/primer/next_steps.md) | [Release notes 55](../user manual/release_notes/release_notes.md) | [Backgrounds 56](../user manual/visuals/backgrounds.md) | [Bar coloring 57](../user manual/visuals/bar_coloring.md) | [Bar plotting 58](../user manual/visuals/bar_plotting.md) | [Colors 59](../user manual/visuals/colors.md) | [Fills 60](../user manual/visuals/fills.md) | [Levels 61](../user manual/visuals/levels.md) | [Lines and boxes 62](../user manual/visuals/lines_and_boxes.md) | [Overview 63](../user manual/visuals/overview.md) | [Plots 64](../user manual/visuals/plots.md) | [Tables 65](../user manual/visuals/tables.md) | [Text and shapes 66](../user manual/visuals/text_and_shapes.md) | [Debugging 67](../user manual/writing_scripts/debugging.md) | [Limitations 68](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 69](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 70](../user manual/writing_scripts/publishing.md) | [Style guide 71](../user manual/writing_scripts/style_guide.md)  

References: [strategy()](strategy.md#strategy), [library()](#library)  



---

## int()

4 overloads

Casts na or truncates float value to int

Syntax & Overloads

[```\\
int(x) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_int-0) [```\\
int(x) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_int-1) [```\\
int(x) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_int-2) [```\\
int(x) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_int-3)

Arguments

x (const int/float) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to int.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Bar states 4](../user manual/concepts/bar_states.md) | [Chart information 5](../user manual/concepts/chart_information.md) | [Chart information 6](../user manual/concepts/chart_information.md) | [Inputs 7](../user manual/concepts/inputs.md) | [Inputs 8](../user manual/concepts/inputs.md) | [Libraries 9](../user manual/concepts/libraries.md) | [Libraries 10](../user manual/concepts/libraries.md) | [Other timeframes and data 11](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 12](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 13](../user manual/concepts/sessions.md) | [Sessions 14](../user manual/concepts/sessions.md) | [Strategies 15](../user manual/concepts/strategies.md) | [Strategies 16](../user manual/concepts/strategies.md) | [Strings 17](../user manual/concepts/strings.md) | [Strings 18](../user manual/concepts/strings.md) | [Time 19](built_in_variables.md#time) | [Time 20](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 21](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 22](../user manual/errors_and_warnings/CE10101.md) | [Memory limits exceeded 23](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 24](../user manual/errors_and_warnings/RE10139.md) | [Alerts 25](../user manual/faq/alerts.md) | [Alerts 26](../user manual/faq/alerts.md) | [Data structures 27](../user manual/faq/data_structures.md) | [Data structures 28](../user manual/faq/data_structures.md) | [Functions 29](../user manual/faq/functions.md) | [Functions 30](../user manual/faq/functions.md) | [Indicators 31](../user manual/faq/indicators.md) | [Indicators 32](../user manual/faq/indicators.md) | [Other data and timeframes 33](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 34](../user manual/faq/other_data_and_timeframes.md) | [Programming 35](../user manual/faq/programming.md) | [Programming 36](../user manual/faq/programming.md) | [Strategies 37](../user manual/faq/strategies.md) | [Strategies 38](../user manual/faq/strategies.md) | [Techniques 39](../user manual/faq/techniques.md) | [Techniques 40](../user manual/faq/techniques.md) | [Times, dates, and sessions 41](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 42](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 43](../user manual/faq/variables_and_operators.md) | [Variables and operators 44](../user manual/faq/variables_and_operators.md) | [Visuals 45](../user manual/faq/visuals.md) | [Visuals 46](../user manual/faq/visuals.md) | [Arrays 47](../user manual/language/arrays.md) | [Arrays 48](../user manual/language/arrays.md) | [Conditional structures 49](../user manual/language/conditional_structures.md) | [Conditional structures 50](../user manual/language/conditional_structures.md) | [Declaration statements 51](../user manual/language/declaration_statements.md) | [Declaration statements 52](../user manual/language/declaration_statements.md) | [Enums 53](../user manual/language/enums.md) | [Enums 54](../user manual/language/enums.md) | [Execution model 55](../user manual/language/execution_model.md) | [Execution model 56](../user manual/language/execution_model.md) | [Identifiers 57](../user manual/language/identifiers.md) | [Identifiers 58](../user manual/language/identifiers.md) | [Loops 59](../user manual/language/loops.md) | [Loops 60](../user manual/language/loops.md) | [Maps 61](../user manual/language/maps.md) | [Maps 62](../user manual/language/maps.md) | [Matrices 63](../user manual/language/matrices.md) | [Matrices 64](../user manual/language/matrices.md) | [Methods 65](../user manual/language/methods.md) | [Methods 66](../user manual/language/methods.md) | [Objects 67](../user manual/language/objects.md) | [Objects 68](../user manual/language/objects.md) | [Operators 69](../user manual/language/operators.md) | [Operators 70](../user manual/language/operators.md) | [Script structure 71](../user manual/language/script_structure.md) | [Script structure 72](../user manual/language/script_structure.md) | [Type system 73](../user manual/language/type_system.md) | [Type system 74](../user manual/language/type_system.md) | [User-defined functions 75](../user manual/language/user_defined_functions.md) | [User-defined functions 76](../user manual/language/user_defined_functions.md) | [Variable declarations 77](../user manual/language/variable_declarations.md) | [Variable declarations 78](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 79](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 80](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 81](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 82](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 83](../user manual/release_notes/release_notes.md) | [Release notes 84](../user manual/release_notes/release_notes.md) | [Colors 85](../user manual/visuals/colors.md) | [Colors 86](../user manual/visuals/colors.md) | [Fills 87](../user manual/visuals/fills.md) | [Fills 88](../user manual/visuals/fills.md) | [Levels 89](../user manual/visuals/levels.md) | [Levels 90](../user manual/visuals/levels.md) | [Lines and boxes 91](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 92](../user manual/visuals/lines_and_boxes.md) | [Overview 93](../user manual/visuals/overview.md) | [Overview 94](../user manual/visuals/overview.md) | [Plots 95](../user manual/visuals/plots.md) | [Plots 96](../user manual/visuals/plots.md) | [Tables 97](../user manual/visuals/tables.md) | [Tables 98](../user manual/visuals/tables.md) | [Text and shapes 99](../user manual/visuals/text_and_shapes.md) | [Text and shapes 100](../user manual/visuals/text_and_shapes.md) | [Debugging 101](../user manual/writing_scripts/debugging.md) | [Debugging 102](../user manual/writing_scripts/debugging.md) | [Limitations 103](../user manual/writing_scripts/limitations.md) | [Limitations 104](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 105](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 106](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 107](../user manual/writing_scripts/style_guide.md) | [Style guide 108](../user manual/writing_scripts/style_guide.md)  

References: [float()](types.md#float), [bool()](types.md#bool), [color()](color.md#color), [string()](types.md#string), [line()](line.md#line), [label()](types.md#label)  



---

## label()

Casts na to label

Syntax

```
label(x) → series label
```

Arguments

x (series label) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to label.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Bar states 4](../user manual/concepts/bar_states.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Libraries 7](../user manual/concepts/libraries.md) | [Libraries 8](../user manual/concepts/libraries.md) | [Other timeframes and data 9](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 10](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 11](../user manual/concepts/sessions.md) | [Sessions 12](../user manual/concepts/sessions.md) | [Strategies 13](../user manual/concepts/strategies.md) | [Strategies 14](../user manual/concepts/strategies.md) | [Strings 15](../user manual/concepts/strings.md) | [Strings 16](../user manual/concepts/strings.md) | [Time 17](built_in_variables.md#time) | [Time 18](built_in_variables.md#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 19](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 20](../user manual/errors_and_warnings/CW10003.md) | [Alerts 21](../user manual/faq/alerts.md) | [Alerts 22](../user manual/faq/alerts.md) | [Data structures 23](../user manual/faq/data_structures.md) | [Data structures 24](../user manual/faq/data_structures.md) | [Functions 25](../user manual/faq/functions.md) | [Functions 26](../user manual/faq/functions.md) | [Indicators 27](../user manual/faq/indicators.md) | [Indicators 28](../user manual/faq/indicators.md) | [Programming 29](../user manual/faq/programming.md) | [Programming 30](../user manual/faq/programming.md) | [Strategies 31](../user manual/faq/strategies.md) | [Strategies 32](../user manual/faq/strategies.md) | [Strings and formatting 33](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 34](../user manual/faq/strings_and_formatting.md) | [Techniques 35](../user manual/faq/techniques.md) | [Techniques 36](../user manual/faq/techniques.md) | [Times, dates, and sessions 37](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 38](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 39](../user manual/faq/variables_and_operators.md) | [Variables and operators 40](../user manual/faq/variables_and_operators.md) | [Visuals 41](../user manual/faq/visuals.md) | [Visuals 42](../user manual/faq/visuals.md) | [Arrays 43](../user manual/language/arrays.md) | [Arrays 44](../user manual/language/arrays.md) | [Conditional structures 45](../user manual/language/conditional_structures.md) | [Conditional structures 46](../user manual/language/conditional_structures.md) | [Declaration statements 47](../user manual/language/declaration_statements.md) | [Declaration statements 48](../user manual/language/declaration_statements.md) | [Execution model 49](../user manual/language/execution_model.md) | [Execution model 50](../user manual/language/execution_model.md) | [Loops 51](../user manual/language/loops.md) | [Loops 52](../user manual/language/loops.md) | [Maps 53](../user manual/language/maps.md) | [Maps 54](../user manual/language/maps.md) | [Matrices 55](../user manual/language/matrices.md) | [Matrices 56](../user manual/language/matrices.md) | [Methods 57](../user manual/language/methods.md) | [Methods 58](../user manual/language/methods.md) | [Objects 59](../user manual/language/objects.md) | [Objects 60](../user manual/language/objects.md) | [Script structure 61](../user manual/language/script_structure.md) | [Script structure 62](../user manual/language/script_structure.md) | [Type system 63](../user manual/language/type_system.md) | [Type system 64](../user manual/language/type_system.md) | [User-defined functions 65](../user manual/language/user_defined_functions.md) | [User-defined functions 66](../user manual/language/user_defined_functions.md) | [Variable declarations 67](../user manual/language/variable_declarations.md) | [Variable declarations 68](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 69](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 70](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 71](../user manual/primer/first_indicator.md) | [First indicator 72](../user manual/primer/first_indicator.md) | [Release notes 73](../user manual/release_notes/release_notes.md) | [Release notes 74](../user manual/release_notes/release_notes.md) | [Lines and boxes 75](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 76](../user manual/visuals/lines_and_boxes.md) | [Overview 77](../user manual/visuals/overview.md) | [Overview 78](../user manual/visuals/overview.md) | [Tables 79](../user manual/visuals/tables.md) | [Tables 80](../user manual/visuals/tables.md) | [Text and shapes 81](../user manual/visuals/text_and_shapes.md) | [Text and shapes 82](../user manual/visuals/text_and_shapes.md) | [Debugging 83](../user manual/writing_scripts/debugging.md) | [Debugging 84](../user manual/writing_scripts/debugging.md) | [Limitations 85](../user manual/writing_scripts/limitations.md) | [Limitations 86](../user manual/writing_scripts/limitations.md)  

References: [float()](types.md#float), [int()](types.md#int), [bool()](types.md#bool), [color()](color.md#color), [string()](types.md#string), [line()](line.md#line)  



---

## label.copy()

Clones the label object.

Syntax

```
label.copy(id) → series label
```

Arguments

id (series label) Label object.

Example

```
//@version=6
indicator('Last 100 bars highest/lowest', overlay = true)
LOOKBACK = 100
highest = ta.highest(LOOKBACK)
highestBars = ta.highestbars(LOOKBACK)
lowest = ta.lowest(LOOKBACK)
lowestBars = ta.lowestbars(LOOKBACK)
if barstate.islastconfirmedhistory
    var labelHigh = label.new(bar_index + highestBars, highest, str.tostring(highest), color = color.green)
    var labelLow = label.copy(labelHigh)
    label.set_xy(labelLow, bar_index + lowestBars, lowest)
    label.set_text(labelLow, str.tostring(lowest))
    label.set_color(labelLow, color.red)
    label.set_style(labelLow, label.style_label_up)
```

Returns

New label ID object which may be passed to label.setXXX and label.getXXX functions.

### See also

Related terms: [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point), [label.set_size](#label.set_size)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md) | [Release notes 3](../user manual/release_notes/release_notes.md) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new), [label.delete()](#label.delete)  



---

## label.delete()

Deletes the specified label object. If it has already been deleted, does nothing.

Syntax

```
label.delete(id) → void
```

Arguments

id (series label) Label object to delete.

### See also

Related terms: [label.copy](#label.copy), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point), [label.set_size](#label.set_size)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Memory limits exceeded 2](../user manual/errors_and_warnings/RE10139.md) | [Functions 3](../user manual/faq/functions.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Visuals 5](../user manual/faq/visuals.md) | [Arrays 6](../user manual/language/arrays.md) | [Type system 7](../user manual/language/type_system.md) | [Text and shapes 8](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.get_text()

Returns the text of this label object.

Syntax

```
label.get_text(id) → series string
```

Arguments

id (series label) Label object.

Example

```
//@version=6
indicator("label.get_text")
my_label = label.new(time, open, text="Open bar text", xloc=xloc.bar_time)
a = label.get_text(my_label)
label.new(time, close, text = a + " new", xloc=xloc.bar_time)
```

Returns

String object containing the text of this label.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point), [label.set_size](#label.set_size)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.get_x()

Returns UNIX time or bar index (depending on the last xloc value set) of this label's position.

Syntax

```
label.get_x(id) → series int
```

Arguments

id (series label) Label object.

Example

```
//@version=6
indicator("label.get_x")
my_label = label.new(time, open, text="Open bar text", xloc=xloc.bar_time)
a = label.get_x(my_label)
plot(time - label.get_x(my_label)) //draws zero plot
```

Returns

UNIX timestamp (in milliseconds) or bar index.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point), [label.set_size](#label.set_size)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.get_y()

Returns price of this label's position.

Syntax

```
label.get_y(id) → series float
```

Arguments

id (series label) Label object.

Returns

Floating point value representing price.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point), [label.set_size](#label.set_size)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  

References: [label.new()](#label.new)  



---

## label.new()

2 overloads

Creates new label object.

Syntax & Overloads

[```\\
label.new(point, text, xloc, yloc, color, style, textcolor, size, textalign, tooltip, text_font_family, force_overlay, text_formatting) → series label\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new-0) [```\\
label.new(x, y, text, xloc, yloc, color, style, textcolor, size, textalign, tooltip, text_font_family, force_overlay, text_formatting) → series label\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_label.new-1)

Arguments

point (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object that specifies the label's location.

text (series string) Label text. Default is empty string.

xloc (series string) See description of **x** argument. Possible values: [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) and [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time). Default is [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index).

yloc (series string) Possible values are [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price), [yloc.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.abovebar), [yloc.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.belowbar). If yloc= [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price), **y** argument specifies the price of the label position. If yloc= [yloc.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.abovebar), label is located above bar. If yloc= [yloc.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.belowbar), label is located below bar. Default is [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price).

color (series color) Color of the label border and arrow

style (series string) Label style. Possible values: [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond), [label.style_text_outline](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_text_outline). Default is [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down).

textcolor (series color) Text color.

size (series int/string) Optional. Size of the label. Accepts a positive [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) value or one of the built-in `size.*` constants. The constants and their equivalent numeric sizes are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto) (0), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny) (~7), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small) (~10), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal) (12), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large) (18), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge) (24). The default value is [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), which represents the numeric size of 12.

textalign (series string) Label text alignment. Possible values: [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right). Default value is [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center).

tooltip (series string) Hover to see tooltip label.

text_font_family (series string) The font family of the text. Optional. The default value is [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default). Possible values: [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace).

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the drawing will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

text_formatting (series text_format) The formatting of the displayed text. Formatting options support addition. For example, `text.format_bold + text.format_italic` will make the text both bold and italicized. Possible values: [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none), [text.format_bold](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_bold), [text.format_italic](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_italic). Optional. The default is [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none).

Example

```
//@version=6
indicator("label.new")
var label1 = label.new(bar_index, low, text="Hello, world!", style=label.style_circle)
label.set_x(label1, 0)
label.set_xloc(label1, time, xloc.bar_time)
label.set_color(label1, color.red)
label.set_size(label1, size.large)
```

Returns

Label ID object which may be passed to label.setXXX and label.getXXX functions.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.set_color](#label.set_color), [label.set_point](#label.set_point), [label.set_size](#label.set_size)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 6](../user manual/concepts/repainting.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Strategies 8](../user manual/concepts/strategies.md) | [Strings 9](../user manual/concepts/strings.md) | [Time 10](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 11](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 12](../user manual/errors_and_warnings/CW10003.md) | [Alerts 13](../user manual/faq/alerts.md) | [Data structures 14](../user manual/faq/data_structures.md) | [Functions 15](../user manual/faq/functions.md) | [Programming 16](../user manual/faq/programming.md) | [Strategies 17](../user manual/faq/strategies.md) | [Strings and formatting 18](../user manual/faq/strings_and_formatting.md) | [Techniques 19](../user manual/faq/techniques.md) | [Times, dates, and sessions 20](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 21](../user manual/faq/variables_and_operators.md) | [Visuals 22](../user manual/faq/visuals.md) | [Arrays 23](../user manual/language/arrays.md) | [Built-ins 24](../user manual/language/built_ins.md) | [Conditional structures 25](../user manual/language/conditional_structures.md) | [Execution model 26](../user manual/language/execution_model.md) | [Loops 27](../user manual/language/loops.md) | [Maps 28](../user manual/language/maps.md) | [Matrices 29](../user manual/language/matrices.md) | [Methods 30](../user manual/language/methods.md) | [Objects 31](../user manual/language/objects.md) | [Script structure 32](../user manual/language/script_structure.md) | [Type system 33](../user manual/language/type_system.md) | [Variable declarations 34](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 35](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 36](../user manual/release_notes/release_notes.md) | [Overview 37](../user manual/visuals/overview.md) | [Text and shapes 38](../user manual/visuals/text_and_shapes.md) | [Debugging 39](../user manual/writing_scripts/debugging.md) | [Limitations 40](../user manual/writing_scripts/limitations.md) | [Style guide 41](../user manual/writing_scripts/style_guide.md)  

References: [label.delete()](#label.delete), [label.set_x()](#label.set_x), [label.set_y()](#label.set_y), [label.set_xy()](#label.set_xy), [label.set_xloc()](#label.set_xloc), [label.set_yloc()](#label.set_yloc), [label.set_color()](#label.set_color), [label.set_textcolor()](#label.set_textcolor), [label.set_style()](#label.set_style), [label.set_size()](#label.set_size), [label.set_textalign()](#label.set_textalign), [label.set_tooltip()](#label.set_tooltip), [label.set_text()](#label.set_text), [label.set_text_formatting()](#label.set_text_formatting)  



---

## label.set_color()

Sets label border and arrow color.

Syntax

```
label.set_color(id, color) → void
```

Arguments

id (series label) Label object.

color (series color) New label border and arrow color.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_point](#label.set_point), [label.set_size](#label.set_size)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/faq/alerts.md) | [Type system 3](../user manual/language/type_system.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Text and shapes 5](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.set_point()

Sets the location of the `id` label to `point`.

Syntax

```
label.set_point(id, point) → void
```

Arguments

id (series label) A [label](https://www.tradingview.com/pine-script-reference/v6/#type_label) object.

point (chart.point) A [chart.point](https://www.tradingview.com/pine-script-reference/v6/#type_chart.point) object.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_size](#label.set_size)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Type system 3](../user manual/language/type_system.md) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  



---

## label.set_size()

Sets arrow and text size of the specified label object.

Syntax

```
label.set_size(id, size) → void
```

Arguments

id (series label) Label object.

size (series int/string) Size of the label. Accepts a positive [int](https://www.tradingview.com/pine-script-reference/v6/#type_int) value or one of the built-in `size.*` constants. The constants and their equivalent numeric sizes are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto) (0), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny) (~7), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small) (~10), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal) (12), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large) (18), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge) (24). The default value is [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), which represents the numeric size of 12.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge), [label.new()](#label.new)  



---

## label.set_style()

Sets label style.

Syntax

```
label.set_style(id, style) → void
```

Arguments

id (series label) Label object.

style (series string) New label style. Possible values: [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond), [label.style_text_outline](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_text_outline).

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.set_text()

Sets label text

Syntax

```
label.set_text(id, text) → void
```

Arguments

id (series label) Label object.

text (series string) New label text.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Alerts 4](../user manual/faq/alerts.md) | [Programming 5](../user manual/faq/programming.md) | [Strings and formatting 6](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 7](../user manual/faq/times_dates_and_sessions.md) | [Visuals 8](../user manual/faq/visuals.md) | [Conditional structures 9](../user manual/language/conditional_structures.md) | [Methods 10](../user manual/language/methods.md) | [Type system 11](../user manual/language/type_system.md) | [Text and shapes 12](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new), [label.set_text_formatting()](#label.set_text_formatting)  



---

## label.set_text_font_family()

The function sets the font family of the text inside the label.

Syntax

```
label.set_text_font_family(id, text_font_family) → void
```

Arguments

id (series label) A label object.

text_font_family (series string) The font family of the text. Possible values: [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace).

Example

```
//@version=6
indicator("Example of setting the label font")
if barstate.islastconfirmedhistory
    l = label.new(bar_index, 0, "monospace", yloc=yloc.abovebar)
    label.set_text_font_family(l, font.family_monospace)
```

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new), [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace)  



---

## label.set_text_formatting()

Sets the formatting attributes the drawing applies to displayed text.

Syntax

```
label.set_text_formatting(id, text_formatting) → void
```

Arguments

id (series label) Label object.

text_formatting (series text_format) The formatting of the displayed text. Formatting options support addition. For example, `text.format_bold + text.format_italic` will make the text both bold and italicized. Possible values: [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none), [text.format_bold](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_bold), [text.format_italic](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_italic). Optional. The default is [text.format_none](https://www.tradingview.com/pine-script-reference/v6/#var_text.format_none).

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new), [label.set_text()](#label.set_text)  



---

## label.set_textalign()

Sets the alignment for the label text.

Syntax

```
label.set_textalign(id, textalign) → void
```

Arguments

id (series label) Label object.

textalign (series string) Label text alignment. Possible values: [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right).

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right), [label.new()](#label.new)  



---

## label.set_textcolor()

Sets color of the label text.

Syntax

```
label.set_textcolor(id, textcolor) → void
```

Arguments

id (series label) Label object.

textcolor (series color) New text color.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.set_tooltip()

Sets the tooltip text.

Syntax

```
label.set_tooltip(id, tooltip) → void
```

Arguments

id (series label) Label object.

tooltip (series string) Tooltip text.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.set_x()

Sets bar index or bar time (depending on the xloc) of the label position.

Syntax

```
label.set_x(id, x) → void
```

Arguments

id (series label) Label object.

x (series int) New bar index or bar time of the label position. Note that objects positioned using [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) cannot be drawn further than 500 bars into the future.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/faq/alerts.md) | [Type system 3](../user manual/language/type_system.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Text and shapes 5](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.set_xloc()

Sets x-location and new bar index/time value.

Syntax

```
label.set_xloc(id, x, xloc) → void
```

Arguments

id (series label) Label object.

x (series int) New bar index or bar time of the label position.

xloc (series string) New x-location value.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index), [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time), [label.new()](#label.new)  



---

## label.set_xy()

Sets bar index/time and price of the label position.

Syntax

```
label.set_xy(id, x, y) → void
```

Arguments

id (series label) Label object.

x (series int) New bar index or bar time of the label position. Note that objects positioned using [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index) cannot be drawn further than 500 bars into the future.

y (series int/float) New price of the label position.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Programming 3](../user manual/faq/programming.md) | [Strings and formatting 4](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Conditional structures 6](../user manual/language/conditional_structures.md) | [Release notes 7](../user manual/release_notes/release_notes.md) | [Text and shapes 8](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.set_y()

Sets price of the label position

Syntax

```
label.set_y(id, y) → void
```

Arguments

id (series label) Label object.

y (series int/float) New price of the label position.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Visuals 2](../user manual/faq/visuals.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](#label.new)  



---

## label.set_yloc()

Sets new y-location calculation algorithm.

Syntax

```
label.set_yloc(id, yloc) → void
```

Arguments

id (series label) Label object.

yloc (series string) New y-location value.

### See also

Related terms: [label.copy](#label.copy), [label.delete](#label.delete), [label.get_text](#label.get_text), [label.get_x](#label.get_x), [label.get_y](#label.get_y), [label.new](#label.new), [label.set_color](#label.set_color), [label.set_point](#label.set_point)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price), [yloc.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.abovebar), [yloc.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.belowbar), [label.new()](#label.new)  



---

## library()

Declaration statement identifying a script as a [library](../user manual/concepts/libraries.md).

Syntax

```
library(title, overlay, dynamic_requests) → void
```

Arguments

title (const string) The title of the library and its identifier. It cannot contain spaces, special characters or begin with a digit. It is used as the publication's default title, and to uniquely identify the library in the [import](https://www.tradingview.com/pine-script-reference/v6/#kw_import) statement, when another script uses it. It is also used as the script's name on the chart.

overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the script's visuals appear on the main chart pane if the user adds it to the chart directly, or in another script's pane if the user applies it to that script. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the script's visuals appear in a separate pane. Changes to the `overlay` value apply only after the user adds the script to the chart again. Additionally, if the user moves the script to another pane by selecting a "Move to" option in the script's "More" menu, it does not move back to its original pane after any updates to the source code. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false). Strategy-specific labels that display entries and exits will be displayed over the main chart regardless of this setting.

dynamic_requests (const bool) Specifies whether the script can dynamically call functions from the `request.*()` namespace. Dynamic `request.*()` calls are allowed within the local scopes of conditional structures (e.g., [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if)), loops (e.g., [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for)), and exported functions. Additionally, such calls allow "series" arguments for many of their parameters. Optional. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true). See the User Manual's [Dynamic requests](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/#dynamic-requests) section for more information.

Example

```
//@version=6
// @description Math library
library("num_methods", overlay = true)
// Calculate "sinh()" from the float parameter `x`
export sinh(float x) =>
    (math.exp(x) - math.exp(-x)) / 2.0
plot(sinh(0))
```

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Alerts 4](../user manual/faq/alerts.md) | [Data structures 5](../user manual/faq/data_structures.md) | [Functions 6](../user manual/faq/functions.md) | [Indicators 7](../user manual/faq/indicators.md) | [Techniques 8](../user manual/faq/techniques.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Arrays 10](../user manual/language/arrays.md) | [Built-ins 11](../user manual/language/built_ins.md) | [Conditional structures 12](../user manual/language/conditional_structures.md) | [Declaration statements 13](../user manual/language/declaration_statements.md) | [Execution model 14](../user manual/language/execution_model.md) | [Script structure 15](../user manual/language/script_structure.md) | [Type system 16](../user manual/language/type_system.md) | [User-defined functions 17](../user manual/language/user_defined_functions.md) | [Variable declarations 18](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 19](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 20](../user manual/primer/first_indicator.md) | [Release notes 21](../user manual/release_notes/release_notes.md) | [Limitations 22](../user manual/writing_scripts/limitations.md) | [Publishing scripts 23](../user manual/writing_scripts/publishing.md) | [Style guide 24](../user manual/writing_scripts/style_guide.md)  

References: [indicator()](#indicator), [strategy()](strategy.md#strategy)  



---

## linefill()

Casts na to linefill.

Syntax

```
linefill(x) → series linefill
```

Arguments

x (series linefill) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to linefill.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Times, dates, and sessions 3](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Maps 5](../user manual/language/maps.md) | [Maps 6](../user manual/language/maps.md) | [Matrices 7](../user manual/language/matrices.md) | [Matrices 8](../user manual/language/matrices.md) | [Methods 9](../user manual/language/methods.md) | [Methods 10](../user manual/language/methods.md) | [Objects 11](../user manual/language/objects.md) | [Objects 12](../user manual/language/objects.md) | [Type system 13](../user manual/language/type_system.md) | [Type system 14](../user manual/language/type_system.md) | [Variable declarations 15](../user manual/language/variable_declarations.md) | [Variable declarations 16](../user manual/language/variable_declarations.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Release notes 18](../user manual/release_notes/release_notes.md) | [Fills 19](../user manual/visuals/fills.md) | [Fills 20](../user manual/visuals/fills.md) | [Lines and boxes 21](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 22](../user manual/visuals/lines_and_boxes.md) | [Overview 23](../user manual/visuals/overview.md) | [Overview 24](../user manual/visuals/overview.md)  

References: [float()](types.md#float), [int()](types.md#int), [bool()](types.md#bool), [color()](color.md#color), [string()](types.md#string), [line()](line.md#line), [label()](types.md#label)  



---

## linefill.delete()

Deletes the specified linefill object. If it has already been deleted, does nothing.

Syntax

```
linefill.delete(id) → void
```

Arguments

id (series linefill) A linefill object.

### See also

Related terms: [linefill.get_line1](#linefill.get_line1), [linefill.get_line2](#linefill.get_line2), [linefill.new](#linefill.new), [linefill.set_color](#linefill.set_color)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Times, dates, and sessions 2](../user manual/faq/times_dates_and_sessions.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  



---

## linefill.get_line1()

Returns the ID of the first line used in the `id` linefill.

Syntax

```
linefill.get_line1(id) → series line
```

Arguments

id (series linefill) A linefill object.

### See also

Related terms: [linefill.delete](#linefill.delete), [linefill.get_line2](#linefill.get_line2), [linefill.new](#linefill.new), [linefill.set_color](#linefill.set_color)  



---

## linefill.get_line2()

Returns the ID of the second line used in the `id` linefill.

Syntax

```
linefill.get_line2(id) → series line
```

Arguments

id (series linefill) A linefill object.

### See also

Related terms: [linefill.delete](#linefill.delete), [linefill.get_line1](#linefill.get_line1), [linefill.new](#linefill.new), [linefill.set_color](#linefill.set_color)  



---

## linefill.new()

Creates a new linefill object and displays it on the chart, filling the space between `line1` and `line2` with the color specified in `color`.

Syntax

```
linefill.new(line1, line2, color) → series linefill
```

Arguments

line1 (series line) First line object.

line2 (series line) Second line object.

color (series color) The color used to fill the space between the lines.

Returns

The ID of a linefill object that can be passed to other linefill.\*() functions.

Remarks

If any line of the two is deleted, the linefill object is also deleted. If the lines are moved (e.g. via [line.set_xy()](https://www.tradingview.com/pine-script-reference/v6/#fun_line.set_xy) functions), the linefill object is also moved.

If both lines are extended in the same direction relative to the lines themselves (e.g. both have [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right) as the value of their `extend=` parameter), the space between line extensions will also be filled.

### See also

Related terms: [linefill.delete](#linefill.delete), [linefill.get_line1](#linefill.get_line1), [linefill.get_line2](#linefill.get_line2), [linefill.set_color](#linefill.set_color)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Times, dates, and sessions 2](../user manual/faq/times_dates_and_sessions.md) | [Type system 3](../user manual/language/type_system.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Fills 5](../user manual/visuals/fills.md) | [Lines and boxes 6](../user manual/visuals/lines_and_boxes.md) | [Overview 7](../user manual/visuals/overview.md)  



---

## linefill.set_color()

The function sets the color of the linefill object passed to it.

Syntax

```
linefill.set_color(id, color) → void
```

Arguments

id (series linefill) A linefill object.

color (series color) The color of the linefill object.

### See also

Related terms: [linefill.delete](#linefill.delete), [linefill.get_line1](#linefill.get_line1), [linefill.get_line2](#linefill.get_line2), [linefill.new](#linefill.new)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Fills 2](../user manual/visuals/fills.md)  



---

## max_bars_back()

Function sets the maximum number of bars that is available for historical reference of a given built-in or user variable. When operator '\[\]' is applied to a variable - it is a reference to a historical value of that variable.

If an argument of an operator '\[\]' is a compile time constant value (e.g. 'v\[10\]', 'close\[500\]') then there is no need to use 'max_bars_back' function for that variable. Pine Script® compiler will use that constant value as history buffer size.

If an argument of an operator '\[\]' is a value, calculated at runtime (e.g. 'v\[i\]' where 'i' - is a series variable) then Pine Script® attempts to autodetect the history buffer size at runtime. Sometimes it fails and the script crashes at runtime because it eventually refers to historical values that are out of the buffer. In that case you should use 'max_bars_back' to fix that problem manually.

Syntax

```
max_bars_back(var, num) → void
```

Arguments

var (series int/float/bool/color/label/line) Series variable identifier for which history buffer should be resized. Possible values are: 'open', 'high', 'low', 'close', 'volume', 'time', or any user defined variable id.

num (const int) History buffer size which is the number of bars that could be referenced for variable 'var'.

Example

```
//@version=6
indicator("max_bars_back")
close_() => close
depth() => 400
d = depth()
v = close_()
max_bars_back(v, 500)
out = if bar_index > 0
    v[d]
else
    v
plot(out)
```

Returns

void

Remarks

At the moment 'max_bars_back' cannot be applied to built-ins like 'hl2', 'hlc3', 'ohlc4'. Please use multiple 'max_bars_back' calls as workaround here (e.g. instead of a single ‘max_bars_back(hl2, 100)’ call you should call the function twice: ‘max_bars_back(high, 100), max_bars_back(low, 100)’).

If the [indicator()](#indicator) or [strategy()](strategy.md#strategy) 'max_bars_back' parameter is used, all variables in the indicator are affected. This may result in excessive memory usage and cause runtime problems. When possible (i.e. when the cause is a variable rather than a function), please use the [max_bars_back()](#max_bars_back) function instead.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Overview 2](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 3](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 4](../user manual/errors_and_warnings/RE10143.md) | [Strategies 5](../user manual/faq/strategies.md) | [Built-ins 6](../user manual/language/built_ins.md) | [Declaration statements 7](../user manual/language/declaration_statements.md) | [Execution model 8](../user manual/language/execution_model.md) | [Release notes 9](../user manual/release_notes/release_notes.md) | [Lines and boxes 10](../user manual/visuals/lines_and_boxes.md) | [Tables 11](../user manual/visuals/tables.md) | [Limitations 12](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 13](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [indicator()](#indicator)  



---

## minute()

Syntax

```
minute(time, timezone) → series int
```

Arguments

time (series int) UNIX time in milliseconds.

timezone (series string) Allows adjusting the returned value to a time zone specified in either UTC/GMT notation (e.g., "UTC-5", "GMT+0530") or as an IANA time zone database name (e.g., "America/New_York"). Optional. The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Returns

Minute (in exchange timezone) for provided UNIX time.

Remarks

UNIX time is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 5](../user manual/concepts/sessions.md) | [Sessions 6](../user manual/concepts/sessions.md) | [Time 7](built_in_variables.md#time) | [Time 8](built_in_variables.md#time) | [Timeframes 9](../user manual/concepts/timeframes.md) | [Timeframes 10](../user manual/concepts/timeframes.md) | [Memory limits exceeded 11](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 12](../user manual/errors_and_warnings/RE10139.md) | [Strategies 13](../user manual/faq/strategies.md) | [Strategies 14](../user manual/faq/strategies.md) | [Times, dates, and sessions 15](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 16](../user manual/faq/times_dates_and_sessions.md) | [Arrays 17](../user manual/language/arrays.md) | [Arrays 18](../user manual/language/arrays.md) | [Declaration statements 19](../user manual/language/declaration_statements.md) | [Declaration statements 20](../user manual/language/declaration_statements.md) | [Release notes 21](../user manual/release_notes/release_notes.md) | [Release notes 22](../user manual/release_notes/release_notes.md) | [Debugging 23](../user manual/writing_scripts/debugging.md) | [Debugging 24](../user manual/writing_scripts/debugging.md) | [Limitations 25](../user manual/writing_scripts/limitations.md) | [Limitations 26](../user manual/writing_scripts/limitations.md) | [Style guide 27](../user manual/writing_scripts/style_guide.md) | [Style guide 28](../user manual/writing_scripts/style_guide.md)  

References: [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [time()](built_in_variables.md#time), [year()](built_in_variables.md#year), [month()](built_in_variables.md#month), [dayofmonth()](built_in_variables.md#dayofmonth), [dayofweek()](built_in_variables.md#dayofweek), [hour()](built_in_variables.md#hour), [second()](built_in_variables.md#second)  



---

## month()

Syntax

```
month(time, timezone) → series int
```

Arguments

time (series int) UNIX time in milliseconds.

timezone (series string) Allows adjusting the returned value to a time zone specified in either UTC/GMT notation (e.g., "UTC-5", "GMT+0530") or as an IANA time zone database name (e.g., "America/New_York"). Optional. The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Returns

Month (in exchange timezone) for provided UNIX time.

Remarks

UNIX time is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

Note that this function returns the month based on the time of the bar's open. For overnight sessions (e.g. EURUSD, where Monday session starts on Sunday, 17:00 UTC-4) this value can be lower by 1 than the month of the trading day.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Time 5](built_in_variables.md#time) | [Time 6](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 7](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 8](../user manual/errors_and_warnings/CE10101.md) | [Memory limits exceeded 9](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 10](../user manual/errors_and_warnings/RE10139.md) | [Strategies 11](../user manual/faq/strategies.md) | [Strategies 12](../user manual/faq/strategies.md) | [Times, dates, and sessions 13](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 14](../user manual/faq/times_dates_and_sessions.md) | [Release notes 15](../user manual/release_notes/release_notes.md) | [Release notes 16](../user manual/release_notes/release_notes.md)  

References: [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [time()](built_in_variables.md#time), [year()](built_in_variables.md#year), [dayofmonth()](built_in_variables.md#dayofmonth), [dayofweek()](built_in_variables.md#dayofweek), [hour()](built_in_variables.md#hour), [minute()](built_in_variables.md#minute), [second()](built_in_variables.md#second)  



---

## na()

2 overloads

Tests if `x` is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Syntax & Overloads

[```\\
na(x) → simple bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_na-0) [```\\
na(x) → series bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_na-1)

Arguments

x (simple int/float) Value to be tested.

Example

```
//@version=6
indicator("na")
// Use the `na()` function to test for `na`.
plot(na(close[1]) ? close : close[1])
// ALTERNATIVE
// `nz()` also tests `close[1]` for `na`. It returns `close[1]` if it is not `na`, and `close` if it is.
plot(nz(close[1], close))
```

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if `x` is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Bar states 4](../user manual/concepts/bar_states.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Libraries 7](../user manual/concepts/libraries.md) | [Libraries 8](../user manual/concepts/libraries.md) | [Non-standard charts data 9](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 10](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 11](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 12](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 13](../user manual/concepts/repainting.md) | [Repainting 14](../user manual/concepts/repainting.md) | [Sessions 15](../user manual/concepts/sessions.md) | [Sessions 16](../user manual/concepts/sessions.md) | [Strategies 17](../user manual/concepts/strategies.md) | [Strategies 18](../user manual/concepts/strategies.md) | [Strings 19](../user manual/concepts/strings.md) | [Strings 20](../user manual/concepts/strings.md) | [Time 21](built_in_variables.md#time) | [Time 22](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 23](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 24](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 25](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 26](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 27](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 28](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 29](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 30](../user manual/errors_and_warnings/RE10143.md) | [Alerts 31](../user manual/faq/alerts.md) | [Alerts 32](../user manual/faq/alerts.md) | [Data structures 33](../user manual/faq/data_structures.md) | [Data structures 34](../user manual/faq/data_structures.md) | [Functions 35](../user manual/faq/functions.md) | [Functions 36](../user manual/faq/functions.md) | [FAQ 37](../user manual/faq/general.md) | [FAQ 38](../user manual/faq/general.md) | [Indicators 39](../user manual/faq/indicators.md) | [Indicators 40](../user manual/faq/indicators.md) | [Other data and timeframes 41](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 42](../user manual/faq/other_data_and_timeframes.md) | [Programming 43](../user manual/faq/programming.md) | [Programming 44](../user manual/faq/programming.md) | [Strategies 45](../user manual/faq/strategies.md) | [Strategies 46](../user manual/faq/strategies.md) | [Strings and formatting 47](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 48](../user manual/faq/strings_and_formatting.md) | [Techniques 49](../user manual/faq/techniques.md) | [Techniques 50](../user manual/faq/techniques.md) | [Times, dates, and sessions 51](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 52](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 53](../user manual/faq/variables_and_operators.md) | [Variables and operators 54](../user manual/faq/variables_and_operators.md) | [Visuals 55](../user manual/faq/visuals.md) | [Visuals 56](../user manual/faq/visuals.md) | [Arrays 57](../user manual/language/arrays.md) | [Arrays 58](../user manual/language/arrays.md) | [Built-ins 59](../user manual/language/built_ins.md) | [Built-ins 60](../user manual/language/built_ins.md) | [Conditional structures 61](../user manual/language/conditional_structures.md) | [Conditional structures 62](../user manual/language/conditional_structures.md) | [Declaration statements 63](../user manual/language/declaration_statements.md) | [Declaration statements 64](../user manual/language/declaration_statements.md) | [Enums 65](../user manual/language/enums.md) | [Enums 66](../user manual/language/enums.md) | [Execution model 67](../user manual/language/execution_model.md) | [Execution model 68](../user manual/language/execution_model.md) | [Identifiers 69](../user manual/language/identifiers.md) | [Identifiers 70](../user manual/language/identifiers.md) | [Loops 71](../user manual/language/loops.md) | [Loops 72](../user manual/language/loops.md) | [Maps 73](../user manual/language/maps.md) | [Maps 74](../user manual/language/maps.md) | [Matrices 75](../user manual/language/matrices.md) | [Matrices 76](../user manual/language/matrices.md) | [Methods 77](../user manual/language/methods.md) | [Methods 78](../user manual/language/methods.md) | [Objects 79](../user manual/language/objects.md) | [Objects 80](../user manual/language/objects.md) | [Operators 81](../user manual/language/operators.md) | [Operators 82](../user manual/language/operators.md) | [Type system 83](../user manual/language/type_system.md) | [Type system 84](../user manual/language/type_system.md) | [User-defined functions 85](../user manual/language/user_defined_functions.md) | [User-defined functions 86](../user manual/language/user_defined_functions.md) | [Variable declarations 87](../user manual/language/variable_declarations.md) | [Variable declarations 88](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 89](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 3 90](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 91](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 92](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 93](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 94](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 95](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 96](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 97](../user manual/release_notes/release_notes.md) | [Release notes 98](../user manual/release_notes/release_notes.md) | [Backgrounds 99](../user manual/visuals/backgrounds.md) | [Backgrounds 100](../user manual/visuals/backgrounds.md) | [Bar coloring 101](../user manual/visuals/bar_coloring.md) | [Bar coloring 102](../user manual/visuals/bar_coloring.md) | [Bar plotting 103](../user manual/visuals/bar_plotting.md) | [Bar plotting 104](../user manual/visuals/bar_plotting.md) | [Colors 105](../user manual/visuals/colors.md) | [Colors 106](../user manual/visuals/colors.md) | [Fills 107](../user manual/visuals/fills.md) | [Fills 108](../user manual/visuals/fills.md) | [Lines and boxes 109](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 110](../user manual/visuals/lines_and_boxes.md) | [Overview 111](../user manual/visuals/overview.md) | [Overview 112](../user manual/visuals/overview.md) | [Plots 113](../user manual/visuals/plots.md) | [Plots 114](../user manual/visuals/plots.md) | [Tables 115](../user manual/visuals/tables.md) | [Tables 116](../user manual/visuals/tables.md) | [Text and shapes 117](../user manual/visuals/text_and_shapes.md) | [Text and shapes 118](../user manual/visuals/text_and_shapes.md) | [Debugging 119](../user manual/writing_scripts/debugging.md) | [Debugging 120](../user manual/writing_scripts/debugging.md) | [Limitations 121](../user manual/writing_scripts/limitations.md) | [Limitations 122](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 123](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 124](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 125](../user manual/writing_scripts/style_guide.md) | [Style guide 126](../user manual/writing_scripts/style_guide.md)  

References: [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), [fixnan()](#fixnan), [nz()](#nz)  



---

## nz()

6 overloads

Replaces [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) (undefined) values with either a type-specific default value or a specified replacement.

Syntax & Overloads

[```\\
nz(source, replacement) → simple color\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_nz-0) [```\\
nz(source, replacement) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_nz-1) [```\\
nz(source, replacement) → series color\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_nz-2) [```\\
nz(source, replacement) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_nz-3) [```\\
nz(source, replacement) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_nz-4) [```\\
nz(source, replacement) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_nz-5)

Arguments

source (simple color) The source series to process.

replacement (simple color) Optional. The value the function uses to replace [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values in the `source` series. The default depends on the `source` type: `0` for "int", `0.0` for "float", or `#00000000` for "color".

Example

```
//@version=6
indicator("nz", overlay=true)
plot(nz(ta.sma(close, 100)))
```

Returns

The value of `source` if it is not `na`. If the value of `source` is `na`, returns zero, or the `replacement` argument when one is used.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Time 3](built_in_variables.md#time) | [Functions 4](../user manual/faq/functions.md) | [FAQ 5](../user manual/faq/general.md) | [Strategies 6](../user manual/faq/strategies.md) | [Techniques 7](../user manual/faq/techniques.md) | [Arrays 8](../user manual/language/arrays.md) | [Operators 9](../user manual/language/operators.md) | [Type system 10](../user manual/language/type_system.md) | [Variable declarations 11](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 12](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 5 13](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 14](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 15](../user manual/release_notes/release_notes.md) | [Colors 16](../user manual/visuals/colors.md) | [Debugging 17](../user manual/writing_scripts/debugging.md)  

References: [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), [na()](built_in_variables.md#na), [fixnan()](#fixnan)  



---

## plot()

Plots a series of data on the chart.

Syntax

```
plot(series, title, color, linewidth, style, trackprice, histbase, offset, join, editable, show_last, display, format, precision, force_overlay, linestyle) → plot
```

Arguments

series (series int/float) Series of data to be plotted. Required argument.

title (const string) Title of the plot.

color (series color) Color of the plot. You can use constants like 'color=color.red' or 'color=#ff001a' as well as complex expressions like 'color = close >= open ? color.green : color.red'. Optional argument.

linewidth (input int) Width of the plotted line. Default value is 1. Not applicable to every style.

style (input plot_style) Type of plot. Possible values are: [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr). Default value is [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line).

trackprice (input bool) If true then a horizontal price line will be shown at the level of the last indicator value. Default is false.

histbase (input int/float) The price value used as the reference level when rendering plot with [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns) or [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area) style. Default is 0.0.

offset (simple int) Shifts the plot to the left or to the right on the given number of bars. Default is 0.

join (input bool) If true then plot points will be joined with line, applicable only to [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross) and [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles) styles. Default is false.

editable (input bool) If true then plot style will be editable in Format dialog. Default is true.

show_last (input int) Optional. The number of bars, counting backwards from the most recent bar, on which the function can draw.

display (input plot_display) Controls where the plot's information is displayed. Display options support addition and subtraction, meaning that using `display.all - display.status_line` will display the plot's information everywhere except in the script's status line. `display.price_scale + display.status_line` will display the plot only in the price scale and status line. When `display` arguments such as `display.price_scale` have user-controlled chart settings equivalents, the relevant plot information will only appear when all settings allow for it. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.pane](https://www.tradingview.com/pine-script-reference/v6/#const_display.pane), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.price_scale](https://www.tradingview.com/pine-script-reference/v6/#const_display.price_scale), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

format (input string) Determines whether the script formats the plot's values as prices, percentages, or volume values. The argument passed to this parameter supersedes the `format` parameter of the [indicator()](#indicator), and [strategy()](strategy.md#strategy) functions. Optional. The default is the `format` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function. Possible values: [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume).

precision (input int) The number of digits after the decimal point the plot's values show on the chart pane's y-axis, the script's status line, and the Data Window. Accepts a non-negative integer less than or equal to 16. The argument passed to this parameter supersedes the `precision` parameter of the [indicator()](#indicator) and [strategy()](strategy.md#strategy) functions. When the function's `format` parameter uses [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), the `precision` parameter will not affect the result, as the decimal precision rules defined by [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume) supersede other precision settings. Optional. The default is the `precision` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the plotted results will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

linestyle (input plot_line_style) Optional. A modifier for plot styles that display lines. It specifies whether the plotted line is solid ( [plot.linestyle_solid](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_solid)), dashed ( [plot.linestyle_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_dashed)), or dotted ( [plot.linestyle_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_dotted)). The modifier applies only when the function uses one of the following `style` arguments: [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), and [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area). The default is [plot.linestyle_solid](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_solid).

Example

```
//@version=6
indicator("plot")
plot(high+low, title='Title', color=color.new(#00ffaa, 70), linewidth=2, style=plot.style_area, offset=15, trackprice=true)

// You may fill the background between any two plots with a fill() function:
p1 = plot(open)
p2 = plot(close)
fill(p1, p2, color=color.new(color.green, 90))
```

Returns

A plot object, that can be used in [fill()](#fill)

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 8](../user manual/concepts/repainting.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Strategies 10](../user manual/concepts/strategies.md) | [Strings 11](../user manual/concepts/strings.md) | [Time 12](built_in_variables.md#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 13](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 14](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 15](../user manual/errors_and_warnings/RE10143.md) | [Alerts 16](../user manual/faq/alerts.md) | [Data structures 17](../user manual/faq/data_structures.md) | [Functions 18](../user manual/faq/functions.md) | [FAQ 19](../user manual/faq/general.md) | [Indicators 20](../user manual/faq/indicators.md) | [Other data and timeframes 21](../user manual/faq/other_data_and_timeframes.md) | [Programming 22](../user manual/faq/programming.md) | [Strategies 23](../user manual/faq/strategies.md) | [Strings and formatting 24](../user manual/faq/strings_and_formatting.md) | [Techniques 25](../user manual/faq/techniques.md) | [Times, dates, and sessions 26](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 27](../user manual/faq/variables_and_operators.md) | [Visuals 28](../user manual/faq/visuals.md) | [Arrays 29](../user manual/language/arrays.md) | [Built-ins 30](../user manual/language/built_ins.md) | [Conditional structures 31](../user manual/language/conditional_structures.md) | [Declaration statements 32](../user manual/language/declaration_statements.md) | [Enums 33](../user manual/language/enums.md) | [Execution model 34](../user manual/language/execution_model.md) | [Loops 35](../user manual/language/loops.md) | [Maps 36](../user manual/language/maps.md) | [Matrices 37](../user manual/language/matrices.md) | [Methods 38](../user manual/language/methods.md) | [Objects 39](../user manual/language/objects.md) | [Operators 40](../user manual/language/operators.md) | [Script structure 41](../user manual/language/script_structure.md) | [Type system 42](../user manual/language/type_system.md) | [User-defined functions 43](../user manual/language/user_defined_functions.md) | [Variable declarations 44](../user manual/language/variable_declarations.md) | [To Pine Script® version 2 45](../user manual/migration_guides/to_pine_version_2.md) | [To Pine Script® version 3 46](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 47](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 48](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 49](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 50](../user manual/primer/first_indicator.md) | [Next steps 51](../user manual/primer/next_steps.md) | [Release notes 52](../user manual/release_notes/release_notes.md) | [Backgrounds 53](../user manual/visuals/backgrounds.md) | [Bar plotting 54](../user manual/visuals/bar_plotting.md) | [Colors 55](../user manual/visuals/colors.md) | [Fills 56](../user manual/visuals/fills.md) | [Levels 57](../user manual/visuals/levels.md) | [Lines and boxes 58](../user manual/visuals/lines_and_boxes.md) | [Overview 59](../user manual/visuals/overview.md) | [Plots 60](../user manual/visuals/plots.md) | [Text and shapes 61](../user manual/visuals/text_and_shapes.md) | [Debugging 62](../user manual/writing_scripts/debugging.md) | [Limitations 63](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 64](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 65](../user manual/writing_scripts/style_guide.md)  

References: [plotshape()](#plotshape), [plotchar()](#plotchar), [plotarrow()](#plotarrow), [barcolor()](#barcolor), [bgcolor()](#bgcolor), [fill()](#fill)  



---

## plotarrow()

Plots up and down arrows on the chart. Up arrow is drawn at every indicator positive value, down arrow is drawn at every negative value. If indicator returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) then no arrow is drawn. Arrows has different height, the more absolute indicator value the longer arrow is drawn.

Syntax

```
plotarrow(series, title, colorup, colordown, offset, minheight, maxheight, editable, show_last, display, format, precision, force_overlay) → void
```

Arguments

series (series int/float) Series of data to be plotted as arrows. Required argument.

title (const string) Title of the plot.

colorup (series color) Color of the up arrows. Optional argument.

colordown (series color) Color of the down arrows. Optional argument.

offset (simple int) Shifts arrows to the left or to the right on the given number of bars. Default is 0.

minheight (input int) Minimal possible arrow height in pixels. Default is 5.

maxheight (input int) Maximum possible arrow height in pixels. Default is 100.

editable (input bool) If true then plotarrow style will be editable in Format dialog. Default is true.

show_last (input int) Optional. The number of bars, counting backwards from the most recent bar, on which the function can draw.

display (input plot_display) Controls where the plot's information is displayed. Display options support addition and subtraction, meaning that using `display.all - display.status_line` will display the plot's information everywhere except in the script's status line. `display.price_scale + display.status_line` will display the plot only in the price scale and status line. When `display` arguments such as `display.price_scale` have user-controlled chart settings equivalents, the relevant plot information will only appear when all settings allow for it. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.pane](https://www.tradingview.com/pine-script-reference/v6/#const_display.pane), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.price_scale](https://www.tradingview.com/pine-script-reference/v6/#const_display.price_scale), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

format (input string) Determines whether the script formats the plot's values as prices, percentages, or volume values. The argument passed to this parameter supersedes the `format` parameter of the [indicator()](#indicator), and [strategy()](strategy.md#strategy) functions. Optional. The default is the `format` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function. Possible values: [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume).

precision (input int) The number of digits after the decimal point the plot's values show on the chart pane's y-axis, the script's status line, and the Data Window. Accepts a non-negative integer less than or equal to 16. The argument passed to this parameter supersedes the `precision` parameter of the [indicator()](#indicator) and [strategy()](strategy.md#strategy) functions. When the function's `format` parameter uses [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), the `precision` parameter will not affect the result, as the decimal precision rules defined by [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume) supersede other precision settings. Optional. The default is the `precision` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the plotted results will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("plotarrow example", overlay=true)
codiff = close - open
plotarrow(codiff, colorup=color.new(color.teal,40), colordown=color.new(color.orange, 40))
```

Remarks

Use [plotarrow()](#plotarrow) function in conjunction with 'overlay=true' [indicator()](#indicator) parameter!

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Conditional structures 2](../user manual/language/conditional_structures.md) | [Type system 3](../user manual/language/type_system.md) | [User-defined functions 4](../user manual/language/user_defined_functions.md) | [To Pine Script® version 6 5](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 6](../user manual/release_notes/release_notes.md) | [Overview 7](../user manual/visuals/overview.md) | [Text and shapes 8](../user manual/visuals/text_and_shapes.md) | [Debugging 9](../user manual/writing_scripts/debugging.md) | [Limitations 10](../user manual/writing_scripts/limitations.md)  

References: [plot()](#plot), [plotshape()](#plotshape), [plotchar()](#plotchar), [barcolor()](#barcolor), [bgcolor()](#bgcolor)  



---

## plotbar()

Plots ohlc bars on the chart.

Syntax

```
plotbar(open, high, low, close, title, color, editable, show_last, display, format, precision, force_overlay) → void
```

Arguments

open (series int/float) Open series of data to be used as open values of bars. Required argument.

high (series int/float) High series of data to be used as high values of bars. Required argument.

low (series int/float) Low series of data to be used as low values of bars. Required argument.

close (series int/float) Close series of data to be used as close values of bars. Required argument.

title (const string) Title of the plotbar. Optional argument.

color (series color) Color of the ohlc bars. You can use constants like 'color=color.red' or 'color=#ff001a' as well as complex expressions like 'color = close >= open ? color.green : color.red'. Optional argument.

editable (input bool) If true then plotbar style will be editable in Format dialog. Default is true.

show_last (input int) Optional. The number of bars, counting backwards from the most recent bar, on which the function can draw.

display (input plot_display) Controls where the plot's information is displayed. Display options support addition and subtraction, meaning that using `display.all - display.status_line` will display the plot's information everywhere except in the script's status line. `display.price_scale + display.status_line` will display the plot only in the price scale and status line. When `display` arguments such as `display.price_scale` have user-controlled chart settings equivalents, the relevant plot information will only appear when all settings allow for it. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.pane](https://www.tradingview.com/pine-script-reference/v6/#const_display.pane), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.price_scale](https://www.tradingview.com/pine-script-reference/v6/#const_display.price_scale), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

format (input string) Determines whether the script formats the plot's values as prices, percentages, or volume values. The argument passed to this parameter supersedes the `format` parameter of the [indicator()](#indicator), and [strategy()](strategy.md#strategy) functions. Optional. The default is the `format` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function. Possible values: [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume).

precision (input int) The number of digits after the decimal point the plot's values show on the chart pane's y-axis, the script's status line, and the Data Window. Accepts a non-negative integer less than or equal to 16. The argument passed to this parameter supersedes the `precision` parameter of the [indicator()](#indicator) and [strategy()](strategy.md#strategy) functions. When the function's `format` parameter uses [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), the `precision` parameter will not affect the result, as the decimal precision rules defined by [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume) supersede other precision settings. Optional. The default is the `precision` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the plotted results will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("plotbar example", overlay=true)
plotbar(open, high, low, close, title='Title', color = open < close ? color.green : color.red)
```

Remarks

Even if one value of open, high, low or close equal NaN then bar no draw.

The maximal value of open, high, low or close will be set as 'high', and the minimal value will be set as 'low'.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Built-ins 2](../user manual/language/built_ins.md) | [Conditional structures 3](../user manual/language/conditional_structures.md) | [Type system 4](../user manual/language/type_system.md) | [User-defined functions 5](../user manual/language/user_defined_functions.md) | [Release notes 6](../user manual/release_notes/release_notes.md) | [Bar plotting 7](../user manual/visuals/bar_plotting.md) | [Overview 8](../user manual/visuals/overview.md) | [Limitations 9](../user manual/writing_scripts/limitations.md)  

References: [plotcandle()](#plotcandle)  



---

## plotcandle()

Plots candles on the chart.

Syntax

```
plotcandle(open, high, low, close, title, color, wickcolor, editable, show_last, bordercolor, display, format, precision, force_overlay) → void
```

Arguments

open (series int/float) Open series of data to be used as open values of candles. Required argument.

high (series int/float) High series of data to be used as high values of candles. Required argument.

low (series int/float) Low series of data to be used as low values of candles. Required argument.

close (series int/float) Close series of data to be used as close values of candles. Required argument.

title (const string) Title of the plotcandles. Optional argument.

color (series color) Color of the candles. You can use constants like 'color=color.red' or 'color=#ff001a' as well as complex expressions like 'color = close >= open ? color.green : color.red'. Optional argument.

wickcolor (series color) The color of the wick of candles. An optional argument.

editable (input bool) If true then plotcandle style will be editable in Format dialog. Default is true.

show_last (input int) Optional. The number of bars, counting backwards from the most recent bar, on which the function can draw.

bordercolor (series color) The border color of candles. An optional argument.

display (input plot_display) Controls where the plot's information is displayed. Display options support addition and subtraction, meaning that using `display.all - display.status_line` will display the plot's information everywhere except in the script's status line. `display.price_scale + display.status_line` will display the plot only in the price scale and status line. When `display` arguments such as `display.price_scale` have user-controlled chart settings equivalents, the relevant plot information will only appear when all settings allow for it. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.pane](https://www.tradingview.com/pine-script-reference/v6/#const_display.pane), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.price_scale](https://www.tradingview.com/pine-script-reference/v6/#const_display.price_scale), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

format (input string) Determines whether the script formats the plot's values as prices, percentages, or volume values. The argument passed to this parameter supersedes the `format` parameter of the [indicator()](#indicator), and [strategy()](strategy.md#strategy) functions. Optional. The default is the `format` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function. Possible values: [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume).

precision (input int) The number of digits after the decimal point the plot's values show on the chart pane's y-axis, the script's status line, and the Data Window. Accepts a non-negative integer less than or equal to 16. The argument passed to this parameter supersedes the `precision` parameter of the [indicator()](#indicator) and [strategy()](strategy.md#strategy) functions. When the function's `format` parameter uses [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), the `precision` parameter will not affect the result, as the decimal precision rules defined by [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume) supersede other precision settings. Optional. The default is the `precision` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the plotted results will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("plotcandle example", overlay=true)
plotcandle(open, high, low, close, title='Title', color = open < close ? color.green : color.red, wickcolor=color.black)
```

Remarks

Even if one value of open, high, low or close equal NaN then bar no draw.

The maximal value of open, high, low or close will be set as 'high', and the minimal value will be set as 'low'.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Non-standard charts data 2](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strings 4](../user manual/concepts/strings.md) | [Visuals 5](../user manual/faq/visuals.md) | [Built-ins 6](../user manual/language/built_ins.md) | [Conditional structures 7](../user manual/language/conditional_structures.md) | [Execution model 8](../user manual/language/execution_model.md) | [Maps 9](../user manual/language/maps.md) | [Type system 10](../user manual/language/type_system.md) | [User-defined functions 11](../user manual/language/user_defined_functions.md) | [Release notes 12](../user manual/release_notes/release_notes.md) | [Bar plotting 13](../user manual/visuals/bar_plotting.md) | [Colors 14](../user manual/visuals/colors.md) | [Overview 15](../user manual/visuals/overview.md) | [Limitations 16](../user manual/writing_scripts/limitations.md)  

References: [plotbar()](#plotbar)  



---

## plotchar()

Plots visual shapes using any given one Unicode character on the chart.

Syntax

```
plotchar(series, title, char, location, color, offset, text, textcolor, editable, size, show_last, display, format, precision, force_overlay) → void
```

Arguments

series (series int/float/bool) Series of data to be plotted as shapes. Series is treated as a series of boolean values for all location values except [location.absolute](https://www.tradingview.com/pine-script-reference/v6/#const_location.absolute). Required argument.

title (const string) Title of the plot.

char (input string) Character to use as a visual shape.

location (input string) Location of shapes on the chart. Possible values are: [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar), [location.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_location.belowbar), [location.top](https://www.tradingview.com/pine-script-reference/v6/#const_location.top), [location.bottom](https://www.tradingview.com/pine-script-reference/v6/#const_location.bottom), [location.absolute](https://www.tradingview.com/pine-script-reference/v6/#const_location.absolute). Default value is [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar).

color (series color) Color of the shapes. You can use constants like 'color=color.red' or 'color=#ff001a' as well as complex expressions like 'color = close >= open ? color.green : color.red'. Optional argument.

offset (simple int) Shifts shapes to the left or to the right on the given number of bars. Default is 0.

text (const string) Text to display with the shape. You can use multiline text, to separate lines use '\\n' escape sequence. Example: 'line one\\nline two'.

textcolor (series color) Color of the text. You can use constants like 'textcolor=color.red' or 'textcolor=#ff001a' as well as complex expressions like 'textcolor = close >= open ? color.green : color.red'. Optional argument.

editable (input bool) If true then plotchar style will be editable in Format dialog. Default is true.

size (const string) Size of characters on the chart. Possible values are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge). Default is [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto).

show_last (input int) Optional. The number of bars, counting backwards from the most recent bar, on which the function can draw.

display (input plot_display) Controls where the plot's information is displayed. Display options support addition and subtraction, meaning that using `display.all - display.status_line` will display the plot's information everywhere except in the script's status line. `display.price_scale + display.status_line` will display the plot only in the price scale and status line. When `display` arguments such as `display.price_scale` have user-controlled chart settings equivalents, the relevant plot information will only appear when all settings allow for it. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.pane](https://www.tradingview.com/pine-script-reference/v6/#const_display.pane), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.price_scale](https://www.tradingview.com/pine-script-reference/v6/#const_display.price_scale), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

format (input string) Determines whether the script formats the plot's values as prices, percentages, or volume values. The argument passed to this parameter supersedes the `format` parameter of the [indicator()](#indicator), and [strategy()](strategy.md#strategy) functions. Optional. The default is the `format` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function. Possible values: [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume).

precision (input int) The number of digits after the decimal point the plot's values show on the chart pane's y-axis, the script's status line, and the Data Window. Accepts a non-negative integer less than or equal to 16. The argument passed to this parameter supersedes the `precision` parameter of the [indicator()](#indicator) and [strategy()](strategy.md#strategy) functions. When the function's `format` parameter uses [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), the `precision` parameter will not affect the result, as the decimal precision rules defined by [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume) supersede other precision settings. Optional. The default is the `precision` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the plotted results will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("plotchar example", overlay=true)
data = close >= open
plotchar(data, char='❄')
```

Remarks

Use [plotchar()](#plotchar) function in conjunction with 'overlay=true' [indicator()](#indicator) parameter!

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Alerts 4](../user manual/faq/alerts.md) | [FAQ 5](../user manual/faq/general.md) | [Strategies 6](../user manual/faq/strategies.md) | [Strings and formatting 7](../user manual/faq/strings_and_formatting.md) | [Techniques 8](../user manual/faq/techniques.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 10](../user manual/faq/variables_and_operators.md) | [Visuals 11](../user manual/faq/visuals.md) | [Arrays 12](../user manual/language/arrays.md) | [Built-ins 13](../user manual/language/built_ins.md) | [Conditional structures 14](../user manual/language/conditional_structures.md) | [Type system 15](../user manual/language/type_system.md) | [User-defined functions 16](../user manual/language/user_defined_functions.md) | [To Pine Script® version 6 17](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 18](../user manual/release_notes/release_notes.md) | [Overview 19](../user manual/visuals/overview.md) | [Plots 20](../user manual/visuals/plots.md) | [Text and shapes 21](../user manual/visuals/text_and_shapes.md) | [Debugging 22](../user manual/writing_scripts/debugging.md) | [Limitations 23](../user manual/writing_scripts/limitations.md)  

References: [plot()](#plot), [plotshape()](#plotshape), [plotarrow()](#plotarrow), [barcolor()](#barcolor), [bgcolor()](#bgcolor)  



---

## plotshape()

Plots visual shapes on the chart.

Syntax

```
plotshape(series, title, style, location, color, offset, text, textcolor, editable, size, show_last, display, format, precision, force_overlay) → void
```

Arguments

series (series int/float/bool) Series of data to be plotted as shapes. Series is treated as a series of boolean values for all location values except [location.absolute](https://www.tradingview.com/pine-script-reference/v6/#const_location.absolute). Required argument.

title (const string) Title of the plot.

style (input string) Type of plot. Possible values are: [shape.xcross](https://www.tradingview.com/pine-script-reference/v6/#const_shape.xcross), [shape.cross](https://www.tradingview.com/pine-script-reference/v6/#const_shape.cross), [shape.triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_shape.triangleup), [shape.triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_shape.triangledown), [shape.flag](https://www.tradingview.com/pine-script-reference/v6/#const_shape.flag), [shape.circle](https://www.tradingview.com/pine-script-reference/v6/#const_shape.circle), [shape.arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_shape.arrowup), [shape.arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_shape.arrowdown), [shape.labelup](https://www.tradingview.com/pine-script-reference/v6/#const_shape.labelup), [shape.labeldown](https://www.tradingview.com/pine-script-reference/v6/#const_shape.labeldown), [shape.square](https://www.tradingview.com/pine-script-reference/v6/#const_shape.square), [shape.diamond](https://www.tradingview.com/pine-script-reference/v6/#const_shape.diamond). Default value is [shape.xcross](https://www.tradingview.com/pine-script-reference/v6/#const_shape.xcross).

location (input string) Location of shapes on the chart. Possible values are: [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar), [location.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_location.belowbar), [location.top](https://www.tradingview.com/pine-script-reference/v6/#const_location.top), [location.bottom](https://www.tradingview.com/pine-script-reference/v6/#const_location.bottom), [location.absolute](https://www.tradingview.com/pine-script-reference/v6/#const_location.absolute). Default value is [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar).

color (series color) Color of the shapes. You can use constants like 'color=color.red' or 'color=#ff001a' as well as complex expressions like 'color = close >= open ? color.green : color.red'. Optional argument.

offset (simple int) Shifts shapes to the left or to the right on the given number of bars. Default is 0.

text (const string) Text to display with the shape. You can use multiline text, to separate lines use '\\n' escape sequence. Example: 'line one\\nline two'.

textcolor (series color) Color of the text. You can use constants like 'textcolor=color.red' or 'textcolor=#ff001a' as well as complex expressions like 'textcolor = close >= open ? color.green : color.red'. Optional argument.

editable (input bool) If true then plotshape style will be editable in Format dialog. Default is true.

size (const string) Size of shapes on the chart. Possible values are: [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge). Default is [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto).

show_last (input int) Optional. The number of bars, counting backwards from the most recent bar, on which the function can draw.

display (input plot_display) Controls where the plot's information is displayed. Display options support addition and subtraction, meaning that using `display.all - display.status_line` will display the plot's information everywhere except in the script's status line. `display.price_scale + display.status_line` will display the plot only in the price scale and status line. When `display` arguments such as `display.price_scale` have user-controlled chart settings equivalents, the relevant plot information will only appear when all settings allow for it. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.pane](https://www.tradingview.com/pine-script-reference/v6/#const_display.pane), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.price_scale](https://www.tradingview.com/pine-script-reference/v6/#const_display.price_scale), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

format (input string) Determines whether the script formats the plot's values as prices, percentages, or volume values. The argument passed to this parameter supersedes the `format` parameter of the [indicator()](#indicator), and [strategy()](strategy.md#strategy) functions. Optional. The default is the `format` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function. Possible values: [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume).

precision (input int) The number of digits after the decimal point the plot's values show on the chart pane's y-axis, the script's status line, and the Data Window. Accepts a non-negative integer less than or equal to 16. The argument passed to this parameter supersedes the `precision` parameter of the [indicator()](#indicator) and [strategy()](strategy.md#strategy) functions. When the function's `format` parameter uses [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), the `precision` parameter will not affect the result, as the decimal precision rules defined by [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume) supersede other precision settings. Optional. The default is the `precision` value used by the [indicator()](#indicator)/ [strategy()](strategy.md#strategy) function.

force_overlay (const bool) If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the plotted results will display on the main chart pane, even when the script occupies a separate pane. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("plotshape example 1", overlay=true)
data = close >= open
plotshape(data, style=shape.xcross)
```

Remarks

Use [plotshape()](#plotshape) function in conjunction with 'overlay=true' [indicator()](#indicator) parameter!

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Time 4](built_in_variables.md#time) | [Alerts 5](../user manual/faq/alerts.md) | [FAQ 6](../user manual/faq/general.md) | [Indicators 7](../user manual/faq/indicators.md) | [Strategies 8](../user manual/faq/strategies.md) | [Strings and formatting 9](../user manual/faq/strings_and_formatting.md) | [Techniques 10](../user manual/faq/techniques.md) | [Times, dates, and sessions 11](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 12](../user manual/language/built_ins.md) | [Conditional structures 13](../user manual/language/conditional_structures.md) | [Declaration statements 14](../user manual/language/declaration_statements.md) | [Script structure 15](../user manual/language/script_structure.md) | [Type system 16](../user manual/language/type_system.md) | [User-defined functions 17](../user manual/language/user_defined_functions.md) | [To Pine Script® version 6 18](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 19](../user manual/release_notes/release_notes.md) | [Overview 20](../user manual/visuals/overview.md) | [Text and shapes 21](../user manual/visuals/text_and_shapes.md) | [Debugging 22](../user manual/writing_scripts/debugging.md) | [Limitations 23](../user manual/writing_scripts/limitations.md)  

References: [plot()](#plot), [plotchar()](#plotchar), [plotarrow()](#plotarrow), [barcolor()](#barcolor), [bgcolor()](#bgcolor)  



---

## runtime.error()

When called, causes a runtime error with the error message specified in the `message` argument.

Syntax

```
runtime.error(message) → void
```

Arguments

message (series string) Error message.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 4](../user manual/concepts/repainting.md) | [Strategies 5](../user manual/concepts/strategies.md) | [Strings 6](../user manual/concepts/strings.md) | [Timeframes 7](../user manual/concepts/timeframes.md) | [Overview 8](../user manual/errors_and_warnings/overview.md) | [Other data and timeframes 9](../user manual/faq/other_data_and_timeframes.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Conditional structures 11](../user manual/language/conditional_structures.md) | [Declaration statements 12](../user manual/language/declaration_statements.md) | [Execution model 13](../user manual/language/execution_model.md) | [User-defined functions 14](../user manual/language/user_defined_functions.md) | [Release notes 15](../user manual/release_notes/release_notes.md) | [Profiling and optimization 16](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 17](../user manual/writing_scripts/publishing.md)  



---

## second()

Syntax

```
second(time, timezone) → series int
```

Arguments

time (series int) UNIX time in milliseconds.

timezone (series string) Allows adjusting the returned value to a time zone specified in either UTC/GMT notation (e.g., "UTC-5", "GMT+0530") or as an IANA time zone database name (e.g., "America/New_York"). Optional. The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Returns

Second (in exchange timezone) for provided UNIX time.

Remarks

UNIX time is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Libraries 7](../user manual/concepts/libraries.md) | [Libraries 8](../user manual/concepts/libraries.md) | [Other timeframes and data 9](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 10](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 11](../user manual/concepts/repainting.md) | [Repainting 12](../user manual/concepts/repainting.md) | [Strategies 13](../user manual/concepts/strategies.md) | [Strategies 14](../user manual/concepts/strategies.md) | [Strings 15](../user manual/concepts/strings.md) | [Strings 16](../user manual/concepts/strings.md) | [Time 17](built_in_variables.md#time) | [Time 18](built_in_variables.md#time) | [Timeframes 19](../user manual/concepts/timeframes.md) | [Timeframes 20](../user manual/concepts/timeframes.md) | [Memory limits exceeded 21](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 22](../user manual/errors_and_warnings/RE10139.md) | [Data structures 23](../user manual/faq/data_structures.md) | [Data structures 24](../user manual/faq/data_structures.md) | [Strategies 25](../user manual/faq/strategies.md) | [Strategies 26](../user manual/faq/strategies.md) | [Times, dates, and sessions 27](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 28](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 29](../user manual/faq/variables_and_operators.md) | [Variables and operators 30](../user manual/faq/variables_and_operators.md) | [Visuals 31](../user manual/faq/visuals.md) | [Visuals 32](../user manual/faq/visuals.md) | [Arrays 33](../user manual/language/arrays.md) | [Arrays 34](../user manual/language/arrays.md) | [Conditional structures 35](../user manual/language/conditional_structures.md) | [Conditional structures 36](../user manual/language/conditional_structures.md) | [Execution model 37](../user manual/language/execution_model.md) | [Execution model 38](../user manual/language/execution_model.md) | [Loops 39](../user manual/language/loops.md) | [Loops 40](../user manual/language/loops.md) | [Maps 41](../user manual/language/maps.md) | [Maps 42](../user manual/language/maps.md) | [Matrices 43](../user manual/language/matrices.md) | [Matrices 44](../user manual/language/matrices.md) | [Objects 45](../user manual/language/objects.md) | [Objects 46](../user manual/language/objects.md) | [Operators 47](../user manual/language/operators.md) | [Operators 48](../user manual/language/operators.md) | [Script structure 49](../user manual/language/script_structure.md) | [Script structure 50](../user manual/language/script_structure.md) | [Type system 51](../user manual/language/type_system.md) | [Type system 52](../user manual/language/type_system.md) | [User-defined functions 53](../user manual/language/user_defined_functions.md) | [User-defined functions 54](../user manual/language/user_defined_functions.md) | [Variable declarations 55](../user manual/language/variable_declarations.md) | [Variable declarations 56](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 57](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 58](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 59](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 60](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 61](../user manual/primer/first_indicator.md) | [First indicator 62](../user manual/primer/first_indicator.md) | [Release notes 63](../user manual/release_notes/release_notes.md) | [Release notes 64](../user manual/release_notes/release_notes.md) | [Backgrounds 65](../user manual/visuals/backgrounds.md) | [Backgrounds 66](../user manual/visuals/backgrounds.md) | [Bar plotting 67](../user manual/visuals/bar_plotting.md) | [Bar plotting 68](../user manual/visuals/bar_plotting.md) | [Fills 69](../user manual/visuals/fills.md) | [Fills 70](../user manual/visuals/fills.md) | [Levels 71](../user manual/visuals/levels.md) | [Levels 72](../user manual/visuals/levels.md) | [Lines and boxes 73](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 74](../user manual/visuals/lines_and_boxes.md) | [Plots 75](../user manual/visuals/plots.md) | [Plots 76](../user manual/visuals/plots.md) | [Tables 77](../user manual/visuals/tables.md) | [Tables 78](../user manual/visuals/tables.md) | [Text and shapes 79](../user manual/visuals/text_and_shapes.md) | [Text and shapes 80](../user manual/visuals/text_and_shapes.md) | [Debugging 81](../user manual/writing_scripts/debugging.md) | [Debugging 82](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 83](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 84](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 85](../user manual/writing_scripts/publishing.md) | [Publishing scripts 86](../user manual/writing_scripts/publishing.md)  

References: [second](https://www.tradingview.com/pine-script-reference/v6/#var_second), [time()](built_in_variables.md#time), [year()](built_in_variables.md#year), [month()](built_in_variables.md#month), [dayofmonth()](built_in_variables.md#dayofmonth), [dayofweek()](built_in_variables.md#dayofweek), [hour()](built_in_variables.md#hour), [minute()](built_in_variables.md#minute)  



---

## string()

4 overloads

Casts na to string

Syntax & Overloads

[```\\
string(x) → const string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_string-0) [```\\
string(x) → input string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_string-1) [```\\
string(x) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_string-2) [```\\
string(x) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_string-3)

Arguments

x (const string) The value to convert to the specified type, usually [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

The value of the argument after casting to string.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Bar states 5](../user manual/concepts/bar_states.md) | [Bar states 6](../user manual/concepts/bar_states.md) | [Chart information 7](../user manual/concepts/chart_information.md) | [Chart information 8](../user manual/concepts/chart_information.md) | [Inputs 9](../user manual/concepts/inputs.md) | [Inputs 10](../user manual/concepts/inputs.md) | [Libraries 11](../user manual/concepts/libraries.md) | [Libraries 12](../user manual/concepts/libraries.md) | [Other timeframes and data 13](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 14](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 15](../user manual/concepts/repainting.md) | [Repainting 16](../user manual/concepts/repainting.md) | [Sessions 17](../user manual/concepts/sessions.md) | [Sessions 18](../user manual/concepts/sessions.md) | [Strategies 19](../user manual/concepts/strategies.md) | [Strategies 20](../user manual/concepts/strategies.md) | [Strings 21](../user manual/concepts/strings.md) | [Strings 22](../user manual/concepts/strings.md) | [Time 23](built_in_variables.md#time) | [Time 24](built_in_variables.md#time) | [Timeframes 25](../user manual/concepts/timeframes.md) | [Timeframes 26](../user manual/concepts/timeframes.md) | [Alerts 27](../user manual/faq/alerts.md) | [Alerts 28](../user manual/faq/alerts.md) | [Data structures 29](../user manual/faq/data_structures.md) | [Data structures 30](../user manual/faq/data_structures.md) | [Functions 31](../user manual/faq/functions.md) | [Functions 32](../user manual/faq/functions.md) | [Indicators 33](../user manual/faq/indicators.md) | [Indicators 34](../user manual/faq/indicators.md) | [Other data and timeframes 35](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 36](../user manual/faq/other_data_and_timeframes.md) | [Programming 37](../user manual/faq/programming.md) | [Programming 38](../user manual/faq/programming.md) | [Strategies 39](../user manual/faq/strategies.md) | [Strategies 40](../user manual/faq/strategies.md) | [Strings and formatting 41](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 42](../user manual/faq/strings_and_formatting.md) | [Techniques 43](../user manual/faq/techniques.md) | [Techniques 44](../user manual/faq/techniques.md) | [Times, dates, and sessions 45](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 46](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 47](../user manual/faq/variables_and_operators.md) | [Variables and operators 48](../user manual/faq/variables_and_operators.md) | [Visuals 49](../user manual/faq/visuals.md) | [Visuals 50](../user manual/faq/visuals.md) | [Arrays 51](../user manual/language/arrays.md) | [Arrays 52](../user manual/language/arrays.md) | [Conditional structures 53](../user manual/language/conditional_structures.md) | [Conditional structures 54](../user manual/language/conditional_structures.md) | [Declaration statements 55](../user manual/language/declaration_statements.md) | [Declaration statements 56](../user manual/language/declaration_statements.md) | [Enums 57](../user manual/language/enums.md) | [Enums 58](../user manual/language/enums.md) | [Execution model 59](../user manual/language/execution_model.md) | [Execution model 60](../user manual/language/execution_model.md) | [Loops 61](../user manual/language/loops.md) | [Loops 62](../user manual/language/loops.md) | [Maps 63](../user manual/language/maps.md) | [Maps 64](../user manual/language/maps.md) | [Matrices 65](../user manual/language/matrices.md) | [Matrices 66](../user manual/language/matrices.md) | [Methods 67](../user manual/language/methods.md) | [Methods 68](../user manual/language/methods.md) | [Objects 69](../user manual/language/objects.md) | [Objects 70](../user manual/language/objects.md) | [Operators 71](../user manual/language/operators.md) | [Operators 72](../user manual/language/operators.md) | [Script structure 73](../user manual/language/script_structure.md) | [Script structure 74](../user manual/language/script_structure.md) | [Type system 75](../user manual/language/type_system.md) | [Type system 76](../user manual/language/type_system.md) | [User-defined functions 77](../user manual/language/user_defined_functions.md) | [User-defined functions 78](../user manual/language/user_defined_functions.md) | [Variable declarations 79](../user manual/language/variable_declarations.md) | [Variable declarations 80](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 81](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 82](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 83](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 84](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 85](../user manual/primer/first_indicator.md) | [First indicator 86](../user manual/primer/first_indicator.md) | [Release notes 87](../user manual/release_notes/release_notes.md) | [Release notes 88](../user manual/release_notes/release_notes.md) | [Lines and boxes 89](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 90](../user manual/visuals/lines_and_boxes.md) | [Overview 91](../user manual/visuals/overview.md) | [Overview 92](../user manual/visuals/overview.md) | [Plots 93](../user manual/visuals/plots.md) | [Plots 94](../user manual/visuals/plots.md) | [Tables 95](../user manual/visuals/tables.md) | [Tables 96](../user manual/visuals/tables.md) | [Text and shapes 97](../user manual/visuals/text_and_shapes.md) | [Text and shapes 98](../user manual/visuals/text_and_shapes.md) | [Debugging 99](../user manual/writing_scripts/debugging.md) | [Debugging 100](../user manual/writing_scripts/debugging.md) | [Limitations 101](../user manual/writing_scripts/limitations.md) | [Limitations 102](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 103](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 104](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 105](../user manual/writing_scripts/style_guide.md) | [Style guide 106](../user manual/writing_scripts/style_guide.md)  

References: [float()](types.md#float), [int()](types.md#int), [bool()](types.md#bool), [color()](color.md#color), [line()](line.md#line), [label()](types.md#label)  



---

## time()

2 overloads

Returns the opening UNIX timestamp for the specified timeframe and session, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the time point is outside the session.

Syntax & Overloads

[```\\
time(timeframe, session, bars_back, timeframe_bars_back) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_time-0) [```\\
time(timeframe, session, timezone, bars_back, timeframe_bars_back) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_time-1)

Arguments

timeframe (series string) The timeframe of the timestamp calculation. If the value is an empty string, the function uses the script's main timeframe.

session (series string) Optional. The [session string](https://www.tradingview.com/pine-script-docs/concepts/sessions/#creating-time-based-sessions) for filtering times. The function returns a timestamp if the time is in the specified session, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the time is outside the session. If the argument is an empty string, the function uses the default, which is the symbol's session.

bars_back (series int) Optional. The bar offset on the script's main timeframe. If the value is positive, the function finds the bar that is N bars before the current bar on the main timeframe, then retrieves the timestamp of the corresponding bar on the timeframe specified by the `timeframe` argument. If the value is a negative number from -1 to -500, the function calculates the expected timestamp of the `timeframe` bar corresponding to N bars after the current bar on the main timeframe. The default is 0.

timeframe_bars_back (series int) Optional. The additional bar offset on the timeframe specified by the `timeframe` argument. If the value is positive, the function retrieves the timestamp of the bar that is N `timeframe` bars before the one corresponding to the `bars_back` offset. If the value is a negative number from -1 to -500, the function calculates the expected timestamp of the `timeframe` bar that is N `timeframe` bars after the one corresponding to the `bars_back` offset. The default is 0.

Example

```
//@version=6
indicator("Time", overlay=true)
// Try this on chart AAPL,1
timeinrange(res, sess) => not na(time(res, sess, "America/New_York")) ? 1 : 0
plot(timeinrange("1", "1300-1400"), color=color.red)

// This plots 1.0 at every start of 10 minute bar on a 1 minute chart:
newbar(res) => ta.change(time(res)) == 0 ? 0 : 1
plot(newbar("10"))
```

While setting up a session you can specify not just the hours and minutes but also the days of the week that will be included in that session.

If the days aren't specified, the session is considered to have been set from Sunday (1) to Saturday (7), i.e. "1100-2000" is the same as "1100-1200:1234567".

You can change that by specifying the days. For example, on a symbol that is traded seven days a week with the 24-hour trading session the following script will not color Saturdays and Sundays:

Example

```
//@version=6
indicator("Time", overlay=true)
t1 = time(timeframe.period, "0000-0000:23456")
bgcolor(not na(t1) ? color.new(color.blue, 90) : na)
```

One `session` argument can include several different sessions, separated by commas. For example, the following script will highlight the bars from 10:00 to 11:00 and from 14:00 to 15:00 (workdays only):

Example

```
//@version=6
indicator("Time", overlay=true)
t1 = time(timeframe.period, "1000-1100,1400-1500:23456")
bgcolor(not na(t1) ? color.new(color.blue, 90) : na)
```

Returns

The opening UNIX timestamp.

Remarks

UNIX time is a standardized date and time representation that measures the number of non-leap seconds elapsed since January 1, 1970 at 00:00:00 UTC. Pine Script expresses UNIX time values in milliseconds. See the [UNIX timestamps](https://www.tradingview.com/pine-script-docs/concepts/time/#unix-timestamps) section of the User Manual's [Time](https://www.tradingview.com/pine-script-docs/concepts/time/#time) page to learn more.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Bar states 5](../user manual/concepts/bar_states.md) | [Bar states 6](../user manual/concepts/bar_states.md) | [Chart information 7](../user manual/concepts/chart_information.md) | [Chart information 8](../user manual/concepts/chart_information.md) | [Inputs 9](../user manual/concepts/inputs.md) | [Inputs 10](../user manual/concepts/inputs.md) | [Libraries 11](../user manual/concepts/libraries.md) | [Libraries 12](../user manual/concepts/libraries.md) | [Non-standard charts data 13](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 14](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 15](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 16](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 17](../user manual/concepts/repainting.md) | [Repainting 18](../user manual/concepts/repainting.md) | [Sessions 19](../user manual/concepts/sessions.md) | [Sessions 20](../user manual/concepts/sessions.md) | [Strategies 21](../user manual/concepts/strategies.md) | [Strategies 22](../user manual/concepts/strategies.md) | [Strings 23](../user manual/concepts/strings.md) | [Strings 24](../user manual/concepts/strings.md) | [Time 25](built_in_variables.md#time) | [Time 26](built_in_variables.md#time) | [Timeframes 27](../user manual/concepts/timeframes.md) | [Timeframes 28](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 29](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 30](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 31](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 32](../user manual/errors_and_warnings/CW10003.md) | [Overview 33](../user manual/errors_and_warnings/overview.md) | [Overview 34](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 35](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 36](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 37](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 38](../user manual/errors_and_warnings/RE10143.md) | [Alerts 39](../user manual/faq/alerts.md) | [Alerts 40](../user manual/faq/alerts.md) | [Data structures 41](../user manual/faq/data_structures.md) | [Data structures 42](../user manual/faq/data_structures.md) | [Functions 43](../user manual/faq/functions.md) | [Functions 44](../user manual/faq/functions.md) | [FAQ 45](../user manual/faq/general.md) | [FAQ 46](../user manual/faq/general.md) | [Indicators 47](../user manual/faq/indicators.md) | [Indicators 48](../user manual/faq/indicators.md) | [Other data and timeframes 49](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 50](../user manual/faq/other_data_and_timeframes.md) | [Strategies 51](../user manual/faq/strategies.md) | [Strategies 52](../user manual/faq/strategies.md) | [Techniques 53](../user manual/faq/techniques.md) | [Techniques 54](../user manual/faq/techniques.md) | [Times, dates, and sessions 55](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 56](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 57](../user manual/faq/variables_and_operators.md) | [Variables and operators 58](../user manual/faq/variables_and_operators.md) | [Visuals 59](../user manual/faq/visuals.md) | [Visuals 60](../user manual/faq/visuals.md) | [Arrays 61](../user manual/language/arrays.md) | [Arrays 62](../user manual/language/arrays.md) | [Built-ins 63](../user manual/language/built_ins.md) | [Built-ins 64](../user manual/language/built_ins.md) | [Conditional structures 65](../user manual/language/conditional_structures.md) | [Conditional structures 66](../user manual/language/conditional_structures.md) | [Declaration statements 67](../user manual/language/declaration_statements.md) | [Declaration statements 68](../user manual/language/declaration_statements.md) | [Execution model 69](../user manual/language/execution_model.md) | [Execution model 70](../user manual/language/execution_model.md) | [Loops 71](../user manual/language/loops.md) | [Loops 72](../user manual/language/loops.md) | [Objects 73](../user manual/language/objects.md) | [Objects 74](../user manual/language/objects.md) | [Operators 75](../user manual/language/operators.md) | [Operators 76](../user manual/language/operators.md) | [Type system 77](../user manual/language/type_system.md) | [Type system 78](../user manual/language/type_system.md) | [User-defined functions 79](../user manual/language/user_defined_functions.md) | [User-defined functions 80](../user manual/language/user_defined_functions.md) | [Variable declarations 81](../user manual/language/variable_declarations.md) | [Variable declarations 82](../user manual/language/variable_declarations.md) | [To Pine Script® version 4 83](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 84](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 85](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 86](../user manual/migration_guides/to_pine_version_5.md) | [First steps 87](../user manual/primer/first_steps.md) | [First steps 88](../user manual/primer/first_steps.md) | [Next steps 89](../user manual/primer/next_steps.md) | [Next steps 90](../user manual/primer/next_steps.md) | [Release notes 91](../user manual/release_notes/release_notes.md) | [Release notes 92](../user manual/release_notes/release_notes.md) | [Backgrounds 93](../user manual/visuals/backgrounds.md) | [Backgrounds 94](../user manual/visuals/backgrounds.md) | [Colors 95](../user manual/visuals/colors.md) | [Colors 96](../user manual/visuals/colors.md) | [Fills 97](../user manual/visuals/fills.md) | [Fills 98](../user manual/visuals/fills.md) | [Lines and boxes 99](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 100](../user manual/visuals/lines_and_boxes.md) | [Overview 101](../user manual/visuals/overview.md) | [Overview 102](../user manual/visuals/overview.md) | [Plots 103](../user manual/visuals/plots.md) | [Plots 104](../user manual/visuals/plots.md) | [Tables 105](../user manual/visuals/tables.md) | [Tables 106](../user manual/visuals/tables.md) | [Text and shapes 107](../user manual/visuals/text_and_shapes.md) | [Text and shapes 108](../user manual/visuals/text_and_shapes.md) | [Debugging 109](../user manual/writing_scripts/debugging.md) | [Debugging 110](../user manual/writing_scripts/debugging.md) | [Limitations 111](../user manual/writing_scripts/limitations.md) | [Limitations 112](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 113](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 114](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 115](../user manual/writing_scripts/publishing.md) | [Publishing scripts 116](../user manual/writing_scripts/publishing.md) | [Style guide 117](../user manual/writing_scripts/style_guide.md) | [Style guide 118](../user manual/writing_scripts/style_guide.md)  

References: [time](https://www.tradingview.com/pine-script-reference/v6/#var_time)  



---

## time_close()

2 overloads

Returns the closing UNIX timestamp for the specified timeframe and session, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the time point is outside the session. On tick charts and price-based charts such as Renko, line break, Kagi, point & figure, and range, the function returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) on the latest realtime bar because the future closing time is unpredictable. However, it returns a valid timestamp for any previous bar.

Syntax & Overloads

[```\\
time_close(timeframe, session, bars_back, timeframe_bars_back) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_time_close-0) [```\\
time_close(timeframe, session, timezone, bars_back, timeframe_bars_back) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_time_close-1)

Arguments

timeframe (series string) The timeframe of the timestamp calculation. If the value is an empty string, the function uses the script's main timeframe.

session (series string) Optional. The [session string](https://www.tradingview.com/pine-script-docs/concepts/sessions/#creating-time-based-sessions) for filtering times. The function returns a timestamp if the time is in the specified session, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the time is outside the session. If the argument is an empty string, the function uses the default, which is the symbol's session.

bars_back (series int) Optional. The bar offset on the script's main timeframe. If the value is positive, the function finds the bar that is N bars before the current bar on the main timeframe, then retrieves the timestamp of the corresponding bar on the timeframe specified by the `timeframe` argument. If the value is a negative number from -1 to -500, the function calculates the expected timestamp of the `timeframe` bar corresponding to N bars after the current bar on the main timeframe. The default is 0.

timeframe_bars_back (series int) Optional. The additional bar offset on the timeframe specified by the `timeframe` argument. If the value is positive, the function retrieves the timestamp of the bar that is N `timeframe` bars before the one corresponding to the `bars_back` offset. If the value is a negative number from -1 to -500, the function calculates the expected timestamp of the `timeframe` bar that is N `timeframe` bars after the one corresponding to the `bars_back` offset. The default is 0.

Example

```
//@version=6
indicator("Time", overlay=true)
t1 = time_close(timeframe.period, "1200-1300", "America/New_York")
bgcolor(not na(t1) ? color.new(color.blue, 90) : na)
```

Returns

The closing UNIX timestamp.

Remarks

UNIX time is a standardized date and time representation that measures the number of non-leap seconds elapsed since January 1, 1970 at 00:00:00 UTC. Pine Script expresses UNIX time values in milliseconds. See the [UNIX timestamps](https://www.tradingview.com/pine-script-docs/concepts/time/#unix-timestamps) section of the User Manual's [Time](https://www.tradingview.com/pine-script-docs/concepts/time/#time) page to learn more.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Time 9](built_in_variables.md#time) | [Time 10](built_in_variables.md#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [Timeframes 12](../user manual/concepts/timeframes.md) | [Data structures 13](../user manual/faq/data_structures.md) | [Data structures 14](../user manual/faq/data_structures.md) | [Strategies 15](../user manual/faq/strategies.md) | [Strategies 16](../user manual/faq/strategies.md) | [Techniques 17](../user manual/faq/techniques.md) | [Techniques 18](../user manual/faq/techniques.md) | [Times, dates, and sessions 19](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 20](../user manual/faq/times_dates_and_sessions.md) | [To Pine Script® version 5 21](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 22](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 23](../user manual/release_notes/release_notes.md) | [Release notes 24](../user manual/release_notes/release_notes.md) | [Lines and boxes 25](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 26](../user manual/visuals/lines_and_boxes.md)  

References: [time_close](https://www.tradingview.com/pine-script-reference/v6/#var_time_close)  



---

## timestamp()

6 overloads

Function timestamp returns UNIX time of specified date and time.

Syntax & Overloads

[```\\
timestamp(dateString) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp-0) [```\\
timestamp(dateString) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp-1) [```\\
timestamp(year, month, day, hour, minute, second) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp-2) [```\\
timestamp(year, month, day, hour, minute, second) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp-3) [```\\
timestamp(timezone, year, month, day, hour, minute, second) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp-4) [```\\
timestamp(timezone, year, month, day, hour, minute, second) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timestamp-5)

Arguments

dateString (const string) A string containing the date and, optionally, the time and time zone. Its format must comply with either the [IETF RFC 2822](https://tools.ietf.org/html/rfc2822#section-3.3) or [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) standards ("DD MMM YYYY hh:mm:ss ±hhmm" or "YYYY-MM-DDThh:mm:ss±hh:mm", so "20 Feb 2020" or "2020-02-20"). If no time is supplied, "00:00" is used. If no time zone is supplied, GMT+0 will be used. Note that this diverges from the usual behavior of the function where it returns time in the exchange's timezone.

Example

```
//@version=6
indicator("timestamp")
plot(timestamp(2016, 01, 19, 09, 30), linewidth=3, color=color.green)
plot(timestamp(syminfo.timezone, 2016, 01, 19, 09, 30), color=color.blue)
plot(timestamp(2016, 01, 19, 09, 30), color=color.yellow)
plot(timestamp("GMT+6", 2016, 01, 19, 09, 30))
plot(timestamp(2019, 06, 19, 09, 30, 15), color=color.lime)
plot(timestamp("GMT+3", 2019, 06, 19, 09, 30, 15), color=color.fuchsia)
plot(timestamp("Feb 01 2020 22:10:05"))
plot(timestamp("2011-10-10T14:48:00"))
plot(timestamp("04 Dec 1995 00:12:00 GMT+5"))
```

Returns

UNIX time.

Remarks

UNIX time is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Strings 5](../user manual/concepts/strings.md) | [Time 6](built_in_variables.md#time) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 7](../user manual/errors_and_warnings/RE10143.md) | [Data structures 8](../user manual/faq/data_structures.md) | [Strategies 9](../user manual/faq/strategies.md) | [Techniques 10](../user manual/faq/techniques.md) | [Times, dates, and sessions 11](../user manual/faq/times_dates_and_sessions.md) | [Visuals 12](../user manual/faq/visuals.md) | [Objects 13](../user manual/language/objects.md) | [Release notes 14](../user manual/release_notes/release_notes.md) | [Overview 15](../user manual/visuals/overview.md) | [Plots 16](../user manual/visuals/plots.md) | [Text and shapes 17](../user manual/visuals/text_and_shapes.md) | [Debugging 18](../user manual/writing_scripts/debugging.md)  

References: [time()](built_in_variables.md#time), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow), [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone)  



---

## weekofyear()

Calculates the week number of the year, in a specified time zone, from a UNIX timestamp.

Syntax

```
weekofyear(time, timezone) → series int
```

Arguments

time (series int) A UNIX timestamp in milliseconds.

timezone (series string) Optional. Specifies the time zone of the returned week number. The value can be a time zone string in UTC/GMT offset notation (e.g., "UTC-5") or IANA time zone database notation (e.g., "America/New_York"). The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Returns

The calculated week number, expressed in the specified time zone.

Remarks

A [UNIX timestamp](https://www.tradingview.com/pine-script-docs/concepts/time/#unix-timestamps) represents the number of milliseconds elapsed since 00:00 UTC on 1970-01-01. The meaning of a UNIX timestamp does not change relative to any time zone.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Time 3](built_in_variables.md#time) | [Time 4](built_in_variables.md#time) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md)  

References: [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth()](built_in_variables.md#dayofmonth), [dayofweek()](built_in_variables.md#dayofweek), [time()](built_in_variables.md#time), [year()](built_in_variables.md#year), [month()](built_in_variables.md#month), [hour()](built_in_variables.md#hour), [minute()](built_in_variables.md#minute), [second()](built_in_variables.md#second)  



---

## year()

Syntax

```
year(time, timezone) → series int
```

Arguments

time (series int) UNIX time in milliseconds.

timezone (series string) Allows adjusting the returned value to a time zone specified in either UTC/GMT notation (e.g., "UTC-5", "GMT+0530") or as an IANA time zone database name (e.g., "America/New_York"). Optional. The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Returns

Year (in exchange timezone) for provided UNIX time.

Remarks

UNIX time is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

Note that this function returns the year based on the time of the bar's open. For overnight sessions (e.g. EURUSD, where Monday session starts on Sunday, 17:00 UTC-4) this value can be lower by 1 than the year of the trading day.

### See also

Related terms: [alert](#alert), [alertcondition](#alertcondition), [barcolor](#barcolor), [bgcolor](#bgcolor), [bool](#bool), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [fill](#fill)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Time 5](built_in_variables.md#time) | [Time 6](built_in_variables.md#time) | [Strategies 7](../user manual/faq/strategies.md) | [Strategies 8](../user manual/faq/strategies.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Operators 11](../user manual/language/operators.md) | [Operators 12](../user manual/language/operators.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Release notes 14](../user manual/release_notes/release_notes.md)  

References: [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [time()](built_in_variables.md#time), [month()](built_in_variables.md#month), [dayofmonth()](built_in_variables.md#dayofmonth), [dayofweek()](built_in_variables.md#dayofweek), [hour()](built_in_variables.md#hour), [minute()](built_in_variables.md#minute), [second()](built_in_variables.md#second)  



---
