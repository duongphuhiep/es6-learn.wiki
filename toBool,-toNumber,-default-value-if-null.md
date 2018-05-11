Source: https://medium.com/devblogcamp/hacking-javascript-with-operators-31bdf808289


# Converting to boolean using !! operator
In Javascript you can convert expressions which return one of the following listed values to false and any other values to true by using !! operator.
```js
null; NaN; 0; empty string (""); undefined
```
This operator is really helpful when we want to check if some variable exists or if it has a valid value, to consider them as true value. To understand it in practice, take a look this simple example:
```js
function setCanPrint(quantity) {
  return !!quantity;
}
console.log(setCanPrint(1)); // true
console.log(setCanPrint(undefined)); // false
```

# `+` operator to convert a string to number
Simply return a corresponding number if it’s a valid string otherwise return NaN . Have a look on this example:
```js
console.log(+'123'); // 123
console.log(+'12a'); // NaN
```
This magic will work with Date too and, in this case, it will return the timestamp number:
```js
console.log(+new Date()) // 1491563677307
```
# Default values using || operator
If the first parameter returns false the second one will be used as a default value. See this example:
```js
function addProduct(_product) {
  let product = {
    unsold: _product.unsold || 0,
    wrongLabels: _product.mistakes || 0
  };
  this.productsList.push(product);
}
```