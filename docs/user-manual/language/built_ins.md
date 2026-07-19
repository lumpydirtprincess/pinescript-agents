# Built-ins

## [Introduction](#introduction)

Pine Script® has hundreds of _built-in_ variables and functions. They
provide your scripts with valuable information and make calculations for
you, dispensing you from coding them. The better you know the built-ins,
the more you will be able to do with your Pine scripts.

On this page, we present an overview of some of Pine’s built-in
variables and functions. They will be covered in more detail in the
pages of this manual covering specific themes.

All built-in variables and functions are defined in the Pine Script [v6\\
Reference\\
Manual](https://www.tradingview.com/pine-script-reference/v6/). It is
called a “Reference Manual” because it is the definitive reference on
the Pine Script language. It is an essential tool that will accompany
you anytime you code in Pine, whether you are a beginner or an expert.
If you are learning your first programming language, make the [Reference\\
Manual](https://www.tradingview.com/pine-script-reference/v6/) your
friend. Ignoring it will make your programming experience with Pine
Script difficult and frustrating — as it would with any other
programming language.

Variables and functions in the same family share the same _namespace_,
which is a prefix to the function’s name. The
[ta.sma()](../../reference manual/ta.md#ta.sma)
function, for example, is in the `ta` namespace, which stands for
“technical analysis”. A namespace can contain both variables and
functions.

Some variables have function versions as well, e.g.:

- The
[ta.tr](../../reference manual/ta.md#ta.tr)
variable returns the “True Range” of the current bar. The
[ta.tr(true)](../../reference manual/ta.md#ta.tr)
function call also returns the “True Range”, but when the previous
[close](https://www.tradingview.com/pine-script-reference/v6/#var_close)
value which is normally needed to calculate it is
[na](https://www.tradingview.com/pine-script-reference/v6/#var_na),
it calculates using `high - low` instead.
- The
[time](https://www.tradingview.com/pine-script-reference/v6/#var_time)
variable gives the time at the
[open](https://www.tradingview.com/pine-script-reference/v6/#var_open)
of the current bar. The
[time(timeframe)](../../reference manual/misc.md#time)
function returns the time of the bar’s
[open](https://www.tradingview.com/pine-script-reference/v6/#var_open)
from the `timeframe` specified, even if the chart’s timeframe is
different. The [time(timeframe,\\
session)](../../reference manual/functions/time.md)
function returns the time of the bar’s
[open](https://www.tradingview.com/pine-script-reference/v6/#var_open)
from the `timeframe` specified, but only if it is within the
`session` time. The [time(timeframe, session,\\
timezone)](../../reference manual/functions/time.md)
function returns the time of the bar’s
[open](https://www.tradingview.com/pine-script-reference/v6/#var_open)
from the `timeframe` specified, but only if it is within the
`session` time in the specified `timezone`.

## [Built-in variables](#built_in_variables)

Built-in variables exist for different purposes. These are a few
examples:

- Price- and volume-related variables:
[open](https://www.tradingview.com/pine-script-reference/v6/#var_open),
[high](https://www.tradingview.com/pine-script-reference/v6/#var_high),
[low](https://www.tradingview.com/pine-script-reference/v6/#var_low),
[close](https://www.tradingview.com/pine-script-reference/v6/#var_close),
[hl2](https://www.tradingview.com/pine-script-reference/v6/#var_hl2),
[hlc3](https://www.tradingview.com/pine-script-reference/v6/#var_hlc3),
[ohlc4](https://www.tradingview.com/pine-script-reference/v6/#var_ohlc4),
and
[volume](https://www.tradingview.com/pine-script-reference/v6/#var_volume).
- Symbol-related information in the `syminfo` namespace:
[syminfo.basecurrency](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.basecurrency),
[syminfo.currency](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.currency),
[syminfo.description](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.description),
[syminfo.main\_tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.main_tickerid),
[syminfo.mincontract](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mincontract),
[syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick),
[syminfo.pointvalue](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.pointvalue),
[syminfo.prefix](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.prefix),
[syminfo.root](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.root),
[syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session),
[syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker),
[syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid),
[syminfo.timezone](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.timezone),
and
[syminfo.type](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.type).
- Timeframe (a.k.a. “interval” or “resolution”, e.g., 15sec,
30min, 60min, 1D, 3M) variables in the `timeframe` namespace:
[timeframe.isseconds](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isseconds),
[timeframe.isminutes](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isminutes),
[timeframe.isintraday](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isintraday),
[timeframe.isdaily](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdaily),
[timeframe.isweekly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isweekly),
[timeframe.ismonthly](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.ismonthly),
[timeframe.isdwm](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.isdwm),
[timeframe.multiplier](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.multiplier),
[timeframe.main\_period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.main_period),
and
[timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period).
- Bar states in the `barstate` namespace (see the
[Bar states](../concepts/bar_states.md) page):
[barstate.isconfirmed](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isconfirmed),
[barstate.isfirst](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isfirst),
[barstate.ishistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.ishistory),
[barstate.islast](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islast),
[barstate.islastconfirmedhistory](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.islastconfirmedhistory),
[barstate.isnew](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isnew),
and
[barstate.isrealtime](https://www.tradingview.com/pine-script-reference/v6/#var_barstate.isrealtime).
- Strategy-related information in the `strategy` namespace:
[strategy.equity](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.equity),
[strategy.initial\_capital](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.initial_capital),
[strategy.grossloss](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.grossloss),
[strategy.grossprofit](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.grossprofit),
[strategy.wintrades](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.wintrades),
[strategy.losstrades](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.losstrades),
[strategy.position\_size](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.position_size),
[strategy.position\_avg\_price](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.position_avg_price),
[strategy.wintrades](https://www.tradingview.com/pine-script-reference/v6/#var_strategy.wintrades),
etc.

## [Built-in functions](#built_in_functions)

Many functions are used for the result(s) they return. These are a few
examples:

- Math-related functions in the `math` namespace:
[math.abs()](../../reference manual/misc.md#math.abs),
[math.log()](../../reference manual/misc.md#math.log),
[math.max()](../../reference manual/misc.md#math.max),
[math.random()](../../reference manual/misc.md#math.random),
[math.round\_to\_mintick()](../../reference manual/misc.md#math.round_to_mintick),
etc.
- Technical indicators in the `ta` namespace:
[ta.sma()](../../reference manual/ta.md#ta.sma),
[ta.ema()](../../reference manual/ta.md#ta.ema),
[ta.macd()](../../reference manual/ta.md#ta.macd),
[ta.rsi()](../../reference manual/ta.md#ta.rsi),
[ta.supertrend()](../../reference manual/ta.md#ta.supertrend),
etc.
- Support functions often used to calculate technical indicators in
the `ta` namespace:
[ta.barssince()](../../reference manual/ta.md#ta.barssince),
[ta.crossover()](../../reference manual/ta.md#ta.crossover),
[ta.highest()](../../reference manual/ta.md#ta.highest),
etc.
- Functions to request data from other symbols or timeframes in the
`request` namespace:
[request.dividends()](../../reference manual/request.md#request.dividends),
[request.earnings()](../../reference manual/request.md#request.earnings),
[request.financial()](../../reference manual/request.md#request.financial),
[request.quandl()](../../reference manual/request.md#request.quandl),
[request.security()](../../reference manual/request.md#request.security),
[request.splits()](../../reference manual/request.md#request.splits).
- Functions to manipulate strings in the `str` namespace:
[str.format()](../../reference manual/str.md#str.format),
[str.length()](../../reference manual/str.md#str.length),
[str.tonumber()](../../reference manual/str.md#str.tonumber),
[str.tostring()](../../reference manual/str.md#str.tostring),
etc.
- Functions used to define the input values that script users can
modify in the script’s “Settings/Inputs” tab, in the `input`
namespace:
[input()](../../reference manual/misc.md#input),
[input.color()](../../reference manual/misc.md#input.color),
[input.int()](../../reference manual/misc.md#input.int),
[input.session()](../../reference manual/misc.md#input.session),
[input.symbol()](../../reference manual/misc.md#input.symbol),
etc.
- Functions used to manipulate colors in the `color` namespace:
[color.from\_gradient()](../../reference manual/misc.md#color.from_gradient),
[color.rgb()](../../reference manual/misc.md#color.rgb),
[color.new()](../../reference manual/misc.md#color.new),
etc.

Some functions do not return a result but are used for their side
effects, which means they do something, even if they don’t return a
result:

- Functions used as a declaration statement defining one of three
types of Pine scripts, and its properties. Each script must begin
with a call to one of these functions:
[indicator()](../../reference manual/misc.md#indicator),
[strategy()](../../reference manual/strategy.md#strategy)
or
[library()](../../reference manual/misc.md#library).
- Plotting or coloring functions:
[bgcolor()](../../reference manual/misc.md#bgcolor),
[plotbar()](../../reference manual/misc.md#plotbar),
[plotcandle()](../../reference manual/misc.md#plotcandle),
[plotchar()](../../reference manual/misc.md#plotchar),
[plotshape()](../../reference manual/misc.md#plotshape),
[fill()](../../reference manual/misc.md#fill).
- Strategy functions placing orders, in the `strategy` namespace:
[strategy.cancel()](../../reference manual/strategy.md#strategy),
[strategy.close()](../../reference manual/strategy.md#strategy),
[strategy.entry()](../../reference manual/strategy.md#strategy),
[strategy.exit()](../../reference manual/strategy.md#strategy),
[strategy.order()](../../reference manual/strategy.md#strategy),
etc.
- Strategy functions returning information on indivdual past trades,
in the `strategy` namespace:
[strategy.closedtrades.entry\_bar\_index()](../../reference manual/strategy.md#strategy),
[strategy.closedtrades.entry\_price()](../../reference manual/strategy.md#strategy),
[strategy.closedtrades.entry\_time()](../../reference manual/strategy.md#strategy),
[strategy.closedtrades.exit\_bar\_index()](../../reference manual/strategy.md#strategy),
[strategy.closedtrades.max\_drawdown()](../../reference manual/strategy.md#strategy),
[strategy.closedtrades.max\_runup()](../../reference manual/strategy.md#strategy),
[strategy.closedtrades.profit()](../../reference manual/strategy.md#strategy),
etc.
- Functions to generate alert events:
[alert()](../../reference manual/misc.md#alert)
and
[alertcondition()](../../reference manual/misc.md#alertcondition).

Other functions return a result, but we don’t always use it, e.g.:
[hline()](../../reference manual/misc.md#hline),
[plot()](../../reference manual/misc.md#plot),
[array.pop()](../../reference manual/misc.md#array.pop),
[label.new()](../../reference manual/misc.md#label.new),
etc.

All built-in functions are defined in the Pine Script [v6 Reference\\
Manual](https://www.tradingview.com/pine-script-reference/v6/). You can
click on any of the function names listed here to go to its entry in the
Reference Manual, which documents the function’s signature, i.e., the
list of _parameters_ it accepts and the qualified type of the value(s)
it returns (a function can return more than one result). The Reference
Manual entry will also list, for each parameter:

- Its name.
- The qualified type of the value it requires (we use _argument_ to
name the values passed to a function when calling it).
- If the parameter is required or not.

All built-in functions have one or more parameters defined in their
signature. Not all parameters are required for every function.

Let’s look at the
[ta.vwma()](../../reference manual/ta.md#ta.vwma)
function, which returns the volume-weighted moving average of a source
value. This is its entry in the Reference Manual:

![image](https://www.tradingview.com/pine-script-docs/_astro/BuiltIns-BuiltInFunctions.Csw66lto_Z241Q38.webp)

The entry gives us the information we need to use it:

- What the function does.
- Its signature (or definition):

```
ta.vwma(source, length) → series float
```

- The parameters it includes: `source` and `length`
- The qualified type of the result it returns: “series float”.
- An example showing it in use: `plot(ta.vwma(close, 15))`.
- An example showing what it does, but in long form, so you can better
understand its calculations. Note that this is meant to explain ---
not as usable code, because it is more complicated and takes longer
to execute. There are only disadvantages to using the long form.
- The “RETURNS” section explains exacty what value the function
returns.
- The “ARGUMENTS” section lists each parameter and gives the
critical information concerning what qualified type is required for
arguments used when calling the function.
- The “SEE ALSO” section refers you to related Reference Manual
entries.

This is a call to the function in a line of code that declares a
`myVwma` variable and assigns the result of `ta.vwma(close, 20)` to it:

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`myVwma = ta.vwma(close, 20)
`

Note that:

- We use the built-in variable
[close](https://www.tradingview.com/pine-script-reference/v6/#var_close)
as the argument for the `source` parameter.
- We use `20` as the argument for the `length` parameter.
- If placed in the global scope (i.e., starting in a line’s first
position), it will be executed by the Pine Script runtime on each
bar of the chart.

We can also use the parameter names when calling the function. Parameter
names are called _keyword arguments_ when used in a function call:

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`myVwma = ta.vwma(source = close, length = 20)
`

You can change the position of arguments when using keyword arguments,
but only if you use them for all your arguments. When calling functions
with many parameters such as
[indicator()](../../reference manual/misc.md#indicator),
you can also forego keyword arguments for the first arguments, as long
as you don’t skip any. If you skip some, you must then use keyword
arguments so the Pine Script compiler can figure out which parameter
they correspond to, e.g.:

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`indicator("Example", "Ex", true, max_bars_back = 100)
`

Mixing things up this way is not allowed:

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`indicator(precision = 3, "Example") // Compilation error!
`

**When calling built-ins, it is critical to ensure that the arguments**
**you use are of the required qualified type, which will vary for each**
**parameter.**

To learn how to do this, one needs to understand Pine Script’s
[type system](type_system.md). The
Reference Manual entry for each built-in function includes an
“ARGUMENTS” section which lists the qualified type required for the
argument supplied to each of the function’s parameters.

[Previous\\
**Loops**](../language/loops.md) [Next\\
**User-defined functions**](../language/user_defined_functions.md)
