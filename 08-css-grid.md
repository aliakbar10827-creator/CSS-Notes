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

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#grid)

## 3. Define columns and rows
```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-rows: auto 1fr auto;
  gap: 20px;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#grid)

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

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#grid)

## 5. Spanning tracks
```css
.featured {
  grid-column: span 2;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#grid)

## 6. Flexbox or Grid?
- Flexbox: one-dimensional alignment and distribution.
- Grid: two-dimensional row-and-column layout.

They can be used together in one project.

## Extra Information

- The direct children are arranged in three equal-width columns with 16 pixels of space between grid items.
  
  The direct children become grid items.

- The grid has two columns: the first is 200 pixels wide and the second takes the remaining available space. It has three rows sized according to the content and available space, with 20 pixels between tracks.
  
  The `fr` unit represents a fraction of available space.

- The first container shows three equal columns. The second creates as many columns of at least 220 pixels as fit, and each column can grow to share available space.
  
  - `repeat()` avoids repeating the same track definition.
  - `minmax()` sets minimum and maximum track sizes.
  - `auto-fit` and `auto-fill` help create flexible track patterns.

- An element with the `featured` class stretches across two grid columns.
  
  An item can span multiple columns or rows.
