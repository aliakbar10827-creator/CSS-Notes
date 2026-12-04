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

Common properties include `transition-property`, `transition-duration`, `transition-timing-function`, and `transition-delay`.

## 2. Transforms
Transforms change an element's visual position, size, rotation, or skew.

```css
.card:hover { transform: translateY(-4px); }
.icon { transform: rotate(15deg); }
```
Common functions include `translate()`, `scale()`, `rotate()`, and `skew()`.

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
Use motion for helpful feedback, not distraction. Avoid unnecessary flashing or constant movement.