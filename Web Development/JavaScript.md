# JavaScript

JavaScript is a scripting or programming language for adding functionality to websites

```js
console.log("Hello, World!");
```

Comments in JavaScript are the same as C

```js
//  Single-line comment

/* 
    Multi-line comment
*/
```

## JavaScript vs Java

JavaScript **is NOT** Java; [see here](http://javascriptisnotjava.com/)

Java is general purpose and has many use cases, JavaScript is mainly used for web development

## Linking to a website

We can link a JavaScript file similarly to a CSS file:

```html
<!-- for CSS -->
<link src="style.css">

<!-- for JavaScript -->
<script src="script.js"></script>
```

It is advised to include the script tag **at the end** of the `<head>` tag. This is to ensure the DOM (Document Object Model) is created before the script is loaded.

## Variables

JavaScript is a **dynamically typed** language - you don't have to declare data types

You can declare a variable with 3 different keywords:

- `const` - used to declare **constant (unchanging)** variables; values must be assigned at creation
- `let` - used to declare variables that can change values; only introduced **after 2015**
- `var` - used to declare variables that can change values

**NOTE:** `var` variables have **function scope**; `let` variables have **block scope**; These changes were introduced to prevent very common bugs from scoping

## Functions

Functions are blocks of code designed to solve a certain task.

You can declare a function as such:

```js
function func_name(parameters, ...) {
    // enter code

    return value;
}
```

Functions can be used to repeat code execution without copying the code multiple times, making implementation more efficient.

To declare a function, first use the `function` keyword, followed by the function's name and brackets `()`. You can include *parameters* in between the brackets. The function body starts and ends with curly braces `{}`:

```js
function print_name(name) {
    console.log("Hello " + name);
}

print_name("Joshua");
print_name("Goon");
print_name("Him");
print_name("david");
```

### Arrow functions

Arrow functions work the same as regular functions only they can be declared in one line.

You also don't need the `function` keyword when declaring arrow functions.

```js
const add = (a, b) => a + b;

console.log(add(9, 10));
```

## Using the DOM

-- TODO

## Timers

We can create a timer in JavaScript using the `setInterval()` function.

```js
var name = setInterval();
```

## Event-driven programming

**Events** allow us to respond to user actions, like clicking a button or pressing a key.

Using the `addEventListener` member function of document objects allows us to programming functionality when a certain event is triggered.

For example, this script listens for the `'submit'` event after the form is submitted:

```js
document.getElementById('userForm').addEventListener('submit', function(event) {
  event.preventDefault(); // Prevent form from submitting
  const username = document.getElementById('username').value;
  const feedback = document.getElementById('feedback');
  //trim is used below to remove empty spaces from both string ends
  if (username.trim() == '') {
    feedback.textContent = 'Please enter a valid username.';
  } else {
    feedback.textContent = `Welcome, ${username}!`;
  }
});
```

## Literals

**Literals** are fixed values in source code, like numbers and strings, that aren't variable.

Literals include the following:

- Numbers (integers, decimal, hexadecimal numbers)
- Characters
- Strings (single, double quotes)
- Boolean (true or false)

## Regular Expression

**Regular expression (regex)** is a pattern used to **match, search, and manipulate text**. It is like a rule for checking text.

Common symbols for regular expressions are:

- `.` = any character
- `\d` = any digit (0-9)
- `\w` = any word character (a-z, A-Z, 0-9, _)
- `\s` = any whitespace (space, tab)
- `^` = start of string
- `$` = end of string
- `+` = one or more
- `{n, }` = minimum n times
- `{, n}` = maximum n times

For example, here is a regular expression for ensuring there is at least 5 or more characters in a string:

```js
regex = /^.{5,}$/;
```
