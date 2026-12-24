# Async / Await 

---

### 1. What is Async-Await?

`async` and `await` are modern ways to handle **asynchronous** code (code that takes time, like fetching data from a server, reading a file, or waiting for a timer).

Before async-await, people used **callbacks** or **Promises**, which could get messy (“callback hell”).  
Async-await makes asynchronous code look and feel almost like normal, step-by-step code.

**Activity Time**
1. In your own words, what problem does async-await solve compared to older ways of writing asynchronous code?
2. Give one real-life example of a task that is asynchronous (takes time) in a program.

---

### 2. Key Ideas

| Term             | Meaning |
|------------------|---------|
| **Synchronous**  | Code runs one line after another. The next line waits for the previous one to finish. |
| **Asynchronous** | Code can start a task and continue running other things while waiting for that task to finish. |
| **Promise**      | An object that represents a future value (or error). Async functions always return a Promise. |
| **async**        | Keyword that turns a function into an asynchronous function. |
| **await**        | Keyword that pauses the async function until a Promise finishes (resolves or rejects). |

**Activity Time**
1. What is the difference between synchronous and asynchronous code?
2. What does an `async` function always return?

---

### 3. Basic Syntax

```js
// 1. Mark the function as async
async function fetchUserData() {
  // 2. Use await to wait for a Promise
  const response = await fetch("https://api.example.com/user");
  const data = await response.json();
  return data;
}
```

- An `async` function **always returns a Promise**.
- You can only use `await` **inside** an `async` function (or at the top level in modern modules).

**Activity Time**
1. Write a simple `async` function called `sayHi` that returns the string `"Hello!"`.
2. Can you use the `await` keyword outside an `async` function? Why or why not?

---

### 4. How It Works (Step by Step)

1. When the JavaScript engine sees `await`, it **pauses** the current async function.
2. It lets other code run while waiting.
3. When the Promise settles (finishes), the function continues from where it paused.
4. If the Promise succeeds → you get the value.
5. If the Promise fails → an error is thrown (you can catch it with `try/catch`).

**Activity Time**
1. What happens to the rest of the program while an `await` is waiting for a Promise?
2. What two possible outcomes can a Promise have after it settles?

---

### 5. Simple Examples

#### Waiting for a timer
```js
function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function sayHello() {
  console.log("Hello...");
  await wait(2000);           // waits 2 seconds
  console.log("...World!");
}

sayHello();
```

#### Fetching data
```js
async function getPosts() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts");
    const posts = await response.json();
    console.log(posts);
  } catch (error) {
    console.error("Something went wrong:", error);
  }
}

getPosts();
```

#### Multiple awaits (one after another)
```js
async function sequential() {
  const user = await fetchUser();
  const posts = await fetchPosts(user.id);
  const comments = await fetchComments(posts[0].id);
  return comments;
}
```

#### Running things in parallel (faster)
```js
async function parallel() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(),
    fetchPosts(),
    fetchComments()
  ]);
  return { user, posts, comments };
}
```

**Activity Time**
1. What is the main difference between the sequential and parallel examples above?
2. Why might you prefer `Promise.all` when the tasks do not depend on each other?

---

### 6. Error Handling

Use normal `try...catch`:

```js
async function safeFetch() {
  try {
    const data = await fetch("https://bad-url.com");
    return await data.json();
  } catch (err) {
    console.error("Failed:", err.message);
    return null;
  }
}
```

You can also handle errors when calling the async function:

```js
safeFetch()
  .then(result => console.log(result))
  .catch(err => console.error(err));
```

**Activity Time**
1. Why is `try...catch` useful inside an async function?
2. Write a short async function that uses `try...catch` to handle a possible error when fetching data.

---

### 7. Important Rules & Tips

1. `await` only works inside `async` functions (except in modern environments that support top-level await).
2. Async functions always return a Promise — even if you `return 5;`.
3. Don’t forget `await` — otherwise you get the Promise object instead of the value.
4. Sequential (`await` one after another) vs Parallel (`Promise.all`) — choose based on whether tasks depend on each other.
5. Prefer async-await over deeply nested `.then()` chains for better readability.

**Activity Time**
1. What happens if you forget to write `await` before a Promise inside an async function?
2. Give one situation where you should use sequential awaits and one situation where you should use `Promise.all`.

---

### 8. Quick Comparison

| Style              | Readability | Error Handling      | Common Use     |
|--------------------|-------------|---------------------|----------------|
| Callbacks          | Hard        | Hard                | Old code       |
| Promises (`.then`) | Medium      | Medium              | Still used     |
| **Async-Await**    | **Easy**    | **Easy** (try/catch)| Preferred today|

**Activity Time**
1. Why do most developers prefer async-await over callbacks today?
2. Which style makes error handling the easiest, and why?

---

### 9. Common Beginner Mistakes

- Forgetting the `async` keyword.
- Using `await` outside an async function.
- Not handling errors with `try/catch`.
- Awaiting things that are not Promises (harmless but unnecessary).
- Thinking `async` makes the function run in a different thread (it doesn’t — JavaScript is still single-threaded).

**Activity Time**
1. Name two common mistakes beginners make with async-await.
2. Does using `async` create a new thread in JavaScript? Explain briefly.

---

### Final Practice Challenge
Try writing a small program that:
1. Waits 1 second, then logs “Step 1 done”.
2. Fetches data from a free API.
3. Handles any possible error gracefully.

