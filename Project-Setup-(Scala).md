This page describes two different ways to setup a Flashbot project in Scala:

1. [Standalone mode](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Scala)#standalone-mode)
2. [Cluster mode](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Scala)#cluster-mode)

The source code for this tutorial can be found at [flashbot-starter-project](https://github.com/infixtrading/flashbot-scala-examples/tree/master/flashbot-starter-project).

Looking for Java instructions? Go to [Project Setup (Java)](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Java))

## Standalone Mode
We refer to a Flashbot project as "standalone" if the Akka system that it's running on consists of only one node. Flashbot standlone projects can therefore be run on a non-clustered Akka actor system, as is done in this example and in tests.

### 1. Create an SBT project
Start a new SBT project. An easy way to do this is with the `scala-seed` Giter8 template, like this:
```bash
# This tutorial uses the project name "Flashbot Starter Project", which initializes
# the project in a new directory named "flashbot-starter-project".
$ sbt new scala/scala-seed.g8
```

Ensure everything is working by navigating to the directory and running the project. This should print "hello" to the console.
```bash
$ cd flashbot-starter-project
$ sbt run
[info] ... a bunch of logging ...
[info] Running example.Hello
hello
[success] Total time: 1 s, completed Jan 16, 2019 12:59:58 PM
```

### 2. Add the Flashbot dependency
Edit your build.sbt file per the [installation instructions](https://github.com/infixtrading/flashbot#sbt) in the README. This includes adding the Flashbot repository as well as the `flashbot-client` and `flashbot-server` dependencies. This also automatically pulls in Akka as a transitive dependency, which we'll use in our Main class.

Additionally, you should add `fork in run := true` to your project settings. This allows `sbt run` to exit properly.

The final build.sbt should look like [this](https://github.com/infixtrading/flashbot-scala-examples/blob/master/flashbot-starter-project/build.sbt).

### 3. Configuration
Flashbot (and Akka) use [Typesafe Config](https://github.com/lightbend/config) for configuration. Create a file named application.conf in src/main/resources and add the following lines:
```
flashbot {
  engine-root = target/flashbot/engines
}

akka {
  loglevel = INFO
}
```

This configures Flashbot to use the <project_root>/target/flashbot/engines directory for all TradingEngine persistence. This is where all bot state is saved. Note that this is the data storage for the TradingEngine itself, which is separate from the SQL database (PostgresQL or H2) that we'll be using to store market data. Check out the [reference config](https://github.com/infixtrading/flashbot/blob/master/modules/server/src/main/resources/reference.conf) to see all the defaults.

### 4. Launch a simple TradingEngine
First, if you used the Giter8 template, delete the `example` package that comes with it:
```bash
$ rm -rf src/main/scala/example
```

Create a new Scala file (src/main/scala/MarketDataDashboard.scala) that will hold our main app. In it, we'll create a new actor system named "example-system" and a TradingEngine actor with the default props. Then we'll ping the engine to ensure that is started properly. Here's what MarketDataDashboard.scala should look like:

```scala
import akka.actor.ActorSystem
import com.infixtrading.flashbot.client.FlashbotClient
import com.infixtrading.flashbot.core.FlashbotConfig
import com.infixtrading.flashbot.engine.TradingEngine

import scala.concurrent.Await
import scala.concurrent.duration._

object Engine extends App {
  // Load config
  val config = FlashbotConfig.load

  // Create the actor system and trading engine
  val system = ActorSystem("example-system", config.conf)
  val engine = system.actorOf(TradingEngine.props("example-engine"))

  // Create a FlashbotClient
  val client = new FlashbotClient(engine)

  // Ping the trading engine.
  // All client methods have an async version that return a future instead of blocking.
  // In this case, that would be: client.pingAsync() => Future[Pong]
  val pong = client.ping()

  // Log engine start time to stdout
  println(s"Engine started at: ${pong.startedAt}")

  // Gracefully shutdown the system and exit the program.
  val term = Await.ready(system.terminate(), 5.seconds)
  System.exit(if (term.value.get.isSuccess) 0 else 1)
}
```

### 5. Check the engine for signs of life
Executing `sbt run` should result in the following output:

```bash
$ sbt run
[info] ... logging ...
[info] Engine started at: 2019-01-17T23:32:00.533Z
[success] Total time: 5 s, completed Jan 17, 2019 5:32:01 PM
```

### 6. Connect to market data from Coinbase
Now that setup is out of the way, we'll see first-hand how easy it is to build a real-time market data dashboard (including historical data!) by letting Flashbot ingest data directly from an exchange.

Our goal will be to acquire the following data sets for the both the BTC-USD and ETH-USD products on Coinbase:
* Order books (real-time feed)
* Trades (historical AND real-time feed)
* 1-min price data (historical)

The main thing we need to do is add the `flashbot.sources` and `flashbot.ingest` properties to the configuration file (src/main/resources/application.conf). Here's what the additional configs should look like in order to ingest data described above:
```
flashbot {
  ...
  sources {
    # Declares the "btc_usd" and "eth_usd" pairs for the "coinbase" data source.
    coinbase.sources = ["btc_usd", "eth_usd"]
  }

  ingest {
    # Enables live-data ingest for the following data paths:
    #   - "coinbase/btc_usd/book"
    #   - "coinbase/btc_usd/trades"
    #   - "coinbase/eth_usd/book"
    #   - "coinbase/eth_usd/trades".
    enabled = ["coinbase/*/book", "coinbase/*/trades"]

    # Enables historical data backfills for the following data paths:
    #   - "coinbase/btc_usd/candles_1m"
    #   - "coinbase/btc_usd/trades"
    #   - "coinbase/eth_usd/candles_1m"
    #   - "coinbase/eth_usd/trades".
    backfill = ["coinbase/*/candles_1m", "coinbase/*/trades"]

    # Declares that we're not interested in 1-min price data, trade data, and order book data
    # that's older than 180 days, 90 days, and 7 days, respectively. Flashbot's data ingest
    # process will not request data outside of those time ranges, and will also actively delete
    # data that falls out of it's retention period.
    retention = [
      ["*/*/candles_1m", "180d"],
      ["*/*/trades", "90d"],
      ["*/*/book", "7d"]
    ]
  }
  ...
}
```

The above works because Coinbase is a built-in data source. If you implement your own data source, or use a 3rd party one, the same config pattern should work as long as the data source supports the markets and data types we specify. Flashbot will complain they don't.

The last step is to spin up a `DataServer` so that it can perform the actual data ingest based on the config we just created. It only takes one line of code! Go back to MarketDataDashboard.scala and add the following line right below `val system = ...`:
```scala
// Spin up the data server
val dataServer = system.actorOf(DataServer.props(config))
```

We are now ingesting data for the data we requested. But how do we view it? For that, we'll have to request it through the `FlashbotClient`, which is hooked up to the `TradingEngine`. So to link everything together, let's connect the trading engine to the data server. Change the line where we create the trading engine from this:
```scala
val engine = system.actorOf(TradingEngine.props("example-engine", config))
```
to this:
```scala
val engine = system.actorOf(TradingEngine.props("example-engine", config, dataServer))
```

So far, we have declared what data we need in `application.conf`, created a `DataServer` that will get that data for us, connected it to our main `TradinEngine`, and connected to the `TradingEngine` with a `FlashbotClient`.

Now let's see everything in action!

We will want to keep the program running so that the client can poll & print the market data as it's coming in from the data server. Right above the last three lines of `MarketDataDashboard.scala` where we exit the system, replace the `client.pong()` code with the following:
```scala
// Poll and print trades for 10 seconds.
val done = client.pollingMarketData[Trade]("coinbase/btc_usd/trades")
  .runForeach(println)
Await.ready(done, 10 seconds)
```

The source code of file in it's final state can be found [here](https://github.com/infixtrading/flashbot-scala-examples/blob/master/flashbot-starter-project/src/main/scala/MarketDataDashboard.scala):

At last, execute `sbt run` from the command line again. This program will print every live "btc_usd" trade that for 10 seconds. The output of the program should look like this:

```bash
$ sbt run
...
... todo: output
...
```

### 7. Open the dashboard in Grafana
If you haven't yet, [install Grafana](http://docs.grafana.org/installation/). This guide assumes that it's running on localhost:3000 with the default login params (admin/admin). Otherwise you can update any of the following config keys:
* flashbot.grafana.host = <string>
* flashbot.grafana.port = <int>
* flashbot.grafana.username = <string>
* flashbot.grafana.password = <string>

Go to [http://localhost:3000](http://localhost:3000) and select the "Market Data" dashboard from the left main panel. This dashboard, which is managed by the Flashbot engine, shows a real-time view of our data.

<screenshot>

Congrats, you beat level 1!

[In the next section](), we'll use similar Grafana dashboards to run backtests.


## Cluster Mode (Optional)
A clustered Flashbot project is simply a properly configured Akka cluster that runs a number of `DataServer` and `TradingEngine` actors. An Akka cluster consists of nodes that communicate with each other over a network. In this section we'll create multiple Akka nodes, each in its own JVM on a single machine (localhost). In production, these nodes will be on separate machines, but the principle is the same.

In this section, we'll create a cluster of 2 nodes: One that runs a Coinbase market data server, and one that runs a trading engine which consumes data from the first node in order to run a backtest.

### 1. Start in standalone mode
Follow the instructions above to make a standalone Flashbot project. This will be our starting point.

### 2. Configure Akka Cluster
Change application.conf so that it looks like this:
```
flashbot {
  engine-root = target/flashbot_data

}

akka {
  actor {
    provider = "akka.cluster.ClusterActorRefProvider"
  }

  remote {
    log-remote-lifecycle-events = off
    netty.tcp {
      hostname = 127.0.0.1
      port = ${?akka.port}

      bind-hostname = 127.0.0.1
      bind-port = ${?akka.port}
    }
  }

  cluster {
    seed-nodes = [
      "akka.tcp://ClusterSystem@127.0.0.1:2551"
    ]
  }
}
```
