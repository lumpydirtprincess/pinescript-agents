# Dividends

## dividends.future_amount

Returns the payment amount of the upcoming dividend in the currency of the current instrument, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if this data isn't available.

Type

series float

Remarks

This value is only fetched once during the script's initial calculation. The variable will return the same value until the script is recalculated, even after the expected Payment date of the next dividend.

### See also

Related terms: [dividends.future_ex_date](#dividends.future_ex_date), [dividends.future_pay_date](#dividends.future_pay_date), [dividends.gross](#dividends.gross), [dividends.net](#dividends.net)  



---

## dividends.future_ex_date

Returns the Ex-dividend date (Ex-date) of the current instrument's next dividend payment, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if this data isn't available. Ex-dividend date signifies when investors are no longer entitled to a payout from the most recent dividend. Only those who purchased shares before this day are entitled to the dividend payment.

Type

series int

Returns

UNIX time, expressed in milliseconds.

Remarks

This value is only fetched once during the script's initial calculation. The variable will return the same value until the script is recalculated, even after the expected Payment date of the next dividend.

### See also

Related terms: [dividends.future_amount](#dividends.future_amount), [dividends.future_pay_date](#dividends.future_pay_date), [dividends.gross](#dividends.gross), [dividends.net](#dividends.net)  



---

## dividends.future_pay_date

Returns the Payment date (Pay date) of the current instrument's next dividend payment, or [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) if this data isn't available. Payment date signifies the day when eligible investors will receive the dividend payment.

Type

series int

Returns

UNIX time, expressed in milliseconds.

Remarks

This value is only fetched once during the script's initial calculation. The variable will return the same value until the script is recalculated, even after the expected Payment date of the next dividend.

### See also

Related terms: [dividends.future_amount](#dividends.future_amount), [dividends.future_ex_date](#dividends.future_ex_date), [dividends.gross](#dividends.gross), [dividends.net](#dividends.net)  



---

## dividends.gross

A named constant for the [request.dividends()](request.md#request.dividends) function. Is used to request the dividends return on a stock before deductions.

Type

const string

### See also

Related terms: [dividends.future_amount](#dividends.future_amount), [dividends.future_ex_date](#dividends.future_ex_date), [dividends.future_pay_date](#dividends.future_pay_date), [dividends.net](#dividends.net)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [request.dividends()](request.md#request.dividends)  



---

## dividends.net

A named constant for the [request.dividends()](request.md#request.dividends) function. Is used to request the dividends return on a stock after deductions.

Type

const string

### See also

Related terms: [dividends.future_amount](#dividends.future_amount), [dividends.future_ex_date](#dividends.future_ex_date), [dividends.future_pay_date](#dividends.future_pay_date), [dividends.gross](#dividends.gross)  

User Manual: [Pine Script v6 User Manual (Combined) 1](../user manual/pinescript_v6_user_manual_combined.md) | [Other timeframes and data 2](../user manual/concepts/other_timeframes_and_data.md)  

References: [request.dividends()](request.md#request.dividends)  



---
