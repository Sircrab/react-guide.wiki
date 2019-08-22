## ECMAScript? I thought it was called Javascript!

You've probably heard about it, that language they use to make webpages with cool animations, colorful backgrounds, amazing transitions and that distinctive responsiveness that you wouldn't find in a page in the early 00's without using something like Flash (ah simpler times). 

It's called Javascript and it's pretty much everywhere now, frontend, backend, you name it.
However not all people know what ECMAScript is! You've probably seen when looking for a tutorial on how to do something with Javascript the acronym ES7 or ES8 or any other number, those actually stand for **E**CMA**S**cript and a version number (sometimes you can even find it with a year attached to it, i.e: ES2017)

So what is ECMAScript and what is its relationship with Javascript?  
Javascript is nothing more than an *implementation* of the ECMAScript specification. ES defines what the language should support, what the syntax is and what functionalities it has. Javascript is simply a language that conforms to that definition as close as possible as it can get. There actually other languages who also implement ES such ActionScript or JScript

There exists different versions of ECMAScript, in fact a new version comes out every year! With new features and changes, these are usually named after the year in which they will be released (i.e: ES2018) or a number (i.e: ES9). Every time a new ES version is released Javascript its usually the first language to implement the new features, thus we refer to such versions as Javascript ES**X**, where the X is the number of the ES version.

For the purposes of this guide, we will explore some interesting features that've appeared since ES7 and onwards, that are particularly useful in ES7.

## Some useful ECMAScript additions
### var, let and const

Previous iterations of Javascript (before ES2015) used the keyword `var` for all declarations of variables. although `var` works perfectly fine for this purpose it has a few properties which are important to understand to avoid possible bugs. 

To understand the properties of `var` it is first important to define *Scope*. Scope is simply a way to refer to the "context" of a certain piece of source code, variables are always defined within a certain context (or scope) in which they exist, can be used and ,in general, makes sense to have them there. Scopes are generally defined by blocks of code (which we usually mark with `{` and `}`) which is referred to as the *lexical scope*.

Variables defined with `var` can have 2 possible scopes. a *Global scope*, that is a scope which is always accessible and always available. In other words, a variable which can be accessed and modified from anywhere.
The other type of scope is a `*Function scope*, when a variable is declared with `var` inside a function it acquires this scope. These kinds of variables can be accessed from within the code block that defines the function, but not outside from it.

Global scope example:
```javascript
{
  var aVariable = 7
}

console.log(aVariable)
//Prints 7, since aVariable is Globally Scoped and accessible outside its block
```

Function scope example:
```javascript
function foo(){
  var aVariable = 8
}

console.log(aVariable)
//Prints a variable not defined error since aVariable is in function scope.
```

While variables declared with `var` don't cause too many troubles when functionally scoped, they can be a source of errors if globally scoped, since they are exposed to the rest of your code to be accessed or modified.

```javascript
var aVariable = 10
{
  var aVariable = 2
}
console.log(aVariable) //Prints 2
```

In order to avoid such behavior, ES2015 introduced 2 new keywords to declare variables: `let` and `const`.

`let` allows you to declare variables that are *locally scoped*, that is: they only exist within the block of code in which they were declared (and all scopes within it).

```javascript
{
  let a = 7
  {
    console.log(a)
    //Prints 7
  }
}
console.log(a)
//Prints undefined variable
```

Notice that since functions are declared within a code block, variables declared with `let` inside a function's definition are also *functionally scoped* (because their local scope is the function's code block).

A variable can be completely redeclared `var`, this means that you within the same scope, you can do things like this.

```javascript
function foo(){
  var aVariable = 3
  console.log(aVariable) //Prints 3
  var aVariable = 5 //Redeclaring the same variable, allowed with var
  console.log(aVariable) //Prints 5
}
```

`let` instead, ensures that within the same scope, variables cannot be redeclared, which is safer.

```javascript
function bar(){
  let aVariable = 3
  console.log(aVariable) //Prints 3
  let aVariable = 5 //Throws error since aVariable is already declared within this scope.
  aVariable = 5 //Reassignment, this is OK
}
```

`const` works pretty much the same as `let` in terms of scopes, variables declared with `const` are *locally scoped* and cannot be redeclared within the same scope. But additionally, a variable declared with `const` cannot be reassigned. This essentially allows you to declare things such as constants in Javascript with a guarantee that they will never be modified.

```javascript
{
  const a = 3
  a = 4 // Error, cannot reassign const
  const a = 4 // Error, cannot redeclare const
  console.log(a) // Prints 3
}
console.log(a) // Error, variable a undeclared
```

Variables declared with `const` must also be immediately assigned.

```javascript
const a 
a = 3
// This produces an error since you cannot declare const without assigning
```

It is important to note that while `const` variables cannot be reassigned, this doesn't mean that the variable itself is immutable. For example, you can modify the properties of an object declared with const just as any other variable.

```javascript
const obj = {
  'name': 'John',
  'number': 123
}
console.log(obj.name) // Prints John
obj.name = "Jeff"
console.log(obj.name) // Prints Jeff
```

As a rule of thumb, unless you have a very good reason to, you should always avoid using `var` to declare your variables. Everything you declare should initially be a `const` and if you find the need to modify it, then change that to a `let`. This will ensure that only things that require a reassignment are given the correct keyword.

## Arrow functions `() => {}`

Arrow functions were introduced in ES6 and represent a different way to write functions. Just as their siblings, regular functions declared with the `function` keyboard, they are *first-class citizens*. That means that they can are treated just like any other variable: they can be assigned, passed as a parameter and be the result of a function.

They are generally considered simply *syntax sugar* for function, since they save you the need to write the keyword `function`, but they have a few differences that are important to have in mind.

First, let's see how you declare one. Arrow functions are declared (in their general form) by the syntax `() => {}` where the parameters are passed within the parenthesis `()` and the body of the function is written within the curly braces `{}`. They can be used anywhere where you would normally write a function.

Example:
```javascript
function foo(arg1) {
  console.log(arg1)
}

let bar = (arg1) => {
  console.log(arg1)
}

foo(7) // Prints 7
bar(7) // Prints 7 
```

Arrow functions are always declared *anonymous*. This means that they do not need a name attached to them in order to be declared, regular functions declared with `function` can either be anonymous (such as those used in callbacks) or named (like in the example above). Notice that you can still name an arrow function by assigning it to a variable.

There are some interesting forms of arrow functions which allow for even more syntactic sugar to be used.

If your arrow function doesn't have its body enclosed with curly braces `{}` then it will only accept a single line which will be used as its return statement.

```javascript
let foo = () => 'This will be returned by this arrow function'
console.log(foo()) //Prints This will be returned by this arrow function
```

If your arrow function only has a single parameter, then you can omit the parenthesis `()`.

```javascript
let foo = arg1 => {
  console.log(arg1)
}
foo(7) // Prints 7
```

### The problem of `this`

The most striking difference between arrow functions and regular functions is their behavior with the `this` keyword.

`this` is a keyword that in the context of regular functions usually refers to the *caller* of the function. This means that whenever we call a function, the object that is making the call is implicitly being passed.

```javascript
const obj = {
  'name': 'John'
  'number': 123,
  'foo': function() {
    console.log(this.name)
  }
}
obj.foo() // Prints John, since the caller of the function is obj.
```

However when you use `this` inside an arrow function, `this` will **always** refer to the *owner* of the arrow function, that is: the object or scope in which the arrow function was declared.

```javascript
let name = 'Jeffrey'
let foo = () => {
  console.log(this.name)
}

let obj = {
  'name': 'John',
  'foo': foo
}

obj.foo() // Prints Jeffrey
```

In general, unless you're going to be using the `this` keyword or things that depend on `this` you can use arrow functions without a care. Only when you need to use `this` you have to be careful with what you want to use.

## Useful methods and operators

### Arrays

ES comes packed with useful methods for arrays which we can take advantage of, a complete reference list can be found at the [following link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) but here are a couple that I've found particularly useful:

#### `map`

`map` is a method which takes an existing array, applies a function over every element of it and returns it as a new array. If the function applied over the elements does not return a value, then it will be replaced with an `undefined`.

```javascript
let a = [1,2,3]
b = a.map( x => 2 * x)
console.log(b) // Prints [2,4,6]
```

#### `filter`

`filter` is a method which takes an existing array, applies a function over every element which must return a boolean (or it will be evaluated to `false`) and then returns a new array with all the elements for which the function evaluated with `true`.

```javascript
let a = [1,2,3]
b = a.filter( x => x > 2)
console.log(b) // Prints [3]
```

#### `reduce`

`reduce` is a method which takes an existing array, and generates a single result from a *reducer function*.
A reducer function is a function that takes 2 parameters: an accumulator and an element from the array. The accumulator persists between the subsequent calls of the reducer function while the element changes as the function is applied to every element of the array. The accumulator will always be the first parameter of your function and the returned value of the function will become its accumulator in the next call.

This method is useful for operations which require taking a piece out of every element in an array or list and arriving to a single result (even if that result is something like an object).

```javascript
let a = [1, 2, 3]
b = a.reduce((accum, element) => accum + element)
console.log(b) // Prints 6

// The execution of the reducer function is as follows:
// 1st element: accum=0, element=1, result => 1
// 2nd element: accum=1, element=2, result => 3
// 3rd element: accum=3, element=3, result => 6
```
#### `every`

`every` is a method that takes an existing array, receives a *test function* as a parameter and outputs a single boolean value. The test value is a function that should return a boolean and is applied to **every** single element of the array, if the result of the test function is `true` for every single element, then `every` returns `true`. Otherwise it returns `false`.

```javascript
let a = [1, 2, 3]
b = a.every(x => x < 6)
console.log(b) //Prints true, since every single value is less than 6
```

#### `some`

`some` is very similar to `every`, it too expects a test function and returns a boolean value, however some return `true` is the test function returns `true` for **some** element of the array, otherwise it returns `false`.

```javascript
let a = [1, 2 ,3]
b = a.some(x => x%2 == 0)
console.log(b) //Prints true, since the element '2' in the array return true for the test function (is pair). 
```

#### `forEach`

Finally there is the `forEach` method, which takes an existing array and expects a function as a parameter. This function is then applied to every single element of the array. The function provided must receive a single parameter which will be the element over which the function will be applied, but can receive 2 additional, optional parameters which are the current index of the element and a reference to the array where `forEach` is being applied.

```javascript
let a = [1, 2, 3]
a.forEach((elem, index, arr) => {
  console.log(elem, index)
})
// Prints (1,0) (2,1) and (3,2) 
```

### Operators

ECMAScript (and Javascript) define a lot of operators which you've probably seen in a lot of different languages. It has arithmetic, bitwise, logical, conditional, [], etc. And those work pretty much exactly as any other place, however there are a few operators that require special attention due to their different behavior or usefulness.

#### Equality and Javascript

Javascript has a strange relationship with equality, since Javascript is an interpreted language most expressions are evaluated at the moment and Javascript in general tries "its best" to make expressions work. This usually is what we want but when it comes to equality, not so much.

Consider the following (and not so original) example:

```javascript
console.log('8' == 8)
```

What do you think it prints out? Anyone with a background in typed languages would probably something along the lines of: "Int and Char (or String) are not the same so of course it will return false!", however you would be wrong (in Javascript). Javascript tries its best to evaluate this expression and reaches the conclusion that the *value* of `'8'` and `8` must be the same, since one can be converted into the other and be the same. Thus the result of that expression is `true`.

It is because of this reason that Javascript provides with 2 special operators: `===` and `!==`. These check that both the value of the expression **and their type** are the same. 

```javascript
console.log('8' === 8)
// Prints false
```

Please be mindful when using equality operators!

#### `in`

Perhaps not so important, but good to know is the `in` operator which allows you to check if a certain element exist within a list or if an object has a certain property (with a few caveats).

```javascript
let a = [1, 2, 3]
console.log(1 in a) // Prints true
console.log(4 in a) // Prints false

let b = {
  'name': 'John'
}

console.log('name' in b) // Prints true
console.log('foo' in b) // Prints false
```

In the case of lists `in` works pretty much as expected, but in the case of objects one must be careful when checking properties with this operator since it will try to look for the property along the entire **prototype chain** which is used for inheritance in objects in Javascript (you can learn more about the prototype chain and the inheritance chain in the [following link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)).

As a personal recommendation, try to avoid using `in` to check for properties in an object (unless you have a good reason of course) and try to use the `hasOwnProperty` method defined for objects.

```javascript
let b = {
  'name': 'John'
}
console.log(b.hasOwnProperty('name')) // Prints true
```

#### `...` spread operator

Ah, here it is. One of my favorites: the spread operator.

This unassuming operator which is represented by an "ellipsis" (`...`), is used to "spread" the contents of a list or array, you can think of spreading as essentially taking away the outermost `[` and `]` of an array but leaving their contents intact.

This has 2 particularly useful applications: Passing lists of arguments and concatenating arrays.

Let's see how we can use this operator for these purposes:

```javascript
let foo = (a, b, c) => {
  console.log(a, b, c)
}

let arr = [1, 2, 3]
foo(...arr) //Prints (1, 2, 3)
```

Here we created an arrow function (`foo`) which receives 3 parameters and prints them. Next we created our array `arr` of 3 numbers. Normally we wouldn't be able to pass this array to our `foo` function since it expects 3 parameters and we only have `arr`. We would have to do something like:

```javascript
foo(arr[0], arr[1], arr[2])
```

Which isn't very readable, however with the spread operator, we have taken this array an *spread* it over the parameters, allowing us to use the array as a list of parameters!

Let's see how we can concatenate arrays using this operator:

```javascript
let a = [1, 2 ,3]
let b = ['a', 'b', 'c']
let c = ['John', ...a, 'Duck', ...b]
console.log(c) //Prints ['John', 1, 2, 3, 'Duck', 'a', 'b', 'c']
```
Both `a` and `b` are 2 arrays with their respective elements. Here we created a new array `c` with a few values of its own ('John' and 'Duck') but also with the contents of both `a` and `b` *spread out* into the contents of `c`. Again, you can of it as taking the outermost `[]` of each array and putting the contents in there.

However if this was all there was to it I wouldn't love the spread operator the way I do. No, there is one additional use case which was introduced in ES2018 (That's ES9) which *made* this operator for me.

You can use `...` with objects!

This means we can use the previous example of concatenating arrays with the spread operator and apply it with objects! Just that instead of concatenating elements, we will be concatenating properties.

```javascript
let foo = {
  'name': 'John',
  'number': 123
}

let bar = {
  'color': 'red',
  'alive': true
}

let baz = {
  ...foo,
  ...bar
}
console.log(baz)
/* Prints {
  'name': 'John',
  'number': 123,
  'color': red,
  'alive': true
} */
```

Now, some of you might have noticed something already. What happens if a property's key is repeated? Which value will then be assigned to that key? The answer is: **The latest assignment of that property's key will be the final value.**

This property then allows for a very interesting (and useful) application of this operator: We can update multiple properties of an object at the same while leaving all the other ones intact!

```javascript
let state = {
  'foo': 3,
  'bar': 'hello',
  'baz': true
}

state = {
  ...state,
  'bar': 'bye',
  'foo': 7
}

console.log(state)
/* Prints {
  'foo': 7,
  'bar': 'bye',
  'baz': true
} */
```

This is particularly useful in cases where you must update an object which represents a state or return a new state based on a previous one (Like in Redux!).

## Classes and Modules

### Classes

To keep it short, Javascript has classes since ES6 and they work pretty much the same as classes in other languages.

You can declare a class:
```javascript
class Example {
  constructor(title) {
    this.title = title
  }
}
let example = new Example('Hey')
```

And extend them:
```javascript
class DetailedExample extends Example {
  constructor(title, description) {
    super(title)
    this.description = description
  }
}
```

You can also have methods and static methods:
```javascript
class AnotherExample {
  constructor(title) {
    this.title = title
  }
  
  output() {
    console.log(this.title)
  }

  static log() {
    console.log('AnotherExample')
  }
}
```

MDN has excellent documentation on how classes work in the [following link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes).

### Modules

We can't keep all of our code in a single place, that'd be chaotic, so we separate it in many different containers or *modules*. Javascript (since ES6) provides support for this. The basics boil down to 2 keywords `export` and `import`.

`export` allows you to define which things a certain JS file will make available to the rest of the world. Anything can be exported: variables, functions, classes, you name it. You can give names to the things you export and they can even be different than the ones you used to define them with the keyword `as`.

```javascript

let foo = 3

let bar = () => { 'Ha ha' }

class Dummy {
  constructor() {
  }
}

export { foo, bar as baz, Dummy }
```

When you want to use the stuff you exported in another file, you `import` it. Keep imports at the top of your file (and hopefully in order). Same as with `export` you can import anything and you can give a different name to the things you import than the one they were exported with.

Imports in general follow the syntax: 
```javascript
import { list, of, stuff, to, import } from 'a/valid/path/to/a/file.js'
```

You can also use a relative path, same as with most path schemes: `.` is the current directory/level and `..` is the previous one.

```javascript
import {foo as myFoo, baz, Dummy} from '../example.js'
```

There are also `default` exports and imports. A default export, is what will get exported when someone uses `import` without specifying a thing to import (without the `{}`). These are particularly useful for exporting classes.

```javascript
// File A
class Test {
  constructor() {}
}

export default Test

// File B
import SomeClass from './fileA.js'
```

Once again, MDN provides excellent documentation on the many different features of modules in Javascript, which you can find in the [following link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules).

#### A note about Node.js

When using modules with projects that use Node (such as React), you can also import folders instead of just files. When this is done, a lookup will begin inside the folder to determine what to import. First a file named `package.json` will be searched and then a file named `index.js`. If no such files are found then you cannot import a folder.

This is particularly useful for structuring imports, as you can simply define the default exports in an `index.js` file for a certain folder as the default exports of the other files that you do want to expose.

If a folder structure was:
```
ModuleA
  index.js
  fileA.js
  fileB.js
  fileC.js
```

And each file had their own default exports, then you could simply define your `index.js` as:

```javascript
import fileA from './fileA.js'
import fileB from './fileB.js'
import fileC from './fileC.js'

export default {
  fileA,
  fileB,
  fileC
}
```

Importing that file would then give you an object which has all the exports of the others, acting effectively as a sort of *container*.

*Note: Since ES6, if you define the property of an object as a variable without a key, then the key of the property will be the name of that variable. That means that the object exported by `index.js` has 3 keys named `fileA`, `fileB` and `fileC`.



## Dealing with Asynchrony: Callbacks

So most instructions we use when programming in any language tend to be synchronous, that is:
1. Instructions are executed one after the other
2. By the time one instruction has started, the previous one has already finished

But it is a fact of life that not all instructions follow these rules, we call these group of instructions asynchronous and they can be the source of a headache if not handled correctly. Since these asynchronous instructions often (if not always) do not follow the second rule described above they can be generate unexpected errors and can be difficult to debug.

For example, let's suppose we want to fetch some user information from a remote database by `id` and return the `name` of that user. If we were to treat this asynchronous operation as synchronous...

```javascript
function getNameById(id) {
  let user = services.getUserById(id)
  if user != null {
    return user.name
  }
  return ""
}
```

... We'd quickly find that our `getNameById` function always returns the empty string `""` (since it is nearly impossible that the instruction returns a result by the time the new instruction has finished). Fortunately, most libraries provide a way to solve this problem: A callback!. What is a callback? A callback is a function that is *called back* when the asynchronous instruction has finished executing (hence the name). The function is usually accepted as an argument of the asynchronous instruction (thanks to the fact that in Javascript/ES functions are first-class citizens) and can be defined in the very same place where they'll be used (or not).

An example of this function with a call would be the following:

```javascript
function getNameById(id, callback) {
  service.getUserById(id, function(user) {
    callback(user.name)
  })
}
```

This time, the function `getNameById` does not directly return the name of the user, but instead it accepts a callback, in which the name will be passed as an argument. Which is ok! Since this function contains an asynchronous operation it too will become asynchronous (and thus needs a callback). Notice how the callback for `service.getUserById` was defined in line with a function.

### Error handling and "Callback Hell"

But what if an error occurs? It could happen that an user is not found or that we don't have an internet connection, in these cases we need to handle such errors or pass them up via the callback.

```javascript
function getNameById(id, callback) {
  service.getUserById(id, function(err, user) {
    if err != null {
      callback(user.name)
    } else {
      callback("")
    }
  })
}
```

So far there isn't much wrong with this method of handling asynchronous operations, but it has its own problems. Let's imagine another case in which we need to gather 3 pieces of information from different remote servers and that each piece is needed for the following request, so if the 3 different services were called A, B and C. It'd go: `A => B => C => result`. Let's see how that looks with callbacks.

``` javascript
function getResults(callback) {
  service.serverA(function(dataFromA) {
    service.serverB(dataFromA, function(dataFromB) {
      service.serverC(dataFromB, function(dataFromC) {
        callback(dataFromC)
      })
    })
  })
}
```

It grew quite a bit, and now if we add some error handling...

``` javascript
function getResults(callback) {
  service.serverA(function(err, dataFromA) {
    if err != null {
      service.serverB(dataFromA, function(err, dataFromB) {
        if err != null {
          service.serverC(dataFromC, function(err, dataFromC) {
            if err != null {
              callback(dataFromC)
            } else {
              callback(null)
            }
          })
        } else {
          callback(null)
        }
      })
    } else {
      callback(null)
    }
  })
}
```

...Well that got ugly fast. This phenomenon of escalating indentation and unreadability of nested callbacks is often called *callback hell* and it can be the source of many bugs since it becomes easy to lose scope of what you're doing.

So... is there a better way to handle asynchronous operations?

## Yes there is! Introducing: Promises

### Promises principles

Promises were introduced in ECMAScript 2015 (Or ES6) but existed way before as part of some libraries that sought to reduce this callback hell problem.

Promises provide a clean and readable way of describing asynchronous operations in a way that *appears* as if they were synchronous (but they aren't). They are basically a representation of an expected value (hence the name promise, because they *promise* to return a value at some point in time), that provide ways of accessing that value once it is ready.

The basic operators of a Promise are two: `.then()` and `.catch()`. `.then()` is what will return us the expected value, and `.catch()` is what will handle errors (hence saving us from some of the confusion of error handling in the middle of our callback waterfall).

Let's assume that our previous `service.getUserById()` was implemented as a Promise, then its usage would be as follows: 

```javascript
getUserById(id)
.then(function(user) {
  return user
})
.catch(function(error) {
  return null
})
```

Which is immediately more readable than the previous callback example with error handling! Notice how the value `user` just has to be returned without having to pass it as an argument in a callback in order for it to be used.

Here is how `getNameById` would look like with promises.

```javascript
function getNameById(id) {
  return service.getUserById(id)
    .then(function(user){
      return user.name
    })
    .catch(function(error){
      return null
    })
}
```

We simply return the same promise that is generated by `getUserById` but we return the `user.name` value in the then block, so that it is that value the one that is returned by the promise once it finishes!

### Promisifying Callbacks

Most libraries today in JavaScript provide their async operations with promises, but in the remote case that you encounter something that still uses callbacks, it is perfectly possible to create a promise that encapsulates that callback, so that you can take advantage of this syntax. In fact, you might even want to create new promises in order to reduce certain common operations in your app.

```javascript
function promisifiedCallback() {
  return new Promise(function(resolve, reject){
    callbackFunction(function(err, result){
      if(err){
        reject(err)
       } else {
        resolve(result)
      }
    })
  })
}
```
Let's analyze the meaning of this function. The `promisifiedCallback` function returns a `Promise` object, which is constructed using a function. This function is what is called to determine the contents of a promise. it contains 2 parameters `resolve` and `reject`, these are function which are called to notify that the promise has either successfully reached a result (`resolve`) or reached an error (`reject`). These are what essentially make a promise pass their values to either a `then` block (with the result) or a `catch` block.

Once inside the body of the function that defines the promise, we can do whatever we want so long as we resolve or reject the promise at some point. In our case, we call a function that expects a callback, aptly called `callbackFunction` and proceed to define a callback as usual. Once inside the body of the callback we can determine if we either received an error or not and then proceed to either *reject* or *resolve* the promise.

This promise object that is generated by this function can then proceed to be used as any other promise, allowing it to be chained or to handle errors in a single catch block.

It is important to note that since this is a very common operation, many javascript libraries and frameworks provide some way to *promisify* callbacks with a much simpler syntax, but they all pretty much do this same procedure underneath.

### Other promises goodies

Promises along with increasing readability and providing a comfortable way of chaining them, also allow for some very interesting operations that can make cases that would be complicated to code with callbacks much easier.

#### Promise.all

Imagine you want to do many different asynchronous tasks (that are implemented as promises) and once **all** of them finish you want to use the results to do something (or handle errors in case something goes wrong). The Promise class provides a perfect method for this called `.all`, which accepts as a parameter a list of promises to be resolved and produces as a result a new promise, which is resolved once all of the promises provided finish and throws an error as soon as any of them produce an error. The results of each of the promises is provided as a list in the same order as the promises were provided in the parameter.

Example:
```javascript
let promise1 = service.promiseServerA
let promise2 = service.promiseServerB
let promise3 = serivce.promiseServerC

Promise.all([promise1, promise2, promise3])
  .then(function([resultA, resultB, resultC]){
    //Do things here with results
  })
  .catch(function(error){
    //error is the error returned by the first promise that failed
  })
```

#### Promise.race

Another useful case is when we want to make many different asynchronous operations (implemented as promises) and we want to catch the first one that finishes. In this case the Promise class provides with a method called `.race` which accepts as a parameter a list of promises and returns a new promise that resolves as soon as any of the provided promises resolve or throws an error (in which case the catch block is triggered).

Example:

```javascript
let promise1 = service.promiseServerA
let promise2 = service.promiseServerB
let promise3 = serivce.promiseServerC

Promise.race([promise1, promise2, promise3])
  .then(function(fastestResult){
    //result of the first promise of the three to resolve
  })
  .catch(function(error){
    //if the first promise to finish throws an error this block is executed
  })
```

It is important to notice that the other promises still finish (with either a result or an error) but are ignored since the only result we were waiting for is the first one.

#### Promise.finally

Added recently in ES9 (ES2018) is the `finally` block for promises, this is a block of code that is always executed once a promise finishes, whether if it finishes with a result or an error. Very similar to the finally block in try/catch used in other languages.

Example:

```javascript
service.promiseServerA()
  .then(function(json){
    //do something with json
  })
  .catch(function(error){
    //do something with error
  })
  .finally(function(){
    console.log("Promise has finished! This will always show!")
  })
```

## `async` and `await`
Since ES8, we have yet another way of describing asynchronous operations defined by the keywords `async` and `await`.

### `async`
`async` is used as a modifier for a function, be it a regular or arrow function. When applied it indicates 2 things:

1. The function will perform an asynchronous operation, therefore it will not wait for the completion of its code block to return, instead it will simply return a `Promise` which will resolve once its execution finishes.
2. The code block that makes the function's definition can now use the `await` keyword

The first point doesn't mean that the function must end with a `return` statement with a promise. It simply means that it will be wrapped inside a promise. The second point implies that you **cannot** use `await` outside of a function with `async` otherwise you will get a syntax error.

`await` is a keyword that is next to expressions (generally promises) which indicates that it will **not** proceed to the next instruction until the expression that its next to has resolved. `await` next to anything that isn't a promise returns immediately (as expected) but when used next to a promise it *awaits* its result and returns it (whether if it resolved or threw an error).

As an example, let's imagine we have 2 functions that return promises `service.promiseA` and `service.promiseB`. These perform asynchronous operations. We can now write an async function like the following one.

```javascript
async function getAsync(service) {
  let resultA, resultB
  try {
    resultA = await service.promiseA
    resultB = await service.promiseB
  }
  catch(err) {
    console.log(err)
  }
  return [resultA, resultB]
}

getAsync(service)
  .then((results) => {
    let [resultA, resultB] = results
    // Do things with results
  })
```

Notice that if a promise resolves correctly in an `await` then it will simply return the value, but if it fails then it will throw an error. If we want to, we can `try` to `catch` that error and do something with them.

If you wish to know more about `async` and `await` I recommend the [following reading](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)








