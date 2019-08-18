# How to use the Syntax

I have designed the bot to be as simple as I can however still leave room for future additions if needed, but the main purpose of the syntax is to stay simple and have default methods to open and close positions.

Items **LEFT** of the **=** are **ALWAYS** the same as the example syntax below...

Items on the **RIGHT** of the **=** are **ALWAYS** _UPPERCASE_ and are definable to a certain extent.

**Currently you are able to define the following options:**

- **symbol** = **BTCUSD , ETHUSD, XRPUSD, EOSUSD**
- **direction** = **BUY** or **SELL**
- **amount** = Any integer greater than 10
- **close_position** = **TRUE** or **FALSE** (If an alert is fired where this is = TRUE it will only close the open position, if FALSE it will ignore)
- **flip_position** = **TRUE** or **FALSE** (IF an alert is fired where this is = TRUE it will close current position and open an opposite position in the direction the alert states with the amount the alert states.) 

_**Example TradingView Syntax**_

```
exchange = BYBIT
symbol = XRPUSD
direction = SELL
amount = 10
order_type = MARKET
close_position = FALSE
flip_position = TRUE
```