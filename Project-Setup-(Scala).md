This page describes two different ways to setup a Flashbot project in Scala:

1. [Standalone mode](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Scala)#standalone-mode)
2. [Cluster mode](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Scala)#cluster-mode)

Looking for Java instructions? Go to [Project Setup (Java)](https://github.com/infixtrading/flashbot/wiki/Project-Setup-(Java))

## Standalone Mode

### 1. Create an SBT project
Start a new SBT project. An easy way to do this is with the `scala-seed` Giter8 template, like this:
```bash
# This tutorial uses the project name "Flashbot Scala Example", which initializes
# the project in a new directory named "flashbot-scala-example".
$ sbt new scala/scala-seed.g8
```

Ensure everything is working by navigating to the directory and running the project. This should print "hello" to the console.
```bash
$ cd flashbot-scala-example
$ sbt run
[info] ... a bunch of logging ...
[info] Running example.Hello
hello world
[success] Total time: 1 s, completed Jan 16, 2019 12:59:58 PM
```

### 2. Add the Flashbot dependency
In the build.sbt, change the `libraryDependencies` line to:
```
libraryDependencies ++= Seq(scalaTest % Test,
  "com.infixtrading" %% "flashbot-client" % "0.1.1",
  "com.infixtrading" %% "flashbot-server" % "0.1.1"
)
```

Along with the main Flashbot server components, and the Flashbot JVM client, this also pulls in Akka as a transitive dependency.

### 3. Create a TradingEngine
First, if you used the Giter8 template, delete the Hello.scala file that comes with it:
```bash
$ rm src/main/scala/example/Hello.scala
```

## Cluster Mode

