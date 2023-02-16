## Syntax and Semantics

### Introduction
JavaScript is a programming language that is designed to create dynamic and interactive web pages. JavaScript is powerful because its code can be executed by a web browser. The web browser interprets and execute the JavaScript code. Since JavaScript is primarily executed by the web browser, it is considered a **front-end** programming language. However, due to the rapid rise in popularity of the programming language, NodeJS, a back-end runtime environment for JavaScript was created. This gave developers the ability to use JavaScript for both the front-end and back-end of web applications.

### Syntax
JavaScript has a Java-like syntax, without some of the redundant vocabulary used by Java.

#### Variables
JavaScript variables can be defined using a relatively simple syntax. While it does require more keywords to declare a variable than Python, JavaScript variables do not need to have their types specified, such as in Java. Variables can be declared using either one of the following keywords: `var`, `let`, and `const`. Additionally, semicolons in JavaScript are **optional**. The interpreter will add semicolons at runtime.
**Note**: `const` should only be used for constant values. 

```javascript
var x = 'W';
let y = "Hello"
const n = 1;
```

**Note**: Strings in JavaScript can use either the single quotations `''` or double quotations `""`

#### Functions
JavaScript functions can be declared using the following syntax:

```javascript
function myFunction(a, b){
    return a+b;
}
```

#### Classes and Objects 
There is a slight variation between classes and objects in JavaScript. Both methods can be used below depending on your use case. Classes have been implemented into JavaScript more recently due to NodeJS.

Class
```javascript
class MyClass {
   constructor(name){
     this.name = name;
   }
   getName(){
     return this.name;
   }
}
```

Object
```javascript
const employee = {
   firstName:"William",
   lastName:"Boyle",
   wage:30.5,
   hoursPerWeek:37.5
}
```
**Note:** Classes in JavaScript can be thought of as standard classes you would find in other languages such as Java, C++, and Python. Whereas Objects in JavaScript can be thought of as dictionaries that would be found in languages such as Python.

#### Useful Feature: Easy Print Formatting
Similar to Python's F-String literals, JavaScript has its own form of simple print formatting using the following syntax:
```javascript
let myVariable = 'here'
console.log(`Example text ${myVariable}`)
```
Output: `>>> Example text here`

#### Asynchronous Programming
A feature that is uncommon amongst other popular programming languages is asynchronous programming. Asynchronous programming is a method that lets your JavaScript program start multiple tasks without having to wait for each to complete before moving forward. This is in contrast to synchronous programming, where each task must complete before moving to another part of the program. 

Asynchronous programming is incredibly useful for web pages because long-running tasks can run while keeping the web page active and responsive. If it were implemented using synchronous programming, the web page would have to freeze and wait for the long-running tasks to complete before becoming responsive again.

## Data Structures and Libraries
JavaScript features a large colllection of data types, data structures, and libraries. This is due to the overall popularity of the language.

### Data Types
Below are examples of different data types in JavaScript, alongside their return types
| Type      | Return Value |
|-----------|--------------|
| Null      | "object"     |
| Undefined | "undefined"  |
| Boolean   | "boolean"    |
| Number    | "number"     |
| BigInt    | "bigint"     |
| String    | "string"     |
| Symbol    | "symbol"     |

### Data Structures
Below are examples of a couple of JavaScripts powerful data structures
| Data Structure | Syntax                                            | Use Case                                        |
|----------------|---------------------------------------------------|-------------------------------------------------|
| Arrays         | const myArr = ['Value1', 'Value2']                | Used to store collections of Data               |
| Objects        | const myObj = {   prop: val }                     | Used to store data in key-value pairs           |
| Sets           | const mySet = new Set(["a","b"]);                 | Used to store unique values. Can be iterated.   |
| Maps           | const map1 = new Map(); map1.set('key', 'value'); | Used to store key-value pairs. Can be iterated. |

### Libraries
Below is a list of a few libraries provided by JavaScript
- **Promises**: A library that makes it easier to work with asynchronous code
- **jQuery**: A popular library that simplifies the process of woking on the Document Object Model in JavaScript
- **React**: A very popular library for building user interfaces
- **lodash**: A utility library that provides several functions that can be used to work with arrays, objects, strings, and other data types
- **Moment.js**: A library for working with dates and times in JavaScript

## References
[JavaScript Variables](https://www.w3schools.com/js/js_syntax.asp)
[JavaScript Functions](https://www.w3schools.com/js/js_functions.asp)
[JavaScript Objects](https://www.w3schools.com/js/js_objects.asp)
[Asynchronous Programming](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing)
[JavaScript Data Structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)