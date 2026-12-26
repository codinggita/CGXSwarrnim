# Assignment: Async & Await in JavaScript
---

**Instructions:**
- Attempt all questions.
- For practical questions, write clean and readable code.
- Prefer using `try...catch` for error handling.
- You may also practice the `.then().catch()` method where suitable or select an alternate option for async-await.

---

### **Part A: Theory Questions** (10 Marks)

1. What is the difference between synchronous and asynchronous code? Explain with a real-life example.

2. What does the `async` keyword do when used with a function? What does an `async` function always return?

3. Explain the purpose of the `await` keyword. What happens when the JavaScript engine encounters an `await` expression?

4. What is the difference between sequential execution (using multiple `await`) and parallel execution (using `Promise.all`)? When should you use each approach?

5. Why is it recommended to use `try...catch` while working with `async-await`? What happens if an error occurs inside an async function and is not handled?

---

### **Part B: Practical Questions** (50 Marks)

**Note:** Write clean and readable code using **async-await**. Use `try...catch` for error handling wherever possible.

1. **Delayed Greeting**  
   Create an async function that waits for 3 seconds and then logs the message `"Welcome to Async-Await!"` to the console.

2. **Even or Odd Checker**  
   Create a function that returns a Promise. The Promise should wait for 2 seconds and then check whether a given number is even or odd.  
   - Resolve with `"Even Number"` if the number is even.  
   - Reject with `"Odd Number"` if the number is odd.  
   Handle this Promise using async-await.

3. **Fetch a Single User**  
   Write an async function that fetches the details of a single user (user ID = 5) from:  
   `https://jsonplaceholder.typicode.com/users/5`  
   Log the user’s name and email to the console.

4. **Fetch All Albums**  
   Write an async function that fetches all albums from:  
   `https://jsonplaceholder.typicode.com/albums`  
   Log the total number of albums received.

5. **Fetch Comments of a Post**  
   Write an async function that fetches all comments for **Post ID = 3** using the endpoint:  
   `https://jsonplaceholder.typicode.com/comments?postId=3`  
   Log the number of comments received for that post.

6. **Sequential Data Fetching**  
   Write an async function that does the following steps one after another:  
   - Fetch user with ID = 2  
   - Using that user’s ID, fetch all posts written by the user  
   - Using the first post’s ID, fetch all comments of that post  
   Log the final comments.

7. **Parallel Fetching (JSONPlaceholder)**  
   Using `Promise.all`, fetch the following three resources at the same time:  
   - All users  
   - All todos  
   - All albums  
   Base URL: `https://jsonplaceholder.typicode.com`  
   Log the length of each result.

8. **Parallel Fetching (Fake Store API)**  
   Using `Promise.all`, fetch the following three resources at the same time:  
   - All products  
   - All carts  
   - All users  
   Base URL: `https://fakestoreapi.com`  
   Log the length of each result.

9. **Random Cat Image**  
   Write an async function that fetches a random cat image from:  
   `https://api.thecatapi.com/v1/images/search`  
   Return the data from the async function and handle it using `.then()` and `.catch()`.  
   (Bonus: Display the image on a webpage.)

10. **Custom Promise with Timeout**  
    Create a function `getData(success)` that returns a Promise.  
    - It should wait for 2.5 seconds.  
    - If `success` is `true` → resolve with `"Data fetched successfully!"`  
    - If `success` is `false` → reject with `"Failed to fetch data!"`  
    Call this function twice (once with `true` and once with `false`) using async-await and handle both cases properly.

11. **Combined Sequential + Parallel Fetching**

Write a program that performs the following tasks:

1. **First (Sequential Step):**  
   Fetch a single user with **ID = 4** from:  
   `https://jsonplaceholder.typicode.com/users/4`

2. **Then (Parallel Step):**  
   Using the user’s ID, fetch the following **two resources at the same time** using `Promise.all`:  
   - All posts of that user → `https://jsonplaceholder.typicode.com/posts?userId={user.id}`  
   - All todos of that user → `https://jsonplaceholder.typicode.com/todos?userId={user.id}`

3. Finally, log the following details to the console:  
   - User’s name  
   - Total number of posts  
   - Total number of todos

1. First solve this question using **`.then().catch()`** methods.
2. Later, solve the same question using **`async-await`** (with `try...catch` for error handling).

---

### **Part C: Debug the Code & Guess the Output** (5 Marks)

**Instructions:**  
Find the error(s) in the given code (if any) and also predict the output.

---

**1.**
```js
async function greet() {
  console.log("Start");
  await setTimeout(() => {
    console.log("Hello");
  }, 1000);
  console.log("End");
}
greet();
```

---

**2.**
```js
async function getNumber() {
  return 10;
}

getNumber().then(value => {
  console.log(value * 2);
});
```

---

**3.**
```js
async function fetchData() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");
  const data = response.json();
  console.log(data);
}
fetchData();
```

---

**4.**
```js
async function test() {
  try {
    const result = await Promise.reject("Something went wrong!");
    console.log(result);
  } catch (error) {
    console.log("Caught:", error);
  }
}
test();
```

---

**5.**
```js
function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function run() {
  console.log("1");
  wait(1000);
  console.log("2");
  await wait(1000);
  console.log("3");
}
run();
```

---
