# Ticker

## ticker.heikinashi()

2 overloads

Creates a ticker identifier for requesting Heikin Ashi bar values.

Syntax & Overloads

[```\\
ticker.heikinashi(symbol) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.heikinashi-0) [```\\
ticker.heikinashi(symbol) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.heikinashi-1)

Arguments

symbol (simple string) Symbol ticker identifier.

Example

```
//@version=6
indicator("ticker.heikinashi", overlay=true)
heikinashi_close = request.security(ticker.heikinashi(syminfo.tickerid), timeframe.period, close)

heikinashi_aapl_60_close = request.security(ticker.heikinashi("AAPL"), "60", close)
plot(heikinashi_close)
plot(heikinashi_aapl_60_close)
```

Returns

String value of ticker id, that can be supplied to [request.security()](request.md#request.security) function.

### See also

Related terms: [ticker.inherit](#ticker.inherit), [ticker.kagi](#ticker.kagi), [ticker.linebreak](#ticker.linebreak), [ticker.modify](#ticker.modify), [ticker.new](#ticker.new), [ticker.pointfigure](#ticker.pointfigure), [ticker.renko](#ticker.renko), [ticker.standard](#ticker.standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Non-standard charts data 2](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [FAQ 4](../user manual/faq/general.md) | [To Pine Script® version 5 5](../user manual/migration_guides/to_pine_version_5.md) | [Profiling and optimization 6](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [request.security()](request.md#request.security), [ticker.renko()](#ticker.renko), [ticker.linebreak()](#ticker.linebreak), [ticker.kagi()](#ticker.kagi), [ticker.pointfigure()](#ticker.pointfigure)  



---

## ticker.inherit()

2 overloads

Constructs a ticker ID for the specified `symbol` with additional parameters inherited from the ticker ID passed into the function call, allowing the script to request a symbol's data using the same modifiers that the `from_tickerid` has, including extended session, dividend adjustment, currency conversion, non-standard chart types, back-adjustment, settlement-as-close, etc.

Syntax & Overloads

[```\\
ticker.inherit(from_tickerid, symbol) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.inherit-0) [```\\
ticker.inherit(from_tickerid, symbol) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.inherit-1)

Arguments

from_tickerid (simple string) The ticker ID to inherit modifiers from.

symbol (simple string) The symbol to construct the new ticker ID for.

Example

```
//@version=6
indicator("ticker.inherit")

//@variable A "NASDAQ:AAPL" ticker ID with Extender Hours enabled.
tickerExtHours = ticker.new("NASDAQ", "AAPL", session.extended)
//@variable A Heikin Ashi ticker ID for "NASDAQ:AAPL" with Extended Hours enabled.
HAtickerExtHours = ticker.heikinashi(tickerExtHours)
//@variable The "NASDAQ:MSFT" symbol with no modifiers.
testSymbol = "NASDAQ:MSFT"
//@variable A ticker ID for "NASDAQ:MSFT" with inherited Heikin Ashi and Extended Hours modifiers.
testSymbolHAtickerExtHours = ticker.inherit(HAtickerExtHours, testSymbol)

//@variable The `close` price requested using "NASDAQ:MSFT" with inherited modifiers.
secData = request.security(testSymbolHAtickerExtHours, "60", close, ignore_invalid_symbol = true)
//@variable The `close` price requested using "NASDAQ:MSFT" without modifiers.
compareData = request.security(testSymbol, "60", close, ignore_invalid_symbol = true)

plot(secData, color = color.green)
plot(compareData)
```

Remarks

If the constructed ticker ID inherits a modifier that doesn't apply to the symbol (e.g., if the `from_tickerid` has Extended Hours enabled, but no such option is available for the `symbol`), the script will ignore the modifier when requesting data using the ID.

### See also

Related terms: [ticker.heikinashi](#ticker.heikinashi), [ticker.kagi](#ticker.kagi), [ticker.linebreak](#ticker.linebreak), [ticker.modify](#ticker.modify), [ticker.new](#ticker.new), [ticker.pointfigure](#ticker.pointfigure), [ticker.renko](#ticker.renko), [ticker.standard](#ticker.standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  



---

## ticker.kagi()

4 overloads

Creates a ticker identifier for requesting Kagi values.

Syntax & Overloads

[```\\
ticker.kagi(symbol, reversal) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.kagi-0) [```\\
ticker.kagi(symbol, reversal) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.kagi-1) [```\\
ticker.kagi(symbol, param, style) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.kagi-2) [```\\
ticker.kagi(symbol, param, style) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.kagi-3)

Arguments

symbol (simple string) Symbol ticker identifier.

reversal (simple int/float) Reversal amount (absolute price value).

Example

```
//@version=6
indicator("ticker.kagi", overlay=true)
kagi_tickerid = ticker.kagi(syminfo.tickerid, 3)
kagi_close = request.security(kagi_tickerid, timeframe.period, close)
plot(kagi_close)
```

Returns

String value of ticker id, that can be supplied to [request.security()](request.md#request.security) function.

### See also

Related terms: [ticker.heikinashi](#ticker.heikinashi), [ticker.inherit](#ticker.inherit), [ticker.linebreak](#ticker.linebreak), [ticker.modify](#ticker.modify), [ticker.new](#ticker.new), [ticker.pointfigure](#ticker.pointfigure), [ticker.renko](#ticker.renko), [ticker.standard](#ticker.standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Non-standard charts data 2](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [request.security()](request.md#request.security), [ticker.heikinashi()](#ticker.heikinashi), [ticker.renko()](#ticker.renko), [ticker.linebreak()](#ticker.linebreak), [ticker.pointfigure()](#ticker.pointfigure)  



---

## ticker.linebreak()

2 overloads

Creates a ticker identifier for requesting Line Break values.

Syntax & Overloads

[```\\
ticker.linebreak(symbol, number_of_lines) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.linebreak-0) [```\\
ticker.linebreak(symbol, number_of_lines) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.linebreak-1)

Arguments

symbol (simple string) Symbol ticker identifier.

number_of_lines (simple int) Number of line.

Example

```
//@version=6
indicator("ticker.linebreak", overlay=true)
linebreak_tickerid = ticker.linebreak(syminfo.tickerid, 3)
linebreak_close = request.security(linebreak_tickerid, timeframe.period, close)
plot(linebreak_close)
```

Returns

String value of ticker id, that can be supplied to [request.security()](request.md#request.security) function.

### See also

Related terms: [ticker.heikinashi](#ticker.heikinashi), [ticker.inherit](#ticker.inherit), [ticker.kagi](#ticker.kagi), [ticker.modify](#ticker.modify), [ticker.new](#ticker.new), [ticker.pointfigure](#ticker.pointfigure), [ticker.renko](#ticker.renko), [ticker.standard](#ticker.standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Non-standard charts data 2](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [request.security()](request.md#request.security), [ticker.heikinashi()](#ticker.heikinashi), [ticker.renko()](#ticker.renko), [ticker.kagi()](#ticker.kagi), [ticker.pointfigure()](#ticker.pointfigure)  



---

## ticker.modify()

2 overloads

Creates a ticker identifier for requesting additional data for the script.

Syntax & Overloads

[```\\
ticker.modify(tickerid, session, adjustment, backadjustment, settlement_as_close) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.modify-0) [```\\
ticker.modify(tickerid, session, adjustment, backadjustment, settlement_as_close) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.modify-1)

Arguments

tickerid (simple string) Symbol name with exchange prefix, e.g. 'BATS:MSFT', 'NASDAQ:MSFT' or tickerid with session and adjustment from the [ticker.new()](#ticker.new) function.

session (simple string) Session type. Optional argument. Possible values: [session.regular](https://www.tradingview.com/pine-script-reference/v6/#const_session.regular), [session.extended](https://www.tradingview.com/pine-script-reference/v6/#const_session.extended). Session type of the current chart is [syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session). If session is not given, then [syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session) value is used.

adjustment (simple string) Adjustment type. Optional argument. Possible values: [adjustment.none](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.none), [adjustment.splits](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.splits), [adjustment.dividends](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.dividends). If adjustment is not given, then default adjustment value is used (can be different depending on particular instrument).

backadjustment (simple backadjustment) Specifies whether past contract data on continuous futures symbols is back-adjusted. This setting only affects the data from symbols with this option available on their charts. Optional. The default is [backadjustment.inherit](https://www.tradingview.com/pine-script-reference/v6/#var_backadjustment.inherit), meaning that the modified ticker ID inherits the setting from the ticker ID passed to the `tickerid` parameter, or it inherits the symbol's default if the `tickerid` does not specify this setting. Possible values: [backadjustment.inherit](https://www.tradingview.com/pine-script-reference/v6/#var_backadjustment.inherit), [backadjustment.on](https://www.tradingview.com/pine-script-reference/v6/#var_backadjustment.on), [backadjustment.off](https://www.tradingview.com/pine-script-reference/v6/#var_backadjustment.off).

settlement_as_close (simple settlement) Specifies whether a futures symbol's [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) value represents the actual closing price or the settlement price on "1D" and higher timeframes. This setting only affects the data from symbols with this option available on their charts. Optional. The default is [settlement_as_close.inherit](https://www.tradingview.com/pine-script-reference/v6/#var_settlement_as_close.inherit), meaning that the modified ticker ID inherits the setting from the `tickerid` passed into the function, or it inherits the chart symbol's default if the `tickerid` does not specify this setting. Possible values: [settlement_as_close.inherit](https://www.tradingview.com/pine-script-reference/v6/#var_settlement_as_close.inherit), [settlement_as_close.on](https://www.tradingview.com/pine-script-reference/v6/#var_settlement_as_close.on), [settlement_as_close.off](https://www.tradingview.com/pine-script-reference/v6/#var_settlement_as_close.off).

Example

```
//@version=6
indicator("ticker_modify", overlay=true)
t1 = ticker.new(syminfo.prefix, syminfo.ticker, session.regular, adjustment.splits)
c1 = request.security(t1, "D", close)
t2 = ticker.modify(t1, session.extended)
c2 = request.security(t2, "2D", close)
plot(c1)
plot(c2)
```

Returns

String value of ticker id, that can be supplied to [request.security()](request.md#request.security) function.

### See also

Related terms: [ticker.heikinashi](#ticker.heikinashi), [ticker.inherit](#ticker.inherit), [ticker.kagi](#ticker.kagi), [ticker.linebreak](#ticker.linebreak), [ticker.new](#ticker.new), [ticker.pointfigure](#ticker.pointfigure), [ticker.renko](#ticker.renko), [ticker.standard](#ticker.standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session), [session.extended](https://www.tradingview.com/pine-script-reference/v6/#const_session.extended), [session.regular](https://www.tradingview.com/pine-script-reference/v6/#const_session.regular), [ticker.heikinashi()](#ticker.heikinashi), [adjustment.none](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.none), [adjustment.splits](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.splits), [adjustment.dividends](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.dividends), [backadjustment.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.inherit), [backadjustment.on](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.on), [backadjustment.off](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.off), [settlement_as_close.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.inherit), [settlement_as_close.on](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.on), [settlement_as_close.off](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.off)  



---

## ticker.new()

2 overloads

Creates a ticker identifier for requesting additional data for the script.

Syntax & Overloads

[```\\
ticker.new(prefix, ticker, session, adjustment, backadjustment, settlement_as_close) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.new-0) [```\\
ticker.new(prefix, ticker, session, adjustment, backadjustment, settlement_as_close) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.new-1)

Arguments

prefix (simple string) Exchange prefix. For example: 'BATS', 'NYSE', 'NASDAQ'. Exchange prefix of main series is [syminfo.prefix](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.prefix).

ticker (simple string) Ticker name. For example 'AAPL', 'MSFT', 'EURUSD'. Ticker name of the main series is [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker).

session (simple string) Session type. Optional argument. Possible values: [session.regular](https://www.tradingview.com/pine-script-reference/v6/#const_session.regular), [session.extended](https://www.tradingview.com/pine-script-reference/v6/#const_session.extended). Session type of the current chart is [syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session). If session is not given, then [syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session) value is used.

adjustment (simple string) Adjustment type. Optional argument. Possible values: [adjustment.none](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.none), [adjustment.splits](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.splits), [adjustment.dividends](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.dividends). If adjustment is not given, then default adjustment value is used (can be different depending on particular instrument).

backadjustment (simple backadjustment) Specifies whether past contract data on continuous futures symbols is back-adjusted. This setting only affects the data from symbols with this option available on their charts. Optional. The default is [backadjustment.inherit](https://www.tradingview.com/pine-script-reference/v6/#var_backadjustment.inherit), meaning that the new ticker ID inherits the symbol's default setting. Possible values: [backadjustment.inherit](https://www.tradingview.com/pine-script-reference/v6/#var_backadjustment.inherit), [backadjustment.on](https://www.tradingview.com/pine-script-reference/v6/#var_backadjustment.on), [backadjustment.off](https://www.tradingview.com/pine-script-reference/v6/#var_backadjustment.off).

settlement_as_close (simple settlement) Specifies whether a futures symbol's [close](https://www.tradingview.com/pine-script-reference/v6/#var_close) value represents the actual closing price or the settlement price on "1D" and higher timeframes. This setting only affects the data from symbols with this option available on their charts. Optional. The default is [settlement_as_close.inherit](https://www.tradingview.com/pine-script-reference/v6/#var_settlement_as_close.inherit), meaning that the new ticker ID inherits the chart symbol's default setting. Possible values: [settlement_as_close.inherit](https://www.tradingview.com/pine-script-reference/v6/#var_settlement_as_close.inherit), [settlement_as_close.on](https://www.tradingview.com/pine-script-reference/v6/#var_settlement_as_close.on), [settlement_as_close.off](https://www.tradingview.com/pine-script-reference/v6/#var_settlement_as_close.off).

Example

```
//@version=6
indicator("ticker.new", overlay=true)
t = ticker.new(syminfo.prefix, syminfo.ticker, session.regular, adjustment.splits)
t2 = ticker.heikinashi(t)
c = request.security(t2, timeframe.period, low, barmerge.gaps_on)
plot(c, style=plot.style_linebr)
```

Returns

String value of ticker id, that can be supplied to [request.security()](request.md#request.security) function.

Remarks

You may use return value of [ticker.new()](#ticker.new) function as input argument for [ticker.heikinashi()](#ticker.heikinashi), [ticker.renko()](#ticker.renko), [ticker.linebreak()](#ticker.linebreak), [ticker.kagi()](#ticker.kagi), [ticker.pointfigure()](#ticker.pointfigure) functions.

### See also

Related terms: [ticker.heikinashi](#ticker.heikinashi), [ticker.inherit](#ticker.inherit), [ticker.kagi](#ticker.kagi), [ticker.linebreak](#ticker.linebreak), [ticker.modify](#ticker.modify), [ticker.pointfigure](#ticker.pointfigure), [ticker.renko](#ticker.renko), [ticker.standard](#ticker.standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Non-standard charts data 3](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 5](../user manual/concepts/sessions.md) | [FAQ 6](../user manual/faq/general.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 8](../user manual/release_notes/release_notes.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session), [session.extended](https://www.tradingview.com/pine-script-reference/v6/#const_session.extended), [session.regular](https://www.tradingview.com/pine-script-reference/v6/#const_session.regular), [ticker.heikinashi()](#ticker.heikinashi), [adjustment.none](https://www.tradingview.com/pine-script-reference/v6/#var_adjustment.none), [adjustment.splits](https://www.tradingview.com/pine-script-reference/v6/#var_adjustment.splits), [adjustment.dividends](https://www.tradingview.com/pine-script-reference/v6/#var_adjustment.dividends), [backadjustment.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.inherit), [backadjustment.on](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.on), [backadjustment.off](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.off), [settlement_as_close.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.inherit), [settlement_as_close.on](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.on), [settlement_as_close.off](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.off)  



---

## ticker.pointfigure()

2 overloads

Creates a ticker identifier for requesting Point & Figure values.

Syntax & Overloads

[```\\
ticker.pointfigure(symbol, source, style, param, reversal) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.pointfigure-0) [```\\
ticker.pointfigure(symbol, source, style, param, reversal) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.pointfigure-1)

Arguments

symbol (simple string) Symbol ticker identifier.

source (simple string) The source for calculating Point & Figure. Possible values are: 'hl', 'close'.

style (simple string) Specifies the ticker's box size assignment method. Possible values: "ATR" for Average True Range sizing, "Traditional" to use a fixed size, or "PercentageLTP" to use a percentage of the last trading price.

param (simple int/float) Represents the ticker's "ATR length" value if the `style` value is "ATR", "Box size" value if the `style` is "Traditional", or "Percentage" value if the `style` is "PercentageLTP".

reversal (simple int) Reversal amount.

Example

```
//@version=6
indicator("ticker.pointfigure", overlay=true)
pnf_tickerid = ticker.pointfigure(syminfo.tickerid, "hl", "Traditional", 1, 3)
pnf_close = request.security(pnf_tickerid, timeframe.period, close)
plot(pnf_close)
```

Returns

String value of ticker id, that can be supplied to [request.security()](request.md#request.security) function.

### See also

Related terms: [ticker.heikinashi](#ticker.heikinashi), [ticker.inherit](#ticker.inherit), [ticker.kagi](#ticker.kagi), [ticker.linebreak](#ticker.linebreak), [ticker.modify](#ticker.modify), [ticker.new](#ticker.new), [ticker.renko](#ticker.renko), [ticker.standard](#ticker.standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Non-standard charts data 2](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [request.security()](request.md#request.security), [ticker.heikinashi()](#ticker.heikinashi), [ticker.renko()](#ticker.renko), [ticker.linebreak()](#ticker.linebreak), [ticker.kagi()](#ticker.kagi)  



---

## ticker.renko()

2 overloads

Creates a ticker identifier for requesting Renko values.

Syntax & Overloads

[```\\
ticker.renko(symbol, style, param, request_wicks, source) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.renko-0) [```\\
ticker.renko(symbol, style, param, request_wicks, source) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.renko-1)

Arguments

symbol (simple string) Symbol ticker identifier.

style (simple string) Specifies the ticker's box size assignment method. Possible values: "ATR" for Average True Range sizing, "Traditional" to use a fixed size, or "PercentageLTP" to use a percentage of the last trading price.

param (simple int/float) Represents the ticker's "ATR length" value if the `style` value is "ATR", "Box size" value if the `style` is "Traditional", or "Percentage" value if the `style` is "PercentageLTP".

request_wicks (simple bool) Specifies if wick values are returned for Renko bricks. When [true](https://www.tradingview.com/pine-script-reference/v6/#const_true), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) values requested from a symbol using the ticker formed by this function will include wick values when they are present. When [false](https://www.tradingview.com/pine-script-reference/v6/#const_false), [high](https://www.tradingview.com/pine-script-reference/v6/#var_high) and [low](https://www.tradingview.com/pine-script-reference/v6/#var_low) will always be equal to either [open](https://www.tradingview.com/pine-script-reference/v6/#var_open) or [close](https://www.tradingview.com/pine-script-reference/v6/#var_close). Optional. The default is [false](https://www.tradingview.com/pine-script-reference/v6/#const_false). A detailed explanation of how Renko wicks are calculated can be found in our [Help Center](https://www.tradingview.com/support/solutions/43000481040-what-do-renko-wicks-mean/).

source (simple string) The source used to calculate bricks. Optional. Possible values: "Close", "OHLC". The default is "Close".

Example

```
//@version=6
indicator("ticker.renko", overlay=true)
renko_tickerid = ticker.renko(syminfo.tickerid, "ATR", 10)
renko_close = request.security(renko_tickerid, timeframe.period, close)
plot(renko_close)
```

Example

```
//@version=6
indicator("Renko candles", overlay=false)
renko_tickerid = ticker.renko(syminfo.tickerid, "ATR", 10)
[renko_open, renko_high, renko_low, renko_close] = request.security(renko_tickerid, timeframe.period, [open, high, low, close])
plotcandle(renko_open, renko_high, renko_low, renko_close, color = renko_close > renko_open ? color.green : color.red)
```

Returns

String value of ticker id, that can be supplied to [request.security()](request.md#request.security) function.

### See also

Related terms: [ticker.heikinashi](#ticker.heikinashi), [ticker.inherit](#ticker.inherit), [ticker.kagi](#ticker.kagi), [ticker.linebreak](#ticker.linebreak), [ticker.modify](#ticker.modify), [ticker.new](#ticker.new), [ticker.pointfigure](#ticker.pointfigure), [ticker.standard](#ticker.standard)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Non-standard charts data 2](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [request.security()](request.md#request.security), [ticker.heikinashi()](#ticker.heikinashi), [ticker.linebreak()](#ticker.linebreak), [ticker.kagi()](#ticker.kagi), [ticker.pointfigure()](#ticker.pointfigure)  



---

## ticker.standard()

2 overloads

Creates a ticker to request data from a standard chart that is unaffected by modifiers like extended session, dividend adjustment, currency conversion, and the calculations of non-standard chart types: Heikin Ashi, Renko, etc. Among other things, this makes it possible to retrieve standard chart values when the script is running on a non-standard chart.

Syntax & Overloads

[```\\
ticker.standard(symbol) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.standard-0) [```\\
ticker.standard(symbol) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_ticker.standard-1)

Arguments

symbol (simple string) A ticker ID to be converted into its standard form. Optional. The default is [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid).

Example

```
//@version=6
indicator("ticker.standard", overlay = true)
// This script should be run on a non-standard chart such as HA, Renko...

// Requests data from the chart type the script is running on.
chartTypeValue = request.security(syminfo.tickerid, "1D", close)

// Request data from the standard chart type, regardless of the chart type the script is running on.
standardChartValue = request.security(ticker.standard(syminfo.tickerid), "1D", close)

// This will not use a standard ticker ID because the `symbol` argument contains only the ticker — not the prefix (exchange).
standardChartValue2 = request.security(ticker.standard(syminfo.ticker), "1D", close)

plot(chartTypeValue)
plot(standardChartValue, color = color.green)
```

Returns

A string representing the ticker of a standard chart in the "prefix:ticker" format. If the `symbol` argument does not contain the prefix and ticker information, the function returns the supplied argument as is.

### See also

Related terms: [ticker.heikinashi](#ticker.heikinashi), [ticker.inherit](#ticker.inherit), [ticker.kagi](#ticker.kagi), [ticker.linebreak](#ticker.linebreak), [ticker.modify](#ticker.modify), [ticker.new](#ticker.new), [ticker.pointfigure](#ticker.pointfigure), [ticker.renko](#ticker.renko)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strings 4](../user manual/concepts/strings.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Debugging 6](../user manual/writing_scripts/debugging.md)  

References: [request.security()](request.md#request.security)  



---
