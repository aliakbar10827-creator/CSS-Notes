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

A CSS rule contains:
- **Selector:** `p` — chooses the elements to style.
- **Declaration block:** the content inside curly braces.
- **Property:** `color`, `font-size`.
- **Value:** `blue`, `18px`.
- **Declaration:** a property-value pair ending in a semicolon.

## 3. Three ways to add CSS

### External CSS (recommended)
In HTML:
```html
<link rel="stylesheet" href="style.css">
```
Styles are stored in a separate file and can be reused across pages.

### Internal CSS
```html
<style>
  h1 {
    color: navy;
  }
</style>
```

### Inline CSS
```html
<p style="color: green;">Hello!</p>
```

Inline styles are useful in limited cases but are usually harder to maintain.

## 4. CSS comments

```css
/* This is a CSS comment */
h1 {
  color: purple;
}
```

## 5. The cascade

When more than one CSS rule applies to an element, the browser considers origin, importance, specificity, and source order to determine the winning declaration.

## Best practices
- Prefer external stylesheets for normal projects.
- Use readable indentation.
- Choose meaningful class names.
- Keep related rules together.
- Avoid unnecessary repeated declarations.