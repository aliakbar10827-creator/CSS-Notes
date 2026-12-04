# 06. CSS Display and Positioning

## 1. The display property

The `display` property controls how an element participates in layout.

Common values:
- `block`
- `inline`
- `inline-block`
- `none`
- `flex`
- `grid`

```css
.block-item { display: block; }
.inline-item { display: inline; }
.button-like { display: inline-block; }
.hidden-item { display: none; }
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#display)

## 2. Position property

```css
.parent {
  position: relative;
}

.badge {
  position: absolute;
  top: 8px;
  right: 8px;
}

.fixed-help {
  position: fixed;
  bottom: 20px;
  right: 20px;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#display)

## 3. z-index

`z-index` controls stacking order within stacking contexts.

```css
.modal {
  position: fixed;
  z-index: 100;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#display)

## 4. Overflow

```css
.panel {
  overflow: auto;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#display)

## Good coding habits
Use normal document flow where possible. Choose positioning for overlays and intentional offsets rather than building the entire page with absolute positioning.

## Extra Information

- Elements with `block-item` start on a new line. `inline-item` elements flow with text. `button-like` elements flow inline but can have width and height. `hidden-item` is not displayed and takes no layout space.
  
  `display: none` removes the element from the layout and accessibility tree in the usual rendering model. It is different from `visibility: hidden`, which hides the element while keeping its layout space.

- The parent becomes a positioning reference. The badge appears 8 pixels from the parent's top-right corner. The help element stays 20 pixels from the viewport's bottom-right corner while scrolling.
  
  Position values:
  - `static`: normal default positioning.
  - `relative`: remains in normal flow but can be offset.
  - `absolute`: positioned relative to a containing block, often a positioned ancestor.
  - `fixed`: positioned relative to the viewport in common cases.
  - `sticky`: behaves like normal flow until a scroll threshold is reached.

- The modal is assigned a stacking level of 100 within its stacking context, helping it appear above lower-stacked elements in that context.
  
  A larger number does not always place an element above everything; stacking contexts affect the result.

- If the panel's content is larger than its available space, the browser provides scrollbars when needed.
  
  Common values: `visible`, `hidden`, `scroll`, and `auto`.
