# 04. The CSS Box Model

## 1. What is the box model?

Every HTML element is laid out as a rectangular box. The CSS box model describes its content, padding, border, and margin.

## 2. Four parts

1. **Content:** the text, image, or other content.
2. **Padding:** space between the content and border.
3. **Border:** line around the padding and content.
4. **Margin:** space outside the border, separating the element from others.

## 3. Example

```css
.card {
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
  margin: 16px;
}
```

### Output
The card's content area is 300 pixels wide. It has 20 pixels of padding on each side, a 2-pixel dark border, and 16 pixels of outside margin. With the default content-box sizing, the total width including padding and border is 344 pixels.

With the default `content-box` model, the declared width applies to the content only. Padding and border are added to the outside size.

## 4. box-sizing

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

### Output
The declared width and height of elements include their content, padding, and border. This makes sizing easier to manage.

With `border-box`, the declared width includes content, padding, and border. This makes sizing easier to reason about.

## 5. Margin and padding shorthand

```css
.box {
  margin: 10px;              /* all sides */
  padding: 10px 20px;        /* top/bottom, left/right */
  margin: 10px 15px 20px;    /* top, left/right, bottom */
  padding: 1px 2px 3px 4px;  /* top, right, bottom, left */
}
```

### Output
The box receives the specified spacing on its sides. The comments show how each shorthand value maps to the top, right, bottom, and left sides.

## 6. Margin collapsing

Vertical margins of normal block elements can sometimes collapse into one margin rather than add together. Padding does not collapse this way.

## Quick revision
- Padding is inside the border.
- Margin is outside the border.
- Border surrounds padding and content.
- `box-sizing: border-box` makes declared dimensions include padding and border.