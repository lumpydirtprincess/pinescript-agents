# Types

## bool

Keyword used to explicitly declare the "bool" (boolean) type of a variable or a parameter. "Bool" variables can have values [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) or [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("bool")
bool b = true    // Same as `b = true`
plot(b ? open : close)
```

Remarks

Explicitly mentioning the type in a variable declaration is optional. Learn more about Pine Script® types in the User Manual page on the [Type System](../user manual/language/type_system.md).

### See also

Related terms: [const](#const), [float](#float), [int](#int), [label](#label), [linefill](#linefill), [series](#series), [simple](#simple), [string](#string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Chart information 5](../user manual/concepts/chart_information.md) | [Chart information 6](../user manual/concepts/chart_information.md) | [Inputs 7](../user manual/concepts/inputs.md) | [Inputs 8](../user manual/concepts/inputs.md) | [Libraries 9](../user manual/concepts/libraries.md) | [Libraries 10](../user manual/concepts/libraries.md) | [Other timeframes and data 11](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 12](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 13](../user manual/concepts/sessions.md) | [Sessions 14](../user manual/concepts/sessions.md) | [Strategies 15](../user manual/concepts/strategies.md) | [Strategies 16](../user manual/concepts/strategies.md) | [Strings 17](../user manual/concepts/strings.md) | [Strings 18](../user manual/concepts/strings.md) | [Time 19](built_in_variables.md#time) | [Time 20](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 21](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 22](../user manual/errors_and_warnings/CE10101.md) | [Overview 23](../user manual/errors_and_warnings/overview.md) | [Overview 24](../user manual/errors_and_warnings/overview.md) | [Memory limits exceeded 25](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 26](../user manual/errors_and_warnings/RE10139.md) | [Alerts 27](../user manual/faq/alerts.md) | [Alerts 28](../user manual/faq/alerts.md) | [Data structures 29](../user manual/faq/data_structures.md) | [Data structures 30](../user manual/faq/data_structures.md) | [Functions 31](../user manual/faq/functions.md) | [Functions 32](../user manual/faq/functions.md) | [Other data and timeframes 33](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 34](../user manual/faq/other_data_and_timeframes.md) | [Programming 35](../user manual/faq/programming.md) | [Programming 36](../user manual/faq/programming.md) | [Strategies 37](../user manual/faq/strategies.md) | [Strategies 38](../user manual/faq/strategies.md) | [Strings and formatting 39](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 40](../user manual/faq/strings_and_formatting.md) | [Techniques 41](../user manual/faq/techniques.md) | [Techniques 42](../user manual/faq/techniques.md) | [Times, dates, and sessions 43](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 44](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 45](../user manual/faq/variables_and_operators.md) | [Variables and operators 46](../user manual/faq/variables_and_operators.md) | [Visuals 47](../user manual/faq/visuals.md) | [Visuals 48](../user manual/faq/visuals.md) | [Arrays 49](../user manual/language/arrays.md) | [Arrays 50](../user manual/language/arrays.md) | [Conditional structures 51](../user manual/language/conditional_structures.md) | [Conditional structures 52](../user manual/language/conditional_structures.md) | [Declaration statements 53](../user manual/language/declaration_statements.md) | [Declaration statements 54](../user manual/language/declaration_statements.md) | [Execution model 55](../user manual/language/execution_model.md) | [Execution model 56](../user manual/language/execution_model.md) | [Loops 57](../user manual/language/loops.md) | [Loops 58](../user manual/language/loops.md) | [Matrices 59](../user manual/language/matrices.md) | [Matrices 60](../user manual/language/matrices.md) | [Methods 61](../user manual/language/methods.md) | [Methods 62](../user manual/language/methods.md) | [Objects 63](../user manual/language/objects.md) | [Objects 64](../user manual/language/objects.md) | [Operators 65](../user manual/language/operators.md) | [Operators 66](../user manual/language/operators.md) | [Script structure 67](../user manual/language/script_structure.md) | [Script structure 68](../user manual/language/script_structure.md) | [Type system 69](../user manual/language/type_system.md) | [Type system 70](../user manual/language/type_system.md) | [User-defined functions 71](../user manual/language/user_defined_functions.md) | [User-defined functions 72](../user manual/language/user_defined_functions.md) | [Variable declarations 73](../user manual/language/variable_declarations.md) | [Variable declarations 74](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 75](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 76](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 77](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 78](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 79](../user manual/release_notes/release_notes.md) | [Release notes 80](../user manual/release_notes/release_notes.md) | [Colors 81](../user manual/visuals/colors.md) | [Colors 82](../user manual/visuals/colors.md) | [Lines and boxes 83](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 84](../user manual/visuals/lines_and_boxes.md) | [Overview 85](../user manual/visuals/overview.md) | [Overview 86](../user manual/visuals/overview.md) | [Plots 87](../user manual/visuals/plots.md) | [Plots 88](../user manual/visuals/plots.md) | [Text and shapes 89](../user manual/visuals/text_and_shapes.md) | [Text and shapes 90](../user manual/visuals/text_and_shapes.md) | [Debugging 91](../user manual/writing_scripts/debugging.md) | [Debugging 92](../user manual/writing_scripts/debugging.md) | [Limitations 93](../user manual/writing_scripts/limitations.md) | [Limitations 94](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 95](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 96](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip), [int](https://www.tradingview.com/pine-script-reference/v6/#type_int), [float](https://www.tradingview.com/pine-script-reference/v6/#type_float), [color](https://www.tradingview.com/pine-script-reference/v6/#type_color), [string](https://www.tradingview.com/pine-script-reference/v6/#type_string), [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), [false](https://www.tradingview.com/pine-script-reference/v6/#const_false)  



---

## const

The `const` keyword explicitly assigns the "const" type qualifier to variables and the parameters of non-exported functions. Variables and parameters with the "const" qualifier reference values established at compile time that never change in the script's execution.

In variable declarations, the compiler can usually infer the qualified type automatically based on the values assigned to a variable, and it can automatically change a variable's qualifier to a stronger one when necessary. The type qualifier hierarchy is "const" < "input" < "simple" < "series", where "const" is the weakest.

Explicitly declaring a variable with the `const` keyword restricts the type qualifier to "const", meaning the variable cannot accept a value with a stronger qualifier (e.g., "input"), nor can the value assigned to the variable change at any point in the script's execution.

When using this keyword to specify the type qualifier, one must also use a type keyword to declare the allowed type.

Syntax

```
[method ]<functionName>([const <paramType> ]<paramName>[ = <defaultValue>])

[var/varip ]const <variableType> <variableName> = <variableValue>
```

Example

```
//@version=6
indicator("custom plot title")

//@function Concatenates two "const string" values.
concatStrings(const string x, const string y) =>
    const string result = x + y

//@variable The title of the plot.
const string myTitle = concatStrings("My ", "Plot")

plot(close, myTitle)
```

Example

```
//@version=6
indicator("can't assign input to const")

//@variable A variable declared as "const float" that attempts to assign the result of `input.float()` as its value.
//          This declaration causes an error. The "input float" qualified type is stronger than "const float".
const float myVar = input.float(2.0)

plot(myVar)
```

Remarks

To learn more, see our User Manual's section on [type qualifiers](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers).

### See also

Related terms: [bool](#bool), [float](#float), [int](#int), [label](#label), [linefill](#linefill), [series](#series), [simple](#simple), [string](#string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Time 5](built_in_variables.md#time) | [Alerts 6](../user manual/faq/alerts.md) | [Indicators 7](../user manual/faq/indicators.md) | [Strings and formatting 8](../user manual/faq/strings_and_formatting.md) | [Techniques 9](../user manual/faq/techniques.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Visuals 11](../user manual/faq/visuals.md) | [Arrays 12](../user manual/language/arrays.md) | [Declaration statements 13](../user manual/language/declaration_statements.md) | [Enums 14](../user manual/language/enums.md) | [Loops 15](../user manual/language/loops.md) | [Matrices 16](../user manual/language/matrices.md) | [Type system 17](../user manual/language/type_system.md) | [User-defined functions 18](../user manual/language/user_defined_functions.md) | [Variable declarations 19](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 20](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 21](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 22](../user manual/release_notes/release_notes.md) | [Bar plotting 23](../user manual/visuals/bar_plotting.md) | [Colors 24](../user manual/visuals/colors.md) | [Lines and boxes 25](../user manual/visuals/lines_and_boxes.md) | [Overview 26](../user manual/visuals/overview.md) | [Plots 27](../user manual/visuals/plots.md) | [Text and shapes 28](../user manual/visuals/text_and_shapes.md) | [Debugging 29](../user manual/writing_scripts/debugging.md) | [Style guide 30](../user manual/writing_scripts/style_guide.md)  

References: [simple](https://www.tradingview.com/pine-script-reference/v6/#type_simple), [series](https://www.tradingview.com/pine-script-reference/v6/#type_series)  



---

## float

Keyword used to explicitly declare the "float" (floating point) type of a variable or a parameter.

Example

```
//@version=6
indicator("float")
float f = 3.14    // Same as `f = 3.14`
f := na
plot(f)
```

Remarks

Explicitly mentioning the type in a variable declaration is optional, except when it is initialized with [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). Learn more about Pine Script® types in the User Manual page on the [Type System](../user manual/language/type_system.md).

### See also

Related terms: [bool](#bool), [const](#const), [int](#int), [label](#label), [linefill](#linefill), [series](#series), [simple](#simple), [string](#string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Repainting 10](../user manual/concepts/repainting.md) | [Sessions 11](../user manual/concepts/sessions.md) | [Sessions 12](../user manual/concepts/sessions.md) | [Strategies 13](../user manual/concepts/strategies.md) | [Strategies 14](../user manual/concepts/strategies.md) | [Strings 15](../user manual/concepts/strings.md) | [Strings 16](../user manual/concepts/strings.md) | [Time 17](built_in_variables.md#time) | [Time 18](built_in_variables.md#time) | [Timeframes 19](../user manual/concepts/timeframes.md) | [Timeframes 20](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 21](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 22](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 23](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 24](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 25](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 26](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 27](../user manual/errors_and_warnings/RE10143.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 28](../user manual/errors_and_warnings/RE10143.md) | [Alerts 29](../user manual/faq/alerts.md) | [Alerts 30](../user manual/faq/alerts.md) | [Data structures 31](../user manual/faq/data_structures.md) | [Data structures 32](../user manual/faq/data_structures.md) | [Functions 33](../user manual/faq/functions.md) | [Functions 34](../user manual/faq/functions.md) | [FAQ 35](../user manual/faq/general.md) | [FAQ 36](../user manual/faq/general.md) | [Indicators 37](../user manual/faq/indicators.md) | [Indicators 38](../user manual/faq/indicators.md) | [Other data and timeframes 39](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 40](../user manual/faq/other_data_and_timeframes.md) | [Programming 41](../user manual/faq/programming.md) | [Programming 42](../user manual/faq/programming.md) | [Strategies 43](../user manual/faq/strategies.md) | [Strategies 44](../user manual/faq/strategies.md) | [Strings and formatting 45](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 46](../user manual/faq/strings_and_formatting.md) | [Techniques 47](../user manual/faq/techniques.md) | [Techniques 48](../user manual/faq/techniques.md) | [Times, dates, and sessions 49](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 50](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 51](../user manual/faq/variables_and_operators.md) | [Variables and operators 52](../user manual/faq/variables_and_operators.md) | [Visuals 53](../user manual/faq/visuals.md) | [Visuals 54](../user manual/faq/visuals.md) | [Arrays 55](../user manual/language/arrays.md) | [Arrays 56](../user manual/language/arrays.md) | [Built-ins 57](../user manual/language/built_ins.md) | [Built-ins 58](../user manual/language/built_ins.md) | [Conditional structures 59](../user manual/language/conditional_structures.md) | [Conditional structures 60](../user manual/language/conditional_structures.md) | [Declaration statements 61](../user manual/language/declaration_statements.md) | [Declaration statements 62](../user manual/language/declaration_statements.md) | [Enums 63](../user manual/language/enums.md) | [Enums 64](../user manual/language/enums.md) | [Execution model 65](../user manual/language/execution_model.md) | [Execution model 66](../user manual/language/execution_model.md) | [Loops 67](../user manual/language/loops.md) | [Loops 68](../user manual/language/loops.md) | [Maps 69](../user manual/language/maps.md) | [Maps 70](../user manual/language/maps.md) | [Matrices 71](../user manual/language/matrices.md) | [Matrices 72](../user manual/language/matrices.md) | [Methods 73](../user manual/language/methods.md) | [Methods 74](../user manual/language/methods.md) | [Objects 75](../user manual/language/objects.md) | [Objects 76](../user manual/language/objects.md) | [Operators 77](../user manual/language/operators.md) | [Operators 78](../user manual/language/operators.md) | [Script structure 79](../user manual/language/script_structure.md) | [Script structure 80](../user manual/language/script_structure.md) | [Type system 81](../user manual/language/type_system.md) | [Type system 82](../user manual/language/type_system.md) | [User-defined functions 83](../user manual/language/user_defined_functions.md) | [User-defined functions 84](../user manual/language/user_defined_functions.md) | [Variable declarations 85](../user manual/language/variable_declarations.md) | [Variable declarations 86](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 87](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 3 88](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 4 89](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 90](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 91](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 92](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 93](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 94](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 95](../user manual/release_notes/release_notes.md) | [Release notes 96](../user manual/release_notes/release_notes.md) | [Colors 97](../user manual/visuals/colors.md) | [Colors 98](../user manual/visuals/colors.md) | [Fills 99](../user manual/visuals/fills.md) | [Fills 100](../user manual/visuals/fills.md) | [Levels 101](../user manual/visuals/levels.md) | [Levels 102](../user manual/visuals/levels.md) | [Lines and boxes 103](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 104](../user manual/visuals/lines_and_boxes.md) | [Overview 105](../user manual/visuals/overview.md) | [Overview 106](../user manual/visuals/overview.md) | [Plots 107](../user manual/visuals/plots.md) | [Plots 108](../user manual/visuals/plots.md) | [Tables 109](../user manual/visuals/tables.md) | [Tables 110](../user manual/visuals/tables.md) | [Text and shapes 111](../user manual/visuals/text_and_shapes.md) | [Text and shapes 112](../user manual/visuals/text_and_shapes.md) | [Debugging 113](../user manual/writing_scripts/debugging.md) | [Debugging 114](../user manual/writing_scripts/debugging.md) | [Limitations 115](../user manual/writing_scripts/limitations.md) | [Limitations 116](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 117](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 118](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 119](../user manual/writing_scripts/style_guide.md) | [Style guide 120](../user manual/writing_scripts/style_guide.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip), [int](https://www.tradingview.com/pine-script-reference/v6/#type_int), [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool), [color](https://www.tradingview.com/pine-script-reference/v6/#type_color), [string](https://www.tradingview.com/pine-script-reference/v6/#type_string)  



---

## int

Keyword used to explicitly declare the "int" (integer) type of a variable or a parameter.

Example

```
//@version=6
indicator("int")
int i = 14    // Same as `i = 14`
i := na
plot(i)
```

Remarks

Explicitly mentioning the type in a variable declaration is optional, except when it is initialized with [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). Learn more about Pine Script® types in the User Manual page on the [Type System](../user manual/language/type_system.md).

### See also

Related terms: [bool](#bool), [const](#const), [float](#float), [label](#label), [linefill](#linefill), [series](#series), [simple](#simple), [string](#string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Bar states 4](../user manual/concepts/bar_states.md) | [Chart information 5](../user manual/concepts/chart_information.md) | [Chart information 6](../user manual/concepts/chart_information.md) | [Inputs 7](../user manual/concepts/inputs.md) | [Inputs 8](../user manual/concepts/inputs.md) | [Libraries 9](../user manual/concepts/libraries.md) | [Libraries 10](../user manual/concepts/libraries.md) | [Other timeframes and data 11](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 12](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 13](../user manual/concepts/sessions.md) | [Sessions 14](../user manual/concepts/sessions.md) | [Strategies 15](../user manual/concepts/strategies.md) | [Strategies 16](../user manual/concepts/strategies.md) | [Strings 17](../user manual/concepts/strings.md) | [Strings 18](../user manual/concepts/strings.md) | [Time 19](built_in_variables.md#time) | [Time 20](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 21](../user manual/errors_and_warnings/CE10101.md) | [The condition of the “X” statement must evaluate to a “bool” value 22](../user manual/errors_and_warnings/CE10101.md) | [Memory limits exceeded 23](../user manual/errors_and_warnings/RE10139.md) | [Memory limits exceeded 24](../user manual/errors_and_warnings/RE10139.md) | [Alerts 25](../user manual/faq/alerts.md) | [Alerts 26](../user manual/faq/alerts.md) | [Data structures 27](../user manual/faq/data_structures.md) | [Data structures 28](../user manual/faq/data_structures.md) | [Functions 29](../user manual/faq/functions.md) | [Functions 30](../user manual/faq/functions.md) | [Indicators 31](../user manual/faq/indicators.md) | [Indicators 32](../user manual/faq/indicators.md) | [Other data and timeframes 33](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 34](../user manual/faq/other_data_and_timeframes.md) | [Programming 35](../user manual/faq/programming.md) | [Programming 36](../user manual/faq/programming.md) | [Strategies 37](../user manual/faq/strategies.md) | [Strategies 38](../user manual/faq/strategies.md) | [Techniques 39](../user manual/faq/techniques.md) | [Techniques 40](../user manual/faq/techniques.md) | [Times, dates, and sessions 41](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 42](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 43](../user manual/faq/variables_and_operators.md) | [Variables and operators 44](../user manual/faq/variables_and_operators.md) | [Visuals 45](../user manual/faq/visuals.md) | [Visuals 46](../user manual/faq/visuals.md) | [Arrays 47](../user manual/language/arrays.md) | [Arrays 48](../user manual/language/arrays.md) | [Conditional structures 49](../user manual/language/conditional_structures.md) | [Conditional structures 50](../user manual/language/conditional_structures.md) | [Declaration statements 51](../user manual/language/declaration_statements.md) | [Declaration statements 52](../user manual/language/declaration_statements.md) | [Enums 53](../user manual/language/enums.md) | [Enums 54](../user manual/language/enums.md) | [Execution model 55](../user manual/language/execution_model.md) | [Execution model 56](../user manual/language/execution_model.md) | [Identifiers 57](../user manual/language/identifiers.md) | [Identifiers 58](../user manual/language/identifiers.md) | [Loops 59](../user manual/language/loops.md) | [Loops 60](../user manual/language/loops.md) | [Maps 61](../user manual/language/maps.md) | [Maps 62](../user manual/language/maps.md) | [Matrices 63](../user manual/language/matrices.md) | [Matrices 64](../user manual/language/matrices.md) | [Methods 65](../user manual/language/methods.md) | [Methods 66](../user manual/language/methods.md) | [Objects 67](../user manual/language/objects.md) | [Objects 68](../user manual/language/objects.md) | [Operators 69](../user manual/language/operators.md) | [Operators 70](../user manual/language/operators.md) | [Script structure 71](../user manual/language/script_structure.md) | [Script structure 72](../user manual/language/script_structure.md) | [Type system 73](../user manual/language/type_system.md) | [Type system 74](../user manual/language/type_system.md) | [User-defined functions 75](../user manual/language/user_defined_functions.md) | [User-defined functions 76](../user manual/language/user_defined_functions.md) | [Variable declarations 77](../user manual/language/variable_declarations.md) | [Variable declarations 78](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 79](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 80](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 81](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 82](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 83](../user manual/release_notes/release_notes.md) | [Release notes 84](../user manual/release_notes/release_notes.md) | [Colors 85](../user manual/visuals/colors.md) | [Colors 86](../user manual/visuals/colors.md) | [Fills 87](../user manual/visuals/fills.md) | [Fills 88](../user manual/visuals/fills.md) | [Levels 89](../user manual/visuals/levels.md) | [Levels 90](../user manual/visuals/levels.md) | [Lines and boxes 91](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 92](../user manual/visuals/lines_and_boxes.md) | [Overview 93](../user manual/visuals/overview.md) | [Overview 94](../user manual/visuals/overview.md) | [Plots 95](../user manual/visuals/plots.md) | [Plots 96](../user manual/visuals/plots.md) | [Tables 97](../user manual/visuals/tables.md) | [Tables 98](../user manual/visuals/tables.md) | [Text and shapes 99](../user manual/visuals/text_and_shapes.md) | [Text and shapes 100](../user manual/visuals/text_and_shapes.md) | [Debugging 101](../user manual/writing_scripts/debugging.md) | [Debugging 102](../user manual/writing_scripts/debugging.md) | [Limitations 103](../user manual/writing_scripts/limitations.md) | [Limitations 104](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 105](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 106](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 107](../user manual/writing_scripts/style_guide.md) | [Style guide 108](../user manual/writing_scripts/style_guide.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip), [float](https://www.tradingview.com/pine-script-reference/v6/#type_float), [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool), [color](https://www.tradingview.com/pine-script-reference/v6/#type_color), [string](https://www.tradingview.com/pine-script-reference/v6/#type_string)  



---

## label

Keyword used to explicitly declare the "label" type of a variable or a parameter. Label objects (or IDs) can be created with the [label.new()](built_in_functions.md#label.new) function.

Example

```
//@version=6
indicator("label")
// Empty `label1` label ID.
var label label1 = na
// `label` type is unnecessary because `label.new()` returns "label" type.
var label2 = label.new(na, na, na)
if barstate.islastconfirmedhistory
    label3 = label.new(bar_index, high, text = "label3 text")
```

Remarks

Label objects are always of "series" form.

### See also

Related terms: [bool](#bool), [const](#const), [float](#float), [int](#int), [linefill](#linefill), [series](#series), [simple](#simple), [string](#string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Bar states 4](../user manual/concepts/bar_states.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Inputs 6](../user manual/concepts/inputs.md) | [Libraries 7](../user manual/concepts/libraries.md) | [Libraries 8](../user manual/concepts/libraries.md) | [Other timeframes and data 9](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 10](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 11](../user manual/concepts/sessions.md) | [Sessions 12](../user manual/concepts/sessions.md) | [Strategies 13](../user manual/concepts/strategies.md) | [Strategies 14](../user manual/concepts/strategies.md) | [Strings 15](../user manual/concepts/strings.md) | [Strings 16](../user manual/concepts/strings.md) | [Time 17](built_in_variables.md#time) | [Time 18](built_in_variables.md#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 19](../user manual/errors_and_warnings/CW10003.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 20](../user manual/errors_and_warnings/CW10003.md) | [Alerts 21](../user manual/faq/alerts.md) | [Alerts 22](../user manual/faq/alerts.md) | [Data structures 23](../user manual/faq/data_structures.md) | [Data structures 24](../user manual/faq/data_structures.md) | [Functions 25](../user manual/faq/functions.md) | [Functions 26](../user manual/faq/functions.md) | [Indicators 27](../user manual/faq/indicators.md) | [Indicators 28](../user manual/faq/indicators.md) | [Programming 29](../user manual/faq/programming.md) | [Programming 30](../user manual/faq/programming.md) | [Strategies 31](../user manual/faq/strategies.md) | [Strategies 32](../user manual/faq/strategies.md) | [Strings and formatting 33](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 34](../user manual/faq/strings_and_formatting.md) | [Techniques 35](../user manual/faq/techniques.md) | [Techniques 36](../user manual/faq/techniques.md) | [Times, dates, and sessions 37](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 38](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 39](../user manual/faq/variables_and_operators.md) | [Variables and operators 40](../user manual/faq/variables_and_operators.md) | [Visuals 41](../user manual/faq/visuals.md) | [Visuals 42](../user manual/faq/visuals.md) | [Arrays 43](../user manual/language/arrays.md) | [Arrays 44](../user manual/language/arrays.md) | [Conditional structures 45](../user manual/language/conditional_structures.md) | [Conditional structures 46](../user manual/language/conditional_structures.md) | [Declaration statements 47](../user manual/language/declaration_statements.md) | [Declaration statements 48](../user manual/language/declaration_statements.md) | [Execution model 49](../user manual/language/execution_model.md) | [Execution model 50](../user manual/language/execution_model.md) | [Loops 51](../user manual/language/loops.md) | [Loops 52](../user manual/language/loops.md) | [Maps 53](../user manual/language/maps.md) | [Maps 54](../user manual/language/maps.md) | [Matrices 55](../user manual/language/matrices.md) | [Matrices 56](../user manual/language/matrices.md) | [Methods 57](../user manual/language/methods.md) | [Methods 58](../user manual/language/methods.md) | [Objects 59](../user manual/language/objects.md) | [Objects 60](../user manual/language/objects.md) | [Script structure 61](../user manual/language/script_structure.md) | [Script structure 62](../user manual/language/script_structure.md) | [Type system 63](../user manual/language/type_system.md) | [Type system 64](../user manual/language/type_system.md) | [User-defined functions 65](../user manual/language/user_defined_functions.md) | [User-defined functions 66](../user manual/language/user_defined_functions.md) | [Variable declarations 67](../user manual/language/variable_declarations.md) | [Variable declarations 68](../user manual/language/variable_declarations.md) | [To Pine Script® version 6 69](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 70](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 71](../user manual/primer/first_indicator.md) | [First indicator 72](../user manual/primer/first_indicator.md) | [Release notes 73](../user manual/release_notes/release_notes.md) | [Release notes 74](../user manual/release_notes/release_notes.md) | [Lines and boxes 75](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 76](../user manual/visuals/lines_and_boxes.md) | [Overview 77](../user manual/visuals/overview.md) | [Overview 78](../user manual/visuals/overview.md) | [Tables 79](../user manual/visuals/tables.md) | [Tables 80](../user manual/visuals/tables.md) | [Text and shapes 81](../user manual/visuals/text_and_shapes.md) | [Text and shapes 82](../user manual/visuals/text_and_shapes.md) | [Debugging 83](../user manual/writing_scripts/debugging.md) | [Debugging 84](../user manual/writing_scripts/debugging.md) | [Limitations 85](../user manual/writing_scripts/limitations.md) | [Limitations 86](../user manual/writing_scripts/limitations.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [label.new()](built_in_functions.md#label.new)  



---

## linefill

Keyword used to explicitly declare the "linefill" type of a variable or a parameter. Linefill objects (or IDs) can be created with the [linefill.new()](built_in_functions.md#linefill.new) function.

Example

```
//@version=6
indicator("linefill", overlay=true)
// Empty `linefill1` line ID.
var linefill linefill1 = na
// `linefill` type is unnecessary because `linefill.new()` returns "linefill" type.
var linefill2 = linefill.new(na, na, na)

if barstate.islastconfirmedhistory
    line1 = line.new(bar_index - 10, high+1, bar_index, high+1, extend = extend.right)
    line2 = line.new(bar_index - 10, low+1, bar_index, low+1, extend = extend.right)
    linefill3 = linefill.new(line1, line2, color = color.new(color.green, 80))
```

Remarks

Linefill objects are always of "series" form.

### See also

Related terms: [bool](#bool), [const](#const), [float](#float), [int](#int), [label](#label), [series](#series), [simple](#simple), [string](#string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Times, dates, and sessions 3](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Maps 5](../user manual/language/maps.md) | [Maps 6](../user manual/language/maps.md) | [Matrices 7](../user manual/language/matrices.md) | [Matrices 8](../user manual/language/matrices.md) | [Methods 9](../user manual/language/methods.md) | [Methods 10](../user manual/language/methods.md) | [Objects 11](../user manual/language/objects.md) | [Objects 12](../user manual/language/objects.md) | [Type system 13](../user manual/language/type_system.md) | [Type system 14](../user manual/language/type_system.md) | [Variable declarations 15](../user manual/language/variable_declarations.md) | [Variable declarations 16](../user manual/language/variable_declarations.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Release notes 18](../user manual/release_notes/release_notes.md) | [Fills 19](../user manual/visuals/fills.md) | [Fills 20](../user manual/visuals/fills.md) | [Lines and boxes 21](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 22](../user manual/visuals/lines_and_boxes.md) | [Overview 23](../user manual/visuals/overview.md) | [Overview 24](../user manual/visuals/overview.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [line](https://www.tradingview.com/pine-script-reference/v6/#type_line), [label](https://www.tradingview.com/pine-script-reference/v6/#type_label), [table](https://www.tradingview.com/pine-script-reference/v6/#type_table), [box](https://www.tradingview.com/pine-script-reference/v6/#type_box), [linefill.new()](built_in_functions.md#linefill.new)  



---

## series

The `series` keyword explicitly assigns the "series" type qualifier to variables and function parameters. Variables and parameters that use the "series" qualifier can reference values that change throughout a script's execution.

Explicit use of the `series` keyword when declaring the parameters of a library's exported functions is typically unnecessary, as the compiler can usually automatically detect whether a parameter is compatible with "series" or "simple" qualified values. By default, all exported function parameters are qualified as "series" wherever possible.

In variable declarations, the compiler can usually infer the qualified type automatically based on the values assigned to a variable, and it can automatically change a variable's qualifier to a stronger one when necessary. The type qualifier hierarchy is "const" < "input" < "simple" < "series", where "series" is the strongest.

Explicitly declaring a variable with the `series` keyword restricts the type qualifier to "series", meaning the script cannot pass its value to any variable or function parameter that requires a value with a weaker qualifier ("const", "input", or "simple").

When using this keyword to specify the type qualifier, one must also use a type keyword to declare the allowed type.

Syntax

```
export [method ]<functionName>([[series ]<paramType>] <paramName>[ = <defaultValue>])

[method ]<functionName>([series <paramType> ]<paramName>[ = <defaultValue>])

[var/varip ]series <variableType> <variableName> = <variableValue>
```

Example

```
//@version=6
//@description A library with custom functions.
library("CustomFunctions", overlay = true)

//@function Finds the highest `source` value over `length` bars, filtered by the `cond` condition.
export conditionalHighest(series float source, series bool cond, series int length) =>
    //@variable The highest `source` value from when the `cond` was `true` over `length` bars.
    series float result = na
    // Loop to find the highest value.
    for i = 0 to length - 1
        if cond[i]
            value   = source[i]
            result := math.max(nz(result, value), value)
    // Return the `result`.
    result

//@variable Is `true` once every five bars.
series bool condition = bar_index % 5 == 0

//@variable The highest `close` value from every fifth bar over the last 100 bars.
series float hiValue = conditionalHighest(close, condition, 100)

plot(hiValue)
bgcolor(condition ? color.new(color.teal, 80) : na)
```

Example

```
//@version=6
indicator("series variable not allowed")

//@variable A variable declared as "series int" with a value of 5.
series int myVar = 5

// This call causes an error.
// The `histbase` accepts "input int/float". It can't accept the stronger "series int" qualified type.
plot(close, style = plot.style_histogram, histbase = myVar)
```

Remarks

To learn more, see our User Manual's section on [type qualifiers](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers).

### See also

Related terms: [bool](#bool), [const](#const), [float](#float), [int](#int), [label](#label), [linefill](#linefill), [simple](#simple), [string](#string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Non-standard charts data 5](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 7](../user manual/concepts/repainting.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Strategies 9](../user manual/concepts/strategies.md) | [Strings 10](../user manual/concepts/strings.md) | [Time 11](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 12](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 13](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 14](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 15](../user manual/errors_and_warnings/RE10143.md) | [Alerts 16](../user manual/faq/alerts.md) | [Data structures 17](../user manual/faq/data_structures.md) | [Functions 18](../user manual/faq/functions.md) | [FAQ 19](../user manual/faq/general.md) | [Indicators 20](../user manual/faq/indicators.md) | [Other data and timeframes 21](../user manual/faq/other_data_and_timeframes.md) | [Strategies 22](../user manual/faq/strategies.md) | [Strings and formatting 23](../user manual/faq/strings_and_formatting.md) | [Techniques 24](../user manual/faq/techniques.md) | [Variables and operators 25](../user manual/faq/variables_and_operators.md) | [Visuals 26](../user manual/faq/visuals.md) | [Arrays 27](../user manual/language/arrays.md) | [Built-ins 28](../user manual/language/built_ins.md) | [Declaration statements 29](../user manual/language/declaration_statements.md) | [Enums 30](../user manual/language/enums.md) | [Execution model 31](../user manual/language/execution_model.md) | [Loops 32](../user manual/language/loops.md) | [Maps 33](../user manual/language/maps.md) | [Matrices 34](../user manual/language/matrices.md) | [Operators 35](../user manual/language/operators.md) | [Script structure 36](../user manual/language/script_structure.md) | [Type system 37](../user manual/language/type_system.md) | [User-defined functions 38](../user manual/language/user_defined_functions.md) | [Variable declarations 39](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 40](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 41](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 42](../user manual/primer/first_indicator.md) | [Next steps 43](../user manual/primer/next_steps.md) | [Release notes 44](../user manual/release_notes/release_notes.md) | [Backgrounds 45](../user manual/visuals/backgrounds.md) | [Bar coloring 46](../user manual/visuals/bar_coloring.md) | [Bar plotting 47](../user manual/visuals/bar_plotting.md) | [Colors 48](../user manual/visuals/colors.md) | [Fills 49](../user manual/visuals/fills.md) | [Levels 50](../user manual/visuals/levels.md) | [Lines and boxes 51](../user manual/visuals/lines_and_boxes.md) | [Overview 52](../user manual/visuals/overview.md) | [Plots 53](../user manual/visuals/plots.md) | [Text and shapes 54](../user manual/visuals/text_and_shapes.md) | [Debugging 55](../user manual/writing_scripts/debugging.md) | [Limitations 56](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 57](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 58](../user manual/writing_scripts/publishing.md) | [Style guide 59](../user manual/writing_scripts/style_guide.md)  

References: [simple](https://www.tradingview.com/pine-script-reference/v6/#type_simple), [const](https://www.tradingview.com/pine-script-reference/v6/#type_const)  



---

## simple

The `simple` keyword explicitly assigns the "simple" type qualifier to variables and function parameters. Variables and parameters that use the "simple" qualifier can reference values established at the beginning of a script's execution that do not change later.

To restrict the parameters in a library's exported functions to only allow values with a "simple" or weaker type qualifier, using the `simple` keyword when declaring parameters is often necessary, as libraries automatically qualify all parameters as "series" wherever possible by default. Explicitly restricting functions to accept "simple" arguments also allows them to return "simple" values in some cases, depending on the operations they execute, making them usable with the parameters of built-in functions that do not allow "series" arguments.

In variable declarations, the compiler can usually infer the qualified type automatically based on the values assigned to a variable, and it can automatically change a variable's qualifier to a stronger one when necessary. The type qualifier hierarchy is "const" < "input" < "simple" < "series", where "simple" is stronger than "input" and "const".

Explicitly declaring a variable with the `simple` keyword restricts the type qualifier to "simple", meaning the script cannot pass its value to any variable or function parameter that requires a value with a weaker qualifier ("const" or "input"). Additionally, one cannot assign a "series" value to a variable explicitly declared with the `simple` keyword.

When using this keyword to specify the type qualifier, one must also use a type keyword to declare the allowed type.

Syntax

```
export [method ]<functionName>([[simple ]<paramType>] <paramName>[ = <defaultValue>])

[method ]<functionName>([simple <paramType> ]<paramName>[ = <defaultValue>])

[var/varip ]simple <variableType> <variableName> = <variableValue></variableValue>
```

Example

```
//@version=6
//@description A library with custom functions.
library("CustomFunctions", overlay = true)

//@function         Calculates the length values for a ribbon of four EMAs by multiplying the `baseLength`.
//@param baseLength The initial EMA length. Requires "simple int" because you can't use "series int" in `ta.ema()`.
//@returns          A tuple of length values.
export ribbonLengths(simple int baseLength) =>
    simple int length1 = baseLength
    simple int length2 = baseLength * 2
    simple int length3 = baseLength * 3
    simple int length4 = baseLength * 4
    [length1, length2, length3, length4]

// Get a tuple of "simple int" length values.
[len1, len2, len3, len4] = ribbonLengths(14)

// Plot four EMAs using the values from the tuple.
plot(ta.ema(close, len1), "EMA 1", color = color.red)
plot(ta.ema(close, len2), "EMA 1", color = color.orange)
plot(ta.ema(close, len3), "EMA 1", color = color.green)
plot(ta.ema(close, len4), "EMA 1", color = color.blue)
```

Example

```
//@version=6
indicator("can't change simple to series")

//@variable A variable declared as "simple float" with a value of 5.0.
simple float myVar = 5.0

// This reassignment causes an error.
// The `close` variable returns a "series float" value. Since `myVar` is restricted to "simple" values, it cannot
// change its qualifier to "series".
myVar := close

plot(myVar)
```

Remarks

To learn more, see our User Manual's section on [type qualifiers](https://www.tradingview.com/pine-script-docs/language/type-system/#qualifiers).

### See also

Related terms: [bool](#bool), [const](#const), [float](#float), [int](#int), [label](#label), [linefill](#linefill), [series](#series), [string](#string)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Libraries 4](../user manual/concepts/libraries.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 6](../user manual/concepts/repainting.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Strategies 8](../user manual/concepts/strategies.md) | [Strings 9](../user manual/concepts/strings.md) | [Time 10](built_in_variables.md#time) | [Timeframes 11](../user manual/concepts/timeframes.md) | [Memory limits exceeded 12](../user manual/errors_and_warnings/RE10139.md) | [Alerts 13](../user manual/faq/alerts.md) | [Data structures 14](../user manual/faq/data_structures.md) | [Functions 15](../user manual/faq/functions.md) | [FAQ 16](../user manual/faq/general.md) | [Other data and timeframes 17](../user manual/faq/other_data_and_timeframes.md) | [Programming 18](../user manual/faq/programming.md) | [Strategies 19](../user manual/faq/strategies.md) | [Strings and formatting 20](../user manual/faq/strings_and_formatting.md) | [Techniques 21](../user manual/faq/techniques.md) | [Times, dates, and sessions 22](../user manual/faq/times_dates_and_sessions.md) | [Visuals 23](../user manual/faq/visuals.md) | [Arrays 24](../user manual/language/arrays.md) | [Conditional structures 25](../user manual/language/conditional_structures.md) | [Declaration statements 26](../user manual/language/declaration_statements.md) | [Enums 27](../user manual/language/enums.md) | [Execution model 28](../user manual/language/execution_model.md) | [Loops 29](../user manual/language/loops.md) | [Matrices 30](../user manual/language/matrices.md) | [Methods 31](../user manual/language/methods.md) | [Operators 32](../user manual/language/operators.md) | [Script structure 33](../user manual/language/script_structure.md) | [Type system 34](../user manual/language/type_system.md) | [User-defined functions 35](../user manual/language/user_defined_functions.md) | [Variable declarations 36](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 37](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 5 38](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 39](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 40](../user manual/release_notes/release_notes.md) | [Bar plotting 41](../user manual/visuals/bar_plotting.md) | [Colors 42](../user manual/visuals/colors.md) | [Fills 43](../user manual/visuals/fills.md) | [Lines and boxes 44](../user manual/visuals/lines_and_boxes.md) | [Overview 45](../user manual/visuals/overview.md) | [Plots 46](../user manual/visuals/plots.md) | [Text and shapes 47](../user manual/visuals/text_and_shapes.md) | [Debugging 48](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 49](../user manual/writing_scripts/profiling_and_optimization.md) | [Publishing scripts 50](../user manual/writing_scripts/publishing.md) | [Style guide 51](../user manual/writing_scripts/style_guide.md)  

References: [series](https://www.tradingview.com/pine-script-reference/v6/#type_series), [const](https://www.tradingview.com/pine-script-reference/v6/#type_const)  



---

## string

Keyword used to explicitly declare the "string" type of a variable or a parameter.

Example

```
//@version=6
indicator("string")
string s = "Hello World!"    // Same as `s = "Hello world!"`
// string s = na // same as ""
plot(na, title=s)
```

Remarks

Explicitly mentioning the type in a variable declaration is optional, except when it is initialized with [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). Learn more about Pine Script® types in the User Manual page on the [Type System](../user manual/language/type_system.md).

### See also

Related terms: [bool](#bool), [const](#const), [float](#float), [int](#int), [label](#label), [linefill](#linefill), [series](#series), [simple](#simple)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 3](../user manual/concepts/alerts.md) | [Alerts 4](../user manual/concepts/alerts.md) | [Bar states 5](../user manual/concepts/bar_states.md) | [Bar states 6](../user manual/concepts/bar_states.md) | [Chart information 7](../user manual/concepts/chart_information.md) | [Chart information 8](../user manual/concepts/chart_information.md) | [Inputs 9](../user manual/concepts/inputs.md) | [Inputs 10](../user manual/concepts/inputs.md) | [Libraries 11](../user manual/concepts/libraries.md) | [Libraries 12](../user manual/concepts/libraries.md) | [Other timeframes and data 13](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 14](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 15](../user manual/concepts/repainting.md) | [Repainting 16](../user manual/concepts/repainting.md) | [Sessions 17](../user manual/concepts/sessions.md) | [Sessions 18](../user manual/concepts/sessions.md) | [Strategies 19](../user manual/concepts/strategies.md) | [Strategies 20](../user manual/concepts/strategies.md) | [Strings 21](../user manual/concepts/strings.md) | [Strings 22](../user manual/concepts/strings.md) | [Time 23](built_in_variables.md#time) | [Time 24](built_in_variables.md#time) | [Timeframes 25](../user manual/concepts/timeframes.md) | [Timeframes 26](../user manual/concepts/timeframes.md) | [Alerts 27](../user manual/faq/alerts.md) | [Alerts 28](../user manual/faq/alerts.md) | [Data structures 29](../user manual/faq/data_structures.md) | [Data structures 30](../user manual/faq/data_structures.md) | [Functions 31](../user manual/faq/functions.md) | [Functions 32](../user manual/faq/functions.md) | [Indicators 33](../user manual/faq/indicators.md) | [Indicators 34](../user manual/faq/indicators.md) | [Other data and timeframes 35](../user manual/faq/other_data_and_timeframes.md) | [Other data and timeframes 36](../user manual/faq/other_data_and_timeframes.md) | [Programming 37](../user manual/faq/programming.md) | [Programming 38](../user manual/faq/programming.md) | [Strategies 39](../user manual/faq/strategies.md) | [Strategies 40](../user manual/faq/strategies.md) | [Strings and formatting 41](../user manual/faq/strings_and_formatting.md) | [Strings and formatting 42](../user manual/faq/strings_and_formatting.md) | [Techniques 43](../user manual/faq/techniques.md) | [Techniques 44](../user manual/faq/techniques.md) | [Times, dates, and sessions 45](../user manual/faq/times_dates_and_sessions.md) | [Times, dates, and sessions 46](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 47](../user manual/faq/variables_and_operators.md) | [Variables and operators 48](../user manual/faq/variables_and_operators.md) | [Visuals 49](../user manual/faq/visuals.md) | [Visuals 50](../user manual/faq/visuals.md) | [Arrays 51](../user manual/language/arrays.md) | [Arrays 52](../user manual/language/arrays.md) | [Conditional structures 53](../user manual/language/conditional_structures.md) | [Conditional structures 54](../user manual/language/conditional_structures.md) | [Declaration statements 55](../user manual/language/declaration_statements.md) | [Declaration statements 56](../user manual/language/declaration_statements.md) | [Enums 57](../user manual/language/enums.md) | [Enums 58](../user manual/language/enums.md) | [Execution model 59](../user manual/language/execution_model.md) | [Execution model 60](../user manual/language/execution_model.md) | [Loops 61](../user manual/language/loops.md) | [Loops 62](../user manual/language/loops.md) | [Maps 63](../user manual/language/maps.md) | [Maps 64](../user manual/language/maps.md) | [Matrices 65](../user manual/language/matrices.md) | [Matrices 66](../user manual/language/matrices.md) | [Methods 67](../user manual/language/methods.md) | [Methods 68](../user manual/language/methods.md) | [Objects 69](../user manual/language/objects.md) | [Objects 70](../user manual/language/objects.md) | [Operators 71](../user manual/language/operators.md) | [Operators 72](../user manual/language/operators.md) | [Script structure 73](../user manual/language/script_structure.md) | [Script structure 74](../user manual/language/script_structure.md) | [Type system 75](../user manual/language/type_system.md) | [Type system 76](../user manual/language/type_system.md) | [User-defined functions 77](../user manual/language/user_defined_functions.md) | [User-defined functions 78](../user manual/language/user_defined_functions.md) | [Variable declarations 79](../user manual/language/variable_declarations.md) | [Variable declarations 80](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 81](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 82](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 83](../user manual/migration_guides/to_pine_version_6.md) | [To Pine Script® version 6 84](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 85](../user manual/primer/first_indicator.md) | [First indicator 86](../user manual/primer/first_indicator.md) | [Release notes 87](../user manual/release_notes/release_notes.md) | [Release notes 88](../user manual/release_notes/release_notes.md) | [Lines and boxes 89](../user manual/visuals/lines_and_boxes.md) | [Lines and boxes 90](../user manual/visuals/lines_and_boxes.md) | [Overview 91](../user manual/visuals/overview.md) | [Overview 92](../user manual/visuals/overview.md) | [Plots 93](../user manual/visuals/plots.md) | [Plots 94](../user manual/visuals/plots.md) | [Tables 95](../user manual/visuals/tables.md) | [Tables 96](../user manual/visuals/tables.md) | [Text and shapes 97](../user manual/visuals/text_and_shapes.md) | [Text and shapes 98](../user manual/visuals/text_and_shapes.md) | [Debugging 99](../user manual/writing_scripts/debugging.md) | [Debugging 100](../user manual/writing_scripts/debugging.md) | [Limitations 101](../user manual/writing_scripts/limitations.md) | [Limitations 102](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 103](../user manual/writing_scripts/profiling_and_optimization.md) | [Profiling and optimization 104](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 105](../user manual/writing_scripts/style_guide.md) | [Style guide 106](../user manual/writing_scripts/style_guide.md)  

References: [var](https://www.tradingview.com/pine-script-reference/v6/#kw_var), [varip](https://www.tradingview.com/pine-script-reference/v6/#kw_varip), [int](https://www.tradingview.com/pine-script-reference/v6/#type_int), [float](https://www.tradingview.com/pine-script-reference/v6/#type_float), [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool), [str.tostring()](str.md#str.tostring), [str.format()](str.md#str.format)  



---
