# Barstate

## barstate.isconfirmed

Returns true if the script is calculating the last (closing) update of the current bar. The next script calculation will be on the new bar data.

Type

series bool

Remarks

Pine Script® code that uses this variable could calculate differently on history and real-time data.

It is NOT recommended to use [barstate.isconfirmed](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isconfirmed) in [request.security()](request.md#request.security) expression. Its value requested from [request.security()](request.md#request.security) is unpredictable.

### See also

Related terms: [barstate.isfirst](#barstate.isfirst), [barstate.ishistory](#barstate.ishistory), [barstate.islast](#barstate.islast), [barstate.islastconfirmedhistory](#barstate.islastconfirmedhistory), [barstate.isnew](#barstate.isnew), [barstate.isrealtime](#barstate.isrealtime)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 5](../user manual/concepts/repainting.md) | [Time 6](built_in_variables.md#time) | [Data structures 7](../user manual/faq/data_structures.md) | [Programming 8](../user manual/faq/programming.md) | [Built-ins 9](../user manual/language/built_ins.md) | [Execution model 10](../user manual/language/execution_model.md) | [Type system 11](../user manual/language/type_system.md) | [Release notes 12](../user manual/release_notes/release_notes.md) | [Lines and boxes 13](../user manual/visuals/lines_and_boxes.md) | [Debugging 14](../user manual/writing_scripts/debugging.md)  

References: [barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst), [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast), [barstate.ishistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.ishistory), [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime), [barstate.isnew](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isnew), [barstate.islastconfirmedhistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islastconfirmedhistory)  



---

## barstate.isfirst

Returns true if current bar is first bar in barset, false otherwise.

Type

series bool

Remarks

Pine Script® code that uses this variable could calculate differently on history and real-time data.

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [barstate.isconfirmed](#barstate.isconfirmed), [barstate.ishistory](#barstate.ishistory), [barstate.islast](#barstate.islast), [barstate.islastconfirmedhistory](#barstate.islastconfirmedhistory), [barstate.isnew](#barstate.isnew), [barstate.isrealtime](#barstate.isrealtime)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strings 4](../user manual/concepts/strings.md) | [Time 5](built_in_variables.md#time) | [Timeframes 6](../user manual/concepts/timeframes.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 7](../user manual/errors_and_warnings/RE10143.md) | [Strings and formatting 8](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Visuals 10](../user manual/faq/visuals.md) | [Arrays 11](../user manual/language/arrays.md) | [Built-ins 12](../user manual/language/built_ins.md) | [Declaration statements 13](../user manual/language/declaration_statements.md) | [Enums 14](../user manual/language/enums.md) | [Type system 15](../user manual/language/type_system.md) | [To Pine Script® version 6 16](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Plots 18](../user manual/visuals/plots.md) | [Debugging 19](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 20](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 21](../user manual/writing_scripts/style_guide.md)  

References: [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast), [barstate.ishistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.ishistory), [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime), [barstate.isnew](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isnew), [barstate.isconfirmed](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isconfirmed), [barstate.islastconfirmedhistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islastconfirmedhistory)  



---

## barstate.ishistory

Returns true if current bar is a historical bar, false otherwise.

Type

series bool

Remarks

Pine Script® code that uses this variable could calculate differently on history and real-time data.

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [barstate.isconfirmed](#barstate.isconfirmed), [barstate.isfirst](#barstate.isfirst), [barstate.islast](#barstate.islast), [barstate.islastconfirmedhistory](#barstate.islastconfirmedhistory), [barstate.isnew](#barstate.isnew), [barstate.isrealtime](#barstate.isrealtime)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 4](../user manual/errors_and_warnings/RE10143.md) | [Built-ins 5](../user manual/language/built_ins.md) | [Execution model 6](../user manual/language/execution_model.md) | [Maps 7](../user manual/language/maps.md) | [Matrices 8](../user manual/language/matrices.md) | [Variable declarations 9](../user manual/language/variable_declarations.md)  

References: [barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst), [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast), [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime), [barstate.isnew](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isnew), [barstate.isconfirmed](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isconfirmed), [barstate.islastconfirmedhistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islastconfirmedhistory)  



---

## barstate.islast

Returns true if current bar is the last bar in barset, false otherwise. This condition is true for all real-time bars in barset.

Type

series bool

Remarks

Pine Script® code that uses this variable could calculate differently on history and real-time data.

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [barstate.isconfirmed](#barstate.isconfirmed), [barstate.isfirst](#barstate.isfirst), [barstate.ishistory](#barstate.ishistory), [barstate.islastconfirmedhistory](#barstate.islastconfirmedhistory), [barstate.isnew](#barstate.isnew), [barstate.isrealtime](#barstate.isrealtime)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 6](../user manual/concepts/sessions.md) | [Strings 7](../user manual/concepts/strings.md) | [Time 8](built_in_variables.md#time) | [Timeframes 9](../user manual/concepts/timeframes.md) | [Memory limits exceeded 10](../user manual/errors_and_warnings/RE10139.md) | [Alerts 11](../user manual/faq/alerts.md) | [Data structures 12](../user manual/faq/data_structures.md) | [Functions 13](../user manual/faq/functions.md) | [FAQ 14](../user manual/faq/general.md) | [Programming 15](../user manual/faq/programming.md) | [Strings and formatting 16](../user manual/faq/strings_and_formatting.md) | [Techniques 17](../user manual/faq/techniques.md) | [Times, dates, and sessions 18](../user manual/faq/times_dates_and_sessions.md) | [Visuals 19](../user manual/faq/visuals.md) | [Arrays 20](../user manual/language/arrays.md) | [Built-ins 21](../user manual/language/built_ins.md) | [Conditional structures 22](../user manual/language/conditional_structures.md) | [Declaration statements 23](../user manual/language/declaration_statements.md) | [Enums 24](../user manual/language/enums.md) | [Loops 25](../user manual/language/loops.md) | [Variable declarations 26](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 27](../user manual/migration_guides/to_pine_version_6.md) | [Tables 28](../user manual/visuals/tables.md) | [Text and shapes 29](../user manual/visuals/text_and_shapes.md) | [Debugging 30](../user manual/writing_scripts/debugging.md) | [Limitations 31](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 32](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst), [barstate.ishistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.ishistory), [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime), [barstate.isnew](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isnew), [barstate.isconfirmed](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isconfirmed), [barstate.islastconfirmedhistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islastconfirmedhistory)  



---

## barstate.islastconfirmedhistory

Returns true if script is executing on the dataset's last bar when market is closed, or script is executing on the bar immediately preceding the real-time bar, if market is open. Returns false otherwise.

Type

series bool

Remarks

Pine Script® code that uses this variable could calculate differently on history and real-time data.

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [barstate.isconfirmed](#barstate.isconfirmed), [barstate.isfirst](#barstate.isfirst), [barstate.ishistory](#barstate.ishistory), [barstate.islast](#barstate.islast), [barstate.isnew](#barstate.isnew), [barstate.isrealtime](#barstate.isrealtime)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 5](../user manual/concepts/sessions.md) | [Strategies 6](../user manual/concepts/strategies.md) | [Strings 7](../user manual/concepts/strings.md) | [Time 8](built_in_variables.md#time) | [Data structures 9](../user manual/faq/data_structures.md) | [Other data and timeframes 10](../user manual/faq/other_data_and_timeframes.md) | [Strings and formatting 11](../user manual/faq/strings_and_formatting.md) | [Techniques 12](../user manual/faq/techniques.md) | [Variables and operators 13](../user manual/faq/variables_and_operators.md) | [Visuals 14](../user manual/faq/visuals.md) | [Arrays 15](../user manual/language/arrays.md) | [Built-ins 16](../user manual/language/built_ins.md) | [Conditional structures 17](../user manual/language/conditional_structures.md) | [Loops 18](../user manual/language/loops.md) | [Matrices 19](../user manual/language/matrices.md) | [Objects 20](../user manual/language/objects.md) | [Operators 21](../user manual/language/operators.md) | [Script structure 22](../user manual/language/script_structure.md) | [Type system 23](../user manual/language/type_system.md) | [To Pine Script® version 6 24](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 25](../user manual/release_notes/release_notes.md) | [Fills 26](../user manual/visuals/fills.md) | [Lines and boxes 27](../user manual/visuals/lines_and_boxes.md) | [Overview 28](../user manual/visuals/overview.md) | [Style guide 29](../user manual/writing_scripts/style_guide.md)  

References: [barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst), [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast), [barstate.ishistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.ishistory), [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime), [barstate.isnew](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isnew)  



---

## barstate.isnew

Returns true if script is currently calculating on new bar, false otherwise. This variable is true when calculating on historical bars or on first update of a newly generated real-time bar.

Type

series bool

Remarks

Pine Script® code that uses this variable could calculate differently on history and real-time data.

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [barstate.isconfirmed](#barstate.isconfirmed), [barstate.isfirst](#barstate.isfirst), [barstate.ishistory](#barstate.ishistory), [barstate.islast](#barstate.islast), [barstate.islastconfirmedhistory](#barstate.islastconfirmedhistory), [barstate.isrealtime](#barstate.isrealtime)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Alerts 4](../user manual/faq/alerts.md) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 6](../user manual/language/built_ins.md) | [Conditional structures 7](../user manual/language/conditional_structures.md) | [Execution model 8](../user manual/language/execution_model.md) | [Debugging 9](../user manual/writing_scripts/debugging.md)  

References: [barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst), [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast), [barstate.ishistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.ishistory), [barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime), [barstate.isconfirmed](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isconfirmed), [barstate.islastconfirmedhistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islastconfirmedhistory)  



---

## barstate.isrealtime

Returns true if current bar is a real-time bar, false otherwise.

Type

series bool

Remarks

Pine Script® code that uses this variable could calculate differently on history and real-time data.

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [barstate.isconfirmed](#barstate.isconfirmed), [barstate.isfirst](#barstate.isfirst), [barstate.ishistory](#barstate.ishistory), [barstate.islast](#barstate.islast), [barstate.islastconfirmedhistory](#barstate.islastconfirmedhistory), [barstate.isnew](#barstate.isnew)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 5](../user manual/concepts/repainting.md) | [Strategies 6](../user manual/concepts/strategies.md) | [Strings 7](../user manual/concepts/strings.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 8](../user manual/errors_and_warnings/RE10143.md) | [Strategies 9](../user manual/faq/strategies.md) | [Built-ins 10](../user manual/language/built_ins.md) | [Conditional structures 11](../user manual/language/conditional_structures.md) | [Execution model 12](../user manual/language/execution_model.md) | [Variable declarations 13](../user manual/language/variable_declarations.md) | [Lines and boxes 14](../user manual/visuals/lines_and_boxes.md)  

References: [barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst), [barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast), [barstate.ishistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.ishistory), [barstate.isnew](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isnew), [barstate.isconfirmed](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isconfirmed), [barstate.islastconfirmedhistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islastconfirmedhistory)  



---
