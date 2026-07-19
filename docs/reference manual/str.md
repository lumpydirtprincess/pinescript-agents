# Str

## str.contains()

3 overloads

Returns true if the `source` string contains the `str` substring, false otherwise.

Syntax & Overloads

[```\\
str.contains(source, str) → const bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.contains-0) [```\\
str.contains(source, str) → simple bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.contains-1) [```\\
str.contains(source, str) → series bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.contains-2)

Arguments

source (const string) Source string.

str (const string) The substring to search for.

Example

```
//@version=6
indicator("str.contains")
// If the current chart is a continuous futures chart, e.g “BTC1!”, then the function will return true, false otherwise.
var isFutures = str.contains(syminfo.tickerid, "!")
plot(isFutures ? 1 : 0)
```

Returns

True if the `str` was found in the `source` string, false otherwise.

### See also

Related terms: [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos), [str.repeat](#str.repeat)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  

References: [str.pos()](#str.pos), [str.match()](#str.match)  



---

## str.endswith()

3 overloads

Returns true if the `source` string ends with the substring specified in `str`, false otherwise.

Syntax & Overloads

[```\\
str.endswith(source, str) → const bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.endswith-0) [```\\
str.endswith(source, str) → simple bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.endswith-1) [```\\
str.endswith(source, str) → series bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.endswith-2)

Arguments

source (const string) Source string.

str (const string) The substring to search for.

Returns

True if the `source` string ends with the substring specified in `str`, false otherwise.

### See also

Related terms: [str.contains](#str.contains), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos), [str.repeat](#str.repeat)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [str.startswith()](#str.startswith)  



---

## str.format()

2 overloads

Creates a formatted string using a specified formatting string (`formatString`) and one or more additional arguments (`arg0`, `arg1`, etc.). The formatting string defines the structure of the returned string, where all placeholders in curly brackets (`{}`) refer to the additional arguments. Each placeholder requires a number representing an argument's position, starting from 0. For instance, the placeholder `{0}` refers to the first argument after `formatString` (`arg0`), `{1}` refers to the second (`arg1`), and so on. The function replaces each placeholder with a string representation of the corresponding argument.

Syntax & Overloads

[```\\
str.format(formatString, arg0, arg1, ...) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.format-0) [```\\
str.format(formatString, arg0, arg1, ...) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.format-1)

Arguments

formatString (simple string) Format string.

arg0, arg1, ... (simple int/float/bool/string) Values to format.

Example

```
//@version=6
indicator("Simple `str.format()` demo")

//@variable A formatted string that includes representations of the current `bar_index` and `close` values.
//          The placeholder `{0}` refers to the first argument after the formatting string (`bar_index`), and
//          `{1}` refers to the second (`close`).
string labelText = str.format("Current bar index: {0}\nCurrent bar close: {1}", bar_index, close)

// Draw a label to display the `labelText` string at the current bar's `high` price.
label.new(bar_index, high, labelText)
```

Example

```
//@version=6
indicator("Extensive `str.format()` demo", overlay=true)
// The format specifier inside the curly braces accepts certain modifiers:
// - Specify the number of decimals to display:
s1 = str.format("{0,number,#.#}", 1.34) // returns: 1.3
label.new(bar_index, close, text=s1)
// - Round a float value to an integer:
s2 = str.format("{0,number,integer}", 1.34) // returns: 1
label.new(bar_index - 1, close, text=s2)
// - Display a number in currency:
s3 = str.format("{0,number,currency}", 1.34) // returns: $1.34
label.new(bar_index - 2, close, text=s3)
// - Display a number as a percentage:
s4 = str.format("{0,number,percent}", 0.5) // returns: 50%
label.new(bar_index - 3, close, text=s4)
// EXAMPLES WITH SEVERAL ARGUMENTS
// returns: Number 1 is not equal to 4
s5 = str.format("Number {0} is not {1} to {2}", 1, "equal", 4)
label.new(bar_index - 4, close, text=s5)
// returns: 1.34 != 1.3
s6 = str.format("{0} != {0, number, #.#}", 1.34)
label.new(bar_index - 5, close, text=s6)
// returns: 1 is equal to 1, but 2 is equal to 2
s7 = str.format("{0, number, integer} is equal to 1, but {1, number, integer} is equal to 2", 1.34, 1.52)
label.new(bar_index - 6, close, text=s7)
// returns: The cash turnover amounted to $1,340,000.00
s8 = str.format("The cash turnover amounted to {0, number, currency}", 1340000)
label.new(bar_index - 7, close, text=s8)
// returns: Expected return is 10% - 20%
s9 = str.format("Expected return is {0, number, percent} - {1, number, percent}", 0.1, 0.2)
label.new(bar_index - 8, close, text=s9)
```

Returns

The formatted string.

Remarks

The string used as the `formatString` argument can contain single quote characters ('). However, programmers must pair all single quotes in that string to avoid unexpected formatting results.

All non-quoted left curly brackets must have corresponding right curly brackets in the formatting string. If the string contains imbalanced left curly brackets, it causes a runtime error. For example, "ab {0} de" and "ab }{0} de" are valid formatting strings, but "ab {0'}' de", "ab }{0}{ de" and "''{''{0}" are not.

The placeholders for "int" or "float" values or arrays can include modifiers and formatting tokens to customize how the resulting string represents them.

For example, the placeholder `{0,number,#.#)` specifies that the result inserts characters representing the `arg0` number rounded to one fractional digit.

For detailed information about placeholders and supported formats, refer to the [Formatting strings](https://www.tradingview.com/pine-script-docs/concepts/strings/#formatting-strings) section of our User Manual's [Strings](../user manual/concepts/strings.md) page.

The apostrophe (`'`) acts as a quote character rather than a literal character inside formatting strings. If a formatting string has a sequence of characters between two apostrophes, the function's result includes those characters literally. For instance, the substring `'{'` adds a literal `{` character to the result instead of treating it as the start of a placeholder. Note that if a formatting string uses apostrophes instead of quotation marks for its enclosing characters, the string must escape any apostrophes within the character sequence using the backslash.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos), [str.repeat](#str.repeat)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Strings 5](../user manual/concepts/strings.md) | [Time 6](built_in_variables.md#time) | [Alerts 7](../user manual/faq/alerts.md) | [Data structures 8](../user manual/faq/data_structures.md) | [Other data and timeframes 9](../user manual/faq/other_data_and_timeframes.md) | [Strategies 10](../user manual/faq/strategies.md) | [Strings and formatting 11](../user manual/faq/strings_and_formatting.md) | [Techniques 12](../user manual/faq/techniques.md) | [Times, dates, and sessions 13](../user manual/faq/times_dates_and_sessions.md) | [Arrays 14](../user manual/language/arrays.md) | [Built-ins 15](../user manual/language/built_ins.md) | [Declaration statements 16](../user manual/language/declaration_statements.md) | [Enums 17](../user manual/language/enums.md) | [Loops 18](../user manual/language/loops.md) | [Maps 19](../user manual/language/maps.md) | [Matrices 20](../user manual/language/matrices.md) | [Methods 21](../user manual/language/methods.md) | [Operators 22](../user manual/language/operators.md) | [Type system 23](../user manual/language/type_system.md) | [To Pine Script® version 6 24](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 25](../user manual/release_notes/release_notes.md) | [Debugging 26](../user manual/writing_scripts/debugging.md)  



---

## str.format_time()

Converts the `time` timestamp into a string formatted according to `format` and `timezone`.

Syntax

```
str.format_time(time, format, timezone) → series string
```

Arguments

time (series int) UNIX time, in milliseconds.

format (series string) A format string specifying the date/time representation of the `time` in the returned string. All letters used in the string, except those escaped by single quotation marks `'`, are considered formatting tokens and will be used as a formatting instruction. Refer to the Remarks section for a list of the most useful tokens. Optional. The default is "yyyy-MM-dd'T'HH:mm:ssZ", which represents the ISO 8601 standard.

timezone (series string) Allows adjusting the returned value to a time zone specified in either UTC/GMT notation (e.g., "UTC-5", "GMT+0530") or as an [IANA time zone database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) (e.g., "America/New_York"). Optional. The default is [syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone).

Example

```
//@version=6
indicator("str.format_time")
if timeframe.change("1D")
    formattedTime = str.format_time(time, "yyyy-MM-dd HH:mm", syminfo.timezone)
    label.new(bar_index, high, formattedTime)
```

Returns

The formatted string.

Remarks

The `M`, `d`, `h`, `H`, `m` and `s` tokens can all be doubled to generate leading zeros. For example, the month of January will display as `1` with `M`, or `01` with `MM`.

The most frequently used formatting tokens are:

y - Year. Use `yy` to output the last two digits of the year or `yyyy` to output all four. Year 2000 will be `00` with `yy` or `2000` with `yyyy`.

M - Month. Not to be confused with lowercase `m`, which stands for minute.

d - Day of the month.

a - AM/PM postfix.

h - Hour in the 12-hour format. The last hour of the day will be `11` in this format.

H - Hour in the 24-hour format. The last hour of the day will be `23` in this format.

m - Minute.

s - Second.

S - Fractions of a second.

Z - Timezone, the HHmm offset from UTC, preceded by either `+` or `-`.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos), [str.repeat](#str.repeat)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 4](../user manual/concepts/sessions.md) | [Strings 5](../user manual/concepts/strings.md) | [Time 6](built_in_variables.md#time) | [Alerts 7](../user manual/faq/alerts.md) | [Data structures 8](../user manual/faq/data_structures.md) | [Techniques 9](../user manual/faq/techniques.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Release notes 11](../user manual/release_notes/release_notes.md)  



---

## str.length()

3 overloads

Returns an integer corresponding to the amount of chars in that string.

Syntax & Overloads

[```\\
str.length(string) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.length-0) [```\\
str.length(string) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.length-1) [```\\
str.length(string) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.length-2)

Arguments

string (const string) Source string.

Returns

The number of chars in source string.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos), [str.repeat](#str.repeat)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Alerts 3](../user manual/faq/alerts.md) | [Arrays 4](../user manual/language/arrays.md) | [Built-ins 5](../user manual/language/built_ins.md) | [Loops 6](../user manual/language/loops.md) | [Matrices 7](../user manual/language/matrices.md) | [Release notes 8](../user manual/release_notes/release_notes.md)  



---

## str.lower()

3 overloads

Returns a new string with all letters converted to lowercase.

Syntax & Overloads

[```\\
str.lower(source) → const string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.lower-0) [```\\
str.lower(source) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.lower-1) [```\\
str.lower(source) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.lower-2)

Arguments

source (const string) String to be converted.

Returns

A new string with all letters converted to lowercase.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.match](#str.match), [str.pos](#str.pos), [str.repeat](#str.repeat)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [str.upper()](#str.upper)  



---

## str.match()

2 overloads

Returns the new substring of the `source` string if it matches a `regex` regular expression, an empty string otherwise.

Syntax & Overloads

[```\\
str.match(source, regex) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.match-0) [```\\
str.match(source, regex) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.match-1)

Arguments

source (simple string) Source string.

regex (simple string) The regular expression to which this string is to be matched.

Example

```
//@version=6
indicator("str.match")

s = input.string("It's time to sell some NASDAQ:AAPL!")

// finding first substring that matches regular expression "[\w]+:[\w]+"
var string tickerid = str.match(s, "[\\w]+:[\\w]+")

if barstate.islastconfirmedhistory
    label.new(bar_index, high, text = tickerid) // "NASDAQ:AAPL"
```

Returns

The new substring of the `source` string if it matches a `regex` regular expression, an empty string otherwise.

Remarks

Function returns first occurrence of the [regular expression](https://en.wikipedia.org/wiki/Regular_expression#Perl_and_PCRE) in the `source` string.

The backslash "\\" symbol in the`regex` string needs to be escaped with additional backslash, e.g. "\\\d" stands for regular expression "\\d".

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.pos](#str.pos), [str.repeat](#str.repeat)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  

References: [str.contains()](#str.contains), [str.substring()](#str.substring)  



---

## str.pos()

3 overloads

Returns the position of the first occurrence of the `str` string in the `source` string, 'na' otherwise.

Syntax & Overloads

[```\\
str.pos(source, str) → const int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.pos-0) [```\\
str.pos(source, str) → simple int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.pos-1) [```\\
str.pos(source, str) → series int\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.pos-2)

Arguments

source (const string) Source string.

str (const string) The substring to search for.

Returns

Position of the `str` string in the `source` string.

Remarks

Strings indexing starts at 0.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.repeat](#str.repeat)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [str.contains()](#str.contains), [str.match()](#str.match), [str.substring()](#str.substring)  



---

## str.repeat()

4 overloads

Constructs a new string containing the `source` string repeated `repeat` times with the `separator` injected between each repeated instance.

Syntax & Overloads

[```\\
str.repeat(source, repeat, separator) → const string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.repeat-0) [```\\
str.repeat(source, repeat, separator) → input string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.repeat-1) [```\\
str.repeat(source, repeat, separator) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.repeat-2) [```\\
str.repeat(source, repeat, separator) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.repeat-3)

Arguments

source (const string) String to repeat.

repeat (const int) Number of times to repeat the `source` string. Must be greater than or equal to 0.

separator (const string) String to inject between repeated values. Optional. The default is empty string.

Example

```
//@version=6
indicator("str.repeat")
repeat = str.repeat("?", 3, ",") // Returns "?,?,?"
label.new(bar_index,close,repeat)
```

Remarks

Returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the `source` is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  



---

## str.replace()

3 overloads

Returns a new string with the Nth occurrence of the `target` string replaced by the `replacement` string, where N is specified in `occurrence`.

Syntax & Overloads

[```\\
str.replace(source, target, replacement, occurrence) → const string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.replace-0) [```\\
str.replace(source, target, replacement, occurrence) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.replace-1) [```\\
str.replace(source, target, replacement, occurrence) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.replace-2)

Arguments

source (const string) Source string.

target (const string) String to be replaced.

replacement (const string) String to be inserted instead of the target string.

occurrence (const int) N-th occurrence of the target string to replace. Indexing starts at 0 for the first match. Optional. Default value is 0.

Example

```
//@version=6
indicator("str.replace")
var source = "FTX:BTCUSD / FTX:BTCEUR"

// Replace first occurrence of "FTX" with "BINANCE" replacement string
var newSource = str.replace(source, "FTX", "BINANCE", 0)

if barstate.islastconfirmedhistory
    // Display "BINANCE:BTCUSD / FTX:BTCEUR"
    label.new(bar_index, high, text = newSource)
```

Returns

Processed string.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Arrays 3](../user manual/language/arrays.md) | [Maps 4](../user manual/language/maps.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [str.replace_all()](#str.replace_all), [str.match()](#str.match)  



---

## str.replace_all()

2 overloads

Replaces each occurrence of the target string in the source string with the replacement string.

Syntax & Overloads

[```\\
str.replace_all(source, target, replacement) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.replace_all-0) [```\\
str.replace_all(source, target, replacement) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.replace_all-1)

Arguments

source (simple string) Source string.

target (simple string) String to be replaced.

replacement (simple string) String to be substituted for each occurrence of target string.

Returns

Processed string.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  



---

## str.split()

Divides a string into an array of substrings and returns its array id.

Syntax

```
str.split(string, separator) → array<string>
```

Arguments

string (series string) Source string.

separator (series string) The string separating each substring.

Returns

The id of an array of strings.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Strings 3](../user manual/concepts/strings.md) | [Strings and formatting 4](../user manual/faq/strings_and_formatting.md) | [Arrays 5](../user manual/language/arrays.md) | [Maps 6](../user manual/language/maps.md) | [Release notes 7](../user manual/release_notes/release_notes.md)  



---

## str.startswith()

3 overloads

Returns true if the `source` string starts with the substring specified in `str`, false otherwise.

Syntax & Overloads

[```\\
str.startswith(source, str) → const bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.startswith-0) [```\\
str.startswith(source, str) → simple bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.startswith-1) [```\\
str.startswith(source, str) → series bool\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.startswith-2)

Arguments

source (const string) Source string.

str (const string) The substring to search for.

Returns

True if the `source` string starts with the substring specified in `str`, false otherwise.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [str.endswith()](#str.endswith)  



---

## str.substring()

3 overloads

Returns a new string that is a substring of the `source` string. The substring begins with the character at the index specified by `begin_pos` and extends to 'end_pos - 1' of the `source` string.

Syntax & Overloads

[```\\
str.substring(source, begin_pos, end_pos) → const string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.substring-0) [```\\
str.substring(source, begin_pos, end_pos) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.substring-1) [```\\
str.substring(source, begin_pos, end_pos) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.substring-2)

Arguments

source (const string) Source string from which to extract the substring.

begin_pos (const int) The beginning position of the extracted substring. It is inclusive (the extracted substring includes the character at that position).

end_pos (const int) The ending position. It is exclusive (the extracted string does NOT include that position's character). Optional. The default is the length of the `source` string.

Example

```
//@version=6
indicator("str.substring", overlay = true)
sym= input.symbol("NASDAQ:AAPL")
pos = str.pos(sym, ":") // Get position of ":" character
tkr= str.substring(sym, pos+1) // "AAPL"
if barstate.islastconfirmedhistory
    label.new(bar_index, high, text = tkr)
```

Returns

The substring extracted from the source string.

Remarks

Strings indexing starts from 0. If `begin_pos` is equal to `end_pos`, the function returns an empty string.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Arrays 3](../user manual/language/arrays.md) | [Matrices 4](../user manual/language/matrices.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [str.contains()](#str.contains), [str.pos()](#str.pos), [str.match()](#str.match)  



---

## str.tonumber()

4 overloads

Converts a value represented in `string` to its "float" equivalent.

Syntax & Overloads

[```\\
str.tonumber(string) → const float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tonumber-0) [```\\
str.tonumber(string) → input float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tonumber-1) [```\\
str.tonumber(string) → simple float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tonumber-2) [```\\
str.tonumber(string) → series float\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tonumber-3)

Arguments

string (const string) String containing the representation of an integer or floating point value.

Returns

A "float" equivalent of the value in `string`. If the value is not a properly formed integer or floating point value, the function returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Built-ins 3](../user manual/language/built_ins.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  



---

## str.tostring()

5 overloads

Syntax & Overloads

[```\\
str.tostring(value) → const string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring-0) [```\\
str.tostring(value, format) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring-1) [```\\
str.tostring(value, format) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring-2) [```\\
str.tostring(value) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring-3) [```\\
str.tostring(value) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.tostring-4)

Arguments

value (const enum) Value or array ID whose elements are converted to a string.

Returns

The string representation of the `value` argument.

If the `value` argument is a string, it is returned as is.

When the `value` is na, the function returns the string "NaN".

Remarks

The formatting of float values will also round those values when necessary, e.g. str.tostring(3.99, '#') will return "4".

To display trailing zeros, use '0' instead of '#'. For example, '#.000'.

When using [format.mintick](https://www.tradingview.com/pine-script-reference/v6/#const_format.mintick), the value will be rounded to the nearest number that can be divided by [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick) without the remainder. The string is returned with trailing zeros.

If the x argument is a string, the same string value will be returned.

Bool type arguments return "true" or "false".

When x is na, the function returns "NaN".

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 8](../user manual/concepts/repainting.md) | [Strategies 9](../user manual/concepts/strategies.md) | [Strings 10](../user manual/concepts/strings.md) | [Time 11](built_in_variables.md#time) | [Timeframes 12](../user manual/concepts/timeframes.md) | [Memory limits exceeded 13](../user manual/errors_and_warnings/RE10139.md) | [Alerts 14](../user manual/faq/alerts.md) | [Data structures 15](../user manual/faq/data_structures.md) | [Functions 16](../user manual/faq/functions.md) | [Other data and timeframes 17](../user manual/faq/other_data_and_timeframes.md) | [Strings and formatting 18](../user manual/faq/strings_and_formatting.md) | [Techniques 19](../user manual/faq/techniques.md) | [Times, dates, and sessions 20](../user manual/faq/times_dates_and_sessions.md) | [Visuals 21](../user manual/faq/visuals.md) | [Arrays 22](../user manual/language/arrays.md) | [Built-ins 23](../user manual/language/built_ins.md) | [Conditional structures 24](../user manual/language/conditional_structures.md) | [Declaration statements 25](../user manual/language/declaration_statements.md) | [Enums 26](../user manual/language/enums.md) | [Execution model 27](../user manual/language/execution_model.md) | [Loops 28](../user manual/language/loops.md) | [Maps 29](../user manual/language/maps.md) | [Matrices 30](../user manual/language/matrices.md) | [Objects 31](../user manual/language/objects.md) | [Type system 32](../user manual/language/type_system.md) | [Variable declarations 33](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 34](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 35](../user manual/migration_guides/to_pine_version_6.md) | [Lines and boxes 36](../user manual/visuals/lines_and_boxes.md) | [Overview 37](../user manual/visuals/overview.md) | [Tables 38](../user manual/visuals/tables.md) | [Text and shapes 39](../user manual/visuals/text_and_shapes.md) | [Debugging 40](../user manual/writing_scripts/debugging.md) | [Limitations 41](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 42](../user manual/writing_scripts/profiling_and_optimization.md)  



---

## str.trim()

4 overloads

Constructs a new string with all consecutive whitespaces and other control characters (e.g., “\\n”, “\\t”, etc.) removed from the left and right of the `source`.

Syntax & Overloads

[```\\
str.trim(source) → const string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.trim-0) [```\\
str.trim(source) → input string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.trim-1) [```\\
str.trim(source) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.trim-2) [```\\
str.trim(source) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.trim-3)

Arguments

source (const string) String to trim.

Example

```
//@version=6
indicator("str.trim")
trim = str.trim("    abc    ") // Returns "abc"
label.new(bar_index,close,trim)
```

Remarks

Returns an empty string ("") if the result is empty after the trim or if the `source` is [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Enums 3](../user manual/language/enums.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  



---

## str.upper()

3 overloads

Returns a new string with all letters converted to uppercase.

Syntax & Overloads

[```\\
str.upper(source) → const string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.upper-0) [```\\
str.upper(source) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.upper-1) [```\\
str.upper(source) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_str.upper-2)

Arguments

source (const string) String to be converted.

Returns

A new string with all letters converted to uppercase.

### See also

Related terms: [str.contains](#str.contains), [str.endswith](#str.endswith), [str.format](#str.format), [str.format_time](#str.format_time), [str.length](#str.length), [str.lower](#str.lower), [str.match](#str.match), [str.pos](#str.pos)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [str.lower()](#str.lower)  



---
