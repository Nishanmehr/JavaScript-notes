# 📘 JavaScript Day 2 Notes

# Control Flow & Loops

---

# What is Control Flow?

Control Flow determines the order in which JavaScript executes code.

Normally, JavaScript executes code from top to bottom.

Control flow allows us to change that order using conditions and loops.

Examples:

- Login Authentication
- ATM Withdrawal
- Grade Calculation
- Menu Selection

---

# if Statement

Executes a block of code only when the condition is true.

## Syntax

```javascript
if (condition) {
    // code
}
```

Example:

```javascript
let age = 20;

if (age >= 18) {
    console.log("Eligible to Vote");
}
```

---

# if...else

Used when there are two possible outcomes.

## Syntax

```javascript
if (condition) {

} else {

}
```

Example:

```javascript
let age = 16;

if (age >= 18) {
    console.log("Adult");
} else {
    console.log("Minor");
}
```

---

# else if Ladder

Used when multiple conditions need to be checked.

Example:

```javascript
let marks = 82;

if (marks >= 90) {
    console.log("Grade A");
}
else if (marks >= 75) {
    console.log("Grade B");
}
else if (marks >= 50) {
    console.log("Grade C");
}
else {
    console.log("Fail");
}
```

### Important

JavaScript checks conditions from **top to bottom**.

Once a condition becomes true, the remaining conditions are skipped.

Always place the most specific condition first.

---

# Nested if

An `if` statement inside another `if` statement.

Example:

```javascript
let age = 20;
let hasLicense = true;

if (age >= 18) {

    if (hasLicense) {
        console.log("Can Drive");
    }

}
```

---

# switch Statement

Used when comparing one value against multiple fixed values.

## Syntax

```javascript
switch(expression){

case value:

break;

default:

}
```

Example:

```javascript
let day = 2;

switch(day){

case 1:
console.log("Monday");
break;

case 2:
console.log("Tuesday");
break;

case 3:
console.log("Wednesday");
break;

default:
console.log("Invalid Day");

}
```

---

# break in switch

Stops execution after a matching case.

Without `break`, JavaScript continues executing the following cases.

This is called **Fall Through**.

---

# default

Executed when no case matches.

Example:

```javascript
default:
console.log("Invalid Option");
```

---

# if vs switch

## Use if

- Range checking
- Complex conditions
- Multiple expressions

Example:

```javascript
marks >= 90

age >= 18

salary > 50000
```

---

## Use switch

- Exact values
- Menu selection
- Months
- Days
- Roles

---

# Loops

Loops repeat a block of code until a condition becomes false.

Types of loops:

- for
- while
- do...while

---

# for Loop

Best when the number of iterations is known.

## Syntax

```javascript
for(initialization; condition; update){

}
```

Example:

```javascript
for(let i = 1; i <= 5; i++){

    console.log(i);

}
```

Output

```text
1
2
3
4
5
```

---

## Components of for Loop

### Initialization

Runs only once.

```javascript
let i = 1;
```

---

### Condition

Checked before every iteration.

If true → loop executes.

If false → loop stops.

---

### Update

Runs after every iteration.

```javascript
i++
```

---

# Reverse Loop

```javascript
for(let i = 10; i >= 1; i--){

    console.log(i);

}
```

---

# Infinite Loop

A loop that never stops.

Example:

```javascript
for(;;){

}
```

Avoid unless intentionally required.

---

# while Loop

Used when the number of iterations is unknown.

## Syntax

```javascript
while(condition){

}
```

Example:

```javascript
let i = 1;

while(i <= 5){

    console.log(i);

    i++;

}
```

---

# Common Mistake

Forgetting to update the loop variable.

Wrong:

```javascript
let i = 1;

while(i <= 5){

    console.log(i);

}
```

This creates an infinite loop.

---

# do...while Loop

Executes the code **at least once**.

## Syntax

```javascript
do{

}while(condition);
```

Example:

```javascript
let i = 1;

do{

    console.log(i);

    i++;

}while(i <= 5);
```

---

# Difference Between while and do...while

## while

Checks the condition first.

If false, the loop never executes.

---

## do...while

Executes once before checking the condition.

Even if the condition is false, the loop runs one time.

---

# break Statement

Terminates the loop immediately.

Example:

```javascript
for(let i = 1; i <= 10; i++){

    if(i == 5){

        break;

    }

    console.log(i);

}
```

Output

```text
1
2
3
4
```

---

# continue Statement

Skips the current iteration and continues with the next one.

Example:

```javascript
for(let i = 1; i <= 5; i++){

    if(i == 3){

        continue;

    }

    console.log(i);

}
```

Output

```text
1
2
4
5
```

---

# break vs continue

## break

Stops the entire loop.

---

## continue

Skips only the current iteration.

The loop continues with the next iteration.

---

# Nested Loops

A loop inside another loop.

Example:

```javascript
for(let i = 1; i <= 3; i++){

    for(let j = 1; j <= 2; j++){

        console.log(i, j);

    }

}
```

Common uses:

- Pattern Printing
- Matrices
- Tables
- Grid-based problems

---

# Real-World Examples

## Login System

```javascript
if(username === "admin" && password === "12345"){

    console.log("Login Successful");

}
```

---

## Grade Calculator

Uses `else if` ladder.

---

## ATM Withdrawal

Checks balance before allowing withdrawal.

---

# Important Interview Questions

### What is Control Flow?

Execution of code based on conditions.

---

### Difference between if and switch?

**if**

- Range checking
- Multiple conditions

**switch**

- Exact values

---

### Difference between for and while?

**for**

Known number of iterations.

**while**

Unknown number of iterations.

---

### Difference between while and do...while?

**while**

Checks condition first.

**do...while**

Executes once before checking.

---

### Difference between break and continue?

**break**

Terminates the loop.

**continue**

Skips the current iteration.

---

### What is an Infinite Loop?

A loop that never terminates because the condition always remains true.

---

### What is Fall Through?

When `break` is omitted in a `switch`, execution continues into the next case.

---

# Best Practices

- Use `if` for ranges and complex conditions.
- Use `switch` for exact values.
- Use `for` when iterations are known.
- Use `while` when iterations are unknown.
- Use `do...while` when the loop must execute at least once.
- Always update the loop variable.
- Avoid unnecessary nested loops.
- Use meaningful variable names.

---

# Day 2 Summary

✅ Control Flow

✅ if Statement

✅ if...else

✅ else if Ladder

✅ Nested if

✅ switch Statement

✅ for Loop

✅ while Loop

✅ do...while Loop

✅ break

✅ continue

✅ Nested Loops

You are now ready to learn **Functions**, one of the most important concepts in JavaScript and the foundation for React, Node.js, and modern web development.
