* parse htmlString to a virtual DOM
* diff 2 virtual DOM

```js
var diffDOM = require("diff-dom"); //https://github.com/fiduswriter/diffDOM
const jsdom = require("jsdom"); //https://github.com/jsdom/jsdom
const {
  JSDOM
} = jsdom;

const dom = new JSDOM(`<!DOCTYPE html><p id="a">Hello world</p> <p id="b">Hello hiep</p>`);
console.log(dom.window.document.querySelector("#b").textContent); // "Hello world"

var dd = new diffDOM();
var diff = dd.diff(dom.window.document.querySelector("#a"), dom.window.document.querySelector("#b"));

console.log(diff);
```