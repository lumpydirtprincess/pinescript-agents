# To Pine Script® version 2

Pine Script version 2 is fully backwards compatible with version 1. As a result, all v1 scripts can be converted to v2 by adding the `//@version=2` annotation to them.

An example v1 script:

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`study("Simple Moving Average", shorttitle="SMA")
src = close
length = input(10)
plot(sma(src, length))
`

The converted v2 script:

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`//@version=2
study("Simple Moving Average", shorttitle="SMA")
src = close
length = input(10)
plot(sma(src, length))
`

[Previous\\
**To Pine Script® version 3**](../migration_guides/to_pine_version_3.md)

- [Pine Q&A chat](https://www.tradingview.com/chat/#BfmVowG1TZkKO235)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/pine-script) ↗
- [Telegram](https://t.me/PineCodersQA) ↗
- [Reddit](https://www.reddit.com/r/TradingView/) ↗
