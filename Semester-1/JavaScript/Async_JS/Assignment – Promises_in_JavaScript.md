# Assignments – Promises in JavaScript

---

### Section 1

1. What will be the state of the following Promise right after it is created?  
```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve("Done"), 1000);
});
console.log(p);
```

2. Find and fix the issue in this code so that it correctly creates a Promise:  
```js
const myPromise = Promise((resolve, reject) => {
  resolve("Hello");
});
```

3. Explain the three states of a Promise and what happens once a Promise reaches either of the final two states.

4. Create a Promise that waits 2 seconds and then resolves with the message `"Learning Promises"`.

5. Write a Promise that has a 50% chance of resolving with `"You won!"` and a 50% chance of rejecting with `"Try again"`. Use `Math.random()`.

---

### Section 2

1. What will be printed in the console?  
```js
const p = new Promise((resolve, reject) => {
  console.log("Inside executor");
  resolve("Success");
});
console.log("After creating Promise");
```

2. The following code is supposed to create a Promise that rejects after 1 second, but it is not working correctly. Fix it:  
```js
const order = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Order failed");
  }, 1000);
});
```

3. What is the role of the `resolve` and `reject` functions that are passed to the Promise executor? When should each one be called?

4. Create a Promise that resolves with your favorite programming language after 1.5 seconds.

5. Write a Promise that checks a variable `isLoggedIn`. If it is `true`, resolve with `"Welcome back!"`. If it is `false`, reject with `"Please log in"`. (You can hard-code the value of `isLoggedIn` for testing.)

---

### Section 3

1. What will be the output of the following code?  
```js
const p = Promise.resolve("Hello");
p.then(msg => console.log(msg + "!"))
 .finally(() => console.log("Finished"));
```

2. The code below is not handling the rejection properly. Fix it so that the error message is printed:  
```js
const p = new Promise((resolve, reject) => {
  reject("Something went wrong");
});
p.then(result => console.log(result));
```

3. What is the difference between `.then()`, `.catch()`, and `.finally()`? When does each of them run?

4. Create a Promise that resolves with `"Data loaded"`. Use `.then()` to print the message and `.finally()` to print `"Request completed"`.

5. Create a Promise that rejects with `"Network timeout"`. Handle the rejection using `.catch()` and also add a `.finally()` that always prints `"Cleanup done"`.

---

### Section 4

1. What will be printed?  
```js
Promise.resolve(5)
  .then(num => num * 2)
  .then(num => num + 3)
  .then(num => console.log(num));
```

2. The following chain is broken. Fix it so that the final value is printed correctly:  
```js
Promise.resolve(10)
  .then(value => {
    value + 5;
  })
  .then(result => console.log(result));
```

3. Why is it important to return a value (or another Promise) from a `.then()` handler when you are chaining multiple `.then()` calls?

4. Create a Promise that resolves with the number `4`. Chain three `.then()` calls that each multiply the previous value by `2`, then print the final result.

5. Start with a Promise that resolves with `"Step 1"`. Chain two more `.then()` calls that append `" → Step 2"` and `" → Step 3"` respectively, and print the final string.

---

### Section 5

1. What will be the output of this code?  
```js
new Promise((resolve, reject) => {
  throw new Error("Oops!");
})
  .then(result => console.log(result))
  .catch(err => console.log("Caught:", err.message));
```

2. The error is not being caught in the following code. Fix it:  
```js
Promise.resolve("Start")
  .then(msg => {
    throw new Error("Something failed");
    console.log(msg);
  })
  .then(msg => console.log("This should not run"));
```

3. Describe two different places where an error can occur when working with Promises, and explain how you should handle them.

4. Write a Promise whose executor throws an error using `throw`. Catch the error and print only the error message.

5. Create a Promise that resolves successfully with `"All good"`. Inside the first `.then()`, throw an error on purpose. Make sure the second `.then()` does not run, and catch the error to print `"Handled the error gracefully"`.
