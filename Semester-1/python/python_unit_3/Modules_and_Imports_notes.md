# 3.9 Modules and Imports

## Learning Objectives

After studying this topic, you will be able to:

-   Explain why modules are useful.
-   Understand what a Python module is.
-   Import a complete module and use its functions.
-   Import specific functions from a module.
-   Use common Python standard library modules.
-   Create your own module and use it in another Python file.

------------------------------------------------------------------------

## 1. What Is a Module?

A **module** is a Python file (`.py`) that contains reusable Python
code.

A module can contain:

-   Functions
-   Variables
-   Classes
-   Other Python statements

For example, a file named `calculator.py` is a module if it contains
Python code.

``` python
# calculator.py

def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

The functions `add()` and `subtract()` are written in the
`calculator.py` module. We can use them in another Python file by
importing the module.

### Real-life example

Think about a school. Different departments handle different
responsibilities:

-   The Accounts Department handles fees.
-   The Examination Department handles marks and results.
-   The Library Department handles books.

Similarly, in a large Python project, we can keep related code in
separate modules instead of putting everything in one file.

## 2. Why Do We Need Modules?

Imagine writing a program that contains 30 different functions in one
file. As the program grows, it may become difficult to read, understand,
debug, and maintain.

Modules help us:

1.  **Organize code:** Keep related functions in separate files.
2.  **Reuse code:** Write a function once and use it in multiple
    programs.
3.  **Avoid repetition:** Do not copy the same function into every file.
4.  **Make maintenance easier:** Find and update code more easily.
5.  **Improve readability:** Keep each file focused on a particular
    responsibility.

### Without modules

``` python
# Everything is written in one file.

def add(a, b):
    return a + b

def calculate_percentage(total, maximum):
    return (total / maximum) * 100

def generate_otp():
    # OTP generation logic
    pass

# Main program also starts here.
```

As a project grows, this file may become very large.

### With modules

``` text
my_project/
|
|-- main.py
|-- calculator.py
|-- result.py
|-- otp.py
```

Each file handles a different responsibility. The main program imports
the functions it needs.

------------------------------------------------------------------------

## 3. The import Statement

Python provides the `import` statement to use code from another module.

### Syntax

``` python
import module_name
```

After importing a module, use the dot (`.`) operator to access its
functions or variables.

### Example: Using the math Module

Python provides a built-in collection of modules called the **standard
library**. The `math` module provides mathematical functions and
constants.

``` python
import math

print(math.sqrt(25))
print(math.factorial(5))
print(math.pi)
```

**Expected Output:**

``` text
5.0
120
3.141592653589793
```

**Explanation:**

-   `import math` makes the `math` module available.
-   `math.sqrt(25)` calls the `sqrt()` function from the `math` module.
-   `math.factorial(5)` calls the `factorial()` function.
-   `math.pi` accesses the `pi` constant.

In `math.sqrt(25)`:

  Part     Meaning
  -------- -----------------
  `math`   Module name
  `.`      Access operator
  `sqrt`   Function name
  `(25)`   Argument

### Another Example: Random Numbers

The `random` module provides functions for generating pseudo-random
values.

``` python
import random

print(random.randint(1000, 9999))
print(random.uniform(1, 10))
```

**Possible Output:**

``` text
4821
7.438291
```

The output can be different each time the program runs.

-   `random.randint(1000, 9999)` generates an integer from 1000 to 9999,
    including both limits.
-   `random.uniform(1, 10)` generates a floating-point number between
    the given limits.

### Generate a new OTP on every function call

``` python
import random

def generate_otp():
    return random.randint(1000, 9999)

print(generate_otp())
print(generate_otp())
print(generate_otp())
```

Each function call generates a new random value. A value can
occasionally repeat by chance.

> Note: `random` is suitable for learning and general randomization. For
> security-sensitive OTP generation, Python provides the `secrets`
> module.

------------------------------------------------------------------------

## 4. Importing Specific Functions

Sometimes we do not need the complete module. We may want to import only
a particular function.

### Syntax

``` python
from module_name import function_name
```

### Example

``` python
from math import sqrt

print(sqrt(36))
print(sqrt(81))
```

**Expected Output:**

``` text
6.0
9.0
```

Notice that we wrote `sqrt()` directly. We did not need to write
`math.sqrt()` because we imported the function itself.

### Importing more than one specific function

``` python
from math import sqrt, factorial

print(sqrt(49))
print(factorial(4))
```

**Expected Output:**

``` text
7.0
24
```

### Difference between the two approaches

**Approach 1: Import the complete module**

``` python
import math

print(math.sqrt(64))
```

**Approach 2: Import a specific function**

``` python
from math import sqrt

print(sqrt(64))
```

Both approaches work. Choose the style that makes the program clear.

### Import using an alias

An alias is another name given to a module or imported function.

``` python
import math as m

print(m.sqrt(100))
```

**Expected Output:**

``` text
10.0
```

Here, `m` is an alias for `math`.

------------------------------------------------------------------------

## 5. Standard Library Modules

Python provides many useful modules that are available with a standard
Python installation. This collection is called the **Python Standard
Library**.

We do not need to write these modules ourselves for ordinary use. We can
import them when required.

### Common standard library modules

  Module         Purpose
  -------------- --------------------------------------
  `math`         Mathematical functions and constants
  `random`       Random values
  `datetime`     Working with dates and times
  `statistics`   Basic statistical calculations
  `calendar`     Working with calendars
  `time`         Time-related functions

### Example 1: math

``` python
import math

print(math.sqrt(144))
print(math.pow(2, 3))
print(math.ceil(4.2))
print(math.floor(4.8))
```

**Expected Output:**

``` text
12.0
8.0
5
4
```

-   `sqrt()` returns the square root.
-   `pow()` returns a power value as a float.
-   `ceil()` rounds a number upward to the next integer.
-   `floor()` rounds a number downward to the previous integer.

### Example 2: datetime

``` python
import datetime

current_date = datetime.date.today()

print("Today's Date:", current_date)
```

**Possible Output:**

``` text
Today's Date: 2026-12-05
```

The date depends on the day the program runs.

### Example 3: statistics

``` python
import statistics

print(statistics.mean((10, 20, 30, 40)))
print(statistics.median((10, 20, 30, 40)))
```

**Expected Output:**

``` text
25
25.0
```

Here, a tuple is used to provide values to the functions.

------------------------------------------------------------------------

## 6. Creating and Using Your Own Module

We can create our own module by creating a Python file and writing
functions inside it.

Let's create a simple **Student Result Management System**.

### Step 1: Create the project structure

Create a folder named `student_project`.

Inside it, create these two Python files:

``` text
student_project/
|
|-- main.py
|
|-- result_utils.py
```

-   `result_utils.py` will contain reusable result-related functions.
-   `main.py` will contain the main program.

### Step 2: Write functions in result_utils.py

``` python
# result_utils.py

def calculate_total(m1, m2, m3):
    return m1 + m2 + m3


def calculate_percentage(total):
    return total / 3


def calculate_grade(percentage):
    if percentage >= 90:
        return "A+"
    elif percentage >= 75:
        return "A"
    elif percentage >= 60:
        return "B"
    elif percentage >= 40:
        return "C"
    else:
        return "Fail"


def check_result(m1, m2, m3):
    if m1 >= 33 and m2 >= 33 and m3 >= 33:
        return "Pass"
    else:
        return "Fail"
```

We have created four functions in `result_utils.py`.

### Step 3: Import and use the module in main.py

``` python
# main.py

import result_utils

name = input("Enter student name: ")

m1 = int(input("Enter Python marks: "))
m2 = int(input("Enter Java marks: "))
m3 = int(input("Enter C marks: "))

total = result_utils.calculate_total(m1, m2, m3)

percentage = result_utils.calculate_percentage(total)

grade = result_utils.calculate_grade(percentage)

result = result_utils.check_result(m1, m2, m3)

print("\n----- STUDENT RESULT -----")

print("Name:", name)
print("Total:", total)
print("Percentage:", percentage)
print("Grade:", grade)
print("Result:", result)
```

### Expected Output

``` text
Enter student name: Rahul
Enter Python marks: 85
Enter Java marks: 90
Enter C marks: 80

----- STUDENT RESULT -----

Name: Rahul
Total: 255
Percentage: 85.0
Grade: A
Result: Pass
```

### How does this work?

When Python executes:

``` python
import result_utils
```

It makes the `result_utils` module available to `main.py`.

When we write:

``` python
result_utils.calculate_total(85, 90, 80)
```

Python calls the `calculate_total()` function from `result_utils.py`.

The function calculates the total and returns the result to `main.py`.

### Understand the function call

``` python
result_utils.calculate_total(85, 90, 80)
```

  Part                Meaning
  ------------------- -----------------
  `result_utils`      Module name
  `.`                 Access operator
  `calculate_total`   Function name
  `(85, 90, 80)`      Arguments

### Important points

-   Both files are kept in the same folder in this example.
-   Run `main.py` to execute the main program.
-   The module file is imported automatically when needed.
-   The module does not need to be run separately.

------------------------------------------------------------------------

## 7. Importing a Module from Another Folder

A module can also be stored inside a different folder.

### Example folder structure

``` text
my_project/
|
|-- main.py
|
|-- utils/
    |
    |-- __init__.py
    |-- calculator.py
    |-- greetings.py
```

Here, `calculator.py` and `greetings.py` are inside the `utils` folder.

The `__init__.py` file is commonly used to mark a regular Python
package. It can be empty.

### Step 1: Create calculator.py

``` python
# utils/calculator.py

def add(a, b):
    return a + b


def subtract(a, b):
    return a - b
```

### Step 2: Create greetings.py

``` python
# utils/greetings.py

def say_hello(name):
    return f"Hello, {name}!"
```

### Step 3: Import modules in main.py

``` python
# main.py

from utils import calculator, greetings

print(calculator.add(10, 20))
print(calculator.subtract(20, 10))

print(greetings.say_hello("Rahul"))
```

**Expected Output:**

``` text
30
10
Hello, Rahul!
```

### Importing a specific function from another folder

``` python
from utils.calculator import add

print(add(10, 20))
```

**Expected Output:**

``` text
30
```

### Remember

  ------------------------------------------------------------------------
  Import statement                     Meaning
  ------------------------------------ -----------------------------------
  `import calculator`                  Import a module

  `from calculator import add`         Import a specific function

  `from utils import calculator`       Import a module from a folder

  `from utils.calculator import add`   Import a function from a module
                                       inside a folder
  ------------------------------------------------------------------------

For beginners, keep the project files in the same project directory and
run the main file from that project.

------------------------------------------------------------------------

# 3.10 Modular Problem Solving

## Learning Objectives

After studying this topic, you will be able to:

-   Break a large problem into smaller functions.
-   Reuse functions instead of repeating code.
-   Combine multiple functions to solve a problem.
-   Write clean, readable, and organized programs.

------------------------------------------------------------------------

## 1. What Is Modular Problem Solving?

**Modular problem solving** means dividing a large problem into smaller
parts and solving each part separately.

Each part performs a particular task. In Python, we commonly create
functions to handle these tasks.

### Real-life example: Online Shopping

Think about an online shopping application.

It performs several tasks:

1.  Calculate the total price.
2.  Calculate the discount.
3.  Calculate the final amount.
4.  Display the bill.

Instead of writing all the logic together, we can create a separate
function for each task.

This makes the program easier to understand and maintain.

------------------------------------------------------------------------

## 2. Breaking a Program into Functions

Let's understand this with a simple example.

### Problem: Calculate the final shopping bill

A customer purchases a product.

Requirements:

1.  Take product price.
2.  Calculate a 10% discount.
3.  Calculate the final price.
4.  Display all details.

### Approach 1: Without breaking the problem into functions

``` python
price = float(input("Enter product price: "))

discount = price * 10 / 100

final_price = price - discount

print("Product Price:", price)
print("Discount:", discount)
print("Final Price:", final_price)
```

This program works, but all operations are written together.

### Approach 2: Breaking the problem into functions

``` python
def calculate_discount(price):
    return price * 10 / 100


def calculate_final_price(price, discount):
    return price - discount


def display_bill(price, discount, final_price):
    print("Product Price:", price)
    print("Discount:", discount)
    print("Final Price:", final_price)


price = float(input("Enter product price: "))

discount = calculate_discount(price)

final_price = calculate_final_price(price, discount)

display_bill(price, discount, final_price)
```

**Expected Output:**

``` text
Enter product price: 2000

Product Price: 2000.0
Discount: 200.0
Final Price: 1800.0
```

### Understand the division of work

  Function                    Responsibility
  --------------------------- ------------------------
  `calculate_discount()`      Calculates discount
  `calculate_final_price()`   Calculates final price
  `display_bill()`            Displays bill details

Each function performs one specific task.

This is called breaking a program into smaller functions.

------------------------------------------------------------------------

## 3. Reusing Functions

One of the biggest advantages of functions is that we can reuse them
whenever required.

Suppose we want to calculate the discount for three different products.

Without reusing a function, we may repeat the same calculation:

``` python
price1 = 1000
discount1 = price1 * 10 / 100

price2 = 2000
discount2 = price2 * 10 / 100

price3 = 3000
discount3 = price3 * 10 / 100

print(discount1)
print(discount2)
print(discount3)
```

The same formula is repeated three times.

### Better approach: Use a reusable function

``` python
def calculate_discount(price):
    return price * 10 / 100


print(calculate_discount(1000))
print(calculate_discount(2000))
print(calculate_discount(3000))
```

**Expected Output:**

``` text
100.0
200.0
300.0
```

We wrote the calculation once and reused it three times.

### Benefits of reusing functions

-   Less repeated code.
-   Easier maintenance.
-   Better readability.
-   Fewer chances of making mistakes.
-   Faster development.

------------------------------------------------------------------------

## 4. Combining Multiple Functions

A program often needs multiple functions to work together.

The output of one function can become the input of another function.

### Example: Calculate Student Result

Requirements:

1.  Calculate total marks.
2.  Calculate percentage.
3.  Calculate grade.
4.  Display the final result.

``` python
def calculate_total(m1, m2, m3):
    return m1 + m2 + m3


def calculate_percentage(total):
    return total / 3


def calculate_grade(percentage):
    if percentage >= 90:
        return "A+"
    elif percentage >= 75:
        return "A"
    elif percentage >= 60:
        return "B"
    elif percentage >= 40:
        return "C"
    else:
        return "Fail"


def display_result(name, total, percentage, grade):
    print("\n----- RESULT -----")
    print("Name:", name)
    print("Total:", total)
    print("Percentage:", percentage)
    print("Grade:", grade)


# Main Program

name = input("Enter student name: ")

m1 = int(input("Enter marks of subject 1: "))
m2 = int(input("Enter marks of subject 2: "))
m3 = int(input("Enter marks of subject 3: "))

total = calculate_total(m1, m2, m3)

percentage = calculate_percentage(total)

grade = calculate_grade(percentage)

display_result(name, total, percentage, grade)
```

**Expected Output:**

``` text
Enter student name: Rahul
Enter marks of subject 1: 80
Enter marks of subject 2: 90
Enter marks of subject 3: 70

----- RESULT -----
Name: Rahul
Total: 240
Percentage: 80.0
Grade: A
```

### Understand how functions work together

``` text
        Student Marks
              |
              v
      calculate_total()
              |
              v
      Total Marks: 240
              |
              v
   calculate_percentage()
              |
              v
      Percentage: 80.0
              |
              v
       calculate_grade()
              |
              v
          Grade: A
              |
              v
       display_result()
              |
              v
        Final Result
```

### Important concept

Look at this statement:

``` python
percentage = calculate_percentage(total)
```

Here, we are passing the returned value of `calculate_total()` through
the variable `total` to another function.

Similarly:

``` python
grade = calculate_grade(percentage)
```

The percentage is passed to the `calculate_grade()` function.

This is how multiple functions can work together to solve a bigger
problem.

------------------------------------------------------------------------

## 5. Writing Readable Modular Programs

A good program should not only produce the correct output. It should
also be easy to read and understand.

Follow these practices while writing modular programs.

### Rule 1: Give meaningful function names

**Bad:**

``` python
def f(a, b):
    return a + b
```

**Good:**

``` python
def calculate_sum(a, b):
    return a + b
```

A meaningful name tells us what the function does.

### Rule 2: Give each function one clear responsibility

**Less organized:**

``` python
def student_data(name, m1, m2, m3):
    total = m1 + m2 + m3
    percentage = total / 3

    print("Name:", name)
    print("Total:", total)
    print("Percentage:", percentage)
```

**Better organized:**

``` python
def calculate_total(m1, m2, m3):
    return m1 + m2 + m3


def calculate_percentage(total):
    return total / 3


def display_student(name, total, percentage):
    print("Name:", name)
    print("Total:", total)
    print("Percentage:", percentage)
```

Now each function has a clear responsibility.

### Rule 3: Avoid repeating the same code

If the same calculation is required multiple times, create a function
and reuse it.

### Rule 4: Keep the main program simple

The main program should describe the steps of the problem clearly.

``` python
price = 2000

discount = calculate_discount(price)

final_price = calculate_final_price(price, discount)

display_bill(price, discount, final_price)
```

Even without reading the internal logic of every function, we can
understand what the program is doing.

### Rule 5: Use comments where necessary

Comments should explain important logic, not repeat every line of code.

``` python
def calculate_discount(price):
    # Apply a 10% discount.
    return price * 10 / 100
```

------------------------------------------------------------------------

# Difference Between Functions, Modules and Modular Problem Solving

  -----------------------------------------------------------------------
  Concept                             Meaning
  ----------------------------------- -----------------------------------
  Function                            A reusable block of code that
                                      performs a task

  Module                              A Python file containing reusable
                                      code

  Import                              A statement used to access code
                                      from another module

  Modular Problem Solving             Dividing a large problem into
                                      smaller functions or modules
  -----------------------------------------------------------------------

### Understand with one example

``` text
                Project
                   |
          -------------------
          |                 |
       main.py          calculator.py
          |                 |
       Uses functions       |
          |                 |
          |            add()
          |            subtract()
          |            multiply()
          |                 |
          -------------------
```

-   `add()` is a function.
-   `calculator.py` is a module.
-   `import calculator` imports the module.
-   Dividing a project into smaller responsibilities is modular problem
    solving.

------------------------------------------------------------------------

# Common Mistakes to Avoid

### Mistake 1: Forgetting the module name

``` python
import math

print(sqrt(25))  # NameError
```

**Correct:**

``` python
import math

print(math.sqrt(25))
```

Or:

``` python
from math import sqrt

print(sqrt(25))
```

### Mistake 2: Incorrect file name

If the file is named `calculator.py`, write:

``` python
import calculator
```

Do not write:

``` python
import calculator.py
```

### Mistake 3: Using the wrong folder

If the module is inside a folder, use the correct import path.

``` python
from utils.calculator import add
```

### Mistake 4: Giving your file the same name as a standard library module

Avoid naming your own files `random.py`, `math.py`, or `statistics.py`.
Such names can conflict with Python's standard library modules.

------------------------------------------------------------------------

# Quick Revision

1.  A module is a Python file containing reusable code.
2.  The `import` statement allows us to use another module.
3.  We can import an entire module or specific functions.
4.  Python provides many standard library modules, such as `math`,
    `random`, and `datetime`.
5.  We can create our own modules by creating `.py` files.
6.  Functions help us divide large problems into smaller tasks.
7.  Reusing functions reduces code repetition.
8.  Multiple functions can work together to solve a bigger problem.
9.  Readable modular programs are easier to understand, debug, and
    maintain.

------------------------------------------------------------------------

# Practice Questions

## Part A: Understand Modules and Imports

**Q1.** What is a Python module? Explain with an example.

**Q2.** Why do we use modules in Python? Write any four benefits.

**Q3.** What is the difference between a module and a function?

**Q4.** What is the purpose of the `import` statement?

**Q5.** What is the difference between the following statements?

``` python
import math
```

``` python
from math import sqrt
```

**Q6.** Identify the output:

``` python
import math

print(math.sqrt(81))
print(math.factorial(4))
```

**Q7.** Identify the output:

``` python
import random

print(type(random.randint(1, 10)))
print(type(random.uniform(1, 10)))
```

**Q8.** Write a program to generate a random 4-digit number using the
`random` module.

**Q9.** Write a program to display the current date using the `datetime`
module.

**Q10.** Create a module named `greetings.py` containing a function
`say_hello()`. Import and use it in `main.py`.

## Part B: Modular Problem Solving

**Q11.** Create a function named `calculate_square(n)` that returns the
square of a number. Call it for three different numbers.

**Q12.** Create separate functions to calculate the area and perimeter
of a rectangle.

**Q13.** Create a program that uses separate functions to calculate:

-   Total marks
-   Percentage
-   Grade

**Q14.** Create a simple calculator using separate functions for
addition, subtraction, multiplication, and division.

**Q15.** Create a program for an electricity bill:

-   `calculate_units_charge(units)` -- Calculates the charge at ₹5 per
    unit.
-   `calculate_fixed_charge()` -- Returns a fixed charge of ₹100.
-   `calculate_total_bill(units_charge, fixed_charge)` -- Calculates the
    final bill.
-   `display_bill()` -- Displays all bill details.

**Q16.** Create a program for a shopping bill using separate functions:

-   Calculate discount.
-   Calculate final price.
-   Display the bill.

**Q17.** Create a module named `number_utils.py` containing:

-   `is_even(n)`
-   `is_positive(n)`
-   `find_square(n)`
-   `find_cube(n)`

Import this module into `main.py` and use all four functions.

**Q18.** Create a folder named `utilities` and create a module named
`temperature.py` inside it.

Create these functions:

-   `celsius_to_fahrenheit(celsius)`
-   `fahrenheit_to_celsius(fahrenheit)`

Import these functions into `main.py` and use them.

------------------------------------------------------------------------

# Mini Project: Student Report Card

Create a project using two Python files.

### Project Structure

``` text
student_report/
|
|-- main.py
|
|-- student_utils.py
```

### File 1: student_utils.py

Create the following functions:

1.  `calculate_total(m1, m2, m3)` -- Returns total marks.
2.  `calculate_percentage(total)` -- Returns percentage.
3.  `calculate_grade(percentage)` -- Returns grade.
4.  `check_result(m1, m2, m3)` -- Returns Pass or Fail.
5.  `display_report(name, total, percentage, grade, result)` -- Displays
    the report card.

### File 2: main.py

Requirements:

1.  Import the `student_utils` module.
2.  Take the student's name.
3.  Take marks of three subjects.
4.  Use the imported functions to calculate the result.
5.  Display the complete report card.

**Challenge:** Keep all calculation-related functions inside
`student_utils.py`. Keep the input and main program flow inside
`main.py`.
