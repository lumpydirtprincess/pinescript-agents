# Bar coloring

The [barcolor()](../../reference manual/misc.md#barcolor) function colors bars on the main chart, regardless of whether the script is running in the main chart pane or a separate pane.

The function’s signature is:

```
barcolor(color, offset, editable, show_last, title, display) → void
```

The coloring can be conditional because the `color` parameter accepts “series color” arguments.

The following script renders _inside_ and _outside_ bars in different colors:

![image](https://www.tradingview.com/pine-script-docs/_astro/BarColoring-1.BVBRLjUu_24IaDi.webp)

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`//@version=6
indicator("barcolor example", overlay = true)
isUp = close > open
isDown = close <= open
isOutsideUp = high > high[1] and low < low[1] and isUp
isOutsideDown = high > high[1] and low < low[1] and isDown
isInside = high < high[1] and low > low[1]
barcolor(isInside ? color.yellow : isOutsideUp ? color.aqua : isOutsideDown ? color.purple : na)
`

Note that:

- The [na](https://www.tradingview.com/pine-script-reference/v6/#var_na) value leaves bars as is.
- In the [barcolor()](../../reference manual/misc.md#barcolor) call, we use embedded [?:](https://www.tradingview.com/pine-script-reference/v6/#op_%7Bquestion%7D%7Bcolon%7D) ternary operator expressions to select the color.

[Previous\\
**Backgrounds**](../visuals/backgrounds.md) [Next\\
**Bar plotting**](../visuals/bar_plotting.md)

- [Pine Q&A chat](https://www.tradingview.com/chat/#BfmVowG1TZkKO235)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/pine-script) ↗
- [Telegram](https://t.me/PineCodersQA) ↗
- [Reddit](https://www.reddit.com/r/TradingView/) ↗
