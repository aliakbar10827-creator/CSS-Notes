# 11. Transitions, Transforms and Animations

## 1. Transitions
A transition makes a property change smoothly over a duration.

```css
.button {
  background-color: royalblue;
  transition: background-color 200ms ease;
}
.button:hover { background-color: navy; }
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#motion)

## 2. Transforms
Transforms change an element's visual position, size, rotation, or skew.

```css
.card:hover { transform: translateY(-4px); }
.icon { transform: rotate(15deg); }
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#motion)

## 3. Keyframe animations
```css
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

.message {
  animation: fade-in 500ms ease both;
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#motion)

## 4. Animation properties
- `animation-name`: keyframes to use.
- `animation-duration`: cycle length.
- `animation-timing-function`: speed curve.
- `animation-delay`: wait before starting.
- `animation-iteration-count`: number of cycles.
- `animation-direction`: playback direction.
- `animation-fill-mode`: styles before or after animation.

## 5. Motion accessibility
```css
@media (prefers-reduced-motion: reduce) {
  .animated {
    animation: none;
    transition: none;
  }
}
```

### Output

[View the actual browser-rendered result](https://raw.githack.com/aliakbar10827-creator/CSS-Notes/main/demos/index.html#motion)

## Extra Information

- The button is royal blue normally. When the pointer moves over it, its background smoothly changes to navy over 200 milliseconds.
  
  Common properties include `transition-property`, `transition-duration`, `transition-timing-function`, and `transition-delay`.

- When the pointer moves over the card, it moves 4 pixels upward. The icon is rotated 15 degrees.
  
  Common functions include `translate()`, `scale()`, `rotate()`, and `skew()`.

- An element with the `message` class gradually appears, changing from transparent to fully visible over half a second.

- For users whose devices request reduced motion, elements with the `animated` class do not animate or transition.
  
  Use motion for helpful feedback, not distraction. Avoid unnecessary flashing or constant movement.
