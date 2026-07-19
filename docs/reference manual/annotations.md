# Annotations

## @description

Sets a custom description for scripts that use the [library()](built_in_functions.md#library) declaration statement. The text provided with this annotation will be used to pre-fill the "Description" field in the publication dialogue.

Example

```
//@version=6
// @description Provides a tool to quickly output a label on the chart.
library("MyLibrary")

// @function Outputs a label with `labelText` on the bar's high.
// @param labelText (series string) The text to display on the label.
// @returns Drawn label.
export drawLabel(string labelText) =>
    label.new(bar_index, high, text = labelText)
```

### See also

Related terms: [enum](#enum), [export](#export), [field](#field), [function](#function), [param](#param), [returns](#returns), [strategy_alert_message](#strategy_alert_message), [type](#type)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Declaration statements 5](../user manual/language/declaration_statements.md) | [Matrices 6](../user manual/language/matrices.md) | [Operators 7](../user manual/language/operators.md) | [Script structure 8](../user manual/language/script_structure.md) | [User-defined functions 9](../user manual/language/user_defined_functions.md) | [First steps 10](../user manual/primer/first_steps.md) | [Release notes 11](../user manual/release_notes/release_notes.md) | [Publishing scripts 12](../user manual/writing_scripts/publishing.md)  



---

## @enum

If placed above an enum declaration, it adds a custom description for the enum. The Pine Editor's autosuggest uses this description and displays it when a user hovers over the enum name. When used in library scripts, the descriptions of all enums using the [[export]] keyword will pre-fill the "Description" field in the publication dialogue.

Example

```
//@version=6
indicator("Session highlight", overlay = true)

//@enum       Contains fields with popular timezones as titles.
//@field exch Has an empty string as the title to represent the chart timezone.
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


[[pinescript section/Official Pinescript docs/reference manual/keywords/enum|enum]]

### See also

Related terms: [description](#description), [export](#export), [field](#field), [function](#function), [param](#param), [returns](#returns), [strategy_alert_message](#strategy_alert_message), [type](#type)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Strings 7](../user manual/concepts/strings.md) | [Strings 8](../user manual/concepts/strings.md) | [Alerts 9](../user manual/faq/alerts.md) | [Alerts 10](../user manual/faq/alerts.md) | [Techniques 11](../user manual/faq/techniques.md) | [Techniques 12](../user manual/faq/techniques.md) | [Times, dates, and sessions 13](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 14](../user manual/faq/times_dates_and_sessions.md) | [Visuals 15](../user manual/faq/visuals.md) | [Visuals 16](../user manual/faq/visuals.md) | [Arrays 17](../user manual/language/arrays.md) | [Arrays 18](../user manual/language/arrays.md) | [Declaration statements 19](../user manual/language/declaration_statements.md) | [Declaration statements 20](../user manual/language/declaration_statements.md) | [Enums 21](../user manual/language/enums.md) | [Enums 22](../user manual/language/enums.md) | [Execution model 23](../user manual/language/execution_model.md) | [Execution model 24](../user manual/language/execution_model.md) | [Maps 25](../user manual/language/maps.md) | [Maps 26](../user manual/language/maps.md) | [Matrices 27](../user manual/language/matrices.md) | [Matrices 28](../user manual/language/matrices.md) | [Methods 29](../user manual/language/methods.md) | [Methods 30](../user manual/language/methods.md) | [Script structure 31](../user manual/language/script_structure.md) | [Script structure 32](../user manual/language/script_structure.md) | [Type system 33](../user manual/language/type_system.md) | [Type system 34](../user manual/language/type_system.md) | [Variable declarations 35](../user manual/language/variable_declarations.md) | [Variable declarations 36](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 37](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 38](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 39](../user manual/release_notes/release_notes.md) | [Release notes 40](../user manual/release_notes/release_notes.md) | [Debugging 41](../user manual/writing_scripts/debugging.md) | [Debugging 42](../user manual/writing_scripts/debugging.md)  



---

## export

### See also

Related terms: [description](#description), [enum](#enum), [field](#field), [function](#function), [param](#param), [returns](#returns), [strategy_alert_message](#strategy_alert_message), [type](#type)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Indicators 7](../user manual/faq/indicators.md) | [Indicators 8](../user manual/faq/indicators.md) | [Strategies 9](../user manual/faq/strategies.md) | [Strategies 10](../user manual/faq/strategies.md) | [Declaration statements 11](../user manual/language/declaration_statements.md) | [Declaration statements 12](../user manual/language/declaration_statements.md) | [Enums 13](../user manual/language/enums.md) | [Enums 14](../user manual/language/enums.md) | [Methods 15](../user manual/language/methods.md) | [Methods 16](../user manual/language/methods.md) | [Script structure 17](../user manual/language/script_structure.md) | [Script structure 18](../user manual/language/script_structure.md) | [Type system 19](../user manual/language/type_system.md) | [Type system 20](../user manual/language/type_system.md) | [User-defined functions 21](../user manual/language/user_defined_functions.md) | [User-defined functions 22](../user manual/language/user_defined_functions.md) | [Variable declarations 23](../user manual/language/variable_declarations.md) | [Variable declarations 24](../user manual/language/variable_declarations.md) | [Release notes 25](../user manual/release_notes/release_notes.md) | [Release notes 26](../user manual/release_notes/release_notes.md) | [Overview 27](../user manual/visuals/overview.md) | [Overview 28](../user manual/visuals/overview.md) | [Debugging 29](../user manual/writing_scripts/debugging.md) | [Debugging 30](../user manual/writing_scripts/debugging.md)  



---

## @field

If placed above a [type](https://www.tradingview.com/pine-script-reference/v6/#kw_type) or [enum](https://www.tradingview.com/pine-script-reference/v6/#kw_enum) declaration, it adds a custom description for a field of the type/enum. After the annotation, users should specify the field name, followed by its description.

The Pine Editor's autosuggest uses this description and displays it when a user hovers over the type/enum or field name. When used in [library()](built_in_functions.md#library) scripts, the descriptions of all types/enums using the [export](https://www.tradingview.com/pine-script-reference/v6/#kw_export) keyword will pre-fill the "Description" field in the publication dialogue.

Example

```
//@version=6
indicator("New high over the last 20 bars", overlay = true)

//@type A point on a chart.
//@field index The index of the bar where the point is located, i.e., its `x` coordinate.
//@field price The price where the point is located, i.e., its `y` coordinate.
type Point
    int index
    float price

//@variable If the current `high` is the highest over the last 20 bars, returns a new `Point` instance, `na` otherwise.
Point highest = na

if ta.highestbars(high, 20) == 0
    highest := Point.new(bar_index, high)
    label.new(highest.index, highest.price, str.tostring(highest.price))
```

### See also

Related terms: [description](#description), [enum](#enum), [export](#export), [function](#function), [param](#param), [returns](#returns), [strategy_alert_message](#strategy_alert_message), [type](#type)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 7](../user manual/concepts/strategies.md) | [Strings 8](../user manual/concepts/strings.md) | [Alerts 9](../user manual/faq/alerts.md) | [Data structures 10](../user manual/faq/data_structures.md) | [Programming 11](../user manual/faq/programming.md) | [Arrays 12](../user manual/language/arrays.md) | [Declaration statements 13](../user manual/language/declaration_statements.md) | [Enums 14](../user manual/language/enums.md) | [Maps 15](../user manual/language/maps.md) | [Matrices 16](../user manual/language/matrices.md) | [Objects 17](../user manual/language/objects.md) | [Script structure 18](../user manual/language/script_structure.md) | [Type system 19](../user manual/language/type_system.md) | [Variable declarations 20](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 21](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 22](../user manual/primer/first_indicator.md) | [First steps 23](../user manual/primer/first_steps.md) | [Release notes 24](../user manual/release_notes/release_notes.md) | [Lines and boxes 25](../user manual/visuals/lines_and_boxes.md) | [Plots 26](../user manual/visuals/plots.md) | [Debugging 27](../user manual/writing_scripts/debugging.md) | [Limitations 28](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 29](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 30](../user manual/writing_scripts/publishing.md)  



---

## @function

If placed above a function declaration, it adds a custom description for the function.

The Pine Editor's autosuggest uses this description and displays it when a user hovers over the function name. When used in [library()](built_in_functions.md#library) scripts, the descriptions of all functions using the [export](https://www.tradingview.com/pine-script-reference/v6/#kw_export) keyword will pre-fill the "Description" field in the publication dialogue.

Example

```
//@version=6
// @description Provides a tool to quickly output a label on the chart.
library("MyLibrary")

// @function Outputs a label with `labelText` on the bar's high.
// @param labelText (series string) The text to display on the label.
// @returns Drawn label.
export drawLabel(string labelText) =>
    label.new(bar_index, high, text = labelText)
```

### See also

Related terms: [description](#description), [enum](#enum), [export](#export), [field](#field), [param](#param), [returns](#returns), [strategy_alert_message](#strategy_alert_message), [type](#type)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Non-standard charts data 5](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 7](../user manual/concepts/repainting.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Strategies 9](../user manual/concepts/strategies.md) | [Strings 10](../user manual/concepts/strings.md) | [Time 11](built_in_variables.md#time) | [Timeframes 12](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 13](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 14](../user manual/errors_and_warnings/CW10003.md) | [Overview 15](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 16](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 17](../user manual/errors_and_warnings/RE10143.md) | [Alerts 18](../user manual/faq/alerts.md) | [Data structures 19](../user manual/faq/data_structures.md) | [Functions 20](../user manual/faq/functions.md) | [FAQ 21](../user manual/faq/general.md) | [Indicators 22](../user manual/faq/indicators.md) | [Other data and timeframes 23](../user manual/faq/other_data_and_timeframes.md) | [Programming 24](../user manual/faq/programming.md) | [Strategies 25](../user manual/faq/strategies.md) | [Strings and formatting 26](../user manual/faq/strings_and_formatting.md) | [Techniques 27](../user manual/faq/techniques.md) | [Times, dates, and sessions 28](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 29](../user manual/faq/variables_and_operators.md) | [Visuals 30](../user manual/faq/visuals.md) | [Arrays 31](../user manual/language/arrays.md) | [Built-ins 32](../user manual/language/built_ins.md) | [Conditional structures 33](../user manual/language/conditional_structures.md) | [Declaration statements 34](../user manual/language/declaration_statements.md) | [Enums 35](../user manual/language/enums.md) | [Execution model 36](../user manual/language/execution_model.md) | [Loops 37](../user manual/language/loops.md) | [Maps 38](../user manual/language/maps.md) | [Matrices 39](../user manual/language/matrices.md) | [Methods 40](../user manual/language/methods.md) | [Objects 41](../user manual/language/objects.md) | [Operators 42](../user manual/language/operators.md) | [Script structure 43](../user manual/language/script_structure.md) | [Type system 44](../user manual/language/type_system.md) | [User-defined functions 45](../user manual/language/user_defined_functions.md) | [Variable declarations 46](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 47](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 48](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 49](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 50](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 51](../user manual/primer/first_indicator.md) | [Release notes 52](../user manual/release_notes/release_notes.md) | [Backgrounds 53](../user manual/visuals/backgrounds.md) | [Bar coloring 54](../user manual/visuals/bar_coloring.md) | [Bar plotting 55](../user manual/visuals/bar_plotting.md) | [Colors 56](../user manual/visuals/colors.md) | [Fills 57](../user manual/visuals/fills.md) | [Levels 58](../user manual/visuals/levels.md) | [Lines and boxes 59](../user manual/visuals/lines_and_boxes.md) | [Overview 60](../user manual/visuals/overview.md) | [Plots 61](../user manual/visuals/plots.md) | [Tables 62](../user manual/visuals/tables.md) | [Text and shapes 63](../user manual/visuals/text_and_shapes.md) | [Debugging 64](../user manual/writing_scripts/debugging.md) | [Limitations 65](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 66](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 67](../user manual/writing_scripts/style_guide.md)  



---

## @param

If placed above a function declaration, it adds a custom description for a function parameter. After the annotation, users should specify the parameter name, then its description.

The Pine Editor's autosuggest uses this description and displays it when a user hovers over the function name. When used in [library()](built_in_functions.md#library) scripts, the descriptions of all functions using the [export](https://www.tradingview.com/pine-script-reference/v6/#kw_export) keyword will pre-fill the "Description" field in the publication dialogue.

Example

```
//@version=6
// @description Provides a tool to quickly output a label on the chart.
library("MyLibrary")

// @function Outputs a label with `labelText` on the bar's high.
// @param labelText (series string) The text to display on the label.
// @returns Drawn label.
export drawLabel(string labelText) =>
    label.new(bar_index, high, text = labelText)
```

### See also

Related terms: [description](#description), [enum](#enum), [export](#export), [field](#field), [function](#function), [returns](#returns), [strategy_alert_message](#strategy_alert_message), [type](#type)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Alerts 4](../user manual/faq/alerts.md) | [Data structures 5](../user manual/faq/data_structures.md) | [Functions 6](../user manual/faq/functions.md) | [Other data and timeframes 7](../user manual/faq/other_data_and_timeframes.md) | [Strategies 8](../user manual/faq/strategies.md) | [Strings and formatting 9](../user manual/faq/strings_and_formatting.md) | [Techniques 10](../user manual/faq/techniques.md) | [Times, dates, and sessions 11](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 12](../user manual/faq/variables_and_operators.md) | [Visuals 13](../user manual/faq/visuals.md) | [Arrays 14](../user manual/language/arrays.md) | [Declaration statements 15](../user manual/language/declaration_statements.md) | [Enums 16](../user manual/language/enums.md) | [Maps 17](../user manual/language/maps.md) | [Matrices 18](../user manual/language/matrices.md) | [Methods 19](../user manual/language/methods.md) | [Script structure 20](../user manual/language/script_structure.md) | [User-defined functions 21](../user manual/language/user_defined_functions.md) | [Debugging 22](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 23](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 24](../user manual/writing_scripts/style_guide.md)  



---

## @returns

If placed above a function declaration, it adds a custom description for what that function returns.

The Pine Editor's autosuggest uses this description and displays it when a user hovers over the function name. When used in [library()](built_in_functions.md#library) scripts, the descriptions of all functions using the [export](https://www.tradingview.com/pine-script-reference/v6/#kw_export) keyword will pre-fill the "Description" field in the publication dialogue.

Example

```
//@version=6
// @description Provides a tool to quickly output a label on the chart.
library("MyLibrary")

// @function Outputs a label with `labelText` on the bar's high.
// @param labelText (series string) The text to display on the label.
// @returns Drawn label.
export drawLabel(string labelText) =>
    label.new(bar_index, high, text = labelText)
```

### See also

Related terms: [description](#description), [enum](#enum), [export](#export), [field](#field), [function](#function), [param](#param), [strategy_alert_message](#strategy_alert_message), [type](#type)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 6](../user manual/concepts/repainting.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Strategies 8](../user manual/concepts/strategies.md) | [Strings 9](../user manual/concepts/strings.md) | [Time 10](built_in_variables.md#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 12](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 13](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 14](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 15](../user manual/errors_and_warnings/RE10143.md) | [Alerts 16](../user manual/faq/alerts.md) | [Data structures 17](../user manual/faq/data_structures.md) | [Functions 18](../user manual/faq/functions.md) | [Other data and timeframes 19](../user manual/faq/other_data_and_timeframes.md) | [Strategies 20](../user manual/faq/strategies.md) | [Strings and formatting 21](../user manual/faq/strings_and_formatting.md) | [Techniques 22](../user manual/faq/techniques.md) | [Times, dates, and sessions 23](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 24](../user manual/faq/variables_and_operators.md) | [Visuals 25](../user manual/faq/visuals.md) | [Arrays 26](../user manual/language/arrays.md) | [Built-ins 27](../user manual/language/built_ins.md) | [Conditional structures 28](../user manual/language/conditional_structures.md) | [Declaration statements 29](../user manual/language/declaration_statements.md) | [Execution model 30](../user manual/language/execution_model.md) | [Loops 31](../user manual/language/loops.md) | [Maps 32](../user manual/language/maps.md) | [Matrices 33](../user manual/language/matrices.md) | [Methods 34](../user manual/language/methods.md) | [Operators 35](../user manual/language/operators.md) | [Script structure 36](../user manual/language/script_structure.md) | [Type system 37](../user manual/language/type_system.md) | [User-defined functions 38](../user manual/language/user_defined_functions.md) | [Variable declarations 39](../user manual/language/variable_declarations.md) | [To Pine Script® version 4 40](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 41](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 42](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 43](../user manual/primer/first_indicator.md) | [Next steps 44](../user manual/primer/next_steps.md) | [Release notes 45](../user manual/release_notes/release_notes.md) | [Backgrounds 46](../user manual/visuals/backgrounds.md) | [Bar plotting 47](../user manual/visuals/bar_plotting.md) | [Colors 48](../user manual/visuals/colors.md) | [Fills 49](../user manual/visuals/fills.md) | [Levels 50](../user manual/visuals/levels.md) | [Lines and boxes 51](../user manual/visuals/lines_and_boxes.md) | [Overview 52](../user manual/visuals/overview.md) | [Plots 53](../user manual/visuals/plots.md) | [Tables 54](../user manual/visuals/tables.md) | [Text and shapes 55](../user manual/visuals/text_and_shapes.md) | [Debugging 56](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 57](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 58](../user manual/writing_scripts/style_guide.md)  



---

## @strategy_alert_message

If used within a [strategy()](strategy.md#strategy) script, it provides a default message to pre-fill the "Message" field in the alert creation dialogue.

Example

```
//@version=6
strategy("My strategy", overlay=true, margin_long=100, margin_short=100)
//@strategy_alert_message Strategy alert on symbol {{ticker}}

longCondition = ta.crossover(ta.sma(close, 14), ta.sma(close, 28))
if (longCondition)
    strategy.entry("My Long Entry Id", strategy.long)
strategy.exit("Exit", "My Long Entry Id", profit = 10 / syminfo.mintick, loss = 10 / syminfo.mintick)
```

### See also

Related terms: [description](#description), [enum](#enum), [export](#export), [field](#field), [function](#function), [param](#param), [returns](#returns), [type](#type)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Alerts 3](../user manual/faq/alerts.md) | [Script structure 4](../user manual/language/script_structure.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  



---

## @type

If placed above a type declaration, it adds a custom description for the type.

The Pine Editor's autosuggest uses this description and displays it when a user hovers over the type name. When used in [library()](built_in_functions.md#library) scripts, the descriptions of all types using the [export](https://www.tradingview.com/pine-script-reference/v6/#kw_export) keyword will pre-fill the "Description" field in the publication dialogue.

Example

```
//@version=6
indicator("New high over the last 20 bars", overlay = true)

//@type A point on a chart.
//@field index The index of the bar where the point is located, i.e., its `x` coordinate.
//@field price The price where the point is located, i.e., its `y` coordinate.
type Point
    int index
    float price

//@variable If the current `high` is the highest over the last 20 bars, returns a new `Point` instance, `na` otherwise.
Point highest = na

if ta.highestbars(high, 20) == 0
    highest := Point.new(bar_index, high)
    label.new(highest.index, highest.price, str.tostring(highest.price))
```

### See also

Related terms: [description](#description), [enum](#enum), [export](#export), [field](#field), [function](#function), [param](#param), [returns](#returns), [strategy_alert_message](#strategy_alert_message)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Bar states 5](../user manual/concepts/bar_states.md) | [Bar states 6](../user manual/concepts/bar_states.md) | [Chart information 7](../user manual/concepts/chart_information.md) | [Chart information 8](../user manual/concepts/chart_information.md) | [Inputs 9](../user manual/concepts/inputs.md) | [Inputs 10](../user manual/concepts/inputs.md) | [Libraries 11](../user manual/concepts/libraries.md) | [Libraries 12](../user manual/concepts/libraries.md) | [Non-standard charts data 13](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 14](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 15](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 16](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 17](../user manual/concepts/repainting.md) | [Repainting 18](../user manual/concepts/repainting.md) | [Sessions 19](../user manual/concepts/sessions.md) | [Sessions 20](../user manual/concepts/sessions.md) | [Strategies 21](../user manual/concepts/strategies.md) | [Strategies 22](../user manual/concepts/strategies.md) | [Strings 23](../user manual/concepts/strings.md) | [Strings 24](../user manual/concepts/strings.md) | [Time 25](built_in_variables.md#time) | [Time 26](built_in_variables.md#time) | [Timeframes 27](../user manual/concepts/timeframes.md) | [Timeframes 28](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 29](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 30](../user manual/errors_and_warnings/CE10101.md) | [Overview 31](../user manual/errors_and_warnings/overview.md) | [Overview 32](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 33](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 34](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 35](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 36](../user manual/errors_and_warnings/RE10143.md) | [Alerts 37](../user manual/faq/alerts.md) | [Alerts 38](../user manual/faq/alerts.md) | [Data structures 39](../user manual/faq/data_structures.md) | [Data structures 40](../user manual/faq/data_structures.md) | [Functions 41](../user manual/faq/functions.md) | [Functions 42](../user manual/faq/functions.md) | [FAQ 43](../user manual/faq/general.md) | [FAQ 44](../user manual/faq/general.md) | [Indicators 45](../user manual/faq/indicators.md) | [Indicators 46](../user manual/faq/indicators.md) | [Programming 47](../user manual/faq/programming.md) | [Programming 48](../user manual/faq/programming.md) | [Strategies 49](../user manual/faq/strategies.md) | [Strategies 50](../user manual/faq/strategies.md) | [Strings and formatting 51](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 52](../user manual/faq/strings_and_formatting.md) | [Techniques 53](../user manual/faq/techniques.md) | [Techniques 54](../user manual/faq/techniques.md) | [Times, dates, and sessions 55](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 56](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 57](../user manual/faq/variables_and_operators.md) | [Variables and operators 58](../user manual/faq/variables_and_operators.md) | [Visuals 59](../user manual/faq/visuals.md) | [Visuals 60](../user manual/faq/visuals.md) | [Arrays 61](../user manual/language/arrays.md) | [Arrays 62](../user manual/language/arrays.md) | [Built-ins 63](../user manual/language/built_ins.md) | [Built-ins 64](../user manual/language/built_ins.md) | [Conditional structures 65](../user manual/language/conditional_structures.md) | [Conditional structures 66](../user manual/language/conditional_structures.md) | [Declaration statements 67](../user manual/language/declaration_statements.md) | [Declaration statements 68](../user manual/language/declaration_statements.md) | [Enums 69](../user manual/language/enums.md) | [Enums 70](../user manual/language/enums.md) | [Execution model 71](../user manual/language/execution_model.md) | [Execution model 72](../user manual/language/execution_model.md) | [Loops 73](../user manual/language/loops.md) | [Loops 74](../user manual/language/loops.md) | [Maps 75](../user manual/language/maps.md) | [Maps 76](../user manual/language/maps.md) | [Matrices 77](../user manual/language/matrices.md) | [Matrices 78](../user manual/language/matrices.md) | [Methods 79](../user manual/language/methods.md) | [Methods 80](../user manual/language/methods.md) | [Objects 81](../user manual/language/objects.md) | [Objects 82](../user manual/language/objects.md) | [Operators 83](../user manual/language/operators.md) | [Operators 84](../user manual/language/operators.md) | [Script structure 85](../user manual/language/script_structure.md) | [Script structure 86](../user manual/language/script_structure.md) | [Type system 87](../user manual/language/type_system.md) | [Type system 88](../user manual/language/type_system.md) | [User-defined functions 89](../user manual/language/user_defined_functions.md) | [User-defined functions 90](../user manual/language/user_defined_functions.md) | [Variable declarations 91](../user manual/language/variable_declarations.md) | [Variable declarations 92](../user manual/language/variable_declarations.md) | [To Pine Script® version 4 93](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 94](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 95](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 96](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 97](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 98](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 99](../user manual/primer/first_indicator.md) | [First indicator 100](../user manual/primer/first_indicator.md) | [Release notes 101](../user manual/release_notes/release_notes.md) | [Release notes 102](../user manual/release_notes/release_notes.md) | [Colors 103](../user manual/visuals/colors.md) | [Colors 104](../user manual/visuals/colors.md) | [Fills 105](../user manual/visuals/fills.md) | [Fills 106](../user manual/visuals/fills.md) | [Levels 107](../user manual/visuals/levels.md) | [Levels 108](../user manual/visuals/levels.md) | [Lines and boxes 109](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 110](../user manual/visuals/lines_and_boxes.md) | [Overview 111](../user manual/visuals/overview.md) | [Overview 112](../user manual/visuals/overview.md) | [Plots 113](../user manual/visuals/plots.md) | [Plots 114](../user manual/visuals/plots.md) | [Text and shapes 115](../user manual/visuals/text_and_shapes.md) | [Text and shapes 116](../user manual/visuals/text_and_shapes.md) | [Debugging 117](../user manual/writing_scripts/debugging.md) | [Debugging 118](../user manual/writing_scripts/debugging.md) | [Limitations 119](../user manual/writing_scripts/limitations.md) | [Limitations 120](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 121](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 122](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 123](../user manual/writing_scripts/publishing.md) | [Publishing scripts 124](../user manual/writing_scripts/publishing.md) | [Style guide 125](../user manual/writing_scripts/style_guide.md) | [Style guide 126](../user manual/writing_scripts/style_guide.md)  



---

## @variable

If placed above a variable declaration, it adds a custom description for the variable.

The Pine Editor's autosuggest uses this description and displays it when a user hovers over the variable name.

Example

```
//@version=6
indicator("New high over the last 20 bars", overlay = true)

//@type A point on a chart.
//@field index The index of the bar where the point is located, i.e., its `x` coordinate.
//@field price The price where the point is located, i.e., its `y` coordinate.
type Point
    int index
    float price

//@variable If the current `high` is the highest over the last 20 bars, returns a new `Point` instance, `na` otherwise.
Point highest = na

if ta.highestbars(high, 20) == 0
    highest := Point.new(bar_index, high)
    label.new(highest.index, highest.price, str.tostring(highest.price))
```

### See also

Related terms: [description](#description), [enum](#enum), [export](#export), [field](#field), [function](#function), [param](#param), [returns](#returns), [strategy_alert_message](#strategy_alert_message)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 8](../user manual/concepts/repainting.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Strategies 10](../user manual/concepts/strategies.md) | [Strings 11](../user manual/concepts/strings.md) | [Time 12](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 13](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 14](../user manual/errors_and_warnings/CW10003.md) | [Overview 15](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 16](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 17](../user manual/errors_and_warnings/RE10143.md) | [Alerts 18](../user manual/faq/alerts.md) | [Data structures 19](../user manual/faq/data_structures.md) | [Functions 20](../user manual/faq/functions.md) | [FAQ 21](../user manual/faq/general.md) | [Other data and timeframes 22](../user manual/faq/other_data_and_timeframes.md) | [Programming 23](../user manual/faq/programming.md) | [Strategies 24](../user manual/faq/strategies.md) | [Techniques 25](../user manual/faq/techniques.md) | [Times, dates, and sessions 26](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 27](../user manual/faq/variables_and_operators.md) | [Visuals 28](../user manual/faq/visuals.md) | [Arrays 29](../user manual/language/arrays.md) | [Built-ins 30](../user manual/language/built_ins.md) | [Conditional structures 31](../user manual/language/conditional_structures.md) | [Declaration statements 32](../user manual/language/declaration_statements.md) | [Enums 33](../user manual/language/enums.md) | [Execution model 34](../user manual/language/execution_model.md) | [Loops 35](../user manual/language/loops.md) | [Maps 36](../user manual/language/maps.md) | [Matrices 37](../user manual/language/matrices.md) | [Methods 38](../user manual/language/methods.md) | [Objects 39](../user manual/language/objects.md) | [Operators 40](../user manual/language/operators.md) | [Script structure 41](../user manual/language/script_structure.md) | [Type system 42](../user manual/language/type_system.md) | [User-defined functions 43](../user manual/language/user_defined_functions.md) | [Variable declarations 44](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 45](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 46](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 47](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 48](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 49](../user manual/primer/first_indicator.md) | [Next steps 50](../user manual/primer/next_steps.md) | [Release notes 51](../user manual/release_notes/release_notes.md) | [Bar plotting 52](../user manual/visuals/bar_plotting.md) | [Colors 53](../user manual/visuals/colors.md) | [Fills 54](../user manual/visuals/fills.md) | [Lines and boxes 55](../user manual/visuals/lines_and_boxes.md) | [Overview 56](../user manual/visuals/overview.md) | [Plots 57](../user manual/visuals/plots.md) | [Tables 58](../user manual/visuals/tables.md) | [Text and shapes 59](../user manual/visuals/text_and_shapes.md) | [Debugging 60](../user manual/writing_scripts/debugging.md) | [Limitations 61](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 62](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 63](../user manual/writing_scripts/style_guide.md)  



---

## @version=

Specifies the Pine Script® version that the script will use. The number in this annotation should not be confused with the script's version number, which updates on every saved change to the code.

Example

```
//@version=6
indicator("Pine v6 Indicator")
plot(close)
```

Example

```
//This indicator has no version annotation, so it will try to use v1.
//Pine Script® v1 has no function named `indicator()`, so the script will not compile.
indicator("Pine v1 Indicator")
plot(close)
```

Remarks

The version should always be specified. Otherwise, for compatibility reasons, the script will be compiled using Pine Script® v1, which lacks most of the newer features and is bound to confuse. This annotation can be anywhere within a script, but we recommend placing it at the top of the code for readability.

### See also

Related terms: [description](#description), [enum](#enum), [export](#export), [field](#field), [function](#function), [param](#param), [returns](#returns), [strategy_alert_message](#strategy_alert_message)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](built_in_variables.md#time) | [Timeframes 14](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 15](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 16](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 17](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 18](../user manual/errors_and_warnings/RE10143.md) | [Alerts 19](../user manual/faq/alerts.md) | [Data structures 20](../user manual/faq/data_structures.md) | [Functions 21](../user manual/faq/functions.md) | [FAQ 22](../user manual/faq/general.md) | [Indicators 23](../user manual/faq/indicators.md) | [Other data and timeframes 24](../user manual/faq/other_data_and_timeframes.md) | [Programming 25](../user manual/faq/programming.md) | [Strategies 26](../user manual/faq/strategies.md) | [Strings and formatting 27](../user manual/faq/strings_and_formatting.md) | [Techniques 28](../user manual/faq/techniques.md) | [Times, dates, and sessions 29](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 30](../user manual/faq/variables_and_operators.md) | [Visuals 31](../user manual/faq/visuals.md) | [Arrays 32](../user manual/language/arrays.md) | [Conditional structures 33](../user manual/language/conditional_structures.md) | [Declaration statements 34](../user manual/language/declaration_statements.md) | [Enums 35](../user manual/language/enums.md) | [Execution model 36](../user manual/language/execution_model.md) | [Loops 37](../user manual/language/loops.md) | [Maps 38](../user manual/language/maps.md) | [Matrices 39](../user manual/language/matrices.md) | [Methods 40](../user manual/language/methods.md) | [Objects 41](../user manual/language/objects.md) | [Operators 42](../user manual/language/operators.md) | [Script structure 43](../user manual/language/script_structure.md) | [Type system 44](../user manual/language/type_system.md) | [User-defined functions 45](../user manual/language/user_defined_functions.md) | [Variable declarations 46](../user manual/language/variable_declarations.md) | [To Pine Script® version 2 47](../user manual/migration_guides/to_pine_version_2.md) | [To Pine Script® version 3 48](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 49](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 50](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 51](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 52](../user manual/primer/first_indicator.md) | [First steps 53](../user manual/primer/first_steps.md) | [Next steps 54](../user manual/primer/next_steps.md) | [Release notes 55](../user manual/release_notes/release_notes.md) | [Backgrounds 56](../user manual/visuals/backgrounds.md) | [Bar coloring 57](../user manual/visuals/bar_coloring.md) | [Bar plotting 58](../user manual/visuals/bar_plotting.md) | [Colors 59](../user manual/visuals/colors.md) | [Fills 60](../user manual/visuals/fills.md) | [Levels 61](../user manual/visuals/levels.md) | [Lines and boxes 62](../user manual/visuals/lines_and_boxes.md) | [Overview 63](../user manual/visuals/overview.md) | [Plots 64](../user manual/visuals/plots.md) | [Tables 65](../user manual/visuals/tables.md) | [Text and shapes 66](../user manual/visuals/text_and_shapes.md) | [Debugging 67](../user manual/writing_scripts/debugging.md) | [Limitations 68](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 69](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 70](../user manual/writing_scripts/publishing.md) | [Style guide 71](../user manual/writing_scripts/style_guide.md)  



---
