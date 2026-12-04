# 01. Introduction and CSS Syntax

## 1. What is CSS?

**CSS** stands for **Cascading Style Sheets**. It is used to style HTML documents. With CSS, you can control:
- Text color and font
- Backgrounds and borders
- Spacing and sizing
- Page layout
- Responsive design
- Transitions and animations

## 2. Basic CSS syntax

```css
p {
  color: blue;
  font-size: 18px;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#syntax)

## 3. Three ways to add CSS

### External CSS (recommended)
In HTML:
```html
<link rel="stylesheet" href="style.css">
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#syntax)

### Internal CSS
```html
<style>
  h1 {
    color: navy;
  }
</style>
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#syntax)

### Inline CSS
```html
<p style="color: green;">Hello!</p>
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#syntax)

## 4. CSS comments

```css
/* This is a CSS comment */
h1 {
  color: purple;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#syntax)

## 5. The cascade

When more than one CSS rule applies to an element, the browser considers origin, importance, specificity, and source order to determine the winning declaration.

## Good coding habits
- Prefer external stylesheets for normal projects.
- Use readable indentation.
- Choose meaningful class names.
- Keep related rules together.
- Avoid unnecessary repeated declarations.

## Extra Information

- Every paragraph (`<p>`) on the connected HTML page appears blue with a font size of 18 pixels.
  
  A CSS rule contains:
  - **Selector:** `p` — chooses the elements to style.
  - **Declaration block:** the content inside curly braces.
  - **Property:** `color`, `font-size`.
  - **Value:** `blue`, `18px`.
  - **Declaration:** a property-value pair ending in a semicolon.

- The browser loads styles from the external file named `style.css`, if the path is correct.
  
  Styles are stored in a separate file and can be reused across pages.

- The page's `h1` headings appear navy blue.

- The paragraph **Hello!** appears green.
  
  Inline styles are useful in limited cases but are usually harder to maintain.

- The page's `h1` headings appear purple. The comment is ignored by the browser.
