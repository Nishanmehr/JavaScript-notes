# 📘 JavaScript Day 3 Notes

# Functions

---

# What is a Function?

A Function is a reusable block of code that performs a specific task.

Instead of writing the same code multiple times, we write it once and call it whenever needed.

Example:

```javascript
function greet() {
    console.log("Hello");
}

greet();
```

---

# Advantages of Functions

- Code Reusability
- Easy Maintenance
- Less Repetition
- Better Readability
- Modular Programming
- Easier Debugging

---

# Function Declaration

A function created using the `function` keyword.

Syntax:

```javascript
function functionName() {

}
```

Example:

```javascript
function greet() {
    console.log("Hello");
}
```

---

# Function Calling (Invocation)

A function executes only when it is called.

Example:

```javascript
greet();
```

---

# Parameters

Parameters are variables declared in the function definition.

Example:

```javascript
function introduce(name, age) {

}
```

`name` and `age` are parameters.

---

# Arguments

Arguments are actual values passed while calling a function.

Example:

```javascript
introduce("Nishant", 23);
```

`"Nishant"` and `23` are arguments.

---

# Parameters vs Arguments

| Parameters | Arguments |
|------------|-----------|
| Variables in function definition | Values passed during function call |
| Declared in function | Passed while calling |

---

# Default Parameters

Used when no argument is provided.

Example:

```javascript
function greet(name = "Guest") {
    console.log(`Hello ${name}`);
}

greet();
```

Output:

```text
Hello Guest
```

---

# Return Statement

Returns a value from a function to the caller.

Example:

```javascript
function add(a, b) {
    return a + b;
}

let result = add(10, 20);

console.log(result);
```

Output:

```text
30
```

---

# console.log() vs return

## console.log()

- Prints output on the console.
- Mainly used for debugging.
- Does not return a value.

## return

- Sends a value back to the caller.
- Can be stored in a variable.
- Used in program logic.

---

# Important

If a function has no `return`, JavaScript automatically returns:

```javascript
undefined
```

---

# Function Expression

A function stored inside a variable.

Example:

```javascript
let greet = function () {
    console.log("Hello");
};

greet();
```

---

# Anonymous Function

A function without a name.

Example:

```javascript
let greet = function () {
    console.log("Hello");
};
```

---

# Named Function Expression

Example:

```javascript
let greet = function sayHello() {
    console.log("Hello");
};
```

---

# Arrow Function (ES6)

Shorter syntax for writing functions.

Example:

```javascript
const greet = () => {
    console.log("Hello");
};
```

---

# Arrow Function with Parameters

```javascript
const add = (a, b) => {
    return a + b;
};
```

---

# Short Arrow Function

If only one expression is returned:

```javascript
const add = (a, b) => a + b;
```

---

# Scope

Scope defines where a variable can be accessed.

Types:

- Global Scope
- Local (Function) Scope

---

# Global Scope

Variables declared outside functions.

Accessible from anywhere.

Example:

```javascript
let company = "Google";

function show() {
    console.log(company);
}
```

---

# Local Scope

Variables declared inside a function.

Accessible only inside that function.

Example:

```javascript
function demo() {
    let salary = 50000;
    console.log(salary);
}
```

---

# Variable Shadowing

A local variable with the same name as a global variable hides the global variable inside its scope.

Example:

```javascript
let name = "Nishant";

function show() {
    let name = "Rahul";
    console.log(name);
}

show();

console.log(name);
```

Output:

```text
Rahul
Nishant
```

---

# Hoisting

Hoisting is JavaScript's behavior of processing declarations before execution.

---

# var Hoisting

```javascript
console.log(a);

var a = 10;
```

Output:

```text
undefined
```

---

# let Hoisting

```javascript
console.log(age);

let age = 20;
```

Output:

```text
ReferenceError
```

---

# const Hoisting

```javascript
console.log(pi);

const pi = 3.14;
```

Output:

```text
ReferenceError
```

---

# Function Declaration Hoisting

```javascript
greet();

function greet() {
    console.log("Hello");
}
```

Works because function declarations are fully hoisted.

---

# Function Expression Hoisting

```javascript
greet();

let greet = function () {
    console.log("Hello");
};
```

Produces `ReferenceError`.

---

# Callback Function

A function passed as an argument to another function.

Example:

```javascript
function greet(name) {
    console.log("Hello " + name);
}

function processUser(callback) {
    callback("Nishant");
}

processUser(greet);
```

---

# Higher-Order Function (HOF)

A function that:

- accepts another function as a parameter, or
- returns another function.

Example:

```javascript
function calculate(a, b, operation) {
    return operation(a, b);
}
```

---

# Function Reference vs Function Execution

## Function Reference

```javascript
greet
```

Passes the function itself.

---

## Function Execution

```javascript
greet()
```

Calls the function immediately.

---

# Built-in Higher-Order Functions

- map()
- filter()
- reduce()
- forEach()
- sort()

---

# Interview Questions

### What is a Function?

A reusable block of code that performs a specific task.

---

### Difference between Parameters and Arguments?

Parameters are variables in the function definition.

Arguments are actual values passed while calling.

---

### Difference between console.log() and return?

`console.log()` prints output.

`return` sends a value back.

---

### Difference between Function Declaration and Function Expression?

Function Declaration:
- Fully hoisted.
- Can be called before declaration.

Function Expression:
- Stored in a variable.
- Cannot be called before initialization.

---

### What is an Arrow Function?

A shorter syntax for writing functions introduced in ES6.

---

### Difference between Global Scope and Local Scope?

Global variables are accessible everywhere.

Local variables are accessible only inside the function where they are declared.

---

### What is Hoisting?

JavaScript processes declarations before execution.

---

### Why does `var` print `undefined` but `let` throws an error?

`var` is initialized with `undefined`.

`let` and `const` stay in the Temporal Dead Zone (TDZ) until their declaration is reached.

---

### What is a Callback Function?

A function passed as an argument to another function.

---

### What is a Higher-Order Function?

A function that accepts another function or returns another function.

---

# Best Practices

- Use meaningful function names.
- Prefer `const` for arrow functions.
- Use `return` when a value needs to be reused.
- Avoid unnecessary global variables.
- Use template literals instead of string concatenation.
- Prefer arrow functions for simple callbacks.
- Keep functions small and focused on one task.

---

# Day 3 Summary

✅ Function Declaration

✅ Function Calling

✅ Parameters

✅ Arguments

✅ Default Parameters

✅ Return Statement

✅ Function Expression

✅ Anonymous Function

✅ Arrow Function

✅ Global Scope

✅ Local Scope

✅ Variable Shadowing

✅ Hoisting

✅ Callback Functions

✅ Higher-Order Functions

You are now ready to learn **Arrays & Objects**, which are the foundation of data manipulation in JavaScript and are heavily used in React, Node.js, and modern web development.
