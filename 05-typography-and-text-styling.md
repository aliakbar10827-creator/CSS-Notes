# 05. Typography and Text Styling

## 1. Font family

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#type)

## 2. Font size and weight

```css
h1 {
  font-size: 2rem;
  font-weight: 700;
}

p {
  font-size: 1rem;
  font-weight: 400;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#type)

## 3. Text alignment and decoration

```css
h1 {
  text-align: center;
}

a {
  text-decoration: none;
}

.uppercase {
  text-transform: uppercase;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#type)

## 4. Line height and letter spacing

```css
p {
  line-height: 1.6;
  letter-spacing: 0.02em;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#type)

## 5. Text color and shadows

```css
.title {
  color: #1f2937;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.15);
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#type)

## 6. Useful typography properties
- `font-style`: normal or italic.
- `font-family`: typeface.
- `font-size`: size.
- `font-weight`: thickness.
- `line-height`: line spacing.
- `text-align`: horizontal text alignment.
- `text-decoration`: underline, line-through, and related decoration.
- `text-transform`: uppercase, lowercase, capitalize.
- `letter-spacing`: spacing between characters.
- `word-spacing`: spacing between words.

## Good coding habits
- Choose readable fonts.
- Use a consistent type scale.
- Keep long text lines a comfortable width.
- Use sufficient contrast.
- Do not rely on font size alone to communicate document structure; use proper HTML headings.

## Extra Information

- Text on the page uses Arial when available. If it is not available, the browser tries Helvetica and then a sans-serif font.
  
  Provide fallback fonts in case the first choice is unavailable.

- The h1 heading appears larger and bold. Paragraph text appears at the root font size with normal weight.
  
  - `font-size`: text size.
  - `font-weight`: thickness, often 400 for normal and 700 for bold.

- Headings are centered, links have no underline, and text inside elements with the `uppercase` class is displayed in capital letters.

- Paragraph lines have more vertical space, and the letters have a small amount of extra spacing.
  
  Line height controls the distance between lines. A comfortable line height often improves reading.

- Elements with the `title` class display dark gray text with a subtle shadow.
