# Python File Handling -- Complete Beginner Notes

## 1. Introduction to File Handling

Variables, lists, and dictionaries store data while a program is
running. If the program ends, their values are not automatically saved
for the next execution.

Files allow us to store information on a storage device and use it
later.

**File handling** means creating, opening, reading, writing, updating,
and managing files using Python.

Examples: - Saving student marks and attendance. - Storing employee
records. - Saving application settings. - Maintaining bills, reports,
and diary entries.

  -----------------------------------------------------------------------
  Variables                           Files
  ----------------------------------- -----------------------------------
  Hold data while the program runs.   Store data for later use.

  Data is not automatically saved     Data remains available after the
  after the program ends.             program ends.

  Useful for temporary calculations.  Useful for permanent storage.
  -----------------------------------------------------------------------

## 2. Files, Extensions, and Paths

A file is a named location used to store information.

Common extensions: - `.txt` -- plain text - `.csv` -- tabular data
separated by delimiters - `.json` -- structured data - `.py` -- Python
source code

### 2.1 What is a file path?

A file path tells Python where a file is located.

**Relative path:** A path interpreted from the current working
directory.

``` python
file = open("student.txt", "r")
file = open("records/student.txt", "r")
```

The `records` folder must already exist for the second example.

**Absolute path:** The complete location of a file.

``` python
file = open("C:/Python/records/student.txt", "r")
```

On Windows, a raw string can also be used:

``` python
file = open(r"C:\Python\records\student.txt", "r")
```

### 2.2 Current working directory

The current working directory is the starting location Python uses to
resolve relative paths.

``` python
import os

print(os.getcwd())
```

`os.getcwd()` returns the current working directory. It may not always
be the same as the folder containing your Python file.

### 2.3 Creating a folder

Python does not automatically create missing parent folders when opening
a file.

``` python
import os

os.mkdir("records")
```

After creating the folder:

``` python
file = open("records/student.txt", "w")
file.write("Rahul")
file.close()
```

## 3. Opening and Closing Files

Before reading or writing, open the file.

### 3.1 `open()`

**Syntax:**

``` python
file = open("filename", "mode")
```

-   `filename`: file name or path.
-   `mode`: operation to perform.
-   `file`: variable referring to the opened file object.

Example:

``` python
file = open("student.txt", "w")
file.write("Hello Python")
file.close()
```

Steps: 1. `open()` opens or creates the file. 2. `"w"` selects write
mode. 3. `write()` stores text. 4. `close()` closes the file.

### 3.2 Closing a file

``` python
file = open("student.txt", "r")

data = file.read()
print(data)

file.close()
```

Closing a file releases resources and ensures pending file operations
are completed.

You can check the `closed` property:

``` python
file = open("student.txt", "r")
print(file.closed)

file.close()
print(file.closed)
```

Output:

``` text
False
True
```

## 4. File Modes

A mode tells Python what operation you want to perform.

### 4.1 Read mode -- `r`

Reads an existing file.

``` python
file = open("student.txt", "r")
print(file.read())
file.close()
```

-   The file must exist.
-   It does not overwrite the content.
-   If the file is missing, Python raises `FileNotFoundError`.

### 4.2 Write mode -- `w`

Writes new content into a file.

``` python
file = open("student.txt", "w")
file.write("Welcome to Python")
file.close()
```

-   Creates the file if it does not exist.
-   Removes the previous content if the file already exists.
-   Writes new content from the beginning.

**Warning:** Opening an existing file in `w` mode can replace its
previous content.

### 4.3 Append mode -- `a`

Adds new content at the end of a file.

``` python
file = open("student.txt", "a")
file.write("\nRahul")
file.close()
```

-   Creates the file if it does not exist.
-   Preserves existing content.
-   Adds new content at the end.

### 4.4 Exclusive creation mode -- `x`

Creates a new file only if that file does not already exist.

``` python
file = open("new_student.txt", "x")
file.write("New student record")
file.close()
```

If the file already exists, Python raises `FileExistsError`.

### 4.5 File mode comparison

  Mode   Purpose           If file exists         If file is missing
  ------ ----------------- ---------------------- --------------------
  `r`    Read              Reads it               Error
  `w`    Write             Replaces old content   Creates it
  `a`    Append            Adds at the end        Creates it
  `x`    Create new file   Error                  Creates it

Other modes:

  Mode   Meaning
  ------ ------------------------------------------------
  `r+`   Read and write; file must exist.
  `w+`   Read and write; creates or truncates the file.
  `a+`   Read and append; creates the file if needed.

Beginners should first become comfortable with `r`, `w`, `a`, and `x`.

## 5. Writing to Text Files

A text file stores readable text. Python provides `write()` and
`writelines()`.

### 5.1 `write()`

`write()` writes a string into a file.

``` python
file = open("student.txt", "w")
file.write("Rahul")
file.close()
```

File content:

``` text
Rahul
```

### 5.2 Writing multiple lines

`write()` does not automatically move to a new line. Use `\n`.

``` python
file = open("student.txt", "w")

file.write("Rahul\n")
file.write("Amit\n")
file.write("Priya")

file.close()
```

File content:

``` text
Rahul
Amit
Priya
```

### 5.3 Writing user input

``` python
name = input("Enter student name: ")
age = input("Enter student age: ")
city = input("Enter student city: ")

file = open("student.txt", "w")

file.write(f"Name: {name}\n")
file.write(f"Age: {age}\n")
file.write(f"City: {city}\n")

file.close()

print("Student information saved!")
```

### 5.4 `writelines()`

`writelines()` writes multiple strings from an iterable, such as a list.

``` python
file = open("subjects.txt", "w")

subjects = ["Python\n", "Java\n", "C++\n"]

file.writelines(subjects)

file.close()
```

**Important:** `writelines()` does not add newline characters
automatically. Include `\n` in the strings when needed.

## 6. Reading Text Files

The three common reading methods are: 1. `read()` 2. `readline()` 3.
`readlines()`

Use this example file, `diary.txt`:

``` text
Today I learned Python.
I practiced loops.
I completed my assignment.
I enjoyed the class.
```

### 6.1 `read()`

`read()` reads the remaining file content and returns it as a string.

``` python
file = open("diary.txt", "r")

data = file.read()
print(data)

file.close()
```

You can specify the number of characters to read:

``` python
file = open("diary.txt", "r")

data = file.read(5)
print(data)

file.close()
```

Output:

``` text
Today
```

`read(5)` reads up to five characters. If fewer characters remain, it
returns the remaining characters.

### 6.2 Understanding the file pointer

A file pointer is the current position from which the next read
operation takes place.

``` python
file = open("diary.txt", "r")

print(file.read(5))
print(file.read(5))

file.close()
```

The first call reads five characters. The pointer moves forward, so the
second call reads the next five characters.

### 6.3 `seek()`

`seek()` moves the file pointer to a specified position.

``` python
file = open("diary.txt", "r")

print(file.read(5))

file.seek(0)

print(file.read(5))

file.close()
```

Output:

``` text
Today
Today
```

`seek(0)` moves the pointer back to the beginning of the file.

### 6.4 `readline()`

`readline()` reads one line at a time and returns it as a string.

``` python
file = open("diary.txt", "r")

line1 = file.readline()
line2 = file.readline()

print(line1)
print(line2)

file.close()
```

Important points: - Each call reads the next line. - The file pointer
moves forward. - The returned line normally includes its ending `\n` if
one exists. - At the end of the file, `readline()` returns an empty
string (`""`).

Use `repr()` to make newline characters visible:

``` python
file = open("diary.txt", "r")

print(repr(file.readline()))
print(repr(file.readline()))

file.close()
```

### 6.5 `readlines()`

`readlines()` reads all remaining lines and returns them as a list of
strings.

``` python
file = open("diary.txt", "r")

data = file.readlines()
print(data)

file.close()
```

Example output:

``` python
[
    'Today I learned Python.\n',
    'I practiced loops.\n',
    'I completed my assignment.\n',
    'I enjoyed the class.\n'
]
```

Important points: - It returns a list. - Each line is a separate list
element. - Newline characters are generally included. - It reads from
the current file-pointer position.

### 6.6 Reading methods comparison

  Method          Return type       Purpose
  --------------- ----------------- -----------------------
  `read()`        String            All remaining content
  `read(n)`       String            Up to `n` characters
  `readline()`    String            One line
  `readlines()`   List of strings   All remaining lines

These methods read from the current pointer position. If the file has
already been read, the next operation may return less data or an empty
result.

## 7. Processing File Contents

After reading a file, we can process its content using strings, lists,
loops, dictionaries, and built-in functions.

Use `story.txt`:

``` text
Python is easy to learn.
Python is useful for programming.
I enjoy learning Python.
```

### 7.1 Counting characters

`read()` returns a string, so use `len()` to count characters.

``` python
file = open("story.txt", "r")

data = file.read()
print("Total characters:", len(data))

file.close()
```

This includes spaces and newline characters.

To exclude newline characters:

``` python
file = open("story.txt", "r")

data = file.read()
data = data.replace("\n", "")

print("Characters without newlines:", len(data))

file.close()
```

Spaces are still included in this second count.

### 7.2 Counting words

Use `split()` to separate the text into words.

``` python
file = open("story.txt", "r")

data = file.read()
words = data.split()

print("Total words:", len(words))

file.close()
```

By default, `split()` separates text using whitespace, including spaces,
tabs, and newline characters.

### 7.3 Counting lines

Use `readlines()` and `len()`:

``` python
file = open("story.txt", "r")

lines = file.readlines()
print("Total lines:", len(lines))

file.close()
```

### 7.4 Searching for text

Use the membership operator `in` to check whether text exists.

``` python
file = open("story.txt", "r")

data = file.read()
word = input("Enter a word to search: ")

if word in data:
    print("Word found!")
else:
    print("Word not found!")

file.close()
```

This search is case-sensitive. `Python` and `python` are different
strings.

For a case-insensitive search:

``` python
file = open("story.txt", "r")

data = file.read().lower()
word = input("Enter a word to search: ").lower()

if word in data:
    print("Word found!")
else:
    print("Word not found!")

file.close()
```

**Note:** This checks for a substring, not necessarily a complete word.
For example, searching for `art` can match `article`.

### 7.5 Frequently occurring words

A dictionary can store the number of times each word appears.

``` python
file = open("story.txt", "r")

data = file.read().lower()
words = data.split()

frequency = {}

for word in words:
    frequency[word] = frequency.get(word, 0) + 1

print(frequency)

file.close()
```

How it works: 1. Read the file. 2. Convert the content to lowercase. 3.
Use `split()` to create a list of words. 4. Create an empty dictionary.
5. Loop through each word. 6. Use `get()` to get the current count,
starting at zero for a new word. 7. Increase the count by one.

**Note:** This simple example does not remove punctuation. For example,
`python` and `python.` may be counted separately. Punctuation cleaning
can be taught later.

### 7.6 Generating a summary

``` python
file = open("story.txt", "r")

data = file.read()

total_characters = len(data)
total_words = len(data.split())
total_lines = len(data.splitlines())

summary = (
    "FILE SUMMARY\n"
    f"Total Characters: {total_characters}\n"
    f"Total Words: {total_words}\n"
    f"Total Lines: {total_lines}\n"
)

print(summary)

file.close()
```

Save the summary in another file:

``` python
file = open("summary.txt", "w")
file.write(summary)
file.close()
```

Here: - `len(data)` counts characters. - `len(data.split())` counts
words. - `len(data.splitlines())` counts lines.

## 8. The `with open()` Statement

So far, files have been opened and closed manually:

``` python
file = open("student.txt", "r")

data = file.read()
print(data)

file.close()
```

Python provides the `with` statement to manage files more safely.

### 8.1 Syntax

``` python
with open("filename", "mode") as file:
    # File operations
```

Example:

``` python
with open("student.txt", "r") as file:
    data = file.read()
    print(data)
```

Python automatically closes the file when the `with` block finishes,
even if an exception occurs inside the block.

### 8.2 Writing with `with open()`

``` python
with open("student.txt", "w") as file:
    file.write("Welcome to Python")
```

### 8.3 Appending with `with open()`

``` python
with open("student.txt", "a") as file:
    file.write("\nKeep Learning")
```

### 8.4 Why use it?

-   Automatically closes the file.
-   Makes code shorter and cleaner.
-   Manages file resources safely.
-   Reduces the chance of forgetting `close()`.

**Recommendation:** Prefer `with open()` for normal file operations.

## 9. Appending Data

Appending means adding new information without removing existing
content. Use `a` mode.

``` python
with open("diary.txt", "a") as file:
    file.write("\nToday I learned file handling.")
```

Example: adding three diary entries:

``` python
for i in range(3):
    entry = input("Enter your diary entry: ")

    with open("diary.txt", "a") as file:
        file.write(entry + "\n")
```

### Difference between `w` and `a`

``` python
with open("student.txt", "w") as file:
    file.write("Rahul")
```

This replaces previous content.

``` python
with open("student.txt", "a") as file:
    file.write("\nAmit")
```

This preserves previous content and adds a new entry.

## 10. Creating Output Files

A program can read data from one file, process it, and save the result
in another file.

Suppose `students.txt` contains:

``` text
Rahul 85
Amit 72
Priya 91
```

Create `result.txt`:

``` python
with open("students.txt", "r") as file:
    lines = file.readlines()

with open("result.txt", "w") as output:
    for line in lines:
        name, marks = line.split()
        output.write(f"{name} scored {marks}\n")
```

The output file contains:

``` text
Rahul scored 85
Amit scored 72
Priya scored 91
```

Concepts used: reading, `readlines()`, loops, `split()`, unpacking, and
writing.

## 11. Common File Errors

### 11.1 `FileNotFoundError`

Occurs when a file opened in read mode does not exist at the specified
path.

``` python
file = open("unknown.txt", "r")
```

### 11.2 `FileExistsError`

Occurs when `x` mode is used but a file with the same name already
exists.

``` python
file = open("student.txt", "x")
```

### 11.3 Missing parent folder

This can happen if the folder in the path does not exist.

``` python
file = open("records/student.txt", "w")
```

Create the `records` folder first.

### 11.4 `ValueError` on a closed file

Occurs when trying to read or write after closing a file.

``` python
file = open("student.txt", "r")
file.close()

print(file.read())
```

### 11.5 Basic error handling

``` python
try:
    with open("student.txt", "r") as file:
        data = file.read()
        print(data)

except FileNotFoundError:
    print("The file does not exist.")
```

This displays a helpful message instead of allowing an unhandled
missing-file error to stop the program.

## 12. Character Encoding

Text files use an encoding to represent characters. `utf-8` is a good
default for beginner programs and supports text from many languages.

Writing:

``` python
with open("student.txt", "w", encoding="utf-8") as file:
    file.write("Hello Python")
```

Reading:

``` python
with open("student.txt", "r", encoding="utf-8") as file:
    data = file.read()
    print(data)
```

Using an explicit encoding helps keep text handling consistent.

------------------------------------------------------------------------

# Part 2 -- CSV File Handling

## 13. Introduction to CSV

CSV stands for **Comma-Separated Values**.

A CSV file stores tabular data in rows and columns. Commas commonly
separate the values.

Example: `students.csv`

``` csv
name,age,marks
Rahul,18,85
Amit,19,72
Priya,18,91
```

  name      age   marks
  ------- ----- -------
  Rahul      18      85
  Amit       19      72
  Priya      18      91

Important terms: - Row: one record. - Column: one field of
information. - Header: the row containing column names. - Delimiter: the
character separating values; a comma is common.

CSV files can be opened in spreadsheet applications such as Microsoft
Excel.

**Important:** CSV is a text format. Values read from a CSV file are
generally returned as strings, so convert them before numerical
calculations.

## 14. Reading CSV Files

Python provides a built-in module named `csv`. It does not need a
separate installation.

``` python
import csv
```

### 14.1 `csv.reader()`

``` python
import csv

with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.reader(file)

    for row in reader:
        print(row)
```

Output:

``` python
['name', 'age', 'marks']
['Rahul', '18', '85']
['Amit', '19', '72']
['Priya', '18', '91']
```

-   `csv.reader()` reads records.
-   Each row is returned as a list of strings.
-   The header is also read as the first row.

### 14.2 Skipping the header

Use `next()` when you want to skip the first row.

``` python
import csv

with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.reader(file)

    header = next(reader)
    print("Header:", header)

    for row in reader:
        print(row)
```

### 14.3 `csv.DictReader()`

`DictReader()` uses the header values as dictionary keys.

``` python
import csv

with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)

    for row in reader:
        print(row)
        print(row["name"])
        print(row["marks"])
```

A row looks like:

``` python
{'name': 'Rahul', 'age': '18', 'marks': '85'}
```

Values such as age and marks are strings. Convert them when calculations
are required:

``` python
marks = int(row["marks"])
```

### 14.4 `reader()` vs `DictReader()`

  -----------------------------------------------------------------------
  `csv.reader()`                      `csv.DictReader()`
  ----------------------------------- -----------------------------------
  Each row is a list.                 Each row is a dictionary.

  Access values using indexes, such   Access values using keys, such as
  as `row[0]`.                        `row["name"]`.
  -----------------------------------------------------------------------

## 15. Writing CSV Files

Python provides `csv.writer()` and `csv.DictWriter()`.

### 15.1 `csv.writer()`

``` python
import csv

students = [
    ["Rahul", 18, 85],
    ["Amit", 19, 72],
    ["Priya", 18, 91]
]

with open("output.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)

    writer.writerow(["name", "age", "marks"])
    writer.writerows(students)
```

Generated file:

``` csv
name,age,marks
Rahul,18,85
Amit,19,72
Priya,18,91
```

-   `writerow()` writes one row.
-   `writerows()` writes multiple rows.

**Why `newline=""`?** It is the recommended setting for CSV files. It
lets the CSV module handle newline characters and helps avoid unwanted
blank lines on some platforms.

### 15.2 `csv.DictWriter()`

``` python
import csv

students = [
    {"name": "Rahul", "marks": 85},
    {"name": "Amit", "marks": 72},
    {"name": "Priya", "marks": 91}
]

with open("output.csv", "w", newline="", encoding="utf-8") as file:
    fields = ["name", "marks"]

    writer = csv.DictWriter(file, fieldnames=fields)

    writer.writeheader()
    writer.writerows(students)
```

-   `writeheader()` writes the column names.
-   `writerow()` writes one dictionary record.
-   `writerows()` writes multiple dictionary records.
-   `fieldnames` defines the column names and their order.

### 15.3 `writer()` vs `DictWriter()`

  -----------------------------------------------------------------------
  `csv.writer()`                      `csv.DictWriter()`
  ----------------------------------- -----------------------------------
  Works with rows represented as      Works with rows represented as
  lists or sequences.                 dictionaries.

  Values follow the order supplied in Column order is defined by
  each row.                           `fieldnames`.

  Provides `writerow()` and           Also provides `writeheader()`.
  `writerows()`.                      
  -----------------------------------------------------------------------

## 16. Basic CSV Data Processing

Use this `students.csv` file:

``` csv
name,age,marks
Rahul,18,85
Amit,19,72
Priya,18,91
Neha,19,65
```

### 16.1 Display students scoring more than 80

``` python
import csv

with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)

    for row in reader:
        marks = int(row["marks"])

        if marks > 80:
            print(row["name"])
```

### 16.2 Find the highest marks

``` python
import csv

highest_marks = -1
topper = ""

with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)

    for row in reader:
        marks = int(row["marks"])

        if marks > highest_marks:
            highest_marks = marks
            topper = row["name"]

print("Topper:", topper)
print("Highest Marks:", highest_marks)
```

### 16.3 Calculate average marks

``` python
import csv

total_marks = 0
total_students = 0

with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)

    for row in reader:
        total_marks += int(row["marks"])
        total_students += 1

if total_students > 0:
    average = total_marks / total_students
    print("Average Marks:", average)
else:
    print("No student records found.")
```

------------------------------------------------------------------------

# Part 3 -- JSON File Handling

## 17. Introduction to JSON

JSON stands for **JavaScript Object Notation**.

It is a text-based format used to store and exchange structured data.

Common uses: - Web APIs. - Application settings. - User records. -
Configuration files. - Data exchange between applications.

Python provides a built-in `json` module.

``` python
import json
```

### 17.1 JSON object

A JSON object stores key-value pairs.

``` json
{
    "name": "Rahul",
    "age": 18,
    "marks": 85
}
```

It looks similar to a Python dictionary.

### 17.2 JSON array

A JSON array stores an ordered collection of values.

``` json
[
    "Python",
    "Java",
    "C++"
]
```

It looks similar to a Python list.

### 17.3 JSON data types

  JSON type   Example
  ----------- -----------------------
  String      `"Rahul"`
  Number      `18`, `85.5`
  Boolean     `true`, `false`
  Null        `null`
  Object      `{ "name": "Rahul" }`
  Array       `[10, 20, 30]`

Python and JSON use some different names:

  Python       JSON
  ------------ ---------
  Dictionary   Object
  List         Array
  `True`       `true`
  `False`      `false`
  `None`       `null`

JSON strings must use double quotes. JSON is similar to a Python
dictionary in appearance, but the two formats are not identical.

## 18. Converting Python Data to JSON

The `json` module provides methods to convert Python objects into JSON
format.

### 18.1 `json.dumps()`

`dumps()` converts a Python object into a JSON-formatted string.

``` python
import json

student = {
    "name": "Rahul",
    "age": 18,
    "marks": 85
}

json_data = json.dumps(student, indent=4)

print(json_data)
print(type(json_data))
```

The result is a string containing JSON-formatted data.

### 18.2 `json.dump()`

`dump()` writes Python data directly into a JSON file.

``` python
import json

student = {
    "name": "Rahul",
    "age": 18,
    "marks": 85
}

with open("student.json", "w", encoding="utf-8") as file:
    json.dump(student, file, indent=4)
```

The file contains:

``` json
{
    "name": "Rahul",
    "age": 18,
    "marks": 85
}
```

`indent=4` makes the JSON easier to read.

## 19. Reading JSON Data

Python provides `json.load()` and `json.loads()`.

### 19.1 `json.load()`

`load()` reads JSON data from a file and converts it into a Python
object.

Suppose `student.json` contains:

``` json
{
    "name": "Rahul",
    "age": 18,
    "marks": 85
}
```

Code:

``` python
import json

with open("student.json", "r", encoding="utf-8") as file:
    student = json.load(file)

print(student)
print(type(student))

print(student["name"])
print(student["marks"])
```

The JSON object becomes a Python dictionary.

### 19.2 `json.loads()`

`loads()` converts a JSON-formatted string into a Python object.

``` python
import json

json_data = '{"name": "Rahul", "age": 18, "marks": 85}'

student = json.loads(json_data)

print(student)
print(student["name"])
```

### 19.3 `load()` vs `loads()`

  -----------------------------------------------------------------------
  `json.load()`                       `json.loads()`
  ----------------------------------- -----------------------------------
  Reads JSON data from a file-like    Reads JSON data from a string.
  object.                             

  Example: `json.load(file)`          Example: `json.loads(json_data)`
  -----------------------------------------------------------------------

## 20. Working with JSON Lists and Dictionaries

Applications often store multiple records. JSON can represent a list of
dictionaries.

### 20.1 List of dictionaries

``` python
students = [
    {"name": "Rahul", "marks": 85},
    {"name": "Amit", "marks": 72},
    {"name": "Priya", "marks": 91}
]
```

The corresponding JSON is:

``` json
[
    {
        "name": "Rahul",
        "marks": 85
    },
    {
        "name": "Amit",
        "marks": 72
    },
    {
        "name": "Priya",
        "marks": 91
    }
]
```

### 20.2 Writing a list of dictionaries

``` python
import json

students = [
    {"name": "Rahul", "marks": 85},
    {"name": "Amit", "marks": 72},
    {"name": "Priya", "marks": 91}
]

with open("students.json", "w", encoding="utf-8") as file:
    json.dump(students, file, indent=4)
```

### 20.3 Reading a list of dictionaries

``` python
import json

with open("students.json", "r", encoding="utf-8") as file:
    students = json.load(file)

for student in students:
    print(student["name"], student["marks"])
```

### 20.4 Searching for a student

``` python
import json

with open("students.json", "r", encoding="utf-8") as file:
    students = json.load(file)

search_name = input("Enter student name: ").lower()

found = False

for student in students:
    if student["name"].lower() == search_name:
        print("Student Found")
        print("Name:", student["name"])
        print("Marks:", student["marks"])
        found = True
        break

if not found:
    print("Student not found")
```

### 20.5 Adding a student to existing JSON data

Do not simply append another JSON object to the end of a JSON file. That
can make the file invalid.

Instead: 1. Read the existing JSON data. 2. Add a dictionary to the
Python list. 3. Write the complete updated list back to the file.

``` python
import json

with open("students.json", "r", encoding="utf-8") as file:
    students = json.load(file)

new_student = {
    "name": "Neha",
    "marks": 88
}

students.append(new_student)

with open("students.json", "w", encoding="utf-8") as file:
    json.dump(students, file, indent=4)
```

This example assumes `students.json` already exists and contains a valid
JSON list.

------------------------------------------------------------------------

## 21. Text vs CSV vs JSON

  -----------------------------------------------------------------------
  Feature           TXT               CSV               JSON
  ----------------- ----------------- ----------------- -----------------
  Main purpose      General text      Tabular data      Structured data

  Structure         Plain text        Rows and columns  Objects and
                                                        arrays

  Python support    File functions    `csv` module      `json` module

  Common result     String or list of Lists or          Dictionaries,
  when reading      lines             dictionaries      lists, strings,
                                                        numbers, etc.

  Common use        Notes and reports Marks and         API data and
                                      employee tables   application
                                                        settings
  -----------------------------------------------------------------------

When should you use each format?

-   **TXT:** Simple text, notes, or reports.
-   **CSV:** Data arranged in rows and columns.
-   **JSON:** Structured data containing dictionaries, lists, or nested
    information.

------------------------------------------------------------------------

# Part 4 -- Mini Project

## 22. Student Record Management System

Combine text files, CSV, and JSON in one beginner project.

### Requirements

Each student record should contain: - Name - Age - Marks

The program should support these operations:

1.  Add a new student.
2.  Save student records in a JSON file.
3.  Read and display all student records.
4.  Search for a student by name.
5.  Find the student with the highest marks.
6.  Calculate average marks.
7.  Export student records to a CSV file.
8.  Generate a text report containing the total number of students,
    highest marks, and average marks.

### Suggested folder structure

``` text
Student_Record_System/
│
├── main.py
├── students.json
├── students.csv
└── report.txt
```

### Suggested starting data

``` python
students = [
    {"name": "Rahul", "age": 18, "marks": 85},
    {"name": "Amit", "age": 19, "marks": 72},
    {"name": "Priya", "age": 18, "marks": 91}
]
```

Concepts practiced: - File paths and modes. - Reading and writing text
files. - `with open()`. - CSV reading and writing. - JSON reading and
writing. - Lists and dictionaries. - Loops and conditions. - Searching
and calculations.

------------------------------------------------------------------------

# Part 5 -- Quick Revision

## 23. Important Functions and Methods

### Text file handling

  Function / Method   Purpose
  ------------------- ----------------------------------------
  `open()`            Opens a file.
  `close()`           Closes a file.
  `read()`            Reads file content.
  `readline()`        Reads one line.
  `readlines()`       Reads remaining lines into a list.
  `write()`           Writes a string.
  `writelines()`      Writes multiple strings.
  `seek()`            Moves the file pointer.
  `file.closed`       Checks whether a file is closed.
  `os.getcwd()`       Returns the current working directory.

### CSV

  Function / Method    Purpose
  -------------------- -----------------------------------
  `csv.reader()`       Reads CSV rows as lists.
  `csv.DictReader()`   Reads CSV rows as dictionaries.
  `csv.writer()`       Writes CSV rows.
  `csv.DictWriter()`   Writes dictionary records to CSV.
  `writerow()`         Writes one row.
  `writerows()`        Writes multiple rows.
  `writeheader()`      Writes column headers.

### JSON

  Function         Purpose
  ---------------- ------------------------------------------
  `json.load()`    Reads JSON data from a file.
  `json.loads()`   Converts a JSON string into Python data.
  `json.dump()`    Writes Python data into a JSON file.
  `json.dumps()`   Converts Python data into a JSON string.

## 24. Common Beginner Mistakes

1.  Forgetting to close a file: use `close()` or preferably
    `with open()`.
2.  Using `r` mode when the file does not exist: read mode requires an
    existing file.
3.  Accidentally using `w` mode: it removes the previous content of an
    existing file.
4.  Expecting `write()` to add a new line: use `\n`.
5.  Expecting `writelines()` to add new lines: it does not add them
    automatically.
6.  Reading a file twice without moving the pointer: the second read may
    return an empty string because the pointer is at the end.
7.  Treating `readlines()` as a string: it returns a list of strings.
8.  Forgetting that CSV values are strings: convert them using `int()`
    or `float()` before calculations.
9.  Using single quotes in JSON strings: JSON strings require double
    quotes.
10. Appending arbitrary JSON text: read, update, and rewrite the
    complete structure instead.
11. Using a path whose parent folder does not exist: create the required
    folder first.
12. Ignoring case during text searches: use `.lower()` on both the
    content and search term for case-insensitive searching.

## 25. Recommended Learning Sequence

Follow this order while studying and practicing:

1.  Why files are required.
2.  File paths and current working directory.
3.  Opening and closing files.
4.  File modes: `r`, `w`, `a`, and `x`.
5.  Writing with `write()` and `writelines()`.
6.  Reading with `read()`, `readline()`, and `readlines()`.
7.  File pointer and `seek()`.
8.  Processing text: lines, words, characters, and searching.
9.  Word frequency and summary generation.
10. Using `with open()`.
11. Appending data and creating output files.
12. Basic file errors and encoding.
13. CSV structure and reading.
14. CSV writing and data processing.
15. JSON structure and Python-to-JSON conversion.
16. Reading and writing JSON files.
17. Working with JSON lists and dictionaries.
18. Student Record Management System.

**Final learning goal:** Students should be able to store information in
files, read it later, process it using Python, and work with structured
data using CSV and JSON.
