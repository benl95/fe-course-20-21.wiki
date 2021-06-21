## Scope

### What is scope?

Scope is the current context of execution. It manages the context in which variables and expression are visible or can be referenced.
In short scope manages variable accessibility. In Javascript there are different kinds of scopes, for example:

**Block scope**

```js

if (name != name) {
  let name = 'Ben'
  console.log(name) // Outputs: 'Ben'
}

console.log(name) // ReferenceError: name is not defined

```

In the example above the variable `name` can be logged to the console, but outside the code block the variable isn't accessible anymore.
This is what we call `block scoped` in Javascript. The code block creates a scope for the variable `name`, making it only accessible within the scope of the block statement.

When we create a function in Javascript the variables inside the function are scoped to that function as well. This is called `function scope` In Javascript. Variables inside the function are only accessible inside the function. For example:

**Function scope**

```js

function multiplyNum() {
  let num = 10
  console.log(num * 2) // Outputs: 10
}

console.log(num * 2) // ReferenceError: num is undefined

```

When we are working in modules in Javascript the variables declared inside that module are scoped to that module as well, unless specifically exported using `export`. For example: 

**Module Scope**

```js

// File: auth.js

const token = getToken()
console.log(token) // Outputs: 12345

// File: index.js

import './auth.js'

console.log(token) // referenceError: token is undefined

```

In the example above the variable token is only accessible within the `global scope` of the module `auth.js`. The variable `token` can be accessed in `index.js` when it is explicitly exported like in following example:

```js

// File: auth.js

export const token = getToken()
console.log(token) // Outputs: 12345

// File: index.js

import { token } from './auth.js'

console.log(token) // Outputs: 12345

```

In the last paragraph you heard me talking about `global scope`. Global scope is the outermost scope, this means that any variable that is declared in the `global scope` is accessible from within any scope. For example:

**Global scope**

```js

let lastName = 'Langenberg' // The variable lastName is declared in the Global scope

function printLastName() {
  console.log(lastName) // Outputs: 'Langenberg'
}

```

And lastly we got `lexical scope`. Lexical scope means that a variable defined outside a function can be accessible inside another function defined after the variable declaration. Lets say we create a function inside a function and try to access the variable in the outer function like in the following example:

**Lexical scope** 

```js

function getName() {
  let name = 'Ben'

  function printFullName() {
    console.log(`${name} Langenberg`)
 }

 return printFullName()
}

getName() // Outputs: 'Ben Langenberg'

```

Sources in APA:

- Scope - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2020, 15 september). MDN Web Docs. Geraadpleegd op 18 mei 2021, van  https://developer.mozilla.org/en-US/docs/Glossary/Scope
- Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. Geraadpleegd op 18 mei 2021, van  https://dmitripavlutin.com/javascript-scope/

Sources links:

- [MDN Docs - Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
- [A Simple Explanation of Scope in Javascript](https://dmitripavlutin.com/javascript-scope/)


