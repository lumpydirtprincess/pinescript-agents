# Built In Variables

## ask

The ask price at the time of the current tick, which represents the lowest price an active seller will accept for the instrument at its current value. This information is available only on the "1T" timeframe. On other timeframes, the variable's value is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Type

series float

Remarks

If the bid/ask values change since the last tick but no new trades are made, these changes will not be reflected in the value of this variable. It is only updated on new ticks.

### See also

Related terms: [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2), [hlc3](#hlc3)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Repainting 2](../user manual/concepts/repainting.md) | [Next steps 3](../user manual/primer/next_steps.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## bar_index

Current bar index. Numbering is zero-based, index of the first bar is 0.

Type

series int

Example

```
//@version=6
indicator("bar_index")
plot(bar_index)
plot(bar_index > 5000 ? close : 0)
```

Remarks

Note that **bar_index** has replaced **n** variable in version 4.

Note that bar indexing starts from 0 on the first historical bar.

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [ask](#ask), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2), [hlc3](#hlc3)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 6](../user manual/concepts/repainting.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Strategies 8](../user manual/concepts/strategies.md) | [Strings 9](../user manual/concepts/strings.md) | [Time 10](#time) | [The condition of the “X” statement must evaluate to a “bool” value 11](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 12](../user manual/errors_and_warnings/CW10003.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 13](../user manual/errors_and_warnings/RE10143.md) | [Alerts 14](../user manual/faq/alerts.md) | [Data structures 15](../user manual/faq/data_structures.md) | [Functions 16](../user manual/faq/functions.md) | [FAQ 17](../user manual/faq/general.md) | [Indicators 18](../user manual/faq/indicators.md) | [Programming 19](../user manual/faq/programming.md) | [Strategies 20](../user manual/faq/strategies.md) | [Strings and formatting 21](../user manual/faq/strings_and_formatting.md) | [Techniques 22](../user manual/faq/techniques.md) | [Times, dates, and sessions 23](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 24](../user manual/faq/variables_and_operators.md) | [Visuals 25](../user manual/faq/visuals.md) | [Arrays 26](../user manual/language/arrays.md) | [Conditional structures 27](../user manual/language/conditional_structures.md) | [Declaration statements 28](../user manual/language/declaration_statements.md) | [Execution model 29](../user manual/language/execution_model.md) | [Loops 30](../user manual/language/loops.md) | [Maps 31](../user manual/language/maps.md) | [Matrices 32](../user manual/language/matrices.md) | [Methods 33](../user manual/language/methods.md) | [Objects 34](../user manual/language/objects.md) | [Script structure 35](../user manual/language/script_structure.md) | [Type system 36](../user manual/language/type_system.md) | [User-defined functions 37](../user manual/language/user_defined_functions.md) | [Variable declarations 38](../user manual/language/variable_declarations.md) | [To Pine Script® version 4 39](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 6 40](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 41](../user manual/release_notes/release_notes.md) | [Fills 42](../user manual/visuals/fills.md) | [Lines and boxes 43](../user manual/visuals/lines_and_boxes.md) | [Overview 44](../user manual/visuals/overview.md) | [Plots 45](../user manual/visuals/plots.md) | [Text and shapes 46](../user manual/visuals/text_and_shapes.md) | [Debugging 47](../user manual/writing_scripts/debugging.md) | [Limitations 48](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 49](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 50](../user manual/writing_scripts/style_guide.md)  

References: [last_bar_index](https://www.tradingview.com/pine-script-reference/v6/#var_last_bar_index), [barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst), [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast), [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime)  



---

## bid

The bid price at the time of the current tick, which represents the highest price an active buyer is willing to pay for the instrument at its current value. This information is available only on the "1T" timeframe. On other timeframes, the variable's value is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Type

series float

Remarks

If the bid/ask values change since the last tick but no new trades are made, these changes will not be reflected in the value of this variable. It is only updated on new ticks.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2), [hlc3](#hlc3)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask)  



---

## close

Close price of the current bar when it has closed, or last traded price of a yet incomplete, realtime bar.

Type

series float

Remarks

Previous values may be accessed with square brackets operator \[\], e.g. close\[1\], close\[2\].

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2), [hlc3](#hlc3)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 14](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 15](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 16](../user manual/errors_and_warnings/RE10143.md) | [Alerts 17](../user manual/faq/alerts.md) | [Data structures 18](../user manual/faq/data_structures.md) | [Functions 19](../user manual/faq/functions.md) | [FAQ 20](../user manual/faq/general.md) | [Indicators 21](../user manual/faq/indicators.md) | [Other data and timeframes 22](../user manual/faq/other_data_and_timeframes.md) | [Programming 23](../user manual/faq/programming.md) | [Strategies 24](../user manual/faq/strategies.md) | [Strings and formatting 25](../user manual/faq/strings_and_formatting.md) | [Techniques 26](../user manual/faq/techniques.md) | [Times, dates, and sessions 27](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 28](../user manual/faq/variables_and_operators.md) | [Visuals 29](../user manual/faq/visuals.md) | [Arrays 30](../user manual/language/arrays.md) | [Built-ins 31](../user manual/language/built_ins.md) | [Conditional structures 32](../user manual/language/conditional_structures.md) | [Declaration statements 33](../user manual/language/declaration_statements.md) | [Enums 34](../user manual/language/enums.md) | [Execution model 35](../user manual/language/execution_model.md) | [Loops 36](../user manual/language/loops.md) | [Maps 37](../user manual/language/maps.md) | [Matrices 38](../user manual/language/matrices.md) | [Methods 39](../user manual/language/methods.md) | [Objects 40](../user manual/language/objects.md) | [Operators 41](../user manual/language/operators.md) | [Script structure 42](../user manual/language/script_structure.md) | [Type system 43](../user manual/language/type_system.md) | [User-defined functions 44](../user manual/language/user_defined_functions.md) | [Variable declarations 45](../user manual/language/variable_declarations.md) | [To Pine Script® version 2 46](../user manual/migration_guides/to_pine_version_2.md) | [To Pine Script® version 3 47](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 48](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 49](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 50](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 51](../user manual/primer/first_indicator.md) | [Next steps 52](../user manual/primer/next_steps.md) | [Release notes 53](../user manual/release_notes/release_notes.md) | [Bar coloring 54](../user manual/visuals/bar_coloring.md) | [Bar plotting 55](../user manual/visuals/bar_plotting.md) | [Colors 56](../user manual/visuals/colors.md) | [Fills 57](../user manual/visuals/fills.md) | [Levels 58](../user manual/visuals/levels.md) | [Lines and boxes 59](../user manual/visuals/lines_and_boxes.md) | [Overview 60](../user manual/visuals/overview.md) | [Plots 61](../user manual/visuals/plots.md) | [Tables 62](../user manual/visuals/tables.md) | [Text and shapes 63](../user manual/visuals/text_and_shapes.md) | [Debugging 64](../user manual/writing_scripts/debugging.md) | [Limitations 65](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 66](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 67](../user manual/writing_scripts/style_guide.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## dayofmonth

The day number of the month, in the exchange time zone, calculated from the bar's opening UNIX timestamp.

Type

series int

Remarks

This variable always references the day number corresponding to the bar's opening time. Consequently, for symbols with overnight sessions (e.g., "EURUSD", where the "Monday" session starts on Sunday at 17:00 in exchange time), the value may represent a day from the previous week rather than the session's primary trading day.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2), [hlc3](#hlc3)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Time 3](#time) | [Time 4](#time) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md) | [Type system 7](../user manual/language/type_system.md) | [Type system 8](../user manual/language/type_system.md) | [Release notes 9](../user manual/release_notes/release_notes.md) | [Release notes 10](../user manual/release_notes/release_notes.md)  

References: [dayofmonth()](#dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## dayofweek

The day number of the week, in the exchange time zone, calculated from the bar's opening UNIX timestamp.

Type

series int

Remarks

This variable always references the day number corresponding to the bar's opening time. Consequently, for symbols with overnight sessions (e.g., "EURUSD", where the "Monday" session starts on Sunday at 17:00 in exchange time), the value may represent a day from the previous week rather than the session's primary trading day.

You can use [dayofweek.sunday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.sunday), [dayofweek.monday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.monday), [dayofweek.tuesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.tuesday), [dayofweek.wednesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.wednesday), [dayofweek.thursday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.thursday), [dayofweek.friday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.friday) and [dayofweek.saturday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.saturday) variables for comparisons.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [high](#high), [hl2](#hl2), [hlc3](#hlc3)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Sessions 4](../user manual/concepts/sessions.md) | [Time 5](#time) | [Time 6](#time) | [FAQ 7](../user manual/faq/general.md) | [FAQ 8](../user manual/faq/general.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Type system 11](../user manual/language/type_system.md) | [Type system 12](../user manual/language/type_system.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Release notes 14](../user manual/release_notes/release_notes.md)  

References: [dayofweek()](#dayofweek), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## high

Current high price.

Type

series float

Remarks

Previous values may be accessed with square brackets operator \[\], e.g. high\[1\], high\[2\].

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [hl2](#hl2), [hlc3](#hlc3)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](#time) | [The condition of the “X” statement must evaluate to a “bool” value 14](../user manual/errors_and_warnings/CE10101.md) | [Memory limits exceeded 15](../user manual/errors_and_warnings/RE10139.md) | [Alerts 16](../user manual/faq/alerts.md) | [Data structures 17](../user manual/faq/data_structures.md) | [Functions 18](../user manual/faq/functions.md) | [FAQ 19](../user manual/faq/general.md) | [Indicators 20](../user manual/faq/indicators.md) | [Other data and timeframes 21](../user manual/faq/other_data_and_timeframes.md) | [Programming 22](../user manual/faq/programming.md) | [Strategies 23](../user manual/faq/strategies.md) | [Strings and formatting 24](../user manual/faq/strings_and_formatting.md) | [Techniques 25](../user manual/faq/techniques.md) | [Times, dates, and sessions 26](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 27](../user manual/faq/variables_and_operators.md) | [Visuals 28](../user manual/faq/visuals.md) | [Arrays 29](../user manual/language/arrays.md) | [Built-ins 30](../user manual/language/built_ins.md) | [Conditional structures 31](../user manual/language/conditional_structures.md) | [Declaration statements 32](../user manual/language/declaration_statements.md) | [Execution model 33](../user manual/language/execution_model.md) | [Loops 34](../user manual/language/loops.md) | [Maps 35](../user manual/language/maps.md) | [Matrices 36](../user manual/language/matrices.md) | [Objects 37](../user manual/language/objects.md) | [Operators 38](../user manual/language/operators.md) | [Script structure 39](../user manual/language/script_structure.md) | [Type system 40](../user manual/language/type_system.md) | [Variable declarations 41](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 42](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 5 43](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 44](../user manual/migration_guides/to_pine_version_6.md) | [First steps 45](../user manual/primer/first_steps.md) | [Release notes 46](../user manual/release_notes/release_notes.md) | [Bar coloring 47](../user manual/visuals/bar_coloring.md) | [Bar plotting 48](../user manual/visuals/bar_plotting.md) | [Colors 49](../user manual/visuals/colors.md) | [Fills 50](../user manual/visuals/fills.md) | [Lines and boxes 51](../user manual/visuals/lines_and_boxes.md) | [Overview 52](../user manual/visuals/overview.md) | [Plots 53](../user manual/visuals/plots.md) | [Tables 54](../user manual/visuals/tables.md) | [Text and shapes 55](../user manual/visuals/text_and_shapes.md) | [Debugging 56](../user manual/writing_scripts/debugging.md) | [Limitations 57](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 58](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## hl2

Is a shortcut for (high + low)/2

Type

series float

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hlc3](#hlc3)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 5](../user manual/concepts/strategies.md) | [Functions 6](../user manual/faq/functions.md) | [Times, dates, and sessions 7](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 8](../user manual/language/built_ins.md) | [Conditional structures 9](../user manual/language/conditional_structures.md) | [Declaration statements 10](../user manual/language/declaration_statements.md) | [Loops 11](../user manual/language/loops.md) | [Type system 12](../user manual/language/type_system.md) | [Variable declarations 13](../user manual/language/variable_declarations.md) | [Release notes 14](../user manual/release_notes/release_notes.md) | [Colors 15](../user manual/visuals/colors.md) | [Lines and boxes 16](../user manual/visuals/lines_and_boxes.md) | [Plots 17](../user manual/visuals/plots.md) | [Debugging 18](../user manual/writing_scripts/debugging.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## hlc3

Is a shortcut for (high + low + close)/3

Type

series float

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Functions 4](../user manual/faq/functions.md) | [Strategies 5](../user manual/faq/strategies.md) | [Built-ins 6](../user manual/language/built_ins.md) | [Backgrounds 7](../user manual/visuals/backgrounds.md) | [Lines and boxes 8](../user manual/visuals/lines_and_boxes.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## hlcc4

Is a shortcut for (high + low + close + close)/4

Type

series float

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Type system 4](../user manual/language/type_system.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## hour

Current bar hour in exchange timezone.

Type

series int

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Time 9](#time) | [Time 10](#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [Timeframes 12](../user manual/concepts/timeframes.md) | [Other data and timeframes 13](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 14](../user manual/faq/other_data_and_timeframes.md) | [Times, dates, and sessions 15](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 16](../user manual/faq/times_dates_and_sessions.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Release notes 18](../user manual/release_notes/release_notes.md) | [Limitations 19](../user manual/writing_scripts/limitations.md) | [Limitations 20](../user manual/writing_scripts/limitations.md) | [Style guide 21](../user manual/writing_scripts/style_guide.md) | [Style guide 22](../user manual/writing_scripts/style_guide.md)  

References: [hour()](#hour), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## label.all

Returns an array filled with all the current labels drawn by the script.

Type

array<label>

Example

```
//@version=6
indicator("label.all")
//delete all labels
label.new(bar_index, close)
a_allLabels = label.all
if array.size(a_allLabels) > 0
    for i = 0 to array.size(a_allLabels) - 1
        label.delete(array.get(a_allLabels, i))
```

Remarks

The array is read-only. Index zero of the array is the ID of the oldest object on the chart.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [Visuals 3](../user manual/faq/visuals.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Text and shapes 5](../user manual/visuals/text_and_shapes.md) | [Debugging 6](../user manual/writing_scripts/debugging.md)  

References: [label.new()](built_in_functions.md#label.new), [line.all](https://www.tradingview.com/pine-script-reference/v6/#var_line.all), [box.all](https://www.tradingview.com/pine-script-reference/v6/#var_box.all), [table.all](https://www.tradingview.com/pine-script-reference/v6/#var_table.all)  



---

## last_bar_index

Bar index of the last chart bar. Bar indices begin at zero on the first bar.

Type

series int

Example

```
//@version=6
strategy("Mark Last X Bars For Backtesting", overlay = true, calc_on_every_tick = true)
lastBarsFilterInput = input.int(100, "Bars Count:")
// Here, we store the 'last_bar_index' value that is known from the beginning of the script's calculation.
// The 'last_bar_index' will change when new real-time bars appear, so we declare 'lastbar' with the 'var' keyword.
var lastbar = last_bar_index
// Check if the current bar_index is 'lastBarsFilterInput' removed from the last bar on the chart, or the chart is traded in real-time.
allowedToTrade = (lastbar - bar_index <= lastBarsFilterInput) or barstate.isrealtime
bgcolor(allowedToTrade ? color.new(color.green, 80) : na)
```

Returns

Last historical bar index for closed markets, or the real-time bar index for open markets.

Remarks

Please note that using this variable can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Variables and operators 3](../user manual/faq/variables_and_operators.md) | [Maps 4](../user manual/language/maps.md) | [Matrices 5](../user manual/language/matrices.md) | [Methods 6](../user manual/language/methods.md) | [Variable declarations 7](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 8](../user manual/migration_guides/to_pine_version_6.md) | [Limitations 9](../user manual/writing_scripts/limitations.md)  

References: [bar_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index), [last_bar_time](https://www.tradingview.com/pine-script-reference/v6/#var_last_bar_time), [barstate.ishistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.ishistory), [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime)  



---

## last_bar_time

Time in UNIX format of the last chart bar. It is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

Type

series int

Remarks

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

Note that this variable returns the timestamp based on the time of the bar's open.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Time 3](#time) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Variable declarations 5](../user manual/language/variable_declarations.md) | [Debugging 6](../user manual/writing_scripts/debugging.md)  

References: [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow), [timestamp()](built_in_functions.md#timestamp), [last_bar_index](https://www.tradingview.com/pine-script-reference/v6/#var_last_bar_index)  



---

## linefill.all

Returns an array filled with all the current linefill objects drawn by the script.

Type

array<linefill>

Remarks

The array is read-only. Index zero of the array is the ID of the oldest object on the chart.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  



---

## low

Current low price.

Type

series float

Remarks

Previous values may be accessed with square brackets operator \[\], e.g. low\[1\], low\[2\].

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 8](../user manual/concepts/repainting.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Strategies 10](../user manual/concepts/strategies.md) | [Strings 11](../user manual/concepts/strings.md) | [Time 12](#time) | [Memory limits exceeded 13](../user manual/errors_and_warnings/RE10139.md) | [Alerts 14](../user manual/faq/alerts.md) | [Data structures 15](../user manual/faq/data_structures.md) | [Functions 16](../user manual/faq/functions.md) | [Indicators 17](../user manual/faq/indicators.md) | [Other data and timeframes 18](../user manual/faq/other_data_and_timeframes.md) | [Programming 19](../user manual/faq/programming.md) | [Strategies 20](../user manual/faq/strategies.md) | [Techniques 21](../user manual/faq/techniques.md) | [Times, dates, and sessions 22](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 23](../user manual/faq/variables_and_operators.md) | [Visuals 24](../user manual/faq/visuals.md) | [Arrays 25](../user manual/language/arrays.md) | [Built-ins 26](../user manual/language/built_ins.md) | [Conditional structures 27](../user manual/language/conditional_structures.md) | [Declaration statements 28](../user manual/language/declaration_statements.md) | [Execution model 29](../user manual/language/execution_model.md) | [Loops 30](../user manual/language/loops.md) | [Maps 31](../user manual/language/maps.md) | [Matrices 32](../user manual/language/matrices.md) | [Script structure 33](../user manual/language/script_structure.md) | [Type system 34](../user manual/language/type_system.md) | [Variable declarations 35](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 36](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 37](../user manual/release_notes/release_notes.md) | [Bar coloring 38](../user manual/visuals/bar_coloring.md) | [Bar plotting 39](../user manual/visuals/bar_plotting.md) | [Colors 40](../user manual/visuals/colors.md) | [Fills 41](../user manual/visuals/fills.md) | [Lines and boxes 42](../user manual/visuals/lines_and_boxes.md) | [Overview 43](../user manual/visuals/overview.md) | [Plots 44](../user manual/visuals/plots.md) | [Text and shapes 45](../user manual/visuals/text_and_shapes.md) | [Debugging 46](../user manual/writing_scripts/debugging.md) | [Limitations 47](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 48](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## minute

Current bar minute in exchange timezone.

Type

series int

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 5](../user manual/concepts/sessions.md) | [Sessions 6](../user manual/concepts/sessions.md) | [Time 7](#time) | [Time 8](#time) | [Timeframes 9](../user manual/concepts/timeframes.md) | [Timeframes 10](../user manual/concepts/timeframes.md) | [Memory limits exceeded 11](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 12](../user manual/errors_and_warnings/RE10139.md) | [Strategies 13](../user manual/faq/strategies.md) | [Strategies 14](../user manual/faq/strategies.md) | [Times, dates, and sessions 15](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 16](../user manual/faq/times_dates_and_sessions.md) | [Arrays 17](../user manual/language/arrays.md) | [Arrays 18](../user manual/language/arrays.md) | [Declaration statements 19](../user manual/language/declaration_statements.md) | [Declaration statements 20](../user manual/language/declaration_statements.md) | [Release notes 21](../user manual/release_notes/release_notes.md) | [Release notes 22](../user manual/release_notes/release_notes.md) | [Debugging 23](../user manual/writing_scripts/debugging.md) | [Debugging 24](../user manual/writing_scripts/debugging.md) | [Limitations 25](../user manual/writing_scripts/limitations.md) | [Limitations 26](../user manual/writing_scripts/limitations.md) | [Style guide 27](../user manual/writing_scripts/style_guide.md) | [Style guide 28](../user manual/writing_scripts/style_guide.md)  

References: [minute()](#minute), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## month

Current bar month in exchange timezone.

Type

series int

Remarks

Note that this variable returns the month based on the time of the bar's open. For overnight sessions (e.g. EURUSD, where Monday session starts on Sunday, 17:00) this value can be lower by 1 than the month of the trading day.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Time 5](#time) | [Time 6](#time) | [The condition of the “X” statement must evaluate to a “bool” value 7](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 8](../user manual/errors_and_warnings/CE10101.md) | [Memory limits exceeded 9](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 10](../user manual/errors_and_warnings/RE10139.md) | [Strategies 11](../user manual/faq/strategies.md) | [Strategies 12](../user manual/faq/strategies.md) | [Times, dates, and sessions 13](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 14](../user manual/faq/times_dates_and_sessions.md) | [Release notes 15](../user manual/release_notes/release_notes.md) | [Release notes 16](../user manual/release_notes/release_notes.md)  

References: [month()](#month), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## na

A keyword signifying "not available", indicating that a variable has no assigned value.

Type

simple na

Example

```
//@version=6
indicator("na")
// CORRECT
// Plot no value when on bars zero to nine. Plot `close` on other bars.
plot(bar_index < 10 ? na : close)
// CORRECT ALTERNATIVE
// Initialize `a` to `na`. Reassign `close` to `a` on bars 10 and later.
float a = na
if bar_index >= 10
    a := close
plot(a)

// INCORRECT
// Trying to test the preceding bar's `close` for `na`.
// The next line, if uncommented, will cause a compilation error, because direct comparison with `na` is not allowed.
// plot(close[1] == na ? close : close[1])
// CORRECT
// Use the `na()` function to test for `na`.
plot(na(close[1]) ? close : close[1])
// CORRECT ALTERNATIVE
// `nz()` tests `close[1]` for `na`. It returns `close[1]` if it is not `na`, and `close` if it is.
plot(nz(close[1], close))
```

Remarks

Do not use this variable with [comparison operators](https://www.tradingview.com/pine-script-docs/language/operators/#comparison-operators) to test values for `na`, as it might lead to unexpected behavior. Instead, use the [na()](#na) function. Note that `na` can be used to initialize variables when the initialization statement also specifies the variable's type.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Bar states 4](../user manual/concepts/bar_states.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Libraries 7](../user manual/concepts/libraries.md) | [Libraries 8](../user manual/concepts/libraries.md) | [Non-standard charts data 9](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 10](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 11](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 12](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 13](../user manual/concepts/repainting.md) | [Repainting 14](../user manual/concepts/repainting.md) | [Sessions 15](../user manual/concepts/sessions.md) | [Sessions 16](../user manual/concepts/sessions.md) | [Strategies 17](../user manual/concepts/strategies.md) | [Strategies 18](../user manual/concepts/strategies.md) | [Strings 19](../user manual/concepts/strings.md) | [Strings 20](../user manual/concepts/strings.md) | [Time 21](#time) | [Time 22](#time) | [The condition of the “X” statement must evaluate to a “bool” value 23](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 24](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 25](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 26](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 27](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 28](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 29](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 30](../user manual/errors_and_warnings/RE10143.md) | [Alerts 31](../user manual/faq/alerts.md) | [Alerts 32](../user manual/faq/alerts.md) | [Data structures 33](../user manual/faq/data_structures.md) | [Data structures 34](../user manual/faq/data_structures.md) | [Functions 35](../user manual/faq/functions.md) | [Functions 36](../user manual/faq/functions.md) | [FAQ 37](../user manual/faq/general.md) | [FAQ 38](../user manual/faq/general.md) | [Indicators 39](../user manual/faq/indicators.md) | [Indicators 40](../user manual/faq/indicators.md) | [Other data and timeframes 41](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 42](../user manual/faq/other_data_and_timeframes.md) | [Programming 43](../user manual/faq/programming.md) | [Programming 44](../user manual/faq/programming.md) | [Strategies 45](../user manual/faq/strategies.md) | [Strategies 46](../user manual/faq/strategies.md) | [Strings and formatting 47](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 48](../user manual/faq/strings_and_formatting.md) | [Techniques 49](../user manual/faq/techniques.md) | [Techniques 50](../user manual/faq/techniques.md) | [Times, dates, and sessions 51](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 52](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 53](../user manual/faq/variables_and_operators.md) | [Variables and operators 54](../user manual/faq/variables_and_operators.md) | [Visuals 55](../user manual/faq/visuals.md) | [Visuals 56](../user manual/faq/visuals.md) | [Arrays 57](../user manual/language/arrays.md) | [Arrays 58](../user manual/language/arrays.md) | [Built-ins 59](../user manual/language/built_ins.md) | [Built-ins 60](../user manual/language/built_ins.md) | [Conditional structures 61](../user manual/language/conditional_structures.md) | [Conditional structures 62](../user manual/language/conditional_structures.md) | [Declaration statements 63](../user manual/language/declaration_statements.md) | [Declaration statements 64](../user manual/language/declaration_statements.md) | [Enums 65](../user manual/language/enums.md) | [Enums 66](../user manual/language/enums.md) | [Execution model 67](../user manual/language/execution_model.md) | [Execution model 68](../user manual/language/execution_model.md) | [Identifiers 69](../user manual/language/identifiers.md) | [Identifiers 70](../user manual/language/identifiers.md) | [Loops 71](../user manual/language/loops.md) | [Loops 72](../user manual/language/loops.md) | [Maps 73](../user manual/language/maps.md) | [Maps 74](../user manual/language/maps.md) | [Matrices 75](../user manual/language/matrices.md) | [Matrices 76](../user manual/language/matrices.md) | [Methods 77](../user manual/language/methods.md) | [Methods 78](../user manual/language/methods.md) | [Objects 79](../user manual/language/objects.md) | [Objects 80](../user manual/language/objects.md) | [Operators 81](../user manual/language/operators.md) | [Operators 82](../user manual/language/operators.md) | [Type system 83](../user manual/language/type_system.md) | [Type system 84](../user manual/language/type_system.md) | [User-defined functions 85](../user manual/language/user_defined_functions.md) | [User-defined functions 86](../user manual/language/user_defined_functions.md) | [Variable declarations 87](../user manual/language/variable_declarations.md) | [Variable declarations 88](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 89](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 3 90](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 91](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 92](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 93](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 94](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 95](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 96](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 97](../user manual/release_notes/release_notes.md) | [Release notes 98](../user manual/release_notes/release_notes.md) | [Backgrounds 99](../user manual/visuals/backgrounds.md) | [Backgrounds 100](../user manual/visuals/backgrounds.md) | [Bar coloring 101](../user manual/visuals/bar_coloring.md) | [Bar coloring 102](../user manual/visuals/bar_coloring.md) | [Bar plotting 103](../user manual/visuals/bar_plotting.md) | [Bar plotting 104](../user manual/visuals/bar_plotting.md) | [Colors 105](../user manual/visuals/colors.md) | [Colors 106](../user manual/visuals/colors.md) | [Fills 107](../user manual/visuals/fills.md) | [Fills 108](../user manual/visuals/fills.md) | [Lines and boxes 109](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 110](../user manual/visuals/lines_and_boxes.md) | [Overview 111](../user manual/visuals/overview.md) | [Overview 112](../user manual/visuals/overview.md) | [Plots 113](../user manual/visuals/plots.md) | [Plots 114](../user manual/visuals/plots.md) | [Tables 115](../user manual/visuals/tables.md) | [Tables 116](../user manual/visuals/tables.md) | [Text and shapes 117](../user manual/visuals/text_and_shapes.md) | [Text and shapes 118](../user manual/visuals/text_and_shapes.md) | [Debugging 119](../user manual/writing_scripts/debugging.md) | [Debugging 120](../user manual/writing_scripts/debugging.md) | [Limitations 121](../user manual/writing_scripts/limitations.md) | [Limitations 122](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 123](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 124](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 125](../user manual/writing_scripts/style_guide.md) | [Style guide 126](../user manual/writing_scripts/style_guide.md)  

References: [na()](#na), [nz()](built_in_functions.md#nz), [fixnan()](built_in_functions.md#fixnan)  



---

## ohlc4

Is a shortcut for (open + high + low + close)/4

Type

series float

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Strings 5](../user manual/concepts/strings.md) | [Functions 6](../user manual/faq/functions.md) | [Arrays 7](../user manual/language/arrays.md) | [Built-ins 8](../user manual/language/built_ins.md) | [Declaration statements 9](../user manual/language/declaration_statements.md) | [To Pine Script® version 6 10](../user manual/migration_guides/to_pine_version_6.md) | [Lines and boxes 11](../user manual/visuals/lines_and_boxes.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4)  



---

## open

Current open price.

Type

series float

Remarks

Previous values may be accessed with square brackets operator \[\], e.g. open\[1\], open\[2\].

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 14](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 15](../user manual/errors_and_warnings/RE10139.md) | [Alerts 16](../user manual/faq/alerts.md) | [Data structures 17](../user manual/faq/data_structures.md) | [Functions 18](../user manual/faq/functions.md) | [FAQ 19](../user manual/faq/general.md) | [Indicators 20](../user manual/faq/indicators.md) | [Other data and timeframes 21](../user manual/faq/other_data_and_timeframes.md) | [Programming 22](../user manual/faq/programming.md) | [Strategies 23](../user manual/faq/strategies.md) | [Strings and formatting 24](../user manual/faq/strings_and_formatting.md) | [Techniques 25](../user manual/faq/techniques.md) | [Times, dates, and sessions 26](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 27](../user manual/faq/variables_and_operators.md) | [Visuals 28](../user manual/faq/visuals.md) | [Arrays 29](../user manual/language/arrays.md) | [Built-ins 30](../user manual/language/built_ins.md) | [Conditional structures 31](../user manual/language/conditional_structures.md) | [Declaration statements 32](../user manual/language/declaration_statements.md) | [Execution model 33](../user manual/language/execution_model.md) | [Loops 34](../user manual/language/loops.md) | [Maps 35](../user manual/language/maps.md) | [Matrices 36](../user manual/language/matrices.md) | [Operators 37](../user manual/language/operators.md) | [Script structure 38](../user manual/language/script_structure.md) | [Type system 39](../user manual/language/type_system.md) | [User-defined functions 40](../user manual/language/user_defined_functions.md) | [Variable declarations 41](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 42](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 43](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 44](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 45](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 46](../user manual/primer/first_indicator.md) | [First steps 47](../user manual/primer/first_steps.md) | [Next steps 48](../user manual/primer/next_steps.md) | [Release notes 49](../user manual/release_notes/release_notes.md) | [Bar coloring 50](../user manual/visuals/bar_coloring.md) | [Bar plotting 51](../user manual/visuals/bar_plotting.md) | [Colors 52](../user manual/visuals/colors.md) | [Lines and boxes 53](../user manual/visuals/lines_and_boxes.md) | [Overview 54](../user manual/visuals/overview.md) | [Plots 55](../user manual/visuals/plots.md) | [Tables 56](../user manual/visuals/tables.md) | [Text and shapes 57](../user manual/visuals/text_and_shapes.md) | [Debugging 58](../user manual/writing_scripts/debugging.md) | [Limitations 59](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 60](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 61](../user manual/writing_scripts/publishing.md) | [Style guide 62](../user manual/writing_scripts/style_guide.md)  

References: [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## second

Current bar second in exchange timezone.

Type

series int

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Libraries 7](../user manual/concepts/libraries.md) | [Libraries 8](../user manual/concepts/libraries.md) | [Other timeframes and data 9](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 10](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 11](../user manual/concepts/repainting.md) | [Repainting 12](../user manual/concepts/repainting.md) | [Strategies 13](../user manual/concepts/strategies.md) | [Strategies 14](../user manual/concepts/strategies.md) | [Strings 15](../user manual/concepts/strings.md) | [Strings 16](../user manual/concepts/strings.md) | [Time 17](#time) | [Time 18](#time) | [Timeframes 19](../user manual/concepts/timeframes.md) | [Timeframes 20](../user manual/concepts/timeframes.md) | [Memory limits exceeded 21](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 22](../user manual/errors_and_warnings/RE10139.md) | [Data structures 23](../user manual/faq/data_structures.md) | [Data structures 24](../user manual/faq/data_structures.md) | [Strategies 25](../user manual/faq/strategies.md) | [Strategies 26](../user manual/faq/strategies.md) | [Times, dates, and sessions 27](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 28](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 29](../user manual/faq/variables_and_operators.md) | [Variables and operators 30](../user manual/faq/variables_and_operators.md) | [Visuals 31](../user manual/faq/visuals.md) | [Visuals 32](../user manual/faq/visuals.md) | [Arrays 33](../user manual/language/arrays.md) | [Arrays 34](../user manual/language/arrays.md) | [Conditional structures 35](../user manual/language/conditional_structures.md) | [Conditional structures 36](../user manual/language/conditional_structures.md) | [Execution model 37](../user manual/language/execution_model.md) | [Execution model 38](../user manual/language/execution_model.md) | [Loops 39](../user manual/language/loops.md) | [Loops 40](../user manual/language/loops.md) | [Maps 41](../user manual/language/maps.md) | [Maps 42](../user manual/language/maps.md) | [Matrices 43](../user manual/language/matrices.md) | [Matrices 44](../user manual/language/matrices.md) | [Objects 45](../user manual/language/objects.md) | [Objects 46](../user manual/language/objects.md) | [Operators 47](../user manual/language/operators.md) | [Operators 48](../user manual/language/operators.md) | [Script structure 49](../user manual/language/script_structure.md) | [Script structure 50](../user manual/language/script_structure.md) | [Type system 51](../user manual/language/type_system.md) | [Type system 52](../user manual/language/type_system.md) | [User-defined functions 53](../user manual/language/user_defined_functions.md) | [User-defined functions 54](../user manual/language/user_defined_functions.md) | [Variable declarations 55](../user manual/language/variable_declarations.md) | [Variable declarations 56](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 57](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 58](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 59](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 60](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 61](../user manual/primer/first_indicator.md) | [First indicator 62](../user manual/primer/first_indicator.md) | [Release notes 63](../user manual/release_notes/release_notes.md) | [Release notes 64](../user manual/release_notes/release_notes.md) | [Backgrounds 65](../user manual/visuals/backgrounds.md) | [Backgrounds 66](../user manual/visuals/backgrounds.md) | [Bar plotting 67](../user manual/visuals/bar_plotting.md) | [Bar plotting 68](../user manual/visuals/bar_plotting.md) | [Fills 69](../user manual/visuals/fills.md) | [Fills 70](../user manual/visuals/fills.md) | [Levels 71](../user manual/visuals/levels.md) | [Levels 72](../user manual/visuals/levels.md) | [Lines and boxes 73](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 74](../user manual/visuals/lines_and_boxes.md) | [Plots 75](../user manual/visuals/plots.md) | [Plots 76](../user manual/visuals/plots.md) | [Tables 77](../user manual/visuals/tables.md) | [Tables 78](../user manual/visuals/tables.md) | [Text and shapes 79](../user manual/visuals/text_and_shapes.md) | [Text and shapes 80](../user manual/visuals/text_and_shapes.md) | [Debugging 81](../user manual/writing_scripts/debugging.md) | [Debugging 82](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 83](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 84](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 85](../user manual/writing_scripts/publishing.md) | [Publishing scripts 86](../user manual/writing_scripts/publishing.md)  

References: [second()](#second), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute)  



---

## time

Current bar time in UNIX format. It is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

Type

series int

Remarks

Note that this variable returns the timestamp based on the time of the bar's open. Because of that, for overnight sessions (e.g. EURUSD, where Monday session starts on Sunday, 17:00) this variable can return time before the specified date of the trading day. For example, on EURUSD, `dayofmonth(time)` can be lower by 1 than the date of the trading day, because the bar for the current day actually opens one day prior.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Bar states 5](../user manual/concepts/bar_states.md) | [Bar states 6](../user manual/concepts/bar_states.md) | [Chart information 7](../user manual/concepts/chart_information.md) | [Chart information 8](../user manual/concepts/chart_information.md) | [Inputs 9](../user manual/concepts/inputs.md) | [Inputs 10](../user manual/concepts/inputs.md) | [Libraries 11](../user manual/concepts/libraries.md) | [Libraries 12](../user manual/concepts/libraries.md) | [Non-standard charts data 13](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 14](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 15](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 16](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 17](../user manual/concepts/repainting.md) | [Repainting 18](../user manual/concepts/repainting.md) | [Sessions 19](../user manual/concepts/sessions.md) | [Sessions 20](../user manual/concepts/sessions.md) | [Strategies 21](../user manual/concepts/strategies.md) | [Strategies 22](../user manual/concepts/strategies.md) | [Strings 23](../user manual/concepts/strings.md) | [Strings 24](../user manual/concepts/strings.md) | [Time 25](#time) | [Time 26](#time) | [Timeframes 27](../user manual/concepts/timeframes.md) | [Timeframes 28](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 29](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 30](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 31](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 32](../user manual/errors_and_warnings/CW10003.md) | [Overview 33](../user manual/errors_and_warnings/overview.md) | [Overview 34](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 35](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 36](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 37](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 38](../user manual/errors_and_warnings/RE10143.md) | [Alerts 39](../user manual/faq/alerts.md) | [Alerts 40](../user manual/faq/alerts.md) | [Data structures 41](../user manual/faq/data_structures.md) | [Data structures 42](../user manual/faq/data_structures.md) | [Functions 43](../user manual/faq/functions.md) | [Functions 44](../user manual/faq/functions.md) | [FAQ 45](../user manual/faq/general.md) | [FAQ 46](../user manual/faq/general.md) | [Indicators 47](../user manual/faq/indicators.md) | [Indicators 48](../user manual/faq/indicators.md) | [Other data and timeframes 49](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 50](../user manual/faq/other_data_and_timeframes.md) | [Strategies 51](../user manual/faq/strategies.md) | [Strategies 52](../user manual/faq/strategies.md) | [Techniques 53](../user manual/faq/techniques.md) | [Techniques 54](../user manual/faq/techniques.md) | [Times, dates, and sessions 55](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 56](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 57](../user manual/faq/variables_and_operators.md) | [Variables and operators 58](../user manual/faq/variables_and_operators.md) | [Visuals 59](../user manual/faq/visuals.md) | [Visuals 60](../user manual/faq/visuals.md) | [Arrays 61](../user manual/language/arrays.md) | [Arrays 62](../user manual/language/arrays.md) | [Built-ins 63](../user manual/language/built_ins.md) | [Built-ins 64](../user manual/language/built_ins.md) | [Conditional structures 65](../user manual/language/conditional_structures.md) | [Conditional structures 66](../user manual/language/conditional_structures.md) | [Declaration statements 67](../user manual/language/declaration_statements.md) | [Declaration statements 68](../user manual/language/declaration_statements.md) | [Execution model 69](../user manual/language/execution_model.md) | [Execution model 70](../user manual/language/execution_model.md) | [Loops 71](../user manual/language/loops.md) | [Loops 72](../user manual/language/loops.md) | [Objects 73](../user manual/language/objects.md) | [Objects 74](../user manual/language/objects.md) | [Operators 75](../user manual/language/operators.md) | [Operators 76](../user manual/language/operators.md) | [Type system 77](../user manual/language/type_system.md) | [Type system 78](../user manual/language/type_system.md) | [User-defined functions 79](../user manual/language/user_defined_functions.md) | [User-defined functions 80](../user manual/language/user_defined_functions.md) | [Variable declarations 81](../user manual/language/variable_declarations.md) | [Variable declarations 82](../user manual/language/variable_declarations.md) | [To Pine Script® version 4 83](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 84](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 85](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 86](../user manual/migration_guides/to_pine_version_5.md) | [First steps 87](../user manual/primer/first_steps.md) | [First steps 88](../user manual/primer/first_steps.md) | [Next steps 89](../user manual/primer/next_steps.md) | [Next steps 90](../user manual/primer/next_steps.md) | [Release notes 91](../user manual/release_notes/release_notes.md) | [Release notes 92](../user manual/release_notes/release_notes.md) | [Backgrounds 93](../user manual/visuals/backgrounds.md) | [Backgrounds 94](../user manual/visuals/backgrounds.md) | [Colors 95](../user manual/visuals/colors.md) | [Colors 96](../user manual/visuals/colors.md) | [Fills 97](../user manual/visuals/fills.md) | [Fills 98](../user manual/visuals/fills.md) | [Lines and boxes 99](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 100](../user manual/visuals/lines_and_boxes.md) | [Overview 101](../user manual/visuals/overview.md) | [Overview 102](../user manual/visuals/overview.md) | [Plots 103](../user manual/visuals/plots.md) | [Plots 104](../user manual/visuals/plots.md) | [Tables 105](../user manual/visuals/tables.md) | [Tables 106](../user manual/visuals/tables.md) | [Text and shapes 107](../user manual/visuals/text_and_shapes.md) | [Text and shapes 108](../user manual/visuals/text_and_shapes.md) | [Debugging 109](../user manual/writing_scripts/debugging.md) | [Debugging 110](../user manual/writing_scripts/debugging.md) | [Limitations 111](../user manual/writing_scripts/limitations.md) | [Limitations 112](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 113](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 114](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 115](../user manual/writing_scripts/publishing.md) | [Publishing scripts 116](../user manual/writing_scripts/publishing.md) | [Style guide 117](../user manual/writing_scripts/style_guide.md) | [Style guide 118](../user manual/writing_scripts/style_guide.md)  

References: [time()](#time), [time_close](https://www.tradingview.com/pine-script-reference/v6/#var_time_close), [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## time_close

The time of the current bar's close in UNIX format. It represents the number of milliseconds elapsed since 00:00:00 UTC, 1 January 1970. On tick charts and price-based charts such as Renko, line break, Kagi, point & figure, and range, this variable's series holds an [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) timestamp for the latest realtime bar (because the future closing time is unpredictable), but valid timestamps for all previous bars.

Type

series int

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Time 9](#time) | [Time 10](#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [Timeframes 12](../user manual/concepts/timeframes.md) | [Data structures 13](../user manual/faq/data_structures.md) | [Data structures 14](../user manual/faq/data_structures.md) | [Strategies 15](../user manual/faq/strategies.md) | [Strategies 16](../user manual/faq/strategies.md) | [Techniques 17](../user manual/faq/techniques.md) | [Techniques 18](../user manual/faq/techniques.md) | [Times, dates, and sessions 19](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 20](../user manual/faq/times_dates_and_sessions.md) | [To Pine Script® version 5 21](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 22](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 23](../user manual/release_notes/release_notes.md) | [Release notes 24](../user manual/release_notes/release_notes.md) | [Lines and boxes 25](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 26](../user manual/visuals/lines_and_boxes.md)  

References: [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [timenow](https://www.tradingview.com/pine-script-reference/v6/#var_timenow), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## time_tradingday

The timestamp that represents 00:00 UTC of the trading day the current bar belongs to, in UNIX format (the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970).

Type

series int

Example

```
//@version=6
indicator("Friday session")

//@variable The day of week, based on the current `time_tradingday` value.
//          Uses "UTC+0" to return the daily session's timestamp at 00:00 UTC.
int tradingDayOfWeek = dayofweek(time_tradingday, "UTC+0")

//@variable Returns `true` if the `dayofweek` represents Friday, in exchange time.
//          It might never return `true` on overnight symbols, depending on the timeframe, since the Friday session
//          starts on Thursday.
bool isFriday = dayofweek == dayofweek.friday
//@variable Returns `true` if the `tradingDayOfWeek` is Friday.
//          Differs from `isFriday` on symbols with overnight sessions and for timeframes > "1D" on others.
bool isFridaySession = tradingDayOfWeek == dayofweek.friday

// Create a horizontal line at the `dayofweek.friday` value.
hline(dayofweek.friday, "Friday value", color.gray, hline.style_dashed, 2)
// Plot the `dayofweek` and `tradingDayOfWeek` for comparison.
plot(dayofweek, "Day of week", color.blue, 2)
plot(tradingDayOfWeek, "Trading day", color.teal, 3)
// Highlight the background when `isFriday` and `isFridaySession` occur.
bgcolor(isFriday ? color.new(color.blue, 90) : na, title = "isFriday highlight")
bgcolor(isFridaySession ? color.new(color.teal, 80) : na, title = "isFridaySession highlight")
```

Remarks

This variable is helpful when working with overnight sessions, where the day's session can begin on the previous calendar day. For example, on the "FXCM:EURUSD" symbol, the Monday session starts on Sunday, 17:00, exchange time. Unlike `time`, which returns the timestamp for Sunday at 17:00 on the Monday daily bar, `time_tradingday` returns the timestamp for Monday at 00:00 UTC. When used on timeframes higher than "1D", `time_tradingday` returns the timestamp of the last trading day inside that bar (e.g., on "1W", it returns the timestamp of the final trading day within the week).

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](#time) | [Times, dates, and sessions 3](../user manual/faq/times_dates_and_sessions.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [time_close](https://www.tradingview.com/pine-script-reference/v6/#var_time_close)  



---

## timenow

Current time in UNIX format. It is the number of milliseconds that have elapsed since 00:00:00 UTC, 1 January 1970.

Type

series int

Remarks

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Strings 5](../user manual/concepts/strings.md) | [Time 6](#time) | [FAQ 7](../user manual/faq/general.md) | [Strategies 8](../user manual/faq/strategies.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Type system 10](../user manual/language/type_system.md)  

References: [timestamp()](built_in_functions.md#timestamp), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [time_close](https://www.tradingview.com/pine-script-reference/v6/#var_time_close), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## volume

Current bar volume.

Type

series float

Remarks

Previous values may be accessed with square brackets operator \[\], e.g. volume\[1\], volume\[2\].

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 8](../user manual/concepts/repainting.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Strings 10](../user manual/concepts/strings.md) | [Alerts 11](../user manual/faq/alerts.md) | [Functions 12](../user manual/faq/functions.md) | [Indicators 13](../user manual/faq/indicators.md) | [Other data and timeframes 14](../user manual/faq/other_data_and_timeframes.md) | [Techniques 15](../user manual/faq/techniques.md) | [Variables and operators 16](../user manual/faq/variables_and_operators.md) | [Arrays 17](../user manual/language/arrays.md) | [Built-ins 18](../user manual/language/built_ins.md) | [Declaration statements 19](../user manual/language/declaration_statements.md) | [Execution model 20](../user manual/language/execution_model.md) | [Loops 21](../user manual/language/loops.md) | [Maps 22](../user manual/language/maps.md) | [Matrices 23](../user manual/language/matrices.md) | [Methods 24](../user manual/language/methods.md) | [Objects 25](../user manual/language/objects.md) | [Operators 26](../user manual/language/operators.md) | [Type system 27](../user manual/language/type_system.md) | [Variable declarations 28](../user manual/language/variable_declarations.md) | [Next steps 29](../user manual/primer/next_steps.md) | [Release notes 30](../user manual/release_notes/release_notes.md) | [Colors 31](../user manual/visuals/colors.md) | [Lines and boxes 32](../user manual/visuals/lines_and_boxes.md) | [Overview 33](../user manual/visuals/overview.md) | [Plots 34](../user manual/visuals/plots.md) | [Text and shapes 35](../user manual/visuals/text_and_shapes.md) | [Debugging 36](../user manual/writing_scripts/debugging.md) | [Style guide 37](../user manual/writing_scripts/style_guide.md)  

References: [open](https://www.tradingview.com/pine-script-reference/v6/#var_open), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high), [low](https://www.tradingview.com/pine-script-reference/v6/#var_low), [close](https://www.tradingview.com/pine-script-reference/v6/#var_close), [time()](#time), [hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2), [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3), [hlcc4](https://www.tradingview.com/pine-script-reference/v6/#var_hlcc4), [ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4), [ask](https://www.tradingview.com/pine-script-reference/v6/#var_ask), [bid](https://www.tradingview.com/pine-script-reference/v6/#var_bid)  



---

## weekofyear

The week number of the year, in the exchange time zone, calculated from the bar's opening UNIX timestamp.

Type

series int

Remarks

This variable always references the week number corresponding to the bar's opening time. Consequently, for symbols with overnight sessions (e.g., "EURUSD", where the "Monday" session starts on Sunday at 17:00 in exchange time), the value may represent a previous calendar week rather than the week of the session's primary trading day.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Time 3](#time) | [Time 4](#time) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md)  

References: [weekofyear()](#weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [year](https://www.tradingview.com/pine-script-reference/v6/#var_year), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---

## year

Current bar year in exchange timezone.

Type

series int

Remarks

Note that this variable returns the year based on the time of the bar's open. For overnight sessions (e.g. EURUSD, where Monday session starts on Sunday, 17:00) this value can be lower by 1 than the year of the trading day.

### See also

Related terms: [ask](#ask), [bar_index](#bar_index), [bid](#bid), [close](#close), [dayofmonth](#dayofmonth), [dayofweek](#dayofweek), [high](#high), [hl2](#hl2)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Time 5](#time) | [Time 6](#time) | [Strategies 7](../user manual/faq/strategies.md) | [Strategies 8](../user manual/faq/strategies.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Operators 11](../user manual/language/operators.md) | [Operators 12](../user manual/language/operators.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Release notes 14](../user manual/release_notes/release_notes.md)  

References: [year()](#year), [time](https://www.tradingview.com/pine-script-reference/v6/#var_time), [month](https://www.tradingview.com/pine-script-reference/v6/#var_month), [weekofyear](https://www.tradingview.com/pine-script-reference/v6/#var_weekofyear), [dayofmonth](https://www.tradingview.com/pine-script-reference/v6/#var_dayofmonth), [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek), [hour](https://www.tradingview.com/pine-script-reference/v6/#var_hour), [minute](https://www.tradingview.com/pine-script-reference/v6/#var_minute), [second](https://www.tradingview.com/pine-script-reference/v6/#var_second)  



---
