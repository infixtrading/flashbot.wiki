*The source code for this tutorial can be found at:

[flashbot-dmac-backtest (Scala)](https://github.com/infixtrading/flashbot-scala-examples/tree/master/flashbot-dmac-backtest) or [flashbot-dmac-backtest (Java)](https://github.com/infixtrading/flashbot-java-examples/tree/master/flashbot-dmac-backtest).*

This tutorial shows how to run the "Hello World" of algorithmic trading in Flashbot: Backtesting the Dual Moving Average Crossover strategy.

## 1. Collect BTC/USD data
We'll start by backtesting on 1-min candles for the BTC-USD market on Coinbase. To save this data, make sure that you setup the PostgreSQL database as described on the [Project Setup](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Scala)#8-setup-postgresql-database-for-persisting-data-optional) page.