# Assignment: Introduction to Asynchronous Programming in JavaScript

---

### Part A: Theory Questions

#### Level 1 – Basic Understanding

1. What is synchronous execution in JavaScript? Explain with a simple example.
2. What is meant by blocking behaviour? Give one real-life analogy.
3. What is asynchronous execution? How is it different from synchronous execution?
4. Why does JavaScript need asynchronous programming?
5. What is the purpose of `setTimeout()`?
6. What is the purpose of `setInterval()`?
7. Write the basic syntax of `setTimeout()` and `setInterval()`.

#### Level 2 – Conceptual Understanding

8. Explain the difference between synchronous and asynchronous execution using a table.
9. Why does a long-running `while` loop freeze the browser or program?
10. What happens when we use `setTimeout()` with a delay of `0` milliseconds? Does it run immediately? Explain.
11. Can JavaScript execute multiple statements at the exact same time? Justify your answer.
12. Explain why the following output occurs:

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
console.log("C");
```

13. What is the role of the callback function in `setTimeout()` and `setInterval()`?

---

### Part B: Practical / Coding Questions

**Q1.** Predict the output of the following code and explain the reason:

```js
console.log("One");

setTimeout(() => {
  console.log("Two");
}, 1000);

console.log("Three");

setTimeout(() => {
  console.log("Four");
}, 0);

console.log("Five");
```

**Q2.** Write a program that prints `"Loading..."` immediately and then prints `"Data Loaded Successfully"` after 4 seconds using `setTimeout()`.

**Q3.** Create a program using `setInterval()` that prints `"Hello Students"` every 2 seconds. Stop the interval after it has run 4 times using `clearInterval()`.

**Q4.** Write a program that contains:
- Two normal `console.log()` statements
- One `setTimeout()` with 3 seconds delay
- One `setInterval()` that runs every 1 second and stops after 3 times

Observe and write the complete output order.


**Q5** Create a program that simulates a traffic light system using `setTimeout()`:

- Print `"Red Light"` immediately
- After 3 seconds, print `"Yellow Light"`
- After another 2 seconds, print `"Green Light"`
- After another 4 seconds, print `"Traffic Light Cycle Completed"`


**Q6.** Predict the complete output of the following code with proper explanation:

```js
console.log("Start");

setTimeout(() => {
  console.log("Timeout 1");
}, 2000);

setTimeout(() => {
  console.log("Timeout 2");
}, 1000);

let i = 1;
const timer = setInterval(() => {
  console.log("Interval:", i);
  i++;
  if (i > 3) {
    clearInterval(timer);
    console.log("Interval stopped");
  }
}, 500);

console.log("End");
```

**Q7.** Create a small simulation of a student login system:

- Print `"Login request sent to server..."`
- After 3 seconds, print `"Validating credentials..."`
- After another 2 seconds, print `"Login Successful"`
- Print `"User can continue using the website"` immediately after sending the login request.

---

### Part C: Short Answer / Observation Questions

1. What is the difference in behaviour between a normal function and a function passed to `setTimeout()`?
2. Why does code written after `setTimeout()` execute before the callback of `setTimeout()`?
3. When should we prefer `setInterval()` over `setTimeout()`?
4. What happens if we forget to use `clearInterval()`?
5. Explain one real-life situation where asynchronous programming is necessary.

---


---
