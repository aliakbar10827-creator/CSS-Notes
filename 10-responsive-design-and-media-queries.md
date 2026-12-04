# 10. Responsive Design and Media Queries

## 1. What is responsive design?
Responsive design helps a webpage work well on different screen sizes, from phones to large desktop displays.

## 2. Viewport meta tag
Include this in the HTML `head`:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#responsive)

## 3. Flexible sizing
```css
.container {
  width: min(100% - 2rem, 1100px);
  margin-inline: auto;
}

img {
  max-width: 100%;
  height: auto;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#responsive)

## 4. Media queries
A media query applies styles when a condition matches.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 700px) {
  .cards { grid-template-columns: 1fr; }
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#responsive)

## 5. Mobile-first approach
Start with styles for smaller screens, then add changes for larger screens.

```css
.container { padding: 1rem; }

@media (min-width: 768px) {
  .container { padding: 2rem; }
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#responsive)

## 6. Responsive techniques
- Use flexible widths and max-width.
- Use Flexbox or Grid.
- Let images scale within their containers.
- Avoid fixed widths that cause horizontal scrolling.
- Choose breakpoints when content needs them.
- Test different screen sizes with browser developer tools.

## 7. Reduced motion
```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto;
    animation-duration: 0.01ms;
    transition-duration: 0.01ms;
  }
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#responsive)

## Extra Information

- The browser uses the device's screen width as the page viewport, helping the layout display at an appropriate scale on phones and tablets.

- The container stays within 1100 pixels and keeps space at the sides on smaller screens. Images shrink to fit their containers while keeping their proportions.

- On screens wider than 700 pixels, cards appear in three columns. At 700 pixels wide or less, they appear in one column.

- The container has 1rem of padding on small screens and 2rem of padding on screens 768 pixels wide or larger.

- When the device asks for reduced motion, animations and transitions become extremely short and smooth scrolling is disabled.
  
  Responsive design is about making content usable at different sizes, not merely shrinking a desktop page.
