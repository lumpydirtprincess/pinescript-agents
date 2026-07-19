# Keywords

## and

Logical AND. Applicable to boolean expressions.

Syntax

```
expr1 and expr2
```

Returns

Boolean value, or series of boolean values.

Remarks

If `expr1` evaluates to [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the `and` operator returns [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) without evaluating `expr2`.

### See also

Related terms: [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not), [or](#or)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](built_in_variables.md#time) | [Timeframes 14](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 15](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 16](../user manual/errors_and_warnings/CW10003.md) | [Overview 17](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 18](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 19](../user manual/errors_and_warnings/RE10143.md) | [Alerts 20](../user manual/faq/alerts.md) | [Data structures 21](../user manual/faq/data_structures.md) | [Functions 22](../user manual/faq/functions.md) | [FAQ 23](../user manual/faq/general.md) | [Indicators 24](../user manual/faq/indicators.md) | [Other data and timeframes 25](../user manual/faq/other_data_and_timeframes.md) | [Programming 26](../user manual/faq/programming.md) | [Strategies 27](../user manual/faq/strategies.md) | [Strings and formatting 28](../user manual/faq/strings_and_formatting.md) | [Techniques 29](../user manual/faq/techniques.md) | [Times, dates, and sessions 30](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 31](../user manual/faq/variables_and_operators.md) | [Visuals 32](../user manual/faq/visuals.md) | [Arrays 33](../user manual/language/arrays.md) | [Built-ins 34](../user manual/language/built_ins.md) | [Conditional structures 35](../user manual/language/conditional_structures.md) | [Declaration statements 36](../user manual/language/declaration_statements.md) | [Enums 37](../user manual/language/enums.md) | [Execution model 38](../user manual/language/execution_model.md) | [Identifiers 39](../user manual/language/identifiers.md) | [Loops 40](../user manual/language/loops.md) | [Maps 41](../user manual/language/maps.md) | [Matrices 42](../user manual/language/matrices.md) | [Methods 43](../user manual/language/methods.md) | [Objects 44](../user manual/language/objects.md) | [Operators 45](../user manual/language/operators.md) | [Script structure 46](../user manual/language/script_structure.md) | [Type system 47](../user manual/language/type_system.md) | [User-defined functions 48](../user manual/language/user_defined_functions.md) | [Variable declarations 49](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 50](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 51](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 52](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 53](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 54](../user manual/primer/first_indicator.md) | [First steps 55](../user manual/primer/first_steps.md) | [Next steps 56](../user manual/primer/next_steps.md) | [Release notes 57](../user manual/release_notes/release_notes.md) | [Backgrounds 58](../user manual/visuals/backgrounds.md) | [Bar coloring 59](../user manual/visuals/bar_coloring.md) | [Bar plotting 60](../user manual/visuals/bar_plotting.md) | [Colors 61](../user manual/visuals/colors.md) | [Fills 62](../user manual/visuals/fills.md) | [Levels 63](../user manual/visuals/levels.md) | [Lines and boxes 64](../user manual/visuals/lines_and_boxes.md) | [Overview 65](../user manual/visuals/overview.md) | [Plots 66](../user manual/visuals/plots.md) | [Tables 67](../user manual/visuals/tables.md) | [Text and shapes 68](../user manual/visuals/text_and_shapes.md) | [Debugging 69](../user manual/writing_scripts/debugging.md) | [Limitations 70](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 71](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 72](../user manual/writing_scripts/publishing.md) | [Style guide 73](../user manual/writing_scripts/style_guide.md)  



---

## [[pinescript section/Official Pinescript docs/reference manual/annotations/enum|enum]]

This keyword allows the creation of an enumeration, enum for short. Enums are unique constructs that hold groups of predefined constants.

Each field in an enum has a `const string` title. Scripts can access the fields in an enum using dot notation, similar to accessing the fields of a user-defined type.

Each field represents a value of the `enumName` enum. Scripts can declare each field in an `enum` with an optional `const string` title. If a field's title is not specified, its title is the string representation of its name. Use [str.tostring()](str.md#str.tostring) on an enum field to retrieve its title.

Syntax

```
[export ]enum <enumName>
<field_1> [= <title_1>]
<field_2> [= <title_2>]
...
<field_N> [= <title_N>]
```

One can use an enum to quickly create a dropdown input with the help of the [input.enum()](input.md#input.enum) function. The options that appear in the dropdown represent the titles of the enum fields.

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

Additionally, one can use an enum in a collection's type template to restrict the values it will allow as elements. When used inside a type template, the collection will only accept fields that belong to the specified enum.

Example

```
//@version=6
indicator("Map with enum keys")

//@enum        Contains fields with titles representing ticker IDs.
//@field aapl  Has an Apple ticker ID as its title.
//@field tsla  Has a Tesla ticker ID as its title.
//@field amzn  Has an Amazon ticker ID as its title.
enum symbols
    aapl = "NASDAQ:AAPL"
    tsla = "NASDAQ:TSLA"
    amzn = "NASDAQ:AMZN"

//@variable A map that accepts fields from the `symbols` enum as keys and "float" values.
map<symbols, float> data = map.new<symbols, float>()
// Put key-value pairs into the `data` map.
data.put(symbols.aapl, request.security(str.tostring(symbols.aapl), timeframe.period, close))
data.put(symbols.tsla, request.security(str.tostring(symbols.tsla), timeframe.period, close))
data.put(symbols.amzn, request.security(str.tostring(symbols.amzn), timeframe.period, close))
// Plot the value from the `data` map accessed by the `symbols.aapl` key.
plot(data.get(symbols.aapl))
```

### See also

Related terms: [and](#and), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not), [or](#or)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Strings 7](../user manual/concepts/strings.md) | [Strings 8](../user manual/concepts/strings.md) | [Alerts 9](../user manual/faq/alerts.md) | [Alerts 10](../user manual/faq/alerts.md) | [Techniques 11](../user manual/faq/techniques.md) | [Techniques 12](../user manual/faq/techniques.md) | [Times, dates, and sessions 13](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 14](../user manual/faq/times_dates_and_sessions.md) | [Visuals 15](../user manual/faq/visuals.md) | [Visuals 16](../user manual/faq/visuals.md) | [Arrays 17](../user manual/language/arrays.md) | [Arrays 18](../user manual/language/arrays.md) | [Declaration statements 19](../user manual/language/declaration_statements.md) | [Declaration statements 20](../user manual/language/declaration_statements.md) | [Enums 21](../user manual/language/enums.md) | [Enums 22](../user manual/language/enums.md) | [Execution model 23](../user manual/language/execution_model.md) | [Execution model 24](../user manual/language/execution_model.md) | [Maps 25](../user manual/language/maps.md) | [Maps 26](../user manual/language/maps.md) | [Matrices 27](../user manual/language/matrices.md) | [Matrices 28](../user manual/language/matrices.md) | [Methods 29](../user manual/language/methods.md) | [Methods 30](../user manual/language/methods.md) | [Script structure 31](../user manual/language/script_structure.md) | [Script structure 32](../user manual/language/script_structure.md) | [Type system 33](../user manual/language/type_system.md) | [Type system 34](../user manual/language/type_system.md) | [Variable declarations 35](../user manual/language/variable_declarations.md) | [Variable declarations 36](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 37](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 38](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 39](../user manual/release_notes/release_notes.md) | [Release notes 40](../user manual/release_notes/release_notes.md) | [Debugging 41](../user manual/writing_scripts/debugging.md) | [Debugging 42](../user manual/writing_scripts/debugging.md)  



---

## export

Used in libraries to prefix the declaration of functions or user-defined type definitions that will be available from other scripts importing the library.

Example

```
//@version=6
//@description Library of debugging functions.
library("Debugging_library", overlay = true)
//@function Displays a string as a table cell for debugging purposes.
//@param txt String to display.
//@returns Void.
export print(string txt) =>
    var table t = table.new(position.middle_right, 1, 1)
    table.cell(t, 0, 0, txt, bgcolor = color.yellow)
// Using the function from inside the library to show an example on the published chart.
// This has no impact on scripts using the library.
print("Library Test")
```

Remarks

Each library must have at least one exported function or user-defined type (UDT).

Exported functions cannot use variables from the global scope if they are arrays, mutable variables (reassigned with `:=`), or variables of 'input' form.

Exported functions cannot use `request.*()` functions.

Exported functions must explicitly declare each parameter's type and all parameters must be used in the function's body. By default, all arguments passed to exported functions are of the [series](https://www.tradingview.com/pine-script-reference/v6/#type_series) form, unless they are explicitly specified as [simple](https://www.tradingview.com/pine-script-reference/v6/#type_simple) in the function's signature.

The @description, @function, @param, @type, @field, and @returns compiler annotations are used to automatically generate the library's description and release notes, and in the Pine Script® Editor's tooltips.

### See also

Related terms: [and](#and), [enum](#enum), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not), [or](#or)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Indicators 7](../user manual/faq/indicators.md) | [Indicators 8](../user manual/faq/indicators.md) | [Strategies 9](../user manual/faq/strategies.md) | [Strategies 10](../user manual/faq/strategies.md) | [Declaration statements 11](../user manual/language/declaration_statements.md) | [Declaration statements 12](../user manual/language/declaration_statements.md) | [Enums 13](../user manual/language/enums.md) | [Enums 14](../user manual/language/enums.md) | [Methods 15](../user manual/language/methods.md) | [Methods 16](../user manual/language/methods.md) | [Script structure 17](../user manual/language/script_structure.md) | [Script structure 18](../user manual/language/script_structure.md) | [Type system 19](../user manual/language/type_system.md) | [Type system 20](../user manual/language/type_system.md) | [User-defined functions 21](../user manual/language/user_defined_functions.md) | [User-defined functions 22](../user manual/language/user_defined_functions.md) | [Variable declarations 23](../user manual/language/variable_declarations.md) | [Variable declarations 24](../user manual/language/variable_declarations.md) | [Release notes 25](../user manual/release_notes/release_notes.md) | [Release notes 26](../user manual/release_notes/release_notes.md) | [Overview 27](../user manual/visuals/overview.md) | [Overview 28](../user manual/visuals/overview.md) | [Debugging 29](../user manual/writing_scripts/debugging.md) | [Debugging 30](../user manual/writing_scripts/debugging.md)  

References: [library()](built_in_functions.md#library), [import](https://www.tradingview.com/pine-script-reference/v6/#kw_import), [simple](https://www.tradingview.com/pine-script-reference/v6/#type_simple), [series](https://www.tradingview.com/pine-script-reference/v6/#type_series), [type](https://www.tradingview.com/pine-script-reference/v6/#kw_type)  



---

## for

Creates a count-controlled loop, which uses a counter variable to manage the iterative executions of its local code block. The loop continues new iterations until the counter reaches a specified final value.

Syntax

```
[variables =|:=] for counter = from_num to to_num [by step_num]
    statements | continue | break
    return_expression
```

**variables (return_expression type)** Optional. A variable or tuple to hold the values or references from the last evaluation of `return_expression` after the loop terminates. The script can assign the loop's returned results to variables only if the results are not of the "void" type. If the loop's conditions prevent iteration, or if no iterations evaluate `return_expression`, the variables' assigned values or references are [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), or `false` if the return type is "bool".

**counter (series int/float)** The counter variable. The loop increments the variable's value from the initial value (`from_num`) to the final value (`to_num`) by a fixed amount (`step_num`) after each iteration. The last possible iteration occurs when the variable's value reaches the `to_num` value.

**from_num (series int/float)** The value of the `counter` variable on the loop's first iteration.

**to_num (series int/float)** The final `counter` value for which the loop's header allows a new iteration. The loop increments the `counter` value by the `step_num` until it reaches or passes this value. If the script modifies this value during a loop iteration, the loop header uses the new value to control the allowed subsequent iterations.

**step_num (series int/float)** Optional. A positive value specifying the amount by which the `counter` value increases or decreases until it reaches or passes the `to_num` value. If the `from_num` value is greater than the initial `to_num` value, the loop subtracts this amount from the `counter` value after each iteration. Otherwise, the loop adds this amount after each iteration. The default is 1.

**statements** The code statements and expressions within the loop's body, i.e., the indented block of code beneath the loop header.

**return_expression (any type)** The last expression or statement within the loop's body. The loop returns the results from this code after the final iteration. If the loop stops prematurely due to a `continue` or `break` statement, the returned values or references are those of the latest iteration that evaluated this code. To use the loop's returned results, assign them to a variable or tuple.

**continue** A loop-specific keyword that instructs the script to skip the remainder of the current loop iteration and continue to the next iteration.

**break** A loop-specific keyword that prompts the script to stop the current iteration and exit the loop entirely.

Example

```
//@version=6
indicator("Basic `for` loop")

//@function Calculates the number of bars in the last `length` bars that have their `close` above the current `close`.
//@param length The number of bars used in the calculation.
greaterCloseCount(length) =>
    int result = 0
    for i = 1 to length
        if close[i] > close
            result += 1
    result

plot(greaterCloseCount(14))
```

Example

```
//@version=6
indicator("`for` loop with a step")

a = array.from(0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
sum = 0.0

for i = 0 to 9 by 5
    // Because the step is set to 5, we are adding only the first (0) and the sixth (5) value from the array `a`.
    sum += array.get(a, i)

plot(sum)
```

Remarks

Modifying a loop's `to_num` value during an iteration does not change the direction of the loop's counter. For a loop that counts upward, setting the `to_num` to a value less than the `from_num` value on an iteration stops the loop immediately after that iteration ends. Likewise, a loop that counts downward stops after an iteration where the `to_num` value becomes greater than the `from_num` value.

If a script initializes a variable declared with [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) or [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) using a loop's result, the loop stops after the _first_ iteration, even if the header's criteria allow more iterations. Instead of initializing the variable with the result of this structure directly, declare the variable first and use [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) to update it with the result. Alternatively, move the loop into a [Declaring functions](../user manual/language/user_defined_functions.md) and initialize the variable using a call to that function.

See the [Loops](https://www.tradingview.com/pine-script-docs/language/loops/#loops) page of our User Manual to learn more about loops and how they work.

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [if](#if), [import](#import), [method](#method), [not](#not), [or](#or)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](built_in_variables.md#time) | [Timeframes 14](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 15](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 16](../user manual/errors_and_warnings/CW10003.md) | [Overview 17](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 18](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 19](../user manual/errors_and_warnings/RE10143.md) | [Alerts 20](../user manual/faq/alerts.md) | [Data structures 21](../user manual/faq/data_structures.md) | [Functions 22](../user manual/faq/functions.md) | [FAQ 23](../user manual/faq/general.md) | [Indicators 24](../user manual/faq/indicators.md) | [Other data and timeframes 25](../user manual/faq/other_data_and_timeframes.md) | [Programming 26](../user manual/faq/programming.md) | [Strategies 27](../user manual/faq/strategies.md) | [Strings and formatting 28](../user manual/faq/strings_and_formatting.md) | [Techniques 29](../user manual/faq/techniques.md) | [Times, dates, and sessions 30](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 31](../user manual/faq/variables_and_operators.md) | [Visuals 32](../user manual/faq/visuals.md) | [Arrays 33](../user manual/language/arrays.md) | [Built-ins 34](../user manual/language/built_ins.md) | [Conditional structures 35](../user manual/language/conditional_structures.md) | [Declaration statements 36](../user manual/language/declaration_statements.md) | [Enums 37](../user manual/language/enums.md) | [Execution model 38](../user manual/language/execution_model.md) | [Identifiers 39](../user manual/language/identifiers.md) | [Loops 40](../user manual/language/loops.md) | [Maps 41](../user manual/language/maps.md) | [Matrices 42](../user manual/language/matrices.md) | [Methods 43](../user manual/language/methods.md) | [Objects 44](../user manual/language/objects.md) | [Operators 45](../user manual/language/operators.md) | [Script structure 46](../user manual/language/script_structure.md) | [Type system 47](../user manual/language/type_system.md) | [User-defined functions 48](../user manual/language/user_defined_functions.md) | [Variable declarations 49](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 50](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 51](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 52](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 53](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 54](../user manual/primer/first_indicator.md) | [First steps 55](../user manual/primer/first_steps.md) | [Next steps 56](../user manual/primer/next_steps.md) | [Release notes 57](../user manual/release_notes/release_notes.md) | [Backgrounds 58](../user manual/visuals/backgrounds.md) | [Bar plotting 59](../user manual/visuals/bar_plotting.md) | [Colors 60](../user manual/visuals/colors.md) | [Fills 61](../user manual/visuals/fills.md) | [Levels 62](../user manual/visuals/levels.md) | [Lines and boxes 63](../user manual/visuals/lines_and_boxes.md) | [Overview 64](../user manual/visuals/overview.md) | [Plots 65](../user manual/visuals/plots.md) | [Tables 66](../user manual/visuals/tables.md) | [Text and shapes 67](../user manual/visuals/text_and_shapes.md) | [Debugging 68](../user manual/writing_scripts/debugging.md) | [Limitations 69](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 70](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 71](../user manual/writing_scripts/publishing.md) | [Style guide 72](../user manual/writing_scripts/style_guide.md)  

References: [for...in](https://www.tradingview.com/pine-script-reference/v6/#kw_for...in), [while](https://www.tradingview.com/pine-script-reference/v6/#kw_while)  



---

## for...in

Creates a collection-controlled loop, which iterates over the _elements_ of an [array](https://www.tradingview.com/pine-script-reference/v6/#type_array), the _rows_ of a [matrix](https://www.tradingview.com/pine-script-reference/v6/#type_matrix), or the _key-value pairs_ of a [map](https://www.tradingview.com/pine-script-reference/v6/#type_map) in order. The loop's local code block executes once for each element, row, or pair in the specified collection.

Syntax

```
[variables = | :=] for item in collection_id
    statements | continue | break
    return_expression

[variables = | :=] for [index, item] in collection_id
    statements | continue | break
    return_expression
```

**variables (return_expression type)** \- Optional. A variable or tuple to hold the values or references from the last evaluation of `return_expression` after the loop terminates. The script can assign the loop's returned results to variables only if the results are not of the "void" type. If the loop's conditions prevent iteration, or if no iterations evaluate `return_expression`, the variables' assigned values or references are [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), or `false` if the return type is "bool".

**index** \- A variable to track the array element index, matrix row index, or map key of the current iteration. The loop cannot modify this variable using reassignment or compound assignment operators. This variable is valid only in the second form of the loop structure.

**item** \- A variable to track the array element, matrix row, or map value element of the current iteration. The loop cannot modify this variable using reassignment or compound assignment operators.

**collection_id (array/matrix/map)** \- The ID of the array, matrix, or map whose items the loop iterates over.

**statements** \- The code statements and expressions within the loop's body, i.e., the indented block of code beneath the loop header.

**return_expression (any type)** \- The last expression or statement within the loop's body. The loop returns the results from this code after the final iteration. If the loop stops prematurely due to a `continue` or `break` statement, the returned values or references are those of the latest iteration that evaluated this code. To use the loop's returned results, assign them to a variable or tuple.

**continue** \- A loop-specific keyword that instructs the script to skip the remainder of the current loop iteration and continue to the next iteration.

**break** \- A loop-specific keyword that prompts the script to stop the current iteration and exit the loop entirely.

The following example uses the first form of the `for...in` loop to count the number of array element values that are greater than a specified value:

Example

```
//@version=6
indicator("'for...in' array (first form) demo")

//@function Counts the number of 'id' array elements that are greater than the specified value.
numGreaterThan(array<float> id, float value) =>
    int result = 0
    for element in id
        if element > value
            result += 1
    result

//@variable References an array containing the current bar's OHLC values.
array<float> ohlcValues = array.from(open, high, low, close)

// Plot the number of 'ohlcValues' elements that are greater than the 20-bar SMA of 'close'.
plot(numGreaterThan(ohlcValues, ta.sma(close, 20)))
```

The example below uses the second form of the loop structure to perform element-wise addition between two arrays:

Example

```
//@version=6
indicator("`for...in` array (second form) demo")

//@function Creates a new array whose elements are the sums of corresponding elements in the `id1` and `id2` arrays.
elementWiseAdd(array<float> id1, array<float> id2) =>
    array<float> result = array.new<float>()
    // Loop through the `id1` array while tracking each element's index *and* value.
    for [index, element1] in id1
        // Use `index` to retrieve the corresponding element in the `id2` array, then push the sum into the new array.
        float element2 = id2.get(index)
        result.push(element1 + element2)
    result

if barstate.isfirst
    // Create two arrays for which to perform element-wise addition.
    array<float> array1 = array.from(1.0, 2.0, 3.0, 4.0)
    array<float> array2 = array.from(2.0, 3.0, 4.0, 5.0)

    //@variable References the resulting array of element-wise sums.
    array<float> sums = elementWiseAdd(array1, array2)
    // Log a string representation of the `sums` array's contents in the Pine Logs pane.
    log.info(str.tostring(sums))
```

This example uses the first form of the loop structure to iterate over the rows of a matrix and create an array containing each one's sum. The header's loop variable, `rowArrayID`, references an array containing the current row's values:

Example

```
//@version=6
indicator("`for...in` matrix (first form) demo")

//@function Creates a matrix that organizes the contents of the `arrayID` array into a specified shape.
matrixFromArray(array<float> arrayID, int rows, int columns) =>
    matrix<float> result = matrix.new<float>()
    result.add_row(0, arrayID)
    result.reshape(rows, columns)
    result

//@function Creates an array containing the sum of elements in each row of the `matrixID` matrix.
calcRowSums(matrix<float> matrixID) =>
    array<float> result = array.new<float>()
    // Iterate over the matrix rows, where `rowArrayID` references an *array* containing the current row's values.
    for rowArrayID in matrixID
        // Push the sum of `rowArrayID` elements into the `result` array.
        result.push(rowArrayID.sum())
    result

if barstate.isfirst
    // Create a 2x2 matrix of pseudorandom values.
    array<float>  randArray = array.from(math.random(), math.random(), math.random(), math.random())
    matrix<float> randMat   = matrixFromArray(randArray, 2, 2)
    // Log string representation of the `randMat` matrix and the calculated array of row sums in the Pine Logs pane.
    log.info("\n" + str.tostring(randMat))
    log.info(str.tostring(calcRowSums(randMat)))
```

The following example uses a `for...in` loop to iterate over a map's key-value pairs and construct a custom string representation of its contents:

Example

```
//@version=6
indicator("`for...in` map demo")

//@function Creates a custom string representation of a map containing "string" keys and "float" values.
toString(map<string, float> id) =>
    string result = "{"
    // Iterate through the key-value pairs of the `id` map, in insertion order.
    for [key, value] in id
        result += str.format("''{0}'': {1}, ", key, value)
    result += "}"
    result := str.replace(result, ", }", "}")

if barstate.islastconfirmedhistory
    //@variable References a map to store "float" OHLC values with corresponding "string" keys.
    map<string, float> ohlcMap = map.new<string, float>()
    // Put key-value pairs into the map.
    ohlcMap.put("Open",  open)
    ohlcMap.put("High",  high)
    ohlcMap.put("Low",   low)
    ohlcMap.put("Close", close)
    // Log the `toString()` result for the map referenced by `ohlcMap`.
    log.info(toString(ohlcMap))
```

Remarks

Only the _second_ form of the `for...in` loop is compatible with maps. The loop iterates over the key-value pairs of a map in the _insertion order_ of its keys.

Scripts can modify the sizes of arrays and matrices while iterating over their contents with a `for...in` loop. However, they cannot modify the sizes of maps while looping over them directly with this structure. To modify a map while using a `for...in` loop, use the loop on a copy of the map or on the map's [map.keys()](map.md#map.keys) array.

If a script initializes a variable declared with [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) or [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) using a loop's result, the loop stops after the _first_ iteration, even if the header's criteria allow more iterations. Instead of initializing the variable with the result of this structure directly, declare the variable first and use [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) to update it with the result. Alternatively, move the loop into a [Declaring functions](../user manual/language/user_defined_functions.md) and initialize the variable using a call to that function.

See the [Loops](https://www.tradingview.com/pine-script-docs/language/loops/#loops) page of our User Manual to learn more about loops and how they work.

### See also

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Arrays 4](../user manual/language/arrays.md) | [Loops 5](../user manual/language/loops.md) | [Maps 6](../user manual/language/maps.md) | [Matrices 7](../user manual/language/matrices.md) | [Variable declarations 8](../user manual/language/variable_declarations.md)  

References: [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for), [while](https://www.tradingview.com/pine-script-reference/v6/#kw_while), [array.sum()](array.md#array.sum), [array.min()](array.md#array.min), [array.max()](array.md#array.max)  



---

## if

If statement defines what block of statements must be executed when conditions of the expression are satisfied.

To have access to and use the if statement, one should specify the version >= 2 of Pine Script® language in the very first line of code, for example: //@version=6

The 4th version of Pine Script® Language allows you to use “else if” syntax.

General code form:

Syntax

```
var_declarationX = if condition
    var_decl_then0
    var_decl_then1
    …
    var_decl_thenN
else if [optional block]
    var_decl_else0
    var_decl_else1
    …
    var_decl_elseN
else
    var_decl_else0
    var_decl_else1
    …
    var_decl_elseN
    return_expression_else
```

where

**var_declarationX** — this variable gets the value of the if statement

**condition** — if the condition is true, the logic from the block 'then' (var_decl_then0, var_decl_then1, etc.) is used.

If the condition is false, the logic from the block 'else' (var_decl_else0, var_decl_else1, etc.) is used.

**return_expression_then**, **return_expression_else** — the last expression from the block then or from the block else will return the final value of the statement. If declaration of the variable is in the end, its value will be the result.

The type of returning value of the if statement depends on return_expression_then and return_expression_else type (their types must match: it is not possible to return an integer value from then, while you have a string value in else block).

Example

```
//@version=6
indicator("if")
// This code compiles
x = if close > open
    close
else
    open

// This code doesn’t compile
// y = if close > open
//     close
// else
//     "open"
plot(x)
```

It is possible to omit the `else` block. In this case if the condition is false, an “empty” value (na, false, or “”) will be assigned to the var_declarationX variable:

Example

```
//@version=6
indicator("if")
x = if close > open
    close
// If current close > current open, then x = close.
// Otherwise the x = na.
plot(x)
```

It is possible to use either multiple “else if” blocks or none at all. The blocks “then”, “else if”, “else” are shifted by four spaces:

Example

```
//@version=6
indicator("if")
x = if open > close
    5
else if high > low
    close
else
    open
plot(x)
```

It is possible to ignore the resulting value of an `if` statement (“var_declarationX=“ can be omitted). It may be useful if you need the side effect of the expression, for example in strategy trading:

Example

```
//@version=6
strategy("if")
if (ta.crossover(high, low))
    strategy.entry("BBandLE", strategy.long, stop=low, oca_name="BollingerBands", oca_type=strategy.oca.cancel, comment="BBandLE")
else
    strategy.cancel(id="BBandLE")
```

If statements can include each other:

Example

```
//@version=6
indicator("if")
float x = na
if close > open
    if close > close[1]
        x := close
    else
        x := close[1]
else
    x := open
plot(x)
```

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [import](#import), [method](#method), [not](#not), [or](#or)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 8](../user manual/concepts/repainting.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Strategies 10](../user manual/concepts/strategies.md) | [Strings 11](../user manual/concepts/strings.md) | [Time 12](built_in_variables.md#time) | [Timeframes 13](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 14](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 15](../user manual/errors_and_warnings/CW10003.md) | [Overview 16](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 17](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 18](../user manual/errors_and_warnings/RE10143.md) | [Alerts 19](../user manual/faq/alerts.md) | [Data structures 20](../user manual/faq/data_structures.md) | [Functions 21](../user manual/faq/functions.md) | [FAQ 22](../user manual/faq/general.md) | [Indicators 23](../user manual/faq/indicators.md) | [Other data and timeframes 24](../user manual/faq/other_data_and_timeframes.md) | [Programming 25](../user manual/faq/programming.md) | [Strategies 26](../user manual/faq/strategies.md) | [Strings and formatting 27](../user manual/faq/strings_and_formatting.md) | [Techniques 28](../user manual/faq/techniques.md) | [Times, dates, and sessions 29](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 30](../user manual/faq/variables_and_operators.md) | [Visuals 31](../user manual/faq/visuals.md) | [Arrays 32](../user manual/language/arrays.md) | [Built-ins 33](../user manual/language/built_ins.md) | [Conditional structures 34](../user manual/language/conditional_structures.md) | [Declaration statements 35](../user manual/language/declaration_statements.md) | [Enums 36](../user manual/language/enums.md) | [Execution model 37](../user manual/language/execution_model.md) | [Identifiers 38](../user manual/language/identifiers.md) | [Loops 39](../user manual/language/loops.md) | [Maps 40](../user manual/language/maps.md) | [Matrices 41](../user manual/language/matrices.md) | [Methods 42](../user manual/language/methods.md) | [Objects 43](../user manual/language/objects.md) | [Operators 44](../user manual/language/operators.md) | [Script structure 45](../user manual/language/script_structure.md) | [Type system 46](../user manual/language/type_system.md) | [User-defined functions 47](../user manual/language/user_defined_functions.md) | [Variable declarations 48](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 49](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 50](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 51](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 52](../user manual/migration_guides/to_pine_version_6.md) | [First steps 53](../user manual/primer/first_steps.md) | [Next steps 54](../user manual/primer/next_steps.md) | [Release notes 55](../user manual/release_notes/release_notes.md) | [Backgrounds 56](../user manual/visuals/backgrounds.md) | [Colors 57](../user manual/visuals/colors.md) | [Fills 58](../user manual/visuals/fills.md) | [Lines and boxes 59](../user manual/visuals/lines_and_boxes.md) | [Overview 60](../user manual/visuals/overview.md) | [Plots 61](../user manual/visuals/plots.md) | [Tables 62](../user manual/visuals/tables.md) | [Text and shapes 63](../user manual/visuals/text_and_shapes.md) | [Debugging 64](../user manual/writing_scripts/debugging.md) | [Limitations 65](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 66](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 67](../user manual/writing_scripts/publishing.md) | [Style guide 68](../user manual/writing_scripts/style_guide.md)  



---

## import

Used to load an external [library()](built_in_functions.md#library) into a script and bind its functions to a namespace. The importing script can be an indicator, a strategy, or another library. A library must be published (privately or publicly) before it can be imported.

Syntax

```
import {username}/{libraryName}/{libraryVersion} as {alias}
```

Arguments

username (literal string) User name of the library's author.

libraryName (literal string) Name of the imported library, which corresponds to the `title` argument used by the author in his library script.

libraryVersion (literal int) Version number of the imported library.

alias (literal string) A non-numeric identifier used as a namespace to refer to the library's functions. Optional. The default is the `libraryName` string.

Example

```
//@version=6
indicator("num_methods import")
// Import the first version of the username’s "num_methods" library and assign it to the "m" namespace",
import username/num_methods/1 as m
// Call the “sinh()” function from the imported library
y = m.sinh(3.14)
// Plot value returned by the "sinh()" function",
plot(y)
```

Remarks

Using an alias that replaces a built-in namespace such as math.\* or strategy.\* is allowed, but if the library contains function names that shadow Pine Script®'s built-in functions, the built-ins will become unavailable. The same version of a library can only be imported once. Aliases must be distinct for each imported library. When calling library functions, casting their arguments to types other than their declared type is not allowed. An import statement cannot use 'as' or 'import' as `username`, `libraryName`, or `alias` identifiers.

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [method](#method), [not](#not), [or](#or)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Alerts 3](../user manual/faq/alerts.md) | [Data structures 4](../user manual/faq/data_structures.md) | [Functions 5](../user manual/faq/functions.md) | [Indicators 6](../user manual/faq/indicators.md) | [Strategies 7](../user manual/faq/strategies.md) | [Techniques 8](../user manual/faq/techniques.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Declaration statements 10](../user manual/language/declaration_statements.md) | [Variable declarations 11](../user manual/language/variable_declarations.md) | [Style guide 12](../user manual/writing_scripts/style_guide.md)  

References: [library()](built_in_functions.md#library), [export](https://www.tradingview.com/pine-script-reference/v6/#kw_export)  



---

## method

This keyword is used to prefix a function declaration, indicating it can then be invoked using dot notation by appending its name to a variable of the type of its first parameter and omitting that first parameter. Alternatively, functions declared as methods can also be invoked like normal user-defined functions. In that case, an argument must be supplied for its first parameter.

The first parameter of a method declaration must be explicitly typified.

Syntax

```
[export] method <functionName>(<paramType> <paramName> [= <defaultValue>], …) =>
    <functionBlock>
```

Example

```
//@version=6
indicator("")

var prices = array.new<float>()

//@function Pushes a new value into the array and removes the first one if the resulting array is greater than `maxSize`. Can be used as a method.
method maintainArray(array<float> id, maxSize, value) =>
    id.push(value)
    if id.size() > maxSize
        id.shift()

prices.maintainArray(50, close)
// The method can also be called like a function, without using dot notation.
// In this case an argument must be supplied for its first parameter.
// maintainArray(prices, 50, close)

// This calls the `array.avg()` built-in using dot notation with the `prices` array.
// It is possible because built-in functions belonging to some namespaces that are a special Pine type
// can be invoked with method notation when the function's first parameter is an ID of that type.
// Those namespaces are: `array`, `matrix`, `line`, `linefill`, `label`, `box`, and `table`.
plot(prices.avg())
```

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [not](#not), [or](#or)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 4](../user manual/concepts/repainting.md) | [Strategies 5](../user manual/concepts/strategies.md) | [Strings 6](../user manual/concepts/strings.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 7](../user manual/errors_and_warnings/CW10003.md) | [Alerts 8](../user manual/faq/alerts.md) | [Data structures 9](../user manual/faq/data_structures.md) | [Functions 10](../user manual/faq/functions.md) | [FAQ 11](../user manual/faq/general.md) | [Other data and timeframes 12](../user manual/faq/other_data_and_timeframes.md) | [Strategies 13](../user manual/faq/strategies.md) | [Strings and formatting 14](../user manual/faq/strings_and_formatting.md) | [Techniques 15](../user manual/faq/techniques.md) | [Times, dates, and sessions 16](../user manual/faq/times_dates_and_sessions.md) | [Visuals 17](../user manual/faq/visuals.md) | [Arrays 18](../user manual/language/arrays.md) | [Declaration statements 19](../user manual/language/declaration_statements.md) | [Execution model 20](../user manual/language/execution_model.md) | [Maps 21](../user manual/language/maps.md) | [Matrices 22](../user manual/language/matrices.md) | [Methods 23](../user manual/language/methods.md) | [Objects 24](../user manual/language/objects.md) | [Script structure 25](../user manual/language/script_structure.md) | [Type system 26](../user manual/language/type_system.md) | [User-defined functions 27](../user manual/language/user_defined_functions.md) | [Variable declarations 28](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 29](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 30](../user manual/release_notes/release_notes.md) | [Text and shapes 31](../user manual/visuals/text_and_shapes.md) | [Debugging 32](../user manual/writing_scripts/debugging.md) | [Limitations 33](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 34](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## not

Logical negation (NOT). Applicable to boolean expressions.

Syntax

```
not expr1
```

Returns

Boolean value, or series of boolean values.

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [or](#or)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](built_in_variables.md#time) | [Timeframes 14](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 15](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 16](../user manual/errors_and_warnings/CW10003.md) | [Overview 17](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 18](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 19](../user manual/errors_and_warnings/RE10143.md) | [Alerts 20](../user manual/faq/alerts.md) | [Data structures 21](../user manual/faq/data_structures.md) | [Functions 22](../user manual/faq/functions.md) | [FAQ 23](../user manual/faq/general.md) | [Indicators 24](../user manual/faq/indicators.md) | [Other data and timeframes 25](../user manual/faq/other_data_and_timeframes.md) | [Programming 26](../user manual/faq/programming.md) | [Strategies 27](../user manual/faq/strategies.md) | [Strings and formatting 28](../user manual/faq/strings_and_formatting.md) | [Techniques 29](../user manual/faq/techniques.md) | [Times, dates, and sessions 30](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 31](../user manual/faq/variables_and_operators.md) | [Visuals 32](../user manual/faq/visuals.md) | [Arrays 33](../user manual/language/arrays.md) | [Built-ins 34](../user manual/language/built_ins.md) | [Conditional structures 35](../user manual/language/conditional_structures.md) | [Declaration statements 36](../user manual/language/declaration_statements.md) | [Enums 37](../user manual/language/enums.md) | [Execution model 38](../user manual/language/execution_model.md) | [Loops 39](../user manual/language/loops.md) | [Maps 40](../user manual/language/maps.md) | [Matrices 41](../user manual/language/matrices.md) | [Methods 42](../user manual/language/methods.md) | [Objects 43](../user manual/language/objects.md) | [Operators 44](../user manual/language/operators.md) | [Script structure 45](../user manual/language/script_structure.md) | [Type system 46](../user manual/language/type_system.md) | [User-defined functions 47](../user manual/language/user_defined_functions.md) | [Variable declarations 48](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 49](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 50](../user manual/migration_guides/to_pine_version_6.md) | [Next steps 51](../user manual/primer/next_steps.md) | [Release notes 52](../user manual/release_notes/release_notes.md) | [Backgrounds 53](../user manual/visuals/backgrounds.md) | [Bar plotting 54](../user manual/visuals/bar_plotting.md) | [Colors 55](../user manual/visuals/colors.md) | [Fills 56](../user manual/visuals/fills.md) | [Levels 57](../user manual/visuals/levels.md) | [Lines and boxes 58](../user manual/visuals/lines_and_boxes.md) | [Overview 59](../user manual/visuals/overview.md) | [Plots 60](../user manual/visuals/plots.md) | [Tables 61](../user manual/visuals/tables.md) | [Text and shapes 62](../user manual/visuals/text_and_shapes.md) | [Debugging 63](../user manual/writing_scripts/debugging.md) | [Limitations 64](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 65](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 66](../user manual/writing_scripts/publishing.md) | [Style guide 67](../user manual/writing_scripts/style_guide.md)  



---

## or

Logical OR. Applicable to boolean expressions.

Syntax

```
expr1 or expr2
```

Returns

Boolean value, or series of boolean values.

Remarks

If `expr1` evaluates to [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the `or` operator returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) without evaluating `expr2`.

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](built_in_variables.md#time) | [Timeframes 14](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 15](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 16](../user manual/errors_and_warnings/CW10003.md) | [Overview 17](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 18](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 19](../user manual/errors_and_warnings/RE10143.md) | [Alerts 20](../user manual/faq/alerts.md) | [Data structures 21](../user manual/faq/data_structures.md) | [Functions 22](../user manual/faq/functions.md) | [FAQ 23](../user manual/faq/general.md) | [Indicators 24](../user manual/faq/indicators.md) | [Other data and timeframes 25](../user manual/faq/other_data_and_timeframes.md) | [Programming 26](../user manual/faq/programming.md) | [Strategies 27](../user manual/faq/strategies.md) | [Strings and formatting 28](../user manual/faq/strings_and_formatting.md) | [Techniques 29](../user manual/faq/techniques.md) | [Times, dates, and sessions 30](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 31](../user manual/faq/variables_and_operators.md) | [Visuals 32](../user manual/faq/visuals.md) | [Arrays 33](../user manual/language/arrays.md) | [Built-ins 34](../user manual/language/built_ins.md) | [Conditional structures 35](../user manual/language/conditional_structures.md) | [Declaration statements 36](../user manual/language/declaration_statements.md) | [Enums 37](../user manual/language/enums.md) | [Execution model 38](../user manual/language/execution_model.md) | [Identifiers 39](../user manual/language/identifiers.md) | [Loops 40](../user manual/language/loops.md) | [Maps 41](../user manual/language/maps.md) | [Matrices 42](../user manual/language/matrices.md) | [Methods 43](../user manual/language/methods.md) | [Objects 44](../user manual/language/objects.md) | [Operators 45](../user manual/language/operators.md) | [Script structure 46](../user manual/language/script_structure.md) | [Type system 47](../user manual/language/type_system.md) | [User-defined functions 48](../user manual/language/user_defined_functions.md) | [Variable declarations 49](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 50](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 51](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 52](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 53](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 54](../user manual/primer/first_indicator.md) | [First steps 55](../user manual/primer/first_steps.md) | [Next steps 56](../user manual/primer/next_steps.md) | [Release notes 57](../user manual/release_notes/release_notes.md) | [Backgrounds 58](../user manual/visuals/backgrounds.md) | [Bar coloring 59](../user manual/visuals/bar_coloring.md) | [Bar plotting 60](../user manual/visuals/bar_plotting.md) | [Colors 61](../user manual/visuals/colors.md) | [Fills 62](../user manual/visuals/fills.md) | [Levels 63](../user manual/visuals/levels.md) | [Lines and boxes 64](../user manual/visuals/lines_and_boxes.md) | [Overview 65](../user manual/visuals/overview.md) | [Plots 66](../user manual/visuals/plots.md) | [Tables 67](../user manual/visuals/tables.md) | [Text and shapes 68](../user manual/visuals/text_and_shapes.md) | [Debugging 69](../user manual/writing_scripts/debugging.md) | [Limitations 70](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 71](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 72](../user manual/writing_scripts/publishing.md) | [Style guide 73](../user manual/writing_scripts/style_guide.md)  



---

## switch

The switch operator transfers control to one of the several statements, depending on the values of a condition and expressions.

Syntax

```
[variable_declaration = ] switch expression
    value1 => local_block
    value2 => local_block
    …
    => default_local_block

[variable_declaration = ] switch
    condition1 => local_block
    condition2 => local_block
    …
    => default_local_block
```

Switch with an expression:

Example

```
//@version=6
indicator("Switch using an expression")

string i_maType = input.string("EMA", "MA type", options = ["EMA", "SMA", "RMA", "WMA"])

float ma = switch i_maType
    "EMA" => ta.ema(close, 10)
    "SMA" => ta.sma(close, 10)
    "RMA" => ta.rma(close, 10)
    // Default used when the three first cases do not match.
    => ta.wma(close, 10)

plot(ma)
```

Switch without an expression:

Example

```
//@version=6
strategy("Switch without an expression", overlay = true)

bool longCondition  = ta.crossover( ta.sma(close, 14), ta.sma(close, 28))
bool shortCondition = ta.crossunder(ta.sma(close, 14), ta.sma(close, 28))

switch
    longCondition  => strategy.entry("Long ID", strategy.long)
    shortCondition => strategy.entry("Short ID", strategy.short)
```

Returns

The value of the last expression in the local block of statements that is executed.

Remarks

Only one of the `local_block` instances or the `default_local_block` can be executed. The `default_local_block` is introduced with the `=>` token alone and is only executed when none of the preceding blocks are executed. If the result of the `switch` statement is assigned to a variable and a `default_local_block` is not specified, the statement returns `na` if no `local_block` is executed. When assigning the result of the `switch` statement to a variable, all `local_block` instances must return the same type of value.

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 6](../user manual/concepts/sessions.md) | [Strategies 7](../user manual/concepts/strategies.md) | [Time 8](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 9](../user manual/errors_and_warnings/CE10101.md) | [Overview 10](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 11](../user manual/errors_and_warnings/RE10139.md) | [Alerts 12](../user manual/faq/alerts.md) | [Data structures 13](../user manual/faq/data_structures.md) | [Functions 14](../user manual/faq/functions.md) | [Strategies 15](../user manual/faq/strategies.md) | [Techniques 16](../user manual/faq/techniques.md) | [Times, dates, and sessions 17](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 18](../user manual/faq/variables_and_operators.md) | [Visuals 19](../user manual/faq/visuals.md) | [Arrays 20](../user manual/language/arrays.md) | [Conditional structures 21](../user manual/language/conditional_structures.md) | [Declaration statements 22](../user manual/language/declaration_statements.md) | [Enums 23](../user manual/language/enums.md) | [Maps 24](../user manual/language/maps.md) | [Matrices 25](../user manual/language/matrices.md) | [Operators 26](../user manual/language/operators.md) | [Script structure 27](../user manual/language/script_structure.md) | [Type system 28](../user manual/language/type_system.md) | [User-defined functions 29](../user manual/language/user_defined_functions.md) | [Variable declarations 30](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 31](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 32](../user manual/release_notes/release_notes.md) | [Backgrounds 33](../user manual/visuals/backgrounds.md) | [Fills 34](../user manual/visuals/fills.md) | [Lines and boxes 35](../user manual/visuals/lines_and_boxes.md) | [Overview 36](../user manual/visuals/overview.md) | [Plots 37](../user manual/visuals/plots.md) | [Tables 38](../user manual/visuals/tables.md) | [Text and shapes 39](../user manual/visuals/text_and_shapes.md) | [Debugging 40](../user manual/writing_scripts/debugging.md) | [Limitations 41](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 42](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 43](../user manual/writing_scripts/style_guide.md)  

References: [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if), [?:](https://www.tradingview.com/pine-script-reference/v6/#op_?:)  



---

## type

This keyword allows the declaration of user-defined types (UDT) from which scripts can instantiate objects. UDTs are composite types that contain an arbitrary number of fields of any built-in or user-defined type, including the defined UDT itself. The syntax to define a UDT is:

Syntax

```
[export ]type <UDT_identifier>
    [varip ]<field_type> <field_name> [= <value>]
    …
```

Once a UDT is defined, scripts can instantiate objects from it with the `UDT_identifier.new()` construct. When creating a new type instance, the fields of the resulting object will initialize with the default values from the UDT's definition. Any type fields without specified defaults will initialize as [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). Alternatively, users can pass initial values as arguments in the `*.new()` method to override the type's defaults. For example, `newFooObject = foo.new(x = true)` assigns a new `foo` object to the `newFooObject` variable with its `x` field initialized using a value of [true](https://www.tradingview.com/pine-script-reference/v6/#const_true).

Field declarations can include the [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) keyword, in which case the field values persist between successive script iterations on the same bar.

For more information see the User Manual's sections on [defining UDTs](https://www.tradingview.com/pine-script-docs/language/type-system#user-defined-types) and [using objects](../user manual/language/objects.md).

Libraries can export UDTs. See the [Libraries](https://www.tradingview.com/pine-script-docs/concepts/libraries/#user-defined-types-and-objects) page of our User Manual to learn more.

Example

```
//@version=6
indicator("Multi Time Period Chart", overlay = true)

timeframeInput = input.timeframe("1D")

type bar
    float o = open
    float h = high
    float l = low
    float c = close
    int   t = time

drawBox(bar b, right) =>
    color boxColor = b.c >= b.o ? color.green : color.red
    box.new(b.t, b.h, right, b.l, boxColor, xloc = xloc.bar_time, bgcolor = color.new(boxColor, 90))

updateBox(box boxId, bar b) =>
    color boxColor = b.c >= b.o ? color.green : color.red
    box.set_border_color(boxId, boxColor)
    box.set_bgcolor(boxId, color.new(boxColor, 90))
    box.set_top(boxId, b.h)
    box.set_bottom(boxId, b.l)
    box.set_right(boxId, time)

secBar = request.security(syminfo.tickerid, timeframeInput, bar.new())

if not na(secBar)
    // To avoid a runtime error, only process data when an object exists.
    if not barstate.islast
        if timeframe.change(timeframeInput)
            // On historical bars, draw a new box in the past when the HTF closes.
            drawBox(secBar, time[1])
    else
        var box lastBox = na
        if na(lastBox) or timeframe.change(timeframeInput)
            // On the last bar, only draw a new current box the first time we get there or when HTF changes.
            lastBox := drawBox(secBar, time)
        else
            // On other chart updates, use setters to modify the current box.
            updateBox(lastBox, secBar)
```

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Bar states 5](../user manual/concepts/bar_states.md) | [Bar states 6](../user manual/concepts/bar_states.md) | [Chart information 7](../user manual/concepts/chart_information.md) | [Chart information 8](../user manual/concepts/chart_information.md) | [Inputs 9](../user manual/concepts/inputs.md) | [Inputs 10](../user manual/concepts/inputs.md) | [Libraries 11](../user manual/concepts/libraries.md) | [Libraries 12](../user manual/concepts/libraries.md) | [Non-standard charts data 13](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 14](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 15](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 16](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 17](../user manual/concepts/repainting.md) | [Repainting 18](../user manual/concepts/repainting.md) | [Sessions 19](../user manual/concepts/sessions.md) | [Sessions 20](../user manual/concepts/sessions.md) | [Strategies 21](../user manual/concepts/strategies.md) | [Strategies 22](../user manual/concepts/strategies.md) | [Strings 23](../user manual/concepts/strings.md) | [Strings 24](../user manual/concepts/strings.md) | [Time 25](built_in_variables.md#time) | [Time 26](built_in_variables.md#time) | [Timeframes 27](../user manual/concepts/timeframes.md) | [Timeframes 28](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 29](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 30](../user manual/errors_and_warnings/CE10101.md) | [Overview 31](../user manual/errors_and_warnings/overview.md) | [Overview 32](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 33](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 34](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 35](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 36](../user manual/errors_and_warnings/RE10143.md) | [Alerts 37](../user manual/faq/alerts.md) | [Alerts 38](../user manual/faq/alerts.md) | [Data structures 39](../user manual/faq/data_structures.md) | [Data structures 40](../user manual/faq/data_structures.md) | [Functions 41](../user manual/faq/functions.md) | [Functions 42](../user manual/faq/functions.md) | [FAQ 43](../user manual/faq/general.md) | [FAQ 44](../user manual/faq/general.md) | [Indicators 45](../user manual/faq/indicators.md) | [Indicators 46](../user manual/faq/indicators.md) | [Programming 47](../user manual/faq/programming.md) | [Programming 48](../user manual/faq/programming.md) | [Strategies 49](../user manual/faq/strategies.md) | [Strategies 50](../user manual/faq/strategies.md) | [Strings and formatting 51](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 52](../user manual/faq/strings_and_formatting.md) | [Techniques 53](../user manual/faq/techniques.md) | [Techniques 54](../user manual/faq/techniques.md) | [Times, dates, and sessions 55](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 56](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 57](../user manual/faq/variables_and_operators.md) | [Variables and operators 58](../user manual/faq/variables_and_operators.md) | [Visuals 59](../user manual/faq/visuals.md) | [Visuals 60](../user manual/faq/visuals.md) | [Arrays 61](../user manual/language/arrays.md) | [Arrays 62](../user manual/language/arrays.md) | [Built-ins 63](../user manual/language/built_ins.md) | [Built-ins 64](../user manual/language/built_ins.md) | [Conditional structures 65](../user manual/language/conditional_structures.md) | [Conditional structures 66](../user manual/language/conditional_structures.md) | [Declaration statements 67](../user manual/language/declaration_statements.md) | [Declaration statements 68](../user manual/language/declaration_statements.md) | [Enums 69](../user manual/language/enums.md) | [Enums 70](../user manual/language/enums.md) | [Execution model 71](../user manual/language/execution_model.md) | [Execution model 72](../user manual/language/execution_model.md) | [Loops 73](../user manual/language/loops.md) | [Loops 74](../user manual/language/loops.md) | [Maps 75](../user manual/language/maps.md) | [Maps 76](../user manual/language/maps.md) | [Matrices 77](../user manual/language/matrices.md) | [Matrices 78](../user manual/language/matrices.md) | [Methods 79](../user manual/language/methods.md) | [Methods 80](../user manual/language/methods.md) | [Objects 81](../user manual/language/objects.md) | [Objects 82](../user manual/language/objects.md) | [Operators 83](../user manual/language/operators.md) | [Operators 84](../user manual/language/operators.md) | [Script structure 85](../user manual/language/script_structure.md) | [Script structure 86](../user manual/language/script_structure.md) | [Type system 87](../user manual/language/type_system.md) | [Type system 88](../user manual/language/type_system.md) | [User-defined functions 89](../user manual/language/user_defined_functions.md) | [User-defined functions 90](../user manual/language/user_defined_functions.md) | [Variable declarations 91](../user manual/language/variable_declarations.md) | [Variable declarations 92](../user manual/language/variable_declarations.md) | [To Pine Script® version 4 93](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 94](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 95](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 96](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 97](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 98](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 99](../user manual/primer/first_indicator.md) | [First indicator 100](../user manual/primer/first_indicator.md) | [Release notes 101](../user manual/release_notes/release_notes.md) | [Release notes 102](../user manual/release_notes/release_notes.md) | [Colors 103](../user manual/visuals/colors.md) | [Colors 104](../user manual/visuals/colors.md) | [Fills 105](../user manual/visuals/fills.md) | [Fills 106](../user manual/visuals/fills.md) | [Levels 107](../user manual/visuals/levels.md) | [Levels 108](../user manual/visuals/levels.md) | [Lines and boxes 109](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 110](../user manual/visuals/lines_and_boxes.md) | [Overview 111](../user manual/visuals/overview.md) | [Overview 112](../user manual/visuals/overview.md) | [Plots 113](../user manual/visuals/plots.md) | [Plots 114](../user manual/visuals/plots.md) | [Text and shapes 115](../user manual/visuals/text_and_shapes.md) | [Text and shapes 116](../user manual/visuals/text_and_shapes.md) | [Debugging 117](../user manual/writing_scripts/debugging.md) | [Debugging 118](../user manual/writing_scripts/debugging.md) | [Limitations 119](../user manual/writing_scripts/limitations.md) | [Limitations 120](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 121](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 122](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 123](../user manual/writing_scripts/publishing.md) | [Publishing scripts 124](../user manual/writing_scripts/publishing.md) | [Style guide 125](../user manual/writing_scripts/style_guide.md) | [Style guide 126](../user manual/writing_scripts/style_guide.md)  



---

## var

**var** is the keyword used for assigning and one-time initializing of the variable.

Normally, a syntax of assignment of variables, which doesn’t include the keyword var, results in the value of the variable being overwritten with every update of the data. Contrary to that, when assigning variables with the keyword var, they can “keep the state” despite the data updating, only changing it when conditions within if-expressions are met.

Syntax

```
var variable_name = expression
```

where:

**variable_name** \- any name of the user’s variable that’s allowed in Pine Script® (can contain capital and lowercase Latin characters, numbers, and underscores (_), but can’t start with a number).

**expression** \- any arithmetic expression, just as with defining a regular variable. The expression will be calculated and assigned to a variable once.

Example

```
//@version=6
indicator("Var keyword example")
var a = close
var b = 0.0
var c = 0.0
var green_bars_count = 0
if close > open
    var x = close
    b := x
    green_bars_count := green_bars_count + 1
    if green_bars_count >= 10
        var y = close
        c := y
plot(a)
plot(b)
plot(c)
```

The variable 'a' keeps the closing price of the first bar for each bar in the series.

The variable 'b' keeps the closing price of the first "green" bar in the series.

The variable 'c' keeps the closing price of the tenth "green" bar in the series.

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Strategies 8](../user manual/concepts/strategies.md) | [Strings 9](../user manual/concepts/strings.md) | [Time 10](built_in_variables.md#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 12](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 13](../user manual/errors_and_warnings/RE10139.md) | [Alerts 14](../user manual/faq/alerts.md) | [Data structures 15](../user manual/faq/data_structures.md) | [Functions 16](../user manual/faq/functions.md) | [FAQ 17](../user manual/faq/general.md) | [Indicators 18](../user manual/faq/indicators.md) | [Other data and timeframes 19](../user manual/faq/other_data_and_timeframes.md) | [Programming 20](../user manual/faq/programming.md) | [Strategies 21](../user manual/faq/strategies.md) | [Strings and formatting 22](../user manual/faq/strings_and_formatting.md) | [Techniques 23](../user manual/faq/techniques.md) | [Times, dates, and sessions 24](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 25](../user manual/faq/variables_and_operators.md) | [Visuals 26](../user manual/faq/visuals.md) | [Arrays 27](../user manual/language/arrays.md) | [Conditional structures 28](../user manual/language/conditional_structures.md) | [Declaration statements 29](../user manual/language/declaration_statements.md) | [Enums 30](../user manual/language/enums.md) | [Execution model 31](../user manual/language/execution_model.md) | [Loops 32](../user manual/language/loops.md) | [Maps 33](../user manual/language/maps.md) | [Matrices 34](../user manual/language/matrices.md) | [Methods 35](../user manual/language/methods.md) | [Objects 36](../user manual/language/objects.md) | [Operators 37](../user manual/language/operators.md) | [Script structure 38](../user manual/language/script_structure.md) | [Type system 39](../user manual/language/type_system.md) | [User-defined functions 40](../user manual/language/user_defined_functions.md) | [Variable declarations 41](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 42](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 43](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 44](../user manual/release_notes/release_notes.md) | [Backgrounds 45](../user manual/visuals/backgrounds.md) | [Colors 46](../user manual/visuals/colors.md) | [Fills 47](../user manual/visuals/fills.md) | [Lines and boxes 48](../user manual/visuals/lines_and_boxes.md) | [Overview 49](../user manual/visuals/overview.md) | [Plots 50](../user manual/visuals/plots.md) | [Tables 51](../user manual/visuals/tables.md) | [Text and shapes 52](../user manual/visuals/text_and_shapes.md) | [Debugging 53](../user manual/writing_scripts/debugging.md) | [Limitations 54](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 55](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 56](../user manual/writing_scripts/style_guide.md)  



---

## varip

**varip** (var intrabar persist) is the keyword used for the assignment and one-time initialization of a variable or a field of a user-defined [type](https://www.tradingview.com/pine-script-reference/v6/#kw_type). It’s similar to the [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) keyword, but variables and fields declared with [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) retain their values between executions of the script on the same bar.

Syntax

```
varip [<variable_type> ]<variable_name> = <expression>

[export ]type <UDT_identifier>
    varip <field_type> <field_name> [= <value>]
```

where:

**variable_type** \- An optional fundamental type ( [int](https://www.tradingview.com/pine-script-reference/v6/#type_int), [float](https://www.tradingview.com/pine-script-reference/v6/#type_float), [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool), [color](https://www.tradingview.com/pine-script-reference/v6/#type_color), [string](https://www.tradingview.com/pine-script-reference/v6/#type_string)) or a user-defined type, or an array or matrix of one of those types. Special types are not compatible with this keyword.

**variable_name** \- A [valid identifier](../user manual/language/identifiers.md). The variable can also be an object created from a UDT.

**expression** \- Any arithmetic expression, just as when defining a regular variable. The expression will be calculated and assigned to the variable only once, on the first bar.

**UDT_identifier, field_type, field_name, value** \- Constructs related to user-defined types as described in the [type](https://www.tradingview.com/pine-script-reference/v6/#kw_type) section.

Example

```
//@version=6
indicator("varip")
varip int v = -1
v := v + 1
plot(v)
```

With [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), `v` would equal the value of the [bar_index](https://www.tradingview.com/pine-script-reference/v6/#var_bar_index). On historical bars, where the script calculates only once per chart bar, the value of `v` is the same as with [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var). However, on realtime bars, the script will evaluate the expression on each new chart update, producing a different result.

Example

```
//@version=6
indicator("varip with types")
type barData
    int index = -1
    varip int ticks = -1

var currBar = barData.new()
currBar.index += 1
currBar.ticks += 1

// Will be equal to bar_index on all bars
plot(currBar.index)
// In real time, will increment per every tick on the chart
plot(currBar.ticks)
```

The same [+=](https://www.tradingview.com/pine-script-reference/v6/#op_+=) operation applied to both the `index` and `ticks` fields results in different real-time values because `ticks` increases on every chart update, while `index` only does so once per bar. Note how the `currBar` object does not use the [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) keyword. The `ticks` field of the object can increment on every tick, but the reference itself is defined once and then stays unchanged. If we were to declare `currBar` using [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip), the behavior of `index` would remain unchanged because while the reference to the type instance would persist between chart updates, the `index` field of the object would not.

Remarks

When using [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) to declare variables in strategies that may execute more than once per historical chart bar, the values of such variables are preserved across successive iterations of the script on the same bar.

The effect of [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) eliminates the [rollback](https://www.tradingview.com/pine-script-docs/language/execution-model/#calculation-based-on-realtime-bars) of variables before each successive execution of a script on the same bar.

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Strings 4](../user manual/concepts/strings.md) | [Time 5](built_in_variables.md#time) | [Memory limits exceeded 6](../user manual/errors_and_warnings/RE10139.md) | [Alerts 7](../user manual/faq/alerts.md) | [Data structures 8](../user manual/faq/data_structures.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 10](../user manual/faq/variables_and_operators.md) | [Arrays 11](../user manual/language/arrays.md) | [Execution model 12](../user manual/language/execution_model.md) | [Loops 13](../user manual/language/loops.md) | [Maps 14](../user manual/language/maps.md) | [Matrices 15](../user manual/language/matrices.md) | [Objects 16](../user manual/language/objects.md) | [Type system 17](../user manual/language/type_system.md) | [Variable declarations 18](../user manual/language/variable_declarations.md) | [Release notes 19](../user manual/release_notes/release_notes.md) | [Profiling and optimization 20](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## while

Creates a condition-controlled loop whose local code block executes repeatedly while the value of a conditional expression remains `true`. The loop's iterations end after the condition's value becomes `false`.

Syntax

```
[variables = | :=] while condition
    statements | continue | break
    return_expression
```

**variables (return_expression type)** \- Optional. A variable or tuple to hold the values or references from the last evaluation of `return_expression` after the loop terminates. The script can assign the loop's returned results to variables only if the results are not of the "void" type. If the loop's conditions prevent iteration, or if no iterations evaluate `return_expression`, the variables' assigned values or references are [na](https://www.tradingview.com/pine-script-reference/v6/#var_na), or `false` if the return type is "bool".

**condition (series bool)** \- The conditional expression that controls the loop's iterations. If `true`, the script performs a new iteration. If `false`, the script exits the loop without performing a new iteration.

**statements** \- The code statements and expressions within the loop's body, i.e., the indented block of code beneath the loop header.

**return_expression (any type)** \- The last expression or statement within the loop's body. The loop returns the results from this code after the final iteration. If the loop stops prematurely due to a `continue` or `break` statement, the returned values or references are those of the latest iteration that evaluated this code. To use the loop's returned results, assign them to a variable or tuple.

**continue** \- A loop-specific keyword that instructs the script to skip the remainder of the current loop iteration and continue to the next iteration.

**break** \- A loop-specific keyword that prompts the script to stop the current iteration and exit the loop entirely.

Example

```
//@version=6
indicator("`while` demo")

//@variable The number for which to calculate the factorial (N!).
//          The factorial is the product of all integers from 1 to `n`, with the exception (0! == 1).
int n = input.int(10, "N", 0)

//@variable The current value to multiply in the factorial calculation.
var int counter = n
//@variable The factorial value.
var int factorial = 1

if barstate.isfirst
    // Repeatedly multiply `factorial` by `counter` and decrease the `counter` value by 1.
    // The loop ends after the value of `counter` becomes 0.
    while counter > 0
        factorial *= counter
        counter   -= 1

plot(factorial, "N!")
```

Remarks

If a script initializes a variable declared with [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var) or [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip) using a loop's result, the loop stops after the _first_ iteration, even if the header's criteria allow more iterations. Instead of initializing the variable with the result of this structure directly, declare the variable first and use [:=](https://www.tradingview.com/pine-script-reference/v6/#op_:=) to update it with the result. Alternatively, move the loop into a [Declaring functions](../user manual/language/user_defined_functions.md) and initialize the variable using a call to that function.

See the [Loops](https://www.tradingview.com/pine-script-docs/language/loops/#loops) page of our User Manual to learn more about loops and how they work.

### See also

Related terms: [and](#and), [enum](#enum), [export](#export), [for](#for), [if](#if), [import](#import), [method](#method), [not](#not)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 8](../user manual/concepts/repainting.md) | [Strategies 9](../user manual/concepts/strategies.md) | [Strings 10](../user manual/concepts/strings.md) | [Time 11](built_in_variables.md#time) | [Overview 12](../user manual/errors_and_warnings/overview.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 13](../user manual/errors_and_warnings/RE10143.md) | [Data structures 14](../user manual/faq/data_structures.md) | [FAQ 15](../user manual/faq/general.md) | [Strategies 16](../user manual/faq/strategies.md) | [Strings and formatting 17](../user manual/faq/strings_and_formatting.md) | [Techniques 18](../user manual/faq/techniques.md) | [Times, dates, and sessions 19](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 20](../user manual/faq/variables_and_operators.md) | [Visuals 21](../user manual/faq/visuals.md) | [Arrays 22](../user manual/language/arrays.md) | [Conditional structures 23](../user manual/language/conditional_structures.md) | [Declaration statements 24](../user manual/language/declaration_statements.md) | [Execution model 25](../user manual/language/execution_model.md) | [Loops 26](../user manual/language/loops.md) | [Maps 27](../user manual/language/maps.md) | [Matrices 28](../user manual/language/matrices.md) | [Methods 29](../user manual/language/methods.md) | [Objects 30](../user manual/language/objects.md) | [Operators 31](../user manual/language/operators.md) | [Script structure 32](../user manual/language/script_structure.md) | [Type system 33](../user manual/language/type_system.md) | [User-defined functions 34](../user manual/language/user_defined_functions.md) | [Variable declarations 35](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 36](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 37](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 38](../user manual/release_notes/release_notes.md) | [Colors 39](../user manual/visuals/colors.md) | [Overview 40](../user manual/visuals/overview.md) | [Plots 41](../user manual/visuals/plots.md) | [Text and shapes 42](../user manual/visuals/text_and_shapes.md) | [Debugging 43](../user manual/writing_scripts/debugging.md) | [Limitations 44](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 45](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 46](../user manual/writing_scripts/publishing.md) | [Style guide 47](../user manual/writing_scripts/style_guide.md)  



---
