# Assignment: Python Modules and Imports

**Topics:** Modules, `import`, importing specific functions, standard
library modules, custom modules, importing from another folder, and
modular problem solving.

**Total Questions:** 12\
**Difficulty:** Basic to Intermediate

## General Instructions

1.  Create the required Python files with the exact file names mentioned
    in each question.
2.  Keep related functions inside the specified module.
3.  Use the main file to take input, call imported functions, and
    display output.
4.  Do not write all the logic inside `main.py` when the question asks
    you to create a separate module.
5.  Run the main file to test your program.
6.  Match the expected output format. Values may differ where random
    numbers or current dates are used.
7.  Use meaningful function and variable names.

------------------------------------------------------------------------

## Q1. Create Your First Module

**Difficulty:** Basic

Create two Python files:

``` text
question_1/
|
|-- main.py
|-- greetings.py
```

### Requirements

In `greetings.py`:

-   Create a function named `say_hello()`.
-   It should return the message `"Hello! Welcome to Python Modules."`.

In `main.py`:

-   Import the `greetings` module.
-   Call `say_hello()` using the module name.
-   Print the returned message.

### Expected Output

``` text
Hello! Welcome to Python Modules.
```

### Test Cases

  Test                      Expected Result
  ------------------------- ------------------------------
  Run `main.py`             Displays the welcome message
  Check the function call   Uses `greetings.say_hello()`

------------------------------------------------------------------------

## Q2. Import and Use Multiple Functions

**Difficulty:** Basic

Create two files:

``` text
question_2/
|
|-- main.py
|-- calculator.py
```

### Requirements

In `calculator.py`, create these functions:

-   `add(a, b)` -- Returns the sum.
-   `subtract(a, b)` -- Returns the difference.
-   `multiply(a, b)` -- Returns the product.

In `main.py`:

-   Import the complete `calculator` module.
-   Take two integer inputs from the user.
-   Call all three functions using the module name.
-   Display the results.

### Expected Output

``` text
Enter first number: 20
Enter second number: 10

Addition: 30
Subtraction: 10
Multiplication: 200
```

### Test Cases

  ----------------------------------------------------------------------------
    First Number  Second Number       Addition    Subtraction   Multiplication
  -------------- -------------- -------------- -------------- ----------------
              20             10             30             10              200

               7              3             10              4               21

               5              5             10              0               25
  ----------------------------------------------------------------------------

------------------------------------------------------------------------

## Q3. Import Specific Functions

**Difficulty:** Basic

Create two files:

``` text
question_3/
|
|-- main.py
|-- number_utils.py
```

### Requirements

In `number_utils.py`, create:

-   `find_square(n)` -- Returns the square of a number.
-   `find_cube(n)` -- Returns the cube of a number.
-   `find_double(n)` -- Returns double the number.

In `main.py`:

-   Import these three functions individually using
    `from ... import ...`.
-   Take one integer input.
-   Call the functions directly, without writing the module name before
    each function.
-   Display all three results.

### Expected Output

``` text
Enter a number: 4

Square: 16
Cube: 64
Double: 8
```

### Test Cases

    Input   Square   Cube   Double
  ------- -------- ------ --------
        4       16     64        8
        5       25    125       10
       10      100   1000       20

------------------------------------------------------------------------

## Q4. Use an Alias While Importing a Module

**Difficulty:** Basic

Create two files:

``` text
question_4/
|
|-- main.py
|-- temperature.py
```

### Requirements

In `temperature.py`, create:

-   `celsius_to_fahrenheit(celsius)` -- Converts Celsius to Fahrenheit.
-   `fahrenheit_to_celsius(fahrenheit)` -- Converts Fahrenheit to
    Celsius.

Use these formulas:

\[ F = (C `\times 9`{=tex}/5) + 32 \]

\[ C = (F - 32) `\times 5`{=tex}/9 \]

In `main.py`:

-   Import `temperature` using the alias `temp`.
-   Take a Celsius value and a Fahrenheit value from the user.
-   Call both functions using the alias.
-   Display the converted values up to two decimal places.

### Expected Output

``` text
Enter temperature in Celsius: 25
Enter temperature in Fahrenheit: 98.6

25.0 Celsius = 77.00 Fahrenheit
98.6 Fahrenheit = 37.00 Celsius
```

### Test Cases

    Celsius Input   Expected Fahrenheit
  --------------- ---------------------
                0                 32.00
               25                 77.00
              100                212.00

    Fahrenheit Input   Expected Celsius
  ------------------ ------------------
                  32               0.00
                98.6              37.00
                 212             100.00

------------------------------------------------------------------------

## Q5. Use the `math` Standard Library Module

**Difficulty:** Basic

Create a file named `main.py`.

### Requirements

-   Import the standard library module `math`.
-   Take an integer from the user.
-   Display its square root using `math.sqrt()`.
-   Display its factorial using `math.factorial()`.
-   Display the value of `math.pi`.

For this question, enter a non-negative integer.

### Expected Output

``` text
Enter a non-negative integer: 5

Square Root: 2.23606797749979
Factorial: 120
Value of PI: 3.141592653589793
```

### Test Cases

    Input         Square Root   Factorial
  ------- ------------------- -----------
        0                 0.0           1
        4                 2.0          24
        5    2.23606797749979         120
        6   2.449489742783178         720

------------------------------------------------------------------------

## Q6. Generate Random Numbers Using a Module

**Difficulty:** Basic

Create two files:

``` text
question_6/
|
|-- main.py
|-- otp_utils.py
```

### Requirements

In `otp_utils.py`:

-   Import the `random` module.
-   Create a function named `generate_otp()`.
-   Generate and return a random 4-digit integer between 1000 and 9999.

In `main.py`:

-   Import the `otp_utils` module.
-   Call `generate_otp()` three times.
-   Display each generated OTP.

### Expected Output

``` text
OTP 1: 4821
OTP 2: 7356
OTP 3: 1098
```

**Note:** The values above are only an example. Your generated values
will vary. A number may repeat by chance.

### Test Cases

  Test                   Expected Result
  ---------------------- --------------------------------------
  First function call    Returns an integer from 1000 to 9999
  Second function call   Returns an integer from 1000 to 9999
  Third function call    Returns an integer from 1000 to 9999
  Check returned type    Must be `int`

------------------------------------------------------------------------

## Q7. Create a Date and Time Module

**Difficulty:** Basic to Intermediate

Create two files:

``` text
question_7/
|
|-- main.py
|-- date_utils.py
```

### Requirements

In `date_utils.py`:

-   Import the `datetime` module.
-   Create a function named `get_current_date()` that returns today's
    date.
-   Create a function named `get_current_year()` that returns the
    current year.
-   Create a function named `get_current_time()` that returns the
    current time.

In `main.py`:

-   Import `date_utils`.
-   Call all three functions.
-   Display the returned values.

### Expected Output

``` text
Current Date: 2026-12-05
Current Year: 2026
Current Time: 10:30:45
```

**Note:** The date, year, and time depend on when you run the program.
The time format may differ if you choose a different display format.

### Test Cases

  Function               Expected Result
  ---------------------- --------------------------------
  `get_current_date()`   Returns today's date
  `get_current_year()`   Returns the current year
  `get_current_time()`   Returns the current local time

------------------------------------------------------------------------

## Q8. Import a Module from Another Folder

**Difficulty:** Intermediate

Create the following folder structure:

``` text
question_8/
|
|-- main.py
|
|-- utilities/
    |
    |-- __init__.py
    |-- calculator.py
```

### Requirements

In `utilities/calculator.py`, create:

-   `add(a, b)` -- Returns addition.
-   `subtract(a, b)` -- Returns subtraction.
-   `multiply(a, b)` -- Returns multiplication.
-   `divide(a, b)` -- Returns division.

In `main.py`:

-   Import the `calculator` module from the `utilities` folder.
-   Take two numbers from the user.
-   Call all four functions using the imported module.
-   Display all results.

For this question, assume the second number is not zero.

### Expected Output

``` text
Enter first number: 20
Enter second number: 5

Addition: 25
Subtraction: 15
Multiplication: 100
Division: 4.0
```

### Test Cases

  ------------------------------------------------------------------------------
        First      Second    Addition   Subtraction   Multiplication    Division
       Number      Number                                            
  ----------- ----------- ----------- ------------- ---------------- -----------
           20           5          25            15              100         4.0

           12           3          15             9               36         4.0

            8           2          10             6               16         4.0
  ------------------------------------------------------------------------------

------------------------------------------------------------------------

## Q9. Import Specific Functions from Another Folder

**Difficulty:** Intermediate

Create the following folder structure:

``` text
question_9/
|
|-- main.py
|
|-- student/
    |
    |-- __init__.py
    |-- student_utils.py
```

### Requirements

In `student/student_utils.py`, create:

-   `calculate_total(m1, m2, m3)` -- Returns total marks.
-   `calculate_percentage(total)` -- Returns percentage, assuming each
    subject is out of 100.
-   `check_pass(m1, m2, m3)` -- Returns `"Pass"` if all three marks are
    at least 33; otherwise, returns `"Fail"`.

In `main.py`:

-   Import these three functions individually from
    `student.student_utils`.
-   Take the student's name and marks in three subjects.
-   Call the imported functions directly.
-   Display the student's name, total, percentage, and result.

### Expected Output

``` text
Enter student name: Rahul
Enter marks in Python: 80
Enter marks in Java: 70
Enter marks in C: 90

----- STUDENT RESULT -----
Name: Rahul
Total Marks: 240
Percentage: 80.0
Result: Pass
```

### Test Cases

    Python   Java    C   Total   Percentage Result
  -------- ------ ---- ------- ------------ --------
        80     70   90     240         80.0 Pass
        33     33   33      99         33.0 Pass
        80     25   90     195         65.0 Fail
        20     30   40      90         30.0 Fail

------------------------------------------------------------------------

## Q10. Combine Multiple Functions to Generate a Shopping Bill

**Difficulty:** Intermediate

Create two files:

``` text
question_10/
|
|-- main.py
|-- shopping_utils.py
```

### Requirements

In `shopping_utils.py`, create:

-   `calculate_subtotal(price, quantity)` -- Returns price multiplied by
    quantity.
-   `calculate_discount(subtotal)` -- Returns 10% of the subtotal.
-   `calculate_final_amount(subtotal, discount)` -- Returns subtotal
    minus discount.
-   `display_bill(subtotal, discount, final_amount)` -- Displays all
    bill details.

In `main.py`:

-   Import the `shopping_utils` module.
-   Take product price and quantity from the user.
-   Call the functions in the correct order.
-   Pass the returned value of one function to the next function
    wherever required.
-   Display the final bill.

### Expected Output

``` text
Enter product price: 500
Enter quantity: 3

----- SHOPPING BILL -----
Subtotal: 1500.0
Discount: 150.0
Final Amount: 1350.0
```

### Test Cases

    Price   Quantity   Subtotal   Discount   Final Amount
  ------- ---------- ---------- ---------- --------------
      500          3       1500        150           1350
      200          2        400         40            360
     1000          1       1000        100            900

------------------------------------------------------------------------

## Q11. Create a Number Utilities Package

**Difficulty:** Intermediate

Create the following folder structure:

``` text
question_11/
|
|-- main.py
|
|-- number_tools/
    |
    |-- __init__.py
    |-- basic.py
    |-- advanced.py
```

### Requirements

In `number_tools/basic.py`, create:

-   `is_even(n)` -- Returns `True` if the number is even; otherwise,
    returns `False`.
-   `is_odd(n)` -- Returns `True` if the number is odd; otherwise,
    returns `False`.
-   `find_square(n)` -- Returns the square of the number.

In `number_tools/advanced.py`, create:

-   `find_factorial(n)` -- Returns the factorial of a non-negative
    integer.
-   `is_prime(n)` -- Returns `True` if the number is prime; otherwise,
    returns `False`.

In `main.py`:

-   Import `basic` and `advanced` from the `number_tools` folder.
-   Take an integer from the user.
-   Use all five functions.
-   Display their results.

### Expected Output

``` text
Enter a number: 5

Even: False
Odd: True
Square: 25
Factorial: 120
Prime: True
```

### Test Cases

    Input Even    Odd       Square   Factorial Prime
  ------- ------- ------- -------- ----------- -------
        2 True    False          4           2 True
        5 False   True          25         120 True
        4 True    False         16          24 False
        1 False   True           1           1 False
        0 True    False          0           1 False

------------------------------------------------------------------------

## Q12. Mini Project: Student Report Card Using Multiple Modules

**Difficulty:** Intermediate

Create a small Student Report Card application using separate modules.

### Project Structure

``` text
question_12/
|
|-- main.py
|
|-- student_utils/
    |
    |-- __init__.py
    |-- marks.py
    |-- result.py
    |-- display.py
```

### Requirements

**1. `student_utils/marks.py`**

Create:

-   `calculate_total(m1, m2, m3)` -- Returns total marks.
-   `calculate_percentage(total)` -- Returns percentage, assuming each
    subject is out of 100.

**2. `student_utils/result.py`**

Create:

-   `check_pass(m1, m2, m3)` -- Returns `"Pass"` if all subjects have at
    least 33 marks; otherwise, returns `"Fail"`.
-   `calculate_grade(percentage)` -- Returns:
    -   `"A+"` for percentage greater than or equal to 90.
    -   `"A"` for percentage greater than or equal to 75.
    -   `"B"` for percentage greater than or equal to 60.
    -   `"C"` for percentage greater than or equal to 40.
    -   `"F"` otherwise.

**3. `student_utils/display.py`**

Create:

-   `display_report(name, total, percentage, grade, result)` -- Displays
    the complete report card.

**4. `main.py`**

-   Import the required functions from the modules inside
    `student_utils`.
-   Take the student's name.
-   Take marks in three subjects.
-   Call the imported functions.
-   Pass calculated values to the appropriate functions.
-   Display the complete report card.

### Expected Output

``` text
Enter student name: Rahul
Enter marks in Python: 85
Enter marks in Java: 90
Enter marks in C: 80

========== STUDENT REPORT ==========

Name: Rahul
Total Marks: 255
Percentage: 85.0%
Grade: A
Result: Pass

====================================
```

### Test Cases

  Name      Python   Java    C   Total   Percentage Grade   Result
  ------- -------- ------ ---- ------- ------------ ------- --------
  Rahul         85     90   80     255        85.0% A       Pass
  Aman          95     92   98     285        95.0% A+      Pass
  Neha          65     70   60     195        65.0% B       Pass
  Priya         45     50   40     135        45.0% C       Pass
  Karan         20     80   70     170       56.67% C       Fail
  Mohan         20     25   30      75        25.0% F       Fail

**Important:** The grade is calculated from the percentage, while the
final result is calculated separately from the marks in all three
subjects.

------------------------------------------------------------------------

# Final Checklist

Before submitting the assignment, verify the following:

-   [ ] I created all required Python files.
-   [ ] I used the correct module names while importing.
-   [ ] I can import a complete module.
-   [ ] I can import specific functions.
-   [ ] I can use an alias while importing.
-   [ ] I can import a module from another folder.
-   [ ] I placed related functions in separate modules.
-   [ ] I reused functions instead of repeating code.
-   [ ] I combined multiple functions to solve a problem.
-   [ ] I tested my programs using the given test cases.

**Submission:** Submit the complete project folders for all questions.
Do not submit only screenshots or copied output.
