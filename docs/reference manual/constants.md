# Constants

## adjustment.dividends

Constant for dividends adjustment type (dividends adjustment is applied).

Type

const string

### See also

Related terms: [adjustment.none](#adjustment.none), [adjustment.splits](#adjustment.splits)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [adjustment.none](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.none), [adjustment.splits](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.splits), [ticker.new()](ticker.md#ticker.new)  



---

## adjustment.none

Constant for none adjustment type (no adjustment is applied).

Type

const string

### See also

Related terms: [adjustment.dividends](#adjustment.dividends), [adjustment.splits](#adjustment.splits)  

References: [adjustment.splits](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.splits), [adjustment.dividends](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.dividends), [ticker.new()](ticker.md#ticker.new)  



---

## adjustment.splits

Constant for splits adjustment type (splits adjustment is applied).

Type

const string

### See also

Related terms: [adjustment.dividends](#adjustment.dividends), [adjustment.none](#adjustment.none)  

References: [adjustment.none](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.none), [adjustment.dividends](https://www.tradingview.com/pine-script-reference/v6/#const_adjustment.dividends), [ticker.new()](ticker.md#ticker.new)  



---

## alert.freq_all

A named constant for use with the `freq` parameter of the alert() function.

All function calls trigger the alert.

Type

const string

### See also

Related terms: [alert.freq_once_per_bar](#alert.freq_once_per_bar), [alert.freq_once_per_bar_close](#alert.freq_once_per_bar_close)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Alerts 3](../user manual/faq/alerts.md)  

References: [alert()](built_in_functions.md#alert)  



---

## alert.freq_once_per_bar

A named constant for use with the `freq` parameter of the alert() function.

The first function call during the bar triggers the alert.

Type

const string

### See also

Related terms: [alert.freq_all](#alert.freq_all), [alert.freq_once_per_bar_close](#alert.freq_once_per_bar_close)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Alerts 3](../user manual/faq/alerts.md)  

References: [alert()](built_in_functions.md#alert)  



---

## alert.freq_once_per_bar_close

A named constant for use with the `freq` parameter of the alert() function.

The function call triggers the alert only when it occurs during the last script iteration of the real-time bar, when it closes.

Type

const string

### See also

Related terms: [alert.freq_all](#alert.freq_all), [alert.freq_once_per_bar](#alert.freq_once_per_bar)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Alerts 3](../user manual/faq/alerts.md)  

References: [alert()](built_in_functions.md#alert)  



---

## backadjustment.inherit

A constant to specify the value of the `backadjustment` parameter in [ticker.new()](ticker.md#ticker.new) and [ticker.modify()](ticker.md#ticker.modify) functions.

Type

const backadjustment

### See also

Related terms: [backadjustment.off](#backadjustment.off), [backadjustment.on](#backadjustment.on)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [ticker.new()](ticker.md#ticker.new), [ticker.modify()](ticker.md#ticker.modify), [backadjustment.on](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.on), [backadjustment.off](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.off)  



---

## backadjustment.off

A constant to specify the value of the `backadjustment` parameter in [ticker.new()](ticker.md#ticker.new) and [ticker.modify()](ticker.md#ticker.modify) functions.

Type

const backadjustment

### See also

Related terms: [backadjustment.inherit](#backadjustment.inherit), [backadjustment.on](#backadjustment.on)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [ticker.new()](ticker.md#ticker.new), [ticker.modify()](ticker.md#ticker.modify), [backadjustment.on](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.on), [backadjustment.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.inherit)  



---

## backadjustment.on

A constant to specify the value of the `backadjustment` parameter in [ticker.new()](ticker.md#ticker.new) and [ticker.modify()](ticker.md#ticker.modify) functions.

Type

const backadjustment

### See also

Related terms: [backadjustment.inherit](#backadjustment.inherit), [backadjustment.off](#backadjustment.off)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [ticker.new()](ticker.md#ticker.new), [ticker.modify()](ticker.md#ticker.modify), [backadjustment.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.inherit), [backadjustment.off](https://www.tradingview.com/pine-script-reference/v6/#const_backadjustment.off)  



---

## barmerge.gaps_off

Merge strategy for requested data. Data is merged continuously without gaps, all the gaps are filled with the previous nearest existing value.

Type

const barmerge_gaps

### See also

Related terms: [barmerge.gaps_on](#barmerge.gaps_on), [barmerge.lookahead_off](#barmerge.lookahead_off), [barmerge.lookahead_on](#barmerge.lookahead_on)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [request.security()](request.md#request.security), [barmerge.gaps_on](https://www.tradingview.com/pine-script-reference/v6/#const_barmerge.gaps_on)  



---

## barmerge.gaps_on

Merge strategy for requested data. Data is merged with possible gaps ( [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) values).

Type

const barmerge_gaps

### See also

Related terms: [barmerge.gaps_off](#barmerge.gaps_off), [barmerge.lookahead_off](#barmerge.lookahead_off), [barmerge.lookahead_on](#barmerge.lookahead_on)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Non-standard charts data 2](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 4](../user manual/concepts/sessions.md) | [Data structures 5](../user manual/faq/data_structures.md) | [Declaration statements 6](../user manual/language/declaration_statements.md) | [Bar plotting 7](../user manual/visuals/bar_plotting.md) | [Plots 8](../user manual/visuals/plots.md)  

References: [request.security()](request.md#request.security), [barmerge.gaps_off](https://www.tradingview.com/pine-script-reference/v6/#const_barmerge.gaps_off)  



---

## barmerge.lookahead_off

Merge strategy for the requested data position. Requested barset is merged with current barset in the order of sorting bars by their close time. This merge strategy disables effect of getting data from "future" on calculation on history.

Type

const barmerge_lookahead

### See also

Related terms: [barmerge.gaps_off](#barmerge.gaps_off), [barmerge.gaps_on](#barmerge.gaps_on), [barmerge.lookahead_on](#barmerge.lookahead_on)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [To Pine Script® version 3 3](../user manual/migration_guides/to_pine_version_3.md)  

References: [request.security()](request.md#request.security), [barmerge.lookahead_on](https://www.tradingview.com/pine-script-reference/v6/#const_barmerge.lookahead_on)  



---

## barmerge.lookahead_on

Merge strategy for the requested data position. Requested barset is merged with current barset in the order of sorting bars by their opening time. This merge strategy can lead to undesirable effect of getting data from "future" on calculation on history. This is unacceptable in backtesting strategies, but can be useful in indicators.

Type

const barmerge_lookahead

### See also

Related terms: [barmerge.gaps_off](#barmerge.gaps_off), [barmerge.gaps_on](#barmerge.gaps_on), [barmerge.lookahead_off](#barmerge.lookahead_off)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 4](../user manual/concepts/repainting.md) | [Other data and timeframes 5](../user manual/faq/other_data_and_timeframes.md) | [Techniques 6](../user manual/faq/techniques.md) | [Declaration statements 7](../user manual/language/declaration_statements.md) | [To Pine Script® version 3 8](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 5 9](../user manual/migration_guides/to_pine_version_5.md)  

References: [request.security()](request.md#request.security), [barmerge.lookahead_off](https://www.tradingview.com/pine-script-reference/v6/#const_barmerge.lookahead_off)  



---

## currency.AED

Arab Emirates Dirham.

Type

const string

### See also

Related terms: [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD), [currency.CHF](#currency.CHF)  

References: [strategy()](strategy.md#strategy)  



---

## currency.ARS

Argentine Pesos.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD), [currency.CHF](#currency.CHF)  

References: [strategy()](strategy.md#strategy)  



---

## currency.AUD

Australian dollar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD), [currency.CHF](#currency.CHF)  

References: [strategy()](strategy.md#strategy)  



---

## currency.BDT

Bangladeshi Taka.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD), [currency.CHF](#currency.CHF)  

References: [strategy()](strategy.md#strategy)  



---

## currency.BHD

Bahraini Dinar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD), [currency.CHF](#currency.CHF)  

References: [strategy()](strategy.md#strategy)  



---

## currency.BRL

Brazilian real.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD), [currency.CHF](#currency.CHF)  

References: [strategy()](strategy.md#strategy)  



---

## currency.BTC

Bitcoin.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.CAD](#currency.CAD), [currency.CHF](#currency.CHF)  

References: [strategy()](strategy.md#strategy)  



---

## currency.CAD

Canadian dollar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CHF](#currency.CHF)  

References: [strategy()](strategy.md#strategy)  



---

## currency.CHF

Swiss franc.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.CLP

Chilean Peso.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.CNY

Chinese Yuan.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.COP

Colombian Peso.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.CZK

Czech Koruna.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.DKK

Danish Krone.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.EGP

Egyptian pound.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.ETH

Ethereum.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.EUR

Euro.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md)  

References: [strategy()](strategy.md#strategy)  



---

## currency.GBP

Pound sterling.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.HKD

Hong Kong dollar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.HUF

Hungarian Forint.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.IDR

Indonesian Rupiah.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.ILS

Israeli New Shekel.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.INR

Indian rupee.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.ISK

Icelandic Krona.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.JPY

Japanese yen.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [strategy()](strategy.md#strategy)  



---

## currency.KES

Kenyan Shilling.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.KRW

South Korean won.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [strategy()](strategy.md#strategy)  



---

## currency.KWD

Kuwaiti Dinar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.LKR

Sri Lankan Rupee.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.MAD

Moroccan Dirham.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.MXN

Mexican Peso.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.MYR

Malaysian ringgit.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.NGN

Nigerian Naira.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.NOK

Norwegian krone.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.NONE

Unspecified currency.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Declaration statements 3](../user manual/language/declaration_statements.md)  

References: [strategy()](strategy.md#strategy)  



---

## currency.NZD

New Zealand dollar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.PEN

Peruvian sol.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.PHP

Philippine Peso.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.PKR

Pakistani rupee.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.PLN

Polish zloty.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.QAR

Qatari Riyal.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.RON

Romanian Leu.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.RSD

Serbian Dinar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.RUB

Russian ruble.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.SAR

Saudi Riyal.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.SEK

Swedish krona.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.SGD

Singapore dollar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.THB

Thai Baht.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.TND

Tunisian Dinar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.TRY

Turkish lira.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [strategy()](strategy.md#strategy)  



---

## currency.TWD

New Taiwan Dollar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.USD

United States dollar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Declaration statements 3](../user manual/language/declaration_statements.md)  

References: [strategy()](strategy.md#strategy)  



---

## currency.USDT

Tether.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [strategy()](strategy.md#strategy)  



---

## currency.VES

Venezuelan Bolivar.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.VND

Vietnamese Dong.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## currency.ZAR

South African rand.

Type

const string

### See also

Related terms: [currency.AED](#currency.AED), [currency.ARS](#currency.ARS), [currency.AUD](#currency.AUD), [currency.BDT](#currency.BDT), [currency.BHD](#currency.BHD), [currency.BRL](#currency.BRL), [currency.BTC](#currency.BTC), [currency.CAD](#currency.CAD)  

References: [strategy()](strategy.md#strategy)  



---

## dayofweek.friday

Is a named constant for return value of [dayofweek()](built_in_variables.md#dayofweek) function and value of [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek) variable.

Type

const int

### See also

Related terms: [dayofweek.monday](#dayofweek.monday), [dayofweek.saturday](#dayofweek.saturday), [dayofweek.sunday](#dayofweek.sunday), [dayofweek.thursday](#dayofweek.thursday), [dayofweek.tuesday](#dayofweek.tuesday), [dayofweek.wednesday](#dayofweek.wednesday)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Time 3](built_in_variables.md#time)  

References: [dayofweek.sunday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.sunday), [dayofweek.monday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.monday), [dayofweek.tuesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.tuesday), [dayofweek.wednesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.wednesday), [dayofweek.thursday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.thursday), [dayofweek.saturday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.saturday)  



---

## dayofweek.monday

Is a named constant for return value of [dayofweek()](built_in_variables.md#dayofweek) function and value of [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek) variable.

Type

const int

### See also

Related terms: [dayofweek.friday](#dayofweek.friday), [dayofweek.saturday](#dayofweek.saturday), [dayofweek.sunday](#dayofweek.sunday), [dayofweek.thursday](#dayofweek.thursday), [dayofweek.tuesday](#dayofweek.tuesday), [dayofweek.wednesday](#dayofweek.wednesday)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Time 3](built_in_variables.md#time)  

References: [dayofweek.sunday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.sunday), [dayofweek.tuesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.tuesday), [dayofweek.wednesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.wednesday), [dayofweek.thursday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.thursday), [dayofweek.friday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.friday), [dayofweek.saturday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.saturday)  



---

## dayofweek.saturday

Is a named constant for return value of [dayofweek()](built_in_variables.md#dayofweek) function and value of [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek) variable.

Type

const int

### See also

Related terms: [dayofweek.friday](#dayofweek.friday), [dayofweek.monday](#dayofweek.monday), [dayofweek.sunday](#dayofweek.sunday), [dayofweek.thursday](#dayofweek.thursday), [dayofweek.tuesday](#dayofweek.tuesday), [dayofweek.wednesday](#dayofweek.wednesday)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time)  

References: [dayofweek.sunday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.sunday), [dayofweek.monday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.monday), [dayofweek.tuesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.tuesday), [dayofweek.wednesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.wednesday), [dayofweek.thursday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.thursday), [dayofweek.friday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.friday)  



---

## dayofweek.sunday

Is a named constant for return value of [dayofweek()](built_in_variables.md#dayofweek) function and value of [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek) variable.

Type

const int

### See also

Related terms: [dayofweek.friday](#dayofweek.friday), [dayofweek.monday](#dayofweek.monday), [dayofweek.saturday](#dayofweek.saturday), [dayofweek.thursday](#dayofweek.thursday), [dayofweek.tuesday](#dayofweek.tuesday), [dayofweek.wednesday](#dayofweek.wednesday)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [To Pine Script® version 4 3](../user manual/migration_guides/to_pine_version_4.md)  

References: [dayofweek.monday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.monday), [dayofweek.tuesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.tuesday), [dayofweek.wednesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.wednesday), [dayofweek.thursday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.thursday), [dayofweek.friday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.friday), [dayofweek.saturday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.saturday)  



---

## dayofweek.thursday

Is a named constant for return value of [dayofweek()](built_in_variables.md#dayofweek) function and value of [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek) variable.

Type

const int

### See also

Related terms: [dayofweek.friday](#dayofweek.friday), [dayofweek.monday](#dayofweek.monday), [dayofweek.saturday](#dayofweek.saturday), [dayofweek.sunday](#dayofweek.sunday), [dayofweek.tuesday](#dayofweek.tuesday), [dayofweek.wednesday](#dayofweek.wednesday)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time)  

References: [dayofweek.sunday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.sunday), [dayofweek.monday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.monday), [dayofweek.tuesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.tuesday), [dayofweek.wednesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.wednesday), [dayofweek.friday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.friday), [dayofweek.saturday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.saturday)  



---

## dayofweek.tuesday

Is a named constant for return value of [dayofweek()](built_in_variables.md#dayofweek) function and value of [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek) variable.

Type

const int

### See also

Related terms: [dayofweek.friday](#dayofweek.friday), [dayofweek.monday](#dayofweek.monday), [dayofweek.saturday](#dayofweek.saturday), [dayofweek.sunday](#dayofweek.sunday), [dayofweek.thursday](#dayofweek.thursday), [dayofweek.wednesday](#dayofweek.wednesday)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time)  

References: [dayofweek.sunday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.sunday), [dayofweek.monday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.monday), [dayofweek.wednesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.wednesday), [dayofweek.thursday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.thursday), [dayofweek.friday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.friday), [dayofweek.saturday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.saturday)  



---

## dayofweek.wednesday

Is a named constant for return value of [dayofweek()](built_in_variables.md#dayofweek) function and value of [dayofweek](https://www.tradingview.com/pine-script-reference/v6/#var_dayofweek) variable.

Type

const int

### See also

Related terms: [dayofweek.friday](#dayofweek.friday), [dayofweek.monday](#dayofweek.monday), [dayofweek.saturday](#dayofweek.saturday), [dayofweek.sunday](#dayofweek.sunday), [dayofweek.thursday](#dayofweek.thursday), [dayofweek.tuesday](#dayofweek.tuesday)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time)  

References: [dayofweek.sunday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.sunday), [dayofweek.monday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.monday), [dayofweek.tuesday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.tuesday), [dayofweek.thursday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.thursday), [dayofweek.friday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.friday), [dayofweek.saturday](https://www.tradingview.com/pine-script-reference/v6/#const_dayofweek.saturday)  



---

## display.all

A named constant for use with the `display` parameter of the `plot*()`, `input*()`, [fill()](built_in_functions.md#fill), [bgcolor()](built_in_functions.md#bgcolor), [barcolor()](built_in_functions.md#barcolor), and [hline()](built_in_functions.md#hline) functions. Specifies that the values or visuals appear in all possible locations by default.

Type

const plot_simple_display

Remarks

The `display.*` constants support [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) and [-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operations, enabling custom combinations of display settings. For example, `display.all - display.data_window` specifies that the data for an input or plot appears in all possible locations except for the Data Window.

Selecting a deselected plot in the script's "Settings/Style" tab changes its display settings, causing the plotted data to appear in all available chart locations. To restore the display settings coded in the script, select "Reset settings" from the "Defaults" dropdown menu at the bottom of the "Settings" dialog box.

### See also

Related terms: [display.data_window](#display.data_window), [display.none](#display.none), [display.pane](#display.pane), [display.pine_screener](#display.pine_screener), [display.price_scale](#display.price_scale), [display.status_line](#display.status_line)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Strategies 3](../user manual/faq/strategies.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Visuals 5](../user manual/faq/visuals.md) | [Script structure 6](../user manual/language/script_structure.md) | [User-defined functions 7](../user manual/language/user_defined_functions.md) | [Release notes 8](../user manual/release_notes/release_notes.md) | [Overview 9](../user manual/visuals/overview.md) | [Plots 10](../user manual/visuals/plots.md) | [Debugging 11](../user manual/writing_scripts/debugging.md)  

References: [plot()](built_in_functions.md#plot), [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [plotarrow()](built_in_functions.md#plotarrow), [plotbar()](built_in_functions.md#plotbar), [plotcandle()](built_in_functions.md#plotcandle)  



---

## display.data_window

A named constant for use with the `display` parameter of the `plot*()` and `input*()` functions. Specifies that the values are available in the Data Window by default. The Data Window tab is accessible by clicking the "Object Tree and Data Window" icon in the chart's right sidebar.

Type

const plot_display

Remarks

The `display.*` constants support [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) and [-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operations, enabling custom combinations of display settings. For example, `display.data_window + display.status_line` specifies that the data for an input or plot appears in the Data Window and the script's status line, and `display.all - display.data_window` specifies that the data appears in all possible locations except for the Data Window.

Selecting a deselected plot in the script's "Settings/Style" tab changes its display settings, causing the plotted data to appear in all available chart locations. To restore the display settings coded in the script, select "Reset settings" from the "Defaults" dropdown menu at the bottom of the "Settings" dialog box.

### See also

Related terms: [display.all](#display.all), [display.none](#display.none), [display.pane](#display.pane), [display.pine_screener](#display.pine_screener), [display.price_scale](#display.price_scale), [display.status_line](#display.status_line)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Functions 2](../user manual/faq/functions.md) | [Indicators 3](../user manual/faq/indicators.md) | [Programming 4](../user manual/faq/programming.md) | [Strategies 5](../user manual/faq/strategies.md) | [Techniques 6](../user manual/faq/techniques.md) | [Times, dates, and sessions 7](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 8](../user manual/faq/variables_and_operators.md) | [Visuals 9](../user manual/faq/visuals.md) | [Overview 10](../user manual/visuals/overview.md) | [Plots 11](../user manual/visuals/plots.md) | [Profiling and optimization 12](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [plot()](built_in_functions.md#plot), [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [plotarrow()](built_in_functions.md#plotarrow), [plotbar()](built_in_functions.md#plotbar), [plotcandle()](built_in_functions.md#plotcandle)  



---

## display.none

A named constant for use with the `display` parameter of the `plot*()`, `input*()`, [fill()](built_in_functions.md#fill), [bgcolor()](built_in_functions.md#bgcolor), [barcolor()](built_in_functions.md#barcolor), and [hline()](built_in_functions.md#hline) functions. Specifies that the values or visuals are not displayed anywhere by default.

Type

const plot_simple_display

Remarks

Selecting a deselected plot in the script's "Settings/Style" tab changes its display settings, causing the plotted data to appear in all available chart locations. To restore the display settings coded in the script, select "Reset settings" from the "Defaults" dropdown menu at the bottom of the "Settings" dialog box.

### See also

Related terms: [display.all](#display.all), [display.data_window](#display.data_window), [display.pane](#display.pane), [display.pine_screener](#display.pine_screener), [display.price_scale](#display.price_scale), [display.status_line](#display.status_line)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Inputs 3](../user manual/concepts/inputs.md) | [Techniques 4](../user manual/faq/techniques.md) | [Times, dates, and sessions 5](../user manual/faq/times_dates_and_sessions.md) | [Visuals 6](../user manual/faq/visuals.md) | [Declaration statements 7](../user manual/language/declaration_statements.md) | [Release notes 8](../user manual/release_notes/release_notes.md) | [Overview 9](../user manual/visuals/overview.md) | [Plots 10](../user manual/visuals/plots.md)  

References: [plot()](built_in_functions.md#plot), [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [plotarrow()](built_in_functions.md#plotarrow), [plotbar()](built_in_functions.md#plotbar), [plotcandle()](built_in_functions.md#plotcandle)  



---

## display.pane

A named constant for use with the `display` parameter of the `plot*()` functions. Specifies that the plotted values are displayed in a chart pane by default.

Type

const plot_display

Remarks

The `display.*` constants support [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) and [-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operations, enabling custom combinations of display settings. For example, `display.pane + display.data_window` specifies that the plot's values appear in the chart pane and the Data Window, and `display.all - display.pane` specifies that the values appear in all possible locations except for the chart pane.

Selecting a deselected plot in the script's "Settings/Style" tab changes its display settings, causing the plotted data to appear in all available chart locations. To restore the display settings coded in the script, select "Reset settings" from the "Defaults" dropdown menu at the bottom of the "Settings" dialog box.

### See also

Related terms: [display.all](#display.all), [display.data_window](#display.data_window), [display.none](#display.none), [display.pine_screener](#display.pine_screener), [display.price_scale](#display.price_scale), [display.status_line](#display.status_line)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/faq/strategies.md) | [Visuals 3](../user manual/faq/visuals.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Overview 5](../user manual/visuals/overview.md) | [Plots 6](../user manual/visuals/plots.md) | [Debugging 7](../user manual/writing_scripts/debugging.md)  

References: [plot()](built_in_functions.md#plot), [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [plotarrow()](built_in_functions.md#plotarrow), [plotbar()](built_in_functions.md#plotbar), [plotcandle()](built_in_functions.md#plotcandle)  



---

## display.pine_screener

A named constant for use with the `display` parameter of the [plot()](built_in_functions.md#plot) function. Specifies that, by default, the [Pine Screener](https://www.tradingview.com/support/solutions/43000742436/) displays a column for the plot's values when the user applies the indicator to the chosen watchlist.

Type

const plot_display

Remarks

The `display.*` constants support [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) and [-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operations, enabling custom combinations of display settings. For example, `display.data_window + display.pine_screener` specifies that the plotted values appear in the Data Window and the Pine Screener, and `display.all - display.pine_screener` specifies that the values appear in all possible locations except for the Pine Screener.

The Pine Screener displays columns for only the first 10 enabled plots from a script by default. If a plot's default display settings do not include the screener, or if the screener already shows columns for 10 other plots from the script, users can configure the screener to show a column for the plot by using the "Manage columns" menu at the far right of the table header.

### See also

Related terms: [display.all](#display.all), [display.data_window](#display.data_window), [display.none](#display.none), [display.pane](#display.pane), [display.price_scale](#display.price_scale), [display.status_line](#display.status_line)  

References: [plot()](built_in_functions.md#plot), [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [plotarrow()](built_in_functions.md#plotarrow), [plotbar()](built_in_functions.md#plotbar), [plotcandle()](built_in_functions.md#plotcandle)  



---

## display.price_scale

A named constant for use with the `display` parameter of the `plot*()` functions. Specifies that the price scale displays a label for the plot's data, but only if the chart's settings allow it.

Type

const plot_display

Remarks

The `display.*` constants support [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) and [-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operations, enabling custom combinations of display settings. For example, `display.price_scale + display.data_window` specifies that the plot's data appears on the price scale and in the Data Window, and `display.all - display.price_scale` specifies that the data appears in all possible locations except for the price scale.

Selecting a deselected plot in the script's "Settings/Style" tab changes its display settings, causing the plotted data to appear in all available chart locations. To restore the display settings coded in the script, select "Reset settings" from the "Defaults" dropdown menu at the bottom of the "Settings" dialog box.

### See also

Related terms: [display.all](#display.all), [display.data_window](#display.data_window), [display.none](#display.none), [display.pane](#display.pane), [display.pine_screener](#display.pine_screener), [display.status_line](#display.status_line)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [plot()](built_in_functions.md#plot), [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [plotarrow()](built_in_functions.md#plotarrow), [plotbar()](built_in_functions.md#plotbar), [plotcandle()](built_in_functions.md#plotcandle)  



---

## display.status_line

A named constant for use with the `display` parameter of the `plot*()` and `input*()` functions. Specifies that the values are available in the script's status line, but only if the chart's settings allow it.

Type

const plot_display

Remarks

The `display.*` constants support [+](https://www.tradingview.com/pine-script-reference/v6/#op_+) and [-](https://www.tradingview.com/pine-script-reference/v6/#op_-) operations, enabling custom combinations of display settings. For example, `display.data_window + display.status_line` specifies that the data for an input or plot appears in the Data Window and the script's status line, and `display.all - display.status_line` specifies that the data appears in all possible locations except for the status line.

Selecting a deselected plot in the script's "Settings/Style" tab changes its display settings, causing the plotted data to appear in all available chart locations. To restore the display settings coded in the script, select "Reset settings" from the "Defaults" dropdown menu at the bottom of the "Settings" dialog box.

### See also

Related terms: [display.all](#display.all), [display.data_window](#display.data_window), [display.none](#display.none), [display.pane](#display.pane), [display.pine_screener](#display.pine_screener), [display.price_scale](#display.price_scale)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Script structure 2](../user manual/language/script_structure.md) | [User-defined functions 3](../user manual/language/user_defined_functions.md) | [Release notes 4](../user manual/release_notes/release_notes.md) | [Overview 5](../user manual/visuals/overview.md) | [Plots 6](../user manual/visuals/plots.md)  

References: [plot()](built_in_functions.md#plot), [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [plotarrow()](built_in_functions.md#plotarrow), [plotbar()](built_in_functions.md#plotbar), [plotcandle()](built_in_functions.md#plotcandle)  



---

## extend.both

A named constant for [line.new()](line.md#line.new) and [line.set_extend()](line.md#line.set_extend) functions.

Type

const string

### See also

Related terms: [extend.left](#extend.left), [extend.none](#extend.none), [extend.right](#extend.right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [Techniques 3](../user manual/faq/techniques.md) | [Times, dates, and sessions 4](../user manual/faq/times_dates_and_sessions.md) | [Visuals 5](../user manual/faq/visuals.md) | [Lines and boxes 6](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](line.md#line.new), [line.set_extend()](line.md#line.set_extend), [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none), [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left), [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right)  



---

## extend.left

A named constant for [line.new()](line.md#line.new) and [line.set_extend()](line.md#line.set_extend) functions.

Type

const string

### See also

Related terms: [extend.both](#extend.both), [extend.none](#extend.none), [extend.right](#extend.right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](line.md#line.new), [line.set_extend()](line.md#line.set_extend), [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none), [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right), [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both)  



---

## extend.none

A named constant for [line.new()](line.md#line.new) and [line.set_extend()](line.md#line.set_extend) functions.

Type

const string

### See also

Related terms: [extend.both](#extend.both), [extend.left](#extend.left), [extend.right](#extend.right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Visuals 2](../user manual/faq/visuals.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](line.md#line.new), [line.set_extend()](line.md#line.set_extend), [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left), [extend.right](https://www.tradingview.com/pine-script-reference/v6/#const_extend.right), [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both)  



---

## extend.right

A named constant for [line.new()](line.md#line.new) and [line.set_extend()](line.md#line.set_extend) functions.

Type

const string

### See also

Related terms: [extend.both](#extend.both), [extend.left](#extend.left), [extend.none](#extend.none)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Visuals 3](../user manual/faq/visuals.md) | [Fills 4](../user manual/visuals/fills.md) | [Lines and boxes 5](../user manual/visuals/lines_and_boxes.md)  

References: [line.new()](line.md#line.new), [line.set_extend()](line.md#line.set_extend), [extend.none](https://www.tradingview.com/pine-script-reference/v6/#const_extend.none), [extend.left](https://www.tradingview.com/pine-script-reference/v6/#const_extend.left), [extend.both](https://www.tradingview.com/pine-script-reference/v6/#const_extend.both)  



---

## false

Literal representing a [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool) value, and result of a comparison operation.

Remarks

See the User Manual for [comparison operators](https://www.tradingview.com/pine-script-docs/language/operators/#comparison-operators) and [logical operators](https://www.tradingview.com/pine-script-docs/language/operators/#logical-operators).

### See also

Related terms: [true](#true)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Inputs 4](../user manual/concepts/inputs.md) | [Libraries 5](../user manual/concepts/libraries.md) | [Other timeframes and data 6](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 7](../user manual/concepts/repainting.md) | [Sessions 8](../user manual/concepts/sessions.md) | [Strategies 9](../user manual/concepts/strategies.md) | [Strings 10](../user manual/concepts/strings.md) | [Time 11](built_in_variables.md#time) | [The condition of the “X” statement must evaluate to a “bool” value 12](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 13](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 14](../user manual/errors_and_warnings/RE10139.md) | [Alerts 15](../user manual/faq/alerts.md) | [Data structures 16](../user manual/faq/data_structures.md) | [Functions 17](../user manual/faq/functions.md) | [FAQ 18](../user manual/faq/general.md) | [Indicators 19](../user manual/faq/indicators.md) | [Other data and timeframes 20](../user manual/faq/other_data_and_timeframes.md) | [Programming 21](../user manual/faq/programming.md) | [Strategies 22](../user manual/faq/strategies.md) | [Strings and formatting 23](../user manual/faq/strings_and_formatting.md) | [Techniques 24](../user manual/faq/techniques.md) | [Times, dates, and sessions 25](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 26](../user manual/faq/variables_and_operators.md) | [Visuals 27](../user manual/faq/visuals.md) | [Arrays 28](../user manual/language/arrays.md) | [Conditional structures 29](../user manual/language/conditional_structures.md) | [Declaration statements 30](../user manual/language/declaration_statements.md) | [Execution model 31](../user manual/language/execution_model.md) | [Identifiers 32](../user manual/language/identifiers.md) | [Loops 33](../user manual/language/loops.md) | [Matrices 34](../user manual/language/matrices.md) | [Methods 35](../user manual/language/methods.md) | [Operators 36](../user manual/language/operators.md) | [Type system 37](../user manual/language/type_system.md) | [User-defined functions 38](../user manual/language/user_defined_functions.md) | [Variable declarations 39](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 40](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 5 41](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 42](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 43](../user manual/release_notes/release_notes.md) | [Bar plotting 44](../user manual/visuals/bar_plotting.md) | [Colors 45](../user manual/visuals/colors.md) | [Lines and boxes 46](../user manual/visuals/lines_and_boxes.md) | [Overview 47](../user manual/visuals/overview.md) | [Plots 48](../user manual/visuals/plots.md) | [Text and shapes 49](../user manual/visuals/text_and_shapes.md) | [Debugging 50](../user manual/writing_scripts/debugging.md) | [Limitations 51](../user manual/writing_scripts/limitations.md)  

References: [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool)  



---

## font.family_default

Default text font for [box.new()](box.md#box.new), [box.set_text_font_family()](box.md#box.set_text_font_family), [label.new()](built_in_functions.md#label.new), [label.set_text_font_family()](built_in_functions.md#label.set_text_font_family), [table.cell()](table.md#table.cell) and [table.cell_set_text_font_family()](table.md#table.cell_set_text_font_family) functions.

Type

const string

### See also

Related terms: [font.family_monospace](#font.family_monospace)  

References: [box.new()](box.md#box.new), [box.set_text_font_family()](box.md#box.set_text_font_family), [label.new()](built_in_functions.md#label.new), [label.set_text_font_family()](built_in_functions.md#label.set_text_font_family), [table.cell()](table.md#table.cell), [table.cell_set_text_font_family()](table.md#table.cell_set_text_font_family), [font.family_monospace](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_monospace)  



---

## font.family_monospace

Monospace text font for [box.new()](box.md#box.new), [box.set_text_font_family()](box.md#box.set_text_font_family), [label.new()](built_in_functions.md#label.new), [label.set_text_font_family()](built_in_functions.md#label.set_text_font_family), [table.cell()](table.md#table.cell) and [table.cell_set_text_font_family()](table.md#table.cell_set_text_font_family) functions.

Type

const string

### See also

Related terms: [font.family_default](#font.family_default)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Strings 3](../user manual/concepts/strings.md) | [Time 4](built_in_variables.md#time) | [Data structures 5](../user manual/faq/data_structures.md) | [Strings and formatting 6](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 7](../user manual/faq/times_dates_and_sessions.md) | [Arrays 8](../user manual/language/arrays.md) | [Maps 9](../user manual/language/maps.md) | [Matrices 10](../user manual/language/matrices.md) | [Methods 11](../user manual/language/methods.md) | [Operators 12](../user manual/language/operators.md)  

References: [box.new()](box.md#box.new), [box.set_text_font_family()](box.md#box.set_text_font_family), [label.new()](built_in_functions.md#label.new), [label.set_text_font_family()](built_in_functions.md#label.set_text_font_family), [table.cell()](table.md#table.cell), [table.cell_set_text_font_family()](table.md#table.cell_set_text_font_family), [font.family_default](https://www.tradingview.com/pine-script-reference/v6/#const_font.family_default)  



---

## format.inherit

Is a named constant for selecting the formatting of the script output values from the parent series in the [indicator()](built_in_functions.md#indicator) function.

Type

const string

### See also

Related terms: [format.mintick](#format.mintick), [format.percent](#format.percent), [format.price](#format.price), [format.volume](#format.volume)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Declaration statements 2](../user manual/language/declaration_statements.md)  

References: [indicator()](built_in_functions.md#indicator), [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent)  



---

## format.mintick

Is a named constant to use with the [str.tostring()](str.md#str.tostring) function. Passing a number to [str.tostring()](str.md#str.tostring) with this argument rounds the number to the nearest value that can be divided by [syminfo.mintick](https://www.tradingview.com/pine-script-reference/v6/#var_syminfo.mintick), without the remainder, with ties rounding up, and returns the string version of said value with trailing zeros.

Type

const string

### See also

Related terms: [format.inherit](#format.inherit), [format.percent](#format.percent), [format.price](#format.price), [format.volume](#format.volume)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Repainting 4](../user manual/concepts/repainting.md) | [Strings 5](../user manual/concepts/strings.md) | [Alerts 6](../user manual/faq/alerts.md) | [Functions 7](../user manual/faq/functions.md) | [Techniques 8](../user manual/faq/techniques.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Visuals 10](../user manual/faq/visuals.md) | [Arrays 11](../user manual/language/arrays.md) | [Objects 12](../user manual/language/objects.md) | [Release notes 13](../user manual/release_notes/release_notes.md) | [Tables 14](../user manual/visuals/tables.md) | [Text and shapes 15](../user manual/visuals/text_and_shapes.md) | [Limitations 16](../user manual/writing_scripts/limitations.md)  

References: [indicator()](built_in_functions.md#indicator), [format.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_format.inherit), [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume)  



---

## format.percent

Is a named constant for selecting the formatting of the script output values as a percentage in the indicator function. It adds a percent sign after values.

Type

const string

Remarks

The default precision is 2, regardless of the precision of the chart itself. This can be changed with the 'precision' argument of the [indicator()](built_in_functions.md#indicator) function.

### See also

Related terms: [format.inherit](#format.inherit), [format.mintick](#format.mintick), [format.price](#format.price), [format.volume](#format.volume)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Strategies 3](../user manual/faq/strategies.md) | [Declaration statements 4](../user manual/language/declaration_statements.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Plots 6](../user manual/visuals/plots.md) | [Style guide 7](../user manual/writing_scripts/style_guide.md)  

References: [indicator()](built_in_functions.md#indicator), [format.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_format.inherit), [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume)  



---

## format.price

Is a named constant for selecting the formatting of the script output values as prices in the [indicator()](built_in_functions.md#indicator) function.

Type

const string

Remarks

If format is format.price, default precision value is set. You can use the precision argument of indicator function to change the precision value.

### See also

Related terms: [format.inherit](#format.inherit), [format.mintick](#format.mintick), [format.percent](#format.percent), [format.volume](#format.volume)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Declaration statements 2](../user manual/language/declaration_statements.md) | [Release notes 3](../user manual/release_notes/release_notes.md) | [Plots 4](../user manual/visuals/plots.md)  

References: [indicator()](built_in_functions.md#indicator), [format.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_format.inherit), [format.volume](https://www.tradingview.com/pine-script-reference/v6/#const_format.volume), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent)  



---

## format.volume

Is a named constant for selecting the formatting of the script output values as volume in the [indicator()](built_in_functions.md#indicator) function, e.g. '5183' will be formatted as '5.183K'.

The decimal precision rules defined by this variable take precedence over other precision settings. When an [indicator()](built_in_functions.md#indicator), [strategy()](strategy.md#strategy), or `plot*()` call uses this `format` option, the function's `precision` parameter will not affect the result.

Type

const string

### See also

Related terms: [format.inherit](#format.inherit), [format.mintick](#format.mintick), [format.percent](#format.percent), [format.price](#format.price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strings 4](../user manual/concepts/strings.md) | [Functions 5](../user manual/faq/functions.md) | [Declaration statements 6](../user manual/language/declaration_statements.md) | [Release notes 7](../user manual/release_notes/release_notes.md) | [Lines and boxes 8](../user manual/visuals/lines_and_boxes.md) | [Plots 9](../user manual/visuals/plots.md) | [Debugging 10](../user manual/writing_scripts/debugging.md)  

References: [indicator()](built_in_functions.md#indicator), [format.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_format.inherit), [format.price](https://www.tradingview.com/pine-script-reference/v6/#const_format.price), [format.percent](https://www.tradingview.com/pine-script-reference/v6/#const_format.percent)  



---

## hline.style_dashed

Is a named constant for dashed linestyle of [hline()](built_in_functions.md#hline) function.

Type

const hline_style

### See also

Related terms: [hline.style_dotted](#hline.style_dotted), [hline.style_solid](#hline.style_solid)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [To Pine Script® version 5 3](../user manual/migration_guides/to_pine_version_5.md) | [Colors 4](../user manual/visuals/colors.md)  

References: [hline.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_solid), [hline.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_dotted)  



---

## hline.style_dotted

Is a named constant for dotted linestyle of [hline()](built_in_functions.md#hline) function.

Type

const hline_style

### See also

Related terms: [hline.style_dashed](#hline.style_dashed), [hline.style_solid](#hline.style_solid)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Memory limits exceeded 2](../user manual/errors_and_warnings/RE10139.md) | [To Pine Script® version 4 3](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [Levels 5](../user manual/visuals/levels.md)  

References: [hline.style_solid](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_solid), [hline.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_dashed)  



---

## hline.style_solid

Is a named constant for solid linestyle of [hline()](built_in_functions.md#hline) function.

Type

const hline_style

### See also

Related terms: [hline.style_dashed](#hline.style_dashed), [hline.style_dotted](#hline.style_dotted)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 3](../user manual/faq/strategies.md) | [Techniques 4](../user manual/faq/techniques.md) | [To Pine Script® version 5 5](../user manual/migration_guides/to_pine_version_5.md)  

References: [hline.style_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_dotted), [hline.style_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_hline.style_dashed)  



---

## label.style_arrowdown

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down), [label.style_label_left](#label.style_label_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [To Pine Script® version 6 2](../user manual/migration_guides/to_pine_version_6.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_arrowup

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down), [label.style_label_left](#label.style_label_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [To Pine Script® version 6 2](../user manual/migration_guides/to_pine_version_6.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md) | [Style guide 4](../user manual/writing_scripts/style_guide.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_circle

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down), [label.style_label_left](#label.style_label_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Loops 2](../user manual/language/loops.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_cross

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down), [label.style_label_left](#label.style_label_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_diamond

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down), [label.style_label_left](#label.style_label_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Variable declarations 2](../user manual/language/variable_declarations.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square)  



---

## label.style_flag

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down), [label.style_label_left](#label.style_label_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_center

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_down](#label.style_label_down), [label.style_label_left](#label.style_label_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings 2](../user manual/concepts/strings.md) | [Time 3](built_in_variables.md#time) | [Strings and formatting 4](../user manual/faq/strings_and_formatting.md) | [Arrays 5](../user manual/language/arrays.md) | [Loops 6](../user manual/language/loops.md) | [Maps 7](../user manual/language/maps.md) | [Matrices 8](../user manual/language/matrices.md) | [Text and shapes 9](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_down

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_left](#label.style_label_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Strings 4](../user manual/concepts/strings.md) | [Time 5](built_in_variables.md#time) | [Techniques 6](../user manual/faq/techniques.md) | [Variables and operators 7](../user manual/faq/variables_and_operators.md) | [Visuals 8](../user manual/faq/visuals.md) | [Loops 9](../user manual/language/loops.md) | [Maps 10](../user manual/language/maps.md) | [Type system 11](../user manual/language/type_system.md) | [Overview 12](../user manual/visuals/overview.md) | [Text and shapes 13](../user manual/visuals/text_and_shapes.md) | [Limitations 14](../user manual/writing_scripts/limitations.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_left

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Strings 4](../user manual/concepts/strings.md) | [Data structures 5](../user manual/faq/data_structures.md) | [Functions 6](../user manual/faq/functions.md) | [Programming 7](../user manual/faq/programming.md) | [Strings and formatting 8](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 9](../user manual/faq/times_dates_and_sessions.md) | [Visuals 10](../user manual/faq/visuals.md) | [Maps 11](../user manual/language/maps.md) | [Matrices 12](../user manual/language/matrices.md) | [Methods 13](../user manual/language/methods.md) | [Variable declarations 14](../user manual/language/variable_declarations.md) | [Text and shapes 15](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_lower_left

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Time 3](built_in_variables.md#time) | [Alerts 4](../user manual/faq/alerts.md) | [Text and shapes 5](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_lower_right

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Time 3](built_in_variables.md#time) | [Loops 4](../user manual/language/loops.md) | [Text and shapes 5](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_right

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings and formatting 2](../user manual/faq/strings_and_formatting.md) | [Matrices 3](../user manual/language/matrices.md) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_up

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Libraries 2](../user manual/concepts/libraries.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Time 4](built_in_variables.md#time) | [Strategies 5](../user manual/faq/strategies.md) | [Techniques 6](../user manual/faq/techniques.md) | [Arrays 7](../user manual/language/arrays.md) | [Loops 8](../user manual/language/loops.md) | [Maps 9](../user manual/language/maps.md) | [Matrices 10](../user manual/language/matrices.md) | [Type system 11](../user manual/language/type_system.md) | [Overview 12](../user manual/visuals/overview.md) | [Text and shapes 13](../user manual/visuals/text_and_shapes.md) | [Limitations 14](../user manual/writing_scripts/limitations.md) | [Style guide 15](../user manual/writing_scripts/style_guide.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_upper_left

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_label_upper_right

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Time 3](built_in_variables.md#time) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_none

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Repainting 2](../user manual/concepts/repainting.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_square

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_text_outline

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_triangledown

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_triangleup

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_xcross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_xcross), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_lower_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_left), [label.style_label_lower_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_lower_right), [label.style_label_upper_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_left), [label.style_label_upper_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_upper_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## label.style_xcross

Label style for [label.new()](built_in_functions.md#label.new) and [label.set_style()](built_in_functions.md#label.set_style) functions.

Type

const string

### See also

Related terms: [label.style_arrowdown](#label.style_arrowdown), [label.style_arrowup](#label.style_arrowup), [label.style_circle](#label.style_circle), [label.style_cross](#label.style_cross), [label.style_diamond](#label.style_diamond), [label.style_flag](#label.style_flag), [label.style_label_center](#label.style_label_center), [label.style_label_down](#label.style_label_down)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [label.set_textalign()](built_in_functions.md#label.set_textalign), [label.style_none](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_none), [label.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_cross), [label.style_triangleup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangleup), [label.style_triangledown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_triangledown), [label.style_flag](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_flag), [label.style_circle](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_circle), [label.style_arrowup](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowup), [label.style_arrowdown](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_arrowdown), [label.style_label_up](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_up), [label.style_label_down](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_down), [label.style_label_left](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_left), [label.style_label_right](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_right), [label.style_label_center](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_label_center), [label.style_square](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_square), [label.style_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_label.style_diamond)  



---

## location.abovebar

Location value for [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar) functions. Shape is plotted above main series bars.

Type

const string

### See also

Related terms: [location.absolute](#location.absolute), [location.belowbar](#location.belowbar), [location.bottom](#location.bottom), [location.top](#location.top)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Alerts 3](../user manual/faq/alerts.md) | [Strings and formatting 4](../user manual/faq/strings_and_formatting.md) | [Techniques 5](../user manual/faq/techniques.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md) | [Visuals 7](../user manual/faq/visuals.md) | [Overview 8](../user manual/visuals/overview.md) | [Text and shapes 9](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [location.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_location.belowbar), [location.top](https://www.tradingview.com/pine-script-reference/v6/#const_location.top), [location.bottom](https://www.tradingview.com/pine-script-reference/v6/#const_location.bottom), [location.absolute](https://www.tradingview.com/pine-script-reference/v6/#const_location.absolute)  



---

## location.absolute

Location value for [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar) functions. Shape is plotted on chart using indicator value as a price coordinate.

Type

const string

### See also

Related terms: [location.abovebar](#location.abovebar), [location.belowbar](#location.belowbar), [location.bottom](#location.bottom), [location.top](#location.top)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [FAQ 3](../user manual/faq/general.md) | [Declaration statements 4](../user manual/language/declaration_statements.md) | [Debugging 5](../user manual/writing_scripts/debugging.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar), [location.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_location.belowbar), [location.top](https://www.tradingview.com/pine-script-reference/v6/#const_location.top), [location.bottom](https://www.tradingview.com/pine-script-reference/v6/#const_location.bottom)  



---

## location.belowbar

Location value for [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar) functions. Shape is plotted below main series bars.

Type

const string

### See also

Related terms: [location.abovebar](#location.abovebar), [location.absolute](#location.absolute), [location.bottom](#location.bottom), [location.top](#location.top)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Time 3](built_in_variables.md#time) | [Alerts 4](../user manual/faq/alerts.md) | [FAQ 5](../user manual/faq/general.md) | [Strings and formatting 6](../user manual/faq/strings_and_formatting.md) | [Techniques 7](../user manual/faq/techniques.md) | [Visuals 8](../user manual/faq/visuals.md) | [Type system 9](../user manual/language/type_system.md) | [Overview 10](../user manual/visuals/overview.md) | [Text and shapes 11](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar), [location.top](https://www.tradingview.com/pine-script-reference/v6/#const_location.top), [location.bottom](https://www.tradingview.com/pine-script-reference/v6/#const_location.bottom), [location.absolute](https://www.tradingview.com/pine-script-reference/v6/#const_location.absolute)  



---

## location.bottom

Location value for [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar) functions. Shape is plotted near the bottom chart border.

Type

const string

### See also

Related terms: [location.abovebar](#location.abovebar), [location.absolute](#location.absolute), [location.belowbar](#location.belowbar), [location.top](#location.top)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Time 3](built_in_variables.md#time) | [Strategies 4](../user manual/faq/strategies.md) | [Techniques 5](../user manual/faq/techniques.md) | [Variables and operators 6](../user manual/faq/variables_and_operators.md) | [Overview 7](../user manual/visuals/overview.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar), [location.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_location.belowbar), [location.top](https://www.tradingview.com/pine-script-reference/v6/#const_location.top), [location.absolute](https://www.tradingview.com/pine-script-reference/v6/#const_location.absolute)  



---

## location.top

Location value for [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar) functions. Shape is plotted near the top chart border.

Type

const string

### See also

Related terms: [location.abovebar](#location.abovebar), [location.absolute](#location.absolute), [location.belowbar](#location.belowbar), [location.bottom](#location.bottom)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Time 4](built_in_variables.md#time) | [Strategies 5](../user manual/faq/strategies.md) | [Strings and formatting 6](../user manual/faq/strings_and_formatting.md) | [Techniques 7](../user manual/faq/techniques.md) | [Arrays 8](../user manual/language/arrays.md) | [Plots 9](../user manual/visuals/plots.md) | [Text and shapes 10](../user manual/visuals/text_and_shapes.md) | [Debugging 11](../user manual/writing_scripts/debugging.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [location.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_location.abovebar), [location.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_location.belowbar), [location.bottom](https://www.tradingview.com/pine-script-reference/v6/#const_location.bottom), [location.absolute](https://www.tradingview.com/pine-script-reference/v6/#const_location.absolute)  



---

## order.ascending

Determines the sort order of the array from the smallest to the largest value.

Type

const sort_order

### See also

Related terms: [order.descending](#order.descending)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Matrices 3](../user manual/language/matrices.md)  

References: [array.new_float()](array.md#array.new_float), [array.sort()](array.md#array.sort)  



---

## order.descending

Determines the sort order of the array from the largest to the smallest value.

Type

const sort_order

### See also

Related terms: [order.ascending](#order.ascending)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Arrays 2](../user manual/language/arrays.md) | [Matrices 3](../user manual/language/matrices.md)  

References: [array.new_float()](array.md#array.new_float), [array.sort()](array.md#array.sort)  



---

## plot.linestyle_dashed

A named constant for use with the [plot()](built_in_functions.md#plot) function's `linestyle` parameter, which modifies the appearance of plotted lines. If the `style` argument of the function call specifies a plot style that displays a line, using this constant as the `linestyle` argument specifies that the plotted line is dashed.

Type

const plot_line_style

### See also

Related terms: [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross), [plot.style_histogram](#plot.style_histogram)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Visuals 2](../user manual/faq/visuals.md) | [Plots 3](../user manual/visuals/plots.md)  

References: [plot()](built_in_functions.md#plot), [plot.linestyle_solid](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_solid), [plot.linestyle_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_dotted)  



---

## plot.linestyle_dotted

A named constant for use with the [plot()](built_in_functions.md#plot) function's `linestyle` parameter, which modifies the appearance of plotted lines. If the `style` argument of the function call specifies a plot style that displays a line, using this constant as the `linestyle` argument specifies that the plotted line is dotted.

Type

const plot_line_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross), [plot.style_histogram](#plot.style_histogram)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Release notes 2](../user manual/release_notes/release_notes.md)  

References: [plot()](built_in_functions.md#plot), [plot.linestyle_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_dashed), [plot.linestyle_solid](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_solid)  



---

## plot.linestyle_solid

A named constant for use with the [plot()](built_in_functions.md#plot) function's `linestyle` parameter, which modifies the appearance of plotted lines. If the `style` argument of the function call specifies a plot style that displays a line, using this constant as the `linestyle` argument specifies that the plotted line is solid.

Type

const plot_line_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross), [plot.style_histogram](#plot.style_histogram)  

References: [plot()](built_in_functions.md#plot), [plot.linestyle_dashed](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_dashed), [plot.linestyle_dotted](https://www.tradingview.com/pine-script-reference/v6/#const_plot.linestyle_dotted)  



---

## plot.style_area

A named constant for the 'Area' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross), [plot.style_histogram](#plot.style_histogram)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Declaration statements 3](../user manual/language/declaration_statements.md) | [Script structure 4](../user manual/language/script_structure.md) | [User-defined functions 5](../user manual/language/user_defined_functions.md) | [Variable declarations 6](../user manual/language/variable_declarations.md) | [To Pine Script® version 5 7](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 8](../user manual/migration_guides/to_pine_version_6.md) | [Debugging 9](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 10](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_areabr

A named constant for the 'Area With Breaks' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function. Similar to [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), except the gaps in the data are not filled.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross), [plot.style_histogram](#plot.style_histogram)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_circles

A named constant for the 'Circles' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross), [plot.style_histogram](#plot.style_histogram)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Strategies 4](../user manual/concepts/strategies.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 5](../user manual/errors_and_warnings/CW10003.md) | [Alerts 6](../user manual/faq/alerts.md) | [Functions 7](../user manual/faq/functions.md) | [Strategies 8](../user manual/faq/strategies.md) | [Techniques 9](../user manual/faq/techniques.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Visuals 11](../user manual/faq/visuals.md) | [Execution model 12](../user manual/language/execution_model.md) | [Type system 13](../user manual/language/type_system.md) | [To Pine Script® version 5 14](../user manual/migration_guides/to_pine_version_5.md) | [Fills 15](../user manual/visuals/fills.md) | [Lines and boxes 16](../user manual/visuals/lines_and_boxes.md) | [Plots 17](../user manual/visuals/plots.md) | [Text and shapes 18](../user manual/visuals/text_and_shapes.md) | [Debugging 19](../user manual/writing_scripts/debugging.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_columns

A named constant for the 'Columns' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_cross](#plot.style_cross), [plot.style_histogram](#plot.style_histogram)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Strings 3](../user manual/concepts/strings.md) | [Memory limits exceeded 4](../user manual/errors_and_warnings/RE10139.md) | [Techniques 5](../user manual/faq/techniques.md) | [Variables and operators 6](../user manual/faq/variables_and_operators.md) | [Declaration statements 7](../user manual/language/declaration_statements.md) | [Execution model 8](../user manual/language/execution_model.md) | [Loops 9](../user manual/language/loops.md) | [Maps 10](../user manual/language/maps.md) | [Type system 11](../user manual/language/type_system.md) | [User-defined functions 12](../user manual/language/user_defined_functions.md) | [To Pine Script® version 5 13](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 14](../user manual/migration_guides/to_pine_version_6.md) | [Colors 15](../user manual/visuals/colors.md) | [Plots 16](../user manual/visuals/plots.md) | [Debugging 17](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 18](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_cross

A named constant for the 'Cross' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_histogram](#plot.style_histogram)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [FAQ 2](../user manual/faq/general.md) | [Loops 3](../user manual/language/loops.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 5](../user manual/migration_guides/to_pine_version_6.md) | [Plots 6](../user manual/visuals/plots.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_histogram

A named constant for the 'Histogram' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Alerts 3](../user manual/faq/alerts.md) | [Functions 4](../user manual/faq/functions.md) | [FAQ 5](../user manual/faq/general.md) | [Other data and timeframes 6](../user manual/faq/other_data_and_timeframes.md) | [Visuals 7](../user manual/faq/visuals.md) | [Maps 8](../user manual/language/maps.md) | [To Pine Script® version 4 9](../user manual/migration_guides/to_pine_version_4.md) | [To Pine Script® version 5 10](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 11](../user manual/migration_guides/to_pine_version_6.md) | [Plots 12](../user manual/visuals/plots.md) | [Style guide 13](../user manual/writing_scripts/style_guide.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_line

A named constant for the 'Line' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Techniques 2](../user manual/faq/techniques.md) | [Visuals 3](../user manual/faq/visuals.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 5](../user manual/migration_guides/to_pine_version_6.md) | [Colors 6](../user manual/visuals/colors.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_linebr

A named constant for the 'Line With Breaks' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function. Similar to [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), except the gaps in the data are not filled.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Non-standard charts data 2](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 4](../user manual/concepts/sessions.md) | [Strategies 5](../user manual/concepts/strategies.md) | [Alerts 6](../user manual/faq/alerts.md) | [FAQ 7](../user manual/faq/general.md) | [Strategies 8](../user manual/faq/strategies.md) | [Visuals 9](../user manual/faq/visuals.md) | [Arrays 10](../user manual/language/arrays.md) | [Loops 11](../user manual/language/loops.md) | [Plots 12](../user manual/visuals/plots.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_stepline

A named constant for the 'Step Line' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Script structure 3](../user manual/language/script_structure.md) | [To Pine Script® version 5 4](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 5](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 6](../user manual/release_notes/release_notes.md) | [Plots 7](../user manual/visuals/plots.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_stepline_diamond

A named constant for the 'Step Line With Diamonds' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function. Similar to [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), except the data changes are also marked with the Diamond shapes.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [To Pine Script® version 6 3](../user manual/migration_guides/to_pine_version_6.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_steplinebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_steplinebr)  



---

## plot.style_steplinebr

A named constant for the 'Step line with Breaks' style, to be used as an argument for the `style` parameter in the [plot()](built_in_functions.md#plot) function.

Type

const plot_style

### See also

Related terms: [plot.linestyle_dashed](#plot.linestyle_dashed), [plot.linestyle_dotted](#plot.linestyle_dotted), [plot.linestyle_solid](#plot.linestyle_solid), [plot.style_area](#plot.style_area), [plot.style_areabr](#plot.style_areabr), [plot.style_circles](#plot.style_circles), [plot.style_columns](#plot.style_columns), [plot.style_cross](#plot.style_cross)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/faq/strategies.md)  

References: [plot()](built_in_functions.md#plot), [plot.style_line](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_line), [plot.style_linebr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_linebr), [plot.style_histogram](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_histogram), [plot.style_cross](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_cross), [plot.style_area](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_area), [plot.style_areabr](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_areabr), [plot.style_columns](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_columns), [plot.style_circles](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_circles), [plot.style_stepline](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline), [plot.style_stepline_diamond](https://www.tradingview.com/pine-script-reference/v6/#const_plot.style_stepline_diamond)  



---

## position.bottom_center

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the bottom edge in the center.

Type

const string

### See also

Related terms: [position.bottom_left](#position.bottom_left), [position.bottom_right](#position.bottom_right), [position.middle_center](#position.middle_center), [position.middle_left](#position.middle_left), [position.middle_right](#position.middle_right), [position.top_center](#position.top_center), [position.top_left](#position.top_left), [position.top_right](#position.top_right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Overview 2](../user manual/visuals/overview.md) | [Tables 3](../user manual/visuals/tables.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right)  



---

## position.bottom_left

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the bottom left of the screen.

Type

const string

### See also

Related terms: [position.bottom_center](#position.bottom_center), [position.bottom_right](#position.bottom_right), [position.middle_center](#position.middle_center), [position.middle_left](#position.middle_left), [position.middle_right](#position.middle_right), [position.top_center](#position.top_center), [position.top_left](#position.top_left), [position.top_right](#position.top_right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Overview 2](../user manual/visuals/overview.md) | [Tables 3](../user manual/visuals/tables.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right)  



---

## position.bottom_right

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the bottom right of the screen.

Type

const string

### See also

Related terms: [position.bottom_center](#position.bottom_center), [position.bottom_left](#position.bottom_left), [position.middle_center](#position.middle_center), [position.middle_left](#position.middle_left), [position.middle_right](#position.middle_right), [position.top_center](#position.top_center), [position.top_left](#position.top_left), [position.top_right](#position.top_right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Strings 3](../user manual/concepts/strings.md) | [Time 4](built_in_variables.md#time) | [Memory limits exceeded 5](../user manual/errors_and_warnings/RE10139.md) | [Data structures 6](../user manual/faq/data_structures.md) | [Other data and timeframes 7](../user manual/faq/other_data_and_timeframes.md) | [Techniques 8](../user manual/faq/techniques.md) | [To Pine Script® version 6 9](../user manual/migration_guides/to_pine_version_6.md) | [Backgrounds 10](../user manual/visuals/backgrounds.md) | [Overview 11](../user manual/visuals/overview.md) | [Tables 12](../user manual/visuals/tables.md) | [Text and shapes 13](../user manual/visuals/text_and_shapes.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center)  



---

## position.middle_center

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the center of the screen.

Type

const string

### See also

Related terms: [position.bottom_center](#position.bottom_center), [position.bottom_left](#position.bottom_left), [position.bottom_right](#position.bottom_right), [position.middle_left](#position.middle_left), [position.middle_right](#position.middle_right), [position.top_center](#position.top_center), [position.top_left](#position.top_left), [position.top_right](#position.top_right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strategies 2](../user manual/concepts/strategies.md) | [Strings 3](../user manual/concepts/strings.md) | [Time 4](built_in_variables.md#time) | [Arrays 5](../user manual/language/arrays.md) | [Loops 6](../user manual/language/loops.md) | [Maps 7](../user manual/language/maps.md) | [Matrices 8](../user manual/language/matrices.md) | [Operators 9](../user manual/language/operators.md) | [To Pine Script® version 6 10](../user manual/migration_guides/to_pine_version_6.md) | [Overview 11](../user manual/visuals/overview.md) | [Tables 12](../user manual/visuals/tables.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right)  



---

## position.middle_left

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the left side of the screen.

Type

const string

### See also

Related terms: [position.bottom_center](#position.bottom_center), [position.bottom_left](#position.bottom_left), [position.bottom_right](#position.bottom_right), [position.middle_center](#position.middle_center), [position.middle_right](#position.middle_right), [position.top_center](#position.top_center), [position.top_left](#position.top_left), [position.top_right](#position.top_right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [Overview 3](../user manual/visuals/overview.md) | [Tables 4](../user manual/visuals/tables.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right)  



---

## position.middle_right

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the right side of the screen.

Type

const string

### See also

Related terms: [position.bottom_center](#position.bottom_center), [position.bottom_left](#position.bottom_left), [position.bottom_right](#position.bottom_right), [position.middle_center](#position.middle_center), [position.middle_left](#position.middle_left), [position.top_center](#position.top_center), [position.top_left](#position.top_left), [position.top_right](#position.top_right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Time 3](built_in_variables.md#time) | [Data structures 4](../user manual/faq/data_structures.md) | [Functions 5](../user manual/faq/functions.md) | [Times, dates, and sessions 6](../user manual/faq/times_dates_and_sessions.md) | [Conditional structures 7](../user manual/language/conditional_structures.md) | [Overview 8](../user manual/visuals/overview.md) | [Plots 9](../user manual/visuals/plots.md) | [Tables 10](../user manual/visuals/tables.md) | [Text and shapes 11](../user manual/visuals/text_and_shapes.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right)  



---

## position.top_center

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the top edge in the center.

Type

const string

### See also

Related terms: [position.bottom_center](#position.bottom_center), [position.bottom_left](#position.bottom_left), [position.bottom_right](#position.bottom_right), [position.middle_center](#position.middle_center), [position.middle_left](#position.middle_left), [position.middle_right](#position.middle_right), [position.top_left](#position.top_left), [position.top_right](#position.top_right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Overview 2](../user manual/visuals/overview.md) | [Tables 3](../user manual/visuals/tables.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right)  



---

## position.top_left

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the upper-left edge.

Type

const string

### See also

Related terms: [position.bottom_center](#position.bottom_center), [position.bottom_left](#position.bottom_left), [position.bottom_right](#position.bottom_right), [position.middle_center](#position.middle_center), [position.middle_left](#position.middle_left), [position.middle_right](#position.middle_right), [position.top_center](#position.top_center), [position.top_right](#position.top_right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Overview 2](../user manual/visuals/overview.md) | [Tables 3](../user manual/visuals/tables.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.top_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_right), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right)  



---

## position.top_right

Table position is used in [table.new()](table.md#table.new), [table.cell()](table.md#table.cell) functions.

Binds the table to the upper-right edge.

Type

const string

### See also

Related terms: [position.bottom_center](#position.bottom_center), [position.bottom_left](#position.bottom_left), [position.bottom_right](#position.bottom_right), [position.middle_center](#position.middle_center), [position.middle_left](#position.middle_left), [position.middle_right](#position.middle_right), [position.top_center](#position.top_center), [position.top_left](#position.top_left)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Strings 5](../user manual/concepts/strings.md) | [Time 6](built_in_variables.md#time) | [Timeframes 7](../user manual/concepts/timeframes.md) | [Data structures 8](../user manual/faq/data_structures.md) | [Other data and timeframes 9](../user manual/faq/other_data_and_timeframes.md) | [Strings and formatting 10](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 11](../user manual/faq/times_dates_and_sessions.md) | [Arrays 12](../user manual/language/arrays.md) | [Declaration statements 13](../user manual/language/declaration_statements.md) | [Enums 14](../user manual/language/enums.md) | [Loops 15](../user manual/language/loops.md) | [Overview 16](../user manual/visuals/overview.md) | [Tables 17](../user manual/visuals/tables.md) | [Debugging 18](../user manual/writing_scripts/debugging.md) | [Profiling and optimization 19](../user manual/writing_scripts/profiling_and_optimization.md)  

References: [table.new()](table.md#table.new), [table.cell()](table.md#table.cell), [table.set_position()](table.md#table.set_position), [position.top_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_left), [position.top_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.top_center), [position.middle_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_left), [position.middle_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_center), [position.middle_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.middle_right), [position.bottom_left](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_left), [position.bottom_center](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_center), [position.bottom_right](https://www.tradingview.com/pine-script-reference/v6/#const_position.bottom_right)  



---

## scale.left

A named constant for use as the `scale` argument in [indicator()](built_in_functions.md#indicator) and [strategy()](strategy.md#strategy) declaration statements. Specifies that the script's price scale is on the left side of the pane. If the script overlays on the main chart pane or another script's pane, it adds a new price scale on the left side of the pane and scales its visuals independently to fit the pane's visual space.

Type

const scale_type

### See also

Related terms: [scale.none](#scale.none), [scale.right](#scale.right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Declaration statements 2](../user manual/language/declaration_statements.md) | [Overview 3](../user manual/visuals/overview.md)  

References: [indicator()](built_in_functions.md#indicator)  



---

## scale.none

A named constant for use as the `scale` argument in [indicator()](built_in_functions.md#indicator) and [strategy()](strategy.md#strategy) declaration statements. A declaration statement can use this constant only if its `overlay` argument is `true`. Specifies that the script scales its visuals independently to fit the visual space of the main chart pane or another script's pane without displaying a separate scale. The script displays plotted numbers directly on the pane's existing price scale if the chart's settings allow it. If the user moves the script to a new pane, the script displays the values on a new scale to the left or right of that pane, depending on the chart's "Scales placement" setting.

Type

const scale_type

### See also

Related terms: [scale.left](#scale.left), [scale.right](#scale.right)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [FAQ 2](../user manual/faq/general.md) | [Declaration statements 3](../user manual/language/declaration_statements.md) | [Overview 4](../user manual/visuals/overview.md)  

References: [indicator()](built_in_functions.md#indicator)  



---

## scale.right

A named constant for use as the `scale` argument in [indicator()](built_in_functions.md#indicator) and [strategy()](strategy.md#strategy) declaration statements. Specifies that the script's price scale is on the right side of the pane. If the script overlays on the main chart pane or another script's pane, it adds a new price scale on the right side of the pane and scales its visuals independently to fit the pane's visual space.

Type

const scale_type

### See also

Related terms: [scale.left](#scale.left), [scale.none](#scale.none)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Declaration statements 2](../user manual/language/declaration_statements.md) | [Overview 3](../user manual/visuals/overview.md)  

References: [indicator()](built_in_functions.md#indicator)  



---

## settlement_as_close.inherit

A constant to specify the value of the `settlement_as_close` parameter in [ticker.new()](ticker.md#ticker.new) and [ticker.modify()](ticker.md#ticker.modify) functions.

Type

const settlement

### See also

Related terms: [settlement_as_close.off](#settlement_as_close.off), [settlement_as_close.on](#settlement_as_close.on)  

References: [ticker.new()](ticker.md#ticker.new), [ticker.modify()](ticker.md#ticker.modify), [settlement_as_close.on](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.on), [settlement_as_close.off](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.off)  



---

## settlement_as_close.off

A constant to specify the value of the `settlement_as_close` parameter in [ticker.new()](ticker.md#ticker.new) and [ticker.modify()](ticker.md#ticker.modify) functions.

Type

const settlement

### See also

Related terms: [settlement_as_close.inherit](#settlement_as_close.inherit), [settlement_as_close.on](#settlement_as_close.on)  

References: [ticker.new()](ticker.md#ticker.new), [ticker.modify()](ticker.md#ticker.modify), [settlement_as_close.on](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.on), [settlement_as_close.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.inherit)  



---

## settlement_as_close.on

A constant to specify the value of the `settlement_as_close` parameter in [ticker.new()](ticker.md#ticker.new) and [ticker.modify()](ticker.md#ticker.modify) functions.

Type

const settlement

### See also

Related terms: [settlement_as_close.inherit](#settlement_as_close.inherit), [settlement_as_close.off](#settlement_as_close.off)  

References: [ticker.new()](ticker.md#ticker.new), [ticker.modify()](ticker.md#ticker.modify), [settlement_as_close.inherit](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.inherit), [settlement_as_close.off](https://www.tradingview.com/pine-script-reference/v6/#const_settlement_as_close.off)  



---

## shape.arrowdown

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup), [shape.square](#shape.square)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/faq/alerts.md) | [FAQ 3](../user manual/faq/general.md) | [Strategies 4](../user manual/faq/strategies.md) | [Strings and formatting 5](../user manual/faq/strings_and_formatting.md) | [Techniques 6](../user manual/faq/techniques.md) | [Release notes 7](../user manual/release_notes/release_notes.md) | [Text and shapes 8](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.arrowup

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup), [shape.square](#shape.square)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/faq/alerts.md) | [FAQ 3](../user manual/faq/general.md) | [Strategies 4](../user manual/faq/strategies.md) | [Strings and formatting 5](../user manual/faq/strings_and_formatting.md) | [Techniques 6](../user manual/faq/techniques.md) | [Release notes 7](../user manual/release_notes/release_notes.md) | [Text and shapes 8](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.circle

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup), [shape.square](#shape.square)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Overview 2](../user manual/visuals/overview.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md) | [Debugging 4](../user manual/writing_scripts/debugging.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.cross

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup), [shape.square](#shape.square)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.diamond

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup), [shape.square](#shape.square)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.flag

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup), [shape.square](#shape.square)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.labeldown

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labelup](#shape.labelup), [shape.square](#shape.square)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.labelup

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.square](#shape.square)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [Release notes 3](../user manual/release_notes/release_notes.md) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.square

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Repainting 2](../user manual/concepts/repainting.md) | [Release notes 3](../user manual/release_notes/release_notes.md) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.triangledown

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Strategies 3](../user manual/faq/strategies.md) | [Strings and formatting 4](../user manual/faq/strings_and_formatting.md) | [Techniques 5](../user manual/faq/techniques.md) | [Text and shapes 6](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.triangleup

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Time 3](built_in_variables.md#time) | [Strategies 4](../user manual/faq/strategies.md) | [Techniques 5](../user manual/faq/techniques.md) | [Text and shapes 6](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## shape.xcross

Shape style for [plotshape()](built_in_functions.md#plotshape) function.

Type

const string

### See also

Related terms: [shape.arrowdown](#shape.arrowdown), [shape.arrowup](#shape.arrowup), [shape.circle](#shape.circle), [shape.cross](#shape.cross), [shape.diamond](#shape.diamond), [shape.flag](#shape.flag), [shape.labeldown](#shape.labeldown), [shape.labelup](#shape.labelup)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/faq/alerts.md) | [Declaration statements 3](../user manual/language/declaration_statements.md) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape)  



---

## size.auto

A constant to specify the size of the graphics drawn by [plotchar()](built_in_functions.md#plotchar), [plotshape()](built_in_functions.md#plotshape), [label.new()](built_in_functions.md#label.new), and [box.new()](box.md#box.new). Adjusts the size of the graphics automatically.

Type

const string

### See also

Related terms: [size.huge](#size.huge), [size.large](#size.large), [size.normal](#size.normal), [size.small](#size.small), [size.tiny](#size.tiny)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Maps 3](../user manual/language/maps.md) | [Lines and boxes 4](../user manual/visuals/lines_and_boxes.md) | [Overview 5](../user manual/visuals/overview.md) | [Text and shapes 6](../user manual/visuals/text_and_shapes.md) | [Style guide 7](../user manual/writing_scripts/style_guide.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [label.set_size()](built_in_functions.md#label.set_size), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge)  



---

## size.huge

A constant to specify the size of the graphics drawn by [plotchar()](built_in_functions.md#plotchar), [plotshape()](built_in_functions.md#plotshape), [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), and [table.cell()](table.md#table.cell). Sets the size to huge.

Type

const string

### See also

Related terms: [size.auto](#size.auto), [size.large](#size.large), [size.normal](#size.normal), [size.small](#size.small), [size.tiny](#size.tiny)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Time 3](built_in_variables.md#time) | [Strings and formatting 4](../user manual/faq/strings_and_formatting.md) | [Loops 5](../user manual/language/loops.md) | [Maps 6](../user manual/language/maps.md) | [Matrices 7](../user manual/language/matrices.md) | [Lines and boxes 8](../user manual/visuals/lines_and_boxes.md) | [Overview 9](../user manual/visuals/overview.md) | [Text and shapes 10](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [label.set_size()](built_in_functions.md#label.set_size), [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large)  



---

## size.large

A constant to specify the size of the graphics drawn by [plotchar()](built_in_functions.md#plotchar), [plotshape()](built_in_functions.md#plotshape), [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), and [table.cell()](table.md#table.cell). Sets the size to large.

Type

const string

### See also

Related terms: [size.auto](#size.auto), [size.huge](#size.huge), [size.normal](#size.normal), [size.small](#size.small), [size.tiny](#size.tiny)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 3](../user manual/concepts/sessions.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Time 5](built_in_variables.md#time) | [Programming 6](../user manual/faq/programming.md) | [Strings and formatting 7](../user manual/faq/strings_and_formatting.md) | [Variables and operators 8](../user manual/faq/variables_and_operators.md) | [Arrays 9](../user manual/language/arrays.md) | [Enums 10](../user manual/language/enums.md) | [Loops 11](../user manual/language/loops.md) | [Maps 12](../user manual/language/maps.md) | [Type system 13](../user manual/language/type_system.md) | [To Pine Script® version 6 14](../user manual/migration_guides/to_pine_version_6.md) | [Lines and boxes 15](../user manual/visuals/lines_and_boxes.md) | [Overview 16](../user manual/visuals/overview.md) | [Text and shapes 17](../user manual/visuals/text_and_shapes.md) | [Style guide 18](../user manual/writing_scripts/style_guide.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [label.set_size()](built_in_functions.md#label.set_size), [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge)  



---

## size.normal

A constant to specify the size of the graphics drawn by [plotchar()](built_in_functions.md#plotchar), [plotshape()](built_in_functions.md#plotshape), [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), and [table.cell()](table.md#table.cell). Sets the size to normal.

Type

const string

### See also

Related terms: [size.auto](#size.auto), [size.huge](#size.huge), [size.large](#size.large), [size.small](#size.small), [size.tiny](#size.tiny)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 4](../user manual/concepts/repainting.md) | [Time 5](built_in_variables.md#time) | [FAQ 6](../user manual/faq/general.md) | [Techniques 7](../user manual/faq/techniques.md) | [Times, dates, and sessions 8](../user manual/faq/times_dates_and_sessions.md) | [Loops 9](../user manual/language/loops.md) | [Maps 10](../user manual/language/maps.md) | [Lines and boxes 11](../user manual/visuals/lines_and_boxes.md) | [Overview 12](../user manual/visuals/overview.md) | [Text and shapes 13](../user manual/visuals/text_and_shapes.md) | [Debugging 14](../user manual/writing_scripts/debugging.md) | [Style guide 15](../user manual/writing_scripts/style_guide.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [label.set_size()](built_in_functions.md#label.set_size), [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge)  



---

## size.small

A constant to specify the size of the graphics drawn by [plotchar()](built_in_functions.md#plotchar), [plotshape()](built_in_functions.md#plotshape), [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), and [table.cell()](table.md#table.cell). Sets the size to small.

Type

const string

### See also

Related terms: [size.auto](#size.auto), [size.huge](#size.huge), [size.large](#size.large), [size.normal](#size.normal), [size.tiny](#size.tiny)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Alerts 4](../user manual/faq/alerts.md) | [Strategies 5](../user manual/faq/strategies.md) | [Techniques 6](../user manual/faq/techniques.md) | [Declaration statements 7](../user manual/language/declaration_statements.md) | [Maps 8](../user manual/language/maps.md) | [Type system 9](../user manual/language/type_system.md) | [Variable declarations 10](../user manual/language/variable_declarations.md) | [Lines and boxes 11](../user manual/visuals/lines_and_boxes.md) | [Overview 12](../user manual/visuals/overview.md) | [Plots 13](../user manual/visuals/plots.md) | [Text and shapes 14](../user manual/visuals/text_and_shapes.md) | [Debugging 15](../user manual/writing_scripts/debugging.md) | [Style guide 16](../user manual/writing_scripts/style_guide.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [label.set_size()](built_in_functions.md#label.set_size), [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto), [size.tiny](https://www.tradingview.com/pine-script-reference/v6/#const_size.tiny), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge)  



---

## size.tiny

A constant to specify the size of the graphics drawn by [plotchar()](built_in_functions.md#plotchar), [plotshape()](built_in_functions.md#plotshape), [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), and [table.cell()](table.md#table.cell). Sets the size to tiny.

Type

const string

### See also

Related terms: [size.auto](#size.auto), [size.huge](#size.huge), [size.large](#size.large), [size.normal](#size.normal), [size.small](#size.small)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Alerts 4](../user manual/faq/alerts.md) | [Strategies 5](../user manual/faq/strategies.md) | [Strings and formatting 6](../user manual/faq/strings_and_formatting.md) | [Techniques 7](../user manual/faq/techniques.md) | [Times, dates, and sessions 8](../user manual/faq/times_dates_and_sessions.md) | [Visuals 9](../user manual/faq/visuals.md) | [Arrays 10](../user manual/language/arrays.md) | [Loops 11](../user manual/language/loops.md) | [Maps 12](../user manual/language/maps.md) | [Lines and boxes 13](../user manual/visuals/lines_and_boxes.md) | [Overview 14](../user manual/visuals/overview.md) | [Text and shapes 15](../user manual/visuals/text_and_shapes.md)  

References: [plotshape()](built_in_functions.md#plotshape), [plotchar()](built_in_functions.md#plotchar), [label.set_size()](built_in_functions.md#label.set_size), [size.auto](https://www.tradingview.com/pine-script-reference/v6/#const_size.auto), [size.small](https://www.tradingview.com/pine-script-reference/v6/#const_size.small), [size.normal](https://www.tradingview.com/pine-script-reference/v6/#const_size.normal), [size.large](https://www.tradingview.com/pine-script-reference/v6/#const_size.large), [size.huge](https://www.tradingview.com/pine-script-reference/v6/#const_size.huge)  



---

## splits.denominator

A named constant for the [request.splits()](request.md#request.splits) function. Is used to request the denominator (the number below the line in a fraction) of a splits.

Type

const string

### See also

Related terms: [splits.numerator](#splits.numerator)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [request.splits()](request.md#request.splits)  



---

## splits.numerator

A named constant for the [request.splits()](request.md#request.splits) function. Is used to request the numerator (the number above the line in a fraction) of a splits.

Type

const string

### See also

Related terms: [splits.denominator](#splits.denominator)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [request.splits()](request.md#request.splits)  



---

## text.align_bottom

Vertical text alignment for [box.new()](box.md#box.new), [box.set_text_valign()](box.md#box.set_text_valign), [table.cell()](table.md#table.cell) and [table.cell_set_text_valign()](table.md#table.cell_set_text_valign) functions.

Type

const string

### See also

Related terms: [text.align_center](#text.align_center), [text.align_left](#text.align_left), [text.align_right](#text.align_right), [text.align_top](#text.align_top), [text.format_bold](#text.format_bold), [text.format_italic](#text.format_italic), [text.format_none](#text.format_none), [text.wrap_auto](#text.wrap_auto)  

References: [table.cell()](table.md#table.cell), [table.cell_set_text_valign()](table.md#table.cell_set_text_valign), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right)  



---

## text.align_center

Text alignment for [box.new()](box.md#box.new), [box.set_text_halign()](box.md#box.set_text_halign), [box.set_text_valign()](box.md#box.set_text_valign), [label.new()](built_in_functions.md#label.new) and [label.set_textalign()](built_in_functions.md#label.set_textalign) functions.

Type

const string

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_left](#text.align_left), [text.align_right](#text.align_right), [text.align_top](#text.align_top), [text.format_bold](#text.format_bold), [text.format_italic](#text.format_italic), [text.format_none](#text.format_none), [text.wrap_auto](#text.wrap_auto)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings and formatting 2](../user manual/faq/strings_and_formatting.md) | [Arrays 3](../user manual/language/arrays.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right)  



---

## text.align_left

Horizontal text alignment for [box.new()](box.md#box.new), [box.set_text_halign()](box.md#box.set_text_halign), [label.new()](built_in_functions.md#label.new) and [label.set_textalign()](built_in_functions.md#label.set_textalign) functions.

Type

const string

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_center](#text.align_center), [text.align_right](#text.align_right), [text.align_top](#text.align_top), [text.format_bold](#text.format_bold), [text.format_italic](#text.format_italic), [text.format_none](#text.format_none), [text.wrap_auto](#text.wrap_auto)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Other timeframes and data 3](../user manual/concepts/other_timeframes_and_data.md) | [Strategies 4](../user manual/concepts/strategies.md) | [Strings 5](../user manual/concepts/strings.md) | [Time 6](built_in_variables.md#time) | [Data structures 7](../user manual/faq/data_structures.md) | [Programming 8](../user manual/faq/programming.md) | [Strings and formatting 9](../user manual/faq/strings_and_formatting.md) | [Times, dates, and sessions 10](../user manual/faq/times_dates_and_sessions.md) | [Arrays 11](../user manual/language/arrays.md) | [Enums 12](../user manual/language/enums.md) | [Loops 13](../user manual/language/loops.md) | [Matrices 14](../user manual/language/matrices.md) | [Operators 15](../user manual/language/operators.md) | [To Pine Script® version 6 16](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 17](../user manual/release_notes/release_notes.md) | [Style guide 18](../user manual/writing_scripts/style_guide.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right)  



---

## text.align_right

Horizontal text alignment for [box.new()](box.md#box.new), [box.set_text_halign()](box.md#box.set_text_halign), [label.new()](built_in_functions.md#label.new) and [label.set_textalign()](built_in_functions.md#label.set_textalign) functions.

Type

const string

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_center](#text.align_center), [text.align_left](#text.align_left), [text.align_top](#text.align_top), [text.format_bold](#text.format_bold), [text.format_italic](#text.format_italic), [text.format_none](#text.format_none), [text.wrap_auto](#text.wrap_auto)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Chart information 2](../user manual/concepts/chart_information.md) | [Time 3](built_in_variables.md#time) | [Data structures 4](../user manual/faq/data_structures.md) | [Strings and formatting 5](../user manual/faq/strings_and_formatting.md) | [Arrays 6](../user manual/language/arrays.md) | [To Pine Script® version 6 7](../user manual/migration_guides/to_pine_version_6.md) | [Release notes 8](../user manual/release_notes/release_notes.md) | [Text and shapes 9](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_style()](built_in_functions.md#label.set_style), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left)  



---

## text.align_top

Vertical text alignment for [box.new()](box.md#box.new), [box.set_text_valign()](box.md#box.set_text_valign), [table.cell()](table.md#table.cell) and [table.cell_set_text_valign()](table.md#table.cell_set_text_valign) functions.

Type

const string

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_center](#text.align_center), [text.align_left](#text.align_left), [text.align_right](#text.align_right), [text.format_bold](#text.format_bold), [text.format_italic](#text.format_italic), [text.format_none](#text.format_none), [text.wrap_auto](#text.wrap_auto)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [table.cell()](table.md#table.cell), [table.cell_set_text_valign()](table.md#table.cell_set_text_valign), [text.align_center](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_center), [text.align_left](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_left), [text.align_right](https://www.tradingview.com/pine-script-reference/v6/#const_text.align_right)  



---

## text.format_bold

A named constant for use with the `text_formatting` parameter of the `label.new()`, `box.new()`, `table.cell()`, and `*set_text_formatting()` functions. Makes the text bold.

Type

const text_format

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_center](#text.align_center), [text.align_left](#text.align_left), [text.align_right](#text.align_right), [text.align_top](#text.align_top), [text.format_italic](#text.format_italic), [text.format_none](#text.format_none), [text.wrap_auto](#text.wrap_auto)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Lines and boxes 3](../user manual/visuals/lines_and_boxes.md) | [Text and shapes 4](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), [table.cell()](table.md#table.cell)  



---

## text.format_italic

A named constant for use with the `text_formatting` parameter of the `label.new()`, `box.new()`, `table.cell()`, and `*set_text_formatting()` functions. Italicizes the text.

Type

const text_format

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_center](#text.align_center), [text.align_left](#text.align_left), [text.align_right](#text.align_right), [text.align_top](#text.align_top), [text.format_bold](#text.format_bold), [text.format_none](#text.format_none), [text.wrap_auto](#text.wrap_auto)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Lines and boxes 2](../user manual/visuals/lines_and_boxes.md) | [Text and shapes 3](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), [table.cell()](table.md#table.cell)  



---

## text.format_none

A named constant for use with the `text_formatting` parameter of the `label.new()`, `box.new()`, `table.cell()`, and `*set_text_formatting()` functions. Signifies no special text formatting.

Type

const text_format

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_center](#text.align_center), [text.align_left](#text.align_left), [text.align_right](#text.align_right), [text.align_top](#text.align_top), [text.format_bold](#text.format_bold), [text.format_italic](#text.format_italic), [text.wrap_auto](#text.wrap_auto)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Text and shapes 2](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), [table.cell()](table.md#table.cell)  



---

## text.wrap_auto

Automatic wrapping mode for [box.new()](box.md#box.new) and [box.set_text_wrap()](box.md#box.set_text_wrap) functions.

Type

const string

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_center](#text.align_center), [text.align_left](#text.align_left), [text.align_right](#text.align_right), [text.align_top](#text.align_top), [text.format_bold](#text.format_bold), [text.format_italic](#text.format_italic), [text.format_none](#text.format_none)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Strings and formatting 2](../user manual/faq/strings_and_formatting.md)  

References: [box.new()](box.md#box.new), [box.set_text()](box.md#box.set_text), [box.set_text_wrap()](box.md#box.set_text_wrap)  



---

## text.wrap_none

Disabled wrapping mode for [box.new()](box.md#box.new) and [box.set_text_wrap()](box.md#box.set_text_wrap) functions.

Type

const string

### See also

Related terms: [text.align_bottom](#text.align_bottom), [text.align_center](#text.align_center), [text.align_left](#text.align_left), [text.align_right](#text.align_right), [text.align_top](#text.align_top), [text.format_bold](#text.format_bold), [text.format_italic](#text.format_italic), [text.format_none](#text.format_none)  

References: [box.new()](box.md#box.new), [box.set_text()](box.md#box.set_text), [box.set_text_wrap()](box.md#box.set_text_wrap)  



---

## true

Literal representing one of the values a [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool) variable can hold, or an expression can evaluate to when it uses comparison or logical operators.

Remarks

See the User Manual for [comparison operators](https://www.tradingview.com/pine-script-docs/language/operators/#comparison-operators) and [logical operators](https://www.tradingview.com/pine-script-docs/language/operators/#logical-operators).

### See also

Related terms: [false](#false)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Alerts 2](../user manual/concepts/alerts.md) | [Bar states 3](../user manual/concepts/bar_states.md) | [Chart information 4](../user manual/concepts/chart_information.md) | [Inputs 5](../user manual/concepts/inputs.md) | [Libraries 6](../user manual/concepts/libraries.md) | [Non-standard charts data 7](../user manual/concepts/non_standard_charts_data.md) | [Other timeframes and data 8](../user manual/concepts/other_timeframes_and_data.md) | [Repainting 9](../user manual/concepts/repainting.md) | [Sessions 10](../user manual/concepts/sessions.md) | [Strategies 11](../user manual/concepts/strategies.md) | [Strings 12](../user manual/concepts/strings.md) | [Time 13](built_in_variables.md#time) | [Timeframes 14](../user manual/concepts/timeframes.md) | [The condition of the “X” statement must evaluate to a “bool” value 15](../user manual/errors_and_warnings/CE10101.md) | [The function “X” should be called on each calculation for consistency. It is recommended to extract the call from this scope. 16](../user manual/errors_and_warnings/CW10003.md) | [Memory limits exceeded 17](../user manual/errors_and_warnings/RE10139.md) | [The requested historical offset (X) is beyond the historical buffer’s limit (Y) 18](../user manual/errors_and_warnings/RE10143.md) | [Alerts 19](../user manual/faq/alerts.md) | [Data structures 20](../user manual/faq/data_structures.md) | [Functions 21](../user manual/faq/functions.md) | [FAQ 22](../user manual/faq/general.md) | [Indicators 23](../user manual/faq/indicators.md) | [Other data and timeframes 24](../user manual/faq/other_data_and_timeframes.md) | [Programming 25](../user manual/faq/programming.md) | [Strategies 26](../user manual/faq/strategies.md) | [Strings and formatting 27](../user manual/faq/strings_and_formatting.md) | [Techniques 28](../user manual/faq/techniques.md) | [Times, dates, and sessions 29](../user manual/faq/times_dates_and_sessions.md) | [Variables and operators 30](../user manual/faq/variables_and_operators.md) | [Visuals 31](../user manual/faq/visuals.md) | [Arrays 32](../user manual/language/arrays.md) | [Built-ins 33](../user manual/language/built_ins.md) | [Conditional structures 34](../user manual/language/conditional_structures.md) | [Declaration statements 35](../user manual/language/declaration_statements.md) | [Enums 36](../user manual/language/enums.md) | [Execution model 37](../user manual/language/execution_model.md) | [Identifiers 38](../user manual/language/identifiers.md) | [Loops 39](../user manual/language/loops.md) | [Maps 40](../user manual/language/maps.md) | [Matrices 41](../user manual/language/matrices.md) | [Methods 42](../user manual/language/methods.md) | [Objects 43](../user manual/language/objects.md) | [Operators 44](../user manual/language/operators.md) | [Script structure 45](../user manual/language/script_structure.md) | [Type system 46](../user manual/language/type_system.md) | [User-defined functions 47](../user manual/language/user_defined_functions.md) | [Variable declarations 48](../user manual/language/variable_declarations.md) | [To Pine Script® version 3 49](../user manual/migration_guides/to_pine_version_3.md) | [To Pine Script® version 5 50](../user manual/migration_guides/to_pine_version_5.md) | [To Pine Script® version 6 51](../user manual/migration_guides/to_pine_version_6.md) | [First steps 52](../user manual/primer/first_steps.md) | [Release notes 53](../user manual/release_notes/release_notes.md) | [Backgrounds 54](../user manual/visuals/backgrounds.md) | [Bar coloring 55](../user manual/visuals/bar_coloring.md) | [Bar plotting 56](../user manual/visuals/bar_plotting.md) | [Colors 57](../user manual/visuals/colors.md) | [Fills 58](../user manual/visuals/fills.md) | [Lines and boxes 59](../user manual/visuals/lines_and_boxes.md) | [Overview 60](../user manual/visuals/overview.md) | [Plots 61](../user manual/visuals/plots.md) | [Tables 62](../user manual/visuals/tables.md) | [Text and shapes 63](../user manual/visuals/text_and_shapes.md) | [Debugging 64](../user manual/writing_scripts/debugging.md) | [Limitations 65](../user manual/writing_scripts/limitations.md) | [Profiling and optimization 66](../user manual/writing_scripts/profiling_and_optimization.md) | [Style guide 67](../user manual/writing_scripts/style_guide.md)  

References: [bool](https://www.tradingview.com/pine-script-reference/v6/#type_bool)  



---

## xloc.bar_index

A constant that specifies how functions that create and modify Pine drawings interpret x-coordinates. If `xloc = xloc.bar_index`, the drawing object treats each x-coordinate as a `bar_index` value.

Type

const string

### See also

Related terms: [xloc.bar_time](#xloc.bar_time)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Programming 2](../user manual/faq/programming.md) | [Strings and formatting 3](../user manual/faq/strings_and_formatting.md) | [Techniques 4](../user manual/faq/techniques.md) | [Release notes 5](../user manual/release_notes/release_notes.md) | [Lines and boxes 6](../user manual/visuals/lines_and_boxes.md) | [Limitations 7](../user manual/writing_scripts/limitations.md)  

References: [xloc.bar_time](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_time), [line.new()](line.md#line.new), [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), [polyline.new()](polyline.md#polyline.new), [line.set_xloc()](line.md#line.set_xloc), [label.set_xloc()](built_in_functions.md#label.set_xloc)  



---

## xloc.bar_time

A constant that specifies how functions that create and modify Pine drawings interpret x-coordinates. If `xloc = xloc.bar_time`, the drawing object treats each x-coordinate as a UNIX timestamp, expressed in milliseconds.

Type

const string

### See also

Related terms: [xloc.bar_index](#xloc.bar_index)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Inputs 2](../user manual/concepts/inputs.md) | [Libraries 3](../user manual/concepts/libraries.md) | [Other timeframes and data 4](../user manual/concepts/other_timeframes_and_data.md) | [Sessions 5](../user manual/concepts/sessions.md) | [Strategies 6](../user manual/concepts/strategies.md) | [Strings 7](../user manual/concepts/strings.md) | [Time 8](built_in_variables.md#time) | [Data structures 9](../user manual/faq/data_structures.md) | [Strategies 10](../user manual/faq/strategies.md) | [Techniques 11](../user manual/faq/techniques.md) | [Times, dates, and sessions 12](../user manual/faq/times_dates_and_sessions.md) | [Visuals 13](../user manual/faq/visuals.md) | [Objects 14](../user manual/language/objects.md) | [Script structure 15](../user manual/language/script_structure.md) | [Variable declarations 16](../user manual/language/variable_declarations.md) | [Lines and boxes 17](../user manual/visuals/lines_and_boxes.md) | [Text and shapes 18](../user manual/visuals/text_and_shapes.md) | [Debugging 19](../user manual/writing_scripts/debugging.md)  

References: [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index), [line.new()](line.md#line.new), [label.new()](built_in_functions.md#label.new), [box.new()](box.md#box.new), [polyline.new()](polyline.md#polyline.new), [line.set_xloc()](line.md#line.set_xloc), [label.set_xloc()](built_in_functions.md#label.set_xloc), [xloc.bar_index](https://www.tradingview.com/pine-script-reference/v6/#const_xloc.bar_index)  



---

## yloc.abovebar

A named constant that specifies the algorithm of interpretation of y-value in function [label.new()](built_in_functions.md#label.new).

Type

const string

### See also

Related terms: [yloc.belowbar](#yloc.belowbar), [yloc.price](#yloc.price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Bar states 2](../user manual/concepts/bar_states.md) | [Repainting 3](../user manual/concepts/repainting.md) | [Time 4](built_in_variables.md#time) | [Alerts 5](../user manual/faq/alerts.md) | [Strings and formatting 6](../user manual/faq/strings_and_formatting.md) | [Loops 7](../user manual/language/loops.md) | [Release notes 8](../user manual/release_notes/release_notes.md) | [Overview 9](../user manual/visuals/overview.md) | [Text and shapes 10](../user manual/visuals/text_and_shapes.md) | [Debugging 11](../user manual/writing_scripts/debugging.md) | [Style guide 12](../user manual/writing_scripts/style_guide.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_yloc()](built_in_functions.md#label.set_yloc), [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price), [yloc.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.belowbar)  



---

## yloc.belowbar

A named constant that specifies the algorithm of interpretation of y-value in function [label.new()](built_in_functions.md#label.new).

Type

const string

### See also

Related terms: [yloc.abovebar](#yloc.abovebar), [yloc.price](#yloc.price)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Time 2](built_in_variables.md#time) | [Strings and formatting 3](../user manual/faq/strings_and_formatting.md) | [Overview 4](../user manual/visuals/overview.md) | [Text and shapes 5](../user manual/visuals/text_and_shapes.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_yloc()](built_in_functions.md#label.set_yloc), [yloc.price](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.price), [yloc.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.abovebar)  



---

## yloc.price

A named constant that specifies the algorithm of interpretation of y-value in function [label.new()](built_in_functions.md#label.new).

Type

const string

### See also

Related terms: [yloc.abovebar](#yloc.abovebar), [yloc.belowbar](#yloc.belowbar)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Sessions 2](../user manual/concepts/sessions.md) | [Time 3](built_in_variables.md#time) | [Programming 4](../user manual/faq/programming.md) | [Strings and formatting 5](../user manual/faq/strings_and_formatting.md) | [Techniques 6](../user manual/faq/techniques.md) | [Times, dates, and sessions 7](../user manual/faq/times_dates_and_sessions.md) | [Variable declarations 8](../user manual/language/variable_declarations.md) | [Text and shapes 9](../user manual/visuals/text_and_shapes.md) | [Debugging 10](../user manual/writing_scripts/debugging.md)  

References: [label.new()](built_in_functions.md#label.new), [label.set_yloc()](built_in_functions.md#label.set_yloc), [yloc.abovebar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.abovebar), [yloc.belowbar](https://www.tradingview.com/pine-script-reference/v6/#const_yloc.belowbar)  



---
