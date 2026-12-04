# 02. CSS Selectors and Specificity

## 1. What is a selector?

A selector chooses which HTML elements a CSS rule will style.

## 2. Basic selectors

```css
* {
  box-sizing: border-box;
}

p {
  color: #333;
}

.card {
  padding: 20px;
}

#main-title {
  color: navy;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#selectors)

## 3. Grouping and combinators

```css
h1, h2, h3 {
  font-family: Arial, sans-serif;
}

article p {
  line-height: 1.6;
}

.menu > li {
  list-style: none;
}

h2 + p {
  margin-top: 0;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#selectors)

## 4. Attribute selectors

```css
input[type="email"] {
  border-color: teal;
}

a[target="_blank"] {
  text-decoration: underline;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#selectors)

## 5. Pseudo-classes

Pseudo-classes select elements in a particular state or position.

```css
a:hover {
  color: crimson;
}

input:focus {
  outline: 2px solid royalblue;
}

li:first-child {
  font-weight: bold;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#selectors)

## 6. Pseudo-elements

Pseudo-elements style a specific part of an element.

```css
p::first-letter {
  font-size: 2em;
}

.note::before {
  content: "Note: ";
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#selectors)

## 7. Specificity

Specificity is the selector weight used when competing declarations have the same cascade origin and importance.

A simplified comparison:
1. ID selectors
2. Class, attribute, and pseudo-class selectors
3. Type and pseudo-element selectors

Inline styles have a higher priority than normal selector rules. If specificity is equal, the later rule generally wins.

## Good coding habits
- Prefer classes for reusable styling.
- Keep selectors simple.
- Avoid unnecessary ID selectors for styling.
- Do not use `!important` as a routine solution.
- Remember that specificity is only one part of the cascade.

## Extra Information

- All elements use the border-box sizing model. Paragraphs become dark gray, elements with the `card` class receive 20 pixels of padding, and the element with ID `main-title` becomes navy blue.
  
  | Selector | Selects |
  |---|---|
  | `*` | All elements |
  | `p` | All paragraph elements |
  | `.card` | Elements with class card |
  | `#main-title` | Element with that ID |

- All h1, h2, and h3 headings use Arial when available. Paragraphs inside articles have a line height of 1.6. Direct list items inside .menu lose their bullets, and a paragraph immediately after an h2 has no top margin.
  
  - Space: descendant selector.
  - `>`: direct child.
  - `+`: next sibling.
  - `~`: following siblings.

- Email input fields get teal borders. Links that open in a new tab are underlined.

- A link turns crimson when the pointer is over it. A focused input gets a blue outline. The first list item appears bold.

- The first letter of each paragraph appears larger. Elements with the `note` class display **Note:** before their content.
