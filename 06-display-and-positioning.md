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

`display: none` removes the element from the layout and accessibility tree in the usual rendering model. It is different from `visibility: hidden`, which hides the element while keeping its layout space.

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

Position values:
- `static`: normal default positioning.
- `relative`: remains in normal flow but can be offset.
- `absolute`: positioned relative to a containing block, often a positioned ancestor.
- `fixed`: positioned relative to the viewport in common cases.
- `sticky`: behaves like normal flow until a scroll threshold is reached.

## 3. z-index

`z-index` controls stacking order within stacking contexts.

```css
.modal {
  position: fixed;
  z-index: 100;
}
```

A larger number does not always place an element above everything; stacking contexts affect the result.

## 4. Overflow

```css
.panel {
  overflow: auto;
}
```

Common values: `visible`, `hidden`, `scroll`, and `auto`.

## Best practices
Use normal document flow where possible. Choose positioning for overlays and intentional offsets rather than building the entire page with absolute positioning.