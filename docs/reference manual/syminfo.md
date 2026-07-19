# Syminfo

## syminfo.basecurrency

Returns a string containing the code representing the symbol's base currency (i.e., the traded currency or coin) if the instrument is a Forex or Crypto pair or a derivative based on such a pair. Otherwise, it returns an empty string. For example, this variable returns "EUR" for "EURJPY", "BTC" for "BTCUSDT", "CAD" for "CME:6C1!", and "" for "NASDAQ:AAPL".

Type

simple string

### See also

Related terms: [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry), [syminfo.isin](#syminfo.isin)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Functions 3](../user manual/faq/functions.md) | [Built-ins 4](../user manual/language/built_ins.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [syminfo.currency](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.currency), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker)  



---

## syminfo.country

Returns the two-letter code of the country where the symbol is traded, in the [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) format, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the exchange is not directly tied to a specific country. For example, on "NASDAQ:AAPL" it will return "US", on "LSE:AAPL" it will return "GB", and on "BITSTAMP:BTCUSD it will return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry), [syminfo.isin](#syminfo.isin)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  



---

## syminfo.currency

Returns a string containing the code representing the currency of the symbol's prices. For example, this variable returns "USD" for "NASDAQ:AAPL" and "JPY" for "EURJPY".

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry), [syminfo.isin](#syminfo.isin)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Strings 5](../user manual/concepts/strings.md) | [Functions 6](../user manual/faq/functions.md) | [Built-ins 7](../user manual/language/built_ins.md) | [Declaration statements 8](../user manual/language/declaration_statements.md) | [Type system 9](../user manual/language/type_system.md) | [Release notes 10](../user manual/release_notes/release_notes.md)  

References: [syminfo.basecurrency](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.basecurrency), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [currency.USD](https://www.tradingview.com/pine-script-reference/v6/#const_currency.USD), [currency.EUR](https://www.tradingview.com/pine-script-reference/v6/#const_currency.EUR)  



---

## syminfo.current_contract

The ticker identifier of the underlying contract, if the current symbol is a continuous futures contract; [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) otherwise.

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry), [syminfo.isin](#syminfo.isin)  

References: [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.description](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.description)  



---

## syminfo.description

Description for the current symbol.

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry), [syminfo.isin](#syminfo.isin)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Built-ins 4](../user manual/language/built_ins.md) | [Release notes 5](../user manual/release_notes/release_notes.md)  

References: [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.prefix](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.prefix)  



---

## syminfo.employees

The number of employees the company has.

Type

simple int

Example

```
//@version=6
indicator("syminfo simple")
//@variable A table containing information about a company's employees, shareholders, and shares.
var result_table = table.new(position = position.top_right, columns = 2, rows = 5, border_width = 1)
if barstate.islastconfirmedhistory
    // Add header cells
    table.cell(table_id = result_table, column = 0, row = 0, text = "name")
    table.cell(table_id = result_table, column = 1, row = 0, text = "value")
    // Add employee info cells.
    table.cell(table_id = result_table, column = 0, row = 1, text = "employees")
    table.cell(table_id = result_table, column = 1, row = 1, text = str.tostring(syminfo.employees))
    // Add shareholder cells.
    table.cell(table_id = result_table, column = 0, row = 2, text = "shareholders")
    table.cell(table_id = result_table, column = 1, row = 2, text = str.tostring(syminfo.shareholders))
    // Add float shares outstanding cells.
    table.cell(table_id = result_table, column = 0, row = 3, text = "shares_outstanding_float")
    table.cell(table_id = result_table, column = 1, row = 3, text = str.tostring(syminfo.shares_outstanding_float))
    // Add total shares outstanding cells.
    table.cell(table_id = result_table, column = 0, row = 4, text = "shares_outstanding_total")
    table.cell(table_id = result_table, column = 1, row = 4, text = str.tostring(syminfo.shares_outstanding_total))
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry), [syminfo.isin](#syminfo.isin)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [syminfo.shareholders](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shareholders), [syminfo.shares_outstanding_float](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shares_outstanding_float), [syminfo.shares_outstanding_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shares_outstanding_total)  



---

## syminfo.expiration_date

A UNIX timestamp representing the start of the last day of the current futures contract. This variable is only compatible with non-continuous futures symbols. On other symbols, it returns [na](https://www.tradingview.com/pine-script-reference/v6/#var_na).

Type

simple int

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.industry](#syminfo.industry), [syminfo.isin](#syminfo.isin)  



---

## syminfo.industry

Returns the industry of the symbol, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the symbol has no industry. Example: "Internet Software/Services", "Packaged software", "Integrated Oil", "Motor Vehicles", etc. These are the same values one can see in the chart's "Symbol info" window.

Type

simple string

Remarks

A sector is a broad section of the economy. An industry is a narrower classification. NASDAQ:CAT (Caterpillar, Inc.) for example, belongs to the "Producer Manufacturing" sector and the "Trucks/Construction/Farm Machinery" industry.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.isin](#syminfo.isin)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  



---

## syminfo.isin

Holds a string representing a symbol's associated International Securities Identification Number (ISIN), or an empty string if there is no ISIN information available for the symbol. An ISIN is a 12-character alphanumeric code that uniquely identifies a security globally. Unlike ticker symbols, which can vary across exchanges, the ISIN for a security is consistent across exchanges. As such, programmers can use the ISIN to identify an underlying financial instrument, regardless of the exchange or the symbol name listed by an exchange.

For example, the ISIN associated with NASDAQ:AAPL and GETTEX:APC is US0378331005, because both symbols refer to the common stock from Apple Inc. In contrast, the ISIN for TSX:AAPL is CA03785Y1007, because the symbol refers to a different instrument: the Apple Inc. Canadian Depositary Receipt (CDR).

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.description](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.description)  



---

## syminfo.main_tickerid

A ticker identifier representing the current chart's symbol. The value contains an exchange prefix and a symbol name, separated by a colon (e.g., "NASDAQ:AAPL"). It can also include information about data modifications such as dividend adjustment, non-standard chart type, currency conversion, etc. Unlike [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), this variable's value does not change when used in the `expression` argument of a `request.*()` function call.

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md)  

References: [ticker.new()](ticker.md#ticker.new), [timeframe.main_period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.main_period), [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period), [timeframe.multiplier](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.multiplier), [syminfo.root](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.root)  



---

## syminfo.mincontract

The smallest amount of the current symbol that can be traded. This limit is set by the exchange. For cryptocurrencies, it is often less than 1 token. For most other types of asset, it is often 1.

Type

simple float

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Built-ins 3](../user manual/language/built_ins.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick), [syminfo.pointvalue](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.pointvalue)  



---

## syminfo.minmove

Returns a whole number used to calculate the smallest increment between a symbol's price movements ( [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick)). It is the numerator in the [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick) formula: `syminfo.minmove / syminfo.pricescale = syminfo.mintick`.

Type

simple int

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [ticker.new()](ticker.md#ticker.new), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period), [timeframe.multiplier](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.multiplier), [syminfo.root](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.root)  



---

## syminfo.mintick

Min tick value for the current symbol.

Type

simple float

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Functions 5](../user manual/faq/functions.md) | [Strategies 6](../user manual/faq/strategies.md) | [Times, dates, and sessions 7](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 8](../user manual/language/built_ins.md) | [Release notes 9](../user manual/release_notes/release_notes.md) | [Plots 10](../user manual/visuals/plots.md)  

References: [syminfo.pointvalue](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.pointvalue), [syminfo.mincontract](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mincontract)  



---

## syminfo.pointvalue

The chart price of a security multiplied by the point value equals the actual price of the traded security.

For all types of security except futures, the point value is usually equal to 1 and can therefore be ignored. For futures, the prices shown on the chart are either the cost of a single futures contract, in which case the point value is 1, or the price of a single unit of the underlying commodity, in which case the point value represents the number of units included in a single contract.

For example, the price of the "COMEX:GC1!" gold futures chart reflects the price of a single troy ounce of gold. However, a single GC futures contract comprises 100 troy ounces, as defined by the COMEX exchange. So when the price on the "GC1!" chart is 2000 USD, a single contract costs 2000 USD \* 100 troy ounces = 200,000 USD. This calculation is important in backtesting, because the strategy engine takes the point value into account, and does not open a position if there is not enough capital.

The point value is also displayed in the Security Info window for a given asset.

Type

simple float

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Strategies 3](../user manual/concepts/strategies.md) | [Strategies 4](../user manual/faq/strategies.md) | [Built-ins 5](../user manual/language/built_ins.md)  

References: [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick), [syminfo.mincontract](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mincontract)  



---

## syminfo.prefix()

2 overloads

Returns exchange prefix of the `symbol`, e.g. "NASDAQ".

Syntax & Overloads

[```\\
syminfo.prefix(symbol) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_syminfo.prefix-0) [```\\
syminfo.prefix(symbol) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_syminfo.prefix-1)

Arguments

symbol (simple string) Symbol. Note that the symbol should be passed with a prefix. For example: "NASDAQ:AAPL" instead of "AAPL".

Example

```
//@version=6
indicator("syminfo.prefix fun", overlay=true)
i_sym = input.symbol("NASDAQ:AAPL")
pref = syminfo.prefix(i_sym)
tick = syminfo.ticker(i_sym)
t = ticker.new(pref, tick, session.extended)
s = request.security(t, "1D", close)
plot(s)
```

Returns

Returns exchange prefix of the `symbol`, e.g. "NASDAQ".

Remarks

The result of the function is used in the [ticker.new()](ticker.md#ticker.new)/ [ticker.modify()](ticker.md#ticker.modify) and [request.security()](request.md#request.security).

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Non-standard charts data 5](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Time 9](built_in_variables.md#time) | [Time 10](built_in_variables.md#time) | [FAQ 11](../user manual/faq/general.md) | [FAQ 12](../user manual/faq/general.md) | [Built-ins 13](../user manual/language/built_ins.md) | [Built-ins 14](../user manual/language/built_ins.md) | [Release notes 15](../user manual/release_notes/release_notes.md) | [Release notes 16](../user manual/release_notes/release_notes.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.prefix](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.prefix), [syminfo.ticker()](#syminfo.ticker), [ticker.new()](ticker.md#ticker.new)  



---

## syminfo.prefix

Prefix of current symbol name (i.e. for 'CME_EOD:TICKER' prefix is 'CME_EOD').

Type

simple string

Example

```
//@version=6
indicator("syminfo.prefix")

// If current chart symbol is 'BATS:MSFT' then syminfo.prefix is 'BATS'.
if barstate.islastconfirmedhistory
    label.new(bar_index, high, text=syminfo.prefix)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Non-standard charts data 5](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Time 9](built_in_variables.md#time) | [Time 10](built_in_variables.md#time) | [FAQ 11](../user manual/faq/general.md) | [FAQ 12](../user manual/faq/general.md) | [Built-ins 13](../user manual/language/built_ins.md) | [Built-ins 14](../user manual/language/built_ins.md) | [Release notes 15](../user manual/release_notes/release_notes.md) | [Release notes 16](../user manual/release_notes/release_notes.md)  

References: [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid)  



---

## syminfo.pricescale

Returns a whole number used to calculate the smallest increment between a symbol's price movements ( [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick)). It is the denominator in the [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick) formula: `syminfo.minmove / syminfo.pricescale = syminfo.mintick`.

Type

simple int

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [ticker.new()](ticker.md#ticker.new), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period), [timeframe.multiplier](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.multiplier), [syminfo.root](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.root)  



---

## syminfo.recommendations_buy

The number of analysts who gave the current symbol a "Buy" rating.

Type

series int

Example

```
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color = #000000)
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    // Add header cells.
    table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color = #000000, text_size = size.large)
    table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color = #000000, text_size = size.large)
    table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color = #000000, text_size = size.large)
    table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color = #000000, text_size = size.large)
    // Recommendation strings
    string startDate         = str.format_time(syminfo.recommendations_date, "yyyy-MM-dd")
    string endDate           = str.format_time(YTD, "yyyy-MM-dd")
    string buyRatings        = str.tostring(syminfo.recommendations_buy)
    string strongBuyRatings  = str.tostring(syminfo.recommendations_buy_strong)
    string sellRatings       = str.tostring(syminfo.recommendations_sell)
    string strongSellRatings = str.tostring(syminfo.recommendations_sell_strong)
    string holdRatings       = str.tostring(syminfo.recommendations_hold)
    string totalRatings      = str.tostring(syminfo.recommendations_total)
    // Add value cells
    table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color = #000000, text_size = size.large)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.recommendations_buy_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy_strong), [syminfo.recommendations_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_date), [syminfo.recommendations_hold](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_hold), [syminfo.recommendations_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_total), [syminfo.recommendations_sell](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell), [syminfo.recommendations_sell_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell_strong)  



---

## syminfo.recommendations_buy_strong

The number of analysts who gave the current symbol a "Strong Buy" rating.

Type

series int

Example

```
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color = #000000)
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    // Add header cells.
    table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color = #000000, text_size = size.large)
    table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color = #000000, text_size = size.large)
    table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color = #000000, text_size = size.large)
    table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color = #000000, text_size = size.large)
    // Recommendation strings
    string startDate         = str.format_time(syminfo.recommendations_date, "yyyy-MM-dd")
    string endDate           = str.format_time(YTD, "yyyy-MM-dd")
    string buyRatings        = str.tostring(syminfo.recommendations_buy)
    string strongBuyRatings  = str.tostring(syminfo.recommendations_buy_strong)
    string sellRatings       = str.tostring(syminfo.recommendations_sell)
    string strongSellRatings = str.tostring(syminfo.recommendations_sell_strong)
    string holdRatings       = str.tostring(syminfo.recommendations_hold)
    string totalRatings      = str.tostring(syminfo.recommendations_total)
    // Add value cells
    table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color = #000000, text_size = size.large)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.recommendations_buy](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy), [syminfo.recommendations_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_date), [syminfo.recommendations_hold](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_hold), [syminfo.recommendations_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_total), [syminfo.recommendations_sell](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell), [syminfo.recommendations_sell_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell_strong)  



---

## syminfo.recommendations_date

The starting date of the last set of recommendations for the current symbol.

Type

series int

Example

```
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color = #000000)
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    // Add header cells.
    table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color = #000000, text_size = size.large)
    table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color = #000000, text_size = size.large)
    table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color = #000000, text_size = size.large)
    table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color = #000000, text_size = size.large)
    // Recommendation strings
    string startDate         = str.format_time(syminfo.recommendations_date, "yyyy-MM-dd")
    string endDate           = str.format_time(YTD, "yyyy-MM-dd")
    string buyRatings        = str.tostring(syminfo.recommendations_buy)
    string strongBuyRatings  = str.tostring(syminfo.recommendations_buy_strong)
    string sellRatings       = str.tostring(syminfo.recommendations_sell)
    string strongSellRatings = str.tostring(syminfo.recommendations_sell_strong)
    string holdRatings       = str.tostring(syminfo.recommendations_hold)
    string totalRatings      = str.tostring(syminfo.recommendations_total)
    // Add value cells
    table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color = #000000, text_size = size.large)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.recommendations_buy](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy), [syminfo.recommendations_buy_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy_strong), [syminfo.recommendations_hold](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_hold), [syminfo.recommendations_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_total), [syminfo.recommendations_sell](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell), [syminfo.recommendations_sell_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell_strong)  



---

## syminfo.recommendations_hold

The number of analysts who gave the current symbol a "Hold" rating.

Type

series int

Example

```
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color = #000000)
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    // Add header cells.
    table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color = #000000, text_size = size.large)
    table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color = #000000, text_size = size.large)
    table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color = #000000, text_size = size.large)
    table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color = #000000, text_size = size.large)
    // Recommendation strings
    string startDate         = str.format_time(syminfo.recommendations_date, "yyyy-MM-dd")
    string endDate           = str.format_time(YTD, "yyyy-MM-dd")
    string buyRatings        = str.tostring(syminfo.recommendations_buy)
    string strongBuyRatings  = str.tostring(syminfo.recommendations_buy_strong)
    string sellRatings       = str.tostring(syminfo.recommendations_sell)
    string strongSellRatings = str.tostring(syminfo.recommendations_sell_strong)
    string holdRatings       = str.tostring(syminfo.recommendations_hold)
    string totalRatings      = str.tostring(syminfo.recommendations_total)
    // Add value cells
    table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color = #000000, text_size = size.large)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.recommendations_buy](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy), [syminfo.recommendations_buy_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy_strong), [syminfo.recommendations_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_date), [syminfo.recommendations_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_total), [syminfo.recommendations_sell](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell), [syminfo.recommendations_sell_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell_strong)  



---

## syminfo.recommendations_sell

The number of analysts who gave the current symbol a "Sell" rating.

Type

series int

Example

```
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color = #000000)
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    // Add header cells.
    table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color = #000000, text_size = size.large)
    table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color = #000000, text_size = size.large)
    table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color = #000000, text_size = size.large)
    table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color = #000000, text_size = size.large)
    // Recommendation strings
    string startDate         = str.format_time(syminfo.recommendations_date, "yyyy-MM-dd")
    string endDate           = str.format_time(YTD, "yyyy-MM-dd")
    string buyRatings        = str.tostring(syminfo.recommendations_buy)
    string strongBuyRatings  = str.tostring(syminfo.recommendations_buy_strong)
    string sellRatings       = str.tostring(syminfo.recommendations_sell)
    string strongSellRatings = str.tostring(syminfo.recommendations_sell_strong)
    string holdRatings       = str.tostring(syminfo.recommendations_hold)
    string totalRatings      = str.tostring(syminfo.recommendations_total)
    // Add value cells
    table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color = #000000, text_size = size.large)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.recommendations_buy](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy), [syminfo.recommendations_buy_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy_strong), [syminfo.recommendations_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_date), [syminfo.recommendations_hold](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_hold), [syminfo.recommendations_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_total), [syminfo.recommendations_sell_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell_strong)  



---

## syminfo.recommendations_sell_strong

The number of analysts who gave the current symbol a "Strong Sell" rating.

Type

series int

Example

```
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color = #000000)
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    // Add header cells.
    table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color = #000000, text_size = size.large)
    table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color = #000000, text_size = size.large)
    table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color = #000000, text_size = size.large)
    table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color = #000000, text_size = size.large)
    // Recommendation strings
    string startDate         = str.format_time(syminfo.recommendations_date, "yyyy-MM-dd")
    string endDate           = str.format_time(YTD, "yyyy-MM-dd")
    string buyRatings        = str.tostring(syminfo.recommendations_buy)
    string strongBuyRatings  = str.tostring(syminfo.recommendations_buy_strong)
    string sellRatings       = str.tostring(syminfo.recommendations_sell)
    string strongSellRatings = str.tostring(syminfo.recommendations_sell_strong)
    string holdRatings       = str.tostring(syminfo.recommendations_hold)
    string totalRatings      = str.tostring(syminfo.recommendations_total)
    // Add value cells
    table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color = #000000, text_size = size.large)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.recommendations_buy](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy), [syminfo.recommendations_buy_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy_strong), [syminfo.recommendations_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_date), [syminfo.recommendations_hold](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_hold), [syminfo.recommendations_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_total), [syminfo.recommendations_sell](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell)  



---

## syminfo.recommendations_total

The total number of recommendations for the current symbol.

Type

series int

Example

```
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color = #000000)
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    // Add header cells.
    table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color = #000000, text_size = size.large)
    table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color = #000000, text_size = size.large)
    table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color = #000000, text_size = size.large)
    table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color = #000000, text_size = size.large)
    // Recommendation strings
    string startDate         = str.format_time(syminfo.recommendations_date, "yyyy-MM-dd")
    string endDate           = str.format_time(YTD, "yyyy-MM-dd")
    string buyRatings        = str.tostring(syminfo.recommendations_buy)
    string strongBuyRatings  = str.tostring(syminfo.recommendations_buy_strong)
    string sellRatings       = str.tostring(syminfo.recommendations_sell)
    string strongSellRatings = str.tostring(syminfo.recommendations_sell_strong)
    string holdRatings       = str.tostring(syminfo.recommendations_hold)
    string totalRatings      = str.tostring(syminfo.recommendations_total)
    // Add value cells
    table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color = #000000, text_size = size.large)
    table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color = #000000, text_size = size.large)
    table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime, text_color = #000000, text_size = size.large)
    table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color = #000000, text_size = size.large)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.recommendations_buy](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy), [syminfo.recommendations_buy_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_buy_strong), [syminfo.recommendations_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_date), [syminfo.recommendations_hold](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_hold), [syminfo.recommendations_sell](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell), [syminfo.recommendations_sell_strong](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.recommendations_sell_strong)  



---

## syminfo.root

Root for derivatives like futures contract. For other symbols returns the same value as [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker).

Type

simple string

Example

```
//@version=6
indicator("syminfo.root")

// If the current chart symbol is continuous futures ('ES1!'), it would display 'ES'.
if barstate.islastconfirmedhistory
    label.new(bar_index, high, syminfo.root)
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Built-ins 3](../user manual/language/built_ins.md)  

References: [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid)  



---

## syminfo.sector

Returns the sector of the symbol, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if the symbol has no sector. Example: "Electronic Technology", "Technology services", "Energy Minerals", "Consumer Durables", etc. These are the same values one can see in the chart's "Symbol info" window.

Type

simple string

Remarks

A sector is a broad section of the economy. An industry is a narrower classification. NASDAQ:CAT (Caterpillar, Inc.) for example, belongs to the "Producer Manufacturing" sector and the "Trucks/Construction/Farm Machinery" industry.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  



---

## syminfo.session

Session type of the chart main series. Possible values are [session.regular](https://www.tradingview.com/pine-script-reference/v6/#const_session.regular), [session.extended](https://www.tradingview.com/pine-script-reference/v6/#const_session.extended).

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Built-ins 4](../user manual/language/built_ins.md)  

References: [session.regular](https://www.tradingview.com/pine-script-reference/v6/#const_session.regular), [session.extended](https://www.tradingview.com/pine-script-reference/v6/#const_session.extended)  



---

## syminfo.shareholders

The number of shareholders the company has.

Type

simple int

Example

```
//@version=6
indicator("syminfo simple")
//@variable A table containing information about a company's employees, shareholders, and shares.
var result_table = table.new(position = position.top_right, columns = 2, rows = 5, border_width = 1)
if barstate.islastconfirmedhistory
    // Add header cells
    table.cell(table_id = result_table, column = 0, row = 0, text = "name")
    table.cell(table_id = result_table, column = 1, row = 0, text = "value")
    // Add employee info cells.
    table.cell(table_id = result_table, column = 0, row = 1, text = "employees")
    table.cell(table_id = result_table, column = 1, row = 1, text = str.tostring(syminfo.employees))
    // Add shareholder cells.
    table.cell(table_id = result_table, column = 0, row = 2, text = "shareholders")
    table.cell(table_id = result_table, column = 1, row = 2, text = str.tostring(syminfo.shareholders))
    // Add float shares outstanding cells.
    table.cell(table_id = result_table, column = 0, row = 3, text = "shares_outstanding_float")
    table.cell(table_id = result_table, column = 1, row = 3, text = str.tostring(syminfo.shares_outstanding_float))
    // Add total shares outstanding cells.
    table.cell(table_id = result_table, column = 0, row = 4, text = "shares_outstanding_total")
    table.cell(table_id = result_table, column = 1, row = 4, text = str.tostring(syminfo.shares_outstanding_total))
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [syminfo.employees](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.employees), [syminfo.shares_outstanding_float](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shares_outstanding_float), [syminfo.shares_outstanding_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shares_outstanding_total)  



---

## syminfo.shares_outstanding_float

The total number of shares outstanding a company has available, excluding any of its restricted shares.

Type

simple float

Example

```
//@version=6
indicator("syminfo simple")
//@variable A table containing information about a company's employees, shareholders, and shares.
var result_table = table.new(position = position.top_right, columns = 2, rows = 5, border_width = 1)
if barstate.islastconfirmedhistory
    // Add header cells
    table.cell(table_id = result_table, column = 0, row = 0, text = "name")
    table.cell(table_id = result_table, column = 1, row = 0, text = "value")
    // Add employee info cells.
    table.cell(table_id = result_table, column = 0, row = 1, text = "employees")
    table.cell(table_id = result_table, column = 1, row = 1, text = str.tostring(syminfo.employees))
    // Add shareholder cells.
    table.cell(table_id = result_table, column = 0, row = 2, text = "shareholders")
    table.cell(table_id = result_table, column = 1, row = 2, text = str.tostring(syminfo.shareholders))
    // Add float shares outstanding cells.
    table.cell(table_id = result_table, column = 0, row = 3, text = "shares_outstanding_float")
    table.cell(table_id = result_table, column = 1, row = 3, text = str.tostring(syminfo.shares_outstanding_float))
    // Add total shares outstanding cells.
    table.cell(table_id = result_table, column = 0, row = 4, text = "shares_outstanding_total")
    table.cell(table_id = result_table, column = 1, row = 4, text = str.tostring(syminfo.shares_outstanding_total))
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.employees](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.employees), [syminfo.shareholders](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shareholders), [syminfo.shares_outstanding_total](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shares_outstanding_total)  



---

## syminfo.shares_outstanding_total

The total number of shares outstanding a company has available, including restricted shares held by insiders, major shareholders, and employees.

Type

simple int

Example

```
//@version=6
indicator("syminfo simple")
//@variable A table containing information about a company's employees, shareholders, and shares.
var result_table = table.new(position = position.top_right, columns = 2, rows = 5, border_width = 1)
if barstate.islastconfirmedhistory
    // Add header cells
    table.cell(table_id = result_table, column = 0, row = 0, text = "name")
    table.cell(table_id = result_table, column = 1, row = 0, text = "value")
    // Add employee info cells.
    table.cell(table_id = result_table, column = 0, row = 1, text = "employees")
    table.cell(table_id = result_table, column = 1, row = 1, text = str.tostring(syminfo.employees))
    // Add shareholder cells.
    table.cell(table_id = result_table, column = 0, row = 2, text = "shareholders")
    table.cell(table_id = result_table, column = 1, row = 2, text = str.tostring(syminfo.shareholders))
    // Add float shares outstanding cells.
    table.cell(table_id = result_table, column = 0, row = 3, text = "shares_outstanding_float")
    table.cell(table_id = result_table, column = 1, row = 3, text = str.tostring(syminfo.shares_outstanding_float))
    // Add total shares outstanding cells.
    table.cell(table_id = result_table, column = 0, row = 4, text = "shares_outstanding_total")
    table.cell(table_id = result_table, column = 1, row = 4, text = str.tostring(syminfo.shares_outstanding_total))
```

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.employees](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.employees), [syminfo.shareholders](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shareholders), [syminfo.shares_outstanding_float](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.shares_outstanding_float)  



---

## syminfo.target_price_average

The average of the last yearly price targets for the symbol predicted by analysts.

Type

series float

Example

```
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    //@variable A line connecting the current `close` to the highest yearly price estimate.
    highLine = line.new(time, close, YTD, syminfo.target_price_high, color = color.green, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the lowest yearly price estimate.
    lowLine = line.new(time, close, YTD, syminfo.target_price_low, color = color.red, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the median yearly price estimate.
    medianLine = line.new(time, close, YTD, syminfo.target_price_median, color = color.gray, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the average yearly price estimate.
    averageLine = line.new(time, close, YTD, syminfo.target_price_average, color = color.orange, xloc = xloc.bar_time)
    // Fill the space between targets
    linefill.new(lowLine, medianLine, color.new(color.red, 90))
    linefill.new(medianLine, highLine, color.new(color.green, 90))
    // Create a label displaying the total number of analyst estimates.
    string estimatesText = str.format("Number of estimates: {0}", syminfo.target_price_estimates)
    label.new(bar_index, close, estimatesText, textcolor = color.white, size = size.large)
```

Remarks

If analysts supply the targets when the market is closed, the variable can return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) until the market opens.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.target_price_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_date), [syminfo.target_price_estimates](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_estimates), [syminfo.target_price_high](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_high), [syminfo.target_price_low](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_low), [syminfo.target_price_median](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_median)  



---

## syminfo.target_price_date

The starting date of the last price target prediction for the current symbol.

Type

series int

Example

```
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    //@variable A line connecting the current `close` to the highest yearly price estimate.
    highLine = line.new(time, close, YTD, syminfo.target_price_high, color = color.green, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the lowest yearly price estimate.
    lowLine = line.new(time, close, YTD, syminfo.target_price_low, color = color.red, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the median yearly price estimate.
    medianLine = line.new(time, close, YTD, syminfo.target_price_median, color = color.gray, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the average yearly price estimate.
    averageLine = line.new(time, close, YTD, syminfo.target_price_average, color = color.orange, xloc = xloc.bar_time)
    // Fill the space between targets
    linefill.new(lowLine, medianLine, color.new(color.red, 90))
    linefill.new(medianLine, highLine, color.new(color.green, 90))
    // Create a label displaying the total number of analyst estimates.
    string estimatesText = str.format("Number of estimates: {0}", syminfo.target_price_estimates)
    label.new(bar_index, close, estimatesText, textcolor = color.white, size = size.large)
```

Remarks

If analysts supply the targets when the market is closed, the variable can return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) until the market opens.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.target_price_average](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_average), [syminfo.target_price_estimates](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_estimates), [syminfo.target_price_high](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_high), [syminfo.target_price_low](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_low), [syminfo.target_price_median](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_median)  



---

## syminfo.target_price_estimates

The latest total number of price target predictions for the current symbol.

Type

series float

Example

```
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    //@variable A line connecting the current `close` to the highest yearly price estimate.
    highLine = line.new(time, close, YTD, syminfo.target_price_high, color = color.green, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the lowest yearly price estimate.
    lowLine = line.new(time, close, YTD, syminfo.target_price_low, color = color.red, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the median yearly price estimate.
    medianLine = line.new(time, close, YTD, syminfo.target_price_median, color = color.gray, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the average yearly price estimate.
    averageLine = line.new(time, close, YTD, syminfo.target_price_average, color = color.orange, xloc = xloc.bar_time)
    // Fill the space between targets
    linefill.new(lowLine, medianLine, color.new(color.red, 90))
    linefill.new(medianLine, highLine, color.new(color.green, 90))
    // Create a label displaying the total number of analyst estimates.
    string estimatesText = str.format("Number of estimates: {0}", syminfo.target_price_estimates)
    label.new(bar_index, close, estimatesText, textcolor = color.white, size = size.large)
```

Remarks

If analysts supply the targets when the market is closed, the variable can return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) until the market opens.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.target_price_average](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_average), [syminfo.target_price_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_date), [syminfo.target_price_high](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_high), [syminfo.target_price_low](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_low), [syminfo.target_price_median](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_median)  



---

## syminfo.target_price_high

The last highest yearly price target for the symbol predicted by analysts.

Type

series float

Example

```
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    //@variable A line connecting the current `close` to the highest yearly price estimate.
    highLine = line.new(time, close, YTD, syminfo.target_price_high, color = color.green, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the lowest yearly price estimate.
    lowLine = line.new(time, close, YTD, syminfo.target_price_low, color = color.red, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the median yearly price estimate.
    medianLine = line.new(time, close, YTD, syminfo.target_price_median, color = color.gray, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the average yearly price estimate.
    averageLine = line.new(time, close, YTD, syminfo.target_price_average, color = color.orange, xloc = xloc.bar_time)
    // Fill the space between targets
    linefill.new(lowLine, medianLine, color.new(color.red, 90))
    linefill.new(medianLine, highLine, color.new(color.green, 90))
    // Create a label displaying the total number of analyst estimates.
    string estimatesText = str.format("Number of estimates: {0}", syminfo.target_price_estimates)
    label.new(bar_index, close, estimatesText, textcolor = color.white, size = size.large)
```

Remarks

If analysts supply the targets when the market is closed, the variable can return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) until the market opens.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.target_price_average](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_average), [syminfo.target_price_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_date), [syminfo.target_price_estimates](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_estimates), [syminfo.target_price_low](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_low), [syminfo.target_price_median](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_median)  



---

## syminfo.target_price_low

The last lowest yearly price target for the symbol predicted by analysts.

Type

series float

Example

```
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    //@variable A line connecting the current `close` to the highest yearly price estimate.
    highLine = line.new(time, close, YTD, syminfo.target_price_high, color = color.green, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the lowest yearly price estimate.
    lowLine = line.new(time, close, YTD, syminfo.target_price_low, color = color.red, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the median yearly price estimate.
    medianLine = line.new(time, close, YTD, syminfo.target_price_median, color = color.gray, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the average yearly price estimate.
    averageLine = line.new(time, close, YTD, syminfo.target_price_average, color = color.orange, xloc = xloc.bar_time)
    // Fill the space between targets
    linefill.new(lowLine, medianLine, color.new(color.red, 90))
    linefill.new(medianLine, highLine, color.new(color.green, 90))
    // Create a label displaying the total number of analyst estimates.
    string estimatesText = str.format("Number of estimates: {0}", syminfo.target_price_estimates)
    label.new(bar_index, close, estimatesText, textcolor = color.white, size = size.large)
```

Remarks

If analysts supply the targets when the market is closed, the variable can return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) until the market opens.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.target_price_average](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_average), [syminfo.target_price_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_date), [syminfo.target_price_estimates](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_estimates), [syminfo.target_price_high](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_high), [syminfo.target_price_median](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_median)  



---

## syminfo.target_price_median

The median of the last yearly price targets for the symbol predicted by analysts.

Type

series float

Example

```
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
    //@variable The time value one year from the date of the last analyst recommendations.
    int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
    //@variable A line connecting the current `close` to the highest yearly price estimate.
    highLine = line.new(time, close, YTD, syminfo.target_price_high, color = color.green, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the lowest yearly price estimate.
    lowLine = line.new(time, close, YTD, syminfo.target_price_low, color = color.red, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the median yearly price estimate.
    medianLine = line.new(time, close, YTD, syminfo.target_price_median, color = color.gray, xloc = xloc.bar_time)
    //@variable A line connecting the current `close` to the average yearly price estimate.
    averageLine = line.new(time, close, YTD, syminfo.target_price_average, color = color.orange, xloc = xloc.bar_time)
    // Fill the space between targets
    linefill.new(lowLine, medianLine, color.new(color.red, 90))
    linefill.new(medianLine, highLine, color.new(color.green, 90))
    // Create a label displaying the total number of analyst estimates.
    string estimatesText = str.format("Number of estimates: {0}", syminfo.target_price_estimates)
    label.new(bar_index, close, estimatesText, textcolor = color.white, size = size.large)
```

Remarks

If analysts supply the targets when the market is closed, the variable can return [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) until the market opens.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

References: [syminfo.target_price_average](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_average), [syminfo.target_price_date](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_date), [syminfo.target_price_estimates](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_estimates), [syminfo.target_price_high](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_high), [syminfo.target_price_low](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.target_price_low)  



---

## syminfo.ticker()

2 overloads

Returns `symbol` name without exchange prefix, e.g. "AAPL".

Syntax & Overloads

[```\\
syminfo.ticker(symbol) → simple string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_syminfo.ticker-0) [```\\
syminfo.ticker(symbol) → series string\\
```](https://www.tradingview.com/pine-script-reference/v6/#fun_syminfo.ticker-1)

Arguments

symbol (simple string) Symbol. Note that the symbol should be passed with a prefix. For example: "NASDAQ:AAPL" instead of "AAPL".

Example

```
//@version=6
indicator("syminfo.ticker fun", overlay=true)
i_sym = input.symbol("NASDAQ:AAPL")
pref = syminfo.prefix(i_sym)
tick = syminfo.ticker(i_sym)
t = ticker.new(pref, tick, session.extended)
s = request.security(t, "1D", close)
plot(s)
```

Returns

Returns `symbol` name without exchange prefix, e.g. "AAPL".

Remarks

The result of the function is used in the [ticker.new()](ticker.md#ticker.new)/ [ticker.modify()](ticker.md#ticker.modify) and [request.security()](request.md#request.security).

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Non-standard charts data 5](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Alerts 11](../user manual/faq/alerts.md) | [Alerts 12](../user manual/faq/alerts.md) | [FAQ 13](../user manual/faq/general.md) | [FAQ 14](../user manual/faq/general.md) | [Built-ins 15](../user manual/language/built_ins.md) | [Built-ins 16](../user manual/language/built_ins.md) | [Type system 17](../user manual/language/type_system.md) | [Type system 18](../user manual/language/type_system.md) | [To Pine Script® version 4 19](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 20](../user manual/migration_guides/to_pine_version_4.md) | [Release notes 21](../user manual/release_notes/release_notes.md) | [Release notes 22](../user manual/release_notes/release_notes.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [syminfo.prefix](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.prefix), [syminfo.prefix()](#syminfo.prefix), [ticker.new()](ticker.md#ticker.new)  



---

## syminfo.ticker

Symbol name without exchange prefix, e.g. 'MSFT'.

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Pine Script v6 User Manual (Combined) 2](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 3](../user manual/concepts/chart_information.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Non-standard charts data 5](../user manual/concepts/non_standard_charts_data.md) | [Non-standard charts data 6](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 7](../user manual/concepts/other_timeframes_and_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 9](../user manual/concepts/sessions.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Alerts 11](../user manual/faq/alerts.md) | [Alerts 12](../user manual/faq/alerts.md) | [FAQ 13](../user manual/faq/general.md) | [FAQ 14](../user manual/faq/general.md) | [Built-ins 15](../user manual/language/built_ins.md) | [Built-ins 16](../user manual/language/built_ins.md) | [Type system 17](../user manual/language/type_system.md) | [Type system 18](../user manual/language/type_system.md) | [To Pine Script® version 4 19](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 4 20](../user manual/migration_guides/to_pine_version_4.md) | [Release notes 21](../user manual/release_notes/release_notes.md) | [Release notes 22](../user manual/release_notes/release_notes.md)  

References: [syminfo.tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.tickerid), [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period), [timeframe.multiplier](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.multiplier), [syminfo.root](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.root)  



---

## syminfo.tickerid

A ticker identifier representing the chart's symbol or a requested symbol, depending on how the script uses it. The variable's value represents a requested dataset's ticker ID when used in the `expression` argument of a `request.*()` function call. Otherwise, it represents the chart's ticker ID. The value contains an exchange prefix and a symbol name, separated by a colon (e.g., "NASDAQ:AAPL"). It can also include information about data modifications such as dividend adjustment, non-standard chart type, currency conversion, etc.

Type

simple string

Remarks

Because the value of this variable does not always use a simple "prefix:ticker" format, it is a poor candidate for use in boolean comparisons or string manipulation functions. In those contexts, run the variable's result through [ticker.standard()](ticker.md#ticker.standard) to purify it. This will remove any extraneous information and return a ticker ID consistently formatted using the "prefix:ticker" structure.

To always access the script's main ticker ID, even within another context, use the [syminfo.main_tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.main_tickerid) variable.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Non-standard charts data 4](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 5](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 6](../user manual/concepts/repainting.md) | [Sessions 7](../user manual/concepts/sessions.md) | [Strings 8](../user manual/concepts/strings.md) | [Time 9](built_in_variables.md#time) | [Memory limits exceeded 10](../user manual/errors_and_warnings/RE10139.md) | [Data structures 11](../user manual/faq/data_structures.md) | [FAQ 12](../user manual/faq/general.md) | [Other data and timeframes 13](../user manual/faq/other_data_and_timeframes.md) | [Techniques 14](../user manual/faq/techniques.md) | [Times, dates, and sessions 15](../user manual/faq/times_dates_and_sessions.md) | [Arrays 16](../user manual/language/arrays.md) | [Built-ins 17](../user manual/language/built_ins.md) | [Declaration statements 18](../user manual/language/declaration_statements.md) | [Maps 19](../user manual/language/maps.md) | [Type system 20](../user manual/language/type_system.md) | [Variable declarations 21](../user manual/language/variable_declarations.md) | [To Pine Script® version 4 22](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 23](../user manual/migration_guides/to_pine_version_5.md) | [Bar plotting 24](../user manual/visuals/bar_plotting.md) | [Text and shapes 25](../user manual/visuals/text_and_shapes.md) | [Debugging 26](../user manual/writing_scripts/debugging.md) | [Limitations 27](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 28](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [ticker.new()](ticker.md#ticker.new), [syminfo.main_tickerid](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.main_tickerid), [timeframe.main_period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.main_period), [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker), [timeframe.period](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.period), [timeframe.multiplier](https://www.tradingview.com/pine-script-reference/v6/#var_timeframe.multiplier), [syminfo.root](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.root)  



---

## syminfo.timezone

Timezone of the exchange of the chart main series. Possible values see in [timestamp()](built_in_functions.md#timestamp).

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Strings 3](../user manual/concepts/strings.md) | [Time 4](built_in_variables.md#time) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Built-ins 6](../user manual/language/built_ins.md)  

References: [timestamp()](built_in_functions.md#timestamp)  



---

## syminfo.type

The type of market the symbol belongs to. The values are "stock", "fund", "dr", "right", "bond", "warrant", "structured", "index", "forex", "futures", "spread", "economic", "fundamental", "crypto", "spot", "swap", "option", "commodity".

Type

simple string

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strings 4](../user manual/concepts/strings.md) | [Functions 5](../user manual/faq/functions.md) | [Built-ins 6](../user manual/language/built_ins.md) | [Type system 7](../user manual/language/type_system.md) | [Release notes 8](../user manual/release_notes/release_notes.md) | [Plots 9](../user manual/visuals/plots.md) | [Debugging 10](../user manual/writing_scripts/debugging.md)  

References: [syminfo.ticker](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.ticker)  



---

## syminfo.volumetype

Volume type of the current symbol. Possible values are: "base" for base currency, "quote" for quote currency, "tick" for the number of transactions, and "n/a" when there is no volume or its type is not specified.

Type

simple string

Remarks

Only some data feed suppliers provide information qualifying volume. As a result, the variable will return a value on some symbols only, mostly in the crypto sector.

### See also

Related terms: [syminfo.basecurrency](#syminfo.basecurrency), [syminfo.country](#syminfo.country), [syminfo.currency](#syminfo.currency), [syminfo.current_contract](#syminfo.current_contract), [syminfo.description](#syminfo.description), [syminfo.employees](#syminfo.employees), [syminfo.expiration_date](#syminfo.expiration_date), [syminfo.industry](#syminfo.industry)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [syminfo.type](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.type)  



---
