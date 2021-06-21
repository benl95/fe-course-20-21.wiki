## Context

### Global Execution Context

Context is the the global context in which the Javascript code is run. Javascript can be executed in different context. For instance, in the 

browser. When Javascript is run in the browser the code is executed in the environment of the browser. In this example we would get the following result if we would run this code in the console of our browser.

**Code is executed in the context of the browser**

```js

// Google Chrome console

var myName = 'Ben'

if (myName === window.myName) {
  console.log('Hi Ben') // Outputs: 'Hi Ben'
}

```

How come `window.myName` is equal to variable `myName`? This is because when a Javascript engine executes a script, it creates an execution context. When Javascript executes for the first time it checks in which context the code will be executed. In the example above the execution context is the browser and therefore a `global object` `window` is created. When scripts create global variables defined with the var keyword, they're created as members of the global object, `window` in this case.

### Function Execution Context 

The concept of Context also applies to functions. For every function call the Javascript engine creates a new Function Execution Context. 
Instead of creating a global object like in the Global Execution Context the Function Execution Context creates the `arguments` object that contains a reference to all the parameters passed into the function. 

To keep track of all the execution contexts the Javascript engine uses a data structure named call stack. The Global Execution Context is always at the bottom of the stack and all the new execution context is pushed on top of it. When a function's execution is finished it's execution context is also remove from the stack.

APA sources:

- Global object - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 19 februari). MDN Web Docs. 
Geraadpleegd op 18 mei 2021, van https://developer.mozilla.org/en-US/docs/Glossary/Global_object
- Understand the context in javascript. (2020, 23 juli). YouTube. Geraadpleegd op 18 mei 2021, van https://www.youtube.com/watch?v=_JMXlGt3OSo
- Understanding JavaScript Execution Context By Examples. (2020, 30 januari). JavaScript Tutorial. Geraadpleegd op 18 mei 2021, vanhttps://www.javascripttutorial.net/javascript-execution-context/


Sources links:

- [Global object](https://developer.mozilla.org/en-US/docs/Glossary/Global_object)
- [Understand the context in Javascript](https://www.youtube.com/watch?v=_JMXlGt3OSo)
- [Understanding Javascript Execution Context](https://www.javascripttutorial.net/javascript-execution-context/)