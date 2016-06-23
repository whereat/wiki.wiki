React Native is powerful but relies heavily on a lot of highly idiosyncratic conventions. This primer is to help people who are new to the project become familiar with those conventions as quickly as possible so they can start contributing to the mobile part of the codebase. Suggestions for how to make it better very welcome!

__NOTE:__ This primer assumes a pre-existing familiarity with JavaScript and its new (as of mid-2015) syntax defined in [the ECMAScript6 (aka ES2015) specification](http://www.ecma-international.org/ecma-262/6.0/). If you don't have that or would like to brush up, [this workshop](https://github.com/sethvincent/javascripting) from nodeschool.io or [this book by Reginald Braithwaite](https://leanpub.com/javascriptallongesix) are great places to refresh your JavaScript and [this ES6 Overview](https://ponyfoo.com/articles/es6) will familiarize you with the latest JavaScript syntax! :)

# Step 1: React

* Read  [Thinking in React](https://facebook.github.io/react/docs/thinking-in-react.html) and complete the example to-do app in a local file on your machine.

# Step 2: Testing with Enzyme

* Read [this blog post](https://medium.com/airbnb-engineering/enzyme-javascript-testing-utilities-for-react-a417e5e5090f#.ydafgyewx) about the testing framework Enzyme, and peruse [the docs](https://github.com/airbnb/enzyme/tree/master/docs)
* Add tests to your product table example project from Step 1.

# Step 3: Redux

Redux is a state-management library that works very well with React. To fully grok it, we suggest:

* Watch [this slide deck](https://speakerdeck.com/jmorrell/jsconf-uy-flux-those-who-forget-the-past-dot-dot-dot-1) on Flux (the library on which Redux is based).
* Read the [Introduction](http://redux.js.org/docs/introduction/index.html) section of the (excellent!) Redux docs
* Read the [Basics](http://redux.js.org/docs/basics/index.html) section of the Redux docs and complete the example Todo List project locally on your machine
* __Optional:__ Watch [this talk](https://www.youtube.com/watch?v=xsSnOQynTHs) by Redux's author Dan Abramov to gain a deeper appreciation for what motivated the creation of the library and some of the design principles that underpin it

# Step 4: Testing Redux

* Read the [Writing Tests](http://redux.js.org/docs/recipes/WritingTests.html) section of the Redux docs and add mocha and enzyme tests to your TodoList application from Step 3

# Step 5: Redux with Async IO

* Read the [Advanced](http://redux.js.org/docs/advanced/index.html) section of the Redux docs on writing Async reducers with thunks
* Complete the Reddit API project locally on your machine
* __Quiz:__ Make a React-Redux app from scratch that fetches resources from the [Star Wars API](https://swapi.co/) 
and displays them in different ways according to user input. Test all of your code using mocha and enzyme

# Step 5: React Native

* Read the [Getting Started](https://facebook.github.io/react-native/docs/getting-started.html) and [Tutorial](https://facebook.github.io/react-native/docs/tutorial.html#content) sections of the React Native docs
* Complete the MovieProject example app on your local machine, and test it using enzyme

# Step 6: Putting all the pieces together

* Refactor your Star Wars project from Step 4 as a React Native app. Test all of your code using mocha and enzyme.

# Extra Credit: Dan Abramov Videos

Dan Abramov has two widely-acclaimed set of [egghead.io](https://egghead.io/) videos on using React with Redux. Work through them to familiarize yourself with some common idioms and conventions for working with this stack:

* [Getting Started with Redux](https://egghead.io/courses/getting-started-with-redux)
* [Building React Applications with Idiomatic Redux](https://egghead.io/courses/building-react-applications-with-idiomatic-redux)