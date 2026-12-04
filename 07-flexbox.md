# 07. CSS Flexbox

## 1. What is Flexbox?
Flexbox is a one-dimensional layout system. It arranges items in a row or column and helps distribute space and align items.

## 2. Create a flex container
```css
.container {
  display: flex;
}
```
The direct children become flex items.

## 3. Main axis and cross axis
- **Main axis:** direction in which flex items are laid out.
- **Cross axis:** perpendicular to the main axis.

The axes change when `flex-direction` changes.

## 4. Container properties
```css
.container {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
}
```

| Property | Purpose |
|---|---|
| `flex-direction` | Row or column direction |
| `justify-content` | Distribution along main axis |
| `align-items` | Alignment along cross axis |
| `flex-wrap` | Whether items can wrap |
| `gap` | Space between items |

## 5. Flex item properties
```css
.item {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: 200px;
}
.featured { align-self: flex-start; }
```
The `flex` shorthand combines grow, shrink, and basis.

## 6. Centering example
```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 300px;
}
```

## When to use Flexbox
Use Flexbox for navigation bars, button groups, card rows, and layouts where items mainly flow in one direction. Use Grid for stronger two-dimensional control.