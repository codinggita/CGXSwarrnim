# 3.6 Variable Scope and Lifetime

## Learning Objectives

After completing this topic, you will be able to:

- Understand variable scope and variable lifetime.
- Identify local and global variables.
- Know where a variable can be accessed.
- Understand how long a variable remains available.
- Use the `global` keyword when a function needs to modify a global variable.

---

## 1. What Is Variable Scope?

**Variable scope** means the part of a program where a variable can be accessed or used.

In simple words:

> Scope tells us **where we can use a variable**.

Python introduces two important types of variables when learning function scope:

1. Local variables
2. Global variables

---

## 2. Local Variables

A **local variable** is a variable created inside a function. It can normally be accessed only inside that function.

### Example

```python
def show_message():
    message = "Hello, students!"
    print(message)


show_message()
```

**Output**

```text
Hello, students!
```

### How does it work?

- `message` is created inside `show_message()`.
- The function can use `message`.
- When the function is called, its code runs and prints the value.

The variable `message` is local to `show_message()`.

### Can we use a local variable outside its function?

No. A local variable cannot normally be accessed outside the function in which it was created.

```python
def show_message():
    message = "Hello, students!"
    print(message)


show_message()
print(message)
```

**Output**

```text
Hello, students!
NameError: name 'message' is not defined
```

**Why does this error occur?**

The variable `message` was created inside `show_message()`. It is not available outside that function.

### Same Variable Name in Different Functions

Two different functions can have local variables with the same name. They are separate variables.

```python
def first_function():
    number = 10
    print("First function:", number)


def second_function():
    number = 50
    print("Second function:", number)


first_function()
second_function()
```

**Output**

```text
First function: 10
Second function: 50
```

Both functions have a local variable named `number`. One does not automatically affect the other.

---

## 3. Global Variables

A **global variable** is a variable created outside all functions.

It can be accessed inside functions as well as outside functions, as long as a local variable with the same name does not take its place inside that function.

### Example

```python
college_name = "ABC College"


def show_college():
    print("College:", college_name)


show_college()
print("Outside function:", college_name)
```

**Output**

```text
College: ABC College
Outside function: ABC College
```

### How does it work?

- `college_name` is created outside the function.
- Therefore, it is a global variable.
- `show_college()` can read and print it.
- It can also be used outside the function.

**Important:** A function can read a global variable without using the `global` keyword.

---

## 4. Local and Global Variables with the Same Name

If a local variable and a global variable have the same name, the local variable is used inside that function. The global variable remains unchanged.

### Example

```python
number = 100


def show_number():
    number = 50
    print("Inside function:", number)


show_number()
print("Outside function:", number)
```

**Output**

```text
Inside function: 50
Outside function: 100
```

### Why is the output different?

- `number = 100` is a global variable.
- `number = 50` inside the function creates a separate local variable.
- Inside the function, Python uses the local variable.
- Outside the function, Python uses the global variable.

**Remember:** A local variable with the same name does not automatically change the global variable.

---

## 4.1. Reading a Global Variable vs Creating a Local Variable

A function can read a global variable without using the `global` keyword. However, assigning a value to a variable inside a function changes how Python treats that variable.

### Example 1: Reading a Global Variable

```python
x = 10

def demo():
    print(x)

demo()
```

**Output**

```text
10
```

**Explanation:**

- `x = 10` creates a global variable.
- Inside `demo()`, we only read `x`.
- We do not assign a new value to `x` inside the function.
- Python therefore searches the global scope and finds `x = 10`.

### Example 2: Using a Different Local Variable Name

```python
x = 10

def demo():
    print(x)
    local_x = 20

demo()
```

**Output**

```text
10
```

**Explanation:**

- `x` is a global variable.
- `print(x)` reads the global variable.
- `local_x = 20` creates a separate local variable.
- Because the names are different, there is no conflict.

### Example 3: Assigning to the Same Variable Name

```python
x = 10

def demo():
    print(x)
    x = 20

demo()
```

**Output**

```text
UnboundLocalError: cannot access local variable 'x'
where it is not associated with a value
```

### Why Does This Error Occur?

When Python prepares a function for execution, it identifies names that are assigned inside that function. Unless a name is declared `global` or `nonlocal`, Python treats it as local throughout that function.

In this example:

```python
def demo():
    print(x)
    x = 20
```

- Because `x = 20` appears inside the function, Python treats `x` as a local variable throughout `demo()`.
- `print(x)` tries to read that local variable.
- But the local variable has not received a value yet.
- Therefore, Python raises `UnboundLocalError`.

**Remember:** If a variable is assigned anywhere inside a function, Python normally treats it as local throughout that function, unless it is declared using `global` or `nonlocal`. The assignment does not need to appear before the read for Python to classify the name as local.

---

## 5. Modifying a Global Variable Inside a Function

There is an important difference between **reading** a global variable and **changing** it.

A function can read a global variable directly. But if you want to assign a new value to that global variable from inside a function, you must declare it using the `global` keyword.

### Example: Without the `global` Keyword

```python
score = 10


def update_score():
    score = 50
    print("Inside function:", score)


update_score()
print("Outside function:", score)
```

**Output**

```text
Inside function: 50
Outside function: 10
```

Here, `score = 50` creates a local variable. It does not update the global variable.

### Example: With the `global` Keyword

```python
score = 10


def update_score():
    global score
    score = 50
    print("Inside function:", score)


update_score()
print("Outside function:", score)
```

**Output**

```text
Inside function: 50
Outside function: 50
```

### How does `global` work?

```python
global score
```

This statement tells Python:

> Use the global variable named `score`; do not create a new local variable with this name.

Now, the assignment `score = 50` updates the global variable.

### Important Rules

- Use `global variable_name` inside a function when you need to assign a new value to a global variable.
- You do not need `global` just to read a global variable.
- Use the `global` keyword carefully. Changing global variables from many functions can make a program harder to understand.

---

## 6. What Is Variable Lifetime?

**Variable lifetime** means how long a variable exists while a program is running.

In simple words:

> Lifetime tells us **how long a variable stays available**.

A variable's scope tells us where it can be used. Its lifetime tells us how long it exists.

Local and global variables have different lifetimes.

---

## 7. Lifetime of a Local Variable

A local variable is created when its function starts executing.

It remains available while that function call is running. When the function finishes, its local variables are no longer available for use outside that call.

### Example

```python
def calculate_square(number):
    result = number * number
    print("Square:", result)


calculate_square(5)
calculate_square(8)
```

**Output**

```text
Square: 25
Square: 64
```

### Understand the execution

**First function call:**

1. The function starts.
2. The local parameter `number` receives `5`.
3. The local variable `result` stores `25`.
4. The function prints the result.
5. The function finishes. Its local variables are no longer available for use outside that call.

**Second function call:**

1. The function starts again.
2. A new local parameter `number` receives `8`.
3. The local variable `result` stores `64`.
4. The function prints the result.
5. The function finishes.

Each function call gets its own local variables.

---

## 7.1. What Happens When a Function Is Called Multiple Times?

Every time a function is called, its local variables are created for that function call. When the function finishes, those local variables are no longer available outside that call.

If the same function is called again, its local variables are created again with fresh initial values.

### Example

```python
def show_number():
    number = 5
    number = number + 1
    print(number)

show_number()
show_number()
```

**Output**

```text
6
6
```

### Step-by-Step Explanation

**First function call:**

1. `show_number()` starts executing.
2. `number = 5` creates a local variable.
3. `number = number + 1` changes its value to `6`.
4. `print(number)` displays `6`.
5. The function finishes.

**Second function call:**

1. `show_number()` starts executing again.
2. A fresh local variable `number` is created.
3. Its initial value is again `5`.
4. It becomes `6`.
5. The function prints `6`.

**Important:** A local variable's value does not automatically carry over from one function call to another. Each function call gets its own local variables.

---

## 8. Lifetime of a Global Variable

A global variable is created when the program reaches its definition.

It generally remains available until the program finishes.

### Example

```python
college_name = "ABC College"


def show_college():
    print(college_name)


show_college()
show_college()
print(college_name)
```

**Output**

```text
ABC College
ABC College
ABC College
```

The global variable `college_name` remains available across both function calls and can also be used outside the function.

---

## 9. Difference Between Local and Global Variables

| Point | Local Variable | Global Variable |
|---|---|---|
| Where is it created? | Inside a function | Outside all functions |
| Where can it be accessed? | Normally only inside its function | Inside functions and outside them |
| Lifetime | During the function call | Generally until the program ends |
| Can another function use it directly? | No | Yes, it can read the global variable |
| How is it modified? | Direct assignment inside its function | Use `global` before assigning to it inside a function |

---

## 10. Scope vs Lifetime

These two terms are related, but they do not mean the same thing.

| Scope | Lifetime |
|---|---|
| Tells where a variable can be accessed | Tells how long a variable exists |
| Answers: "Where can I use it?" | Answers: "How long does it stay available?" |
| Example: A local variable is accessible inside its function | Example: A local variable exists during that function call |

**Easy way to remember:**

- **Scope = Where**
- **Lifetime = How long**

---

## 10.1. Scope of Variables in if, for and while Blocks

Python has different code blocks, such as `if` statements, `for` loops, `while` loops, and functions.

An important difference is that `if`, `for`, and `while` blocks do not create their own separate scope. They use the scope in which they are written.

Functions, however, create their own local scope.

### Example 1: Variable Inside a for Loop

```python
for number in range(3):
    pass

print(number)
```

**Output**

```text
2
```

**Why does it print 2?**

`range(3)` produces the values `0`, `1`, and `2`. The loop assigns these values to `number`, one by one.

| Iteration | Value assigned to `number` |
|---|---:|
| First | 0 |
| Second | 1 |
| Third | 2 |

After the loop finishes, `number` still contains its last assigned value, `2`. Because a `for` loop does not create a separate scope, the variable can be accessed after the loop.

### Example 2: What If the Variable Already Exists?

```python
number = 100

for number in range(3):
    pass

print(number)
```

**Output**

```text
2
```

**Explanation:**

- Initially, `number` contains `100`.
- The loop uses the same variable name.
- During the loop, its value changes to `0`, then `1`, and finally `2`.
- The previous value `100` is overwritten.

### Example 3: What Happens If the Loop Does Not Execute?

```python
for number in range(0):
    pass

print(number)
```

**Output**

```text
NameError: name 'number' is not defined
```

**Why does this error occur?**

- `range(0)` produces no values.
- The loop body never executes.
- Python never assigns a value to `number`.
- When `print(number)` runs, Python cannot find that name.

**Important:** A loop variable receives a value only when an iteration takes place. If the variable already had a value before the loop, that previous value would remain unchanged when the loop runs zero times.

### Example 4: Variable Inside a while Loop

```python
count = 0

while count < 3:
    last_value = count
    count += 1

print(last_value)
```

**Output**

```text
2
```

**Step-by-Step Explanation**

| Iteration | Value of `count` at the start | Value assigned to `last_value` |
|---|---:|---:|
| First | 0 | 0 |
| Second | 1 | 1 |
| Third | 2 | 2 |

After the third iteration, `count` becomes `3`. The condition `count < 3` is now false, so the loop stops. `last_value` still contains `2`.

### Example 5: Difference Between Loop Scope and Function Scope

```python
def demo():
    for number in range(3):
        pass

    print(number)

demo()
```

**Output**

```text
2
```

Here, `number` is accessible after the loop because the loop does not create a separate scope. It belongs to the function's local scope.

Now consider:

```python
def demo():
    for number in range(3):
        pass

demo()

print(number)
```

**Output**

```text
NameError: name 'number' is not defined
```

**Why?**

- The loop does not create a separate scope.
- The function creates its own local scope.
- Therefore, `number` belongs to `demo()`'s local scope.
- It cannot normally be accessed outside the function.

### Quick Comparison

| Code block | Creates a separate scope? |
|---|---|
| `if` statement | No |
| `for` loop | No |
| `while` loop | No |
| Function (`def`) | Yes |
| Class (`class`) | Yes |

**Golden Rule:** `if`, `for`, and `while` do not create their own scope. They use the scope in which they are written.

---

## 10.2. LEGB Rule in Python

Python needs a rule to decide where to search when it encounters a variable name. For this, Python follows the **LEGB Rule**.

LEGB stands for:

1. **L – Local**
2. **E – Enclosing**
3. **G – Global**
4. **B – Built-in**

Python searches for a name in this order.

### 1. Local (L)

Local means the current function's local scope.

```python
x = 100

def demo():
    x = 20
    print(x)

demo()
```

**Output**

```text
20
```

Python finds `x` in the local scope first, so it uses `20`.

### 2. Enclosing (E)

Enclosing means the scope of an outer function when another function is defined inside it. We will understand this in the Nested Scope section.

### 3. Global (G)

Global means the module-level scope, where variables are defined outside functions.

```python
x = 100

def demo():
    print(x)

demo()
```

**Output**

```text
100
```

Python does not find `x` locally, so it searches the global scope.

### 4. Built-in (B)

Built-in means names already provided by Python.

Examples include:

- `print()`
- `len()`
- `range()`
- `type()`
- `input()`

```python
word = "Python"
print(len(word))
```

**Output**

```text
6
```

Python finds `len()` in the built-in scope.

**Important Note:** LEGB describes how Python searches for names. Assignment inside a function has an additional rule: a name assigned in that function is normally treated as local unless declared `global` or `nonlocal`.

---

## 10.3. Nested Scope in Python

A function defined inside another function is called a **nested function**.

The inner function can access variables from its outer function. The outer function's scope is called the **enclosing scope** for the inner function.

### Example

```python
def outer():
    x = 4

    def inner():
        print(x)

    inner()

outer()
```

**Output**

```text
4
```

### Step-by-Step Explanation

**Step 1: The outer function starts**

```python
def outer():
    x = 4
```

When `outer()` runs, it creates a local variable `x` with value `4`.

**Step 2: The inner function is defined**

```python
def inner():
    print(x)
```

The inner function is defined inside `outer()`. Notice that `x` is not created inside `inner()`.

**Step 3: The inner function is called**

```python
inner()
```

When Python executes `print(x)`, it searches for `x`:

1. Local scope of `inner()` – Not found.
2. Enclosing scope of `outer()` – Found!
3. Python uses the value `4`.

**Step 4: The outer function finishes**

The call to `outer()` completes after `inner()` has executed.

### Visual Understanding

```text
outer() function
|
|-- x = 4
|
|-- inner() function
    |
    |-- print(x)
        |
        |-- x is not found in inner()
        |-- Python searches enclosing scope
        |-- Finds x = 4 in outer()
```

### Important Point: Reading vs Updating an Enclosing Variable

An inner function can read a variable from its enclosing function without using `nonlocal`.

However, if the inner function wants to assign a new value to that enclosing variable, it generally needs the `nonlocal` keyword.

```python
def outer():
    x = 4

    def inner():
        nonlocal x
        x = 10

    inner()
    print(x)

outer()
```

**Output**

```text
10
```

Here, `nonlocal x` tells Python to use the variable from the nearest enclosing function scope instead of creating a new local variable.

---

## 11. Common Mistakes to Avoid

### Mistake 1: Using a Local Variable Outside Its Function

```python
def display():
    message = "Welcome"


display()
print(message)
```

**Problem:** `message` is local to `display()`. It cannot be accessed outside the function.

### Mistake 2: Expecting a Local Assignment to Update a Global Variable

```python
count = 5


def update_count():
    count = 20


update_count()
print(count)
```

**Output**

```text
5
```

**Problem:** The assignment inside the function creates a local variable named `count`. The global variable remains `5`.

### Mistake 3: Forgetting the `global` Keyword When Updating a Global Variable

```python
total = 100


def update_total():
    global total
    total = 500


update_total()
print(total)
```

**Output**

```text
500
```

**Remember:** Use `global total` when you want the assignment inside the function to update the global variable.

---

## 12. Quick Revision

- A local variable is created inside a function.
- A global variable is created outside all functions.
- A local variable is normally accessible only inside its function.
- A function can read a global variable without using `global`.
- To assign a new value to a global variable inside a function, use the `global` keyword.
- A local variable's lifetime is associated with its function call.
- A global variable generally remains available until the program finishes.
- Calling a function again creates fresh local variables for that call.
- Assigning to a name anywhere inside a function normally makes it local throughout that function, unless declared `global` or `nonlocal`.
- `if`, `for`, and `while` do not create a separate scope; they use the surrounding scope.
- A loop variable is assigned only when an iteration occurs. If the loop runs zero times, a new loop variable is not created.
- Python searches for names using the LEGB order: Local, Enclosing, Global, Built-in.
- An inner function can read variables from its enclosing function.
- Use `nonlocal` when assigning to a variable in the nearest enclosing function scope.
- Scope means where a variable can be accessed.
- Lifetime means how long a variable exists.

---

## 13. Practice Questions

### A. Predict the Output

**Q1.**

```python
number = 25


def display():
    number = 10
    print(number)


display()
print(number)
```

*Hint: Check whether the function uses the local or global variable.*

**Q2.**

```python
message = "Python"


def show_message():
    print(message)


show_message()
print(message)
```

*Hint: The function is reading a global variable.*

**Q3.**

```python
value = 100


def update():
    global value
    value = 200


update()
print(value)
```

*Hint: The `global` keyword allows the function to update the global variable.*

**Q4.**

```python
def calculate(a):
    result = a * 2
    print(result)


calculate(5)
calculate(10)
```

*Hint: Each function call receives its own local parameter and local variable.*

**Q5.**

```python
x = 50


def first():
    x = 20
    print("First:", x)


def second():
    print("Second:", x)


first()
second()
print("Outside:", x)
```

*Hint: The local variable in `first()` does not change the global variable used by `second()`.*

### B. Find and Correct the Error

**Q6.** Find the error and correct the program so that it displays the message.

```python
def display_message():
    message = "Welcome to Python"


display_message()
print(message)
```

*Hint: Think about where the local variable can be accessed.*

**Q7.** Correct the program so that the global variable `price` is updated to `500`.

```python
price = 100


def update_price():
    price = 500


update_price()
print(price)
```

*Hint: The function should update the global variable, not create a local one.*

### C. Predict the Output – Scope and Lifetime

**Q6.**

```python
def show_number():
    number = 5
    number = number + 1
    print(number)

show_number()
show_number()
```

**Q7.**

```python
x = 10

def demo():
    print(x)
    x = 20

demo()
```

*Hint: Think about how Python treats a variable assigned inside a function.*

**Q8.**

```python
x = 10

def demo():
    print(x)
    local_x = 20

demo()
```

**Q9.**

```python
for number in range(3):
    pass

print(number)
```

**Q10.**

```python
number = 100

for number in range(3):
    pass

print(number)
```

**Q11.**

```python
for number in range(0):
    pass

print(number)
```

**Q12.**

```python
count = 0

while count < 3:
    last_value = count
    count += 1

print(last_value)
```

**Q13.**

```python
def outer():
    x = 4

    def inner():
        print(x)

    inner()

outer()
```

**Q14.**

```python
x = 100

def outer():
    x = 50

    def inner():
        x = 20
        print(x)

    inner()
    print(x)

outer()
print(x)
```

### D. Short Answer Questions

---

### C. Short Answer Questions

1. What is variable scope?
2. What is variable lifetime?
3. What is a local variable?
4. What is a global variable?
5. Can a function read a global variable without using the `global` keyword?
6. When do we use the `global` keyword?
7. What happens to a local variable when a function call finishes?
8. Write two differences between local and global variables.
