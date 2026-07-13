# 📘 JavaScript Day 1 Notes

# JavaScript Fundamentals

## What is JavaScript?

JavaScript is a high-level, interpreted programming language used to make web pages interactive.

It allows us to:
- Handle user interactions
- Update page content dynamically
- Validate forms
- Create animations
- Communicate with servers
- Build web, mobile, desktop, and backend applications

---

# Why JavaScript?

HTML → Structure

CSS → Styling

JavaScript → Functionality & Behavior

Example:
- HTML creates a button.
- CSS styles the button.
- JavaScript defines what happens when the button is clicked.

---

# Where Can JavaScript Run?

JavaScript is **not limited to browsers**.

It can run in:

- Browsers (Chrome, Firefox, Edge)
- Backend using Node.js
- Mobile Apps (React Native)
- Desktop Apps (Electron)
- Games
- APIs
- Automation Scripts

---

# JavaScript Engine

A JavaScript Engine reads and executes JavaScript code.

Examples:
- Chrome → V8
- Firefox → SpiderMonkey
- Safari → JavaScriptCore

---

# Client-side vs Server-side JavaScript

## Client-side

Runs inside the browser.

Examples:
- Form validation
- Animations
- DOM Manipulation

## Server-side

Runs on the server using Node.js.

Examples:
- Authentication
- Database operations
- REST APIs

---

# Ways to Add JavaScript

## 1. Inline

```html
<button onclick="alert('Hello')">Click</button>
```

Used only for very small examples.

---

## 2. Internal

```html
<script>
console.log("Hello");
</script>
```

Used for small projects.

---

## 3. External (Recommended)

```html
<script src="script.js"></script>
```

Benefits:
- Cleaner code
- Reusable
- Easy maintenance
- Industry standard

---

# Console Methods

## console.log()

Prints normal output.

```javascript
console.log("Hello");
```

---

## console.error()

Prints an error message.

```javascript
console.error("Error");
```

---

## console.warn()

Prints a warning.

```javascript
console.warn("Warning");
```

---

## console.table()

Displays objects or arrays in table format.

```javascript
console.table(student);
```

---

## console.clear()

Clears the console.

```javascript
console.clear();
```

---

# Comments

## Single Line

```javascript
// This is a comment
```

---

## Multi Line

```javascript
/*
Multiple
Line
Comment
*/
```

Comments improve readability and documentation.

---

# Variables

Variables store data.

```javascript
let name = "Nishant";
```

Keywords:

```javascript
var
let
const
```

---

## let

Value can change.

```javascript
let age = 23;

age = 24;
```

---

## const

Value cannot be reassigned.

```javascript
const country = "India";
```

---

## var

Old way of declaring variables.

Avoid using it in modern JavaScript.

---

# Best Practice

Use:

- const by default
- let when value changes
- Avoid var

---

# Variable Naming Rules

✅ Can contain:
- Letters
- Numbers (not first)
- _
- $

❌ Cannot:
- Start with numbers
- Contain spaces
- Use reserved keywords

Example:

```javascript
let firstName;
let phoneNumber;
let userAge;
```

JavaScript uses **camelCase**.

---

# Data Types

JavaScript has **8 data types**.

## Primitive

- String
- Number
- Boolean
- Undefined
- Null
- BigInt
- Symbol

## Non-Primitive

- Object

---

## String

```javascript
let name = "Nishant";
```

---

## Number

```javascript
let age = 23;
```

---

## Boolean

```javascript
let isLoggedIn = true;
```

---

## Undefined

```javascript
let score;
```

Output:

```text
undefined
```

---

## Null

```javascript
let city = null;
```

Represents an intentionally empty value.

---

## BigInt

```javascript
let num = 12345678901234567890n;
```

---

## Symbol

```javascript
let id = Symbol("id");
```

Unique primitive value.

---

## Object

```javascript
let student = {
  name: "Nishant",
  age: 23
};
```

Stores multiple related values.

---

# typeof Operator

Used to check the data type.

```javascript
typeof value
```

Examples:

```javascript
typeof "Hello"      // string
typeof 100          // number
typeof true         // boolean
typeof undefined    // undefined
typeof 10n          // bigint
typeof Symbol()     // symbol
typeof {}           // object
typeof []           // object
typeof null         // object (historical bug)
```

---

# Operators

## Arithmetic

```javascript
+
-
*
/
%
**
```

Example:

```javascript
10 + 5
10 % 3
2 ** 3
```

---

## Assignment

```javascript
=
+=
-=
*=
/=
```

Example:

```javascript
score += 5;
```

---

## Comparison

```javascript
==
===
!=
>
<
>=
<=
```

---

### ==

Checks only value.

```javascript
5 == "5"
```

Returns:

```text
true
```

---

### ===

Checks value and data type.

```javascript
5 === "5"
```

Returns:

```text
false
```

Always prefer `===`.

---

# Logical Operators

## AND

```javascript
&&
```

Both conditions must be true.

---

## OR

```javascript
||
```

At least one condition must be true.

---

## NOT

```javascript
!
```

Reverses a boolean value.

---

# Increment

```javascript
x++
++x
```

Postfix:

Use first, increment later.

Prefix:

Increment first, use later.

---

# Decrement

```javascript
x--
--x
```

---

# Ternary Operator

Short form of if...else.

Syntax:

```javascript
condition ? value1 : value2;
```

Example:

```javascript
let age = 20;

console.log(age >= 18 ? "Adult" : "Minor");
```

---
---

# Type Conversion (Type Casting)

Type Conversion means converting one data type into another.

Example:

```javascript
let age = "23";

age = Number(age);

console.log(age);
```

Output:

```text
23
```

---

# Types of Type Conversion

There are two types:

1. Implicit Type Conversion (Automatic)
2. Explicit Type Conversion (Manual)

---

# Implicit Type Conversion (Type Coercion)

JavaScript automatically converts data types when required.

Example:

```javascript
console.log("5" + 5);
```

Output:

```text
55
```

Reason:

The `+` operator performs string concatenation if one operand is a string.

---

Example:

```javascript
console.log("10" - 5);
```

Output:

```text
5
```

Reason:

The `-` operator converts strings into numbers before performing subtraction.

---

Examples:

```javascript
console.log("20" * 2); // 40

console.log("20" / 2); // 10

console.log("20" % 3); // 2
```

---

# Important Rule

Only the `+` operator performs string concatenation.

Other arithmetic operators (`-`, `*`, `/`, `%`) convert strings into numbers.

---

# Explicit Type Conversion

The programmer manually converts data types.

JavaScript provides built-in functions.

---

## Number()

Converts a value into Number.

```javascript
Number("100")
```

Output:

```text
100
```

Invalid conversion:

```javascript
Number("Hello")
```

Output:

```text
NaN
```

---

## NaN

NaN means:

```text
Not a Number
```

It represents an invalid numeric conversion.

Example:

```javascript
Number("JavaScript")
```

Output:

```text
NaN
```

---

## String()

Converts any value into String.

```javascript
String(25)
```

Output:

```text
"25"
```

---

## Boolean()

Converts values into Boolean.

Examples:

```javascript
Boolean(1)
```

Output:

```text
true
```

```javascript
Boolean(0)
```

Output:

```text
false
```

```javascript
Boolean("Hello")
```

Output:

```text
true
```

```javascript
Boolean("")
```

Output:

```text
false
```

---

# Truthy and Falsy Values

Every value in JavaScript behaves as either **Truthy** or **Falsy**.

---

## Falsy Values

These values behave like `false`:

```javascript
false

0

""

null

undefined

NaN
```

---

## Truthy Values

Everything else is Truthy.

Examples:

```javascript
"Hello"

1

-5

[]

{}

"0"

true
```

> Interview Tip:
>
> `"0"` (string) is Truthy.
>
> `0` (number) is Falsy.

---

# Template Literals

Template Literals are strings enclosed in **backticks (` `)**.

They support:

- Variable interpolation
- Expressions
- Multi-line strings

---

## Without Template Literals

```javascript
let name = "Nishant";

console.log("Hello " + name);
```

---

## With Template Literals

```javascript
let name = "Nishant";

console.log(`Hello ${name}`);
```

Output:

```text
Hello Nishant
```

---

# String Interpolation

Variables and expressions are inserted using `${}`.

Example:

```javascript
let a = 10;
let b = 20;

console.log(`Sum = ${a + b}`);
```

Output:

```text
Sum = 30
```

---

# Multi-line Strings

```javascript
let message = `Hello

Welcome

JavaScript`;
```

No need to use `\n`.

---

# Advantages of Template Literals

- Easier to read
- Cleaner code
- Supports expressions
- Supports multi-line strings
- Preferred in modern JavaScript

---

# Common Interview Questions

### What is Type Conversion?

Converting one data type into another.

---

### Difference between Implicit and Explicit Type Conversion?

**Implicit**

- Done automatically by JavaScript.

**Explicit**

- Done manually using functions like `Number()`, `String()`, and `Boolean()`.

---

### Why does `"5" + 5` return `"55"`?

Because `+` performs string concatenation when one operand is a string.

---

### What is NaN?

NaN stands for **Not a Number**.

---

### Difference between `0` and `"0"`?

- `0` → Falsy
- `"0"` → Truthy

---

### What are Template Literals?

Strings written using backticks that support interpolation and multi-line text.

---

### What is String Interpolation?

Using `${}` to insert variables or expressions inside a template literal.

---

# Best Practices

- Prefer explicit type conversion over relying on automatic coercion.
- Use `===` instead of `==`.
- Use template literals instead of string concatenation.
- Be careful with Truthy and Falsy values in conditions.
- 
# Important Interview Questions

1. Difference between `let`, `const`, and `var`.
2. Difference between `==` and `===`.
3. Why does `typeof null` return `"object"`?
4. Difference between `undefined` and `null`.
5. What is a variable?
6. What are primitive data types?
7. Difference between prefix and postfix increment.
8. Difference between `&&` and `||`.
9. Why is External JavaScript preferred?
10. Why should we prefer `const` over `let`?

---

# Best Practices

- Use `const` by default.
- Use `let` only when values change.
- Avoid `var`.
- Use meaningful variable names.
- Follow camelCase naming.
- Prefer `===` over `==`.
- Comment only when it adds value.
- Keep HTML, CSS, and JavaScript in separate files.

---

# Day 1 Summary

✅ JavaScript Introduction

✅ JavaScript Engine

✅ Browser vs Node.js

✅ Ways to Add JavaScript

✅ Console Methods

✅ Comments

✅ Variables

✅ Variable Naming Rules

✅ Data Types

✅ typeof

✅ Operators

You are now ready to learn **Type Conversion**, **Template Literals**, and then move to **Day 2 (Control Flow & Loops)**.
