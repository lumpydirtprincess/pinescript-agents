# Session

## session.extended

Constant for extended session type (with extended hours data).

Type

const string

### See also

Related terms: [session.isfirstbar](#session.isfirstbar), [session.isfirstbar_regular](#session.isfirstbar_regular), [session.islastbar](#session.islastbar), [session.islastbar_regular](#session.islastbar_regular), [session.ismarket](#session.ismarket), [session.ispostmarket](#session.ispostmarket), [session.ispremarket](#session.ispremarket), [session.regular](#session.regular)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md)  

References: [session.regular](https://www.tradingview.com/pine-script-reference/v6/#const_session.regular), [syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session)  



---

## session.isfirstbar

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the current bar is the first bar of the day's session, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise. If extended session information is used, only returns `true` on the first bar of the pre-market bars.

Type

series bool

Example

```
//@version=6
strategy("`session.isfirstbar` Example", overlay = true)
longCondition = year >= 2022
// Place a long order at the `close` of the trading session's first bar.
if session.isfirstbar and longCondition
    strategy.entry("Long", strategy.long)

// Close the long position at the `close` of the trading session's last bar.
if session.islastbar and barstate.isconfirmed
    strategy.close("Long", immediately = true)
```

### See also

Related terms: [session.extended](#session.extended), [session.isfirstbar_regular](#session.isfirstbar_regular), [session.islastbar](#session.islastbar), [session.islastbar_regular](#session.islastbar_regular), [session.ismarket](#session.ismarket), [session.ispostmarket](#session.ispostmarket), [session.ispremarket](#session.ispremarket), [session.regular](#session.regular)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Functions 3](../user manual/faq/functions.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [session.isfirstbar_regular](https://www.tradingview.com/pine-script-reference/v6/#var_session.isfirstbar_regular), [session.islastbar](https://www.tradingview.com/pine-script-reference/v6/#var_session.islastbar), [session.islastbar_regular](https://www.tradingview.com/pine-script-reference/v6/#var_session.islastbar_regular)  



---

## session.isfirstbar_regular

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) on the first regular session bar of the day, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise. The result is the same whether extended session information is used or not.

Type

series bool

Example

```
//@version=6
strategy("`session.isfirstbar_regular` Example", overlay = true)
longCondition = year >= 2022
// Place a long order at the `close` of the trading session's first bar.
if session.isfirstbar and longCondition
    strategy.entry("Long", strategy.long)
// Close the long position at the `close` of the trading session's last bar.
if session.islastbar_regular and barstate.isconfirmed
    strategy.close("Long", immediately = true)
```

### See also

Related terms: [session.extended](#session.extended), [session.isfirstbar](#session.isfirstbar), [session.islastbar](#session.islastbar), [session.islastbar_regular](#session.islastbar_regular), [session.ismarket](#session.ismarket), [session.ispostmarket](#session.ispostmarket), [session.ispremarket](#session.ispremarket), [session.regular](#session.regular)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Data structures 2](../user manual/faq/data_structures.md) | [Functions 3](../user manual/faq/functions.md)  

References: [session.isfirstbar](https://www.tradingview.com/pine-script-reference/v6/#var_session.isfirstbar), [session.islastbar](https://www.tradingview.com/pine-script-reference/v6/#var_session.islastbar)  



---

## session.islastbar

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the current bar is the last bar of the day's session, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise. If extended session information is used, only returns `true` on the last bar of the post-market bars.

Type

series bool

Example

```
//@version=6
strategy("`session.islastbar` Example", overlay = true)
longCondition = year >= 2022
// Place a long order at the `close` of the trading session's last bar.
// The position will enter on the `open` of next session's first bar.
if session.islastbar and longCondition
    strategy.entry("Long", strategy.long)
 // Close 'Long' position at the close of the last bar of the trading session
if session.islastbar and barstate.isconfirmed
    strategy.close("Long", immediately = true)
```

Remarks

This variable is not guaranteed to return [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) once in every session because the last bar of the session might not exist if no trades occur during what should be the session's last bar.

This variable is not guaranteed to work as expected on non-standard chart types, e.g., Renko.

### See also

Related terms: [session.extended](#session.extended), [session.isfirstbar](#session.isfirstbar), [session.isfirstbar_regular](#session.isfirstbar_regular), [session.islastbar_regular](#session.islastbar_regular), [session.ismarket](#session.ismarket), [session.ispostmarket](#session.ispostmarket), [session.ispremarket](#session.ispremarket), [session.regular](#session.regular)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [session.isfirstbar](https://www.tradingview.com/pine-script-reference/v6/#var_session.isfirstbar), [session.islastbar_regular](https://www.tradingview.com/pine-script-reference/v6/#var_session.islastbar_regular)  



---

## session.islastbar_regular

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) on the last regular session bar of the day, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise. The result is the same whether extended session information is used or not.

Type

series bool

Example

```
//@version=6
strategy("`session.islastbar_regular` Example", overlay = true)
longCondition = year >= 2022
// Place a long order at the `close` of the trading session's first bar.
if session.isfirstbar and longCondition
    strategy.entry("Long", strategy.long)
// Close the long position at the `close` of the trading session's last bar.
if session.islastbar_regular and barstate.isconfirmed
    strategy.close("Long", immediately = true)
```

Remarks

This variable is not guaranteed to return [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) once in every session because the last bar of the session might not exist if no trades occur during what should be the session's last bar.

This variable is not guaranteed to work as expected on non-standard chart types, e.g., Renko.

### See also

Related terms: [session.extended](#session.extended), [session.isfirstbar](#session.isfirstbar), [session.isfirstbar_regular](#session.isfirstbar_regular), [session.islastbar](#session.islastbar), [session.ismarket](#session.ismarket), [session.ispostmarket](#session.ispostmarket), [session.ispremarket](#session.ispremarket), [session.regular](#session.regular)  

References: [session.isfirstbar](https://www.tradingview.com/pine-script-reference/v6/#var_session.isfirstbar), [session.islastbar](https://www.tradingview.com/pine-script-reference/v6/#var_session.islastbar), [session.isfirstbar_regular](https://www.tradingview.com/pine-script-reference/v6/#var_session.isfirstbar_regular)  



---

## session.ismarket

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the current bar is a part of the regular trading hours (i.e. market hours), [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise.

Type

series bool

### See also

Related terms: [session.extended](#session.extended), [session.isfirstbar](#session.isfirstbar), [session.isfirstbar_regular](#session.isfirstbar_regular), [session.islastbar](#session.islastbar), [session.islastbar_regular](#session.islastbar_regular), [session.ispostmarket](#session.ispostmarket), [session.ispremarket](#session.ispremarket), [session.regular](#session.regular)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Type system 3](../user manual/language/type_system.md) | [Release notes 4](../user manual/release_notes/release_notes.md)  

References: [session.ispremarket](https://www.tradingview.com/pine-script-reference/v6/#var_session.ispremarket), [session.ispostmarket](https://www.tradingview.com/pine-script-reference/v6/#var_session.ispostmarket)  



---

## session.ispostmarket

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the current bar is a part of the post-market, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise. On non-intraday charts always returns `false`.

Type

series bool

### See also

Related terms: [session.extended](#session.extended), [session.isfirstbar](#session.isfirstbar), [session.isfirstbar_regular](#session.isfirstbar_regular), [session.islastbar](#session.islastbar), [session.islastbar_regular](#session.islastbar_regular), [session.ismarket](#session.ismarket), [session.ispremarket](#session.ispremarket), [session.regular](#session.regular)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [session.ismarket](https://www.tradingview.com/pine-script-reference/v6/#var_session.ismarket), [session.ispremarket](https://www.tradingview.com/pine-script-reference/v6/#var_session.ispremarket)  



---

## session.ispremarket

Returns [true](https://www.tradingview.com/pine-script-reference/v6/#const_true) if the current bar is a part of the pre-market, [false](https://www.tradingview.com/pine-script-reference/v6/#const_false) otherwise. On non-intraday charts always returns `false`.

Type

series bool

### See also

Related terms: [session.extended](#session.extended), [session.isfirstbar](#session.isfirstbar), [session.isfirstbar_regular](#session.isfirstbar_regular), [session.islastbar](#session.islastbar), [session.islastbar_regular](#session.islastbar_regular), [session.ismarket](#session.ismarket), [session.ispostmarket](#session.ispostmarket), [session.regular](#session.regular)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [session.ismarket](https://www.tradingview.com/pine-script-reference/v6/#var_session.ismarket), [session.ispostmarket](https://www.tradingview.com/pine-script-reference/v6/#var_session.ispostmarket)  



---

## session.regular

Constant for regular session type (no extended hours data).

Type

const string

### See also

Related terms: [session.extended](#session.extended), [session.isfirstbar](#session.isfirstbar), [session.isfirstbar_regular](#session.isfirstbar_regular), [session.islastbar](#session.islastbar), [session.islastbar_regular](#session.islastbar_regular), [session.ismarket](#session.ismarket), [session.ispostmarket](#session.ispostmarket), [session.ispremarket](#session.ispremarket)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Non-standard charts data 3](../user manual/concepts/non_standard_charts_data.md) | [Sessions 4](../user manual/concepts/sessions.md)  

References: [session.extended](https://www.tradingview.com/pine-script-reference/v6/#const_session.extended), [syminfo.session](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.session)  



---
