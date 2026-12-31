# Assignment: Errors and Exception Handling

**Difficulty:** Easy to Medium  
**Total Questions:** 20

## Instructions

1. Attempt all questions in Python.
2. Follow the questions in the given order.
3. Use appropriate exception types wherever required.
4. Do not use unnecessary `try-except` blocks.
5. Display meaningful error messages.

## Section 1: Understanding Errors (Easy)

### Q1. Identify the Error Type

Identify whether each given error is a Syntax Error, Runtime Error, or Logical Error.

1. Missing colon after an `if` statement.
2. Dividing a number by zero.
3. Calculating the area of a rectangle using `length + width` instead of multiplication.
4. Using an undefined variable.
5. Incorrect indentation inside a function.

### Q2. Identify the Exception

Write the name of the exception that occurs in each statement.

1. `print(10 / 0)`
2. `int("hello")`
3. `print(10 + "20")`
4. `print(age)` when `age` is not defined.
5. `student = {"name": "Rahul"}; print(student["marks"])`

### Q3. Find and Correct the Error

Identify and correct the error in each program.

**a.**
```python
number = int(input("Enter number: "))
if number > 0
    print("Positive")
```

**b.**
```python
number = 10
result = number / 0
print(result)
```

**c.**
```python
length = 10
width = 5
area = length + width
print("Area:", area)
```

## Section 2: try and except (Easy)

### Q4. Safe Integer Conversion

Write a program to accept an integer from the user and display its square.

If the user enters an invalid value, handle the `ValueError` exception and display an appropriate message.

### Q5. Safe Division

Write a program to accept two numbers from the user and divide the first number by the second number.

Handle `ZeroDivisionError` if the second number is zero.

### Q6. Multiple Exception Handling

Write a program to accept two integer values from the user and perform division.

Handle the following exceptions separately:

- `ValueError`
- `ZeroDivisionError`

### Q7. Exception Message Using `as`

Write a program that accepts a number and calculates:

`Result = 100 / number`

If an exception occurs, display the actual exception message using `as`.

### Q8. Handling Multiple Exceptions Together

Write a program to accept an integer from the user and calculate its reciprocal.

Handle `ValueError` and `ZeroDivisionError` using a single `except` block.

### Q9. General Exception Handling

Write a program to accept two values from the user and perform addition.

Use `except Exception as error` to display the error message if an exception occurs.

## Section 3: Multiple Exceptions and else (Easy to Medium)

### Q10. Student Marks Calculator

Write a program to accept marks and calculate the percentage.

- Handle `ValueError` if the user enters a non-numeric value.
- Display the percentage inside the `else` block if the input is successfully converted.

### Q11. Simple Calculator

Create a calculator that accepts two numbers and an operator (`+`, `-`, `*`, `/`).

Perform the selected operation.

Handle the following exceptions:

- `ValueError` for invalid numeric input.
- `ZeroDivisionError` for division by zero.

Display the result inside the `else` block.

### Q12. Read a Student File

Write a program to read the contents of `students.txt`.

If the file does not exist, handle the `FileNotFoundError` exception and display:

```text
Student file not found!
```

Use `with open()` to handle the file.

### Q13. Understanding finally

Write a program that accepts a number and calculates its square.

Use `try`, `except`, `else`, and `finally` blocks.

Expected behaviour:

- If valid input is entered, display its square.
- If invalid input is entered, display an error message.
- The `else` block should execute only when no exception occurs.
- The `finally` block should always display `Program execution completed`.

## Section 4: Raising Exceptions (Medium)

### Q14. Age Validation Using raise

Write a program to accept a person's age.

- If age is negative, raise a `ValueError` with the message `"Age cannot be negative"`.
- Otherwise, display the entered age.

Handle the raised exception using `try-except`.

### Q15. Student Marks Validation

Write a function `validate_marks(marks)`.

- If marks are less than 0 or greater than 100, raise a `ValueError`.
- Display `"Marks must be between 0 and 100"` as the custom error message.
- Otherwise, return the marks.

Take marks as input and handle exceptions properly.

### Q16. ATM Withdrawal System

Write a function `withdraw(balance, amount)`.

Apply the following conditions:

1. If the withdrawal amount is zero or negative, raise a `ValueError` with the message `"Amount must be positive"`.
2. If the withdrawal amount is greater than the available balance, raise a `ValueError` with the message `"Insufficient balance"`.
3. Otherwise, return the remaining balance.

Handle the exception and display the appropriate message.

### Q17. Password Length Validation

Write a function `validate_password(password)`.

- If the password contains fewer than 8 characters, raise a `ValueError` with the message `"Password must contain at least 8 characters"`.
- Otherwise, return `"Password accepted"`.

Handle the exception using `try-except`.

## Section 5: Mixed Practice (Medium)

### Q18. Electricity Bill Calculator

Write a program that accepts the number of electricity units consumed.

Calculate the bill using the following rates:

| Units | Rate |
|---|---:|
| First 100 units | ₹5/unit |
| Next 100 units | ₹7/unit |
| Above 200 units | ₹10/unit |

Requirements:

- Raise a `ValueError` if units are negative.
- Handle invalid input using exception handling.
- Display the bill only when the input is valid.
- Use `else` for displaying the successful result.

### Q19. Bank Account Transaction

Write a function `deposit(balance, amount)`.

Apply the following conditions:

1. If the deposit amount is zero or negative, raise a `ValueError` with an appropriate message.
2. Otherwise, return the updated balance.

Take balance and deposit amount as input.

Handle invalid input and raised exceptions properly.

### Q20. Student Result Management

Write a program that accepts a student's name and marks.

Requirements:

1. Accept marks from the user.
2. If marks are not numeric, handle `ValueError`.
3. If marks are less than 0 or greater than 100, raise a `ValueError` with a custom message.
4. If marks are valid, display the student's name and marks using the `else` block.
5. Use `finally` to display `"Result processing completed"`.

---

**End of Assignment**

*Topics covered in sequence: Error Types → Common Exceptions → try-except → Multiple Exceptions → Exception Messages → else → finally → raise → Custom Exception Messages → Practical Programs.*
