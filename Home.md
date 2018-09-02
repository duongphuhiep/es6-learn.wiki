**Disclaimation**

I don't intent to repeat all new ES6 feature here. It is my personal learning. I only note some of features that I DON'T KNOW or confuse about..

# Arrow
```js
// Expression bodies
let arr = [1, 9, 8, 4];
var arr1 = arr.map(v => v + 1); //2,10,9,5
var arr2 = arr.map((v, i) => v + i); //1,10,10,7
var arro = arr.map(v => ({foo: v, bar: v + 1})); //[{"foo":1,"bar":2},{"foo":9,"bar":10},{"foo":8,"bar":9},{"foo":4,"bar":5}]

// Statement bodies
arr.forEach(v => { //do smt with v });

// Lexical this
var bob = {
  _name: "Bob",
  _friends: [],
  printFriends() {
    this._friends.forEach(f =>
      console.log(this._name + " knows " + f));
  }
}

// Lamda expression
let square = x => x * x;
let add = (a, b) => a + b;
let pi = () => 3.1415;
```

# Enhanced Object Literals
bring object literals and class declarations closer together:
* setting the prototype at construction
* shorthand for `foo: foo` assignments
* defining methods
* making super calls
* computing property names with expressions
```js
var obj = {
    // __proto__
    __proto__: theProtoObj,
    // Shorthand for ‘handler: handler’
    handler,
    // Methods
    toString() {
     // Super calls
     return "d " + super.toString();
    },
    // Computed (dynamic) property names
    [ 'prop_' + (() => 42)() ]: 42
};
```

# Template Strings
```js
// String interpolation
let person = {name: 'John Smith'};
let tpl = `My name is ${person.name}.`;

// Basic literal string creation
// double/single quote is normal character
let s1 = `first line"\n"second line`

// Multiline strings
let s2 = `this is
 a multiline
string.`
```

# Destructuring
Allows binding arrays and objects with fail-soft. For convenient function parameters
```js
//Destructured assignment

let [one, two] = [1, 2];
console.log(one, two); //1 2

var list = [ 1, 2, 3 ];
var [ a, , b ] = list;
[ b, a ] = [ a, b ];
console.log(a, b); //3 1

// Fail-soft destructuring
var [a] = [];
a === undefined;

// Fail-soft destructuring with defaults
var [a = 1] = [];
a === 1;

//binding

//let {three, four} = getObjectWithThreeAndFourProperties();
let {three, four} = {three: 3, four:  4};
console.log(three, four); //3 4

//binding with defaults

let {three, four=5} = {three: 3};
console.log(three, four); //3 5
```

Parameter context matching

```js
function f ([ name, val ]) {
    console.log(name, val)
}
function g ({ name: n, val: v }) {
    console.log(n, v)
}
function h ({ name, val }) {
    console.log(name, val)
}
f([ "bar", 42 ])
g({ name: "foo", val:  7 })
h({ name: "bar", val: 42 })
```

# Default + Rest + Spread
Default parameter value
```js
function f(x, y=12) {
  // y is 12 if not passed (or passed as undefined)
  return x + y;
}
f(3) == 15
```
Rest parameters
```js
function f(x, ...y) {
  // y is an Array
  return x * y.length;
}
f(3, "hello", true) == 6
```
Spread array item to arguments
```js
function f(x, y, z) {
  return x + y + z;
}
// Pass each elem of array as argument
f(...[1,2,3]) == 6
```

# For..Of
```js
let arr = [1, 2, 3, 4, 5];
let sum = 0;
for (let v of arr) {
  sum += v;
}
```

# Generator

Generators give you lazy evaluation. You use them by iterating over them, either explicitly with 'for' or implicitly by passing it to any function or construct that iterates. You can think of generators as returning multiple items, as if they return a list, but instead of returning them all at once they return them one-by-one, and the generator function is paused until the next item is requested.

Generators are good for calculating large sets of results (in particular calculations involving loops themselves) where you don't know if you are going to need all results, or where you don't want to allocate the memory for all results at the same time. Or for situations where the generator uses another generator, or consumes some other resource, and it's more convenient if that happened as late as possible.

Another use for generators (that is really the same) is to replace callbacks with iteration. In some situations you want a function to do a lot of work and occasionally report back to the caller. Traditionally you'd use a callback function for this. You pass this callback to the work-function and it would periodically call this callback. The generator approach is that the work-function (now a generator) knows nothing about the callback, and merely yields whenever it wants to report something. The caller, instead of writing a separate callback and passing that to the work-function, does all the reporting work in a little 'for' loop around the generator.

For example, say you wrote a 'filesystem search' program. You could perform the search in its entirety, collect the results and then display them one at a time. All of the results would have to be collected before you showed the first, and all of the results would be in memory at the same time. Or you could display the results while you find them, which would be more memory efficient and much friendlier towards the user. The latter could be done by passing the result-printing function to the filesystem-search function, or it could be done by just making the search function a generator and iterating over the result.

Source: http://stackoverflow.com/a/102632/347051

```js
function* range(start, end, step) {
	while (start < end) {
		yield start;
		start += step;
	}
}

for (let i of range(0, 10, 2)) {
	console.log(i);
}
```

# Proxying

```js
let target = {
    foo: "Welcome, foo"
}
let proxy = new Proxy(target, {
    get (receiver, name) {
       //if original receiver has the property, returns its original value, 
       //otherwise invent the value of this new property 
       return name in receiver ? receiver[name] : `Hello, ${name}`
    }
})
proxy.foo   === "Welcome, foo"
proxy.world === "Hello, world"
```
Proxying a function object
```js
var target = function () { return 'I am the target'; };
var handler = {
  apply: function (receiver, ...args) {
    return 'I am the proxy';
  }
};

var p = new Proxy(target, handler);
p() === 'I am the proxy';
```
# Operators tricks

[source](https://medium.com/devblogcamp/hacking-javascript-with-operators-31bdf808289)

## Short-circuit evaluation
```
if (canBuy) {
 buy(); //return "Buy"
}
// you can code like this
canBuy && buy(); //return "Buy"
```

## Converting to boolean using !! operator
```
function setCanPrint(quantity) {
  return !!quantity;
}
console.log(setCanPrint(1)); // true
console.log(setCanPrint(undefined)); // false
```

## + operator to convert a string to number
```
console.log(+'123'); // 123
console.log(+'12a'); // NaN
console.log(+new Date()) // 1491563677307
```

## Default values using || operator
If the first parameter returns false the second one will be used as a default value



