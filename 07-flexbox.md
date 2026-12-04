# 07. CSS Flexbox

## 1. What is Flexbox?
Flexbox is a one-dimensional layout system. It arranges items in a row or column and helps distribute space and align items.

## 2. Create a flex container
```css
.container {
  display: flex;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#flex)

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

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#flex)

## 5. Flex item properties
```css
.item {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: 200px;
}
.featured { align-self: flex-start; }
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#flex)

## 6. Centering example
```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 300px;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#flex)

## When to use Flexbox
Use Flexbox for navigation bars, button groups, card rows, and layouts where items mainly flow in one direction. Use Grid for stronger two-dimensional control.

## Extra Information

- The direct children of the container are arranged in a row by default.
  
  The direct children become flex items.

- The child items are placed in a row, spread across the available width, aligned in the center vertically, and separated by 16 pixels. Items can move onto another line when space runs out.
  
  | Property | Purpose |
  |---|---|
  | `flex-direction` | Row or column direction |
  | `justify-content` | Distribution along main axis |
  | `align-items` | Alignment along cross axis |
  | `flex-wrap` | Whether items can wrap |
  | `gap` | Space between items |

- Each item starts with a 200-pixel basis, can grow to use free space, and can shrink when space is limited. The featured item aligns to the start of the cross axis.
  
  The `flex` shorthand combines grow, shrink, and basis.

- The child content is centered horizontally and vertically inside a container that is at least 300 pixels tall.
