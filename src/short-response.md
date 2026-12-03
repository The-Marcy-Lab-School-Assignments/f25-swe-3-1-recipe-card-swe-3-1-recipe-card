# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
The difference between a `head` and a `body` tag is that the body tag is where the main content of the webpage ends up going like all the paragraphs, headings, links, footers, etc. A `head` tag is what does the inside work like linking stylesheets and javascript files to the html and making a title for the webpage.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**
We use semantic elements instead of div tags mainly for accessibility. They basically tell assistive technologies like screen readers "Hey, everything in this tag means a specific thing". For example, a div tag wouldn't give a screen reader information about the contents inside of it, but a header tag will tell you that the content inside may contain a logo, navbar, or title text. A main tag will tell you that everything in here is the main content of the webpage while a footer will tell you that the content will contain copyright informatioin or contact links.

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

.vegetables {
  color: green;
}

#favorite {
  font-style: bold;
}
```


## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**
The content are the elements inside of the box. Padding creates space inside of the box which we can use for creating distance between the content and the border. Border creates the actual box itself and we can manipulate that border by changing its color and size. Margin creates space outside of the box which can be used for spacing.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**
By default, CSS uses `content-box`, which means when you set a width on an element, that width only applies to the content itself, not any padding or border you add. So a div with `width: 300px` and `padding: 20px` actually renders at 340px wide, which makes layouts unpredictable once you start adding padding or borders. `box-sizing: border-box` fixes this by making the width you set the *total* width, padding and border included, so the box stays exactly the size you told it to be. It's included in almost every CSS reset because it makes sizing behave the way most people already expect it to, which saves you from a lot of confusing layout bugs down the road.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**
A `block` element takes up the full width available and always starts on a new line, like a `<div>` or `<p>`, and you can freely set its width, height, and margin. An `inline` element only takes up as much width as its content needs and sits right next to other elements on the same line, like a `<span>` or `<a>`, but it ignores width/height and top/bottom margin. `inline-block` is basically the best of both, it sits inline with other elements like `inline` does, but still lets you set width, height, and margin like `block` does. A good example is a row of nav links or buttons that you want sitting side by side but still need to give some padding and a fixed height to, `inline-block` lets you do both at once instead of fighting with `inline`'s size limitations.
