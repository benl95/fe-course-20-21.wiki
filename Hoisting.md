## Hoisting

### What is hoisting?

In a figurative sense `hoisting` is the act of moving variable and function declarations to the top of your code, like in the following example:

```js

// Invoke funckyFunc
funkyFunc() // Outputs: 'Funkyyyyyy'

// Declare funkyFunc
function funkyFunc() {
 console.log('Funkyyyyyy')
}
```

Even though `funkyFunc()` is invoked before it is declared it still outputs `'Funkyyyyyy'`. This is made possible by hoisting.

I already told you in the introduction that in the figurative sense hoisting is the act of moving variable and function declarations to the top of your code.
This isn't exactly what happens under the hood of Javascript. When you run your Javascript code it goes through two phases: the compile phase and the execution phase.

During the compile phase the variable and function declarations are stored in memory. When the compile phase completes the execution phase will begin and your code will actually be run. Because variable and function declarations are stored in memory during the compile phase variables and functions can be invoked or assigned a value before they are declared in your development environment.

Let me give you another example to demonstrate this concept:

```js
name = 'Ben'
var name
console.log(name) Output: 'Ben'

```

During the compile phase the var `name` is stored in memory with the value of undefined, when the compile phase is finished the execution phase will begin. During the execution phase Javascript runs through the code line by line. the variable `name` is assigned a value of `'Ben'` before it finally is logged to the console resulting in the output `'Ben'`

Hoisting only hoists variable **declarations**, and not assignments. Look at the following example:

```js
console.log(hoist) // Outputs: undefined
var hoist;
hoist = 'Hoist me bro'

```

In this example the variable declaration is stored in memory and given the place holder value `undefined`. It returns `undefined` because because the variable is executed before it is assigned a value, thus resulting in `undefined`

APA Sources:

- Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 28 april). MDN Web Docs. Geraadpleegd op 18 mei 2021, van  https://developer.mozilla.org/en-US/docs/Glossary/Hoisting

Source links:

- [MDN Docs - Hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)
