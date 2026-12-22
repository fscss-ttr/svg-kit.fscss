# svg-kit.fscss

> Animated, pure-CSS **SVG shapes and loaders** for FSCSS.
> `uri()` masks · built-in motion · `@arr` spokes / bars / dots
> **Minimal HTML · No HTML inline SVG · No icon fonts**

[![FSCSS](https://img.shields.io/badge/FSCSS-%E2%89%A51.2.7-333333?style=for-the-badge)](https://fscss.devtem.org)
[![License](https://img.shields.io/badge/license-MIT-50CDAA?style=for-the-badge)](LICENSE)

![svg-kit demo gif](./svg-kit.gif) 

## Description

svg-kit turns empty HTML elements into animated icons, progress arcs and loaders. Shapes are written as SVG, encoded with `uri()` and applied as CSS masks, so color and size come from CSS variables. Each `@define` carries its own animation and keyframes, so you can use one shape alone or load the whole set with `@svg-pack()`.

Requires **FSCSS ≥ 1.2.7**.

---

## Install

```bash
npm install fscss@^1.2.7
```

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.2.7/runtime.min.js" defer></script>
```

```css
@import((*) from svg-kit)
```

Or:

```css
@import((*) from "https://cdn.jsdelivr.net/gh/fscss-ttr/svg-kit.fscss@main/svg-kit.fscss")
```

---

## Quick start

```html
<style>
@import((*) from svg-kit)
@svg-pack()

:root {
  @svg-color(#6ea8ff)
  @svg-size(28px)
}
</style>

<span class="svg svg-check"></span>
<span class="svg svg-star"></span>
<span class="svg svg-spinner"></span>
```

---

## API

### Tokens and base

| Macro | Role |
|-------|------|
| `@svg-root()` | Default tokens and reduced-motion override |
| `@svg-color(color)` | Set `--svg-color` (use inside a selector) |
| `@svg-size(size)` | Set `--svg-size` (use inside a selector) |
| `@svg-base(.svg)` | Mask host styles |

### Shapes

| Macro | Look | Motion |
|-------|------|--------|
| `@svg-circle(class)` | Filled circle | Breathe |
| `@svg-ring(class, sw)` | Stroke ring | Ripple |
| `@svg-disc(class)` | Disc with hole | Breathe |
| `@svg-square(class, r)` | Rounded square | Quarter turn |
| `@svg-check(class, sw)` | Check mark | Draw in |
| `@svg-x(class, sw)` | Cross | Shake |
| `@svg-plus(class, sw)` | Plus | Quarter turn |
| `@svg-arrow-right(class, sw)` | Arrow | Nudge |
| `@svg-chevron-down(class, sw)` | Chevron | Drop |
| `@svg-star(class)` | Star | Twinkle |
| `@svg-heart(class)` | Heart | Beat |
| `@svg-bolt(class)` | Bolt | Flash |
| `@svg-blob(class)` | Blob | Wobble |
| `@svg-arc(class, sw)` | 75% arc | Eased spin |
| `@svg-spinner(class, sw)` | Short arc | Linear spin |

Custom class:

```css
@svg-base(.like)
@svg-heart(.like)
```

### Array-driven

```css
@svg-spokes(.svg-spokes, 8)
@svg-bars(.svg-bars, 5)
@svg-dots(.svg-dots, 3)
```

```html
<div class="svg-spokes">
  <i class="svg-spoke-1"></i><i class="svg-spoke-2"></i><i class="svg-spoke-3"></i><i class="svg-spoke-4"></i>
  <i class="svg-spoke-5"></i><i class="svg-spoke-6"></i><i class="svg-spoke-7"></i><i class="svg-spoke-8"></i>
</div>

<div class="svg-bars">
  <i class="svg-bar-1"></i><i class="svg-bar-2"></i><i class="svg-bar-3"></i><i class="svg-bar-4"></i><i class="svg-bar-5"></i>
</div>

<div class="svg-dots">
  <i class="svg-dot-1"></i><i class="svg-dot-2"></i><i class="svg-dot-3"></i>
</div>
```

### Pack

```css
@svg-pack()   /* root + base + all shapes + arc + spinner */
```

Spokes, bars and dots are not in the pack. Call them separately.

---

## How it works

```css
mask-image: url("uri("<svg viewBox='0 0 24 24'>…</svg>")");
background-color: var(--svg-color);
```

1. `uri()` encodes the SVG into a `data:image/svg+xml,…` URL
2. The element uses it as a CSS mask
3. `@arr` and `num()` build the spokes, bars and dots

Same architecture as **icon-mask** and **nx-graphs**.

---

## License

MIT · Built with [FSCSS](https://fscss.devtem.org)
