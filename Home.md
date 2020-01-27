Welcome to the Flashbot documentation!




The best way to learn Flashbot right now is by following along to the getting started tutorials below. The source code for each section can be found at the [Flashbot Java Examples](https://github.com/infixtrading/flashbot-java-examples) and [Flashbot Scala Examples](https://github.com/infixtrading/flashbot-scala-examples) repos.

**Documentation Contents**

* [Tutorials](https://github.com/infixtrading/flashbot/wiki#getting-started-tutorials)
  * [Project Setup](https://github.com/infixtrading/flashbot/wiki#1-project-setup)
  * [Market Data Dashboard](https://github.com/infixtrading/flashbot/wiki#2-market-data-dashboard)
  * [Backtesting](https://github.com/infixtrading/flashbot/wiki#3-backtesting)
  * [Launching a Bot](https://github.com/infixtrading/flashbot/wiki#4-launching-a-bot)
  * [Custom Market Making Strategy](https://github.com/infixtrading/flashbot/wiki#5-custom-market-making-strategy)
  * [Deploying to AWS](https://github.com/infixtrading/flashbot/wiki#6-deploying-to-aws)
* [Custom Strategies](https://github.com/infixtrading/flashbot/wiki/Custom-Strategies)
  * [Basics]()
  * [Trading Sessions]()
  * [Guarantees]()
* [Custom Data Sources](https://github.com/infixtrading/flashbot/wiki/Custom-Data-Sources)
* [Concepts](https://github.com/infixtrading/flashbot/wiki/Concepts)

****

## Getting Started Tutorials
Flashbot is not a pre-packaged program. Rather, it's a framework for building your own trading systems on the JVM. Don't worry if you're not an expert in Java though, one of the main goals of this project is to simplify real-world algorithmic trading (while making no compromises in power).

This section contains a series of tutorials that walkthrough a typical Flashbot project. We'll start with an empty Java/Scala project, then collect some historical & live market data feeds, and by the end of the series we will have built a fully deployed market-making strategy to an AWS cluster, complete with backtesting and monitoring through a real-time dashboard.

### 1. Project Setup
This tutorial shows how to start a new Flashbot project and how to interact with it using the `FlashbotClient`.

* [Java tutorial](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Java)) ([source](https://github.com/infixtrading/flashbot-java-examples/tree/master/flashbot-starter-project))
* [Scala tutorial](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Scala)) ([source](https://github.com/infixtrading/flashbot-scala-examples/tree/master/flashbot-starter-project))

### 2. Market Data Dashboard
This tutorial will show the basics of ingesting data (trades, candles, and order books). We'll also setup a SQL database for market data persistence and a Grafana dashboard for browsing that data.

### 3. Backtesting
Backtesting and optimizing strategies is a core use case of Flashbot. This tutorial explains the basics of how a backtest is run, either programmatically using the `FlashbotClient` class or interactively through the dashboard. We'll demonstrate by collecting Coinbase data and running backtests on the built-in DMAC crossover strategy.

* [Tutorial](https://github.com/infixtrading/flashbot/wiki/Backtesting-a-Built-In-Strategy) ([Java source](https://github.com/infixtrading/flashbot-java-examples/tree/master/flashbot-dmac-backtest), [Scala source](https://github.com/infixtrading/flashbot-scala-examples/tree/master/flashbot-dmac-backtest))

### 4. Launching a Bot
So far we've seen how to backtest strategies on historical data. Now that we have selected a strategy and found optimal parameters, it's time to launch the strategy on live data by creating a bot.

* [Tutorial](https://github.com/infixtrading/flashbot/wiki/Managing-Bots) ([Java source](https://github.com/infixtrading/flashbot-java-examples/tree/master/flashbot-bots), [Scala source](https://github.com/infixtrading/flashbot-scala-examples/tree/master/flashbot-bots))

### 5. Custom Market Making Strategy
The built-in DMAC strategy is great, but if you're using Flashbot, you're probably looking to develop more advanced strategies. So, now that we're comfortable with the basics, let's start the real fun.

In this tutorial we'll create a custom market-making strategy and run it on live order book data. Additionally, we'll backtest on historical candle data, simulate exchange fees and latency, write emit custom metrics/reports, and setup fail-safes that shut down the strategy when it detects anomalous market conditions or unreachable exchanges.

* [Tutorial](https://github.com/infixtrading/flashbot/wiki/Custom-Strategy:-Market-Making) ([Java source](https://github.com/infixtrading/flashbot-java-examples/tree/master/flashbot-market-maker), [Scala source](https://github.com/infixtrading/flashbot-scala-examples/tree/master/flashbot-market-maker))

### 6. Deploying to AWS
Now that we have a custom market making strategy working locally, we'll go through the process of deploying it on a cluster of AWS servers. We'll use just 2 nodes this time. One which is responsible for ingesting and serving market data, and another which manages and runs the live bot.

* [Tutorial](https://github.com/infixtrading/flashbot/wiki/Deploying-to-AWS)