## Closures

A closure is a function bundled together. Look at the following examples where `closure` is used:

```js

function car() {
 var carName = 'Ferrari'

 function printCar() {
   console.log(`Look a ${carName}`)
 }

 return printCar()
}

const myCar = car();
myCar() Outputs: 'Look a Ferrari'

```

In the example above the `printCar` function can access the variables declared in the `car` function. Because the `printCar` function is declared in the lexical environment of the outer function, it has access to its variables. When the execution of the `car` function is done, the scope is not destroyed because closure is making it possible for the inner function to access that variable.

In Javascript it's not possible to declare private variables. But with the concept of closures we can declare variables in outer functions that won't be accessible in the global scope but only to its inner function. Working with closures you can ensure that data stays private, without it anyone using your function/library/framework can maliciously manipulate its inner variables.

Keeping data private is one the use cases closures can be used for. Closures can also be used to create iterators, currying, etc.

The key takeaway is that closures are nested functions which have access to the outer scope.

APA Sources:

- Closures - JavaScript | MDN. (2021, 6 juni). MDN Web Docs. Geraadpleegd op 18 mei 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
- Bzadough, Y. (2019, 13 oktober). Learn JavaScript Closures in 6 Minutes. FreeCodeCamp.Org. Geraadpleegd op 18 mei 2021, van https://www.freecodecamp.org/news/learn-javascript-closures-in-n-minutes/
- Closures in Javascript for beginners. (z.d.). CodinGame. Geraadpleegd op 18 mei 2021, van https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners

Sources links:

- [Closures - MDN Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)
- [Learn Javascript Closures](https://www.freecodecamp.org/news/learn-javascript-closures-in-n-minutes/)
- [Closures in Javascript for beginners](https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners)
