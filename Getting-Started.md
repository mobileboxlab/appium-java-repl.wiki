# Getting Started
___

[Download](https://github.com/mobileboxlab/appium-java-repl/releases) the latest version (requires JDK 1.8 or newer) and install Appium

Don't have a [AUT](https://www.allacronyms.com/aut/Application_Under_Test)?, don't worry, be happy. There are some pre-compiled test apps available on the [Appium Java-client](https://github.com/appium/java-client/tree/master/src/test/java/io/appium/java_client) project.

## Launching the console

Run:```java -jar appium-repl-X-X-X.jar``` this will open the Appium Java REPL console.

![](https://mobileboxlab.github.io/appium-java-repl/img/c1.png)

Now you can type some Java code and then press Return/Enter. JavaREPL evaluates what you typed and returns the result:

![](https://mobileboxlab.github.io/appium-java-repl/img/c2.png)

If this doesn't work try to run pointing directly to java executable within JDK, like so:

```$[PATH_TO_JDK]/bin/java -jar appium-repl-X-X-X.jar```

## Console Options

All the console options starts with colon *:* and everything else is considered as Java expression. Type the command *:help* in order to get the console options. To exit the interactive session, type *:quit* followed by the return or enter key.

The REPL maintains a history of snippets and commands. You navigate this history to re-enter or edit prior input with the *UP* arrow.

## Start Session

First we'll need to start the Appium server. Open a new terminal a execute:

```appium --session-override --command-timeout=1200```

Or we can use the [Appium GUI](https://bitbucket.org/appium/appium.app/downloads/). Just click the Launch button in the top right-hand corner of the window. After clicking it, you should see some debug information in the center console. Assuming there are no errors or exceptions, it should be up ready to receive a session.

![](https://mobileboxlab.github.io/appium-java-repl/img/appium.gif)

