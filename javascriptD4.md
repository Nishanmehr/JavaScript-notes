# 📘 JavaScript Day 4 Notes

# Arrays & Array Methods (Part 1)

---

# What is an Array?

An Array is a special data structure in JavaScript that stores multiple values inside a single variable.

Instead of creating many variables, we can store all related values together in one array.

Example:

```javascript
const fruits = ["Apple", "Mango", "Banana"];
```

Here,

- Apple is at Index 0
- Mango is at Index 1
- Banana is at Index 2

---

# Why Do We Need Arrays?

Imagine you have marks of five students.

Without Array

```javascript
let student1 = 85;
let student2 = 90;
let student3 = 78;
let student4 = 92;
let student5 = 88;
```

Managing hundreds of variables becomes difficult.

With Array

```javascript
const marks = [85, 90, 78, 92, 88];
```

Now all marks are stored inside one variable.

Arrays make data easier to manage, update and iterate.

---

# Advantages of Arrays

- Store multiple values in one variable.
- Easy to access using index.
- Easy to traverse using loops.
- Easy to update and delete elements.
- Provides many built-in methods.
- Used everywhere in React, Node.js and APIs.

---

# Real-Life Examples of Arrays

## 🎵 Spotify Playlist

```text
[
 "Believer",
 "Shape of You",
 "Perfect",
 "On My Way"
]
```

---

## 🛒 Amazon Cart

```text
[
 Laptop,
 Mouse,
 Keyboard,
 Headphones
]
```

---

## 📱 WhatsApp Chats

```text
[
 Chat1,
 Chat2,
 Chat3,
 Chat4
]
```

Every modern application uses arrays.

---

# Array Syntax

```javascript
const arrayName = [
    value1,
    value2,
    value3
];
```

Example

```javascript
const colors = [
    "Red",
    "Blue",
    "Green"
];
```

---

# Array Index

JavaScript Arrays follow **Zero-Based Indexing**.

```text
Index

0        1        2
↓        ↓        ↓

Red    Blue    Green
```

First element always starts from **0**.

---

# Why Does Index Start From 0?

Because JavaScript stores the first element at the starting memory location.

The first position requires zero offset.

That's why arrays start from 0.

---

# Accessing Array Elements

Syntax

```javascript
arrayName[index]
```

Example

```javascript
const languages = [
    "Java",
    "Python",
    "JavaScript"
];

console.log(languages[0]);
console.log(languages[1]);
console.log(languages[2]);
```

Output

```text
Java
Python
JavaScript
```

---

# Accessing Invalid Index

```javascript
const numbers = [10,20,30];

console.log(numbers[5]);
```

Output

```text
undefined
```

Because index 5 does not exist.

---

# Updating Elements

Example

```javascript
const fruits = [
    "Apple",
    "Mango",
    "Banana"
];

fruits[1] = "Orange";

console.log(fruits);
```

Output

```text
[
 "Apple",
 "Orange",
 "Banana"
]
```

---

# Finding Array Length

```javascript
const fruits = [
    "Apple",
    "Mango",
    "Banana"
];

console.log(fruits.length);
```

Output

```text
3
```

---

# Last Element

Instead of writing

```javascript
fruits[2]
```

Write

```javascript
fruits[fruits.length - 1]
```

Example

```javascript
console.log(fruits[fruits.length - 1]);
```

Output

```text
Banana
```

This works for every array.

---

# Traversing an Array

## Using for Loop

```javascript
const languages = [
    "Java",
    "Python",
    "JavaScript",
    "C++"
];

for(let i = 0; i < languages.length; i++){

    console.log(languages[i]);

}
```

Output

```text
Java
Python
JavaScript
C++
```

---

# Dry Run

Iteration 1

```text
i = 0

languages[0]

Java
```

Iteration 2

```text
i = 1

languages[1]

Python
```

Iteration 3

```text
i = 2

JavaScript
```

Iteration 4

```text
i = 3

C++
```

Loop Ends

```text
i = 4

4 < 4

False
```

---

# Array Methods

JavaScript provides many built-in methods to manipulate arrays.

The first four methods are:

- push()
- pop()
- shift()
- unshift()

---

# push()

## Definition

Adds one or more elements at the **end** of an array.

---

## Syntax

```javascript
array.push(value);
```

---

## Example

```javascript
const colors = [
    "Red",
    "Blue"
];

colors.push("Green");

console.log(colors);
```

Output

```text
[
 "Red",
 "Blue",
 "Green"
]
```

---

## Return Value

`push()` returns the **new length** of the array.

Example

```javascript
const colors = [
    "Red",
    "Blue"
];

let len = colors.push("Green");

console.log(len);
```

Output

```text
3
```

---

# pop()

## Definition

Removes the last element from an array.

---

## Syntax

```javascript
array.pop();
```

---

## Example

```javascript
const colors = [
    "Red",
    "Blue",
    "Green"
];

colors.pop();

console.log(colors);
```

Output

```text
[
 "Red",
 "Blue"
]
```

---

## Return Value

Returns the removed element.

Example

```javascript
const colors = [
    "Red",
    "Blue",
    "Green"
];

let removed = colors.pop();

console.log(removed);
```

Output

```text
Green
```

---

# unshift()

## Definition

Adds one or more elements at the beginning of the array.

---

## Syntax

```javascript
array.unshift(value);
```

---

## Example

```javascript
const colors = [
    "Blue",
    "Green"
];

colors.unshift("Red");

console.log(colors);
```

Output

```text
[
 "Red",
 "Blue",
 "Green"
]
```

---

## Return Value

Returns the new length.

Example

```javascript
let len = colors.unshift("Black");

console.log(len);
```

Output

```text
4
```

---

# shift()

## Definition

Removes the first element of an array.

---

## Syntax

```javascript
array.shift();
```

---

## Example

```javascript
const colors = [
    "Red",
    "Blue",
    "Green"
];

colors.shift();

console.log(colors);
```

Output

```text
[
 "Blue",
 "Green"
]
```

---

## Return Value

Returns the removed element.

Example

```javascript
let removed = colors.shift();

console.log(removed);
```

Output

```text
Red
```

---

# Memory Trick

```text
Beginning of Array

⬅️ unshift()  ➜ Add

⬅️ shift()    ➜ Remove

------------------------------------

End of Array

➡️ push()     ➜ Add

➡️ pop()      ➜ Remove
```

---

# Difference Between Array Methods

| Method | Adds / Removes | Position | Returns |
|----------|---------------|----------|----------|
| push() | Adds | End | New Length |
| pop() | Removes | End | Removed Element |
| unshift() | Adds | Beginning | New Length |
| shift() | Removes | Beginning | Removed Element |

---

# Common Mistakes

## Mistake 1

```javascript
const arr = [1,2,3];

console.log(arr[3]);
```

Output

```text
undefined
```

Reason:

Index 3 doesn't exist.

---

## Mistake 2

```javascript
const arr = [];

arr.pop();
```

Output

```text
undefined
```

Nothing is available to remove.

---

## Mistake 3

Forgetting that arrays start from 0.

Wrong

```javascript
arr[1]
```

to access first element.

Correct

```javascript
arr[0]
```

---

# Interview Questions

### What is an Array?

An ordered collection of multiple values stored inside a single variable.

---

### Why do Arrays start from index 0?

Because JavaScript uses zero-based indexing where the first element is stored at the starting memory location (offset 0).

---

### Difference between push() and pop()?

- `push()` adds element at the end.
- `pop()` removes element from the end.

---

### Difference between shift() and unshift()?

- `shift()` removes the first element.
- `unshift()` adds an element at the beginning.

---

### What does push() return?

The new length of the array.

---

### What does pop() return?

The removed element.

---

### What happens if we access an index that doesn't exist?

JavaScript returns:

```javascript
undefined
```

---

# Best Practices

- Use meaningful array names.
- Prefer `const` for arrays because the reference doesn't change.
- Use `.length` instead of hardcoded indexes.
- Always check array length before accessing elements.
- Prefer loops or array methods for traversal.
- Remember arrays are zero-indexed.

---

# Part 1 Summary

✅ What is an Array

✅ Advantages of Arrays

✅ Real-Life Examples

✅ Array Syntax

✅ Zero-Based Indexing

✅ Accessing Elements

✅ Updating Elements

✅ Array Length

✅ Last Element

✅ Traversing Arrays

✅ push()

✅ pop()

✅ shift()

✅ unshift()







# 📘 JavaScript Day 4 Notes

# Objects (Part 2)

---

# What is an Object?

An Object is a collection of **key-value pairs**.

Unlike Arrays, where values are accessed using indexes, Objects store data with meaningful names called **keys**.

Example

```javascript
const employee = {
    name: "Nishant",
    age: 23,
    city: "Delhi"
};
```

Here,

```text
name  → Key
"Nishant" → Value

age   → Key
23    → Value

city  → Key
"Delhi" → Value
```

---

# Why Do We Need Objects?

Suppose we want to store information about an employee.

Without Object

```javascript
let name = "Nishant";
let age = 23;
let city = "Delhi";
let profession = "Software Engineer";
```

Managing multiple related variables becomes difficult.

With Object

```javascript
const employee = {
    name: "Nishant",
    age: 23,
    city: "Delhi",
    profession: "Software Engineer"
};
```

Everything related to one employee is stored together.

---

# Advantages of Objects

- Stores related data together.
- Uses meaningful keys.
- Easy to read and maintain.
- Easy to update and delete properties.
- Used heavily in APIs, React, and Node.js.
- Represents real-world entities.

---

# Real-Life Examples

## 👤 User Profile

```javascript
const user = {
    name: "Nishant",
    age: 23,
    email: "abc@gmail.com"
};
```

---

## 🚗 Car

```javascript
const car = {
    brand: "BMW",
    color: "Black",
    price: 5000000
};
```

---

## 🛒 Product

```javascript
const product = {
    id: 101,
    name: "Laptop",
    price: 65000,
    stock: true
};
```

---

# Object Syntax

```javascript
const objectName = {

    key1: value1,
    key2: value2

};
```

---

# Accessing Object Properties

There are two ways.

1. Dot Notation
2. Bracket Notation

---

# Dot Notation

Syntax

```javascript
object.property
```

Example

```javascript
const employee = {
    name: "Nishant",
    age: 23,
    city: "Delhi"
};

console.log(employee.name);
console.log(employee.age);
console.log(employee.city);
```

Output

```text
Nishant
23
Delhi
```

---

# Bracket Notation

Syntax

```javascript
object["property"]
```

Example

```javascript
console.log(employee["name"]);
console.log(employee["age"]);
console.log(employee["city"]);
```

Output

```text
Nishant
23
Delhi
```

---

# Dot vs Bracket Notation

| Dot Notation | Bracket Notation |
|--------------|------------------|
| Easier to write | Useful for dynamic keys |
| Uses `.` | Uses `[]` |
| `employee.name` | `employee["name"]` |

---

# When to Use Bracket Notation?

Suppose

```javascript
let key = "city";
```

Then

```javascript
console.log(employee[key]);
```

Output

```text
Delhi
```

Dot notation cannot do this.

---

# Updating Properties

Example

```javascript
const employee = {
    name: "Nishant",
    city: "Delhi"
};

employee.city = "Noida";

console.log(employee);
```

Output

```javascript
{
    name: "Nishant",
    city: "Noida"
}
```

---

# Adding New Properties

Example

```javascript
employee.profession = "Software Engineer";

console.log(employee);
```

Output

```javascript
{
    name: "Nishant",
    city: "Noida",
    profession: "Software Engineer"
}
```

---

# Deleting Properties

Example

```javascript
delete employee.city;

console.log(employee);
```

Output

```javascript
{
    name: "Nishant",
    profession: "Software Engineer"
}
```

---

# Objects Can Store Different Data Types

```javascript
const person = {

    name: "Nishant",

    age: 23,

    isStudent: false,

    salary: 50000,

    skills: ["Java","Spring","React"]

};

console.log(person);
```

Objects can contain

- String
- Number
- Boolean
- Array
- Function
- Another Object

---

# Nested Objects

Objects can contain another object.

Example

```javascript
const student = {

    name: "Nishant",

    address: {

        city: "Delhi",

        state: "Delhi"

    }

};

console.log(student.address.city);
```

Output

```text
Delhi
```

---

# Functions Inside Objects

Functions stored inside objects are called **Methods**.

Example

```javascript
const calculator = {

    add: function(a,b){

        return a+b;

    }

};

console.log(calculator.add(10,20));
```

Output

```text
30
```

---

# Method Shorthand (ES6)

Instead of

```javascript
const calculator = {

    add: function(a,b){

        return a+b;

    }

};
```

We can write

```javascript
const calculator = {

    add(a,b){

        return a+b;

    }

};
```

This is the modern syntax.

---

# The this Keyword

One of the most important JavaScript concepts.

`this` refers to the current object.

Example

```javascript
const employee = {

    name: "Nishant",

    greet(){

        console.log("Hello " + this.name);

    }

};

employee.greet();
```

Output

```text
Hello Nishant
```

---

# Why Use this?

Wrong

```javascript
const employee = {

    name: "Nishant",

    greet(){

        console.log(employee.name);

    }

};
```

This works but is not recommended because if the object name changes, the code breaks.

Correct

```javascript
this.name
```

---

# Dry Run

```javascript
employee.greet();
```

JavaScript sees

```javascript
this
```

which refers to

```javascript
employee
```

Therefore

```javascript
this.name
```

becomes

```javascript
employee.name
```

which is

```text
Nishant
```

---

# Common Mistakes

## Mistake 1

```javascript
console.log(employee.salary);
```

Output

```text
undefined
```

Reason

Property doesn't exist.

---

## Mistake 2

```javascript
employee["city"];
```

Wrong

```javascript
employee[city];
```

Unless `city` is a variable.

---

## Mistake 3

Using commas instead of colons.

Wrong

```javascript
const person = {

    name, "Nishant"

};
```

Correct

```javascript
const person = {

    name: "Nishant"

};
```

---

# Array vs Object

| Array | Object |
|--------|---------|
| Stores ordered values | Stores key-value pairs |
| Uses indexes | Uses keys |
| `arr[0]` | `obj.name` |
| Best for lists | Best for entities |

---

# Interview Questions

### What is an Object?

A collection of key-value pairs.

---

### Difference between Array and Object?

Array uses indexes.

Object uses keys.

---

### Difference between Dot and Bracket Notation?

Dot notation is simple.

Bracket notation is useful for dynamic keys.

---

### How do you update an object property?

```javascript
employee.city = "Noida";
```

---

### How do you add a new property?

```javascript
employee.profession = "Developer";
```

---

### How do you delete a property?

```javascript
delete employee.age;
```

---

### What is a Method?

A function inside an object.

---

### What does `this` refer to?

The current object.

---

### Can an Object contain another Object?

Yes.

This is called a Nested Object.

---

### Can an Object contain Arrays?

Yes.

Objects can store any data type.

---

# Best Practices

- Use meaningful property names.
- Prefer dot notation unless dynamic keys are required.
- Use `this` inside object methods.
- Keep related data inside one object.
- Use nested objects only when necessary.
- Prefer `const` for objects.

---

# Part 2 Summary

✅ What is an Object

✅ Why Objects are Needed

✅ Object Syntax

✅ Dot Notation

✅ Bracket Notation

✅ Update Properties

✅ Add Properties

✅ Delete Properties

✅ Nested Objects

✅ Methods

✅ Method Shorthand

✅ this Keyword

✅ Array vs Object








# 📘 JavaScript Day 4 Notes

# Array Higher-Order Methods (Part 3)

---

# What are Higher-Order Array Methods?

Higher-Order Array Methods are built-in methods that accept a **callback function** as an argument.

These methods make our code:

- Short
- Clean
- Easy to Read
- Easy to Maintain

The four most important methods are:

- forEach()
- map()
- filter()
- reduce()

These are used daily in **React**, **Node.js**, and technical interviews.

---

# Callback Function Revision

A callback function is simply a function passed as an argument to another function.

Example

```javascript
function greet(name){
    console.log("Hello " + name);
}

function process(callback){
    callback("Nishant");
}

process(greet);
```

Here,

`greet` is the callback function.

---

# forEach()

---

# What is forEach()?

`forEach()` executes a callback function once for every element of an array.

It is mainly used for:

- Printing values
- Updating UI
- Logging
- Performing actions

It **does not return a new array.**

---

# Syntax

```javascript
array.forEach(function(element){

});
```

Arrow Function

```javascript
array.forEach((element)=>{

});
```

---

# Example

```javascript
const languages = [
    "Java",
    "Python",
    "JavaScript",
    "C++"
];

languages.forEach((language)=>{
    console.log(language);
});
```

Output

```text
Java
Python
JavaScript
C++
```

---

# Parameters

```javascript
array.forEach((element,index,array)=>{

});
```

---

## element

Current value.

---

## index

Current index.

---

## array

Complete array.

Example

```javascript
languages.forEach((language,index,array)=>{

    console.log(index,language);

});
```

Output

```text
0 Java
1 Python
2 JavaScript
3 C++
```

---

# Return Value

```javascript
const result = languages.forEach(language=>language);

console.log(result);
```

Output

```text
undefined
```

Important

`forEach()` always returns

```text
undefined
```

---

# Can we use break or continue?

No.

```javascript
break
continue
```

cannot be used inside `forEach()`.

If you need them, use a normal `for` loop.

---

# map()

---

# What is map()?

`map()` creates a **new array** by transforming every element.

Original array never changes.

---

# Syntax

```javascript
const newArray = array.map((element)=>{

});
```

---

# Example

```javascript
const numbers = [1,2,3,4];

const doubled = numbers.map((num)=>{

    return num*2;

});

console.log(doubled);
```

Output

```text
[2,4,6,8]
```

---

# Short Arrow Function

```javascript
const doubled = numbers.map(num=>num*2);
```

---

# Original Array

```javascript
console.log(numbers);
```

Output

```text
[1,2,3,4]
```

Original array never changes.

---

# Dry Run

```text
1 → 2

2 → 4

3 → 6

4 → 8
```

Final

```text
[2,4,6,8]
```

---

# Common Mistake

Wrong

```javascript
numbers.map(num=>{

    num*2;

});
```

Output

```text
[undefined,undefined,undefined,undefined]
```

Reason

Forgot

```javascript
return
```

Correct

```javascript
numbers.map(num=>{

    return num*2;

});
```

or

```javascript
numbers.map(num=>num*2);
```

---

# Real-Life Example

Suppose prices are

```javascript
const prices = [100,200,300];
```

Add 18% GST

```javascript
const finalPrices = prices.map(price=>price*1.18);
```

Output

```text
[118,236,354]
```

---

# filter()

---

# What is filter()?

`filter()` creates a new array containing only those elements that satisfy a condition.

Unlike `map()`, it may return fewer elements than the original array.

---

# Syntax

```javascript
array.filter((element)=>{

});
```

---

# Example

```javascript
const numbers = [10,15,20,25,30];

const even = numbers.filter(num=>num%2===0);

console.log(even);
```

Output

```text
[10,20,30]
```

---

# Dry Run

```text
10 → true → Keep

15 → false → Remove

20 → true → Keep

25 → false → Remove

30 → true → Keep
```

Result

```text
[10,20,30]
```

---

# Rule

If callback returns

```text
true
```

Element stays.

If callback returns

```text
false
```

Element is removed.

---

# Example

```javascript
const ages = [12,18,21,15,30];

const adults = ages.filter(age=>age>=18);

console.log(adults);
```

Output

```text
[18,21,30]
```

---

# Common Mistake

Many beginners think

```javascript
filter()
```

returns

```text
true
false
true
```

Wrong.

It returns

```text
New Array
```

containing only matching elements.

---

# reduce()

---

# What is reduce()?

`reduce()` reduces the entire array into a **single value**.

That value may be

- Number
- String
- Object
- Array

Most commonly, it returns a number.

---

# Syntax

```javascript
array.reduce((accumulator,currentValue)=>{

},initialValue);
```

---

# Understanding the Accumulator

Accumulator stores the running result after every iteration.

---

# Example

```javascript
const numbers = [10,20,30,40];

const sum = numbers.reduce((acc,num)=>{

    return acc+num;

},0);

console.log(sum);
```

Output

```text
100
```

---

# Dry Run

Initial

```text
acc = 0
```

Iteration 1

```text
0 + 10

acc = 10
```

Iteration 2

```text
10 + 20

acc = 30
```

Iteration 3

```text
30 + 30

acc = 60
```

Iteration 4

```text
60 + 40

acc = 100
```

Final

```text
100
```

---

# Multiplication Example

```javascript
const numbers = [2,3,4];

const product = numbers.reduce((acc,num)=>acc*num,1);

console.log(product);
```

Output

```text
24
```

---

# Why Initial Value is Important?

Wrong

```javascript
[].reduce((a,b)=>a+b);
```

Output

```text
TypeError
```

Correct

```javascript
[].reduce((a,b)=>a+b,0);
```

Output

```text
0
```

Always provide an initial value.

---

# Comparison Table

| Method | Returns | Purpose |
|---------|----------|----------------|
| forEach() | undefined | Perform an action |
| map() | New Array | Transform elements |
| filter() | New Array | Keep matching elements |
| reduce() | Single Value | Combine all values |

---

# Common Mistakes

### forEach()

❌ Expecting a returned array.

---

### map()

❌ Forgetting `return`.

---

### filter()

❌ Thinking it returns `true` or `false`.

---

### reduce()

❌ Forgetting initial value.

---

# React Connection

React uses these methods everywhere.

```javascript
users.map(user=>...)
```

Render UI.

---

```javascript
products.filter(product=>product.price>1000)
```

Search and filtering.

---

```javascript
cart.reduce((sum,item)=>sum+item.price,0)
```

Shopping cart total.

---

# Interview Questions

### What is forEach()?

Executes a callback for every element.

Returns `undefined`.

---

### Difference between forEach() and map()?

forEach()

- Performs an action.

map()

- Creates a new array.

---

### Does map() modify the original array?

No.

---

### Difference between map() and filter()?

map()

Transforms data.

filter()

Selects data.

---

### What does filter() callback return?

Boolean value.

---

### What is an accumulator?

A variable that stores the running result in `reduce()`.

---

### Why should we provide an initial value in reduce()?

To avoid errors and define the starting value.

---

### Which method is most used in React?

`map()`

---

# Best Practices

- Use `forEach()` for actions.
- Use `map()` when transforming data.
- Use `filter()` when selecting data.
- Use `reduce()` when combining values.
- Always return a value inside `map()`.
- Always provide an initial value in `reduce()`.
- Use arrow functions for cleaner code.

---

# Part 3 Summary

✅ Callback Function

✅ Higher-Order Array Methods

✅ forEach()

✅ map()

✅ filter()

✅ reduce()

✅ React Connection

✅ Common Mistakes

✅ Comparison Table






# 📘 JavaScript Day 4 Notes

# Final Revision, Interview Questions & Cheat Sheet (Part 4)

---

# Arrays vs Objects

| Arrays | Objects |
|---------|----------|
| Store multiple values | Store key-value pairs |
| Access by Index | Access by Key |
| Ordered Collection | Unordered Collection |
| Example: `arr[0]` | Example: `obj.name` |

---

# Array Methods Cheat Sheet

| Method | Purpose | Returns | Changes Original Array |
|---------|----------|----------|------------------------|
| push() | Add at End | New Length | ✅ Yes |
| pop() | Remove Last | Removed Element | ✅ Yes |
| unshift() | Add at Beginning | New Length | ✅ Yes |
| shift() | Remove First | Removed Element | ✅ Yes |
| forEach() | Perform Action | `undefined` | ❌ No |
| map() | Transform Elements | New Array | ❌ No |
| filter() | Keep Matching Elements | New Array | ❌ No |
| reduce() | Reduce into One Value | Single Value | ❌ No |

---

# Memory Tricks

## Array Methods

```text
Beginning

⬅️ unshift() → Add

⬅️ shift() → Remove

---------------------------------

End

➡️ push() → Add

➡️ pop() → Remove
```

---

## Higher Order Functions

```text
forEach()

↓

Do Something

------------------------

map()

↓

Change Every Element

------------------------

filter()

↓

Keep Matching Elements

------------------------

reduce()

↓

Convert Everything Into One Value
```

---

# Choosing the Correct Method

Need to print values?

✅ forEach()

---

Need to create another array?

✅ map()

---

Need only matching values?

✅ filter()

---

Need total, maximum, average or single value?

✅ reduce()

---

# Real Life Examples

## Shopping Cart

```javascript
const prices = [1000,500,250];

const total = prices.reduce((sum,price)=>sum+price,0);
```

---

## Search Products

```javascript
const products = [
    "Laptop",
    "Mouse",
    "Keyboard"
];

const result = products.filter(product=>product.includes("Lap"));
```

---

## Convert Data

```javascript
const names = ["rahul","nishant"];

const upper = names.map(name=>name.toUpperCase());
```

---

## Print Products

```javascript
products.forEach(product=>{

    console.log(product);

});
```

---

# Common Mistakes

---

## Mistake 1

```javascript
const arr = [1,2,3];

arr.map(num=>{

    num*2;

});
```

Forgot

```javascript
return
```

---

## Mistake 2

```javascript
arr.filter(num=>{

    num>10;

});
```

Again forgot

```javascript
return
```

---

## Mistake 3

```javascript
[].reduce((a,b)=>a+b);
```

Produces

```text
TypeError
```

Always provide an initial value.

---

## Mistake 4

```javascript
console.log(arr[100]);
```

Returns

```text
undefined
```

Not an error.

---

## Mistake 5

```javascript
delete arr[0];
```

Don't use `delete` on arrays.

Prefer

```javascript
shift()

pop()

splice()
```

(delete on arrays leaves an empty slot instead of re-indexing.)

---

# Interview Questions

## Arrays

### What is an Array?

A special object used to store multiple values in a single variable.

---

### Why does Array indexing start from 0?

Because JavaScript uses zero-based indexing where the first element has an offset of 0 in memory.

---

### How do you access the last element?

```javascript
arr[arr.length-1]
```

---

### Difference between push() and pop()

push()

Adds at the end.

pop()

Removes from the end.

---

### Difference between shift() and unshift()

shift()

Removes first element.

unshift()

Adds first element.

---

### What does push() return?

New length.

---

### What does pop() return?

Removed element.

---

# Objects

### What is an Object?

A collection of key-value pairs.

---

### Difference between Arrays and Objects?

Arrays use indexes.

Objects use keys.

---

### Difference between Dot and Bracket Notation?

Dot

```javascript
employee.name
```

Bracket

```javascript
employee["name"]
```

Bracket notation is useful for dynamic property names.

---

### What is a Method?

A function stored inside an object.

---

### What does `this` refer to?

The current object.

---

# forEach()

### What is forEach()?

Executes a callback for every element.

---

### What does forEach() return?

```javascript
undefined
```

---

### Can we use break?

No.

---

### Can we use continue?

No.

---

# map()

### What is map()?

Creates a new transformed array.

---

### Does map() change the original array?

No.

---

### What happens if we forget return?

Array of

```text
undefined
```

---

# filter()

### What is filter()?

Creates a new array containing only matching elements.

---

### What should callback return?

Boolean

```javascript
true

false
```

---

### Does filter() modify the original array?

No.

---

# reduce()

### What is reduce()?

Combines all array elements into one value.

---

### What is Accumulator?

Running result after every iteration.

---

### Why should we provide initial value?

To avoid errors and define the starting value.

---

### What happens on an empty array without an initial value?

Throws

```text
TypeError
```

---

# Frequently Asked Coding Questions

Reverse an Array

Find Maximum

Find Minimum

Calculate Sum

Calculate Average

Remove Duplicates

Convert Strings to Uppercase

Find Even Numbers

Filter Adults

Shopping Cart Total

Count Occurrences

Flatten Arrays

These are all based on the methods you learned today.

---

# Best Practices

✅ Prefer `const` for arrays and objects.

---

✅ Use meaningful variable names.

---

✅ Use `map()` only when creating a new array.

---

✅ Use `filter()` only for selecting elements.

---

✅ Use `reduce()` for totals, averages, maximums, minimums, counts, and object transformations.

---

✅ Always provide an initial value in `reduce()`.

---

✅ Use arrow functions for simple callbacks.

---

✅ Don't mutate data unnecessarily.

---

# React Connection

React developers use these methods every day.

Rendering UI

```javascript
users.map(user=>...)
```

---

Filtering Products

```javascript
products.filter(product=>product.price>1000)
```

---

Shopping Cart

```javascript
cart.reduce((sum,item)=>sum+item.price,0)
```

---

Printing Logs

```javascript
orders.forEach(order=>console.log(order))
```

If you master these four methods, React becomes much easier.

---

# One Page Revision

## Arrays

- Collection of values
- Zero-based indexing
- Access using index
- Loop using `for`

---

## Objects

- Key-value pairs
- Dot notation
- Bracket notation
- Methods
- `this`

---

## push()

Add at end

Returns new length

---

## pop()

Remove last

Returns removed value

---

## shift()

Remove first

Returns removed value

---

## unshift()

Add first

Returns new length

---

## forEach()

Action

Returns `undefined`

---

## map()

Transforms every element

Returns new array

---

## filter()

Keeps matching elements

Returns new array

---

## reduce()

Combines everything into one value

Returns single value

---

# Day 4 Summary

Today you learned:

✅ Arrays

✅ Zero-Based Indexing

✅ Accessing & Updating Elements

✅ Array Traversal

✅ push()

✅ pop()

✅ shift()

✅ unshift()

✅ Objects

✅ Dot Notation

✅ Bracket Notation

✅ Adding Properties

✅ Updating Properties

✅ Deleting Properties

✅ Nested Objects

✅ Object Methods

✅ `this` Keyword

✅ Callback Functions (Revision)

✅ forEach()

✅ map()

✅ filter()

✅ reduce()

✅ Higher-Order Functions

✅ Real-Life Examples

✅ React Connection

✅ Interview Questions

✅ Best Practices

---

# 🎯 Day 4 Completion Status

```text
JavaScript Mastery Progress

✅ Day 1 - JavaScript Fundamentals
✅ Day 2 - Control Flow & Loops
✅ Day 3 - Functions
✅ Day 4 - Arrays & Objects

Overall Progress: 88%

Remaining:
🟨 Day 5
• DOM Manipulation
• Events
• ES6+ Features
• Promises
• Async/Await
• Fetch API
• Closures
• Modules
• Hoisting (Advanced)
• Mini Project
```

# ⭐ Congratulations!
