# Operators

## =>

The '=>' operator is used in user-defined function declarations and in [switch](https://www.tradingview.com/pine-script-reference/v6/#kw_switch) statements.

The function declaration syntax is:

Syntax

```
<identifier>([<parameter_name>[=<default_value>]], ...) =>
    <local_block>
    <function_result>
```

A <local_block> is zero or more Pine Script® statements.

The <function_result> is a variable, an expression, or a tuple.

Example

```
//@version=6
indicator("=>")
// single-line function
f1(x, y) => x + y
// multi-line function
f2(x, y) =>
    sum = x + y
    sumChange = ta.change(sum, 10)
    // Function automatically returns the last expression used in it
plot(f1(30, 8) + f2(1, 3))
```

Remarks

You can learn more about user-defined functions in the User Manual's pages on [Declaring functions](../user manual/language/user_defined_functions.md) and [Libraries](../user manual/concepts/libraries.md).

### See also

Related terms: [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than), [less_than_or_equal](#less_than_or_equal)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Repainting 2](../user manual/concepts/repainting.md) | [Programming 3](../user manual/faq/programming.md) | [Techniques 4](../user manual/faq/techniques.md) | [Loops 5](../user manual/language/loops.md) | [Script structure 6](../user manual/language/script_structure.md) | [User-defined functions 7](../user manual/language/user_defined_functions.md) | [To Pine Script® version 6 8](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 9](../user manual/primer/first_indicator.md) | [Overview 10](../user manual/visuals/overview.md) | [Plots 11](../user manual/visuals/plots.md) | [Text and shapes 12](../user manual/visuals/text_and_shapes.md)  



---

## /

Division. Applicable to numerical expressions.

Syntax

```
expr1 / expr2
```

Returns

Integer or float value, or series of values.

### See also

Related terms: [arrow](#arrow), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than), [less_than_or_equal](#less_than_or_equal)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Timeframes 3](../user manual/concepts/timeframes.md) | [Functions 4](../user manual/faq/functions.md) | [Strategies 5](../user manual/faq/strategies.md) | [Execution model 6](../user manual/language/execution_model.md) | [Methods 7](../user manual/language/methods.md) | [Plots 8](../user manual/visuals/plots.md) | [Profiling and optimization 9](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## /=

Division assignment. Applicable to numerical expressions.

Syntax

```
expr1 /= expr2
```

Example

```
//@version=6
indicator("/=")
// Equals to expr1 = expr1 / expr2.
float a = 3.0
b = 3
a /= b
// Result: a = 1.
plot(a)
```

Returns

Integer or float value, or series of values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than), [less_than_or_equal](#less_than_or_equal)  



---

## =

Assignment operator. Assigns an initial value or reference to a declared variable. It means _this is a new variable, and it starts with this value_.

Syntax

```
<var_name> := <initial_value>
```

Example

```
//@version=6
indicator("`=` showcase")
// The following are all valid variable declarations.
i = 1
MS_IN_ONE_MINUTE = 1000 * 60
showPlotInput = input.bool(true, "Show plots")
pHi = ta.pivothigh(5, 5)
plotColor = color.green

plot(pHi, color = plotColor, display = showPlotInput ? display.all : display.none, precision = i)
```

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than), [less_than_or_equal](#less_than_or_equal)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Time 5](built_in_variables.md#time) | [Timeframes 6](../user manual/concepts/timeframes.md) | [Data structures 7](../user manual/faq/data_structures.md) | [Other data and timeframes 8](../user manual/faq/other_data_and_timeframes.md) | [Strategies 9](../user manual/faq/strategies.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 11](../user manual/faq/variables_and_operators.md) | [Visuals 12](../user manual/faq/visuals.md) | [Arrays 13](../user manual/language/arrays.md) | [Declaration statements 14](../user manual/language/declaration_statements.md) | [Execution model 15](../user manual/language/execution_model.md) | [Matrices 16](../user manual/language/matrices.md) | [Methods 17](../user manual/language/methods.md) | [Operators 18](../user manual/language/operators.md) | [Variable declarations 19](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 20](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 21](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 22](../user manual/primer/first_indicator.md) | [Release notes 23](../user manual/release_notes/release_notes.md) | [Bar plotting 24](../user manual/visuals/bar_plotting.md) | [Lines and boxes 25](../user manual/visuals/lines_and_boxes.md) | [Debugging 26](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 27](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 28](../user manual/writing_scripts/style_guide.md)  



---

## ==

Equality operator. Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the operands are considered equal, and [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise. This operator is compatible with all value types, including "int", "float", "bool", "color", and "string". The operator can also compare two line or label IDs.

Syntax

```
expr1 == expr2
```

Returns

Boolean value, or series of boolean values.

Remarks

This operator rounds "float" operands to nine fractional digits.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than), [less_than_or_equal](#less_than_or_equal)  



---

## >

Greater than. Applicable to numerical expressions.

Syntax

```
expr1 > expr2
```

Returns

Boolean value, or series of boolean values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than), [less_than_or_equal](#less_than_or_equal)  



---

## >=

Greater than or equal to. Applicable to numerical expressions.

Syntax

```
expr1 >= expr2
```

Returns

Boolean value, or series of boolean values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [less_than](#less_than), [less_than_or_equal](#less_than_or_equal)  



---

## <

Less than. Applicable to numerical expressions.

Syntax

```
expr1 < expr2
```

Returns

Boolean value, or series of boolean values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than_or_equal](#less_than_or_equal)  



---

## <=

Less than or equal to. Applicable to numerical expressions.

Syntax

```
expr1 <= expr2
```

Returns

Boolean value, or series of boolean values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  



---

## -

Subtraction or unary minus. Applicable to numerical expressions.

Syntax

```
expr1 - expr2
```

Returns

Returns integer or float value, or series of values:

Binary `-` returns expr1 minus expr2.

Unary `-` returns the negation of expr.

Remarks

You may use arithmetic operators with numbers as well as with series variables. In case of usage with series the operators are applied elementwise.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/faq/strategies.md) | [Arrays 3](../user manual/language/arrays.md) | [Operators 4](../user manual/language/operators.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Profiling and optimization 6](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## -=

Subtraction assignment. Applicable to numerical expressions.

Syntax

```
expr1 -= expr2
```

Example

```
//@version=6
indicator("-=")
// Equals to expr1 = expr1 - expr2.
a = 2
b = 3
a -= b
// Result: a = -1.
plot(a)
```

Returns

Integer or float value, or series of values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  



---

## %

Modulo (integer remainder). Applicable to numerical expressions.

Syntax

```
expr1 % expr2
```

Returns

Integer or float value, or series of values.

Remarks

In Pine Script®, when the integer remainder is calculated, the quotient is truncated, i.e. rounded towards the lowest absolute value. The resulting value will have the same sign as the dividend.

Example: `-1 % 9 = -1 - 9 * int(-1/9) = -1 - 9 * int(-0.111) = -1 - 9 * 0 = -1.`

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [Operators 3](../user manual/language/operators.md)  



---

## %=

Modulo assignment. Applicable to numerical expressions.

Syntax

```
expr1 %= expr2
```

Example

```
//@version=6
indicator("%=")
// Equals to expr1 = expr1 % expr2.
a = 3
b = 3
a %= b
// Result: a = 0.
plot(a)
```

Returns

Integer or float value, or series of values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  



---

## \*

Multiplication. Applicable to numerical expressions.

Syntax

```
expr1 * expr2
```

Returns

Integer or float value, or series of values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Declaration statements 4](../user manual/language/declaration_statements.md) | [Matrices 5](../user manual/language/matrices.md) | [Operators 6](../user manual/language/operators.md) | [Variable declarations 7](../user manual/language/variable_declarations.md)  



---

## \*=

Multiplication assignment. Applicable to numerical expressions.

Syntax

```
expr1 *= expr2
```

Example

```
//@version=6
indicator("*=")
// Equals to expr1 = expr1 * expr2.
a = 2
b = 3
a *= b
// Result: a = 6.
plot(a)
```

Returns

Integer or float value, or series of values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  



---

## !=

Inequality operator. Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the operands are considered not equal, and [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise. This operator is compatible with all value types, including "int", "float", "bool", "color", and "string". The operator can also compare two line or label IDs.

Syntax

```
expr1 != expr2
```

Returns

Boolean value, or series of boolean values.

Remarks

This operator rounds "float" operands to nine fractional digits.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  



---

## +

Addition or unary plus. Applicable to numerical expressions or strings.

Syntax

```
expr1 + expr2
```

Returns

Binary `+` for strings returns concatenation of expr1 and expr2

For numbers returns integer or float value, or series of values:

Binary `+` returns expr1 plus expr2.

Unary `+` returns expr (does nothing added just for the symmetry with the unary - operator).

Remarks

You may use arithmetic operators with numbers as well as with series variables. In case of usage with series the operators are applied elementwise.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Strings 3](../user manual/concepts/strings.md) | [Alerts 4](../user manual/faq/alerts.md) | [Techniques 5](../user manual/faq/techniques.md) | [Declaration statements 6](../user manual/language/declaration_statements.md) | [Enums 7](../user manual/language/enums.md) | [Release notes 8](../user manual/release_notes/release_notes.md)  



---

## +=

Addition assignment. Applicable to numerical expressions or strings.

Syntax

```
expr1 += expr2
```

Example

```
//@version=6
indicator("+=")
// Equals to expr1 = expr1 + expr2.
a = 2
b = 3
a += b
// Result: a = 5.
plot(a)
```

Returns

For strings returns concatenation of expr1 and expr2. For numbers returns integer or float value, or series of values.

Remarks

You may use arithmetic operators with numbers as well as with series variables. In case of usage with series the operators are applied elementwise.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  



---

## :=

Reassignment operator. It is used to assign a new value to a previously declared variable.

Syntax

```
<var_name> := <new_value>
```

Example

```
//@version=6
indicator("My script")

myVar = 10

if close > open
    // Modifies the existing global scope `myVar` variable by changing its value from 10 to 20.
    myVar := 20
    // Creates a new `myVar` variable local to the `if` condition and unreachable from the global scope.
    // Does not affect the `myVar` declared in global scope.
    myVar = 30

plot(myVar)
```

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Techniques 3](../user manual/faq/techniques.md) | [Variables and operators 4](../user manual/faq/variables_and_operators.md) | [Conditional structures 5](../user manual/language/conditional_structures.md) | [Execution model 6](../user manual/language/execution_model.md) | [Loops 7](../user manual/language/loops.md) | [Matrices 8](../user manual/language/matrices.md) | [Operators 9](../user manual/language/operators.md) | [Type system 10](../user manual/language/type_system.md) | [User-defined functions 11](../user manual/language/user_defined_functions.md) | [Variable declarations 12](../user manual/language/variable_declarations.md)  



---

## \[\]

Series subscript. Provides access to previous values of series expr1. expr2 is the number of bars back, and must be numerical. Floats will be rounded down.

Syntax

```
expr1[expr2]
```

Example

```
//@version=6
indicator("[]")
// [] can be used to "save" variable value between bars
a = 0.0 // declare `a`
a := a[1] // immediately set current value to the same as previous. `na` in the beginning of history
if high == low // if some condition - change `a` value to another
    a := low
plot(a)
```

Returns

A series of values.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  

References: [math.floor()](math.md#math.floor)  



---

## ?:

Ternary conditional operator.

Syntax

```
expr1 ? expr2 : expr3
```

Example

```
//@version=6
indicator("?:")
// Draw circles at the bars where open crosses close
s2 = ta.cross(open, close) ? math.avg(open,close) : na
plot(s2, style=plot.style_circles, linewidth=2, color=color.red)

// Combination of ?: operators for 'switch'-like logic
c = timeframe.isintraday ? color.red : timeframe.isdaily ? color.green : timeframe.isweekly ? color.blue : color.gray
plot(hl2, color=c)
```

Returns

expr2 if expr1 is evaluated to true, expr3 otherwise. Zero value (0 and also NaN, +Infinity, -Infinity) is considered to be false, any other value is true.

Remarks

Use [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) for 'else' branch if you do not need it.

You can combine two or more [?:](https://www.tradingview.com/pine-script-reference/v6/#op_?:) operators to achieve the equivalent of a 'switch'-like statement (see examples above).

You may use arithmetic operators with numbers as well as with series variables. In case of usage with series the operators are applied elementwise.

### See also

Related terms: [arrow](#arrow), [divide](#divide), [divide_assign](#divide_assign), [equal](#equal), [equal_equal](#equal_equal), [greater_than](#greater_than), [greater_than_or_equal](#greater_than_or_equal), [less_than](#less_than)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [The condition of the “X” statement must evaluate to a “bool” value 5](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 6](../user manual/errors_and_warnings/CW10003.md) | [Other data and timeframes 7](../user manual/faq/other_data_and_timeframes.md) | [Techniques 8](../user manual/faq/techniques.md) | [Visuals 9](../user manual/faq/visuals.md) | [Declaration statements 10](../user manual/language/declaration_statements.md) | [Execution model 11](../user manual/language/execution_model.md) | [Operators 12](../user manual/language/operators.md) | [Script structure 13](../user manual/language/script_structure.md) | [Type system 14](../user manual/language/type_system.md) | [User-defined functions 15](../user manual/language/user_defined_functions.md) | [To Pine Script® version 5 16](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 17](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 18](../user manual/release_notes/release_notes.md) | [Bar coloring 19](../user manual/visuals/bar_coloring.md) | [Colors 20](../user manual/visuals/colors.md) | [Debugging 21](../user manual/writing_scripts/debugging.md) | [Limitations 22](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 23](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [na](https://www.tradingview.com/pine-script-reference/v6/#var_na)  



---
