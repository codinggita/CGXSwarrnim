# JavaScript and Asynchronous Programming: Practice Questions

· 100 questions · 5 marks each

## Introduction, variables and data types

1. What is hoisting? Explain how it behaves with var, let and const, with examples.
2. What is the difference between var and const? Give at least four points and show one difference with an example.
3. Explain the main features of JavaScript and why it is called a dynamically typed, interpreted language.
4. What is type coercion? Explain either implicit or explicit type coercion with an example.
5. Write a program that declares one variable each of type number, string, boolean, undefined and null, and prints its value and type.
6. What is Node.js? Differentiate between running JavaScript in a browser and in Node.js.
7. Define primitive (value) and non-primitive data types with an example. Give at least four differences.
8. Explain the difference between undefined and null. What does typeof return for each?
9. Explain the roles of HTML, CSS and JavaScript in front-end development with a real-life example.

## Operators, conditions and loops

10. Use a while loop to print all odd numbers from 20 to -10.
11. Differentiate between == and ===, and between != and !==, with examples.
12. Explain nested if and if...else conditional statements in JavaScript with an example.
13. Write a program using nested loops to print a right-angled triangle of stars with five rows.
14. Print the consonants from the string “JavaScript”. Use continue to skip the vowels.
15. What is the ternary operator? Rewrite an if...else example that checks voting eligibility using it.
16. Write a program to check whether a given number is divisible by 3, then print the odd numbers from 1 to that number.
17. Compare the for, while and do...while loops with one example of each.
18. Explain any two of the following with examples: typeof, relational operators, assignment operators.
19. Write a program to find the largest of three numbers using conditional statements.
20. Use a reverse for loop to print all prime numbers between 20 and 1.
21. Explain assignment operators and the increment and decrement operators, showing the difference between prefix and postfix.
22. Write a program using a do...while loop to print the multiplication table of a given number.
23. Explain break and continue with an example that shows the difference in output.
24. Write a program to check whether a given number is prime, then print the even numbers from 0 to that number.
25. Write a program that uses switch to print the day name for a number from 1 to 7.
26. Print the pattern below.

    ```
    A
    A B
    A B C
    A B C D
    A B C D E
    ```
27. Write a program to reverse the digits of a number using a while loop.
28. Write a program to print the numbers from an array. Use break if an odd number is found. Test your code with different inputs.
29. Write a program to print all even numbers from 10 to 30.

## Functions and scope

30. What is variable shadowing? Explain with an example and its output.
31. What is a function and what are its advantages? Give an example of a function declaration and convert it into a function expression.
32. What is the scope chain? Explain it using nested functions.
33. Write a function calculateArea that takes the length and breadth of a rectangle as parameters and returns its area. Show the arguments used to call it.
34. Why are functions used? Explain how to define and call a function with a suitable example.
35. Define scope in JavaScript. Differentiate between function scope and block scope with an example.
36. Explain default parameters and write a function that greets a user, using a default name when none is given.
37. What is the difference between function declaration and function invocation? Explain with an example.
38. Write a function that takes a number and returns whether it is a prime number.

## Arrays and objects

39. What is JSON? Explain JSON.stringify() and JSON.parse() with an example.
40. What is an object? Explain the differences between arrays and objects.
41. Given `const productPrices = [450, 780, 320, 900, 550, 670];`, use splice() to remove the last three elements from a copy of the array, then use concat() to add `[1100, 1300]`. Expected output: `[450, 780, 320, 1100, 1300]`
42. Explain the different ways to loop through an array, including for...of, with examples.
43. Why are objects and arrays called reference types in JavaScript? Explain with an example.
44. Explain indexOf(), includes(), join() and concat() with an example of each.
45. How do you check whether a property is present in an object? Explain the methods that get all keys, all values and all key-value pairs, with an example of each.
46. Differentiate between copying an object by reference and making a shallow copy, with an example.
47. Explain arrays. How do you add elements to an array, update an element and loop over it?
48. Write a program to count how many times a given value appears in an array.
49. Explain two methods of accessing object properties with an example.
50. Write a program to find the square of the sum of the array `[1, 2, 3]` and the sum of the squares of its elements.
51. What is the this keyword? Create an object with a method that uses it.
52. Explain pop(), unshift(), join(), concat(), fill(), lastIndexOf(), splice(), includes(), reverse() and toString() with a simple example of each.
53. Explain the different ways to create an object, and differentiate between dot and bracket notation.
54. Given `const productPrices = [450, 780, 320, 900, 550, 670];`, use slice() to extract the elements from index 1 to 4 (not including 4) and find their sum. Expected output: `[780, 320, 900]` and sum = `2000`
55. How do you loop over an array and over an object? Give an example of each.

## Error handling and debugging

56. Explain the name, message and stack properties of the Error object.
57. Explain the subtypes of runtime errors with an example of each.
58. Write a function that divides two numbers and throws a custom error when the divisor is zero. Handle the error.
59. Explain with an example where we can use finally along with a try...catch block.
60. Explain debugging using console methods, the debugger statement and browser DevTools.

## Arrow functions and ES6 features

61. Explain property shorthand, method shorthand and computed property names with examples.
62. Explain the following with examples.
    - Use of the rest operator (...) in array destructuring
    - Swapping variables using array destructuring
    - Default values in array destructuring
    - Skipping values in array destructuring
63. Differentiate between forEach(), map() and reduce() using arrow functions.
64. Write a program that uses map() to put the cubes of an array’s elements into a new array, and reduce() to find the sum of those cubes.
65. What are template literals? Use one to build a multiline student report with expressions inside it.
66. What is the difference between an arrow function and a function expression? Explain with an example.
67. Given `const cities = ["Rajkot", "Ahemdabad", "Bhavnagar", "Jamnagar", "Vadodara", "Surat"];`, use filter() to get the cities with length >= 6 into filteredArray. Then use forEach() to print each name in uppercase with “ City” appended.
68. Write a program to swap two variables using destructuring, and extract a value from a nested object.
69. Define the spread and rest operators and their use cases. Give two differences between them.
70. Write a program that uses reduce() to find the total price of items in a shopping cart.
71. Explain the following with examples.
    - Nested objects
    - Object destructuring in function parameters
    - Default values in object destructuring
    - Renaming variables in object destructuring

## Modules, classes and inheritance

72. What is a class? Differentiate between a class and an object with an example.
73. Create a class Counter with a count initialized to 0. Add methods increment() and getCount(). Call increment() three times and print the count. Expected output: `3`
74. What is a module? Explain the advantages of dividing a program into modules.
75. Create a parent class Shape with a method area(). Create a child class Rectangle that overrides area() to return length \* width. Create an object and call the method. Expected output: `48` (for length = 8, width = 6)
76. What is method overriding? Explain the use of super with an example.
77. Explain the types of exports. Can we use all types of exports in a single module (file)? If yes, demonstrate with an example.
78. Create a math.js module that exports add and multiply functions, and import and use them in main.js.
79. Create a parent class Employee with name. Create a child class Manager that extends it and adds salary and role. Create an object of Manager and print its properties. Expected output: `Name: Sreejith, Salary: 325000, Role: Manager`
80. Explain single, multilevel and hierarchical inheritance with simple class examples.

## Asynchronous programming and callbacks

81. Give an example of synchronous programming, and write a program that shows asynchronous execution.
82. Differentiate between synchronous and asynchronous callbacks with an example of each.
83. Use setInterval() to print “Processing...” every second. Stop after 4 times using clearInterval(). Expected output: `Processing...` printed 4 times
84. What is blocking behaviour? Explain why asynchronous programming is needed, with a real-life example.
85. Explain the difference between callbacks and higher-order functions with an example.
86. Write three dependent steps (login, fetch profile, show orders) using nested callbacks. Explain the problem this creates.
87. Use setTimeout() to print “Exam Starts Now” after 2 seconds. Expected output: `Exam Starts Now`
88. Differentiate between setTimeout() and setInterval(), and explain how each can be cancelled.
89. Give examples of setTimeout(), setInterval(), forEach(), map() and filter() that show the use of callback functions.

## Promises and async/await

90. Differentiate between Promise.all() and Promise.race() with an example.
91. What is a Promise and why do we need it? Explain all its states with an example.
92. Write a program using multiple await statements to prepare tea in steps: boil water, add tea, serve.
93. Fetch the comments of a post from the base URL `https://jsonplaceholder.typicode.com/` and the endpoint `/posts/{postId}/comments`, using an async function.
94. What is promise chaining? Explain with an example that processes a number in three steps.
95. Define the terms synchronous, asynchronous, Promise, async and await.
96. Explain the use of then(), catch() and finally() with an example of an online order.
97. Create a Promise to check whether a user is logged in. Handle it using then(), catch() and finally().
98. Differentiate between running asynchronous tasks one after another and in parallel using async/await.
99. Fetch the comments of a post from the base URL `https://jsonplaceholder.typicode.com/` and the endpoint `/comments?postId={postId}`, using then() and catch().
100. Convert a nested callback program of your choice into one that uses Promises.
