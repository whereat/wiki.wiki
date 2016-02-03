# Tech Stack Glossary

This is a document intended to help familiarize programmers just joining the where@ project familiarize themselves with the technologies used in the application's several components. It is composed as a collection of links grouped by application component and framework/library/paradigm. We hope to maintain this as a living document.

If you have any questions that aren't answered here, feel free to address them to the [contributors mailing list](https://lists.riseup.net/www/info/whereat-contrib).

# Table of Contents
* [Server](#server)
* [Client](#client)
* [Android](#android)
* [Tooling] (#tooling)
* [Security](#security)
* [Continuous Integration](#ci)
* [Functional Programming](#fb)


________________


<a name="server">

# Server (Scala)

## Akka-Http

* Typesafe's Docs on Akka-Http
  * [Docs TOC](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala.html)
  * [Docs: High Level Server API](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/index.html) See esp. sections on:
    * [Routing DSL Overview](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/overview.html)
    * [Routes](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/routes.html)
    * [Directives](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/directives/index.html)
    * [Route Test Kit](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/testkit.html)
    * [Websockets](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/websocket-support.html)

* Akka-Http Directive References
  * [Basic Directives](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/directives/basic-directives/index.html)
  * [Security Directives](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/directives/security-directives/index.html#securitydirectives)
  * [Directives Alphabetically](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/directives/alphabetically.html)
  * [Directives by Trait](http://doc.akka.io/docs/akka-stream-and-http-experimental/current/scala/http/routing-dsl/directives/by-trait.html)

* For Help / Examples
  * [Akka User Mailing List](https://groups.google.com/forum/#!forum/akka-user)
  * [Introduction to akka](https://ivanyu.me/blog/2015/01/27/introduction-to-akka/)
  * [Akka Streams with Scala!](http://www.typesafe.com/activator/template/akka-stream-scala)
  * [Websockets Server with akka-http](http://blog.scalac.io/2015/07/30/websockets-server-with-akka-http.html) ([Source code](https://github.com/ScalaConsultants/websocket-akka-http/tree/master))
  * [akka-http-scala-js-websocket-chat](https://github.com/jrudolph/akka-http-scala-js-websocket-chat) - Very good websocket fanout example

## Slick 3.0 (FRM SQL library)

* [Docs](http://slick.typesafe.com/doc/3.0.0/)
* [Example Project](https://www.typesafe.com/activator/template/hello-slick-3.0)

## Scala Reference

### Lang
* [Scala for the Impatient](https://owncloud.whereat.io/index.php/s/26Cu6kUcCrG7b9J)
* [Programming In Scala, Odersky](http://www.cs.ucsb.edu/~benh/162_S15/scala/Programming-in-Scala.pdf)
* [Functional Programming In Scala, Chiusano](http://scanlibs.com/functional-programming-in-scala/)
* [Alvin Alexander's Blog](http://alvinalexander.com/scala)
* [Functional Programming Principles in Scala](https://www.coursera.org/course/progfun)

### Asynchrony
* [Futures and Promises - Official Docs](http://docs.scala-lang.org/overviews/core/futures.html)
* [Futures and Promises - Neophyte's Guide](http://danielwestheide.com/blog/2013/01/09/the-neophytes-guide-to-scala-part-8-welcome-to-the-future.html)

### Examples
* [Typesafe Activator Templates](https://www.typesafe.com/activator/templates)
* [Activator Template for Reactive Mapping](http://www.typesafe.com/activator/template/reactive-maps)

## Functional Reactive Programming (FRP)

### ReactiveX

* [The Reactive Manifesto](http://www.reactivemanifesto.org/)
* [Typesafe Webinar on Reactive Streams](https://www.typesafe.com/blog/reactive-streams-webinar)
* [ReactiveX Initiative](http://reactivex.io/)

_______________________

<a name="client">

# Client

## React (Web/Android/iOS)
* [Getting Started Tutorial](http://facebook.github.io/react/docs/tutorial.html)
* [Thinking in React](https://facebook.github.io/react/docs/thinking-in-react.html)

## Marty.js (Flux implementation NOTE: We are moving away from this to Redux)

* [Marty Getting Started Guide](http://martyjs.org/guides/getting-started/)
* [Marty API Docs](http://martyjs.org/api/top-level-api/)

## Redux (state management)
* [Docs](http://rackt.org/redux/)
* [Example projects](http://rackt.org/redux/docs/introduction/Examples.html)
* [Ecosystem](http://rackt.org/redux/docs/introduction/Ecosystem.html)
* [AMAZING Talk by Redux author Dan Abramov](https://www.youtube.com/watch?v=xsSnOQynTHs)
* [Egghead.io video tutorial series by Dan Abramov](https://egghead.io/series/getting-started-with-redux)
* [A ton of example Redux projects](https://github.com/xgrommx/awesome-redux/tree/master/examples)
* ["Those Who Forget the Past..."](https://speakerdeck.com/jmorrell/jsconf-uy-flux-those-who-forget-the-past-dot-dot-dot-1) Talk on Flux (related predecessor to Redux) as an alternative to MVC

## Redux souped up
* [redux-immmutable](https://github.com/gajus/redux-immutable)
* [Full-stack tutorial w/ Immutable.js](http://teropa.info/blog/2015/09/10/full-stack-redux-tutorial.html)
* [React and Redux with TypeScript](http://jaysoo.ca/2015/09/26/typed-react-and-)

## Webpack (web client build tool NOTE: We might use this for Android and iOS too)

* [Webpack Docs](https://webpack.github.io/docs/)
* [Webpack cookbook](https://christianalfoni.github.io/react-webpack-cookbook/)
* [SurviveJS -- Book on React with Webpack](https://survivejs.com/)

## React Native (Just for Android/iOS)
* [FB Guide](https://facebook.github.io/react-native/)
* [Marty Native repo (NOTE: We are moving away from Marty, probably to Redux)](https://github.com/martyjs/marty-native)

# Javascript

## ES6

* [ES6 Features Overview](https://github.com/lukehoban/es6features)
* [ES6 In Depth Blog Series](http://ponyfoo.com/articles/tagged/es6-in-depth)

## Promises

* [HTML5Rocks Tutorial - GREAT](http://www.html5rocks.com/en/tutorials/es6/promises/)
* [Promise.js Site -- Okay](https://www.promisejs.org/)
  * see esp. [section on generators](https://www.promisejs.org/generators)
  * and Alan's leveraging of them in [pogo](https://gist.github.com/happy4crazy/9b9e37007f06e8a23c2a)

## Testing
* [mocha.js](http://mochajs.org/) (testing framwork)
* [sinon.js](http://sinonjs.org/) (mocking library)
* [chai](http://chaijs.com/) (assertion library)
  * [chai-as-promised](http://chaijs.com/plugins/chai-as-promised) (async assertions)
  * [sinon-chai](http://chaijs.com/plugins/sinon-chai) (mocking assertions)
* [marty-test-examples](https://github.com/martyjs/marty-test-examples)
* [react-test-tree](https://github.com/QubitProducts/react-test-tree)

## Chrome Extensions
* [Marty Developer Tools](https://chrome.google.com/webstore/detail/marty-developer-tools/fifcikknnbggajppebgolpkaambnkpae?hl=en)
* [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en)
* [Spoof CORS](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi?hl=en)

_______________________

<a name="android">

# Android Native Client (Java)

## Android Reference
* [Vogella Tutorials](http://www.vogella.com/tutorials/android.html)

## RxJava
* [RxJava Wiki](https://github.com/ReactiveX/RxJava/wiki)
* [Collection of readings on RxJava in Android](https://github.com/ReactiveX/RxJava/wiki/The-RxJava-Android-Module#see-also)
* [Grokking RxJava -- 4 part series](http://blog.danlew.net/2014/09/15/grokking-rxjava-part-1/)
* [FRP on Android Slideshow -- BEST](http://slides.com/yaroslavheriatovych/frponandroid#/)
* [RxJava-Android Examples](https://github.com/kaushikgopal/RxJava-Android-Samples)
* [Jake Wharton talk](https://www.youtube.com/watch?v=aEuNBk1b5OE#t=2480) (jake wharton is probably the best Android programmer going right now)
* [Slide show](https://speakerdeck.com/mttkay/conquering-concurrency-bringing-the-reactive-extensions-to-the-android-platform) and [blog post](http://mttkay.github.io/blog/2013/08/25/functional-reactive-programming-on-android-with-rxjava/) by Matthias Kappler

## Testing RxJava
* [TestSubscriber JavaDocs](http://reactivex.io/RxJava/javadoc/rx/observers/TestSubscriber.html)
* [Blog on using TestSubscriber](https://medium.com/ribot-labs/unit-testing-rxjava-6e9540d4a329)
* [Intro to Rx Testing Guide](http://www.introtorx.com/content/v1.0.10621.0/16_TestingRx.html)

## Retrofit (API Client)

* [Retrofit Docs](http://square.github.io/retrofit/)

## Retrolambda (backport Java 8 Lambdas to Dalvik)

* [Retrolambda repo & guide](https://github.com/evant/gradle-retrolambda)
* [Quickie blog on using Lambdas in Android code](http://zserge.com/blog/android-lambda.html)
* [(Overly?) Exhaustive Tooling Guide](https://hakanyamanyar.wordpress.com/2014/07/08/using-java-8-lambda-expressions-in-android-developer-tools/)

## Testing
* [Robolectric Site](http://robolectric.org/)
  * [Tooling Setup for Robolectric](https://www.bignerdranch.com/blog/triumph-android-studio-1-2-sneaks-in-full-testing-support/)
  * [Vogella Robolectric Tutorial]()
  * [Example Tests](https://github.com/upsight/playhaven-robolectric/tree/master/src/test/java/com/xtremelabs/robolectric)
  * Particularly Tricky Tests:
    * [Testing a Broadcast Manager](https://searchcode.com/codesearch/view/25270441/)
    * [Testing a Broadcast Receiver](http://raptordigital.blogspot.com/2014/02/robolectric-broadcastreceiver-and.html)
    * [Testing a Service](https://github.com/upsight/playhaven-robolectric/blob/master/src/test/java/com/xtremelabs/robolectric/shadows/ServiceTest.java)
    * [Testing With Google Play Services](http://mtdevuk.com/2014/10/21/nullpointerexception-when-using-robolectric-and-google-play-services/)

* Integration Tests -- not used yet
  * Robotium (fast)
    * [Robotium homepage](https://github.com/robotiumtech/robotium)
    * [Getting started tutorial](http://anirudh24seven.github.io/devlog/2015/02/13/robotium-android-studio.html)
  * Espresso (google-made)
    * [Docs](https://code.google.com/p/android-test-kit/wiki/Espresso)
    * [Using Espresso and Robolectric in Android Studio](http://engineering.aweber.com/avoiding-robolectric-shock-while-testing-android-with-gradle-and-espresso/)

* Mockito
  * [Mockito Docs](http://site.mockito.org/mockito/docs/current/org/mockito/Mockito.html)
  * [Mockito Wiki](https://github.com/mockito/mockito/wiki)

* MockWebServer
  * [MockWebserver Docs](https://github.com/square/okhttp/tree/master/mockwebserver)

___________________________

<a name="tooling">

# Tooling
Here is a list of all the tools needed to work with the whereat code. For further information regarding the setup of React Native, please read the [React Native Getting Started Guide](https://facebook.github.io/react-native/docs/getting-started.html).

## Command Line Tools

* [Homebrew](http://brew.sh/) - Package Management
* [Node.js](https://nodejs.org/en/) - JavaScript runtime - `$ brew install node`
* [watchman](https://facebook.github.io/watchman/docs/install.html) - File Watching - `$ brew install watchman`
* [flow](http://flowtype.org/) - JavaScript type checking - `$ brew install flow`
* [n](https://github.com/tj/n) - Node.js version management - `$ npm install -g n`
* [wscat](https://github.com/websockets/wscat) - Command line websocket interaction - `$ npm install -g wscat`
* [react-native](https://facebook.github.io/react-native/docs/getting-started.html#content) - Tools for working with react-native - `npm install -g react-native-cli`

## GUIs

#### Xcode
[Download](https://developer.apple.com/xcode/) and install.

#### IntelliJ Idea
[Download](https://www.jetbrains.com/idea/#chooseYourEdition) and install the community edition and install the following plugins:
* [Scala](https://plugins.jetbrains.com/plugin/?id=1347)
* [SBT](https://plugins.jetbrains.com/plugin/5007?pr=)

#### Android Studio
[Download](http://developer.android.com/sdk/index.html) and select custom setup. Make sure the following are checked:
* Performance (Intel HAXM)
* Android Virtual Device
* Android Support Repository
* Android Support Library

Add `/Users/<user>/Library/Android/sdk/tools/` to your `$PATH`

When starting the Android emulator, you might need to specify the dns-server:
```
emulator -avd reactnative -dns-server 8.8.8.8 -verbose
```

___________________________

<a name="security">

# Security

## General
* [Cryptographic Right Answers (updated) by Tom Ptacek](https://gist.github.com/tqbf/be58d2d39690c3b366ad)

## DDOS
* [Nat Welch blog](https://codewords.recurse.com/issues/three/ddos-and-you)
* [Cloudflare](https://www.cloudflare.com/plans)
* [Cloudflare on Heroku](http://www.higherorderheroku.com/articles/cloudflare-dns-heroku/)

## HPKP
* [MDN Guide](https://developer.mozilla.org/en-US/docs/Web/Security/Public_Key_Pinning)

## HTTP Signatures
* [Protocol](https://tools.ietf.org/html/draft-cavage-http-signatures-00)
* [How Amazon Does It](http://docs.aws.amazon.com/AmazonS3/latest/dev/RESTAuthentication.html)

## SSH
* [Custom Config](http://digitalbarbedwire.com/2015/05/22/securing-against-opensshs-less-then-perfect-defaults/)
* [Which Algo to Use?](https://stribika.github.io/2015/01/04/secure-secure-shell.html)

## Hosting
* [Koumbit](https://www.koumbit.org/en/services/vps)

___________________________

<a name="ci">

# Continuous Integration

## Docker

* [Docs](https://docs.docker.com/)
* [Docker on OSX](https://github.com/brikis98/docker-osx-dev)

## CI Server

## Ansible

* [Docs](http://docs.ansible.com/ansible/index.html)

## Packer

* [Intro to Packer](https://www.packer.io/intro/)
* [Building docker images with Packer](https://www.packer.io/docs/builders/docker.html)

### Go CD

* [Docs](https://www.go.cd/documentation/user/current/index.html)
* [API](https://api.go.cd/current/)

### Using Go with Docker

#### Blog Posts

* [Ken Mugrage, Thoughtworks, 2014](https://www.go.cd/2014/05/18/manage-agents-with-docker.html)
* [Johannes Petzold, Pivotal, 2014](https://blog.pivotal.io/blog/pivotal-cloud-foundry/products/using-docker-for-ci-pipelines)
* [Alex Voitau, 2015](http://engineering.tispr.com/blog/2015/08/19/running-docker-in-gocd-agent-that-runs-in-docker/)

#### Containers

* [gocd-server](https://hub.docker.com/r/gocd/gocd-server/)
* [gocd-agent](https://hub.docker.com/r/gocd/gocd-agent/)

## Roads not Taken

* [Travis](http://docs.travis-ci.com/user/getting-started/)
* [Encryption w/ Travis](http://docs.travis-ci.com/user/encryption-keys/)
* [Travis Heroku deploy](http://docs.travis-ci.com/user/deployment/heroku/)
* [Code Climate](https://codeclimate.com/)
* [Coveralls](https://coveralls.zendesk.com/hc/en-us)
* [Coveralls Gradle Plugin](https://github.com/kt3k/coveralls-gradle-plugin)

____________________________

<a name="#fp">

# Functional Programming

## Why It Matters

* [Dan Abramov Talk on FP in Redux]()
* [David Nolan on the Case for Immutability]()

## How to Start Learning It

* [Mary Rose Cook: A Practical Introduction to Functional Programming](http://maryrosecook.com/blog/post/a-practical-introduction-to-functional-programming)
* [Nodeschool.io: Functional Javascript Workshop](https://github.com/timoxley/functional-javascript-workshop)
* [Matthias Fellesein: Little Schemer](https://7chan.org/pr/src/The_Little_Schemer_4th_2.pdf)

## How to Dig Deep

* [Functional Javascript with Underscore, Fogus](http://exordio.qfb.umich.mx/archivos%20pdf%20de%20trabajo%20umsnh/LIBROS%2014/Functional%20JavaScript.pdf)
* [Functional Programming In Scala, Chiusano](http://scanlibs.com/functional-programming-in-scala)
  * also we have a hard copy!
* [Functional Programming Principles in Scala](https://www.coursera.org/course/progfun)
