# 09. Borders, Shadows and Visual Effects

## 1. Borders
```css
.card {
  border: 2px solid #d1d5db;
  border-radius: 12px;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#effects)

## 2. Border radius
```css
.rounded { border-radius: 8px; }

.circle {
  width: 100px;
  aspect-ratio: 1;
  border-radius: 50%;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#effects)

## 3. Box shadows
```css
.card {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.12);
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#effects)

## 4. Opacity
```css
.faded { opacity: 0.6; }
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#effects)

## 5. Gradients and filters
```css
.banner {
  background: linear-gradient(120deg, #2563eb, #9333ea);
}

.photo {
  filter: grayscale(100%);
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#effects)

## Design advice
Use shadows subtly, keep corner radii consistent, ensure text remains readable, and avoid effects that make important content difficult to see.

## Extra Information

- The card gets a 2-pixel light gray border with rounded corners.
  
  The border shorthand combines width, style, and color.

- The rounded element gets 8-pixel corners. The circle element becomes a 100-by-100-pixel circle when its dimensions are applied.

- The card gets a soft shadow below it, with a 4-pixel vertical offset and 12-pixel blur.
  
  A box shadow can include horizontal offset, vertical offset, blur, spread, and color.

- The element and all its children appear at 60% opacity, so the content looks faded.
  
  Opacity affects the entire element, including its children. Use an alpha color when only the background should be transparent.

- The banner has a diagonal blue-to-purple gradient. The photo appears in grayscale without color.
  
  Other filter functions include `blur()`, `brightness()`, and `contrast()`.
