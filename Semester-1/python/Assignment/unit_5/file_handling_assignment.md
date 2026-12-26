# Assignment -- Day 1: Python File Handling

**Topics:** Introduction to Files, File Paths, Opening and Closing
Files, File Modes, Reading Files, and Basic File Processing

**Instructions:** - Solve the questions in the given order. - Write and
run the programs yourself. - Use `open()` and `close()` for file
operations. - Create the required text files before reading them. - Do
not use `with open()` in this assignment; it will be covered in the next
class. - Use clear variable names and meaningful output messages.

------------------------------------------------------------------------

## Section A -- Understanding File Handling

### Q1. Why Do We Need Files?

Answer the following questions:

1.  What happens to data stored in a variable when a Python program
    finishes?
2.  Why do we use files in Python?
3.  Give three real-life examples where information needs to be stored
    in files.
4.  What is the difference between storing information in a variable and
    storing it in a text file?

### Q2. File Paths

Answer the following:

1.  What is a file path?

2.  What is the difference between a relative path and an absolute path?

3.  What does the following path represent?

    `records/student.txt`

4.  Why might the following code produce a `FileNotFoundError`?

    ``` python
    file = open("records/student.txt", "r")
    ```

    Assume that the `records` folder or the file does not exist.

5.  What is the purpose of `os.getcwd()`?

------------------------------------------------------------------------

## Section B -- Creating and Writing Files

### Q3. Create a Personal Profile

Write a program that asks the user to enter:

-   Name
-   Age
-   City
-   Favourite programming language

Save the information in a file named `my_profile.txt`.

**Expected file content (example):**

``` text
Name: Rahul
Age: 18
City: Ahmedabad
Favourite Language: Python
```

### Q4. Create a Student Record

Write a program that asks the user to enter a student's name, roll
number, and marks. Save the details in `student.txt`, with each detail
on a separate line.

### Q5. Save Multiple Subjects

Write a program that stores the names of five subjects in a file named
`subjects.txt`. Each subject must appear on a separate line.

### Q6. Understand the Write Mode

A file named `notes.txt` already contains:

``` text
Python
Java
C++
```

Write a program that opens the file in write mode and stores the
following content:

``` text
HTML
CSS
JavaScript
```

After running the program, open the file manually and observe what
happened to the previous content.

**Question:** Why did the previous content disappear?

------------------------------------------------------------------------

## Section C -- File Modes

### Q7. Choose the Correct File Mode

Write the correct file mode (`r`, `w`, `a`, or `x`) for each situation.

1.  Read the content of an existing file without changing it.
2.  Create a new file and write data into it.
3.  Add a new student's name at the end of an existing file.
4.  Create a file only if a file with that name does not already exist.
5.  Replace all existing content with new content.
6.  Read an existing student record.

### Q8. Student Registration

Create a program that performs these operations:

1.  Open `students.txt` in write mode and store the first student's
    name.
2.  Open the same file in append mode and add two more student names.
3.  Open the file in read mode.
4.  Display all student names.

**Expected file content (example):**

``` text
Rahul
Amit
Priya
```

### Q9. Experiment with Exclusive Creation Mode

Write a program that:

1.  Creates a file named `new_record.txt` using `x` mode.
2.  Writes a message into the file.
3.  Closes the file.
4.  Runs the same file-creation statement again.

Observe the error produced during the second attempt.

**Question:** Why does Python prevent the second creation?

------------------------------------------------------------------------

## Section D -- Reading Files

For Questions 10--14, create a file named `diary.txt` with the following
content:

``` text
Today I learned Python.
I practiced loops.
I completed my assignment.
I enjoyed the class.
```

### Q10. Read the Complete File

Write a program that reads the complete content of `diary.txt` using
`read()` and displays it.

### Q11. Read a Limited Number of Characters

Write a program that:

1.  Reads the first 5 characters using `read(5)`.
2.  Reads the next 10 characters.
3.  Displays both results separately.

**Question:** Why does the second read operation not start from the
beginning?

### Q12. Read Individual Lines

Write a program that uses `readline()` to:

1.  Read and display the first line.
2.  Read and display the second line.
3.  Read and display the third line.
4.  Read and display the fourth line.

### Q13. Read All Lines

Write a program that uses `readlines()` to read all lines from
`diary.txt`.

Display the returned data and identify its data type using `type()`.

### Q14. Compare Reading Methods

Write a program that demonstrates `read()`, `readline()`, and
`readlines()` using the same text file.

After running the program, explain:

1.  What does each method return?
2.  Which method returns a list?
3.  Which method reads one line at a time?
4.  Which method reads the complete content as a string?

------------------------------------------------------------------------

## Section E -- File Pointer

### Q15. Understand File Pointer Movement

Create a file named `message.txt` containing:

``` text
Hello Python Programming
```

Write a program that:

1.  Reads the first 5 characters.
2.  Reads the next 5 characters.
3.  Uses `seek(0)` to move the file pointer to the beginning.
4.  Reads the first 5 characters again.

Observe the output and explain how `seek(0)` changes the reading
position.

------------------------------------------------------------------------

## Section F -- Processing File Contents

Use the following content in a file named `story.txt`:

``` text
Python is easy to learn.
Python is useful for programming.
I enjoy learning Python.
```

### Q16. Count Total Characters

Read the file and display the total number of characters using `len()`.

Include spaces and newline characters in your count.

### Q17. Count Total Words

Read the file, separate the words using `split()`, and display the total
number of words.

### Q18. Count Total Lines

Use `readlines()` to read the file and display the total number of
lines.

### Q19. Search for a Word

Write a program that:

1.  Reads the complete content of `story.txt`.
2.  Asks the user to enter a word.
3.  Checks whether the word exists in the file.
4.  Displays an appropriate message.

### Q20. Case-Insensitive Word Search

Modify Question 19 so that the search works regardless of uppercase or
lowercase letters.

**Example:** Searching for `python`, `Python`, or `PYTHON` should
produce the same result.

------------------------------------------------------------------------

## Section G -- Mixed Practice

### Q21. Movie Collection

Create a file named `movies.txt` and store five movie names, one per
line.

Write a program that:

1.  Reads all movie names using `readlines()`.
2.  Displays each movie on a separate line.
3.  Displays the total number of movies.
4.  Displays the third movie.

### Q22. Student Diary Reader

Create a file named `my_diary.txt` containing at least five lines.

Write a program that:

1.  Reads the complete diary.
2.  Displays the diary content.
3.  Counts the total words.
4.  Counts the total characters.
5.  Asks the user for a word to search.
6.  Displays whether the word is present or absent.

### Q23. Student Record Viewer

Create a file named `student_records.txt` containing the names of at
least five students, one name per line.

Write a program that:

1.  Reads all student names.
2.  Displays the first student.
3.  Displays the last student.
4.  Displays the total number of students.
5.  Searches for a student name entered by the user.

------------------------------------------------------------------------

## Section H -- Output-Based Questions

Predict the output of each program. Assume that the mentioned files
contain the given content.

### Q24. Reading the Same File Twice

`sample.txt` contains:

``` text
Python
Java
```

``` python
file = open("sample.txt", "r")

print(file.read())
print(file.read())

file.close()
```

What will be displayed by the first and second `print()` statements?
Explain why.

### Q25. Reading Limited Characters

`data.txt` contains:

``` text
Programming
```

``` python
file = open("data.txt", "r")

print(file.read(4))
print(file.read(3))

file.close()
```

Predict the output.

### Q26. Reading Lines

`names.txt` contains:

``` text
Rahul
Amit
Priya
```

``` python
file = open("names.txt", "r")

print(file.readline())
print(file.readline())

file.close()
```

Predict the output. Explain the role of the newline character.

### Q27. Write Mode or Append Mode?

Assume `info.txt` initially contains:

``` text
Hello
Python
```

``` python
file = open("info.txt", "a")
file.write("World")
file.close()

file = open("info.txt", "r")
print(file.read())
file.close()
```

Write the final file content.

### Q28. Readlines and List Length

`cities.txt` contains:

``` text
Ahmedabad
Surat
Vadodara
```

``` python
file = open("cities.txt", "r")

data = file.readlines()

print(type(data))
print(len(data))
print(data[1])

file.close()
```

Predict the output.

------------------------------------------------------------------------
