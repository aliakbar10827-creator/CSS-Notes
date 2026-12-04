# 08. CSS Grid

## 1. What is CSS Grid?
CSS Grid is a two-dimensional layout system. It lets you control rows and columns together.

## 2. Create a grid container
```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 16px;
}
```
The direct children become grid items.

## 3. Define columns and rows
```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-rows: auto 1fr auto;
  gap: 20px;
}
```
The `fr` unit represents a fraction of available space.

## 4. repeat() and minmax()
```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.responsive-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}
```
- `repeat()` avoids repeating the same track definition.
- `minmax()` sets minimum and maximum track sizes.
- `auto-fit` and `auto-fill` help create flexible track patterns.

## 5. Spanning tracks
```css
.featured {
  grid-column: span 2;
}
```
An item can span multiple columns or rows.

## 6. Flexbox or Grid?
- Flexbox: one-dimensional alignment and distribution.
- Grid: two-dimensional row-and-column layout.

They can be used together in one project.