# 📘 JavaScript Day 6 Notes

# DOM (Document Object Model)

---

# What is DOM?

DOM stands for **Document Object Model**.

It is a programming interface provided by the browser that represents an HTML document as a **tree of objects**.

JavaScript uses the DOM to:

- Read HTML
- Modify HTML
- Modify CSS
- Handle User Events
- Create New Elements
- Remove Existing Elements

Without DOM, JavaScript cannot interact with a webpage.

---

# Real-Life Example

Imagine your webpage is a house.

- HTML → Structure of the house 🏠
- CSS → Paint & Decoration 🎨
- JavaScript → Person controlling the house 👨‍🔧

DOM is the **map of the house** that JavaScript uses to find and modify different rooms.

---

# How DOM Works?

When the browser loads an HTML page:

1. Reads the HTML file.
2. Converts HTML into a tree structure.
3. Creates an object for every HTML element.
4. JavaScript interacts with these objects.

---

# DOM Tree

Example HTML

```html
<!DOCTYPE html>

<html>

<head>
    <title>DOM</title>
</head>

<body>

    <h1>Hello</h1>

    <p>Welcome</p>

</body>

</html>
```

Browser creates:

```text
Document
│
└── html
    │
    ├── head
    │      │
    │      └── title
    │
    └── body
           │
           ├── h1
           │
           └── p
```

This structure is called the **DOM Tree**.

---

# What is a Node?

Every item inside the DOM Tree is called a **Node**.

Examples

```html
<h1>Hello</h1>
```

`h1` is a Node.

```html
<p>Welcome</p>
```

`p` is also a Node.

Even the entire document is a node.

---

# document Object

The browser provides a global object called:

```javascript
document
```

It represents the entire webpage.

Everything starts from this object.

---

# Printing the Entire Document

```javascript
console.log(document);
```

Output

```text
#document
```

Expand it in DevTools to see the complete HTML tree.

---

# document.title

Returns the page title.

HTML

```html
<title>My Website</title>
```

JavaScript

```javascript
console.log(document.title);
```

Output

```text
My Website
```

Changing Title

```javascript
document.title = "JavaScript DOM";
```

The browser tab title changes immediately.

---

# document.body

Returns the complete body element.

```javascript
console.log(document.body);
```

Output

```html
<body>

...

</body>
```

---

# document.head

Returns the head element.

```javascript
console.log(document.head);
```

---

# document.URL

Returns the current page URL.

```javascript
console.log(document.URL);
```

Output

```text
http://127.0.0.1:5500/index.html
```

---

# HTML vs DOM

| HTML | DOM |
|------|-----|
| Static Markup | Live Object |
| Written by Developer | Created by Browser |
| Cannot Change Itself | JavaScript Can Modify It |

---

# What are DOM Selectors?

DOM Selectors are methods used to locate HTML elements.

Without selecting an element, JavaScript cannot modify it.

---

# Sample HTML

```html
<!DOCTYPE html>

<html>

<body>

<h1 id="heading">Welcome</h1>

<p class="text">Paragraph 1</p>

<p class="text">Paragraph 2</p>

<button id="btn">Click Me</button>

</body>

</html>
```

---

# getElementById()

Selects one element using its **id**.

Syntax

```javascript
document.getElementById("idName");
```

Example

```javascript
const heading = document.getElementById("heading");

console.log(heading);
```

Output

```html
<h1 id="heading">Welcome</h1>
```

Access Text

```javascript
console.log(heading.textContent);
```

Output

```text
Welcome
```

---

# getElementsByClassName()

Selects all elements having the same class.

Returns an **HTMLCollection**.

Syntax

```javascript
document.getElementsByClassName("className");
```

Example

```javascript
const paragraphs = document.getElementsByClassName("text");

console.log(paragraphs);
```

Output

```text
HTMLCollection(2)
```

Access First Element

```javascript
console.log(paragraphs[0]);
```

Loop

```javascript
for(let i=0;i<paragraphs.length;i++){

    console.log(paragraphs[i]);

}
```

---

# getElementsByTagName()

Selects all elements of a specific HTML tag.

Returns an **HTMLCollection**.

Syntax

```javascript
document.getElementsByTagName("tagName");
```

Example

```javascript
const allParagraphs = document.getElementsByTagName("p");

console.log(allParagraphs);
```

Output

```text
HTMLCollection(2)
```

---

# querySelector()

Returns the **first matching element**.

Uses CSS Selectors.

Syntax

```javascript
document.querySelector(selector);
```

Select by ID

```javascript
const heading = document.querySelector("#heading");
```

Select by Class

```javascript
const paragraph = document.querySelector(".text");
```

Select by Tag

```javascript
const heading = document.querySelector("h1");
```

Nested Selector

```javascript
document.querySelector(".container p");
```

---

# querySelectorAll()

Returns **all matching elements**.

Returns a **NodeList**.

Syntax

```javascript
document.querySelectorAll(selector);
```

Example

```javascript
const paragraphs = document.querySelectorAll(".text");

console.log(paragraphs);
```

Output

```text
NodeList(2)
```

Loop

```javascript
paragraphs.forEach((para)=>{

    console.log(para);

});
```

---

# HTMLCollection vs NodeList

| HTMLCollection | NodeList |
|----------------|----------|
| Returned by getElementsBy... | Returned by querySelectorAll() |
| Live Collection | Static Collection |
| Array-like | Array-like |
| Doesn't support map() | Doesn't support map() |
| Usually doesn't support forEach() | Supports forEach() |

---

# Which Selector Should You Use?

| Situation | Method |
|-----------|--------|
| Select by ID | getElementById() |
| Select first matching element | querySelector() |
| Select multiple elements | querySelectorAll() |
| Select by Class | querySelector() / querySelectorAll() |
| Select by Tag | querySelector() / getElementsByTagName() |

---

# Common Mistakes

❌ Wrong

```javascript
document.getElementById("#heading");
```

✅ Correct

```javascript
document.getElementById("heading");
```

---

❌ Wrong

```javascript
document.querySelector("heading");
```

✅ Correct

```javascript
document.querySelector("#heading");
```

---

❌ Wrong

```javascript
const p = document.querySelector(".text");

console.log(p[0]);
```

`querySelector()` returns only one element.

---

❌ Wrong

```javascript
const p = document.querySelectorAll(".text");

console.log(p.textContent);
```

`querySelectorAll()` returns a NodeList.

Correct

```javascript
console.log(p[0].textContent);
```

---

# Interview Questions

### What is DOM?

DOM is a tree-like object representation of an HTML document created by the browser.

---

### Is HTML and DOM the same?

No.

HTML is a markup language.

DOM is an object representation of HTML.

---

### What is a Node?

Every object inside the DOM Tree is called a Node.

---

### Difference between getElementById() and querySelector()?

`getElementById()` selects an element by ID only.

`querySelector()` uses CSS selectors and returns the first matching element.

---

### Difference between querySelector() and querySelectorAll()?

`querySelector()` returns one element.

`querySelectorAll()` returns a NodeList of all matching elements.

---

### Difference between HTMLCollection and NodeList?

HTMLCollection is returned by `getElementsBy...`.

NodeList is returned by `querySelectorAll()`.

NodeList supports `forEach()`.

---

# Best Practices

- Prefer `querySelector()` and `querySelectorAll()` in modern JavaScript.
- Use meaningful IDs and class names.
- Always check if an element exists before manipulating it.
- Keep JavaScript separate from HTML.

---

# Part 1 Summary

✅ DOM Introduction

✅ DOM Tree

✅ Node

✅ document Object

✅ document.title

✅ document.body

✅ document.head

✅ document.URL

✅ HTML vs DOM

✅ getElementById()

✅ getElementsByClassName()

✅ getElementsByTagName()

✅ querySelector()

✅ querySelectorAll()




# 📘 JavaScript Day 6 Notes

# DOM Manipulation

---

# What is DOM Manipulation?

DOM Manipulation means changing the content, style, attributes, or structure of a webpage using JavaScript.

Using DOM Manipulation, we can:

- Change Text
- Change HTML
- Change CSS
- Add Classes
- Remove Classes
- Hide Elements
- Show Elements
- Update Existing Elements

Almost every modern website uses DOM Manipulation.

---

# Sample HTML

```html
<!DOCTYPE html>

<html>

<body>

<h1 id="heading">Welcome</h1>

<p id="para">
I am learning JavaScript.
</p>

<button id="btn">
Click
</button>

</body>

</html>
```

---

# innerHTML

Returns or changes the HTML inside an element.

Syntax

```javascript
element.innerHTML
```

Example

```javascript
const heading = document.getElementById("heading");

console.log(heading.innerHTML);
```

Output

```text
Welcome
```

Changing HTML

```javascript
heading.innerHTML = "<b>Hello Nishant</b>";
```

Output

```html
<b>Hello Nishant</b>
```

HTML tags are rendered by the browser.

---

# innerText

Returns or changes only the visible text.

Syntax

```javascript
element.innerText
```

Example

```javascript
heading.innerText = "Frontend Developer";
```

Output

```text
Frontend Developer
```

If you write

```javascript
heading.innerText = "<h2>Hello</h2>";
```

Output

```text
<h2>Hello</h2>
```

It treats HTML as plain text.

---

# textContent

Returns or changes all text inside an element.

It also includes hidden text.

Syntax

```javascript
element.textContent
```

Example

```javascript
heading.textContent = "Learning DOM";
```

---

# Difference Between innerHTML, innerText and textContent

| innerHTML | innerText | textContent |
|------------|-----------|-------------|
| Returns HTML | Returns Visible Text | Returns Complete Text |
| Supports HTML Tags | Doesn't Support HTML | Doesn't Support HTML |
| Includes Hidden Content | No | Yes |

---

# When to Use?

Need HTML?

```javascript
innerHTML
```

Need only visible text?

```javascript
innerText
```

Need all text?

```javascript
textContent
```

---

# Changing CSS using style

JavaScript can directly modify CSS.

Example

```javascript
heading.style.color = "red";
```

---

# Change Font Size

```javascript
heading.style.fontSize = "40px";
```

---

# Change Background

```javascript
heading.style.backgroundColor = "yellow";
```

---

# Padding

```javascript
heading.style.padding = "20px";
```

---

# Border

```javascript
heading.style.border = "2px solid black";
```

---

# Border Radius

```javascript
heading.style.borderRadius = "10px";
```

---

# Multiple Styles

```javascript
heading.style.color = "white";

heading.style.backgroundColor = "blue";

heading.style.padding = "20px";

heading.style.fontSize = "40px";

heading.style.borderRadius = "10px";
```

---

# CSS Property Naming Rule

CSS

```css
background-color
```

JavaScript

```javascript
backgroundColor
```

CSS

```css
font-size
```

JavaScript

```javascript
fontSize
```

Rule

Remove `-` and capitalize the next word.

This is called **camelCase**.

---

# className

Returns or changes the class name of an element.

Example

```javascript
console.log(heading.className);
```

Output

```text
title
```

Change Class

```javascript
heading.className = "active";
```

⚠️ It replaces all previous classes.

---

# classList

Modern way of handling classes.

---

# classList.add()

Adds a new class.

```javascript
heading.classList.add("active");
```

---

# classList.remove()

Removes an existing class.

```javascript
heading.classList.remove("active");
```

---

# classList.toggle()

Adds the class if it doesn't exist.

Removes the class if it already exists.

```javascript
heading.classList.toggle("dark");
```

Very useful for:

- Dark Mode
- Sidebar
- Navigation Menu
- Theme Switching

---

# classList.contains()

Checks whether a class exists.

```javascript
heading.classList.contains("active");
```

Output

```text
true
```

or

```text
false
```

---

# Difference Between className and classList

| className | classList |
|------------|-----------|
| Replaces all classes | Works with individual classes |
| Older Approach | Modern Approach |
| Less Flexible | More Flexible |

---

# Practical Example

HTML

```html
<h1 id="heading">
Hello
</h1>
```

JavaScript

```javascript
const heading = document.getElementById("heading");

heading.innerText = "Hello Nishant";

heading.style.color = "blue";

heading.style.fontSize = "45px";

heading.style.backgroundColor = "yellow";

heading.classList.add("active");
```

---

# Common Mistakes

❌ Wrong

```javascript
heading.style.font-size = "40px";
```

✅ Correct

```javascript
heading.style.fontSize = "40px";
```

---

❌ Wrong

```javascript
heading.innerText = "<b>Hello</b>";
```

Output

```text
<b>Hello</b>
```

---

✅ Correct

```javascript
heading.innerHTML = "<b>Hello</b>";
```

Output

**Hello** (Bold)

---

❌ Wrong

```javascript
heading.className = "red";
```

This removes previous classes.

---

✅ Better

```javascript
heading.classList.add("red");
```

---

❌ Wrong

```javascript
heading.innerHTML = "<h1>Hello</h1>";
```

This creates nested heading tags.

Better

```javascript
heading.innerHTML = "Hello";
```

or

```javascript
heading.outerHTML = "<h2>Hello</h2>";
```

---

# Interview Questions

### What is DOM Manipulation?

Changing HTML, CSS or content of a webpage using JavaScript.

---

### Difference between innerHTML and innerText?

`innerHTML` supports HTML tags.

`innerText` treats everything as plain text.

---

### Difference between innerText and textContent?

`innerText` returns only visible text.

`textContent` returns all text including hidden text.

---

### Why do we use camelCase in JavaScript styles?

Because JavaScript property names cannot contain `-`.

---

### Difference between className and classList?

`className` replaces the entire class attribute.

`classList` allows adding, removing, toggling and checking individual classes.

---

### What does toggle() do?

If the class exists → removes it.

If the class doesn't exist → adds it.

---

# Best Practices

- Prefer `classList` over `className`.
- Use `textContent` for plain text.
- Use `innerHTML` only when inserting HTML.
- Use camelCase for CSS properties.
- Avoid excessive inline styles; prefer CSS classes.

---

# Part 2 Summary

✅ DOM Manipulation

✅ innerHTML

✅ innerText

✅ textContent

✅ Difference Between innerHTML, innerText & textContent

✅ style Property

✅ CSS camelCase

✅ className

✅ classList.add()

✅ classList.remove()

✅ classList.toggle()

✅ classList.contains()

✅ HTMLCollection vs NodeList




# 📘 JavaScript Day 6 Notes

# DOM Attributes & Dynamic Element Creation

---

# What are Attributes?

Attributes provide additional information about HTML elements.

Examples

```html
<a href="https://google.com">Google</a>

<img src="image.jpg" alt="Nature">

<input type="text" placeholder="Enter Name">
```

Here,

- href
- src
- alt
- type
- placeholder

are attributes.

JavaScript can:

- Read Attributes
- Update Attributes
- Add New Attributes
- Remove Attributes

---

# Sample HTML

```html
<!DOCTYPE html>

<html>

<body>

<a id="link" href="https://google.com">
Google
</a>

<img
id="image"
src="nature.jpg"
alt="Nature">

</body>

</html>
```

---

# getAttribute()

Returns the value of an attribute.

Syntax

```javascript
element.getAttribute("attributeName");
```

Example

```javascript
const link = document.getElementById("link");

console.log(link.getAttribute("href"));
```

Output

```text
https://google.com
```

---

Another Example

```javascript
const image = document.getElementById("image");

console.log(image.getAttribute("alt"));
```

Output

```text
Nature
```

---

# setAttribute()

Adds a new attribute or updates an existing attribute.

Syntax

```javascript
element.setAttribute(name, value);
```

Example

```javascript
link.setAttribute("href", "https://github.com");
```

Now the link opens GitHub.

---

Add New Attribute

```javascript
link.setAttribute("title", "Visit GitHub");
```

HTML becomes

```html
<a
href="https://github.com"
title="Visit GitHub">

Google

</a>
```

---

# removeAttribute()

Removes an attribute.

Example

```javascript
link.removeAttribute("href");
```

Now the link is no longer clickable.

---

# hasAttribute()

Checks whether an attribute exists.

Example

```javascript
console.log(link.hasAttribute("href"));
```

Output

```text
true
```

After removing

```text
false
```

---

# Attribute vs Property

Example

```html
<input
id="username"
value="Nishant">
```

HTML Attribute

```javascript
input.getAttribute("value");
```

JavaScript Property

```javascript
input.value;
```

Both are similar initially, but after user interaction they can behave differently.

---

# createElement()

Creates a new HTML element.

Syntax

```javascript
document.createElement("tagName");
```

Example

```javascript
const heading = document.createElement("h1");
```

At this stage, the element exists only in memory.

It is **not visible** on the webpage.

---

# Add Text to New Element

```javascript
heading.innerText = "Hello JavaScript";
```

---

# appendChild()

Adds an element at the end of another element.

Syntax

```javascript
parent.appendChild(child);
```

Example

```javascript
document.body.appendChild(heading);
```

Now the heading appears on the webpage.

---

Complete Example

```javascript
const heading = document.createElement("h1");

heading.innerText = "Welcome";

document.body.appendChild(heading);
```

---

# prepend()

Adds an element at the beginning.

Example

```javascript
const p = document.createElement("p");

p.innerText = "I am First";

document.body.prepend(p);
```

Output

```html
<p>I am First</p>

<h1>Welcome</h1>
```

---

# before()

Inserts an element before another element.

HTML

```html
<h1 id="heading">
Welcome
</h1>
```

JavaScript

```javascript
const h2 = document.createElement("h2");

h2.innerText = "Frontend";

const heading = document.getElementById("heading");

heading.before(h2);
```

Output

```html
<h2>Frontend</h2>

<h1>Welcome</h1>
```

---

# after()

Inserts an element after another element.

```javascript
heading.after(h2);
```

Output

```html
<h1>Welcome</h1>

<h2>Frontend</h2>
```

---

# remove()

Deletes an element from the DOM.

Example

```javascript
heading.remove();
```

The element disappears from the webpage.

---

# appendChild() vs append()

## appendChild()

- Accepts only Nodes
- Returns the appended node
- Older method

Example

```javascript
document.body.appendChild(heading);
```

---

## append()

- Accepts Nodes and Strings
- Can append multiple values
- Modern method

Example

```javascript
document.body.append("Hello");

document.body.append(document.createElement("hr"));
```

---

# createElement() vs createAttribute()

| createElement() | createAttribute() |
|-----------------|-------------------|
| Creates an HTML Element | Creates an HTML Attribute |
| Frequently Used | Rarely Used |

Example

```javascript
document.createElement("h1");
```

Creates

```html
<h1></h1>
```

Example

```javascript
document.createAttribute("title");
```

Creates

```html
title=""
```

---

# Real-Life Example

Creating a Todo Item

```javascript
const li = document.createElement("li");

li.innerText = "Buy Milk";

document.querySelector("ul").appendChild(li);
```

---

Creating a Card

```javascript
const card = document.createElement("div");

card.classList.add("card");

document.body.appendChild(card);
```

---

Creating a Button

```javascript
const btn = document.createElement("button");

btn.innerText = "Login";

document.body.appendChild(btn);
```

---

# Common Mistakes

❌ Wrong

```javascript
const p = document.createAttribute("p");
```

✅ Correct

```javascript
const p = document.createElement("p");
```

---

❌ Wrong

```javascript
element.getAttribute(href);
```

✅ Correct

```javascript
element.getAttribute("href");
```

---

❌ Wrong

```javascript
element.setAttribute("href");
```

Missing value.

✅ Correct

```javascript
element.setAttribute("href", "https://github.com");
```

---

❌ Wrong

```javascript
const h1 = document.createElement("h1");
```

Many beginners think this automatically appears on the page.

It doesn't.

You must append it.

```javascript
document.body.appendChild(h1);
```

---

# Interview Questions

### What is an Attribute?

Additional information attached to an HTML element.

---

### Difference between getAttribute() and setAttribute()?

`getAttribute()` reads an attribute.

`setAttribute()` creates or updates an attribute.

---

### Difference between appendChild() and prepend()?

`appendChild()` inserts at the end.

`prepend()` inserts at the beginning.

---

### Difference between before() and after()?

`before()` inserts before an element.

`after()` inserts after an element.

---

### Difference between appendChild() and append()?

`appendChild()` accepts only Nodes.

`append()` accepts Nodes and Strings.

---

### Does createElement() add an element to the webpage?

No.

It creates the element in memory only.

Use `appendChild()`, `append()`, or `prepend()` to display it.

---

### Which method removes an element?

```javascript
remove();
```

---

# Best Practices

- Prefer `setAttribute()` over `createAttribute()`.
- Always append newly created elements.
- Use meaningful IDs and class names.
- Remove unused elements to keep the DOM clean.
- Use `append()` when adding both text and elements.

---

# Part 3 Summary

✅ Attributes

✅ getAttribute()

✅ setAttribute()

✅ removeAttribute()

✅ hasAttribute()

✅ Attribute vs Property

✅ createElement()

✅ appendChild()

✅ append()

✅ prepend()

✅ before()

✅ after()

✅ remove()

✅ createElement() vs createAttribute()




# 📘 JavaScript Day 6 Notes

# Event Handling

---

# What is an Event?

An **Event** is any action performed by the user or browser.

Examples

- Mouse Click
- Double Click
- Keyboard Press
- Mouse Hover
- Form Submit
- Page Load
- Scroll

JavaScript listens to these events and executes code.

---

# Real-Life Example

Think of a doorbell.

- User presses the bell → Event
- Bell rings → JavaScript executes a function

---

# Sample HTML

```html
<!DOCTYPE html>

<html>

<body>

<h1 id="heading">
Welcome
</h1>

<button id="btn">
Click Me
</button>

<input
id="name"
placeholder="Enter Name">

<script src="script.js"></script>

</body>

</html>
```

---

# Ways to Handle Events

There are three ways to handle events.

1. Inline Events
2. onclick Property
3. addEventListener() ⭐ (Recommended)

---

# 1. Inline Events

HTML

```html
<button onclick="showMessage()">

Click Me

</button>
```

JavaScript

```javascript
function showMessage(){

    alert("Hello");

}
```

### Problems

- Mixes HTML and JavaScript
- Difficult to maintain
- Not used in professional projects

---

# 2. onclick Property

Example

```javascript
const btn = document.getElementById("btn");

btn.onclick = function(){

    console.log("Button Clicked");

};
```

Works correctly.

But only **one** function can be attached.

Example

```javascript
btn.onclick = function(){

    console.log("First");

};

btn.onclick = function(){

    console.log("Second");

};
```

Output

```text
Second
```

The second function replaces the first.

---

# 3. addEventListener()

The modern and most recommended way.

Syntax

```javascript
element.addEventListener("event", callback);
```

Example

```javascript
const btn = document.getElementById("btn");

btn.addEventListener("click", function(){

    console.log("Button Clicked");

});
```

Arrow Function

```javascript
btn.addEventListener("click", ()=>{

    console.log("Clicked");

});
```

---

# Why addEventListener()?

Allows multiple event listeners.

Example

```javascript
btn.addEventListener("click", ()=>{

    console.log("First");

});

btn.addEventListener("click", ()=>{

    console.log("Second");

});
```

Output

```text
First

Second
```

Unlike `onclick`, both execute.

---

# Mouse Events

---

## click

Runs when the user clicks.

```javascript
btn.addEventListener("click", ()=>{

    console.log("Clicked");

});
```

---

## dblclick

Runs when the user double-clicks.

```javascript
btn.addEventListener("dblclick", ()=>{

    console.log("Double Click");

});
```

---

## mouseover

Runs when the mouse enters an element.

```javascript
btn.addEventListener("mouseover", ()=>{

    console.log("Mouse Entered");

});
```

---

## mouseout

Runs when the mouse leaves an element.

```javascript
btn.addEventListener("mouseout", ()=>{

    console.log("Mouse Left");

});
```

---

# Keyboard Events

---

## keydown

Runs when a key is pressed.

```javascript
const input = document.getElementById("name");

input.addEventListener("keydown", ()=>{

    console.log("Key Down");

});
```

---

## keyup

Runs when the key is released.

```javascript
input.addEventListener("keyup", ()=>{

    console.log("Key Up");

});
```

---

# Event Object

Whenever an event occurs, JavaScript automatically creates an **Event Object**.

Usually named

```javascript
e
```

or

```javascript
event
```

Example

```javascript
btn.addEventListener("click",(e)=>{

    console.log(e);

});
```

Output

```text
MouseEvent {...}
```

---

# event.target

Returns the element that triggered the event.

Example

```javascript
btn.addEventListener("click",(e)=>{

    console.log(e.target);

});
```

Output

```html
<button>Click Me</button>
```

---

# event.type

Returns the event name.

```javascript
btn.addEventListener("click",(e)=>{

    console.log(e.type);

});
```

Output

```text
click
```

---

# event.target.innerText

```javascript
btn.addEventListener("click",(e)=>{

    console.log(e.target.innerText);

});
```

Output

```text
Click Me
```

---

# event.target.value

Used mainly with input fields.

```javascript
const input = document.getElementById("name");

input.addEventListener("keyup",(e)=>{

    console.log(e.target.value);

});
```

Typing

```text
Nishant
```

Console Output

```text
N

Ni

Nis

Nish

Nisha

Nishan

Nishant
```

---

# Changing Text on Click

```javascript
const heading = document.getElementById("heading");

const btn = document.getElementById("btn");

btn.addEventListener("click",()=>{

    heading.innerText = "Welcome Nishant";

});
```

---

# Changing CSS on Click

```javascript
btn.addEventListener("click",()=>{

    heading.style.color = "blue";

    heading.style.backgroundColor = "yellow";

});
```

---

# Toggle Dark Mode

```javascript
btn.addEventListener("click",()=>{

    document.body.classList.toggle("dark");

});
```

One of the most common interview examples.

---

# onclick vs addEventListener()

| onclick | addEventListener() |
|----------|--------------------|
| Supports One Handler | Supports Multiple Handlers |
| Older Method | Modern Method |
| Replaces Previous Handler | Keeps Previous Handlers |

---

# Common Mistakes

❌ Wrong

```javascript
btn.addEventListener(click,function(){

});
```

✅ Correct

```javascript
btn.addEventListener("click",function(){

});
```

---

❌ Wrong

```javascript
btn.addEventListener("click",show());
```

`show()` executes immediately.

✅ Correct

```javascript
btn.addEventListener("click",show);
```

---

❌ Wrong

```javascript
btn.addEventListener("Click",()=>{

});
```

Event names are lowercase.

✅ Correct

```javascript
btn.addEventListener("click",()=>{

});
```

---

❌ Wrong

```javascript
console.log(target.value);
```

✅ Correct

```javascript
console.log(e.target.value);
```

---

# Interview Questions

### What is an Event?

An action performed by the user or browser.

---

### Difference between onclick and addEventListener()?

`onclick` supports only one handler.

`addEventListener()` supports multiple handlers.

---

### What is the Event Object?

An object automatically created by JavaScript containing information about the event.

---

### What does event.target return?

The element that triggered the event.

---

### What does event.type return?

The event name.

Example

```text
click
```

---

### Which method is recommended for handling events?

```javascript
addEventListener()
```

---

# Best Practices

- Always use `addEventListener()`.
- Keep event names lowercase.
- Prefer Arrow Functions for simple callbacks.
- Use `event.target` instead of hardcoding elements when possible.
- Avoid Inline Events in production code.
- Remove unnecessary event listeners when no longer needed.

---

# Day 6 Summary

✅ DOM Introduction

✅ DOM Tree

✅ document Object

✅ HTML vs DOM

✅ DOM Selectors

- getElementById()
- getElementsByClassName()
- getElementsByTagName()
- querySelector()
- querySelectorAll()

✅ DOM Manipulation

- innerHTML
- innerText
- textContent
- style
- className
- classList

✅ Attributes

- getAttribute()
- setAttribute()
- removeAttribute()
- hasAttribute()

✅ Dynamic Elements

- createElement()
- appendChild()
- append()
- prepend()
- before()
- after()
- remove()

✅ Event Handling

- onclick
- addEventListener()
- Mouse Events
- Keyboard Events
- Event Object
- event.target
- event.type
- event.target.value

---

# 🎯 Day 6 Completed

You have now completed **Core DOM**.

You can now:

- Select HTML Elements
- Change HTML Content
- Change CSS
- Add or Remove Classes
- Handle User Events
- Create Dynamic Elements
- Build Interactive Web Pages

These concepts are the foundation of **React, Angular, Vue, and modern Frontend Development**.

---

# 📊 Overall JavaScript Progress

✅ Core JavaScript — 100%

✅ Arrays & Objects — 100%

✅ Functions — 100%

✅ DOM — 100%

🟡 Advanced JavaScript (ES6+, Async JavaScript, Promises, Fetch API, Closures, etc.) — Pending

**Overall Course Progress:** **70% Complete** 🚀
