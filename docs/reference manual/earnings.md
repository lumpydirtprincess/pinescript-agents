# Earnings

## earnings.actual

A named constant for the [request.earnings()](request.md#request.earnings) function. Is used to request the earnings value as it was reported.

Type

const string

### See also

Related terms: [earnings.estimate](#earnings.estimate), [earnings.future_eps](#earnings.future_eps), [earnings.future_period_end_time](#earnings.future_period_end_time), [earnings.future_revenue](#earnings.future_revenue), [earnings.future_time](#earnings.future_time), [earnings.standardized](#earnings.standardized)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Data structures 3](../user manual/faq/data_structures.md) | [Declaration statements 4](../user manual/language/declaration_statements.md)  

References: [request.earnings()](request.md#request.earnings)  



---

## earnings.estimate

A named constant for the [request.earnings()](request.md#request.earnings) function. Is used to request the estimated earnings value.

Type

const string

### See also

Related terms: [earnings.actual](#earnings.actual), [earnings.future_eps](#earnings.future_eps), [earnings.future_period_end_time](#earnings.future_period_end_time), [earnings.future_revenue](#earnings.future_revenue), [earnings.future_time](#earnings.future_time), [earnings.standardized](#earnings.standardized)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [request.earnings()](request.md#request.earnings)  



---

## earnings.future_eps

Returns the estimated Earnings per Share of the next earnings report in the currency of the instrument, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if this data isn't available.

Type

series float

Remarks

This value is only fetched once during the script's initial calculation. The variable will return the same value until the script is recalculated, even after the expected time of the next earnings report.

### See also

Related terms: [earnings.actual](#earnings.actual), [earnings.estimate](#earnings.estimate), [earnings.future_period_end_time](#earnings.future_period_end_time), [earnings.future_revenue](#earnings.future_revenue), [earnings.future_time](#earnings.future_time), [earnings.standardized](#earnings.standardized)  

References: [request.earnings()](request.md#request.earnings)  



---

## earnings.future_period_end_time

Checks the data for the next earnings report and returns the UNIX timestamp of the day when the financial period covered by those earnings ends, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if this data isn't available.

Type

series int

Returns

UNIX time, expressed in milliseconds.

Remarks

This value is only fetched once during the script's initial calculation. The variable will return the same value until the script is recalculated, even after the expected time of the next earnings report.

### See also

Related terms: [earnings.actual](#earnings.actual), [earnings.estimate](#earnings.estimate), [earnings.future_eps](#earnings.future_eps), [earnings.future_revenue](#earnings.future_revenue), [earnings.future_time](#earnings.future_time), [earnings.standardized](#earnings.standardized)  

References: [request.earnings()](request.md#request.earnings)  



---

## earnings.future_revenue

Returns the estimated Revenue of the next earnings report in the currency of the instrument, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if this data isn't available.

Type

series float

Remarks

This value is only fetched once during the script's initial calculation. The variable will return the same value until the script is recalculated, even after the expected time of the next earnings report.

### See also

Related terms: [earnings.actual](#earnings.actual), [earnings.estimate](#earnings.estimate), [earnings.future_eps](#earnings.future_eps), [earnings.future_period_end_time](#earnings.future_period_end_time), [earnings.future_time](#earnings.future_time), [earnings.standardized](#earnings.standardized)  

References: [request.earnings()](request.md#request.earnings)  



---

## earnings.future_time

Returns a UNIX timestamp indicating the expected time of the next earnings report, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if this data isn't available.

Type

series int

Returns

UNIX time, expressed in milliseconds.

Remarks

This value is only fetched once during the script's initial calculation. The variable will return the same value until the script is recalculated, even after the expected time of the next earnings report.

### See also

Related terms: [earnings.actual](#earnings.actual), [earnings.estimate](#earnings.estimate), [earnings.future_eps](#earnings.future_eps), [earnings.future_period_end_time](#earnings.future_period_end_time), [earnings.future_revenue](#earnings.future_revenue), [earnings.standardized](#earnings.standardized)  

References: [request.earnings()](request.md#request.earnings)  



---

## earnings.standardized

A named constant for the [request.earnings()](request.md#request.earnings) function. Is used to request the standardized earnings value.

Type

const string

### See also

Related terms: [earnings.actual](#earnings.actual), [earnings.estimate](#earnings.estimate), [earnings.future_eps](#earnings.future_eps), [earnings.future_period_end_time](#earnings.future_period_end_time), [earnings.future_revenue](#earnings.future_revenue), [earnings.future_time](#earnings.future_time)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md) | [Release notes 3](../user manual/release_notes/release_notes.md)  

References: [request.earnings()](request.md#request.earnings)  



---
