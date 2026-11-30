# PYTHON ASSIGNMENT — VARIABLE SCOPE AND LIFETIME

**Topic:** Variable Scope and Lifetime  
**Total Questions:** 35

---

## Instructions

1. Read each question carefully before writing your answer or program.
2. For Questions 1–18, predict the exact output. If the code produces an error, write the error type and explain why it occurs.
3. For Questions 19–35, write a complete Python program according to the given requirements.
4. Use meaningful variable and function names.
5. Follow proper indentation, especially in functions and nested functions.
6. Remember that `if`, `for`, and `while` do not create a separate scope.
7. Do not use concepts that have not been covered in class.

---

# Section A — Predict the Output (Q1–Q18)

**Instructions:** Predict the exact output of each program. If an error occurs, identify the error and briefly explain the reason.

### Q1. Local Variable in a Function

```python
def show_number():
    number = 5
    number = number + 1
    print(number)

show_number()
show_number()
```

### Q2. Local and Global Variables with the Same Name

```python
number = 100

def show_number():
    number = 50
    print("Inside:", number)

show_number()
print("Outside:", number)
```

### Q3. Reading a Global Variable

```python
college = "ABC College"

def display():
    print("Welcome to", college)

display()
print(college)
```

### Q4. Reading a Global Variable Before Assigning the Same Name Locally

```python
x = 10

def demo():
    print(x)
    x = 20

demo()
```

Write the error type and explain why Python does not print `10`.

### Q5. Using a Different Local Variable Name

```python
x = 10

def demo():
    print(x)
    local_x = 20
    print(local_x)

demo()
print(x)
```

### Q6. Updating a Global Variable

```python
score = 15

def update_score():
    global score
    score = score + 5
    print("Inside:", score)

update_score()
print("Outside:", score)
```

### Q7. Local Variables in Different Functions

```python
def first():
    value = 10
    print(value)

def second():
    value = 25
    print(value)

first()
second()
first()
```

### Q8. Variable Created Inside an if Block

```python
if True:
    message = "Python is easy"

print(message)
```

### Q9. Variable Created Inside a for Loop

```python
for number in range(4):
    pass

print(number)
```

### Q10. An Existing Variable Used by a for Loop

```python
number = 100

for number in range(2, 5):
    pass

print(number)
```

### Q11. A Loop That Does Not Execute

```python
for count in range(0):
    pass

print(count)
```

Identify the error and explain why the loop variable was not assigned a value.

### Q12. Variable Created Inside a while Loop

```python
count = 1

while count <= 4:
    last_value = count * 2
    count += 1

print(last_value)
```

### Q13. A while Loop That Does Not Execute

```python
count = 5

while count < 5:
    result = count * 10

print(result)
```

Identify the error and explain why it occurs.

### Q14. Loop Variable Inside a Function

```python
def calculate():
    for number in range(3):
        pass

    print(number)

calculate()
```

### Q15. Accessing a Function's Local Variable Outside the Function

```python
def calculate():
    result = 25
    print(result)

calculate()
print(result)
```

Write the output up to the point where the error occurs and identify the error.

### Q16. Nested Function and Enclosing Scope

```python
def outer():
    number = 40

    def inner():
        print(number)

    inner()

outer()
```

### Q17. Local, Enclosing, and Global Variables

```python
value = 100

def outer():
    value = 50

    def inner():
        value = 20
        print("Inner:", value)

    inner()
    print("Outer:", value)

outer()
print("Global:", value)
```

### Q18. Updating an Enclosing Variable with nonlocal

```python
def outer():
    count = 5

    def inner():
        nonlocal count
        count = count + 3
        print("Inner:", count)

    inner()
    print("Outer:", count)

outer()
```

---

# Section B — Statement-Based Programming Questions (Q19–Q35)

**Instructions:** Write a complete Python program for each problem. Use functions wherever required. Some questions require nested functions. Read the requirements carefully.

### Q19. Personal Greeting Function

Write a function named `greet_student()` that stores a student's name in a local variable and prints a welcome message.

**Requirements:**
- Create the variable `student_name` inside the function.
- Print a message such as `Welcome to Python, Rahul!`.
- Call the function two times.
- Observe that each function call creates its own local variables.

### Q20. Simple Calculator Using Functions

Create four separate functions to perform addition, subtraction, multiplication, and division.

**Requirements:**
- Each function must accept two numbers as parameters.
- Each function must calculate and print its result.
- Call all four functions using the same two numbers.
- Do not use a global variable to store the calculation result.

### Q21. Student Marks and Result Display

Write a function named `display_result()` that accepts a student's name and marks.

**Requirements:**
- Store the student's name and marks in local variables or parameters.
- Calculate the percentage assuming the total marks are 100.
- Print the student's name, marks, and percentage.
- Call the function for at least three students.
- Use the same parameter names in the function; each call should work independently.

### Q22. Counter Using a Global Variable

Create a global variable named `visitor_count` and initialize it to `0`.

Write a function named `record_visit()`.

**Requirements:**
- Use the `global` keyword to update `visitor_count`.
- Increase the count by `1` every time the function is called.
- Print the updated visitor count.
- Call the function at least five times.
- Finally, print the total number of visitors outside the function.

### Q23. Shopping Cart Total Using a Global Variable

Create a global variable named `total_amount` and initialize it to `0`.

Write a function named `add_item()` that accepts an item's price.

**Requirements:**
- Use the `global` keyword to update `total_amount`.
- Add the received price to the existing total.
- Print the updated total after each function call.
- Call the function for at least four different item prices.
- Print the final bill outside the function.

### Q24. Temperature Conversion Functions

Create two functions:
- `celsius_to_fahrenheit()`
- `fahrenheit_to_celsius()`

**Requirements:**
- Accept the temperature as a parameter.
- Calculate the converted temperature using the correct formula.
- Store intermediate calculations in local variables.
- Print the converted temperature.
- Call both functions multiple times with different values.
- Make sure one function's local variables do not affect the other function.

### Q25. Find the Largest of Three Numbers Using a Function

Write a function named `find_largest()` that accepts three numbers.

**Requirements:**
- Find the largest number using comparison operators and conditional statements.
- Store the result in a local variable.
- Print the largest number.
- Call the function at least three times with different sets of numbers.
- Do not use a global variable for the result.

### Q26. Employee Salary Calculator

Write a function named `calculate_salary()` that accepts an employee's basic salary.

**Requirements:**
- Calculate house rent allowance (HRA) as 20% of basic salary.
- Calculate travel allowance as 10% of basic salary.
- Calculate gross salary by adding basic salary, HRA, and travel allowance.
- Use local variables for all calculations.
- Print a properly formatted salary summary.
- Call the function for at least three employees.

### Q27. Exam Attempt Tracker

Create a global variable named `attempt_count` and initialize it to `0`.

Write a function named `record_attempt()`.

**Requirements:**
- Use `global` to increase `attempt_count` by `1`.
- Print the current attempt number every time the function is called.
- Call the function whenever a student submits an answer.
- After recording four attempts, print the final attempt count outside the function.

### Q28. Login System with a Nested Function

Write a function named `login_system()`.

Inside it, create a nested function named `check_credentials()`.

**Requirements:**
- Store a correct username and password in the outer function.
- The inner function should accept an entered username and password.
- Compare the entered values with the correct credentials.
- Print `Login successful` if both match.
- Otherwise, print `Invalid username or password`.
- Call the inner function at least three times with different credentials.
- Keep the credential variables inside the outer function.

### Q29. Bank Account with a Nested Function

Write a function named `bank_account()`.

Inside it, create a nested function named `show_balance()`.

**Requirements:**
- Store the initial account balance in the outer function.
- The inner function should display the current balance.
- Call the inner function to display the initial balance.
- Deposit an amount by updating the outer function's balance.
- Call the inner function again to display the updated balance.
- Keep the balance variable inside the outer function.

### Q30. Bank Deposit and Withdrawal Using nonlocal

Write a function named `bank_account()` with an initial balance of `5000`.

Inside it, create two nested functions:
- `deposit(amount)`
- `withdraw(amount)`

**Requirements:**
- Both inner functions must update the balance stored in the outer function.
- Use `nonlocal` to update the enclosing `balance` variable.
- A deposit should increase the balance.
- A withdrawal should decrease the balance only if sufficient funds are available.
- Print the balance after each successful transaction.
- Call both functions multiple times with different amounts.

### Q31. Student Performance Analyzer with Nested Functions

Write a function named `analyze_student()` that accepts a student's name and marks in three subjects.

Inside it, create the following nested functions:
- `calculate_total()` — calculate and print the total marks.
- `calculate_average()` — calculate and print the average marks.
- `display_report()` — display the student's name, total, and average.

**Requirements:**
- Keep the student's name and subject marks in the outer function.
- The nested functions should access these values from the enclosing scope.
- Call the nested functions from the outer function.
- Call `analyze_student()` for at least two students.

### Q32. Digital Wallet with Nested Functions

Write a function named `digital_wallet()` that stores an initial wallet balance.

Inside it, create three nested functions:
- `add_money(amount)`
- `spend_money(amount)`
- `show_balance()`

**Requirements:**
- Use `nonlocal` in functions that update the enclosing wallet balance.
- Adding money should increase the balance.
- Spending money should decrease the balance only when sufficient money is available.
- `show_balance()` should display the current balance.
- Perform at least two deposits and two spending transactions.
- Display the balance after every transaction.

### Q33. Electricity Bill Calculator with Nested Functions

Write a function named `electricity_bill()` that accepts a customer's name and electricity units consumed.

Inside it, create the following nested functions:
- `calculate_charge()` — calculate the electricity charge.
- `calculate_surcharge()` — calculate an additional surcharge of 5% on the electricity charge.
- `display_bill()` — display the customer's name, units, electricity charge, surcharge, and final bill.

Use the following rate structure:

| Units consumed | Rate per unit |
|---|---:|
| First 100 units | ₹2 |
| Next 100 units (101–200) | ₹3 |
| Above 200 units | ₹5 |

**Requirements:**
- Calculate the charge according to the given slabs.
- The nested functions must access the customer's details and calculated values from the enclosing function.
- Call `display_bill()` from the outer function.
- Test the program with at least three different customers.

### Q34. Order Management System with Nested Functions

Write a function named `place_order()` that accepts a customer's name and the price of three products.

Inside it, create the following nested functions:
- `calculate_subtotal()` — calculate the total price of the three products.
- `apply_discount()` — apply a 10% discount if the subtotal is ₹1000 or more; otherwise, no discount.
- `print_invoice()` — display the customer's name, subtotal, discount, and final amount.

**Requirements:**
- Keep the customer's name and product prices in the outer function.
- Use the enclosing scope to access these values inside nested functions.
- Display a complete invoice.
- Call `place_order()` for at least three customers.

### Q35. Student Attendance Tracker with Nested Functions

Write a function named `attendance_tracker()` that manages one student's attendance.

**Requirements:**
- Store the student's name, total classes, and attended classes in the outer function.
- Create a nested function named `mark_attendance()` that increases the attended-class count by `1`. Use `nonlocal` to update the enclosing variable.
- Create another nested function named `calculate_percentage()` that calculates the attendance percentage.
- Create a nested function named `display_status()` that prints the student's name, attended classes, total classes, attendance percentage, and eligibility status.
- A student is eligible when attendance is at least 75%.
- Mark attendance multiple times and display the updated status.
- Call `attendance_tracker()` for at least two students.
