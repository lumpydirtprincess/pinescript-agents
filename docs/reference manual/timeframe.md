# Timeframe

## timeframe.change()

Detects changes in the specified `timeframe`.

Syntax

```
timeframe.change(timeframe) → series bool
```

Arguments

timeframe (series string) String formatted according to the [User manual's timeframe string specifications](https://www.tradingview.com/pine-script-docs/concepts/timeframes/#timeframe-string-specifications).

Example

```
//@version=6
// Run this script on an intraday chart.
indicator("New day started", overlay = true)
// Highlights the first bar of the new day.
isNewDay = timeframe.change("1D")
bgcolor(isNewDay ? color.new(color.green, 80) : na)
```

Returns

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) on the first bar of a new `timeframe`, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

### See also

Related terms: [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly), [timeframe.isseconds](#timeframe.isseconds)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Time 4](built_in_variables.md#time) | [Memory limits exceeded 5](../user manual/errors_and_warnings/RE10139.md) | [Functions 6](../user manual/faq/functions.md) | [Other data and timeframes 7](../user manual/faq/other_data_and_timeframes.md) | [Techniques 8](../user manual/faq/techniques.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 10](../user manual/faq/variables_and_operators.md) | [Matrices 11](../user manual/language/matrices.md) | [Variable declarations 12](../user manual/language/variable_declarations.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Lines and boxes 14](../user manual/visuals/lines_and_boxes.md) | [Debugging 15](../user manual/writing_scripts/debugging.md)  



---

## timeframe.from_seconds()

2 overloads

Converts a number of seconds into a valid timeframe string.

Syntax & Overloads

[```\\
timeframe.from_seconds(seconds) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timeframe.from_seconds-0) [```\\
timeframe.from_seconds(seconds) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timeframe.from_seconds-1)

Arguments

seconds (simple int) The number of seconds in the timeframe.

Example

```
//@version=6
indicator("HTF Close", "", true)
int chartTf = timeframe.in_seconds()
string tfTimes5 = timeframe.from_seconds(chartTf * 5)
float htfClose = request.security(syminfo.tickerid, tfTimes5, close)
plot(htfClose)
```

Returns

A timeframe string compliant with [timeframe string specifications](https://www.tradingview.com/pine-script-docs/concepts/timeframes/#timeframe-string-specifications).

Remarks

If no valid timeframe exists for the quantity of seconds supplied, the next higher valid timeframe will be returned. Accordingly, one second or less will return "1S", 2-5 seconds will return "5S", and 604,799 seconds (one second less than 7 days) will return "7D".

If the seconds exactly represent two or more valid timeframes, the one with the larger base unit will be used. Thus 604,800 seconds (7 days) returns "1W", not "7D".

All values above 31,622,400 (366 days) return "12M".

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly), [timeframe.isseconds](#timeframe.isseconds)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Other data and timeframes 3](../user manual/faq/other_data_and_timeframes.md) | [Loops 4](../user manual/language/loops.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [timeframe.in_seconds()](#timeframe.in_seconds), [request.security](https://www.tradingview.com/pine-script-reference/v6/#var_request.security), [request.security_lower_tf](https://www.tradingview.com/pine-script-reference/v6/#var_request.security_lower_tf)  



---

## timeframe.in_seconds()

2 overloads

Converts a timeframe string into seconds.

Syntax & Overloads

[```\\
timeframe.in_seconds(timeframe) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timeframe.in_seconds-0) [```\\
timeframe.in_seconds(timeframe) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_timeframe.in_seconds-1)

Arguments

timeframe (simple string) Timeframe string in [timeframe string specifications](https://www.tradingview.com/pine-script-docs/concepts/timeframes/#timeframe-string-specifications) format. Optional. The default is [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period).

Example

```
//@version=6
indicator("`timeframe_in_seconds()`"),

// Get a user-selected timeframe.
tfInput = input.timeframe("1D")

// Convert it into an "int" number of seconds.
secondsInTf = timeframe.in_seconds(tfInput)

plot(secondsInTf)
```

Returns

The "int" representation of the number of seconds in the timeframe string.

Remarks

When the timeframe is "1M" or more, calculations use 2628003 as the number of seconds in one month, which represents 30.4167 (365/12) days.

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly), [timeframe.isseconds](#timeframe.isseconds)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 4](../user manual/concepts/repainting.md) | [Timeframes 5](../user manual/concepts/timeframes.md) | [Other data and timeframes 6](../user manual/faq/other_data_and_timeframes.md) | [Times, dates, and sessions 7](../user manual/faq/times_dates_and_sessions.md) | [Declaration statements 8](../user manual/language/declaration_statements.md) | [Loops 9](../user manual/language/loops.md) | [Release notes 10](../user manual/release_notes/release_notes.md)  

References: [input.timeframe()](input.md#input.timeframe), [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period), [timeframe.from_seconds()](#timeframe.from_seconds)  



---

## timeframe.isdaily

Returns true if current resolution is a daily resolution, false otherwise.

Type

simple bool

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly), [timeframe.isseconds](#timeframe.isseconds)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Times, dates, and sessions 3](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 4](../user manual/language/built_ins.md) | [Operators 5](../user manual/language/operators.md) | [Type system 6](../user manual/language/type_system.md)  

References: [timeframe.isdwm](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdwm), [timeframe.isintraday](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isintraday), [timeframe.isminutes](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isminutes), [timeframe.isseconds](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isseconds), [timeframe.isticks](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isticks), [timeframe.isweekly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isweekly), [timeframe.ismonthly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.ismonthly)  



---

## timeframe.isdwm

Returns true if current resolution is a daily or weekly or monthly resolution, false otherwise.

Type

simple bool

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly), [timeframe.isseconds](#timeframe.isseconds)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Times, dates, and sessions 3](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 4](../user manual/language/built_ins.md) | [Overview 5](../user manual/visuals/overview.md)  

References: [timeframe.isintraday](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isintraday), [timeframe.isminutes](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isminutes), [timeframe.isseconds](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isseconds), [timeframe.isticks](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isticks), [timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily), [timeframe.isweekly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isweekly), [timeframe.ismonthly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.ismonthly)  



---

## timeframe.isintraday

Returns true if current resolution is an intraday (minutes or seconds) resolution, false otherwise.

Type

simple bool

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly), [timeframe.isseconds](#timeframe.isseconds)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Strings 3](../user manual/concepts/strings.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 5](../user manual/language/built_ins.md) | [Operators 6](../user manual/language/operators.md) | [To Pine Script® version 4 7](../user manual/migration_guides/to_pine_version_4.md) | [Backgrounds 8](../user manual/visuals/backgrounds.md) | [Bar plotting 9](../user manual/visuals/bar_plotting.md) | [Overview 10](../user manual/visuals/overview.md)  

References: [timeframe.isminutes](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isminutes), [timeframe.isseconds](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isseconds), [timeframe.isticks](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isticks), [timeframe.isdwm](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdwm), [timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily), [timeframe.isweekly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isweekly), [timeframe.ismonthly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.ismonthly)  



---

## timeframe.isminutes

Returns true if current resolution is a minutes resolution, false otherwise.

Type

simple bool

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.ismonthly](#timeframe.ismonthly), [timeframe.isseconds](#timeframe.isseconds)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Built-ins 3](../user manual/language/built_ins.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [timeframe.isdwm](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdwm), [timeframe.isintraday](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isintraday), [timeframe.isseconds](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isseconds), [timeframe.isticks](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isticks), [timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily), [timeframe.isweekly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isweekly), [timeframe.ismonthly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.ismonthly)  



---

## timeframe.ismonthly

Returns true if current resolution is a monthly resolution, false otherwise.

Type

simple bool

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.isseconds](#timeframe.isseconds)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Times, dates, and sessions 3](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 4](../user manual/language/built_ins.md) | [Operators 5](../user manual/language/operators.md)  

References: [timeframe.isdwm](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdwm), [timeframe.isintraday](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isintraday), [timeframe.isminutes](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isminutes), [timeframe.isseconds](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isseconds), [timeframe.isticks](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isticks), [timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily), [timeframe.isweekly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isweekly)  



---

## timeframe.isseconds

Returns true if current resolution is a seconds resolution, false otherwise.

Type

simple bool

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Built-ins 3](../user manual/language/built_ins.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Backgrounds 5](../user manual/visuals/backgrounds.md)  

References: [timeframe.isdwm](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdwm), [timeframe.isintraday](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isintraday), [timeframe.isminutes](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isminutes), [timeframe.isticks](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isticks), [timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily), [timeframe.isweekly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isweekly), [timeframe.ismonthly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.ismonthly)  



---

## timeframe.isticks

Returns true if current resolution is a ticks resolution, false otherwise.

Type

simple bool

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly)  

References: [timeframe.isdwm](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdwm), [timeframe.isintraday](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isintraday), [timeframe.isminutes](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isminutes), [timeframe.isseconds](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isseconds), [timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily), [timeframe.isweekly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isweekly), [timeframe.ismonthly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.ismonthly)  



---

## timeframe.isweekly

Returns true if current resolution is a weekly resolution, false otherwise.

Type

simple bool

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Built-ins 3](../user manual/language/built_ins.md)  

References: [timeframe.isdwm](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdwm), [timeframe.isintraday](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isintraday), [timeframe.isminutes](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isminutes), [timeframe.isseconds](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isseconds), [timeframe.isticks](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isticks), [timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily), [timeframe.ismonthly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.ismonthly)  



---

## timeframe.main_period

A string representation of the script's main timeframe. If the script is an [indicator()](built_in_functions.md#indicator) that specifies a `timeframe` value in its declaration statement, this variable holds that value. Otherwise, its value represents the chart's timeframe. Unlike [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period), this variable's value does not change when used in the `expression` argument of a `request.*()` function call.

The string's format is "<quantity>\[<unit>\]", where <unit> is "T" for ticks, "S" for seconds, "D" for days, "W" for weeks, and "M" for months, but is absent for minutes. No <unit> exists for hours: hourly timeframes are expressed in minutes.

The variable's value is: "10S" for 10 seconds, "30" for 30 minutes, "240" for four hours, "1D" for one day, "2W" for two weeks, and "3M" for one quarter.

Type

simple string

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly)  

References: [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period), [syminfo.main_tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.main_tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [timeframe.multiplier](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.multiplier)  



---

## timeframe.multiplier

Multiplier of resolution, e.g. '60' - 60, 'D' - 1, '5D' - 5, '12M' - 12.

Type

simple int

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Strings 3](../user manual/concepts/strings.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 5](../user manual/language/built_ins.md) | [To Pine Script® version 4 6](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 6 7](../user manual/migration_guides/to_pine_version_6.md) | [Backgrounds 8](../user manual/visuals/backgrounds.md)  

References: [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period)  



---

## timeframe.period

A string representation of the script's main timeframe or a requested timeframe, depending on how the script uses it. The variable's value represents the timeframe of a requested dataset when used in the `expression` argument of a `request.*()` function call. Otherwise, its value represents the script's main timeframe ( [timeframe.main_period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.main_period)), which equals either the `timeframe` argument of the [indicator()](built_in_functions.md#indicator) declaration statement or the chart's timeframe.

The string's format is "<quantity>\[<unit>\]", where <unit> is "T" for ticks, "S" for seconds, "D" for days, "W" for weeks, and "M" for months, but is absent for minutes. No <unit> exists for hours: hourly timeframes are expressed in minutes.

The variable's value is: "10S" for 10 seconds, "30" for 30 minutes, "240" for four hours, "1D" for one day, "2W" for two weeks, and "3M" for one quarter.

Type

simple string

Remarks

To always access the script's main timeframe, even within another context, use the [timeframe.main_period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.main_period) variable.

### See also

Related terms: [timeframe.change](#timeframe.change), [timeframe.from_seconds](#timeframe.from_seconds), [timeframe.in_seconds](#timeframe.in_seconds), [timeframe.isdaily](#timeframe.isdaily), [timeframe.isdwm](#timeframe.isdwm), [timeframe.isintraday](#timeframe.isintraday), [timeframe.isminutes](#timeframe.isminutes), [timeframe.ismonthly](#timeframe.ismonthly)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Non-standard charts data 4](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 6](../user manual/concepts/sessions.md) | [Strings 7](../user manual/concepts/strings.md) | [Time 8](built_in_variables.md#time) | [Timeframes 9](../user manual/concepts/timeframes.md) | [Alerts 10](../user manual/faq/alerts.md) | [FAQ 11](../user manual/faq/general.md) | [Other data and timeframes 12](../user manual/faq/other_data_and_timeframes.md) | [Programming 13](../user manual/faq/programming.md) | [Strategies 14](../user manual/faq/strategies.md) | [Times, dates, and sessions 15](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 16](../user manual/language/built_ins.md) | [Declaration statements 17](../user manual/language/declaration_statements.md) | [Enums 18](../user manual/language/enums.md) | [Execution model 19](../user manual/language/execution_model.md) | [Type system 20](../user manual/language/type_system.md) | [To Pine Script® version 4 21](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 6 22](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 23](../user manual/release_notes/release_notes.md) | [Backgrounds 24](../user manual/visuals/backgrounds.md) | [Debugging 25](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 26](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [timeframe.main_period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.main_period), [syminfo.main_tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.main_tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [timeframe.multiplier](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.multiplier)  



---
