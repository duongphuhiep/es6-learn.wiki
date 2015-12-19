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