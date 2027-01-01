# JavaScript and Asynchronous Programming: Practice Questions

## Introduction, variables and data types

1. Explain the main features of JavaScript and why it is called a dynamically typed, interpreted language.
2. What is type coercion? Explain either implicit or explicit type coercion with an example.
3. Explain the roles of HTML, CSS and JavaScript in front-end development with a real-life example.
4. Write a program that declares one variable each of type number, string, boolean, undefined and null, and prints its value and type.
5. What is the difference between var and const? Give at least four points and show one difference with an example.
6. What is Node.js? Differentiate between running JavaScript in a browser and in Node.js.
7. Define primitive (value) and non-primitive data types with an example. Give at least four differences.
8. Explain the difference between undefined and null. What does typeof return for each?
9. What is hoisting? Explain how it behaves with var, let and const, with examples.
10. Predict the output and give a one-line reason.

    ```js
    console.log(x);
    var x = 10;
    console.log(x);
    ```
11. Declare a variable with `const` containing an array. Push a new value into it and print the array. Then try to reassign the whole array and observe the error. Expected output: the array updates successfully, but reassignment throws `TypeError`
12. Predict the output and give a one-line reason.

    ```js
    function demo() {
      console.log(typeof value);
      let value = 100;
    }
    demo();
    ```

## Operators, conditions and loops

1. Use a while loop to print all odd numbers from 20 to -10.
2. Differentiate between == and ===, and between != and !==, with examples.
3. Explain nested if and if...else conditional statements in JavaScript with an example.
4. Write a program using nested loops to print a right-angled triangle of stars with five rows.
5. Print the consonants from the string “JavaScript”. Use continue to skip the vowels.
6. What is the ternary operator? Rewrite an if...else example that checks voting eligibility using it.
7. Write a program to check whether a given number is divisible by 3, then print the odd numbers from 1 to that number.
8. Compare the for, while and do...while loops with one example of each.
9. Explain any two of the following with examples: typeof, relational operators, assignment operators.
10. Write a program to find the largest of three numbers using conditional statements.
11. Use a reverse for loop to print all prime numbers between 20 and 1.
12. Explain assignment operators and the increment and decrement operators, showing the difference between prefix and postfix.
13. Write a program using a do...while loop to print the multiplication table of a given number.
14. Explain break and continue with an example that shows the difference in output.
15. Write a program to check whether a given number is prime, then print the even numbers from 0 to that number.
16. Write a program that uses switch to print the day name for a number from 1 to 7.
17. Print the pattern below.

    ```
    A
    A B
    A B C
    A B C D
    A B C D E
    ```
18. Write a program to reverse the digits of a number using a while loop.
19. Write a program to print the numbers from an array. Use break if an odd number is found. Test your code with different inputs.
20. Write a program to print all even numbers from 10 to 30.
21. Write an if-else statement that checks `num = 0`. Print `"Zero"` if the number is 0, otherwise print `"Non-zero"`. Expected output: `Zero`
22. Write a for loop that prints numbers from 10 to 1 in reverse, but skips multiples of 3. Expected output (one per line): `10 8 7 5 4 2 1`
23. Write a while loop that prints the cubes of numbers from 1 to 4. Expected output (one per line): `1 8 27 64`
24. Write an if-else if-else ladder for temperature `temp = 32`: `"Hot"` if ≥ 35, `"Warm"` if ≥ 25, `"Cool"` otherwise. Expected output: `Warm`
25. Write a do...while loop that prints the numbers 5, 10, 15, 20, one per line.
26. Evaluate and print the result. Expected output: `true`

    ```js
    let x = 8, y = 3;
    console.log(x ** y > 500 && x % y === 2);
    ```
27. Using logical operators, check whether `n = 45` is divisible by both 5 and 9. Print `"Divisible"` or `"Not Divisible"`. Expected output: `Divisible`
28. Write a switch statement for `month = 11` that prints the corresponding month name. Expected output: `November`

## Functions and scope

1. What is variable shadowing? Explain with an example and its output.
2. What is a function and what are its advantages? Give an example of a function declaration and convert it into a function expression.
3. What is the scope chain? Explain it using nested functions.
4. Write a function calculateArea that takes the length and breadth of a rectangle as parameters and returns its area. Show the arguments used to call it.
5. Why are functions used? Explain how to define and call a function with a suitable example.
6. Define scope in JavaScript. Differentiate between function scope and block scope with an example.
7. Explain default parameters and write a function that greets a user, using a default name when none is given.
8. What is the difference between function declaration and function invocation? Explain with an example.
9. Write a function that takes a number and returns whether it is a prime number.

## Arrays and objects

1. What is JSON? Explain JSON.stringify() and JSON.parse() with an example.
2. What is an object? Explain the differences between arrays and objects.
3. Given `const productPrices = [450, 780, 320, 900, 550, 670];`, use splice() to remove the last three elements from a copy of the array, then use concat() to add `[1100, 1300]`. Expected output: `[450, 780, 320, 1100, 1300]`
4. Explain the different ways to loop through an array, including for...of, with examples.
5. Why are objects and arrays called reference types in JavaScript? Explain with an example.
6. Explain indexOf(), includes(), join() and concat() with an example of each.
7. How do you check whether a property is present in an object? Explain the methods that get all keys, all values and all key-value pairs, with an example of each.
8. Differentiate between copying an object by reference and making a shallow copy, with an example.
9. Explain arrays. How do you add elements to an array, update an element and loop over it?
10. Write a program to count how many times a given value appears in an array.
11. Explain two methods of accessing object properties with an example.
12. Write a program to find the square of the sum of the array `[1, 2, 3]` and the sum of the squares of its elements.
13. What is the this keyword? Create an object with a method that uses it.
14. Explain pop(), unshift(), join(), concat(), fill(), lastIndexOf(), splice(), includes(), reverse() and toString() with a simple example of each.
15. Explain the different ways to create an object, and differentiate between dot and bracket notation.
16. Given `const productPrices = [450, 780, 320, 900, 550, 670];`, use slice() to extract the elements from index 1 to 4 (not including 4) and find their sum. Expected output: `[780, 320, 900]` and sum = `2000`
17. How do you loop over an array and over an object? Give an example of each.
18. Given `const productPrices = [450, 780, 320, 900, 550, 670];`, use forEach() to calculate both the total and the minimum price. Expected output: `Total = 3670, Minimum = 320`
19. Given `const productPrices = [450, 780, 320, 900, 550, 670];`, use filter() to get all prices strictly less than 600, then reverse the resulting array. Expected output: `[550, 320, 450]`
20. Given `const cities = ["Surat", "Rajkot", "Vadodara", "Bhavnagar", "Jamnagar"];`, create a copy, sort it in reverse alphabetical order, then push `"Gandhinagar"`. Print using `-` as the separator. Expected output: `Vadodara-Surat-Rajkot-Jamnagar-Bhavnagar-Gandhinagar`
21. Given `const cities = ["Surat", "Rajkot", "Vadodara", "Bhavnagar", "Jamnagar"];`, create a copy. Use splice() to remove the first two cities and insert `"Ahmedabad"` and `"Mehsana"` at the beginning. Print using `,` as the separator. Expected output: `Ahmedabad,Mehsana,Vadodara,Bhavnagar,Jamnagar`
22. Given `const cities = ["Surat", "Rajkot", "Vadodara", "Bhavnagar", "Jamnagar"];`, use filter() to get cities whose name length is greater than 7, then print them using `|` as the separator. Expected output: `Vadodara | Bhavnagar | Jamnagar`
23. Given `const product = { name: "Keyboard", "product brand": "Logitech", prices: { base: 1299, sale: 999, bulk: 850 } };`, print the product name with dot notation and the brand with bracket notation. Expected output: `Keyboard, Logitech`
24. Given `const prices = { base: 1299, sale: 999, bulk: 850 };`, use a for...in loop to calculate the average of all three prices. Expected output: approximately `1049.33`
25. Given `const numbers = [12, 25, 8, 40, 15, 30];`, use shift(), pop(), unshift(5) and push(50) on a copy. Expected output: `[5, 25, 8, 40, 15, 50]`
26. Given `const prices = { base: 1299, sale: 999, bulk: 850 };`, use Object.keys() and print the keys joined by `-`. Expected output: `base - sale - bulk`
27. Given `const numbers = [12, 25, 8, 40, 15, 30];`, use includes() to check whether 15 exists in the array. Expected output: `true`
28. Given `const prices = { base: 1299, sale: 999, bulk: 850 };`, use Object.values() to find the lowest price. Expected output: `850`
29. Given `const numbers = [12, 25, 8, 40, 15, 30];`, use indexOf() to find the position of 40. Expected output: `3`
30. Given `const prices = { base: 1299, sale: 999, bulk: 850 };`, use Object.entries() to print only the entries where the value is less than 1000. Expected output (one per line): `sale : 999`, `bulk : 850`
31. Given `const staff = { id: 205, name: "Pooja", dept: "HR" };`, use Object.keys() to count the number of properties. Expected output: `3`
32. Given `const staff = { id: 205, name: "Pooja", dept: "HR" };`, use Object.entries() to print only the properties whose values are strings. Expected output (one per line): `name : Pooja`, `dept : HR`

## Error handling and debugging

1. Explain the name, message and stack properties of the Error object.
2. Explain the subtypes of runtime errors with an example of each.
3. Write a function that divides two numbers and throws a custom error when the divisor is zero. Handle the error.
4. Explain with an example where we can use finally along with a try...catch block.
5. Explain debugging using console methods, the debugger statement and browser DevTools.

## Arrow functions and ES6 features

1. Explain property shorthand, method shorthand and computed property names with examples.
2. Explain the following with examples.
   - Use of the rest operator (...) in array destructuring
   - Swapping variables using array destructuring
   - Default values in array destructuring
   - Skipping values in array destructuring
3. Differentiate between forEach(), map() and reduce() using arrow functions.
4. Write a program that uses map() to put the cubes of an array’s elements into a new array, and reduce() to find the sum of those cubes.
5. What are template literals? Use one to build a multiline student report with expressions inside it.
6. What is the difference between an arrow function and a function expression? Explain with an example.
7. Given `const cities = ["Rajkot", "Ahemdabad", "Bhavnagar", "Jamnagar", "Vadodara", "Surat"];`, use filter() to get the cities with length >= 6 into filteredArray. Then use forEach() to print each name in uppercase with “ City” appended.
8. Write a program to swap two variables using destructuring, and extract a value from a nested object.
9. Define the spread and rest operators and their use cases. Give two differences between them.
10. Write a program that uses reduce() to find the total price of items in a shopping cart.
11. Explain the following with examples.
    - Nested objects
    - Object destructuring in function parameters
    - Default values in object destructuring
    - Renaming variables in object destructuring
12. Write a function that uses the rest operator to accept any number of scores and returns only the scores greater than 80. Call it with `75, 88, 92, 60, 85`. Expected output: `[88, 92, 85]`
13. Given `const title = "Clean Code";` and `const author = "Robert";`, use enhanced object literals to create an object with property shorthand for title and author, and a method info() that returns `"<title> by <author>"`. Expected output: `Clean Code by Robert`
14. Given `const laptop = { brand: "Dell", price: 55000, model: "Inspiron" };`, write an arrow function that returns the price after a 20% discount. Expected output: `44000`
15. Given `const cities = ["Surat", "Rajkot", "Vadodara", "Bhavnagar", "Jamnagar"];`, use map() to convert every city name to uppercase and append `" City"`. Expected output: `["SURAT City", "RAJKOT City", "VADODARA City", "BHAVNAGAR City", "JAMNAGAR City"]`
16. Given `const laptop = { brand: "Dell", price: 55000, model: "Inspiron" };`, use a template literal to print `Dell Inspiron is priced at 55000`.
17. Given `const laptop = { brand: "Dell", price: 55000, model: "Inspiron" };`, use the spread operator to copy the object and add `color: "black"` and `ram: "16GB"`. Expected output: `{ brand: "Dell", price: 55000, model: "Inspiron", color: "black", ram: "16GB" }`
18. Given `const laptop = { brand: "Dell", price: 55000, model: "Inspiron" };`, use destructuring to extract brand and model, and give a default value `warranty = 1` for the missing property. Expected output: `Dell, Inspiron, 1`
19. Write a function that uses rest parameters to accept a first number and then any number of additional values. Return the product of the additional values only. Call it with `(2, 4, 5, 3)`. Expected output: `60`
20. Given `const numbers = [12, 25, 8, 40, 15, 30];`, use reduce() to find the sum of squares of all numbers. Expected output: `3558`
21. Using enhanced object literals, create an object with a computed property name stored in `prop = "status"` (value `"Active"`) and a method check() that returns `"Active"`. Expected output: `{ status: "Active", check: [Function] }`
22. Given `const place = { name: "Junagadh", state: "Gujarat", famous: "Gir" };`, use a template literal to print `Junagadh in Gujarat is famous for Gir`.
23. Given `const numbers = [12, 25, 8, 40, 15, 30];`, use the spread operator to create a new array with all its elements followed by 100 and 200. Expected output: `[12, 25, 8, 40, 15, 30, 100, 200]`
24. Write a function that uses rest parameters to collect all arguments after the first one and return them as a reversed array. Call it with `("start", 10, 20, 30)`. Expected output: `[30, 20, 10]`
25. Given `const numbers = [12, 25, 8, 40, 15, 30];`, use destructuring with rest to separate the last element from the others (reverse a copy first, since rest must come last). Expected output: `Last = 30 | Others = [12, 25, 8, 40, 15]`
26. Using method shorthand, create an object that has a method double(n) returning n \* 2. Call it with 15. Expected output: `30`

## Modules, classes and inheritance

1. What is a class? Differentiate between a class and an object with an example.
2. Create a class Counter with a count initialized to 0. Add methods increment() and getCount(). Call increment() three times and print the count. Expected output: `3`
3. What is a module? Explain the advantages of dividing a program into modules.
4. Create a parent class Shape with a method area(). Create a child class Rectangle that overrides area() to return length \* width. Create an object and call the method. Expected output: `48` (for length = 8, width = 6)
5. What is method overriding? Explain the use of super with an example.
6. Explain the types of exports. Can we use all types of exports in a single module (file)? If yes, demonstrate with an example.
7. Create a math.js module that exports add and multiply functions, and import and use them in main.js.
8. Create a parent class Employee with name. Create a child class Manager that extends it and adds salary and role. Create an object of Manager and print its properties. Expected output: `Name: Sreejith, Salary: 325000, Role: Manager`
9. Explain single, multilevel and hierarchical inheritance with simple class examples.
10. Create a class Car with a constructor accepting model and year. Add a method details() that returns `"Model: <model>, Year: <year>"`. Create an object and call the method. Expected output: `Model: City, Year: 2022`

## Asynchronous programming and callbacks

1. Give an example of synchronous programming, and write a program that shows asynchronous execution.
2. Differentiate between synchronous and asynchronous callbacks with an example of each.
3. Use setInterval() to print “Processing...” every second. Stop after 4 times using clearInterval(). Expected output: `Processing...` printed 4 times
4. What is blocking behaviour? Explain why asynchronous programming is needed, with a real-life example.
5. Explain the difference between callbacks and higher-order functions with an example.
6. Write three dependent steps (login, fetch profile, show orders) using nested callbacks. Explain the problem this creates.
7. Use setTimeout() to print “Exam Starts Now” after 2 seconds. Expected output: `Exam Starts Now`
8. Differentiate between setTimeout() and setInterval(), and explain how each can be cancelled.
9. Give examples of setTimeout(), setInterval(), forEach(), map() and filter() that show the use of callback functions.

## Promises and async/await

1. Differentiate between Promise.all() and Promise.race() with an example.
2. What is a Promise and why do we need it? Explain all its states with an example.
3. Write a program using multiple await statements to prepare tea in steps: boil water, add tea, serve.
4. Fetch the comments of a post from the base URL `https://jsonplaceholder.typicode.com/` and the endpoint `/posts/{postId}/comments`, using an async function.
5. What is promise chaining? Explain with an example that processes a number in three steps.
6. Define the terms synchronous, asynchronous, Promise, async and await.
7. Explain the use of then(), catch() and finally() with an example of an online order.
8. Create a Promise to check whether a user is logged in. Handle it using then(), catch() and finally().
9. Differentiate between running asynchronous tasks one after another and in parallel using async/await.
10. Fetch the comments of a post from the base URL `https://jsonplaceholder.typicode.com/` and the endpoint `/comments?postId={postId}`, using then() and catch().
