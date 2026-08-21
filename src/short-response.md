# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons. Your responses will be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content.

## Question 1: Loading JavaScript

Examine the HTML code below:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Button Clicker</title>
    <link rel="stylesheet" href="style.css" />
    <script src="index.js"></script>
  </head>
  <body>
    <h1>Button Clicker</h1>
    <button id="my-button">Click Me!</button>
  </body>
</html>
```

In the `index.js` file, they have the code:

```js
document.querySelector("#my-button").style.color = "red";
```

But an error is thrown.

1. What is the error (be specific)?
2. Why does this error occur?
3. What can be done to fix it?

**Your Answer:**

1. The error identified in the **JavaScript** code above is a **TypeError**. To be more specific, the exact error you would get would be visible when inspecting the HTML and viewing the console, and you will see `TypeError: Cannot read properties of null (reading 'style')`.

2. This error occurs because of the `<script>` tag being inside of the `<head>` element and **JavaScript** tries to use a value that does not exist yet, so it essentially executes code **before** the browser is able to load in the head.

3. To fix this is actually very simple, you simply would just have to remove/cut `<script src="index.js"></script>` out of the `<head>` and replace/paste it at the bottom of the `<body>`, heres an example of how this would look-

### Syntax example

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Button Clicker</title>
    <link rel="stylesheet" href="style.css" />
    <!-- Previous location of `<script>` element-->
  </head>
  <body>
    <h1>Button Clicker</h1>
    <button id="my-button">Click Me!</button>
    <script src="index.js"></script>
    <!--new fixed location of `<script>` element in line 62-->
  </body>
</html>
```

## Question 2: event.target vs event.currentTarget

Consider this HTML:

```html
<div id="button-container">
  <button>Click Me</button>
</div>
```

And this JavaScript:

```js
const div = document.querySelector("#button-container");
div.addEventListener("click", (event) => {
  console.log(event.target);
  console.log(event.currentTarget);
});
```

When a user clicks the button, both `event.target` and `event.currentTarget` are logged. Explain what each property represents in this scenario and why they might be different.

**Your Answer:**

When the user clicks the button, `event.target` refers to the actual button that was pressed, here because it refers to the `<button>` because that is the element that is actually being clicked.

`event.currentTarget` represents the `div id="button-container"`. This is logged onto the console because the event listener was attached to the div.

Both `event.target` and `event.currentTarget` are different because they each serve a different purpose. Event bubbling is the reason why both are logged to the console. Event bubbling happens because when an event is taking place in an element, it doesn't just run directly on the element, it actually travels up through the **DOM**. Below I will make a small diagram to represent how this process happens.

### DOM Diagram Breakdown

```
Document
  html
    head
    body
      div#button-container
        button (click begins here on the button, and event travels UP to div)
```

## Question 3: Creating Elements Dynamically

Look at the JavaScript code below that is attempting to create a product card dynamically and add it to the body.

```js
const product = {
  name: "iPhone 17",
  price: 1099.99,
  img: "./images/iphone17.png",
};

/* Desired structure: 
<div>
  <img src="./images/iphone17.png">
  <h3>iPhone 17</h3>
  <p>$1099.99</p>
</div>
*/

const productCard = document.createElement("div");
const productImage = document.createElement("img");
const productName = document.createElement("h3");
const productPrice = document.createElement("p");

productImage.src = product.img;
productName.textContent = product.name;
productPrice.textContent = `$${product.price}`;

document.body.append(productCard);
```

However, when the page loads and the code is executed, the user isn't able to see the image, product name or product price. What is the issue with this code?

**Your Answer:**

The reason users aren't able to see the image, product name, or product price when the page loads is because at the bottom of the code, `productImage`, `productName`, and `productPrice` aren't being appended.

In order to fix this issue, the user would just have to append those newly created elements below `document.body.append(productCard);` like shown below-

### Syntax resolve

```js
productCard.append(productImage);
productCard.append(productName);
productCard.append(productPrice);
```

## Question 4: Event Delegation and event.target.closest()

Consider this HTML:

```html
<ul id="todo-list">
  <li id="todo-1">
    <p class="description">Walk the dog</p>
    <p class="is-complete">✅</p>
  </li>
  <li id="todo-2">
    <p class="description">Take out the trash</p>
    <p class="is-complete">❌</p>
  </li>
  <li id="todo-3">
    <p class="description">Wash the dishes</p>
    <p class="is-complete">❌</p>
  </li>
</ul>
```

And this JavaScript:

```js
const todoList = document.querySelector("#todo-list");
todoList.addEventListener("click", (event) => {
  const clickedLi = event.target.closest("li");

  if (!clickedLi) return;

  clickedLi.querySelector(".is-complete").textContent = "✅";
});
```

1. What is the name for this approach to event handling? What is the alternative and why is this approach better?
2. Explain what the `event.target.closest('li')` method does and why it is essential to this approach.

**Your Answer:**

1. The name for this approach to event handling is called **event delegation**. Event delegation is when a parent element handles events for its child elements, using `event.target` to determine which element the event is happening for. An alternative for this would be adding `addEventListener()` to every individual child element, so if we had 100 child elements we would basically have to repeat this same process of adding that event listener to all 100 of those elements. This is why event delegation is a better approach, because it automatically does that for us when it bubbles up through elements.

2. The method `event.target.closest('li')` starts at the element that was clicked and travels up the DOM until it finds the closest/nearest ancestor that matches the selector, until it finds `li`. This is essential to this approach because it is useful for finding a parent container from a child element when it is clicked.

## Question 5: NodeList

Do some independent learning and reading about the `querySelectorAll()` method. Then, answer these questions:

1. What is the difference between `querySelectorAll()` and `querySelector()`. Give an example of when you would use `querySelectorAll()`.
2. What is the difference between a `NodeList` and an array? Why is it important to know this difference?

**Your Answer:**
