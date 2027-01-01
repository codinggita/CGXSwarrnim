# JavaScript & Asynchronous Programming: Short Notes
 
**Study first:** Asynchronous JavaScript, Arrays and objects, Functions and scope, then Conditionals and loops.
 
---
 
## 1. Introduction to JavaScript
 
- JavaScript is a high-level, dynamically typed programming language used to make web pages interactive. It also runs on servers.
- HTML gives structure, CSS gives style and JavaScript gives behaviour.
- **ECMAScript** is the standard that JavaScript follows. ES6 (2015) was a major update.
- **Engines** run the code: V8 (Chrome, Edge), SpiderMonkey (Firefox), JavaScriptCore (Safari).
- **Node.js** is a runtime that runs JavaScript outside the browser.
 
## 2. Variables and data types
 
| | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Reassign | Yes | Yes | No |
| Redeclare in same scope | Yes | No | No |
| Use before declaration | `undefined` | Error | Error |
 
- **Primitive:** number, string, boolean, undefined, null, symbol, bigint. Stored and copied by value.
- **Non-primitive:** object, array, function. Copied by reference.
- `typeof "Hello"` is `"string"`, `typeof 25` is `"number"`, `typeof null` is `"object"`.
- `undefined` means no value assigned. `null` means intentionally empty.
- A `const` object or array can still be changed inside.
 
## 3. Operators
 
- **Arithmetic:** `+ - * / % **`. Example: `17 % 5` is `2`.
- **Assignment:** `= += -= *= /=`.
- **Comparison:** `== != === !== > < >= <=`. `===` checks value and type.
- **Logical:** `&&` (both true), `||` (either true), `!` (reverse).
- **Increment:** `x++` gives the old value, `++x` gives the new one.
- **Coercion:** `"5" + 3` is `"53"`, `"5" - 3` is `2`.
 
## 4. Conditional statements
 
```js
if (marks >= 70) console.log("A");
else if (marks >= 35) console.log("Pass");
else console.log("Fail");
 
switch (day) {
  case 1: console.log("Monday"); break;
  default: console.log("Other");
}
```
 
- Use `if...else` for ranges and `switch` for exact values.
- Without `break`, execution falls into the next case.
- Ternary: `const result = n % 2 === 0 ? "Even" : "Odd";`
 
## 5. Loops
 
- `for`: when the number of repetitions is known.
- `while`: checks the condition first.
- `do...while`: runs at least once.
- `for...of` reads values. `for...in` reads keys.
- `break` ends the loop. `continue` skips one round.
 
```js
for (let i = 1; i <= 10; i++) console.log(`${n} x ${i} = ${n * i}`);
```
 
## 6. Functions and scope
 
```js
function add(a, b) { return a + b; }                 // declaration
const multiply = function (a, b) { return a * b; };  // expression
add(2, 3);                                           // call
```
 
- **Parameters** are in the definition. **Arguments** are passed in the call.
- `return` sends back a value. Without it the result is `undefined`.
- A declaration can be called before its line. An expression cannot.
- **Scope:** global (everywhere), function (inside the function), block (inside `{ }` for `let` and `const`).
- **Scope chain:** JavaScript searches the current scope, then outer scopes.
- **Shadowing:** an inner variable hides an outer one with the same name.
- **Higher-order function:** takes a function as an argument or returns one.
 
## 7. Arrays and objects
 
| Method | Work | Changes original |
|---|---|---|
| `push()` / `pop()` | Add / remove last | Yes |
| `unshift()` / `shift()` | Add / remove first | Yes |
| `splice()` | Remove or insert | Yes |
| `sort()` / `reverse()` | Reorder | Yes |
| `slice()` / `concat()` | Copy part / merge | No |
| `indexOf()` / `includes()` | Search | No |
 
```js
const arr = [12, 45, 7, 30];
let sum = 0, largest = arr[0];
for (const n of arr) {
  sum += n;
  if (n > largest) largest = n;
}
 
const student = { name: "Riya", marks: 80 };
student.name;                 // dot notation
student["marks"];             // bracket notation
Object.keys(student);         // ["name", "marks"]
Object.values(student);       // ["Riya", 80]
Object.entries(student);      // [["name","Riya"], ["marks",80]]
Object.assign({}, student);   // shallow copy
```
 
- `this` inside a regular object method refers to the object it is called on.
- A **shallow copy** shares nested objects. A **deep copy** duplicates every level.
- `JSON.stringify()` converts to a string, `JSON.parse()` converts back.
 
## 8. Error handling and debugging
 
- **Syntax error:** code breaks the language rules.
- **Runtime error:** occurs while the program runs.
- **Logical error:** runs but gives a wrong result.
 
```js
try {
  if (marks < 0) throw new Error("Invalid marks");
} catch (error) {
  console.log(error.name, error.message);
} finally {
  console.log("Done");   // always runs
}
```
 
- `throw` creates your own error.
- **Debugging:** `console.log()`, the `debugger` statement and browser DevTools.
 
## 9. Arrow functions
 
```js
const add = (a, b) => a + b;        // implicit return
const square = n => n * n;
const greet = () => { return "Hi"; };
```
 
- Braces need an explicit `return`.
- Arrow functions have no own `this`.
- `map()` transforms, `filter()` selects, `reduce()` combines, `forEach()` only loops.
 
```js
const result = [1, 2, 3, 4].filter(n => n % 2 === 0).map(n => n * 2); // [4, 8]
```
 
## 10. ES6 features
 
- **Template literal:** `` `Sum: ${2 + 3}` `` gives `Sum: 5`.
- **Destructuring:** `const [a, b] = [1, 2];` and `const { name, age = 18 } = user;`
- **Spread** expands: `const copy = [...arr];`
- **Rest** collects: `function total(...nums) {}`
- **Enhanced object literals:** `{ name, greet() {}, [key]: value }`
 
## 11. Modules
 
A module is a separate file that shares code using `export` and `import`.
 
```js
// math.js
export const add = (a, b) => a + b;     // named
export default function hello() {}      // default
 
// main.js
import hello, { add } from "./math.js";
```
 
- A file can have many named exports but only one default export.
- Named imports use `{ }` and matching names.
- HTML: `<script type="module" src="main.js"></script>`
 
## 12. Classes and inheritance
 
```js
class Person {
  constructor(name) { this.name = name; }
  display() { console.log(this.name); }
}
class Student extends Person {
  constructor(name, course) {
    super(name);
    this.course = course;
  }
  display() { super.display(); console.log(this.course); }
}
new Student("Aman", "CSE").display();
```
 
- A **class** is a blueprint and an **object** is its instance.
- `constructor()` runs automatically on `new`.
- `extends` inherits and `super()` calls the parent constructor.
- **Overriding:** the child redefines a parent method.
- **Types:** single, multilevel, hierarchical. Multiple inheritance is not directly supported.
 
## 13. Asynchronous JavaScript
 
- **Synchronous:** one task after another. A long task blocks the rest.
- **Asynchronous:** other work continues while a task waits.
- `setTimeout()` runs once. `setInterval()` repeats until `clearInterval()`.
 
```js
console.log("Start");
setTimeout(() => console.log("Hello"), 2000);
console.log("End");              // Output: Start, End, Hello
 
let count = 1;
const id = setInterval(() => {
  console.log(count);
  if (count++ === 5) clearInterval(id);
}, 1000);
```
 
- **Callback:** a function passed to another function. It may be synchronous (`forEach`) or asynchronous (`setTimeout`).
- **Callback hell:** deeply nested callbacks that are hard to read. Promises and async/await reduce it.
- **Promise states:** pending, fulfilled, rejected.
 
```js
const check = new Promise((resolve, reject) => {
  marks >= 35 ? resolve("Pass") : reject("Fail");
});
check.then(r => console.log(r)).catch(e => console.log(e));
 
async function getData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error(response.status);
    console.log(await response.json());
  } catch (error) {
    console.log(error.message);
  }
}
```
 

 
