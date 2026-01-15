# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**

The `<head>` contains the hidden information for the browser and search engines, while the `<body>` contains the visible elements of the webpage.

### Head: 
The contents are the document's configuration and resources, things like `<title>`, `<link>`, and the different **metadata**

### Body: 
The contents are the **visuals displayed** to the user in the **web browser**; all of the **elements** shown are made and positioned here.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**

You should use **semantic elements** and not `<div>` tags to make the code more **readable and accessible**. Semantic elements help in understanding the **webpage structure**, allowing people to know a tag's purpose by their label. 

## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:
1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css
ul {
background-color: yellow;
}

#favorite {
 font-weight: bold;
}

.vegetables {
 Color: green;
}

```


## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**

### Content: 
This is the **innermost** part of the **CSS** box, containing the actual **content**, such as text, images, or other media.

### Padding:
 This layer comes after the content and provides **space** between the content and the border, acting as a **background**. 

### Border:
 This layer comes after the padding, and it controls the **style** of the **edge** of a box and visually separates the box.

### Margin:
 The **outermost** layer is the margin, which is meant to create **space** between one **element to another**.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**

`box-sizing: border-box` solves the problem of how the width of a **webpage layout** is calculated differently by default (`Padding` and `Border` width are added to the `Content` width, making it bigger than it is supposed to be.) The code allows the layout to **matches** how you think it’ll be.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**

### Display: block
Content takes up the **full width** available, and `respects` width, height, and other properties.

### Display: inline
**Stretches** the content only as wide as it is, **flows** with text, while **ignoring** width, height, and other properties.

### Display: inline-block
**Elements** will sit next to each other, but allow you to **set** width, height, and elements will sit next to each other **properties**.

#### Example: 
You might use this for when you want to show many links sitting next to each other on the same line while using **specific** `padding`, `width`, and `height` to look good.
