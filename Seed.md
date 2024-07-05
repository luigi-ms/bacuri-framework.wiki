# The Seed - the basic styles

## Introduction
Seed is a set of Sass classes that styles a few HTML components.
Some classes, like the layout related, only works for a specific tag

## Layout
The layout base is composed by a Navbar a Main container and a Footer container.
The Navbar is a 3-column grid container, all components related to navigation 
must go here

```html
<nav class="nav-bar">
  <span class="nav-title">NavBar</span>
</nav>
```

Both Main and Footer are flexbox containers, and its child fills the whole width. The main content must go inside the
Main tag, while Footer is for additional info.

```html
<main class="main-content">
  <h1 class="h1 centralized-text">Welcome!</h1>
</main>
<footer class="footer-section">
  <address></address>
</footer>
```
If a grid inside these are need, use the Section Grid, it is a 1 row with 6 columns max.
Each child of Section Grid must have a class informing how many columns it will occupy.
Remember: this class is meant for be child of Main or Footer

```html
<section class="grid-content">
  <span class="cols-1"></span> <!-- For 1 column only -->
  <span class="cols-6"></span> <!-- For 6 columns only -->
</section>
```

In a case where a component must occupy half of width, use the .half-width class.
```html
<p class="half-width">Ony half of it</p>
```

## Typography
The Seed by default has a sans-serif font named Lato, but the serif font Lora is available for
any occasion. Just call the class .serifed-text in any tag you need:

```html
<p class="serifed-class">Lora for classy times</p>
```

Other decoration classes are:

```html
<span class="lighter-text"> Lighter </span>
<span class="bolder-text"> Bolder </span>
<span class="italic-text"> Italic </span>
<span class="underlined-text"> Underlined </span>
```

When a long text is need, is recommended use the .long-text class, 
built for the Paragraph tag:

```html
<p class="long-text"></p>
```

## Blockquote

```html
<blockquote class="quote">
  <p class="quote-text">Patience you must have, my young Padawan.</p>
  <span class="quote-author">Master Yoda</span>
</blockquote>
```

## Lists
For unordered lists, use the .simple-list class:

```html
<ul class="simple-list">
  <span class="list-title">Simple List</span>
  <li class="list-item">List Item 1</li>
  <li class="list-item">List Item 2</li>
</ul>
```

And for ordered lists, use the .box-list class:
```html
<ol class="box-list">
  <span class="list-title">Box List</span>
  <li class="list-item">List Item 1</li>
  <li class="list-item">List Item 2</li>
</ol>
```

## Buttons
Create a button group with a fieldset. Since it is a flexbox and will be horizontal, 
there is the .vertical-group class for when a one is required.

```html
<fieldset class="button-group">
  <legend class="btn-group-title">Button Group</legend>
  <button class="button btn-primary">Primary</button>
  <button class="button btn-secondary">Secondary</button>
  <a class="button btn-link" href="#">Link</a>
</fieldset>
```

## Checkboxes

```html
<fieldset class="button-group vertical-group">
  <legend class="btn-group-title">Checkboxes</legend>
  <label class="btn-group-item" for="check01">
    <span class="text-label">Checkbox 01</span>
    <input class="checkbox" type="checkbox" id="check01" />
  </label>

  <label class="btn-group-item" for="check02">
    <span class="text-label">Checkbox 02</span>
    <input class="checkbox" type="checkbox" id="check02" />
  </label>
</fieldset>
```

## Radio Buttons

```html
<fieldset class="button-group radio-group">
  <legend class="btn-group-title">Radio Group 01</legend>
  <label class="btn-group-item" for="radio01">
    <span class="text-label">Radio Button 01</span>
    <input class="radio" type="radio" id="radio01" />
  </label>

  <label class="btn-group-item" for="radio02">
    <span class="text-label">Radio Button 02</span>
    <input class="radio" type="radio" id="radio02" />
  </label>
</fieldset>
```

## Switch button

```html
<fieldset class="button-group vertical-group">
  <label class="btn-group-item" for="switch01">
    <span class="text-label">Toggle Switch</span>
    <input class="switch" type="checkbox" id="switch01" />
  </label>
</fieldset>
```

## See also
- [[Pulp section|Pulp]]
- [Sass documentation](https://sass-lang.com/documentation/)
- [Semantic HTML](https://developer.mozilla.org/en-US/curriculum/core/semantic-html/)
