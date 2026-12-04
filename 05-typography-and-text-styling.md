# 05. Typography and Text Styling

## 1. Font family

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

Provide fallback fonts in case the first choice is unavailable.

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

- `font-size`: text size.
- `font-weight`: thickness, often 400 for normal and 700 for bold.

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

## 4. Line height and letter spacing

```css
p {
  line-height: 1.6;
  letter-spacing: 0.02em;
}
```

Line height controls the distance between lines. A comfortable line height often improves reading.

## 5. Text color and shadows

```css
.title {
  color: #1f2937;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.15);
}
```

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

## Best practices
- Choose readable fonts.
- Use a consistent type scale.
- Keep long text lines a comfortable width.
- Use sufficient contrast.
- Do not rely on font size alone to communicate document structure; use proper HTML headings.