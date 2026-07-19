# Input

## input()

6 overloads

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function automatically detects the type of the argument used for 'defval' and uses the corresponding input widget.

Syntax & Overloads

[```\\
input(defval, title, tooltip, inline, group, display, active) → input color\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input-0) [```\\
input(defval, title, tooltip, inline, group, display, active) → input string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input-1) [```\\
input(defval, title, tooltip, inline, group, display, active) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input-2) [```\\
input(defval, title, tooltip, inline, group, display, active) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input-3) [```\\
input(defval, title, inline, group, tooltip, display, active) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input-4) [```\\
input(defval, title, tooltip, inline, group, display, active) → input bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input-5)

Arguments

defval (const int/float/bool/string/color or source-type built-ins) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where script users can change it. Source-type built-ins are built-in series float variables that specify the source of the calculation: `close`, `hlc3`, etc.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default depends on the type of the value passed to `defval`: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none) for [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool) and [color](https://www.tradingview.com/pine-script-reference/v6/#type_color) values, [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all) for everything else.

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input", overlay=true)
i_switch = input(true, "On/Off")
plot(i_switch ? open : na)

i_len = input(7, "Length")
i_src = input(close, "Source")
plot(ta.sma(i_src, i_len))

i_border = input(142.50, "Price Border")
hline(i_border)
bgcolor(close > i_border ? color.green : color.red)

i_col = input(color.red, "Plot Color")
plot(close, color=i_col)

i_text = input("Hello!", "Message")
l = label.new(bar_index, high, text=i_text)
label.delete(l[1])
```

Returns

Value of input variable.

Remarks

Result of [input()](#input) function always should be assigned to a variable, see examples above.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 6](../user manual/concepts/repainting.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Strategies 8](../user manual/concepts/strategies.md) | [Strings 9](../user manual/concepts/strings.md) | [Time 10](built_in_variables.md#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [Memory limits exceeded 12](../user manual/errors_and_warnings/RE10139.md) | [Alerts 13](../user manual/faq/alerts.md) | [Data structures 14](../user manual/faq/data_structures.md) | [Functions 15](../user manual/faq/functions.md) | [Indicators 16](../user manual/faq/indicators.md) | [Other data and timeframes 17](../user manual/faq/other_data_and_timeframes.md) | [Strategies 18](../user manual/faq/strategies.md) | [Strings and formatting 19](../user manual/faq/strings_and_formatting.md) | [Techniques 20](../user manual/faq/techniques.md) | [Times, dates, and sessions 21](../user manual/faq/times_dates_and_sessions.md) | [Visuals 22](../user manual/faq/visuals.md) | [Arrays 23](../user manual/language/arrays.md) | [Built-ins 24](../user manual/language/built_ins.md) | [Conditional structures 25](../user manual/language/conditional_structures.md) | [Declaration statements 26](../user manual/language/declaration_statements.md) | [Enums 27](../user manual/language/enums.md) | [Execution model 28](../user manual/language/execution_model.md) | [Matrices 29](../user manual/language/matrices.md) | [Objects 30](../user manual/language/objects.md) | [Operators 31](../user manual/language/operators.md) | [Type system 32](../user manual/language/type_system.md) | [User-defined functions 33](../user manual/language/user_defined_functions.md) | [Variable declarations 34](../user manual/language/variable_declarations.md) | [To Pine Script® version 2 35](../user manual/migration_guides/to_pine_version_2.md) | [To Pine Script® version 4 36](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 37](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 38](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 39](../user manual/primer/first_indicator.md) | [Release notes 40](../user manual/release_notes/release_notes.md) | [Backgrounds 41](../user manual/visuals/backgrounds.md) | [Colors 42](../user manual/visuals/colors.md) | [Levels 43](../user manual/visuals/levels.md) | [Lines and boxes 44](../user manual/visuals/lines_and_boxes.md) | [Overview 45](../user manual/visuals/overview.md) | [Plots 46](../user manual/visuals/plots.md) | [Tables 47](../user manual/visuals/tables.md) | [Text and shapes 48](../user manual/visuals/text_and_shapes.md) | [Debugging 49](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 50](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 51](../user manual/writing_scripts/publishing.md) | [Style guide 52](../user manual/writing_scripts/style_guide.md)  

References: [input.bool()](#input.bool), [input.color()](#input.color), [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.text_area()](#input.text_area), [input.session()](#input.session), [input.source()](#input.source), [input.time()](#input.time)  



---

## input.bool()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a checkmark to the script's inputs.

Syntax

```
input.bool(defval, title, tooltip, inline, group, confirm, display, active) → input bool
```

Arguments

defval (const bool) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.bool", overlay=true)
i_switch = input.bool(true, "On/Off")
plot(i_switch ? open : na)
```

Returns

Value of input variable.

Remarks

Result of [input.bool()](#input.bool) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source), [input.string](#input.string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Strings 4](../user manual/concepts/strings.md) | [Time 5](built_in_variables.md#time) | [Alerts 6](../user manual/faq/alerts.md) | [Functions 7](../user manual/faq/functions.md) | [Strategies 8](../user manual/faq/strategies.md) | [Strings and formatting 9](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Visuals 11](../user manual/faq/visuals.md) | [Declaration statements 12](../user manual/language/declaration_statements.md) | [Operators 13](../user manual/language/operators.md) | [Variable declarations 14](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 15](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 16](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Overview 18](../user manual/visuals/overview.md) | [Text and shapes 19](../user manual/visuals/text_and_shapes.md) | [Debugging 20](../user manual/writing_scripts/debugging.md)  

References: [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.color()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a color picker that allows the user to select a color and transparency, either from a palette or a hex value.

Syntax

```
input.color(defval, title, tooltip, inline, group, confirm, display, active) → input color
```

Arguments

defval (const color) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.color", overlay=true)
i_col = input.color(color.red, "Plot Color")
plot(close, color=i_col)
```

Returns

Value of input variable.

Remarks

Result of [input.color()](#input.color) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source), [input.string](#input.string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Strings 3](../user manual/concepts/strings.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Visuals 5](../user manual/faq/visuals.md) | [Built-ins 6](../user manual/language/built_ins.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 8](../user manual/release_notes/release_notes.md) | [Backgrounds 9](../user manual/visuals/backgrounds.md) | [Colors 10](../user manual/visuals/colors.md) | [Overview 11](../user manual/visuals/overview.md) | [Plots 12](../user manual/visuals/plots.md) | [Tables 13](../user manual/visuals/tables.md)  

References: [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.time()](#input.time), [input()](#input)  



---

## input.enum()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a dropdown with options based on the [enum](https://www.tradingview.com/pine-script-reference/v6/#kw_enum) fields passed to its `defval` and `options` parameters.

The text for each option in the resulting dropdown corresponds to the titles of the included fields. If a field's title is not specified in the enum declaration, its title is the string representation of its name.

Syntax

```
input.enum(defval, title, options, tooltip, inline, group, confirm, display, active) → input enum
```

Arguments

defval (const enum) Determines the default value of the input, which users can change in the script's "Settings/Inputs" tab. When the `options` parameter has a specified tuple of enum fields, the tuple must include the `defval`.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

options (tuple of enum fields: \[enumName.field1, enumName.field2, ...\]) A list of options to choose from. Optional. By default, the titles of all of the enum's fields are available in the dropdown. Passing a tuple as the `options` argument limits the list to only the included fields.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If `true`, then user will be asked to confirm input value before indicator is added to chart. Default value is `false`.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#var_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#var_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#var_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#var_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#var_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("Session highlight", overlay = true)

//@enum        Contains fields with popular timezones as titles.
//@field exch  Has an empty string as the title to represent the chart timezone.
enum tz
    utc  = "UTC"
    exch = ""
    ny   = "America/New_York"
    chi  = "America/Chicago"
    lon  = "Europe/London"
    tok  = "Asia/Tokyo"

//@variable The session string.
selectedSession = input.session("1200-1500", "Session")
//@variable The selected timezone. The input's dropdown contains the fields in the `tz` enum.
selectedTimezone = input.enum(tz.utc, "Session Timezone")

//@variable Is `true` if the current bar's time is in the specified session.
bool inSession = false
if not na(time("", selectedSession, str.tostring(selectedTimezone)))
    inSession := true

// Highlight the background when `inSession` is `true`.
bgcolor(inSession ? color.new(color.green, 90) : na, title = "Active session highlight")
```

Returns

Value of input variable.

Remarks

All fields included in the `defval` and `options` arguments must belong to the same enum.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source), [input.string](#input.string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Alerts 3](../user manual/faq/alerts.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Enums 5](../user manual/language/enums.md) | [Type system 6](../user manual/language/type_system.md) | [Release notes 7](../user manual/release_notes/release_notes.md)  

References: [input.text_area()](#input.text_area), [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.float()

2 overloads

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a field for a float input to the script's inputs.

Syntax & Overloads

[```\\
input.float(defval, title, options, tooltip, inline, group, confirm, display, active) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input.float-0) [```\\
input.float(defval, title, minval, maxval, step, tooltip, inline, group, confirm, display, active) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input.float-1)

Arguments

defval (const int/float) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where script users can change it. When a list of values is used with the `options` parameter, the value must be one of them.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

options (tuple of const int/float values: \[val1, val2, ...\]) A list of options to choose from a dropdown menu, separated by commas and enclosed in square brackets: \[val1, val2, ...\]. When using this parameter, the `minval`, `maxval` and `step` parameters cannot be used.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.float", overlay=true)
i_angle1 = input.float(0.5, "Sin Angle", minval=-3.14, maxval=3.14, step=0.02)
plot(math.sin(i_angle1) > 0 ? close : open, "sin", color=color.green)

i_angle2 = input.float(0, "Cos Angle", options=[-3.14, -1.57, 0, 1.57, 3.14])
plot(math.cos(i_angle2) > 0 ? close : open, "cos", color=color.red)
```

Returns

Value of input variable.

Remarks

Result of [input.float()](#input.float) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source), [input.string](#input.string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Functions 5](../user manual/faq/functions.md) | [FAQ 6](../user manual/faq/general.md) | [Other data and timeframes 7](../user manual/faq/other_data_and_timeframes.md) | [Strategies 8](../user manual/faq/strategies.md) | [Techniques 9](../user manual/faq/techniques.md) | [Arrays 10](../user manual/language/arrays.md) | [Loops 11](../user manual/language/loops.md) | [Matrices 12](../user manual/language/matrices.md) | [Methods 13](../user manual/language/methods.md) | [Operators 14](../user manual/language/operators.md) | [Type system 15](../user manual/language/type_system.md) | [Variable declarations 16](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 17](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 18](../user manual/release_notes/release_notes.md) | [Lines and boxes 19](../user manual/visuals/lines_and_boxes.md) | [Debugging 20](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 21](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [input.bool()](#input.bool), [input.int()](#input.int), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.int()

2 overloads

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a field for an integer input to the script's inputs.

Syntax & Overloads

[```\\
input.int(defval, title, options, tooltip, inline, group, confirm, display, active) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input.int-0) [```\\
input.int(defval, title, minval, maxval, step, tooltip, inline, group, confirm, display, active) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_input.int-1)

Arguments

defval (const int) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where script users can change it. When a list of values is used with the `options` parameter, the value must be one of them.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

options (tuple of const int values: \[val1, val2, ...\]) A list of options to choose from a dropdown menu, separated by commas and enclosed in square brackets: \[val1, val2, ...\]. When using this parameter, the `minval`, `maxval` and `step` parameters cannot be used.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.int", overlay=true)
i_len1 = input.int(10, "Length 1", minval=5, maxval=21, step=1)
plot(ta.sma(close, i_len1))

i_len2 = input.int(10, "Length 2", options=[5, 10, 21])
plot(ta.sma(close, i_len2))
```

Returns

Value of input variable.

Remarks

Result of [input.int()](#input.int) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source), [input.string](#input.string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Strings 5](../user manual/concepts/strings.md) | [Time 6](built_in_variables.md#time) | [Memory limits exceeded 7](../user manual/errors_and_warnings/RE10139.md) | [Alerts 8](../user manual/faq/alerts.md) | [Data structures 9](../user manual/faq/data_structures.md) | [Indicators 10](../user manual/faq/indicators.md) | [Strategies 11](../user manual/faq/strategies.md) | [Techniques 12](../user manual/faq/techniques.md) | [Times, dates, and sessions 13](../user manual/faq/times_dates_and_sessions.md) | [Visuals 14](../user manual/faq/visuals.md) | [Arrays 15](../user manual/language/arrays.md) | [Built-ins 16](../user manual/language/built_ins.md) | [Conditional structures 17](../user manual/language/conditional_structures.md) | [Declaration statements 18](../user manual/language/declaration_statements.md) | [Enums 19](../user manual/language/enums.md) | [Execution model 20](../user manual/language/execution_model.md) | [Loops 21](../user manual/language/loops.md) | [Maps 22](../user manual/language/maps.md) | [Matrices 23](../user manual/language/matrices.md) | [Methods 24](../user manual/language/methods.md) | [Operators 25](../user manual/language/operators.md) | [Type system 26](../user manual/language/type_system.md) | [Variable declarations 27](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 28](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 29](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 30](../user manual/release_notes/release_notes.md) | [Bar plotting 31](../user manual/visuals/bar_plotting.md) | [Colors 32](../user manual/visuals/colors.md) | [Lines and boxes 33](../user manual/visuals/lines_and_boxes.md) | [Overview 34](../user manual/visuals/overview.md) | [Tables 35](../user manual/visuals/tables.md) | [Text and shapes 36](../user manual/visuals/text_and_shapes.md) | [Debugging 37](../user manual/writing_scripts/debugging.md) | [Limitations 38](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 39](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 40](../user manual/writing_scripts/style_guide.md)  

References: [input.bool()](#input.bool), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.price()

Adds a price input to the script's "Settings/Inputs" tab. The user can change the price in the settings or by selecting the indicator and dragging the price line.

Syntax

```
input.price(defval, title, tooltip, inline, group, confirm, display, active) → input float
```

Arguments

defval (const int/float) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) Optional. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the script prompts the user to set the input's initial value by clicking a point on the chart. If inputs of other types require confirmation, the "Confirm inputs" dialog box also displays this input's field, allowing final adjustments to the value before the script starts to run. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.price", overlay=true)
price1 = input.price(title="Date", defval=42)
plot(price1)

price2 = input.price(54, title="Date")
plot(price2)
```

Returns

Value of input variable.

Remarks

The user can change the input's value by specifying a new value in the "Settings/Inputs" tab, or by moving the input's marker on the chart. Alternatively, they can select "Reset points" from the script's "More" menu and set a new input value by clicking a point on the chart.

If an [input.time()](#input.time) and [input.price()](#input.price) function call in the script share a unique `inline` argument and have matching `group` arguments, those calls create a single interactive point marker on the chart. The user can move that marker to adjust the input time and price values simultaneously.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.session](#input.session), [input.source](#input.source), [input.string](#input.string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Visuals 3](../user manual/faq/visuals.md) | [Script structure 4](../user manual/language/script_structure.md)  

References: [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.resolution()](https://www.tradingview.com/pine-script-reference/v6/#fun_input.resolution), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input()](#input)  



---

## input.session()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds two dropdowns that allow the user to specify the beginning and the end of a session using the session selector and returns the result as a string.

Syntax

```
input.session(defval, title, options, tooltip, inline, group, confirm, display, active) → input string
```

Arguments

defval (const string) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it. When a list of values is used with the `options` parameter, the value must be one of them.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

options (tuple of const string values: \[val1, val2, ...\]) A list of options to choose from.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.session", overlay=true)
i_sess = input.session("1300-1700", "Session", options=["0930-1600", "1300-1700", "1700-2100"])
t = time(timeframe.period, i_sess)
bgcolor(time == t ? color.green : na)
```

Returns

Value of input variable.

Remarks

Result of [input.session()](#input.session) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.source](#input.source), [input.string](#input.string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Time 4](built_in_variables.md#time) | [Strategies 5](../user manual/faq/strategies.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 7](../user manual/language/built_ins.md) | [To Pine Script® version 5 8](../user manual/migration_guides/to_pine_version_5.md) | [Overview 9](../user manual/visuals/overview.md)  

References: [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.source()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a dropdown that allows the user to select a source for the calculation, e.g. [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), etc. The user can also select an output from another indicator on their chart as the source.

Syntax

```
input.source(defval, title, tooltip, inline, group, display, active, confirm) → series float
```

Arguments

defval (open/high/low/close/hl2/hlc3/ohlc4/hlcc4) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

Example

```
//@version=6
indicator("input.source", overlay=true)
i_src = input.source(close, "Source")
plot(i_src)
```

Returns

Value of input variable.

Remarks

Result of [input.source()](#input.source) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.string](#input.string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Indicators 3](../user manual/faq/indicators.md) | [Techniques 4](../user manual/faq/techniques.md) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Declaration statements 6](../user manual/language/declaration_statements.md) | [Maps 7](../user manual/language/maps.md) | [Methods 8](../user manual/language/methods.md) | [Type system 9](../user manual/language/type_system.md) | [Variable declarations 10](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 11](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 12](../user manual/release_notes/release_notes.md) | [Colors 13](../user manual/visuals/colors.md) | [Overview 14](../user manual/visuals/overview.md) | [Plots 15](../user manual/visuals/plots.md)  

References: [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.string()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a field for a string input to the script's inputs.

Syntax

```
input.string(defval, title, options, tooltip, inline, group, confirm, display, active) → input string
```

Arguments

defval (const string) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it. When a list of values is used with the `options` parameter, the value must be one of them.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

options (tuple of const string values: \[val1, val2, ...\]) A list of options to choose from.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.string", overlay=true)
i_text = input.string("Hello!", "Message")
l = label.new(bar_index, high, i_text)
label.delete(l[1])
```

Returns

Value of input variable.

Remarks

Result of [input.string()](#input.string) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Time 5](built_in_variables.md#time) | [Strategies 6](../user manual/faq/strategies.md) | [Strings and formatting 7](../user manual/faq/strings_and_formatting.md) | [Techniques 8](../user manual/faq/techniques.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 10](../user manual/faq/variables_and_operators.md) | [Arrays 11](../user manual/language/arrays.md) | [Conditional structures 12](../user manual/language/conditional_structures.md) | [Maps 13](../user manual/language/maps.md) | [Matrices 14](../user manual/language/matrices.md) | [Type system 15](../user manual/language/type_system.md) | [Variable declarations 16](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 17](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 18](../user manual/migration_guides/to_pine_version_6.md) | [Overview 19](../user manual/visuals/overview.md) | [Tables 20](../user manual/visuals/tables.md) | [Text and shapes 21](../user manual/visuals/text_and_shapes.md) | [Style guide 22](../user manual/writing_scripts/style_guide.md)  

References: [input.text_area()](#input.text_area), [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.symbol()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a field that allows the user to select a specific symbol using the symbol search and returns that symbol, paired with its exchange prefix, as a string.

Syntax

```
input.symbol(defval, title, tooltip, inline, group, confirm, display, active) → input string
```

Arguments

defval (const string) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.symbol", overlay=true)
i_sym = input.symbol("DELL", "Symbol")
s = request.security(i_sym, 'D', close)
plot(s)
```

Returns

Value of input variable.

Remarks

Result of [input.symbol()](#input.symbol) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strings 4](../user manual/concepts/strings.md) | [Time 5](built_in_variables.md#time) | [Alerts 6](../user manual/faq/alerts.md) | [Built-ins 7](../user manual/language/built_ins.md) | [Maps 8](../user manual/language/maps.md) | [To Pine Script® version 5 9](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 10](../user manual/release_notes/release_notes.md) | [Profiling and optimization 11](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.text_area()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a field for a multiline text input.

Syntax

```
input.text_area(defval, title, tooltip, group, confirm, display, active) → input string
```

Arguments

defval (const string) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.text_area")
i_text = input.text_area(defval = "Hello \nWorld!", title = "Message")
plot(close)
```

Returns

Value of input variable.

Remarks

Result of [input.text_area()](#input.text_area) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Strings 3](../user manual/concepts/strings.md)  

References: [input.string()](#input.string), [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---

## input.time()

Adds two inputs to the script's "Settings/Inputs" tab on the same line: one for the date and one for the time. The user can change the price in the settings or by selecting the indicator and dragging the price line. The function returns a date/time value in UNIX format.

Syntax

```
input.time(defval, title, tooltip, inline, group, confirm, display, active) → input int
```

Arguments

defval (const int) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it. The value can be a [timestamp()](built_in_functions.md#timestamp) function, but only if it uses a date argument in const string format.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) Optional. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the script prompts the user to set the input's initial value by clicking a point on the chart. If inputs of other types require confirmation, the "Confirm inputs" dialog box also displays this input's field, allowing final adjustments to the value before the script starts to run. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.time", overlay=true)
i_date = input.time(timestamp("20 Jul 2021 00:00 +0300"), "Date")
l = label.new(i_date, high, "Date", xloc=xloc.bar_time)
label.delete(l[1])
```

Returns

Value of input variable.

Remarks

The user can change the input's value by specifying a new value in the "Settings/Inputs" tab, or by moving the input's marker on the chart. Alternatively, they can select "Reset points" from the script's "More" menu and set a new input value by clicking a point on the chart.

If an [input.time()](#input.time) and [input.price()](#input.price) function call in the script share a unique `inline` argument and have matching `group` arguments, those calls create a single interactive point marker on the chart. The user can move that marker to adjust the input time and price values simultaneously.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Time 4](built_in_variables.md#time) | [Strategies 5](../user manual/faq/strategies.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md) | [Visuals 7](../user manual/faq/visuals.md) | [Script structure 8](../user manual/language/script_structure.md) | [To Pine Script® version 5 9](../user manual/migration_guides/to_pine_version_5.md) | [Plots 10](../user manual/visuals/plots.md) | [Debugging 11](../user manual/writing_scripts/debugging.md)  

References: [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.timeframe()](#input.timeframe), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input()](#input)  



---

## input.timeframe()

Adds an input to the Inputs tab of your script's Settings, which allows you to provide configuration options to script users. This function adds a dropdown that allows the user to select a specific timeframe via the timeframe selector and returns it as a string. The selector includes the custom timeframes a user may have added using the chart's Timeframe dropdown.

Syntax

```
input.timeframe(defval, title, options, tooltip, inline, group, confirm, display, active) → input string
```

Arguments

defval (const string) Determines the default value of the input variable proposed in the script's "Settings/Inputs" tab, from where the user can change it. When a list of values is used with the `options` parameter, the value must be one of them.

title (const string) Title of the input. If not specified, the variable name is used as the input's title. If the title is specified, but it is empty, the name will be an empty string.

options (tuple of const string values: \[val1, val2, ...\]) A list of options to choose from.

tooltip (const string) The string that will be shown to the user when hovering over the tooltip icon.

inline (const string) Combines all the input calls using the same argument in one line. The string used as an argument is not displayed. It is only used to identify inputs belonging to the same line.

group (const string) Creates a header above all inputs using the same group argument string. The string is also used as the header's text.

confirm (const bool) If true, then user will be asked to confirm input value before indicator is added to chart. Default value is false.

display (const plot_display) Controls where the script will display the input's information, aside from within the script's settings. This option allows one to remove a specific input from the script's status line or the Data Window to ensure only the most necessary inputs are displayed there. Possible values: [display.none](https://www.tradingview.com/pine-script-reference/v6/#const_display.none), [display.data_window](https://www.tradingview.com/pine-script-reference/v6/#const_display.data_window), [display.status_line](https://www.tradingview.com/pine-script-reference/v6/#const_display.status_line), [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all). Optional. The default is [display.all](https://www.tradingview.com/pine-script-reference/v6/#const_display.all).

active (input bool) Optional. Specifies whether users can change the value of the input in the script's "Settings/Inputs" tab. The script can use this parameter to set the state of the input based on the values of other inputs. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), users can change the value of the input. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the input is grayed out, and users cannot change the value. The default is [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Example

```
//@version=6
indicator("input.timeframe", overlay=true)
i_res = input.timeframe('D', "Resolution", options=['D', 'W', 'M'])
s = request.security("AAPL", i_res, close)
plot(s)
```

Returns

Value of input variable.

Remarks

Result of [input.timeframe()](#input.timeframe) function always should be assigned to a variable, see examples above.

### See also

Related terms: [input.bool](#input.bool), [input.color](#input.color), [input.enum](#input.enum), [input.float](#input.float), [input.int](#input.int), [input.price](#input.price), [input.session](#input.session), [input.source](#input.source)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 4](../user manual/concepts/repainting.md) | [Time 5](built_in_variables.md#time) | [Timeframes 6](../user manual/concepts/timeframes.md) | [Alerts 7](../user manual/faq/alerts.md) | [Other data and timeframes 8](../user manual/faq/other_data_and_timeframes.md) | [Techniques 9](../user manual/faq/techniques.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Declaration statements 11](../user manual/language/declaration_statements.md) | [Maps 12](../user manual/language/maps.md) | [Matrices 13](../user manual/language/matrices.md) | [To Pine Script® version 5 14](../user manual/migration_guides/to_pine_version_5.md) | [Lines and boxes 15](../user manual/visuals/lines_and_boxes.md) | [Style guide 16](../user manual/writing_scripts/style_guide.md)  

References: [input.bool()](#input.bool), [input.int()](#input.int), [input.float()](#input.float), [input.string()](#input.string), [input.text_area()](#input.text_area), [input.symbol()](#input.symbol), [input.session()](#input.session), [input.source()](#input.source), [input.color()](#input.color), [input.time()](#input.time), [input()](#input)  



---
