# 12. CSS Variables, Functions and Best Practices

## 1. CSS custom properties
Custom properties store reusable values. They are often declared on `:root` so they can be used throughout a page.

```css
:root {
  --primary-color: #2563eb;
  --text-color: #1f2937;
  --space-md: 1rem;
}

.button {
  background-color: var(--primary-color);
  color: white;
  padding: var(--space-md);
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#variables)

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#variables)

## 2. Useful CSS functions
```css
.container {
  width: min(100% - 2rem, 1100px);
}

.title {
  font-size: clamp(1.8rem, 4vw, 3rem);
}

.panel {
  width: calc(100% - 40px);
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#variables)

## 3. Cascade layers
Cascade layers help organize groups of styles and manage priority.

```css
@layer reset, base, components;

@layer base {
  body { font-family: Arial, sans-serif; }
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#variables)

## 4. Organizing a stylesheet
1. Reset or base rules
2. Global typography and colors
3. Layout rules
4. Component styles
5. Utility classes
6. Responsive overrides

## 5. Good CSS habits
- Use clear class names.
- Prefer reusable rules.
- Use custom properties for repeated design values.
- Keep selectors simple.
- Use Flexbox and Grid for layout.
- Make pages responsive.
- Check color contrast.
- Respect reduced-motion preferences.
- Avoid unnecessary `!important`.
- Test more than one viewport size.

## Final reminder
Good CSS is readable, reusable, responsive, and easy to maintain. Build a clear foundation before adding complex effects.

## Extra Information

- Elements with the `button` class get a blue background, white text, and 1rem of padding. The color and spacing values can be reused elsewhere in the stylesheet.
  
  Use `var()` to read a custom property. A fallback can be supplied:
  
  ```css
  color: var(--text-color, #222);
  ```

- The text uses the value of `--text-color`. If that custom property is not set, the fallback color #222 is used.

- The container is no wider than 1100 pixels and keeps side space. The title size changes with the viewport but stays between 1.8rem and 3rem. The panel width is calculated as the available width minus 40 pixels.
  
  - `calc()`: performs calculations.
  - `min()`: chooses the smallest value.
  - `max()`: chooses the largest value.
  - `clamp()`: keeps a value between a minimum and maximum.

- The stylesheet creates named cascade layers in the declared order. The body text uses Arial when available.
