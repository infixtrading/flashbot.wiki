In this tutorial we will write a custom market making trading strategy. We'll first run backtests on historical data and then launch it as a bot on live Coinbase order book data.

*All code snippets are in Scala. The equivalent Java code can be found in the example source code. The source for this tutorial is at: [flashbot-market-maker (Scala)](https://github.com/infixtrading/flashbot-scala-examples/tree/master/flashbot-market-maker) or [flashbot-market-maker (Java)](https://github.com/infixtrading/flashbot-java-examples/tree/master/flashbot-market-maker).*

## 1. Create a new strategy class
In a new file at src/main/scala/MarketMaker.scala (or src/main/java/MarketMaker.java), create a class that extends `Strategy`:
```scala
```