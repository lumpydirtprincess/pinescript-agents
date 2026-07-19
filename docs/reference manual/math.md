# Math

## math.abs()

8 overloads

Absolute value of `number` is `number` if `number` >= 0, or -`number` otherwise.

Syntax & Overloads

[```\\
math.abs(number) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.abs-0) [```\\
math.abs(number) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.abs-1) [```\\
math.abs(number) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.abs-2) [```\\
math.abs(number) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.abs-3) [```\\
math.abs(number) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.abs-4) [```\\
math.abs(number) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.abs-5) [```\\
math.abs(number) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.abs-6) [```\\
math.abs(number) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.abs-7)

Arguments

number (const int) The number to use in the calculation.

Returns

The absolute value of `number`.

### See also

Related terms: [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e), [math.exp](#math.exp)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Time 3](built_in_variables.md#time) | [Functions 4](../user manual/faq/functions.md) | [Strategies 5](../user manual/faq/strategies.md) | [Built-ins 6](../user manual/language/built_ins.md) | [Loops 7](../user manual/language/loops.md) | [Matrices 8](../user manual/language/matrices.md) | [To Pine Script® version 5 9](../user manual/migration_guides/to_pine_version_5.md) | [Colors 10](../user manual/visuals/colors.md) | [Overview 11](../user manual/visuals/overview.md) | [Debugging 12](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 13](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## math.acos()

4 overloads

The acos function returns the arccosine (in radians) of number such that cos(acos(y)) = y for y in range \[-1, 1\].

Syntax & Overloads

[```\\
math.acos(angle) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.acos-0) [```\\
math.acos(angle) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.acos-1) [```\\
math.acos(angle) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.acos-2) [```\\
math.acos(angle) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.acos-3)

Arguments

angle (const int/float) The value, in radians, to use in the calculation.

Returns

The arc cosine of a value; the returned angle is in the range \[0, Pi\], or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if y is outside of range \[-1, 1\].

### See also

Related terms: [math.abs](#math.abs), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e), [math.exp](#math.exp)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## math.asin()

4 overloads

The asin function returns the arcsine (in radians) of number such that sin(asin(y)) = y for y in range \[-1, 1\].

Syntax & Overloads

[```\\
math.asin(angle) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.asin-0) [```\\
math.asin(angle) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.asin-1) [```\\
math.asin(angle) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.asin-2) [```\\
math.asin(angle) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.asin-3)

Arguments

angle (const int/float) The value, in radians, to use in the calculation.

Returns

The arcsine of a value; the returned angle is in the range \[-Pi/2, Pi/2\], or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if y is outside of range \[-1, 1\].

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e), [math.exp](#math.exp)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## math.atan()

4 overloads

The atan function returns the arctangent (in radians) of number such that tan(atan(y)) = y for any y.

Syntax & Overloads

[```\\
math.atan(angle) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.atan-0) [```\\
math.atan(angle) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.atan-1) [```\\
math.atan(angle) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.atan-2) [```\\
math.atan(angle) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.atan-3)

Arguments

angle (const int/float) The value, in radians, to use in the calculation.

Returns

The arc tangent of a value; the returned angle is in the range \[-Pi/2, Pi/2\].

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e), [math.exp](#math.exp)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## math.avg()

2 overloads

Calculates average of all given series (elementwise).

Syntax & Overloads

[```\\
math.avg(number0, number1, ...) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.avg-0) [```\\
math.avg(number0, number1, ...) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.avg-1)

Arguments

number0, number1, ... (simple int/float) A sequence of numbers to use in the calculation.

Returns

Average.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e), [math.exp](#math.exp)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Functions 3](../user manual/faq/functions.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Colors 5](../user manual/visuals/colors.md) | [Plots 6](../user manual/visuals/plots.md) | [Debugging 7](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 8](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [math.sum()](#math.sum), [ta.cum()](ta.md#ta.cum), [ta.sma()](ta.md#ta.sma)  



---

## math.ceil()

4 overloads

Rounds the specified `number` up to the smallest whole number ("int" value) that is greater than or equal to it.

Syntax & Overloads

[```\\
math.ceil(number) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.ceil-0) [```\\
math.ceil(number) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.ceil-1) [```\\
math.ceil(number) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.ceil-2) [```\\
math.ceil(number) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.ceil-3)

Arguments

number (const int/float) The number to round.

Returns

The smallest "int" value that is greater than or equal to the `number`.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.cos](#math.cos), [math.e](#math.e), [math.exp](#math.exp)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Indicators 3](../user manual/faq/indicators.md) | [Operators 4](../user manual/language/operators.md) | [To Pine Script® version 5 5](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 6](../user manual/migration_guides/to_pine_version_6.md) | [Fills 7](../user manual/visuals/fills.md)  

References: [math.floor()](#math.floor), [math.round()](#math.round)  



---

## math.cos()

4 overloads

The cos function returns the trigonometric cosine of an angle.

Syntax & Overloads

[```\\
math.cos(angle) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.cos-0) [```\\
math.cos(angle) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.cos-1) [```\\
math.cos(angle) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.cos-2) [```\\
math.cos(angle) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.cos-3)

Arguments

angle (const int/float) Angle, in radians.

Returns

The trigonometric cosine of an angle.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.e](#math.e), [math.exp](#math.exp)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [To Pine Script® version 5 2](../user manual/migration_guides/to_pine_version_5.md) | [Fills 3](../user manual/visuals/fills.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 5](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## math.e

Is a named constant for [Euler's number](https://en.wikipedia.org/wiki/E_(mathematical_constant)). It is equal to 2.7182818284590452.

Type

const float

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.exp](#math.exp)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [math.phi](https://www.tradingview.com/pine-script-reference/v6/#const_math.phi), [math.pi](https://www.tradingview.com/pine-script-reference/v6/#const_math.pi), [math.rphi](https://www.tradingview.com/pine-script-reference/v6/#const_math.rphi)  



---

## math.exp()

4 overloads

The exp function of `number` is e raised to the power of `number`, where e is Euler's number.

Syntax & Overloads

[```\\
math.exp(number) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.exp-0) [```\\
math.exp(number) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.exp-1) [```\\
math.exp(number) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.exp-2) [```\\
math.exp(number) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.exp-3)

Arguments

number (const int/float) The number to use in the calculation.

Returns

A value representing e raised to the power of `number`.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Loops 2](../user manual/language/loops.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [math.pow()](#math.pow)  



---

## math.floor()

4 overloads

Rounds the specified `number` down to the largest whole number ("int" value) that is less than or equal to it.

Syntax & Overloads

[```\\
math.floor(number) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.floor-0) [```\\
math.floor(number) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.floor-1) [```\\
math.floor(number) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.floor-2) [```\\
math.floor(number) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.floor-3)

Arguments

number (const int/float) The number to round.

Returns

The largest "int" value that is less than or equal to the `number`.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [Operators 3](../user manual/language/operators.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 5](../user manual/migration_guides/to_pine_version_6.md)  

References: [math.ceil()](#math.ceil), [math.round()](#math.round)  



---

## math.log()

4 overloads

Natural logarithm of any `number` \> 0 is the unique y such that e^y = `number`.

Syntax & Overloads

[```\\
math.log(number) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log-0) [```\\
math.log(number) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log-1) [```\\
math.log(number) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log-2) [```\\
math.log(number) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log-3)

Arguments

number (const int/float) The number to use in the calculation.

Returns

The natural logarithm of `number`.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Built-ins 2](../user manual/language/built_ins.md) | [Variable declarations 3](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 5](../user manual/writing_scripts/debugging.md)  

References: [math.log10()](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log10)  



---

## math.log10()

4 overloads

The common (or base 10) logarithm of `number` is the power to which 10 must be raised to obtain the `number`. 10^y = `number`.

Syntax & Overloads

[```\\
math.log10(number) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log10-0) [```\\
math.log10(number) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log10-1) [```\\
math.log10(number) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log10-2) [```\\
math.log10(number) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.log10-3)

Arguments

number (const int/float) The number to use in the calculation.

Returns

The base 10 logarithm of `number`.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Functions 2](../user manual/faq/functions.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [math.log()](#math.log)  



---

## math.max()

8 overloads

Returns the greatest of multiple values.

Syntax & Overloads

[```\\
math.max(number0, number1, ...) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max-0) [```\\
math.max(number0, number1, ...) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max-1) [```\\
math.max(number0, number1, ...) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max-2) [```\\
math.max(number0, number1, ...) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max-3) [```\\
math.max(number0, number1, ...) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max-4) [```\\
math.max(number0, number1, ...) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max-5) [```\\
math.max(number0, number1, ...) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max-6) [```\\
math.max(number0, number1, ...) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.max-7)

Arguments

number0, number1, ... (const int) A sequence of numbers to use in the calculation.

Example

```
//@version=6
indicator("math.max", overlay=true)
plot(math.max(close, open))
plot(math.max(close, math.max(open, 42)))
```

Returns

The greatest of multiple given values.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Strings 5](../user manual/concepts/strings.md) | [Time 6](built_in_variables.md#time) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 7](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 8](../user manual/errors_and_warnings/RE10139.md) | [FAQ 9](../user manual/faq/general.md) | [Indicators 10](../user manual/faq/indicators.md) | [Programming 11](../user manual/faq/programming.md) | [Strategies 12](../user manual/faq/strategies.md) | [Techniques 13](../user manual/faq/techniques.md) | [Times, dates, and sessions 14](../user manual/faq/times_dates_and_sessions.md) | [Visuals 15](../user manual/faq/visuals.md) | [Built-ins 16](../user manual/language/built_ins.md) | [Execution model 17](../user manual/language/execution_model.md) | [Loops 18](../user manual/language/loops.md) | [Matrices 19](../user manual/language/matrices.md) | [Type system 20](../user manual/language/type_system.md) | [Variable declarations 21](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 22](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 23](../user manual/migration_guides/to_pine_version_6.md) | [Colors 24](../user manual/visuals/colors.md) | [Lines and boxes 25](../user manual/visuals/lines_and_boxes.md) | [Plots 26](../user manual/visuals/plots.md) | [Debugging 27](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 28](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [math.min()](#math.min)  



---

## math.min()

8 overloads

Returns the smallest of multiple values.

Syntax & Overloads

[```\\
math.min(number0, number1, ...) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.min-0) [```\\
math.min(number0, number1, ...) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.min-1) [```\\
math.min(number0, number1, ...) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.min-2) [```\\
math.min(number0, number1, ...) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.min-3) [```\\
math.min(number0, number1, ...) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.min-4) [```\\
math.min(number0, number1, ...) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.min-5) [```\\
math.min(number0, number1, ...) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.min-6) [```\\
math.min(number0, number1, ...) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.min-7)

Arguments

number0, number1, ... (const int) A sequence of numbers to use in the calculation.

Example

```
//@version=6
indicator("math.min", overlay=true)
plot(math.min(close, open))
plot(math.min(close, math.min(open, 42)))
```

Returns

The smallest of multiple given values.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Time 5](built_in_variables.md#time) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 6](../user manual/errors_and_warnings/RE10143.md) | [FAQ 7](../user manual/faq/general.md) | [Indicators 8](../user manual/faq/indicators.md) | [Programming 9](../user manual/faq/programming.md) | [Techniques 10](../user manual/faq/techniques.md) | [Times, dates, and sessions 11](../user manual/faq/times_dates_and_sessions.md) | [Visuals 12](../user manual/faq/visuals.md) | [Arrays 13](../user manual/language/arrays.md) | [Execution model 14](../user manual/language/execution_model.md) | [Matrices 15](../user manual/language/matrices.md) | [Variable declarations 16](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 17](../user manual/migration_guides/to_pine_version_5.md) | [Colors 18](../user manual/visuals/colors.md) | [Plots 19](../user manual/visuals/plots.md) | [Profiling and optimization 20](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [math.max()](#math.max)  



---

## math.phi

Is a named constant for the [golden ratio](https://en.wikipedia.org/wiki/Golden_ratio). It is equal to 1.6180339887498948.

Type

const float

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [math.e](https://www.tradingview.com/pine-script-reference/v6/#const_math.e), [math.pi](https://www.tradingview.com/pine-script-reference/v6/#const_math.pi), [math.rphi](https://www.tradingview.com/pine-script-reference/v6/#const_math.rphi)  



---

## math.pi

Is a named constant for [Archimedes' constant](https://en.wikipedia.org/wiki/Pi). It is equal to 3.1415926535897932.

Type

const float

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md) | [Fills 3](../user manual/visuals/fills.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 5](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [math.e](https://www.tradingview.com/pine-script-reference/v6/#const_math.e), [math.phi](https://www.tradingview.com/pine-script-reference/v6/#const_math.phi), [math.rphi](https://www.tradingview.com/pine-script-reference/v6/#const_math.rphi)  



---

## math.pow()

4 overloads

Mathematical power function.

Syntax & Overloads

[```\\
math.pow(base, exponent) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.pow-0) [```\\
math.pow(base, exponent) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.pow-1) [```\\
math.pow(base, exponent) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.pow-2) [```\\
math.pow(base, exponent) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.pow-3)

Arguments

base (const int/float) Specify the base to use.

exponent (const int/float) Specifies the exponent.

Example

```
//@version=6
indicator("math.pow", overlay=true)
plot(math.pow(close, 2))
```

Returns

`base` raised to the power of `exponent`. If `base` is a series, it is calculated elementwise.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Variable declarations 2](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md) | [Debugging 5](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 6](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [math.sqrt()](#math.sqrt), [math.exp()](#math.exp)  



---

## math.random()

Returns a pseudo-random value. The function will generate a different sequence of values for each script execution. Using the same value for the optional seed argument will produce a repeatable sequence.

Syntax

```
math.random(min, max, seed) → series float
```

Arguments

min (series int/float) The lower bound of the range of random values. The value is not included in the range. The default is 0.

max (series int/float) The upper bound of the range of random values. The value is not included in the range. The default is 1.

seed (series int) Optional argument. When the same seed is used, allows successive calls to the function to produce a repeatable set of values.

Returns

A random value.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Functions 3](../user manual/faq/functions.md) | [Arrays 4](../user manual/language/arrays.md) | [Built-ins 5](../user manual/language/built_ins.md) | [Loops 6](../user manual/language/loops.md) | [Maps 7](../user manual/language/maps.md) | [Matrices 8](../user manual/language/matrices.md) | [Type system 9](../user manual/language/type_system.md) | [User-defined functions 10](../user manual/language/user_defined_functions.md) | [Variable declarations 11](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 12](../user manual/migration_guides/to_pine_version_5.md) | [Colors 13](../user manual/visuals/colors.md) | [Lines and boxes 14](../user manual/visuals/lines_and_boxes.md) | [Debugging 15](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 16](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## math.round()

8 overloads

Returns the value of `number` rounded to the nearest integer, with ties rounding up. If the `precision` parameter is used, returns a float value rounded to that amount of decimal places.

Syntax & Overloads

[```\\
math.round(number) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round-0) [```\\
math.round(number) → input int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round-1) [```\\
math.round(number) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round-2) [```\\
math.round(number) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round-3) [```\\
math.round(number, precision) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round-4) [```\\
math.round(number, precision) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round-5) [```\\
math.round(number, precision) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round-6) [```\\
math.round(number, precision) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round-7)

Arguments

number (const int/float) The value to be rounded.

Returns

The value of `number` rounded to the nearest integer, or according to precision.

Remarks

Note that for 'na' values function returns 'na'.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Functions 4](../user manual/faq/functions.md) | [Arrays 5](../user manual/language/arrays.md) | [Built-ins 6](../user manual/language/built_ins.md) | [Loops 7](../user manual/language/loops.md) | [Maps 8](../user manual/language/maps.md) | [Operators 9](../user manual/language/operators.md) | [Type system 10](../user manual/language/type_system.md) | [To Pine Script® version 5 11](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 12](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Fills 14](../user manual/visuals/fills.md) | [Lines and boxes 15](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 16](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [math.ceil()](#math.ceil), [math.floor()](#math.floor)  



---

## math.round_to_mintick()

2 overloads

Returns the value rounded to the symbol's mintick, i.e. the nearest value that can be divided by [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick), without the remainder, with ties rounding up.

Syntax & Overloads

[```\\
math.round_to_mintick(number) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round_to_mintick-0) [```\\
math.round_to_mintick(number) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.round_to_mintick-1)

Arguments

number (simple int/float) The value to be rounded.

Returns

The `number` rounded to tick precision.

Remarks

Note that for 'na' values function returns 'na'.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Alerts 3](../user manual/faq/alerts.md) | [Functions 4](../user manual/faq/functions.md) | [Strategies 5](../user manual/faq/strategies.md) | [Variables and operators 6](../user manual/faq/variables_and_operators.md) | [Built-ins 7](../user manual/language/built_ins.md) | [Type system 8](../user manual/language/type_system.md) | [To Pine Script® version 5 9](../user manual/migration_guides/to_pine_version_5.md)  

References: [math.ceil()](#math.ceil), [math.floor()](#math.floor)  



---

## math.rphi

Is a named constant for the [golden ratio conjugate](https://en.wikipedia.org/wiki/Golden_ratio#Golden_ratio_conjugate). It is equal to 0.6180339887498948.

Type

const float

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [math.e](https://www.tradingview.com/pine-script-reference/v6/#const_math.e), [math.pi](https://www.tradingview.com/pine-script-reference/v6/#const_math.pi), [math.phi](https://www.tradingview.com/pine-script-reference/v6/#const_math.phi)  



---

## math.sign()

4 overloads

Sign (signum) of `number` is zero if `number` is zero, 1.0 if `number` is greater than zero, -1.0 if `number` is less than zero.

Syntax & Overloads

[```\\
math.sign(number) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sign-0) [```\\
math.sign(number) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sign-1) [```\\
math.sign(number) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sign-2) [```\\
math.sign(number) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sign-3)

Arguments

number (const int/float) The number to use in the calculation.

Returns

The sign of the argument.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 3](../user manual/faq/strategies.md) | [Visuals 4](../user manual/faq/visuals.md) | [Variable declarations 5](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 6](../user manual/migration_guides/to_pine_version_5.md) | [Colors 7](../user manual/visuals/colors.md) | [Debugging 8](../user manual/writing_scripts/debugging.md)  



---

## math.sin()

4 overloads

The sin function returns the trigonometric sine of an angle.

Syntax & Overloads

[```\\
math.sin(angle) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sin-0) [```\\
math.sin(angle) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sin-1) [```\\
math.sin(angle) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sin-2) [```\\
math.sin(angle) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sin-3)

Arguments

angle (const int/float) Angle, in radians.

Returns

The trigonometric sine of an angle.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [To Pine Script® version 5 2](../user manual/migration_guides/to_pine_version_5.md) | [Fills 3](../user manual/visuals/fills.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md)  



---

## math.sqrt()

4 overloads

Square root of any `number` >= 0 is the unique y >= 0 such that y^2 = `number`.

Syntax & Overloads

[```\\
math.sqrt(number) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sqrt-0) [```\\
math.sqrt(number) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sqrt-1) [```\\
math.sqrt(number) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sqrt-2) [```\\
math.sqrt(number) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.sqrt-3)

Arguments

number (const int/float) The number to use in the calculation.

Returns

The square root of `number`.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [User-defined functions 3](../user manual/language/user_defined_functions.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Lines and boxes 6](../user manual/visuals/lines_and_boxes.md) | [Profiling and optimization 7](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [math.pow()](#math.pow)  



---

## math.sum()

The sum function returns the sliding sum of last y values of x.

Syntax

```
math.sum(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

Sum of `source` for `length` bars back.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Techniques 3](../user manual/faq/techniques.md) | [Execution model 4](../user manual/language/execution_model.md) | [To Pine Script® version 5 5](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 6](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 7](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.cum()](ta.md#ta.cum), [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for)  



---

## math.tan()

4 overloads

The tan function returns the trigonometric tangent of an angle.

Syntax & Overloads

[```\\
math.tan(angle) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.tan-0) [```\\
math.tan(angle) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.tan-1) [```\\
math.tan(angle) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.tan-2) [```\\
math.tan(angle) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_math.tan-3)

Arguments

angle (const int/float) Angle, in radians.

Returns

The trigonometric tangent of an angle.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## math.todegrees()

Returns an approximately equivalent angle in degrees from an angle measured in radians.

Syntax

```
math.todegrees(radians) → series float
```

Arguments

radians (series int/float) Angle in radians.

Returns

The angle value in degrees.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## math.toradians()

Returns an approximately equivalent angle in radians from an angle measured in degrees.

Syntax

```
math.toradians(degrees) → series float
```

Arguments

degrees (series int/float) Angle in degrees.

Returns

The angle value in radians.

### See also

Related terms: [math.abs](#math.abs), [math.acos](#math.acos), [math.asin](#math.asin), [math.atan](#math.atan), [math.avg](#math.avg), [math.ceil](#math.ceil), [math.cos](#math.cos), [math.e](#math.e)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---
