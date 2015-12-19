# Arrow
```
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