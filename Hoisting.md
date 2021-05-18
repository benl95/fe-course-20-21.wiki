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

Even though `funkyFunc()` is invoked before it is declared it still outputs `'Funkyyyyyy'`. This is made possible by hoisting, even though `funkyFunc` is declared after it's invoked the function declaration is moved to the top of the code when it is executed. 

I already told you in the introduction that in the figurative sense hoisting is the act of moving variable and function declarations to the top of your code.
This isn't exactly what happens under the hood of Javascript. When you run your Javascript code it goes through two phases: the compile phase and the execution phase.

During the compile phase the variable and function declarations are stored in memory. When the compile phase completes it will the execution phase will begin and your code will actually be run. Because variable and function declarations are stored in memory during the compile phase you can invoke a function before you declare it.

Hoisting only hoists declarations though, and not assignments to variables. Look at the following example:

```js
console.log(hoist) // Outputs: undefined
var hoist;
hoist = 'Hoist me bro'

```

In this example the variable declaration is stored in memory and not the variable assignment. It returns `undefined` because the Javascript engine uses the value `undefined` as a placeholder for the coming assignment `Hoist me bro`.

### let and const
