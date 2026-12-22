# Callbacks in JavaScript  
---
### 1. What is a Callback?
A **callback** is a function that is passed as an argument to another function and is executed **later** (after some work is done).

Simple idea:  
“When you finish this task, **call this function**.”

---

### 2. Why Do We Use Callbacks?
JavaScript is single-threaded. Callbacks help us handle **asynchronous** tasks without blocking the rest of the code.

Common uses:
- `setTimeout` / `setInterval`
- Event listeners (`addEventListener`)
- Array methods (`forEach`, `map`, `filter`)
- Older ways of handling API calls / file reading

---

### 3. Basic Example

```js
function greet(name, callback) {
  console.log("Hello " + name);
  callback();   // calling the callback function
}

function sayBye() {
  console.log("Goodbye!");
}

greet("Alex", sayBye);
```

**Output:**
```
Hello Alex
Goodbye!
```

Here, `sayBye` is the **callback**.

---

### 4. Callback with Asynchronous Code

```js
console.log("1. Start");

setTimeout(function() {
  console.log("2. This runs after 2 seconds");
}, 2000);

console.log("3. End");
```

**Output:**
```
1. Start
3. End
2. This runs after 2 seconds
```

The function inside `setTimeout` is a **callback**. It runs later.

---

### 5. Callback Hell (The Problem)

When you nest many callbacks inside each other, the code becomes hard to read and maintain.

```js
getUser(function(user) {
  getOrders(user.id, function(orders) {
    getOrderDetails(orders[0], function(details) {
      console.log(details);
      // more nesting...
    });
  });
});
```

This pyramid shape is called **Callback Hell** (or Pyramid of Doom).

---

### 6. How to Avoid Callback Hell
Modern JavaScript prefers:
- **Promises**
- **Async/Await**

These make asynchronous code much cleaner than nested callbacks.

---

### Quick Summary

| Point              | Explanation                              |
|--------------------|------------------------------------------|
| What is it?        | Function passed to another function      |
| When does it run?  | Later (usually after some task finishes) |
| Common use         | Async tasks, events, array methods       |
| Main problem       | Callback Hell (deep nesting)             |
| Better alternatives| Promises & Async/Await                   |

---

**Key Takeaway**  
Callbacks are the **oldest** way to handle asynchronous code in JavaScript.  
They are still useful, but for complex async logic we now prefer Promises or `async/await`.


### 7.Practice Questions – Callbacks in JavaScript

---

### Section A: Multiple Choice Questions

**1.** What is a callback in JavaScript?
- a) A function that calls itself
- b) A function passed as an argument to another function
- c) A function that always runs immediately
- d) A built-in JavaScript method

**2.** Which of the following is an example of a callback?
- a) `console.log("Hello")`
- b) `setTimeout(function() {}, 1000)`
- c) `let x = 10`
- d) `return true`

**3.** What is the main problem with deeply nested callbacks?
- a) They run faster
- b) They cause Callback Hell
- c) They are not allowed in JavaScript
- d) They only work with promises

**4.** In the following code, which function is the callback?

```js
function greet(name, callback) {
  console.log("Hello " + name);
  callback();
}

greet("Alex", sayBye);
```

- a) `greet`
- b) `sayBye`
- c) `console.log`
- d) None

---

### Section B: Predict the Output

**5.** What will be the output of the following code?

```js
console.log("A");

setTimeout(function() {
  console.log("B");
}, 0);

console.log("C");
```

**6.** What will be the output?

```js
function first(callback) {
  console.log("First");
  callback();
}

function second() {
  console.log("Second");
}

first(second);
console.log("Third");
```

**7.** Predict the output:

```js
console.log("Start");

setTimeout(() => {
  console.log("Middle");
}, 2000);

console.log("End");
```

---

### Section C: Identify the Callback

**8.** In the code below, identify the callback function:

```js
const numbers = [1, 2, 3];

numbers.forEach(function(num) {
  console.log(num * 2);
});
```

**9.** Identify the callback in this code:

```js
button.addEventListener("click", function() {
  console.log("Button clicked");
});
```

---

### Section D: Write Code

**10.** Write a function called `processUser` that accepts a name and a callback.  
The function should print `"Processing user: <name>"` and then call the callback.

**11.** Create a simple example using `setTimeout` where a callback prints `"Task completed"` after 3 seconds.

**12.** Write a function `calculate` that takes two numbers and a callback.  
The callback should decide whether to add or multiply the numbers.

Example usage:
```js
calculate(5, 3, add);      // should print 8
calculate(5, 3, multiply); // should print 15
```

---

### Section E: Conceptual Questions

**13.** What is Callback Hell? Explain with a short example.

**14.** Why do we need callbacks in JavaScript?

**15.** What is the difference between a normal function and a callback function?

**16.** Name three common places where callbacks are used in JavaScript.

**17.** How can we avoid Callback Hell?

---

### Section F: Fix the Code / Debug

**18.** The following code has a problem. Fix it so that it works correctly.

```js
function greet(name, callback) {
  console.log("Hello " + name);
}

greet("Alex", function() {
  console.log("Welcome!");
});
```

**19.** Rewrite the following nested callbacks in a cleaner way (you can just explain the approach or write improved structure):

```js
getUser(function(user) {
  getPosts(user.id, function(posts) {
    getComments(posts[0].id, function(comments) {
      console.log(comments);
    });
  });
});
```

---

### Bonus Challenge

**20.** Create a small program that:
1. Prints `"Starting process..."`
2. Waits 2 seconds using `setTimeout`
3. Then prints `"Process completed!"` using a callback

---

**Answer Key Suggestions** (for self-checking):

1. b  
2. b  
3. b  
4. b  
5. A → C → B  
6. First → Second → Third  
7. Start → End → (after 2s) Middle  

Would you like me to also provide the **full answers with explanations** for all questions?
