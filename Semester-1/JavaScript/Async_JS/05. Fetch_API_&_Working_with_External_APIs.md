# Fetch API & Working with External APIs  

---
### 1. What is the Fetch API?
The **Fetch API** is a modern, built-in JavaScript interface for making HTTP requests (getting or sending data) from the browser.

- It replaces the older `XMLHttpRequest`.
- It is **promise-based** → easy to use with `.then()/.catch()` or `async/await`.
- Available in all modern browsers.

**Basic idea**:  
You “fetch” data from a URL → get a Response object → extract the data (usually JSON).

---

#### What is the fetch() function?

fetch() is a **built-in JavaScript function** that lets you make HTTP requests (GET, POST, PUT, DELETE, etc.) to a server or API.

It is the modern and recommended way to communicate with external APIs from the browser.

---

#### Basic Syntax

```js
fetch(url)
fetch(url, options)
```

#### Parameters:

1. *url** (required)  
   The address of the resource you want to request.  
   Example: "https://jsonplaceholder.typicode.com/users"

2. *options** (optional)  
   An object that configures the request (method, headers, body, etc.).

---

#### What does fetch() return?

fetch() always returns a **Promise** that resolves to a **Response** object.

```js
const promise = fetch("https://api.example.com/data");
// promise → Response object (when successful)
```

You must handle this Promise using:
- .then() / .catch(), **or**
- async/await (recommended)

---

### 2A. What are HTTP Methods?
Before making any request, you should know the common **HTTP methods** (also called HTTP verbs). These tell the server **what action** you want to perform:

| Method   | Purpose                              | Example Use Case                  |
|----------|--------------------------------------|-----------------------------------|
| **GET**  | Retrieve / Read data                 | Get list of users, products, posts |
| **POST** | Create new data                      | Add a new user or post            |
| **PUT**  | Update / Replace entire resource     | Update all fields of a user       |
| **PATCH**| Partially update a resource          | Update only the email of a user   |
| **DELETE**| Remove data                         | Delete a post or user             |

- By default, `fetch()` uses **GET**.
- For other methods you must specify the `method` in the options object.


### 2B. What is an API?
**API** stands for **Application Programming Interface**.

In simple words:  
An API is a **messenger** that allows two different software applications to talk to each other and exchange data.

---

### Real-Life Analogy

Imagine you are sitting in a restaurant:

- You (the customer) = Frontend / your JavaScript code
- The kitchen = Server / Database
- The waiter = **API**

You don’t go into the kitchen yourself.  
You tell the waiter what you want → the waiter goes to the kitchen → brings the food back to you.

Similarly, your website/app doesn’t directly access another server’s database.  
It sends a request through the **API**, and the API brings back the data.

---

### How APIs Work (Step by Step)

1. Your code sends an **HTTP request** (using fetch()) to an API endpoint (a URL).
2. The server processes the request.
3. The server sends back an **HTTP response** (usually containing JSON data).
4. Your code receives the Response object and extracts the data.

Example:
```js
fetch("https://jsonplaceholder.typicode.com/users")
```
This is your code asking the API:  
“Please give me the list of users.”

---

### Common Terms Related to APIs

| Term            | Meaning                                      |
|-----------------|----------------------------------------------|
| **Endpoint**    | A specific URL of the API (e.g. /users)    |
| **Request**     | What you send to the API                     |
| **Response**    | What the API sends back                      |
| **JSON**        | The most common data format used by APIs     |
| **API Key**     | A secret code some APIs require for access   |
| **REST API**    | A popular style of designing APIs using HTTP methods (GET, POST, PUT, DELETE) |

---

### Why Do We Use APIs?

- To get data from other services (weather, news, maps, users, products, etc.)
- To send data to a server (creating accounts, posting comments, etc.)
- To connect frontend with backend
- To reuse functionality without building everything from scratch

---

### Example in Context of Fetch

When you write:

```js
const response = await fetch("https://api.example.com/products");
const products = await response.json();
```

You are using the **Fetch API** (browser tool) to talk to an **external Web API**.

- **Fetch** = the tool you use to make the request  
- **External API** = the service that provides the data

---

**Quick Overview**

- **API** = Application Programming Interface
- It allows different applications to communicate
- Web APIs use HTTP + JSON
- We use the fetch() function to talk to these APIs
- The server replies with a **Response object**

---

### 3. Basic Syntax of Fetch

```js
fetch(url)
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error("Error:", error));
```

**Recommended style (async/await):**

```js
async function getData() {
  try {
    const response = await fetch(url);
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error("Error:", error);
  }
}
```

---

### 4. Making a Simple GET Request

```js
async function fetchUsers() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");

    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error("Failed to fetch users:", error);
  }
}

fetchUsers();
```

**Key points**:
- `response.ok` is `true` only for status codes 200–299.
- Always check `response.ok` before using the data.
- `.json()` also returns a Promise → needs `await`.
- fetch() does **not** throw an error for 404 or 500 status codes.  
   That’s why checking response.ok is very important.
---

### 5. Response Object – Useful Properties & Methods

#### What is the Response Object?

When you call fetch(), it returns a **Promise** that resolves to a **Response** object.

The **Response object** represents the entire HTTP response that the server sent back.  
It contains:
- Status information (success or error)
- Headers
- The actual data (body)

You use the Response object to:
1. Check whether the request was successful
2. Read the data (usually as JSON)

---

### Basic Example

```js
const response = await fetch("https://jsonplaceholder.typicode.com/users");

console.log(response);        // Response object
console.log(response.ok);     // true or false
console.log(response.status); // 200, 404, 500, etc.
```

---

| Property / Method     | Meaning                                      |
|-----------------------|----------------------------------------------|
| `response.ok`         | `true` if status is 200–299                  |
| `response.status`     | HTTP status code (200, 404, 500…)            |
| `response.statusText` | Text of the status ("OK", "Not Found"…)      |
| `response.headers`    | Headers of the response                      |
| `response.body`       | ReadableStream i.e. The raw body of response | 
| `response.json()`     | Parse body as JSON                           |
| `response.text()`     | Get body as plain text                       |
| `response.blob()`     | For files / images                           |

---

### 6. Introduction to json-server (Before Learning POST)

When learning **POST, PUT, PATCH, DELETE**, you need a real backend that can accept data.  
Public APIs like JSONPlaceholder only *simulate* these actions — the data is **not** actually saved permanently.

**json-server** solves this problem for beginners.

#### What is [json-server](https://www.npmjs.com/package/json-server)?
- A tiny Node.js tool that creates a full fake REST API from a simple JSON file.
- Supports real **GET, POST, PUT, PATCH, DELETE**.
- Data is actually saved in a local `db.json` file.
- Perfect for practicing CRUD operations without building a real backend.

#### How to set it up (quick steps):

1. Install it globally:
   ```bash
   npm install -g json-server
   ```

2. Create a file named `db.json`:
   ```json
   {
     "posts": [
       { "id": 1, "title": "Hello World", "body": "This is my first post" }
     ],
     "users": [
       { "id": 1, "name": "John Doe" }
     ]
   }
   ```

3. Start the server:
   ```bash
   json-server --watch db.json --port 3000
   ```

4. Your API is now live at:
   - `http://localhost:3000/posts`
   - `http://localhost:3000/users`

You can now practice real create, update, and delete operations.

---

### 7. Making POST, PUT, DELETE Requests

Here's the updated **Section 7** with complete examples for **POST, PUT, PATCH, and DELETE**:

---

### 7. Making POST, PUT, PATCH, DELETE Requests

#### POST – Create a new resource

```js
async function createPost() {
  const newPost = {
    title: "My First Post",
    body: "This is the content",
    userId: 1
  };

  try {
    const response = await fetch("http://localhost:3000/posts", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(newPost)
    });

    if (!response.ok) throw new Error("Failed to create post");

    const data = await response.json();
    console.log("Created:", data);
  } catch (error) {
    console.error(error);
  }
}
```

#### PUT – Replace an entire resource

```js
async function updatePost(id) {
  const updatedPost = {
    id: id,
    title: "Updated Title",
    body: "This is the completely new content",
    userId: 1
  };

  try {
    const response = await fetch(`http://localhost:3000/posts/${id}`, {
      method: "PUT",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(updatedPost)
    });

    if (!response.ok) throw new Error("Failed to update post");

    const data = await response.json();
    console.log("Updated (PUT):", data);
  } catch (error) {
    console.error(error);
  }
}
```

#### PATCH – Partially update a resource

```js
async function patchPost(id) {
  const partialUpdate = {
    title: "Only the title is changed"
  };

  try {
    const response = await fetch(`http://localhost:3000/posts/${id}`, {
      method: "PATCH",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(partialUpdate)
    });

    if (!response.ok) throw new Error("Failed to partially update post");

    const data = await response.json();
    console.log("Updated (PATCH):", data);
  } catch (error) {
    console.error(error);
  }
}
```

#### DELETE – Remove a resource

```js
async function deletePost(id) {
  try {
    const response = await fetch(`http://localhost:3000/posts/${id}`, {
      method: "DELETE"
    });

    if (!response.ok) throw new Error("Failed to delete post");

    // DELETE usually returns an empty body (status 200 or 204)
    console.log("Post deleted successfully");
  } catch (error) {
    console.error(error);
  }
}
```

---

**Common options object summary**:

```js
{
  method: "POST" | "PUT" | "PATCH" | "DELETE",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(data)   // only needed for POST, PUT, PATCH
}
```

**Quick tips**:
- **PUT** → send the full object (replaces everything)
- **PATCH** → send only the fields you want to change
- **DELETE** → usually no body is needed
- Always check `response.ok` and use `try/catch`

---

### 8. Working with External APIs – Best Practices

- Always check `response.ok`.
- Use `try/catch` for error handling.
- Never put secret API keys in public frontend code.

```js
const url = new URL("https://api.example.com/search");
```

---

### 9. Complete Mini Example

```js
async function loadPosts() {
  const container = document.getElementById("posts");

  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/posts?_limit=5");
    
    if (!res.ok) throw new Error("Network response was not ok");

    const posts = await res.json();

    posts.forEach(post => {
      const div = document.createElement("div");
      div.innerHTML = `
        <h3>${post.title}</h3>
        <p>${post.body}</p>
      `;
      container.appendChild(div);
    });
  } catch (err) {
    container.textContent = "Failed to load posts";
    console.error(err);
  }
}

loadPosts();
```

---

### 10. 5 Practical Practice Questions

Try these yourself (use JSONPlaceholder or json-server):

1. **GET Practice**  
   Fetch all users from `https://jsonplaceholder.typicode.com/users` and display only their `name` and `email` in the console.

2. **GET with Query**  
   Fetch only the first 3 posts from JSONPlaceholder using a query parameter (`?_limit=3`) and log them.

3. **POST Practice** (use json-server)  
   Create a new post with title and body using a POST request to your local json-server and log the response.

4. **Error Handling**  
   Write a function that tries to fetch from a wrong URL (`https://jsonplaceholder.typicode.com/invalid`).  
   Make sure it shows a proper error message using `try/catch` and `response.ok`.

5. **Full CRUD Challenge** (using json-server)  
   - GET all posts  
   - POST a new post  
   - Update one post using PUT or PATCH  
   - Delete a post  
   Log the result of each operation.

---

### Quick Cheat Sheet

| Task                  | Code |
|-----------------------|------|
| Convert to JSON       | `await response.json()` |
| Basic GET             | `await fetch(url)` |
| Check success         | `if (!response.ok)` |
| POST with JSON        | `method: "POST", body: JSON.stringify(data), headers: {"Content-Type": "application/json"}` |
| Handle errors         | `try { ... } catch (e) { ... }` |
| Query parameters      | `new URL()` + `.searchParams` |

---

### Free Practice APIs
- [JSONPlaceholder](https://jsonplaceholder.typicode.com)
- [ReqRes](https://reqres.in)
- [json-server](https://www.npmjs.com/package/json-server) (local)
- [PokeAPI](https://pokeapi.co)
- [REST Countries](https://restcountries.com)

---
