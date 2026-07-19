# Ta

## ta.accdist

Accumulation/distribution index.

Type

series float

### See also

Related terms: [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change), [ta.cmo](#ta.cmo)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [To Pine Script® version 5 2](../user manual/migration_guides/to_pine_version_5.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  



---

## ta.alma()

Arnaud Legoux Moving Average. It uses Gaussian distribution as weights for moving average.

Syntax

```
ta.alma(series, length, offset, sigma, floor) → series float
```

Arguments

series (series int/float) Series of values to process.

length (series int) Number of bars (length).

offset (simple int/float) Controls tradeoff between smoothness (closer to 1) and responsiveness (closer to 0).

sigma (simple int/float) Changes the smoothness of ALMA. The larger sigma the smoother ALMA.

floor (simple bool) An optional parameter. Specifies whether the offset calculation is floored before ALMA is calculated. Default value is false.

Example

```
//@version=6
indicator("ta.alma", overlay=true)
plot(ta.alma(close, 9, 0.85, 6))

// same on pine, but much less efficient
pine_alma(series, windowsize, offset, sigma) =>
    m = offset * (windowsize - 1)
    //m = math.floor(offset * (windowsize - 1)) // Used as m when math.floor=true
    s = windowsize / sigma
    norm = 0.0
    sum = 0.0
    for i = 0 to windowsize - 1
        weight = math.exp(-1 * math.pow(i - m, 2) / (2 * math.pow(s, 2)))
        norm := norm + weight
        sum := sum + series[windowsize - i - 1] * weight
    sum / norm
plot(pine_alma(close, 9, 0.85, 6))
```

Returns

Arnaud Legoux Moving Average.

Remarks

`na` values in the `source` series are included in calculations and will produce an `na` result.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change), [ta.cmo](#ta.cmo)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Visuals 2](../user manual/faq/visuals.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md) | [Plots 4](../user manual/visuals/plots.md)  

References: [ta.sma()](#ta.sma), [ta.ema()](#ta.ema), [ta.rma()](#ta.rma), [ta.wma()](#ta.wma), [ta.vwma()](#ta.vwma), [ta.swma()](#ta.swma)  



---

## ta.atr()

Function atr (average true range) returns the RMA of true range. True range is max(high - low, abs(high - close\[1\]), abs(low - close\[1\])).

Syntax

```
ta.atr(length) → series float
```

Arguments

length (simple int) Length (number of bars back).

Example

```
//@version=6
indicator("ta.atr")
plot(ta.atr(14))

//the same on pine
pine_atr(length) =>
    trueRange = na(high[1])? high-low : math.max(math.max(high - low, math.abs(high - close[1])), math.abs(low - close[1]))
    //true range can be also calculated with ta.tr(true)
    ta.rma(trueRange, length)

plot(pine_atr(14))
```

Returns

Average true range.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change), [ta.cmo](#ta.cmo)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other data and timeframes 2](../user manual/faq/other_data_and_timeframes.md) | [Strategies 3](../user manual/faq/strategies.md) | [Visuals 4](../user manual/faq/visuals.md) | [Loops 5](../user manual/language/loops.md) | [To Pine Script® version 5 6](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 7](../user manual/migration_guides/to_pine_version_6.md) | [Colors 8](../user manual/visuals/colors.md) | [Lines and boxes 9](../user manual/visuals/lines_and_boxes.md) | [Tables 10](../user manual/visuals/tables.md) | [Debugging 11](../user manual/writing_scripts/debugging.md)  

References: [ta.tr()](#ta.tr), [ta.rma()](#ta.rma)  



---

## ta.barssince()

Counts the number of bars since the last time the condition was true.

Syntax

```
ta.barssince(condition) → series int
```

Arguments

condition (series bool) The condition to check for.

Example

```
//@version=6
indicator("ta.barssince")
// get number of bars since last color.green bar
plot(ta.barssince(close >= open))
```

Returns

Number of bars since condition was true.

Remarks

If the condition has never been met prior to the current bar, the function returns na.

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change), [ta.cmo](#ta.cmo)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Repainting 2](../user manual/concepts/repainting.md) | [Functions 3](../user manual/faq/functions.md) | [FAQ 4](../user manual/faq/general.md) | [Techniques 5](../user manual/faq/techniques.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 7](../user manual/language/built_ins.md) | [Colors 8](../user manual/visuals/colors.md)  

References: [ta.lowestbars()](#ta.lowestbars), [ta.highestbars()](#ta.highestbars), [ta.valuewhen()](#ta.valuewhen), [ta.highest()](#ta.highest), [ta.lowest()](#ta.lowest)  



---

## ta.bb()

Bollinger Bands. A Bollinger Band is a technical analysis tool defined by a set of lines plotted two standard deviations (positively and negatively) away from a simple moving average (SMA) of the security's price, but can be adjusted to user preferences.

Syntax

```
ta.bb(series, length, mult) → [series float, series float, series float]
```

Arguments

series (series int/float) Series of values to process.

length (series int) Number of bars (length).

mult (simple int/float) Standard deviation factor.

Example

```
//@version=6
indicator("ta.bb")

[middle, upper, lower] = ta.bb(close, 5, 4)
plot(middle, color=color.yellow)
plot(upper, color=color.yellow)
plot(lower, color=color.yellow)

// the same on pine
f_bb(src, length, mult) =>
    float basis = ta.sma(src, length)
    float dev = mult * ta.stdev(src, length)
    [basis, basis + dev, basis - dev]

[pineMiddle, pineUpper, pineLower] = f_bb(close, 5, 4)

plot(pineMiddle)
plot(pineUpper)
plot(pineLower)
```

Returns

Bollinger Bands.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change), [ta.cmo](#ta.cmo)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Variable declarations 2](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.sma()](#ta.sma), [ta.stdev()](#ta.stdev), [ta.kc()](#ta.kc)  



---

## ta.bbw()

Bollinger Bands Width. The Bollinger Band Width is the difference between the upper and the lower Bollinger Bands divided by the middle band.

Syntax

```
ta.bbw(series, length, mult) → series float
```

Arguments

series (series int/float) Series of values to process.

length (series int) Number of bars (length).

mult (simple int/float) Standard deviation factor.

Example

```
//@version=6
indicator("ta.bbw")

plot(ta.bbw(close, 5, 4), color=color.yellow)

// the same on pine
f_bbw(src, length, mult) =>
    float basis = ta.sma(src, length)
    float dev = mult * ta.stdev(src, length)
    (((basis + dev) - (basis - dev)) / basis) * 100

plot(f_bbw(close, 5, 4))
```

Returns

Bollinger Bands Width.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.cci](#ta.cci), [ta.change](#ta.change), [ta.cmo](#ta.cmo)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.bb()](#ta.bb), [ta.sma()](#ta.sma), [ta.stdev()](#ta.stdev)  



---

## ta.cci()

The CCI (commodity channel index) is calculated as the difference between the typical price of a commodity and its simple moving average, divided by the mean absolute deviation of the typical price. The index is scaled by an inverse factor of 0.015 to provide more readable numbers.

Syntax

```
ta.cci(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

Commodity channel index of source for length bars back.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.change](#ta.change), [ta.cmo](#ta.cmo)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [Enums 3](../user manual/language/enums.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Backgrounds 5](../user manual/visuals/backgrounds.md) | [Colors 6](../user manual/visuals/colors.md) | [Plots 7](../user manual/visuals/plots.md)  



---

## ta.change()

3 overloads

Compares the current `source` value to its value `length` bars ago and returns the difference.

Syntax & Overloads

[```\\
ta.change(source, length) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.change-0) [```\\
ta.change(source, length) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.change-1) [```\\
ta.change(source, length) → series bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.change-2)

Arguments

source (series int) Source series.

length (series int) How far the past `source` value is offset from the current one, in bars. Optional. The default is 1.

Example

```
//@version=6
indicator('Day and Direction Change', overlay = true)
dailyBarTime = time('1D')
isNewDay = ta.change(dailyBarTime) != 0
bgcolor(isNewDay ? color.new(color.green, 80) : na)

isGreenBar = close >= open
colorChange = ta.change(isGreenBar)
plotshape(colorChange, 'Direction Change')
```

Returns

The difference between the values when they are numerical. When a 'bool' source is used, returns `true` when the current source is different from the previous source.

Remarks

`na` values in the `source` series are included in calculations and will produce an `na` result.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.cmo](#ta.cmo)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Time 4](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 5](../user manual/errors_and_warnings/CE10101.md) | [Strategies 6](../user manual/faq/strategies.md) | [Techniques 7](../user manual/faq/techniques.md) | [Times, dates, and sessions 8](../user manual/faq/times_dates_and_sessions.md) | [Execution model 9](../user manual/language/execution_model.md) | [Variable declarations 10](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 11](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 12](../user manual/release_notes/release_notes.md) | [Colors 13](../user manual/visuals/colors.md) | [Plots 14](../user manual/visuals/plots.md) | [Text and shapes 15](../user manual/visuals/text_and_shapes.md) | [Debugging 16](../user manual/writing_scripts/debugging.md) | [Limitations 17](../user manual/writing_scripts/limitations.md)  

References: [ta.mom()](#ta.mom), [ta.cross()](#ta.cross)  



---

## ta.cmo()

Chande Momentum Oscillator. Calculates the difference between the sum of recent gains and the sum of recent losses and then divides the result by the sum of all price movement over the same period.

Syntax

```
ta.cmo(series, length) → series float
```

Arguments

series (series int/float) Series of values to process.

length (series int) Number of bars (length).

Example

```
//@version=6
indicator("ta.cmo")
plot(ta.cmo(close, 5), color=color.yellow)

// the same on pine
f_cmo(src, length) =>
    float mom = ta.change(src)
    float sm1 = math.sum((mom >= 0) ? mom : 0.0, length)
    float sm2 = math.sum((mom >= 0) ? 0.0 : -mom, length)
    100 * (sm1 - sm2) / (sm1 + sm2)

plot(f_cmo(close, 5))
```

Returns

Chande Momentum Oscillator.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.rsi()](#ta.rsi), [ta.stoch()](#ta.stoch), [math.sum()](math.md#math.sum)  



---

## ta.cog()

The cog (center of gravity) is an indicator based on statistics and the Fibonacci golden ratio.

Syntax

```
ta.cog(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Example

```
//@version=6
indicator("ta.cog", overlay=true)
plot(ta.cog(close, 10))

// the same on pine
pine_cog(source, length) =>
    sum = math.sum(source, length)
    num = 0.0
    for i = 0 to length - 1
        price = source[i]
        num := num + price * (i + 1)
    -num / sum

plot(pine_cog(close, 10))
```

Returns

Center of Gravity.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.stoch()](#ta.stoch)  



---

## ta.correlation()

Correlation coefficient. Describes the degree to which two series tend to deviate from their [ta.sma()](#ta.sma) values.

Syntax

```
ta.correlation(source1, source2, length) → series float
```

Arguments

source1 (series int/float) Source series.

source2 (series int/float) Target series.

length (series int) Length (number of bars back).

Returns

Correlation coefficient.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  

References: [request.security()](request.md#request.security)  



---

## ta.cross()

Syntax

```
ta.cross(source1, source2) → series bool
```

Arguments

source1 (series int/float) First data series.

source2 (series int/float) Second data series.

Returns

true if two series have crossed each other, otherwise false.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Time 3](built_in_variables.md#time) | [Data structures 4](../user manual/faq/data_structures.md) | [Type system 5](../user manual/language/type_system.md) | [To Pine Script® version 5 6](../user manual/migration_guides/to_pine_version_5.md) | [Colors 7](../user manual/visuals/colors.md) | [Lines and boxes 8](../user manual/visuals/lines_and_boxes.md)  

References: [ta.change()](#ta.change)  



---

## ta.crossover()

The `source1`-series is defined as having crossed over `source2`-series if, on the current bar, the value of `source1` is greater than the value of `source2`, and on the previous bar, the value of `source1` was less than or equal to the value of `source2`.

Syntax

```
ta.crossover(source1, source2) → series bool
```

Arguments

source1 (series int/float) First data series.

source2 (series int/float) Second data series.

Returns

true if `source1` crossed over `source2` otherwise false.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 5](../user manual/concepts/repainting.md) | [Strategies 6](../user manual/concepts/strategies.md) | [Alerts 7](../user manual/faq/alerts.md) | [Strategies 8](../user manual/faq/strategies.md) | [Strings and formatting 9](../user manual/faq/strings_and_formatting.md) | [Techniques 10](../user manual/faq/techniques.md) | [Visuals 11](../user manual/faq/visuals.md) | [Built-ins 12](../user manual/language/built_ins.md) | [Conditional structures 13](../user manual/language/conditional_structures.md) | [Declaration statements 14](../user manual/language/declaration_statements.md) | [Script structure 15](../user manual/language/script_structure.md) | [Type system 16](../user manual/language/type_system.md) | [To Pine Script® version 5 17](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 18](../user manual/migration_guides/to_pine_version_6.md) | [Plots 19](../user manual/visuals/plots.md)  



---

## ta.crossunder()

The `source1`-series is defined as having crossed under `source2`-series if, on the current bar, the value of `source1` is less than the value of `source2`, and on the previous bar, the value of `source1` was greater than or equal to the value of `source2`.

Syntax

```
ta.crossunder(source1, source2) → series bool
```

Arguments

source1 (series int/float) First data series.

source2 (series int/float) Second data series.

Returns

true if `source1` crossed under `source2` otherwise false.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 5](../user manual/concepts/repainting.md) | [Strategies 6](../user manual/concepts/strategies.md) | [Alerts 7](../user manual/faq/alerts.md) | [Strategies 8](../user manual/faq/strategies.md) | [Strings and formatting 9](../user manual/faq/strings_and_formatting.md) | [Techniques 10](../user manual/faq/techniques.md) | [Conditional structures 11](../user manual/language/conditional_structures.md) | [Declaration statements 12](../user manual/language/declaration_statements.md) | [Script structure 13](../user manual/language/script_structure.md) | [To Pine Script® version 5 14](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 15](../user manual/migration_guides/to_pine_version_6.md) | [Debugging 16](../user manual/writing_scripts/debugging.md)  



---

## ta.cum()

Cumulative (total) sum of `source`. In other words it's a sum of all elements of `source`.

Syntax

```
ta.cum(source) → series float
```

Arguments

source (series int/float) Source used for the calculation.

Returns

Total sum series.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/faq/strategies.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [math.sum()](math.md#math.sum)  



---

## ta.dev()

Measure of difference between the series and it's [ta.sma()](#ta.sma)

Syntax

```
ta.dev(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Example

```
//@version=6
indicator("ta.dev")
plot(ta.dev(close, 10))

// the same on pine
pine_dev(source, length) =>
    mean = ta.sma(source, length)
    sum = 0.0
    for i = 0 to length - 1
        val = source[i]
        sum := sum + math.abs(val - mean)
    dev = sum/length
plot(pine_dev(close, 10))
```

Returns

Deviation of `source` for `length` bars back.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.variance()](#ta.variance), [ta.stdev()](#ta.stdev)  



---

## ta.dmi()

The dmi function returns the directional movement index.

Syntax

```
ta.dmi(diLength, adxSmoothing) → [series float, series float, series float]
```

Arguments

diLength (simple int) DI Period.

adxSmoothing (simple int) ADX Smoothing Period.

Example

```
//@version=6
indicator(title="Directional Movement Index", shorttitle="DMI", format=format.price, precision=4)
len = input.int(17, minval=1, title="DI Length")
lensig = input.int(14, title="ADX Smoothing", minval=1)
[diplus, diminus, adx] = ta.dmi(len, lensig)
plot(adx, color=color.red, title="ADX")
plot(diplus, color=color.blue, title="+DI")
plot(diminus, color=color.orange, title="-DI")
```

Returns

[Tuple](https://www.tradingview.com/pine-script-docs/language/type-system/#tuples) of three DMI series: Positive Directional Movement (+DI), Negative Directional Movement (-DI) and Average Directional Movement Index (ADX).

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.rsi()](#ta.rsi), [ta.tsi()](#ta.tsi), [ta.mfi()](#ta.mfi)  



---

## ta.ema()

The ema function returns the exponentially weighted moving average. In ema weighting factors decrease exponentially. It calculates by using a formula: `EMA = alpha * source + (1 - alpha) * EMA[1]`, where `alpha = 2 / (length + 1)`.

Syntax

```
ta.ema(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (simple int) Number of bars (length).

Example

```
//@version=6
indicator("ta.ema")
plot(ta.ema(close, 15))

//the same on pine
pine_ema(src, length) =>
    alpha = 2 / (length + 1)
    sum = 0.0
    sum := na(sum[1]) ? src : alpha * src + (1 - alpha) * nz(sum[1])
plot(pine_ema(close,15))
```

Returns

Exponential moving average of `source` with alpha = 2 / (length + 1).

Remarks

Please note that using this variable/function can cause [indicator repainting](../user manual/concepts/repainting.md).

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Alerts 5](../user manual/faq/alerts.md) | [Data structures 6](../user manual/faq/data_structures.md) | [Other data and timeframes 7](../user manual/faq/other_data_and_timeframes.md) | [Techniques 8](../user manual/faq/techniques.md) | [Visuals 9](../user manual/faq/visuals.md) | [Built-ins 10](../user manual/language/built_ins.md) | [Conditional structures 11](../user manual/language/conditional_structures.md) | [Declaration statements 12](../user manual/language/declaration_statements.md) | [Enums 13](../user manual/language/enums.md) | [Loops 14](../user manual/language/loops.md) | [Operators 15](../user manual/language/operators.md) | [Type system 16](../user manual/language/type_system.md) | [User-defined functions 17](../user manual/language/user_defined_functions.md) | [To Pine Script® version 5 18](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 19](../user manual/migration_guides/to_pine_version_6.md) | [First indicator 20](../user manual/primer/first_indicator.md) | [Release notes 21](../user manual/release_notes/release_notes.md) | [Lines and boxes 22](../user manual/visuals/lines_and_boxes.md) | [Plots 23](../user manual/visuals/plots.md) | [Text and shapes 24](../user manual/visuals/text_and_shapes.md) | [Debugging 25](../user manual/writing_scripts/debugging.md)  

References: [ta.sma()](#ta.sma), [ta.rma()](#ta.rma), [ta.wma()](#ta.wma), [ta.vwma()](#ta.vwma), [ta.swma()](#ta.swma), [ta.alma()](#ta.alma)  



---

## ta.falling()

Test if the `source` series is now falling for `length` bars long.

Syntax

```
ta.falling(source, length) → series bool
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

true if current `source` value is less than any previous `source` value for `length` bars back, false otherwise.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Techniques 3](../user manual/faq/techniques.md) | [Declaration statements 4](../user manual/language/declaration_statements.md) | [Maps 5](../user manual/language/maps.md) | [To Pine Script® version 5 6](../user manual/migration_guides/to_pine_version_5.md) | [Lines and boxes 7](../user manual/visuals/lines_and_boxes.md) | [Plots 8](../user manual/visuals/plots.md) | [Text and shapes 9](../user manual/visuals/text_and_shapes.md)  

References: [ta.rising()](#ta.rising)  



---

## ta.highest()

Highest value for a given number of bars back.

Syntax

```
ta.highest(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

Highest value in the series.

Remarks

Two args version: `source` is a series and `length` is the number of bars back.

One arg version: `length` is the number of bars back. Algorithm uses high as a `source` series.

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Alerts 4](../user manual/faq/alerts.md) | [Functions 5](../user manual/faq/functions.md) | [Strategies 6](../user manual/faq/strategies.md) | [Techniques 7](../user manual/faq/techniques.md) | [Times, dates, and sessions 8](../user manual/faq/times_dates_and_sessions.md) | [Visuals 9](../user manual/faq/visuals.md) | [Built-ins 10](../user manual/language/built_ins.md) | [Execution model 11](../user manual/language/execution_model.md) | [Operators 12](../user manual/language/operators.md) | [Type system 13](../user manual/language/type_system.md) | [Variable declarations 14](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 15](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 16](../user manual/release_notes/release_notes.md) | [Colors 17](../user manual/visuals/colors.md) | [Text and shapes 18](../user manual/visuals/text_and_shapes.md) | [Profiling and optimization 19](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.lowest()](#ta.lowest), [ta.lowestbars()](#ta.lowestbars), [ta.highestbars()](#ta.highestbars), [ta.valuewhen()](#ta.valuewhen), [ta.barssince()](#ta.barssince)  



---

## ta.highestbars()

Highest value offset for a given number of bars back.

Syntax

```
ta.highestbars(source, length) → series int
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

Offset to the highest bar.

Remarks

Two args version: `source` is a series and `length` is the number of bars back.

One arg version: `length` is the number of bars back. Algorithm uses high as a `source` series.

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Times, dates, and sessions 2](../user manual/faq/times_dates_and_sessions.md) | [Arrays 3](../user manual/language/arrays.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Text and shapes 5](../user manual/visuals/text_and_shapes.md)  

References: [ta.lowest()](#ta.lowest), [ta.highest()](#ta.highest), [ta.lowestbars()](#ta.lowestbars), [ta.barssince()](#ta.barssince), [ta.valuewhen()](#ta.valuewhen)  



---

## ta.hma()

The hma function returns the Hull Moving Average.

Syntax

```
ta.hma(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (simple int) Number of bars.

Example

```
//@version=6
indicator("Hull Moving Average")
src = input(defval=close, title="Source")
length = input(defval=9, title="Length")
hmaBuildIn = ta.hma(src, length)
plot(hmaBuildIn, title="Hull MA", color=#674EA7)
```

Returns

Hull moving average of 'source' for 'length' bars back.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md) | [User-defined functions 3](../user manual/language/user_defined_functions.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.ema()](#ta.ema), [ta.rma()](#ta.rma), [ta.wma()](#ta.wma), [ta.vwma()](#ta.vwma), [ta.sma()](#ta.sma)  



---

## ta.iii

Intraday Intensity Index.

Type

series float

Example

```
//@version=6
indicator("Intraday Intensity Index")
plot(ta.iii, color=color.yellow)

// the same on pine
f_iii() =>
    ((2 * close - high - low) / (high - low)) * volume

plot(f_iii())
```

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## ta.kc()

Keltner Channels. Keltner channel is a technical analysis indicator showing a central moving average line plus channel lines at a distance above and below.

Syntax

```
ta.kc(series, length, mult, useTrueRange) → [series float, series float, series float]
```

Arguments

series (series int/float) Series of values to process.

length (simple int) Number of bars (length).

mult (simple int/float) Standard deviation factor.

useTrueRange (simple bool) An optional parameter. Specifies if True Range is used; default is true. If the value is false, the range will be calculated with the expression (high - low).

Example

```
//@version=6
indicator("ta.kc")

[middle, upper, lower] = ta.kc(close, 5, 4)
plot(middle, color=color.yellow)
plot(upper, color=color.yellow)
plot(lower, color=color.yellow)

// the same on pine
f_kc(src, length, mult, useTrueRange) =>
    float basis = ta.ema(src, length)
    float span = (useTrueRange) ? ta.tr : (high - low)
    float rangeEma = ta.ema(span, length)
    [basis, basis + rangeEma * mult, basis - rangeEma * mult]

[pineMiddle, pineUpper, pineLower] = f_kc(close, 5, 4, true)

plot(pineMiddle)
plot(pineUpper)
plot(pineLower)
```

Returns

Keltner Channels.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.ema()](#ta.ema), [ta.atr()](#ta.atr), [ta.bb()](#ta.bb)  



---

## ta.kcw()

Keltner Channels Width. The Keltner Channels Width is the difference between the upper and the lower Keltner Channels divided by the middle channel.

Syntax

```
ta.kcw(series, length, mult, useTrueRange) → series float
```

Arguments

series (series int/float) Series of values to process.

length (simple int) Number of bars (length).

mult (simple int/float) Standard deviation factor.

useTrueRange (simple bool) An optional parameter. Specifies if True Range is used; default is true. If the value is false, the range will be calculated with the expression (high - low).

Example

```
//@version=6
indicator("ta.kcw")

plot(ta.kcw(close, 5, 4), color=color.yellow)

// the same on pine
f_kcw(src, length, mult, useTrueRange) =>
    float basis = ta.ema(src, length)
    float span = (useTrueRange) ? ta.tr : (high - low)
    float rangeEma = ta.ema(span, length)

    ((basis + rangeEma * mult) - (basis - rangeEma * mult)) / basis

plot(f_kcw(close, 5, 4, true))
```

Returns

Keltner Channels Width.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.kc()](#ta.kc), [ta.ema()](#ta.ema), [ta.atr()](#ta.atr), [ta.bb()](#ta.bb)  



---

## ta.linreg()

Linear regression curve. A line that best fits the prices specified over a user-defined time period. It is calculated using the least squares method. The result of this function is calculated using the formula: linreg = intercept + slope \* (length - 1 - offset), where intercept and slope are the values calculated with the least squares method on `source` series.

Syntax

```
ta.linreg(source, length, offset) → series float
```

Arguments

source (series int/float) Source series.

length (series int) Number of bars (length).

offset (simple int) Offset.

Returns

Linear regression curve.

Remarks

`na` values in the `source` series are included in calculations and will produce an `na` result.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md)  



---

## ta.lowest()

Lowest value for a given number of bars back.

Syntax

```
ta.lowest(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

Lowest value in the series.

Remarks

Two args version: `source` is a series and `length` is the number of bars back.

One arg version: `length` is the number of bars back. Algorithm uses low as a `source` series.

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Alerts 4](../user manual/faq/alerts.md) | [Functions 5](../user manual/faq/functions.md) | [Strategies 6](../user manual/faq/strategies.md) | [Techniques 7](../user manual/faq/techniques.md) | [Times, dates, and sessions 8](../user manual/faq/times_dates_and_sessions.md) | [Visuals 9](../user manual/faq/visuals.md) | [Arrays 10](../user manual/language/arrays.md) | [Type system 11](../user manual/language/type_system.md) | [To Pine Script® version 5 12](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Colors 14](../user manual/visuals/colors.md) | [Text and shapes 15](../user manual/visuals/text_and_shapes.md) | [Profiling and optimization 16](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.highest()](#ta.highest), [ta.lowestbars()](#ta.lowestbars), [ta.highestbars()](#ta.highestbars), [ta.valuewhen()](#ta.valuewhen), [ta.barssince()](#ta.barssince)  



---

## ta.lowestbars()

Lowest value offset for a given number of bars back.

Syntax

```
ta.lowestbars(source, length) → series int
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars back.

Returns

Offset to the lowest bar.

Remarks

Two args version: `source` is a series and `length` is the number of bars back.

One arg version: `length` is the number of bars back. Algorithm uses low as a `source` series.

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Times, dates, and sessions 2](../user manual/faq/times_dates_and_sessions.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.lowest()](#ta.lowest), [ta.highest()](#ta.highest), [ta.highestbars()](#ta.highestbars), [ta.barssince()](#ta.barssince), [ta.valuewhen()](#ta.valuewhen)  



---

## ta.macd()

MACD (moving average convergence/divergence). It is supposed to reveal changes in the strength, direction, momentum, and duration of a trend in a stock's price.

Syntax

```
ta.macd(source, fastlen, slowlen, siglen) → [series float, series float, series float]
```

Arguments

source (series int/float) Series of values to process.

fastlen (simple int) Fast Length parameter.

slowlen (simple int) Slow Length parameter.

siglen (simple int) Signal Length parameter.

Example

```
//@version=6
indicator("MACD")
[macdLine, signalLine, histLine] = ta.macd(close, 12, 26, 9)
plot(macdLine, color=color.blue)
plot(signalLine, color=color.orange)
plot(histLine, color=color.red, style=plot.style_histogram)
```

If you need only one value, use placeholders '_' like this:

Example

```
//@version=6
indicator("MACD")
[_, signalLine, _] = ta.macd(close, 12, 26, 9)
plot(signalLine, color=color.orange)
```

Returns

[Tuple](https://www.tradingview.com/pine-script-docs/language/type-system/#tuples) of three MACD series: MACD line, signal line and histogram line.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/faq/alerts.md) | [Techniques 3](../user manual/faq/techniques.md) | [Built-ins 4](../user manual/language/built_ins.md) | [Variable declarations 5](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 6](../user manual/migration_guides/to_pine_version_5.md) | [First indicator 7](../user manual/primer/first_indicator.md)  

References: [ta.sma()](#ta.sma), [ta.ema()](#ta.ema)  



---

## ta.max()

Returns the all-time high value of `source` from the beginning of the chart up to the current bar.

Syntax

```
ta.max(source) → series float
```

Arguments

source (series int/float) Source used for the calculation.

Remarks

[na](https://www.tradingview.com/pine-script-reference/v6/#var_na)

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Type system 4](../user manual/language/type_system.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  



---

## ta.median()

2 overloads

Returns the median of the series.

Syntax & Overloads

[```\\
ta.median(source, length) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.median-0) [```\\
ta.median(source, length) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.median-1)

Arguments

source (series int) Series of values to process.

length (series int) Number of bars (length).

Returns

The median of the series.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [User-defined functions 3](../user manual/language/user_defined_functions.md) | [Variable declarations 4](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 5](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 6](../user manual/writing_scripts/debugging.md)  



---

## ta.mfi()

Money Flow Index. The Money Flow Index (MFI) is a technical oscillator that uses price and volume for identifying overbought or oversold conditions in an asset.

Syntax

```
ta.mfi(series, length) → series float
```

Arguments

series (series int/float) Series of values to process.

length (series int) Number of bars (length).

Example

```
//@version=6
indicator("Money Flow Index")

plot(ta.mfi(hlc3, 14), color=color.yellow)

// the same on pine
pine_mfi(src, length) =>
    float upper = math.sum(volume * (ta.change(src) <= 0.0 ? 0.0 : src), length)
    float lower = math.sum(volume * (ta.change(src) >= 0.0 ? 0.0 : src), length)
    mfi = 100.0 - (100.0 / (1.0 + upper / lower))
    mfi

plot(pine_mfi(hlc3, 14))
```

Returns

Money Flow Index.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Enums 2](../user manual/language/enums.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.rsi()](#ta.rsi), [math.sum()](math.md#math.sum)  



---

## ta.min()

Returns the all-time low value of `source` from the beginning of the chart up to the current bar.

Syntax

```
ta.min(source) → series float
```

Arguments

source (series int/float) Source used for the calculation.

Remarks

[na](https://www.tradingview.com/pine-script-reference/v6/#var_na)

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  



---

## ta.mode()

2 overloads

Returns the [mode](https://en.wikipedia.org/wiki/Mode_(statistics)) of the series. If there are several values with the same frequency, it returns the smallest value.

Syntax & Overloads

[```\\
ta.mode(source, length) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.mode-0) [```\\
ta.mode(source, length) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.mode-1)

Arguments

source (series int) Series of values to process.

length (series int) Number of bars (length).

Returns

The most frequently occurring value from the `source`. If none exists, returns the smallest value instead.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [To Pine Script® version 5 2](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  



---

## ta.mom()

Momentum of `source` price and `source` price `length` bars ago. This is simply a difference: source - source\[length\].

Syntax

```
ta.mom(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Offset from the current bar to the previous bar.

Returns

Momentum of `source` price and `source` price `length` bars ago.

Remarks

`na` values in the `source` series are included in calculations and will produce an `na` result.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Loops 2](../user manual/language/loops.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.change()](#ta.change)  



---

## ta.nvi

Negative Volume Index.

Type

series float

Example

```
//@version=6
indicator("Negative Volume Index")

plot(ta.nvi, color=color.yellow)

// the same on pine
f_nvi() =>
    float ta_nvi = 1.0
    float prevNvi = (nz(ta_nvi[1], 0.0) == 0.0) ? 1.0 : ta_nvi[1]
    if nz(close, 0.0) == 0.0 or nz(close[1], 0.0) == 0.0
        ta_nvi := prevNvi
    else
        ta_nvi := (volume < nz(volume[1], 0.0)) ? prevNvi + ((close - close[1]) / close[1]) * prevNvi : prevNvi
    result = ta_nvi

plot(f_nvi())
```

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## ta.obv

On Balance Volume.

Type

series float

Example

```
//@version=6
indicator("On Balance Volume")
plot(ta.obv, color=color.yellow)

// the same on pine
f_obv() =>
    ta.cum(math.sign(ta.change(close)) * volume)

plot(f_obv())
```

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## ta.percentile_linear_interpolation()

Calculates percentile using method of linear interpolation between the two nearest ranks.

Syntax

```
ta.percentile_linear_interpolation(source, length, percentage) → series float
```

Arguments

source (series int/float) Series of values to process (source).

length (series int) Number of bars back (length).

percentage (simple int/float) Percentage, a number from range 0..100.

Returns

P-th percentile of `source` series for `length` bars back.

Remarks

Note that a percentile calculated using this method will NOT always be a member of the input data set.

`na` values in the `source` series are included in calculations and will produce an `na` result.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [To Pine Script® version 5 2](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 3](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 4](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.percentile_nearest_rank()](#ta.percentile_nearest_rank)  



---

## ta.percentile_nearest_rank()

Calculates percentile using method of Nearest Rank.

Syntax

```
ta.percentile_nearest_rank(source, length, percentage) → series float
```

Arguments

source (series int/float) Series of values to process (source).

length (series int) Number of bars back (length).

percentage (simple int/float) Percentage, a number from range 0..100.

Returns

P-th percentile of `source` series for `length` bars back.

Remarks

Using the Nearest Rank method on lengths less than 100 bars back can result in the same number being used for more than one percentile.

A percentile calculated using the Nearest Rank method will always be a member of the input data set.

The 100th percentile is defined to be the largest value in the input data set.

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md) | [Profiling and optimization 4](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.percentile_linear_interpolation()](#ta.percentile_linear_interpolation)  



---

## ta.percentrank()

Percent rank is the percents of how many previous values was less than or equal to the current value of given series.

Syntax

```
ta.percentrank(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

Percent rank of `source` for `length` bars back.

Remarks

`na` values in the `source` series are included in calculations and will produce an `na` result.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Enums 4](../user manual/language/enums.md) | [To Pine Script® version 5 5](../user manual/migration_guides/to_pine_version_5.md) | [Backgrounds 6](../user manual/visuals/backgrounds.md) | [Colors 7](../user manual/visuals/colors.md) | [Debugging 8](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 9](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## ta.pivot_point_levels()

Calculates the pivot point levels using the specified `type` and `anchor`.

Syntax

```
ta.pivot_point_levels(type, anchor, developing) → array<float>
```

Arguments

type (series string) The type of pivot point levels. Possible values: "Traditional", "Fibonacci", "Woodie", "Classic", "DM", "Camarilla".

anchor (series bool) The condition that triggers the reset of the pivot point calculations. When [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), calculations reset; when [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), results calculated at the last reset persist.

developing (series bool) If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), the values are those calculated the last time the anchor condition was [true](https://www.tradingview.com/pine-script-reference/v6/#const_true). They remain constant until the anchor condition becomes [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) again. If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the pivots are developing, i.e., they constantly recalculate on the data developing between the point of the last anchor (or bar zero if the anchor condition was never [true](https://www.tradingview.com/pine-script-reference/v6/#const_true)) and the current bar. Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false).

Example

```
//@version=6
indicator("Weekly Pivots", max_lines_count=500, overlay=true)
timeframe = "1W"
typeInput = input.string("Traditional", "Type", options=["Traditional", "Fibonacci", "Woodie", "Classic", "DM", "Camarilla"])
weekChange = timeframe.change(timeframe)
pivotPointsArray = ta.pivot_point_levels(typeInput, weekChange)
if weekChange
    for pivotLevel in pivotPointsArray
        line.new(time, pivotLevel, time + timeframe.in_seconds(timeframe) * 1000, pivotLevel, xloc=xloc.bar_time)
```

Returns

An `array<float>` with numerical values representing 11 pivot point levels: \[P, R1, S1, R2, S2, R3, S3, R4, S4, R5, S5\]. Levels absent from the specified `type` return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values (e.g., "DM" only calculates P, R1, and S1).

Remarks

The `developing` parameter cannot be `true` when `type` is set to "Woodie", because the Woodie calculation for a period depends on that period's open, which means that the pivot value is either available or unavailable, but never developing. If used together, the indicator will return a runtime error.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  



---

## ta.pivothigh()

2 overloads

This function returns price of the pivot high point. It returns 'NaN', if there was no pivot high point.

Syntax & Overloads

[```\\
ta.pivothigh(leftbars, rightbars) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivothigh-0) [```\\
ta.pivothigh(source, leftbars, rightbars) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivothigh-1)

Arguments

leftbars (series int/float) Left strength.

rightbars (series int/float) Right strength.

Example

```
//@version=6
indicator("PivotHigh", overlay=true)
leftBars = input(2)
rightBars=input(2)
ph = ta.pivothigh(leftBars, rightBars)
plot(ph, style=plot.style_cross, linewidth=3, color= color.red, offset=-rightBars)
```

Returns

Price of the point or 'NaN'.

Remarks

If parameters 'leftbars' or 'rightbars' are series you should use [max_bars_back()](built_in_functions.md#max_bars_back) function for the 'source' variable.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Repainting 3](../user manual/concepts/repainting.md) | [The condition of the “X” statement must evaluate to a “bool” value 4](../user manual/errors_and_warnings/CE10101.md) | [Data structures 5](../user manual/faq/data_structures.md) | [Techniques 6](../user manual/faq/techniques.md) | [Visuals 7](../user manual/faq/visuals.md) | [Arrays 8](../user manual/language/arrays.md) | [Loops 9](../user manual/language/loops.md) | [Objects 10](../user manual/language/objects.md) | [Operators 11](../user manual/language/operators.md) | [To Pine Script® version 5 12](../user manual/migration_guides/to_pine_version_5.md) | [Colors 13](../user manual/visuals/colors.md) | [Fills 14](../user manual/visuals/fills.md) | [Overview 15](../user manual/visuals/overview.md) | [Plots 16](../user manual/visuals/plots.md)  



---

## ta.pivotlow()

2 overloads

This function returns price of the pivot low point. It returns 'NaN', if there was no pivot low point.

Syntax & Overloads

[```\\
ta.pivotlow(leftbars, rightbars) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivotlow-0) [```\\
ta.pivotlow(source, leftbars, rightbars) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.pivotlow-1)

Arguments

leftbars (series int/float) Left strength.

rightbars (series int/float) Right strength.

Example

```
//@version=6
indicator("PivotLow", overlay=true)
leftBars = input(2)
rightBars=input(2)
pl = ta.pivotlow(close, leftBars, rightBars)
plot(pl, style=plot.style_cross, linewidth=3, color= color.blue, offset=-rightBars)
```

Returns

Price of the point or 'NaN'.

Remarks

If parameters 'leftbars' or 'rightbars' are series you should use [max_bars_back()](built_in_functions.md#max_bars_back) function for the 'source' variable.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Techniques 4](../user manual/faq/techniques.md) | [Visuals 5](../user manual/faq/visuals.md) | [To Pine Script® version 5 6](../user manual/migration_guides/to_pine_version_5.md) | [Colors 7](../user manual/visuals/colors.md) | [Fills 8](../user manual/visuals/fills.md) | [Overview 9](../user manual/visuals/overview.md)  



---

## ta.pvi

Positive Volume Index.

Type

series float

Example

```
//@version=6
indicator("Positive Volume Index")

plot(ta.pvi, color=color.yellow)

// the same on pine
f_pvi() =>
    float ta_pvi = 1.0
    float prevPvi = (nz(ta_pvi[1], 0.0) == 0.0) ? 1.0 : ta_pvi[1]
    if nz(close, 0.0) == 0.0 or nz(close[1], 0.0) == 0.0
        ta_pvi := prevPvi
    else
        ta_pvi := (volume > nz(volume[1], 0.0)) ? prevPvi + ((close - close[1]) / close[1]) * prevPvi : prevPvi
    result = ta_pvi

plot(f_pvi())
```

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Type system 2](../user manual/language/type_system.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  



---

## ta.pvt

Price-Volume Trend.

Type

series float

Example

```
//@version=6
indicator("Price-Volume Trend")
plot(ta.pvt, color=color.yellow)

// the same on pine
f_pvt() =>
    ta.cum((ta.change(close) / close[1]) * volume)

plot(f_pvt())
```

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## ta.range()

2 overloads

Returns the difference between the min and max values in a series.

Syntax & Overloads

[```\\
ta.range(source, length) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.range-0) [```\\
ta.range(source, length) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.range-1)

Arguments

source (series int) Series of values to process.

length (series int) Number of bars (length).

Returns

The difference between the min and max values in the series.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  



---

## ta.rci()

Calculates the Rank Correlation Index (RCI), which measures the directional consistency of price movements. It evaluates the monotonic relationship between a `source` series and the bar index over `length` bars using Spearman's rank correlation coefficient. The resulting value is scaled to a range of -100 to 100, where 100 indicates the `source` consistently increased over the period, and -100 indicates it consistently decreased. Values between -100 and 100 reflect varying degrees of upward or downward consistency.

Syntax

```
ta.rci(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (simple int) Number of bars (length).

Returns

The Rank Correlation Index, a value between -100 to 100.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  



---

## ta.rising()

Test if the `source` series is now rising for `length` bars long.

Syntax

```
ta.rising(source, length) → series bool
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

true if current `source` is greater than any previous `source` for `length` bars back, false otherwise.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Techniques 3](../user manual/faq/techniques.md) | [Arrays 4](../user manual/language/arrays.md) | [Declaration statements 5](../user manual/language/declaration_statements.md) | [Maps 6](../user manual/language/maps.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [Colors 8](../user manual/visuals/colors.md) | [Lines and boxes 9](../user manual/visuals/lines_and_boxes.md) | [Plots 10](../user manual/visuals/plots.md) | [Text and shapes 11](../user manual/visuals/text_and_shapes.md) | [Debugging 12](../user manual/writing_scripts/debugging.md) | [Style guide 13](../user manual/writing_scripts/style_guide.md)  

References: [ta.falling()](#ta.falling)  



---

## ta.rma()

Moving average used in RSI. It is the exponentially weighted moving average with alpha = 1 / length.

Syntax

```
ta.rma(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (simple int) Number of bars (length).

Example

```
//@version=6
indicator("ta.rma")
plot(ta.rma(close, 15))

//the same on pine
pine_rma(src, length) =>
    alpha = 1/length
    sum = 0.0
    sum := na(sum[1]) ? ta.sma(src, length) : alpha * src + (1 - alpha) * nz(sum[1])
plot(pine_rma(close, 15))
```

Returns

Exponential moving average of `source` with alpha = 1 / `length`.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [Conditional structures 3](../user manual/language/conditional_structures.md) | [Variable declarations 4](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 5](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 6](../user manual/writing_scripts/debugging.md)  

References: [ta.sma()](#ta.sma), [ta.ema()](#ta.ema), [ta.wma()](#ta.wma), [ta.vwma()](#ta.vwma), [ta.swma()](#ta.swma), [ta.alma()](#ta.alma), [ta.rsi()](#ta.rsi)  



---

## ta.roc()

Calculates the percentage of change (rate of change) between the current value of `source` and its value `length` bars ago.

It is calculated by the formula: 100 \* change(src, length) / src\[length\].

Syntax

```
ta.roc(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Returns

The rate of change of `source` for `length` bars back.

Remarks

`na` values in the `source` series are included in calculations and will produce an `na` result.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## ta.rsi()

Relative strength index. It is calculated using the `ta.rma()` of upward and downward changes of `source` over the last `length` bars.

Syntax

```
ta.rsi(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (simple int) Number of bars (length).

Example

```
//@version=6
indicator("ta.rsi")
plot(ta.rsi(close, 7))

// same on pine, but less efficient
pine_rsi(x, y) =>
    u = math.max(x - x[1], 0) // upward ta.change
    d = math.max(x[1] - x, 0) // downward ta.change
    rs = ta.rma(u, y) / ta.rma(d, y)
    res = 100 - 100 / (1 + rs)
    res

plot(pine_rsi(close, 7))
```

Returns

Relative strength index.

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Alerts 5](../user manual/faq/alerts.md) | [Data structures 6](../user manual/faq/data_structures.md) | [Other data and timeframes 7](../user manual/faq/other_data_and_timeframes.md) | [Strategies 8](../user manual/faq/strategies.md) | [Strings and formatting 9](../user manual/faq/strings_and_formatting.md) | [Techniques 10](../user manual/faq/techniques.md) | [Built-ins 11](../user manual/language/built_ins.md) | [Declaration statements 12](../user manual/language/declaration_statements.md) | [Enums 13](../user manual/language/enums.md) | [Execution model 14](../user manual/language/execution_model.md) | [Loops 15](../user manual/language/loops.md) | [Maps 16](../user manual/language/maps.md) | [Type system 17](../user manual/language/type_system.md) | [To Pine Script® version 5 18](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 19](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 20](../user manual/release_notes/release_notes.md) | [Lines and boxes 21](../user manual/visuals/lines_and_boxes.md) | [Plots 22](../user manual/visuals/plots.md) | [Tables 23](../user manual/visuals/tables.md) | [Text and shapes 24](../user manual/visuals/text_and_shapes.md) | [Debugging 25](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 26](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.rma()](#ta.rma)  



---

## ta.sar()

Parabolic SAR (parabolic stop and reverse) is a method devised by J. Welles Wilder, Jr., to find potential reversals in the market price direction of traded goods.

Syntax

```
ta.sar(start, inc, max) → series float
```

Arguments

start (simple int/float) Start.

inc (simple int/float) Increment.

max (simple int/float) Maximum.

Example

```
//@version=6
indicator("ta.sar")
plot(ta.sar(0.02, 0.02, 0.2), style=plot.style_cross, linewidth=3)

// The same on Pine Script®
pine_sar(start, inc, max) =>
    var float result = na
    var float maxMin = na
    var float acceleration = na
    var bool isBelow = false
    bool isFirstTrendBar = false

    if bar_index == 1
        if close > close[1]
            isBelow := true
            maxMin := high
            result := low[1]
        else
            isBelow := false
            maxMin := low
            result := high[1]
        isFirstTrendBar := true
        acceleration := start

    result := result + acceleration * (maxMin - result)

    if isBelow
        if result > low
            isFirstTrendBar := true
            isBelow := false
            result := math.max(high, maxMin)
            maxMin := low
            acceleration := start
    else
        if result < high
            isFirstTrendBar := true
            isBelow := true
            result := math.min(low, maxMin)
            maxMin := high
            acceleration := start

    if not isFirstTrendBar
        if isBelow
            if high > maxMin
                maxMin := high
                acceleration := math.min(acceleration + inc, max)
        else
            if low < maxMin
                maxMin := low
                acceleration := math.min(acceleration + inc, max)

    if isBelow
        result := math.min(result, low[1])
        if bar_index > 1
            result := math.min(result, low[2])

    else
        result := math.max(result, high[1])
        if bar_index > 1
            result := math.max(result, high[2])

    result

plot(pine_sar(0.02, 0.02, 0.2), style=plot.style_cross, linewidth=3)
```

Returns

Parabolic SAR.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## ta.sma()

The sma function returns the moving average, that is the sum of last y values of x, divided by y.

Syntax

```
ta.sma(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Example

```
//@version=6
indicator("ta.sma")
plot(ta.sma(close, 15))

// same on pine, but much less efficient
pine_sma(x, y) =>
    sum = 0.0
    for i = 0 to y - 1
        sum := sum + x[i] / y
    sum
plot(pine_sma(close, 15))
```

Returns

Simple moving average of `source` for `length` bars back.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 5](../user manual/concepts/strategies.md) | [Strings 6](../user manual/concepts/strings.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 7](../user manual/errors_and_warnings/CW10003.md) | [Alerts 8](../user manual/faq/alerts.md) | [Data structures 9](../user manual/faq/data_structures.md) | [Functions 10](../user manual/faq/functions.md) | [Other data and timeframes 11](../user manual/faq/other_data_and_timeframes.md) | [Strategies 12](../user manual/faq/strategies.md) | [Techniques 13](../user manual/faq/techniques.md) | [Built-ins 14](../user manual/language/built_ins.md) | [Conditional structures 15](../user manual/language/conditional_structures.md) | [Declaration statements 16](../user manual/language/declaration_statements.md) | [Execution model 17](../user manual/language/execution_model.md) | [Loops 18](../user manual/language/loops.md) | [Maps 19](../user manual/language/maps.md) | [Operators 20](../user manual/language/operators.md) | [Script structure 21](../user manual/language/script_structure.md) | [Type system 22](../user manual/language/type_system.md) | [User-defined functions 23](../user manual/language/user_defined_functions.md) | [Variable declarations 24](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 25](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 26](../user manual/migration_guides/to_pine_version_6.md) | [Bar plotting 27](../user manual/visuals/bar_plotting.md) | [Colors 28](../user manual/visuals/colors.md) | [Fills 29](../user manual/visuals/fills.md) | [Lines and boxes 30](../user manual/visuals/lines_and_boxes.md) | [Overview 31](../user manual/visuals/overview.md) | [Tables 32](../user manual/visuals/tables.md) | [Debugging 33](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 34](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.ema()](#ta.ema), [ta.rma()](#ta.rma), [ta.wma()](#ta.wma), [ta.vwma()](#ta.vwma), [ta.swma()](#ta.swma), [ta.alma()](#ta.alma)  



---

## ta.stdev()

Syntax

```
ta.stdev(source, length, biased) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

biased (series bool) Determines which estimate should be used. Optional. The default is true.

Example

```
//@version=6
indicator("ta.stdev")
plot(ta.stdev(close, 5))

//the same on pine
isZero(val, eps) => math.abs(val) <= eps

SUM(fst, snd) =>
    EPS = 1e-10
    res = fst + snd
    if isZero(res, EPS)
        res := 0
    else
        if not isZero(res, 1e-4)
            res := res
        else
            15

pine_stdev(src, length) =>
    avg = ta.sma(src, length)
    sumOfSquareDeviations = 0.0
    for i = 0 to length - 1
        sum = SUM(src[i], -avg)
        sumOfSquareDeviations := sumOfSquareDeviations + sum * sum

    stdev = math.sqrt(sumOfSquareDeviations / length)
plot(pine_stdev(close, 5))
```

Returns

Standard deviation.

Remarks

If `biased` is true, function will calculate using a biased estimate of the entire population, if false - unbiased estimate of a sample.

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Loops 3](../user manual/language/loops.md) | [User-defined functions 4](../user manual/language/user_defined_functions.md) | [To Pine Script® version 5 5](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 6](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 7](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.dev()](#ta.dev), [ta.variance()](#ta.variance)  



---

## ta.stoch()

Stochastic. It is calculated by a formula: 100 \* (close - lowest(low, length)) / (highest(high, length) - lowest(low, length)).

Syntax

```
ta.stoch(source, high, low, length) → series float
```

Arguments

source (series int/float) Source series.

high (series int/float) Series of high.

low (series int/float) Series of low.

length (series int) Length (number of bars back).

Returns

Stochastic.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Execution model 2](../user manual/language/execution_model.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.cog()](#ta.cog)  



---

## ta.supertrend()

The Supertrend Indicator. The Supertrend is a trend following indicator.

Syntax

```
ta.supertrend(factor, atrPeriod) → [series float, series float]
```

Arguments

factor (series int/float) The multiplier by which the ATR will get multiplied.

atrPeriod (simple int) Length of ATR.

Example

```
//@version=6
indicator("Pine Script® Supertrend")

[supertrend, direction] = ta.supertrend(3, 10)
plot(direction < 0 ? supertrend : na, "Up direction", color = color.green, style=plot.style_linebr)
plot(direction > 0 ? supertrend : na, "Down direction", color = color.red, style=plot.style_linebr)

// The same on Pine Script®
pine_supertrend(factor, atrPeriod) =>
    src = hl2
    atr = ta.atr(atrPeriod)
    upperBand = src + factor * atr
    lowerBand = src - factor * atr
    prevLowerBand = nz(lowerBand[1])
    prevUpperBand = nz(upperBand[1])

    lowerBand := lowerBand > prevLowerBand or close[1] < prevLowerBand ? lowerBand : prevLowerBand
    upperBand := upperBand < prevUpperBand or close[1] > prevUpperBand ? upperBand : prevUpperBand
    int _direction = na
    float superTrend = na
    prevSuperTrend = superTrend[1]
    if na(atr[1])
        _direction := 1
    else if prevSuperTrend == prevUpperBand
        _direction := close > upperBand ? -1 : 1
    else
        _direction := close < lowerBand ? 1 : -1
    superTrend := _direction == -1 ? lowerBand : upperBand
    [superTrend, _direction]

[Pine_Supertrend, pineDirection] = pine_supertrend(3, 10)
plot(pineDirection < 0 ? Pine_Supertrend : na, "Up direction", color = color.green, style=plot.style_linebr)
plot(pineDirection > 0 ? Pine_Supertrend : na, "Down direction", color = color.red, style=plot.style_linebr)
```

Returns

[Tuple](https://www.tradingview.com/pine-script-docs/language/type-system/#tuples) of two supertrend series: supertrend line and direction of trend. Possible values are 1 (down direction) and -1 (up direction).

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Built-ins 2](../user manual/language/built_ins.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.macd()](#ta.macd)  



---

## ta.swma()

Symmetrically weighted moving average with fixed length: 4. Weights: \[1/6, 2/6, 2/6, 1/6\].

Syntax

```
ta.swma(source) → series float
```

Arguments

source (series int/float) Source series.

Example

```
//@version=6
indicator("ta.swma")
plot(ta.swma(close))

// same on pine, but less efficient
pine_swma(x) =>
    x[3] * 1 / 6 + x[2] * 2 / 6 + x[1] * 2 / 6 + x[0] * 1 / 6
plot(pine_swma(close))
```

Returns

Symmetrically weighted moving average.

Remarks

`na` values in the `source` series are included in calculations and will produce an `na` result.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.sma()](#ta.sma), [ta.ema()](#ta.ema), [ta.rma()](#ta.rma), [ta.wma()](#ta.wma), [ta.vwma()](#ta.vwma), [ta.alma()](#ta.alma)  



---

## ta.tr()

Calculates the current bar's true range. Unlike a bar's actual range (`high - low`), true range accounts for potential gaps by taking the maximum of the current bar's actual range and the absolute distances from the previous bar's [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) to the current bar's [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and [low](https://www.tradingview.com/pine-script-reference/v6/#var_low). The formula is: `math.max(high - low, math.abs(high - close[1]), math.abs(low - close[1]))`.

Syntax

```
ta.tr(handle_na) → series float
```

Arguments

handle_na (simple bool) Defines how the function calculates the result when the previous bar's [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na). If [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), the function returns the bar's `high - low` value. If [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), it returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Returns

True range. It is math.max(high - low, math.abs(high - close\[1\]), math.abs(low - close\[1\])).

Remarks

ta.tr(false) is exactly the same as [ta.tr](https://www.tradingview.com/pine-script-reference/v6/#var_ta.tr).

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 3](../user manual/concepts/strings.md) | [Strings 4](../user manual/concepts/strings.md) | [Built-ins 5](../user manual/language/built_ins.md) | [Built-ins 6](../user manual/language/built_ins.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 8](../user manual/migration_guides/to_pine_version_5.md) | [Text and shapes 9](../user manual/visuals/text_and_shapes.md) | [Text and shapes 10](../user manual/visuals/text_and_shapes.md)  

References: [ta.tr](https://www.tradingview.com/pine-script-reference/v6/#var_ta.tr), [ta.atr()](#ta.atr)  



---

## ta.tr

True range, equivalent to `ta.tr(handle_na = false)`. It is calculated as `math.max(high - low, math.abs(high - close[1]), math.abs(low - close[1]))`.

Type

series float

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 3](../user manual/concepts/strings.md) | [Strings 4](../user manual/concepts/strings.md) | [Built-ins 5](../user manual/language/built_ins.md) | [Built-ins 6](../user manual/language/built_ins.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 8](../user manual/migration_guides/to_pine_version_5.md) | [Text and shapes 9](../user manual/visuals/text_and_shapes.md) | [Text and shapes 10](../user manual/visuals/text_and_shapes.md)  

References: [ta.tr()](#ta.tr), [ta.atr()](#ta.atr)  



---

## ta.tsi()

True strength index. It uses moving averages of the underlying momentum of a financial instrument.

Syntax

```
ta.tsi(source, short_length, long_length) → series float
```

Arguments

source (series int/float) Source series.

short_length (simple int) Short length.

long_length (simple int) Long length.

Returns

True strength index. A value in range \[-1, 1\].

Remarks

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Visuals 2](../user manual/faq/visuals.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md) | [Levels 4](../user manual/visuals/levels.md) | [Plots 5](../user manual/visuals/plots.md)  



---

## ta.valuewhen()

4 overloads

Returns the value of the `source` series on the bar where the `condition` was true on the nth most recent occurrence.

Syntax & Overloads

[```\\
ta.valuewhen(condition, source, occurrence) → series color\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.valuewhen-0) [```\\
ta.valuewhen(condition, source, occurrence) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.valuewhen-1) [```\\
ta.valuewhen(condition, source, occurrence) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.valuewhen-2) [```\\
ta.valuewhen(condition, source, occurrence) → series bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.valuewhen-3)

Arguments

condition (series bool) The condition to search for.

source (series color) The value to be returned from the bar where the condition is met.

occurrence (simple int) The occurrence of the condition. The numbering starts from 0 and goes back in time, so '0' is the most recent occurrence of `condition`, '1' is the second most recent and so forth. Must be an integer >= 0.

Example

```
//@version=6
indicator("ta.valuewhen")
slow = ta.sma(close, 7)
fast = ta.sma(close, 14)
// Get value of `close` on second most recent cross
plot(ta.valuewhen(ta.cross(slow, fast), close, 1))
```

Remarks

This function requires execution on every bar. It is not recommended to use it inside a [for](https://www.tradingview.com/pine-script-reference/v6/#kw_for) or [while](https://www.tradingview.com/pine-script-reference/v6/#kw_while) loop structure, where its behavior can be unexpected. Please note that using this function can cause [indicator repainting](../user manual/concepts/repainting.md).

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Repainting 2](../user manual/concepts/repainting.md) | [Time 3](built_in_variables.md#time) | [Techniques 4](../user manual/faq/techniques.md) | [Type system 5](../user manual/language/type_system.md) | [Variable declarations 6](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [Debugging 8](../user manual/writing_scripts/debugging.md)  

References: [ta.lowestbars()](#ta.lowestbars), [ta.highestbars()](#ta.highestbars), [ta.barssince()](#ta.barssince), [ta.highest()](#ta.highest), [ta.lowest()](#ta.lowest)  



---

## ta.variance()

Variance is the expectation of the squared deviation of a series from its mean ( [ta.sma()](#ta.sma)), and it informally measures how far a set of numbers are spread out from their mean.

Syntax

```
ta.variance(source, length, biased) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

biased (series bool) Determines which estimate should be used. Optional. The default is true.

Returns

Variance of `source` for `length` bars back.

Remarks

If `biased` is true, function will calculate using a biased estimate of the entire population, if false - unbiased estimate of a sample.

`na` values in the `source` series are ignored; the function calculates on the `length` quantity of non-`na` values.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.dev()](#ta.dev), [ta.stdev()](#ta.stdev)  



---

## ta.vwap()

2 overloads

Volume weighted average price.

Syntax & Overloads

[```\\
ta.vwap(source, anchor) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.vwap-0) [```\\
ta.vwap(source, anchor, stdev_mult) → [series float, series float, series float]\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ta.vwap-1)

Arguments

source (series int/float) Source used for the VWAP calculation.

anchor (series bool) The condition that triggers the reset of VWAP calculations. When [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), calculations reset; when [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), calculations proceed using the values accumulated since the previous reset. Optional. The default is equivalent to passing [timeframe.change()](timeframe.md#timeframe.change) with "1D" as its argument.

Example

```
//@version=6
indicator("Simple VWAP")
vwap = ta.vwap(open)
plot(vwap)
```

Example

```
//@version=6
indicator("Advanced VWAP")
vwapAnchorInput = input.string("Daily", "Anchor", options = ["Daily", "Weekly", "Monthly"])
stdevMultiplierInput = input.float(1.0, "Standard Deviation Multiplier")
anchorTimeframe = switch vwapAnchorInput
    "Daily"   => "1D"
    "Weekly"  => "1W"
    "Monthly" => "1M"
anchor = timeframe.change(anchorTimeframe)
[vwap, upper, lower] = ta.vwap(open, anchor, stdevMultiplierInput)
plot(vwap)
plot(upper, color = color.green)
plot(lower, color = color.green)
```

Returns

A VWAP series, or a tuple \[vwap, upper_band, lower_band\] if `stdev_mult` is specified.

Remarks

Calculations only begin the first time the anchor condition becomes [true](https://www.tradingview.com/pine-script-reference/v6/#const_true). Until then, the function returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 3](../user manual/concepts/strings.md) | [Strings 4](../user manual/concepts/strings.md) | [Type system 5](../user manual/language/type_system.md) | [Type system 6](../user manual/language/type_system.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 8](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 9](../user manual/release_notes/release_notes.md) | [Release notes 10](../user manual/release_notes/release_notes.md)  

References: [ta.vwap](https://www.tradingview.com/pine-script-reference/v6/#var_ta.vwap)  



---

## ta.vwap

Volume Weighted Average Price. It uses [hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3) as its source series.

Type

series float

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 3](../user manual/concepts/strings.md) | [Strings 4](../user manual/concepts/strings.md) | [Type system 5](../user manual/language/type_system.md) | [Type system 6](../user manual/language/type_system.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 5 8](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 9](../user manual/release_notes/release_notes.md) | [Release notes 10](../user manual/release_notes/release_notes.md)  

References: [ta.vwap()](#ta.vwap)  



---

## ta.vwma()

The vwma function returns volume-weighted moving average of `source` for `length` bars back. It is the same as: sma(source \* volume, length) / sma(volume, length).

Syntax

```
ta.vwma(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Example

```
//@version=6
indicator("ta.vwma")
plot(ta.vwma(close, 15))

// same on pine, but less efficient
pine_vwma(x, y) =>
    ta.sma(x * volume, y) / ta.sma(volume, y)
plot(pine_vwma(close, 15))
```

Returns

Volume-weighted moving average of `source` for `length` bars back.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Techniques 3](../user manual/faq/techniques.md) | [Built-ins 4](../user manual/language/built_ins.md) | [Loops 5](../user manual/language/loops.md) | [To Pine Script® version 5 6](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.sma()](#ta.sma), [ta.ema()](#ta.ema), [ta.rma()](#ta.rma), [ta.wma()](#ta.wma), [ta.swma()](#ta.swma), [ta.alma()](#ta.alma)  



---

## ta.wad

Williams Accumulation/Distribution.

Type

series float

Example

```
//@version=6
indicator("Williams Accumulation/Distribution")
plot(ta.wad, color=color.yellow)

// the same on pine
f_wad() =>
    trueHigh = math.max(high, close[1])
    trueLow = math.min(low, close[1])
    mom = ta.change(close)
    gain = (mom > 0) ? close - trueLow : (mom < 0) ? close - trueHigh : 0
    ta.cum(gain)

plot(f_wad())
```

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---

## ta.wma()

The wma function returns weighted moving average of `source` for `length` bars back. In wma weighting factors decrease in arithmetical progression.

Syntax

```
ta.wma(source, length) → series float
```

Arguments

source (series int/float) Series of values to process.

length (series int) Number of bars (length).

Example

```
//@version=6
indicator("ta.wma")
plot(ta.wma(close, 15))

// same on pine, but much less efficient
pine_wma(x, y) =>
    norm = 0.0
    sum = 0.0
    for i = 0 to y - 1
        weight = (y - i) * y
        norm := norm + weight
        sum := sum + x[i] * weight
    sum / norm
plot(pine_wma(close, 15))
```

Returns

Weighted moving average of `source` for `length` bars back.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Techniques 3](../user manual/faq/techniques.md) | [Conditional structures 4](../user manual/language/conditional_structures.md) | [Declaration statements 5](../user manual/language/declaration_statements.md) | [Type system 6](../user manual/language/type_system.md) | [User-defined functions 7](../user manual/language/user_defined_functions.md) | [To Pine Script® version 5 8](../user manual/migration_guides/to_pine_version_5.md) | [Profiling and optimization 9](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ta.sma()](#ta.sma), [ta.ema()](#ta.ema), [ta.rma()](#ta.rma), [ta.vwma()](#ta.vwma), [ta.swma()](#ta.swma), [ta.alma()](#ta.alma)  



---

## ta.wpr()

Williams %R. The oscillator shows the current closing price in relation to the high and low of the past 'length' bars.

Syntax

```
ta.wpr(length) → series float
```

Arguments

length (series int) Number of bars.

Example

```
//@version=6
indicator("Williams %R", shorttitle="%R", format=format.price, precision=2)
plot(ta.wpr(14), title="%R", color=color.new(#ff6d00, 0))
```

Returns

Williams %R.

Remarks

`na` values in the `source` series are ignored.

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  

References: [ta.mfi()](#ta.mfi), [ta.cmo()](#ta.cmo)  



---

## ta.wvad

Williams Variable Accumulation/Distribution.

Type

series float

Example

```
//@version=6
indicator("Williams Variable Accumulation/Distribution")
plot(ta.wvad, color=color.yellow)

// the same on pine
f_wvad() =>
    (close - open) / (high - low) * volume

plot(f_wvad())
```

### See also

Related terms: [ta.accdist](#ta.accdist), [ta.alma](#ta.alma), [ta.atr](#ta.atr), [ta.barssince](#ta.barssince), [ta.bb](#ta.bb), [ta.bbw](#ta.bbw), [ta.cci](#ta.cci), [ta.change](#ta.change)  

User Manual: [To Pine Script® version 5 1](../user manual/migration_guides/to_pine_version_5.md)  



---
