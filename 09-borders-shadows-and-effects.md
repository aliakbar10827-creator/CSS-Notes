# 09. Borders, Shadows and Visual Effects

## 1. Borders
```css
.card {
  border: 2px solid #d1d5db;
  border-radius: 12px;
}
```
The border shorthand combines width, style, and color.

## 2. Border radius
```css
.rounded { border-radius: 8px; }

.circle {
  width: 100px;
  aspect-ratio: 1;
  border-radius: 50%;
}
```

## 3. Box shadows
```css
.card {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.12);
}
```
A box shadow can include horizontal offset, vertical offset, blur, spread, and color.

## 4. Opacity
```css
.faded { opacity: 0.6; }
```
Opacity affects the entire element, including its children. Use an alpha color when only the background should be transparent.

## 5. Gradients and filters
```css
.banner {
  background: linear-gradient(120deg, #2563eb, #9333ea);
}

.photo {
  filter: grayscale(100%);
}
```
Other filter functions include `blur()`, `brightness()`, and `contrast()`.

## Design advice
Use shadows subtly, keep corner radii consistent, ensure text remains readable, and avoid effects that make important content difficult to see.