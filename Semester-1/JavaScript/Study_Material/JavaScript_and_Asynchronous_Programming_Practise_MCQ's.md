# JavaScript and Asynchronous Programming: Practice MCQ's

## Introduction and variables

1. JavaScript is best described as:
   - A) A markup language · B) A dynamically typed language · C) A styling language · D) A database
2. The official standard for JavaScript is called:
   - A) HTML5 · B) W3Script · C) JSON · D) ECMAScript
3. Which three form the pillars of front-end web development?
   - A) HTML, CSS, JavaScript · B) HTML, SQL, Java · C) CSS, PHP, SQL · D) Java, Python, C
4. Which part of a web page does JavaScript mainly add?
   - A) Structure only · B) Styling only · C) Behaviour and interactivity · D) Hosting
5. Which HTML tag is used to include JavaScript?
   - A) \<js> · B) \<script> · C) \<code> · D) \<javascript>
6. Which is a valid variable name?
   - A) total\_marks · B) 2marks · C) total-marks · D) let
7. What does `console.log(x); var x = 5;` print?
   - A) 5 · B) null · C) ReferenceError · D) undefined
8. Which declaration is block scoped and allows reassignment?
   - A) var · B) const · C) let · D) function
9. A variable declared with `let` but not given a value holds:
   - A) undefined · B) null · C) 0 · D) “”
10. JavaScript variable names are:
    - A) Always uppercase · B) Limited to four letters · C) Not allowed to contain digits · D) Case sensitive

## Data types

11. Which is NOT a primitive type?
    - A) Symbol · B) BigInt · C) Array · D) Boolean
12. `typeof null` returns:
    - A) “object” · B) “null” · C) “undefined” · D) “boolean”
13. `typeof []` returns:
    - A) “array” · B) “list” · C) “undefined” · D) “object”
14. `typeof true` returns:
    - A) “bool” · B) “boolean” · C) “true” · D) “number”
15. Which value is a BigInt?
    - A) 10.5 · B) “10n” · C) 10n · D) 10e2
16. `null` usually represents:
    - A) An intentional empty value · B) An undeclared variable · C) The number zero · D) An empty string only
17. `typeof function(){}` returns:
    - A) “object” · B) “function” · C) “method” · D) “undefined”
18. `console.log("5" + 2)` prints:
    - A) 7 · B) NaN · C) 52 · D) Error
19. `console.log("5" - 2)` prints:
    - A) 3 · B) 52 · C) NaN · D) Error
20. `typeof NaN` returns:
    - A) “NaN” · B) “undefined” · C) “string” · D) “number”

## Operators

21. `2 ** 3` evaluates to:
    - A) 6 · B) 5 · C) 9 · D) 8
22. If `x = 5`, what does `console.log(x++)` print?
    - A) 4 · B) 5 · C) 6 · D) Error
23. If `x = 5`, what does `console.log(++x)` print?
    - A) 4 · B) 5 · C) 6 · D) 7
24. If `n = 10`, then after `n += 5`, `n` is:
    - A) 15 · B) 105 · C) 5 · D) 50
25. `5 == "5"` returns:
    - A) false · B) undefined · C) Error · D) true
26. `5 !== "5"` returns:
    - A) false · B) true · C) undefined · D) Error
27. `true && false` evaluates to:
    - A) false · B) true · C) null · D) 1
28. `false || true` evaluates to:
    - A) false · B) undefined · C) 0 · D) true
29. `!(10 > 5)` evaluates to:
    - A) true · B) 5 · C) false · D) 10
30. If `a = 20`, then after `a %= 6`, `a` is:
    - A) 3 · B) 4 · C) 2 · D) 14

## Conditionals and loops

31. The ternary form of a condition is:
    - A) condition : a ? b · B) condition ? a : b · C) if ? a : b · D) condition && a : b
32. In a `switch`, leaving out `break` causes:
    - A) A syntax error · B) The switch to restart · C) default to be removed · D) Fall-through to the next case
33. `default` in a `switch` runs when:
    - A) No case matches · B) Every case matches · C) The first case matches · D) Never
34. `switch` compares case values using:
    - A) Loose equality · B) Assignment · C) Strict equality · D) Type conversion only
35. Which value is treated as false in an `if`?
    - A) “0” · B) \[\] · C) {} · D) 0
36. How many times does `for (let i = 0; i < 3; i++)` run its body?
    - A) 2 · B) 3 · C) 4 · D) Forever
37. Which loop always runs its body at least once?
    - A) do...while · B) while · C) for · D) for...of
38. Which keyword skips to the next iteration?
    - A) break · B) skip · C) return · D) continue
39. `for (let i = 1; i <= 5; i++) { if (i === 3) break; console.log(i); }` prints:
    - A) 1 2 3 · B) 1 2 4 5 · C) 1 2 · D) 3
40. In nested loops, an unlabelled `break` exits:
    - A) All loops · B) Only the innermost loop · C) Only the outer loop · D) The whole program

## Functions and scope

41. Values written in a function definition are called:
    - A) Arguments · B) Parameters · C) Returns · D) Properties
42. A function without a `return` statement returns:
    - A) undefined · B) 0 · C) null · D) false
43. Which can be called before its definition in the code?
    - A) A const arrow function · B) A let function expression · C) A class · D) A function declaration
44. A variable declared inside a function is:
    - A) Global · B) Shared with all files · C) Local to that function · D) Constant
45. `var` declared inside an `if` block at the top level is:
    - A) Limited to the block · B) Visible outside the block · C) A syntax error · D) Read only
46. The scope chain searches for a variable:
    - A) From outer to inner · B) Only globally · C) In other functions at random · D) From the current scope outward
47. Variable shadowing means:
    - A) An inner variable hides an outer one of the same name · B) A variable is deleted · C) Two files share a name · D) A value is copied
48. `function greet(name = "Guest") { return name; }` — what does `greet()` return?
    - A) undefined · B) “name” · C) null · D) “Guest”
49. Calling `add(2)` for `function add(a, b) { return a + b; }` returns:
    - A) 2 · B) undefined · C) NaN · D) Error
50. Code written after `return` in the same block:
    - A) Runs first · B) Is not executed · C) Runs twice · D) Becomes global

## Arrays

51. The index of the first array element is:
    - A) 1 · B) 0 · C) -1 · D) first
52. `[4, 8, 12].length` is:
    - A) 3 · B) 2 · C) 12 · D) 24
53. Which method adds an element at the beginning?
    - A) concat() · B) join() · C) reverse() · D) unshift()
54. `[10, 20, 30, 40].slice(1, 3)` returns:
    - A) \[10, 20, 30\] · B) \[20, 30, 40\] · C) \[20, 30\] · D) \[30, 40\]
55. After `let a = ["x", "y", "z"]; a.splice(1, 1);`, `a` is:
    - A) \[“x”, “y”\] · B) \[“x”, “z”\] · C) \[“y”\] · D) \[“y”, “z”\]
56. `[10, 1, 5].sort()` returns:
    - A) \[1, 10, 5\] · B) \[1, 5, 10\] · C) \[10, 5, 1\] · D) \[5, 1, 10\]
57. `indexOf()` returns what when the item is missing?
    - A) 0 · B) null · C) false · D) -1
58. Which method returns true or false to show whether a value exists?
    - A) indexOf() · B) join() · C) includes() · D) fill()
59. `["a", "b", "c"].join("-")` returns:
    - A) \[“a-b-c”\] · B) “a-b-c” · C) “abc” · D) “a,b,c”
60. `[1, 2, 3].reduce((s, n) => s + n, 0)` returns:
    - A) 6 · B) 0 · C) 123 · D) \[1, 3, 6\]

## Objects and references

61. Which syntax reads a property whose name is held in variable `key`?
    - A) obj.key · B) obj->key · C) obj(key) · D) obj\[key\]
62. Which removes a property from an object?
    - A) remove obj.age · B) obj.age.pop() · C) delete obj.age · D) obj.delete(age)
63. Inside a regular object method called as `obj.show()`, `this` refers to:
    - A) The method · B) obj · C) undefined always · D) The file
64. Which loop goes through the keys of an object?
    - A) for...in · B) do...while · C) for...key · D) switch
65. After `const a = {n: 1}; const b = a; b.n = 2;`, `a.n` is:
    - A) 1 · B) 2 · C) undefined · D) Error
66. `{} === {}` returns:
    - A) true · B) undefined · C) Error · D) false
67. A shallow copy of an object with a nested object:
    - A) Copies every level · B) Copies nothing · C) Shares the nested object · D) Freezes it
68. Which method prevents changes to an object’s top-level properties?
    - A) Object.keys() · B) Object.freeze() · C) Object.entries() · D) Object.values()
69. `JSON.stringify(obj)` returns:
    - A) A string · B) An object · C) An array · D) A number
70. `JSON.parse()` is used to:
    - A) Delete JSON · B) Sort keys · C) Print an object · D) Turn a JSON string into a value

## ES6 features and arrow functions

71. Template literals are written using:
    - A) Single quotes · B) Double quotes · C) Backticks · D) Brackets
72. If `a = 2` and `b = 3`, `` `${a}${b}` `` gives:
    - A) “5” · B) “23” · C) “ab” · D) 6
73. After `const [p, , r] = [1, 2, 3];`, `r` is:
    - A) 3 · B) 2 · C) 1 · D) undefined
74. After `const [x, y = 5] = [1];`, `y` is:
    - A) 1 · B) undefined · C) null · D) 5
75. Which renames property `name` to `title` while destructuring?
    - A) const {title: name} = obj; · B) const {name: title} = obj; · C) const \[name: title\] = obj; · D) const {name as title} = obj;
76. `Math.max(...[3, 9, 4])` returns:
    - A) \[9\] · B) 3 · C) 9 · D) NaN
77. In `function f(...nums)`, `nums` is:
    - A) An array · B) A string · C) A number · D) A single argument
78. With `const age = 20`, `{ age }` is short for:
    - A) { “20”: age } · B) { 20: 20 } · C) \[age\] · D) { age: age }
79. Which uses a computed property name?
    - A) { key: 1 } · B) { “key”: 1 } · C) { \[key\]: 1 } · D) { (key): 1 }
80. Which arrow function returns an object?
    - A) () => { id: 1 } · B) () => ({ id: 1 }) · C) () => \[id: 1\] · D) () -> { id: 1 }

## Modules and classes

81. How many default exports can one module have?
    - A) Zero only · B) One · C) Two · D) Unlimited
82. Which imports a named export `sum`?
    - A) import sum from “./m.js” · B) import (sum) “./m.js” · C) include sum “./m.js” · D) import { sum } from “./m.js”
83. Which imports everything from a module as `utils`?
    - A) import all utils “./u.js” · B) import {*} utils · C) import \* as utils from “./u.js” · D) import utils.* from “./u.js”
84. To use modules in a browser, the script tag needs:
    - A) type="module" · B) type="import" · C) mode="es6" · D) module="true"
85. A class is best described as:
    - A) A loop · B) A blueprint for creating objects · C) A data file · D) A kind of error
86. Which creates an object from class `Car`?
    - A) Car.create · B) create Car() · C) class Car() · D) new Car()
87. In a child class constructor, `super()` is used to:
    - A) Delete the parent · B) Create a module · C) Call the parent constructor · D) Stop inheritance
88. Method overriding means:
    - A) A child redefines a parent method · B) A method is deleted · C) Two classes are merged · D) A method runs twice
89. `class B extends A` and `class C extends B` is an example of:
    - A) Single inheritance · B) Multilevel inheritance · C) Hierarchical inheritance · D) Multiple inheritance
90. Two child classes extending one parent is:
    - A) Multilevel · B) Multiple · C) Single · D) Hierarchical

## Errors and asynchronous JavaScript

91. Using an undeclared variable usually gives a:
    - A) SyntaxError · B) RangeError · C) ReferenceError · D) No error
92. Calling a number as a function gives a:
    - A) TypeError · B) SyntaxError · C) RangeError · D) URIError
93. A `finally` block runs:
    - A) Only on errors · B) Whether or not an error occurs · C) Only on success · D) Before try
94. Which property of an error object holds its description?
    - A) error.text · B) error.info · C) error.code · D) error.message
95. Which statement pauses execution when developer tools are open?
    - A) pause · B) debugger · C) stop · D) console.stop
96. `console.log("A"); setTimeout(() => console.log("B"), 0); console.log("C");` prints:
    - A) A B C · B) B A C · C) A C B · D) C B A
97. Which stops a repeating interval?
    - A) clearInterval() · B) stopInterval() · C) endInterval() · D) removeInterval()
98. Deeply nested callbacks are known as:
    - A) Callback chain · B) Closure loop · C) Stack mode · D) Callback hell
99. The two functions received by a Promise executor are usually named:
    - A) try and catch · B) resolve and reject · C) pass and fail · D) get and set
100. In which kind of function is `await` normally used? - A) async · B) static · C) default · D) constructor


