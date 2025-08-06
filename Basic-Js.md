-> ### Js is a programming language .

language - medium of communication.

programming language - using programming language human interact with  machine (computer,laptop).

-->Two types of programming language 

1.)  Low/assembly level - 01 ke form mein (binary no- 0 and 1 ke form mein).

2.) High level - human undesrstandable form english form .


## compiler - complete code executed  at a time then if any error  then show error.

## Interpreter - line by line code executed and if any error then show line by line error .

### A single-threaded program executes tasks one at a time, like a simple calculator performing one calculation at a time, while a multi-threaded program can handle multiple tasks concurrently, like a web browser simultaneously loading multiple pages, downloading files, and responding to user input, all happening seemingly at once due to different threads working on each task independently. 

### Js is a high level and interpreter and single-thread .

### Variable - variable is a container that stores some data.

i.e- 1--  a = 10;

console.log('value of a is :' ,a );  


i.e- 2--  a = 'ak';  (a = ak X)   (in place of single quote we use backtick)

console.log('value of a is :' ,a );  


### -> In js we can declare variable  using three keyword - let , var , const .


### const - declare allow , redeclare and reintialiise not allowed  and it is local scope. 

### let - declare and reintiallise allow and redeclare not allowed  and it is local scope.

### var -  all allow and it is global scope.

## we use let and const more.

### Datatype  --  using this we know about type of variable .


->  Two types of datatypes

1.)   Primitive Data - number , string , booleaan , null , undefined , symbol , bigint.
           
                 ## In null ,  

                            let a = null;
                            
                            console.log(a); 

            output : null


                          ## In undefined,

                               let a;

                             console.log(a); 
             
               output : undefined


## If ,   console.log(b); 

## output -  not defined


### In null if we initialize with null then give null , in undefined if we only declare variable not intialise then give undefined , in not defined if we don't decalare and initialise variable then give undefined . 



## In bigInt ,

## let a = 123;

## console.log(a);

## output :  123n   -   n bre number ke sath lgta isiliye n


## In symbol,

## let a = Symbol("ak");

## console.log(a);

## output :  Symbol(ak)


### 2.)   Non-Primitive Data -  object , aaray ,function .

## object - An object in JavaScript is a collection of properties, where each property is a key-value pair.


## const person = {

##   name: "Akanksha",

##   age: 25,

##   city: "Delhi"

## };

## console.log(person.name); // Output: Akanksha


## Operator - Operators in JavaScript are symbols that perform operations on variables and values.

## Arithmetic: + (add), - (subtract), * (multiply), / (divide), % (remainder), ** (power).

## Assignment: = (assign), += (add & assign), -= (subtract & assign), *= (multiply & assign), /= (divide & assign).

## Comparison: == (equal), === (strict equal), != (not equal), !== (strict not equal), > (greater), < (less), >= (greater/equal), <= (less/equal).

## Logical: && (AND), || (OR), ! (NOT).

## Ternary: condition ? trueValue : falseValue.


## In logical,

## AND (&&) → Returns true if both conditions are true.

## console.log(5 > 2 && 10 > 3); // true (both are true)

## console.log(5 > 2 && 10 < 3); // false (one is false)


## OR (||) → Returns true if at least one condition is true.

## console.log(5 > 2 || 10 < 3); // true (one is true)

## console.log(5 < 2 || 10 < 3); // false (both are false)


## NOT (!) → Reverses the boolean value.

## console.log(!true);  // false

## console.log(!false); // true



## Pre- increment and Post- increment 

## Pre-Increment (++x) → Increases the value first, then returns it.

## let x = 5;

## console.log(++x); // Output: 6 (First increment, then print)

## console.log(x);   // Output: 6 (Value remains increased)



## == and === 

## console.log(5 == "5");  // true (values are same, types ignored)

## console.log(5 === "5"); // false (values same, but types different)



## Post-Increment (x++) → Returns the value first, then increases it.

## let y = 5;

## console.log(y++); // Output: 5 (First print, then increment)

## console.log(y);   // Output: 6 (Value increased after printing)


### Function - A block of code which perform particular task , i.e resuable.



### ex-1-simple :  

function add(a, b) {

###     console.log(a + b); // Prints the sum directly

### }

### add(5, 3); // Output: 8




ex-2-with return:  ### 

         function add(a, b) {

###     return a + b;

### }

### let result = add(5, 3); // result = 8

### console.log(result); // Output: 8



### ex-3-without return:  

       function add(a, b) {

###     console.log(a + b); // Directly printing the sum

### }

### let result = add(5, 3); // No return value

### console.log(result); // Output: undefined\









## string methods



### 1.)  length - It is property , returns no. of characters .

let ak = "akanksha";

let ans = ak.length;

console.log(ans);

                         output - 8


### 2.)   toUpperCase() - It is method , returns uppercase.

let ak = "akanksha";

let ans = ak.toUpperCase();

console.log(ans);

                    output - AKANKSHA



### 3.)   toLowerCase() - It is method , returns lowercase.



### 4.)   trim() - It is method , remove extra space .

let ak = "   akanksha   ";

let ans = ak.trim();

console.log(ans);
  
                     output - akanksha

### 5.)  includes() - It is method , checks if given string is found inside  as string and give boolean value .

let ak = "akanksha";

let ans = ak.includes("a");  // if  ak.includes(" ")  i.e also true 

console.log(ans);


                   output - true






## Number methods

### math - math is an object so we can use dot notation . 

console.log(Math.PI);  // 3.141592653589793

console.log(Math.E);   // 2.718281828459045 (Euler’s number)

console.log(Math.LN2);   // 0.6931471805599453 (Natural log of 2)

console.log(Math.min(10, 2, 5, 8)); // 2

console.log(Math.ceil(4.5)); // 5   ceil means up

console.log(Math.floor(4.5)); //  4   floor means The numeric value you want to round down.

console.log(Math.round(4.3)); //  4  round means nearest

console.log(Math.pow(2, 3)); // 8 (2^3)

console.log(Math.sqrt(25));  // 5 (√25)


### Random Number Generation

console.log(Math.random()); // Random number between 0 and 1

console.log(Math.floor(Math.random() * 10) + 1); // Random number between 1 and 10


### otp generation 

function generateOTP() {

    return Math.floor(1000 + Math.random() * 9000);  // =1000 isiliye kr rhe qki math.random 0 se 1 tk create krega for usme 9000 mutliplt krene to kuch decimal mein aayega 0 se nhi chyiye isiliye 1000 plus kr rhe ab 4 digit ka number ayega


}

console.log(generateOTP()); // Example output: 5738



Step 1: Math.random()

Math.random() generates a random decimal number between 0 (inclusive) and 1 (exclusive).


Step 2: Multiply by 9000

Math.random() * 9000 scales the value to between 0 and 8999.

Example:
console.log(Math.random() * 9000); 

Now, we have a random number between 0 and 8999.


Step 3: Add 1000

1000 + Math.random() * 9000 shifts the range to between 1000 and 9999.

Example:

console.log(1000 + Math.random() * 9000);
// Example output: 5794.3


Now, the number is always at least 1000.




### Array - It is an object that is used to store elements of different datatypes . 

let mixedArray = ["Hello", 42, true, null, undefined ];

console.log(mixedArray);


output:

[
  "Hello", 
  42, 
  true, 
 null,
undefined
]


### Accessing Elements

You can access different elements using their index:


console.log(mixedArray[0]); // "Hello" (String)

console.log(mixedArray[1]); // 42 (Number)

console.log(mixedArray[2]); // true (Boolean)

console.log(mixedArray[3]); // true (null)

console.log(mixedArray[4]); // true (undefined)



### Arrow Function :- remove function keyword , remove function name and  add => after ()  and  store in variable , variable name is function name .

in regular function-

function fun() {

    return "hii";

}

console.log(fun()); 


in arrow function-

const fun = () => {

    return "hii";

}

console.log(fun()); 



output:-

hii


### Fuction Expression -  iska jada use nhi krte  and this also known as Anonymous Function because function have no name . 


const fun = function () {

    return "hii";

}

console.log(fun()); 



### Hoisting - moving variable and function declarations to the top of their scope before the code runs.

### Hosting works only in normal function.

### Hosting not works in let and const .


in variable


console.log(name); // ✅ Output: undefined  

var name = "Akanksha";

console.log(name); // ✅ Output: Akanksha  but in case of const and let Cannot access 'name' before initialization



in  function 

greet(); // ✅ Works! Output: Hello, Akanksha!

function greet() {

  console.log("Hello, Akanksha!");

}


### 🔹 Why? let and const are hoisted but stay in a Temporal Dead Zone (TDZ) until initialized.



### Callback function - A callback is a function that is passed as an argument to another function and runs later when needed.


function one(fn) {

    console.log("function one");

    fn();

}

function two() {

    console.log("function two");

}

one(two);


output:- 

function one

function two




### Higher orser function (HOF) - function which takes another function as an argument.


example - see callback function example , where function one is a hof.


### second definition of hof - A function can return another function.


function outerFunction() {

    console.log("Outer function executed");


    return function innerFunction() {

        console.log("Inner function executed");

    };

}

const returnedFunction = outerFunction(); // Outer function runs, returning inner function

returnedFunction(); // Calling the returned function



output:- 

Outer function executed

Inner function executed


### Explanation:

outerFunction() is called, printing "Outer function executed".

Instead of returning a value, it returns another function (innerFunction).

We store the returned function in returnedFunction.

When we call returnedFunction(), it executes innerFunction, printing "Inner function executed".




### Closures - In closure ,Inner function access outer function variable.


function outerFunction() {

    let outerVar = "I am from outer function!"; // Outer function variable


    function innerFunction() {

        console.log(outerVar); // Inner function remembers outerVar

    }

    return innerFunction; // Returning inner function

}

const closureFunc = outerFunction(); // outerFunction executes and returns innerFunction

closureFunc(); // Output: I am from outer function!




### rest operator (...) - grouping of values in form of array.

function sum(...ak) {

    console.log(ak[0] + ak[1] + ak[2]);

}

sum(5, 0, 4);


output: 9


### Destructuring in obj


const person = {

 name: "Akanksha", 

 age: 25,

 city: "Delhi"

 };


const { name, age, city } = person;

console.log(name); // Output: Akanksha

console.log(age);  // Output: 25

console.log(city); // Output: Delhi


###  Destructuring in func


const person = { name: "Akanksha", age: 25, city: "Delhi" };


function obj({ name, age, city }) {

    console.log(name);

    console.log(age);

    console.log(city);

}

obj(person);





### Spread Operator (...) - The spread operator (...) is used to expand elements of an array, object, or string. It is useful for copying, merging, and passing elements easily.


const arr1 = [1, 2, 3];

const arr2 = [...arr1]; // Copying arr1 into arr2

console.log(arr2);


output: [1, 2, 3]




# Loops in JavaScript

Loops are used to execute a block of code repeatedly as long as a specified condition is met.

---

## 🔹 For Loop  


```js
for (let i = 0; i < 5; i++) {
    console.log("Iteration:", i);
}
```

**Output:**
```
Iteration: 0
Iteration: 1
Iteration: 2
Iteration: 3
Iteration: 4
```

---

## 🔹 While Loop  


```js
let i = 0;
while (i < 5) {
    console.log("While loop iteration:", i);
    i++;
}
```

**Output:**
```
While loop iteration: 0
While loop iteration: 1
While loop iteration: 2
While loop iteration: 3
While loop iteration: 4
```

---

## 🔹 Do-While Loop  


```js
let i = 5;
do {
    console.log("Do-while loop iteration:", i);
    i++;
} while (i < 5);
```

**Output:**
```
Do-while loop iteration: 5
```

---

## 🔹 For-of Loop  - It is for array.


```js
let arr = [10, 20, 30];
for (let num of arr) {
    console.log("For-of loop:", num);
}
```

**Output:**
```
For-of loop: 10
For-of loop: 20
For-of loop: 30
```

---

## 🔹 For-in Loop  - It is for object.


```js
let person = { name: "Akanksha", age: 22, city: "Delhi" };
for (let key in person) {
    console.log(`${key}: ${person[key]}`);
}
```

**Output:**
```
name: Akanksha
age: 22
city: Delhi
```

---

## 🔹 Break Statement  
Stops the loop immediately.

```js
for (let i = 1; i <= 5; i++) {
    if (i === 3) break;
    console.log("Break at:", i);
}
```

**Output:**
```
Break at: 1
Break at: 2
```

---

## 🔹 Continue Statement  


```js
for (let i = 1; i <= 5; i++) {
    if (i === 3) continue;
    console.log("Continue at:", i);
}
```

**Output:**
```
Continue at: 1
Continue at: 2
Continue at: 4
Continue at: 5
```

---




### 🔹 forEach()- it does not return anything; it only executes the function on each item.
Used for iteration (performing an action on each element).

Does not return a new array.

Used when you only want to perform a task, not create a new array.


Example: Print each element

let numbers = [1, 2, 3, 4, 5];

numbers.forEach(function(num) {
    console.log(num);  // Prints each number
});



✅ Output:


1
2
3
4
5


### 🔹 map() - ✅ The map() method returns a new array 
Creates and returns a new array by modifying each element.

Does not change the original array.

✅ Syntax of map()


array.map(function(currentValue, index, array) {

  // return element to be included in the new array

}, thisArg);


currentValue: The current element being processed.

index (optional): The index of the current element.

array (optional): The array map() was called on.

thisArg (optional): Value to use as this when executing the function.


Example1:-

const students = [
  { name: "Akanksha", age: 20 },
  { name: "Priya", age: 22 },
  { name: "Rahul", age: 21 }

];

const names = students.map(function(student) {

  return student.name;

});

console.log(names); // Output: ["Akanksha", "Priya", "Rahul"]



Example2: Double each number


let numbers = [1, 2, 3, 4, 5];

let doubled = numbers.map(function(num) 

{

    return num * 2;

});


console.log(doubled); // Output: [2, 4, 6, 8, 10]




### 🔹 filter()



Creates and returns a new array with elements that match a condition.

Does not modify the original array.

Example: Get only even numbers


let numbers = [1, 2, 3, 4, 5, 6];

let evenNumbers = numbers.filter(function(num) {
    return num % 2 === 0;
});

console.log(evenNumbers); // Output: [2, 4, 6]




window
|
Document
│
├── <html>
│   │
│   ├── <head>
│   │   ├── <title>My Page</title>
│   │
│   └── <body>
│       │
│       ├── <h1>Welcome</h1>
│       ├── <p>Hello, Akanksha!</p>
│       ├── <div>
│       │   ├── <ul>
│       │   │   ├── <li>Item 1</li>
│       │   │   ├── <li>Item 2</li>
│       │   │   ├── <li>Item 3</li>
│       │
│       └── <button>Click Me</button>




### What is a Node in the DOM?

### In the DOM (Document Object Model), everything is represented as a node. A node is an individual unit in the DOM tree, such as an element, text, attribute, or even a comment.


### window is global object.




### innerHTML , innerText , textContent

<h1 id="head"><span style="display: none;">pagal</span>ak</h1>


const head = document.getElementById("head");


 console.log(head.innerHTML);   - output : <span style="display: none;">pagal</span>


console.log(head.textContent);  -  output : pagalak


 console.log(head.innerText);   - output : ak


head.style.backgroundColor = "red"; - output : head id ka background red hogya


head.innerText = "hii";    - output : ak (ak ke jgh hii aa gya)





# DOM Selection Methods

## 1. `document.getElementById()`  
**Purpose:** Selects a single element by its unique `id`.

**Example:**  

```html
<!DOCTYPE html>
<html>
  <body>
    <div id="uniqueElement">Hello World</div>
    <script src="script.js"></script>
  </body>
</html>
```

**script.js:**  
```js
// Select the element with id "uniqueElement"
var element = document.getElementById("uniqueElement");
console.log(element.innerText); // Output: Hello World
```

---

## 2. `document.getElementsByClassName()`  
**Purpose:** Selects elements by their CSS class. Returns an `HTMLCollection`.

**Example:**  

```html
<!DOCTYPE html>
<html>
  <body>
    <p class="example">This is a paragraph.</p>
    <script src="script.js"></script>
  </body>
</html>
```

**script.js:**  
```js
// Access the first element with class "example"
var element = document.getElementsByClassName("example")[0];
console.log(element.innerText); // Output: This is a paragraph.
```

---

## 3. `document.getElementsByTagName()`  
**Purpose:** Selects elements by their HTML tag name. Returns an `HTMLCollection`.

**Example:**  

```html
<!DOCTYPE html>
<html>
  <body>
    <p>First Paragraph</p>
    <p>Second Paragraph</p>
    <script src="script.js"></script>
  </body>
</html>
```

**script.js:**  
```js
// Access the first <p> element
var element = document.getElementsByTagName("p")[0];
console.log(element.innerText); // Output: First Paragraph
```

---

## 4. `document.querySelector()`  
**Purpose:** Selects the first element that matches a CSS selector.

**Example:**  

```html
<!DOCTYPE html>
<html>
  <body>
    <div class="box">Box Example</div>
    <script src="script.js"></script>
  </body>
</html>
```

**script.js:**  
```js
// Select the first element with class "box"
var element = document.querySelector(".box");
console.log(element.innerText); // Output: Box Example
```

---

## 5. `document.querySelectorAll()`  
**Purpose:** Selects all elements that match a CSS selector and returns a `NodeList`. (Here we access the first element for simplicity.)

**Example:**  

```html
<!DOCTYPE html>
<html>
  <body>
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <script src="script.js"></script>
  </body>
</html>
```

**script.js:**  
```js
// Select all elements with class "box" and access the first one
var element = document.querySelectorAll(".box")[0];
console.log(element.innerText); // Output: Box 1
```



### external js overides the inline js.

### <h1 id="head" onclick="console.log('beautiful')">ak</h1>  // inline js


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>JavaScript: <code inline="">onclick</code> vs <code inline="">addEventListener</code></h1>
<h2>What is <code inline="">onclick</code>?</h2>
<h3>Definition</h3>
<p><code inline="">onclick</code> is a JavaScript event handler that runs a function when an element is clicked. It allows only one function at a time.</p>
<h3>Example</h3>
<pre><code class="language-html">&lt;button id="btn1"&gt;Click Me&lt;/button&gt;
&lt;script&gt;
 <button id="btn1">Click Me</button>

<script>
  let btnn = document.getElementById("btn1");

  // Option 1: Using function reference
  btnn.onclick = ak;

  function ak() {
    alert("Button clicked!");
  }
</script>


addEventListener

<button id="btn1">Click Me</button>

<script>
  let btnn = document.getElementById("btn1");

  // ✅ Using addEventListener instead of onclick
  btnn.addEventListener("click", ak);

  function ak() {
    alert("Button clicked!");
  }
</script>


&lt;/script&gt;
</code></pre>
<hr>
<h2>What is <code inline="">addEventListener</code>?</h2>
<h3>Definition</h3>
<p><code inline="">addEventListener</code> is a method that allows multiple functions to run on the same event without replacing previous functions.</p>
<h3>Example</h3>
const btnn = document.getElementById("head");
btnn.addEventListener("click", function1);

const btnn2 = document.getElementById("head");
btnn.addEventListener("click", function2);

function function1() {
    alert("First Message!");
}

function function2() {
    alert("Second Message!");
}

<hr>
<h2>Key Differences</h2>

Feature | onclick | addEventListener
-- | -- | --
Multiple Functions | ❌ No (replaces previous) | ✅ Yes (many allowed)
Remove Function | ❌ Hard to remove | ✅ Easy to remove



</body>
</html>



### In case of addEventListner , eventobject milta button pe click krte hi.

### e.target likhna tb koi property dena h .


**JavaScript Examples: Changing Text Color Using Event Listeners**

### **1. Change Text Color on Mouseover**
```javascript
document.getElementById("myText").addEventListener("mouseover", changeTextColor);

function changeTextColor(event) {
    event.target.style.color = "red"; // Change text color to red
}

document.getElementById("myText").addEventListener("mouseout", resetTextColor);

function resetTextColor(event) {
    event.target.style.color = "black"; // Reset text color to black
}
```
**HTML:**
```html
<p id="myText">Hover over this text to change its color!</p>
```

### **2. Change Text Color on Click**
```javascript
document.getElementById("myText").addEventListener("click", changeTextColor);

function changeTextColor(event) {
    event.target.style.color = "blue"; // Change text color to blue
    console.log("Text color changed to blue!");
}
```
**HTML:**
```html
<p id="myText">Click this text to change its color!</p>
```

### **3. Toggle Text Color on Click**
```javascript
document.getElementById("myText").addEventListener("click", toggleTextColor);

function toggleTextColor(event) {
    if (event.target.style.color === "green") {
        event.target.style.color = "black"; // Change back to black
    } else {
        event.target.style.color = "green"; // Change to green
    }
}
```
**HTML:**
```html
<p id="myText">Click me to toggle my color!</p>
```



### body pe e.target nhi chlega q ki ye parent class pe nhi chlta only class div pe chlta.



**JavaScript confirm() and prompt() (With Example)**

### **1. `confirm()`**
The `confirm()` function shows a message with **OK** and **Cancel** buttons. If the user clicks **OK**, it returns **true**. If the user clicks **Cancel**, it returns **false**.

### **2. `prompt()`**
The `prompt()` function asks the user to enter some text. It returns what the user types. If the user clicks **Cancel**, it returns `null`.

### **Example: Change Background Color Using `confirm()` and `prompt()`**
```javascript
const btnn = document.getElementById("head");
const body = document.body;

btnn.addEventListener("click", (e) => {
    var isChangeColor = confirm("Do you want to change the background color of the body?");

    if (isChangeColor) {
        var change = prompt("Which color do you want?");

        body.style.backgroundColor = `${change}`;
    }
});
```









