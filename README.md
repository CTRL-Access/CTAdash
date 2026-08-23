# Brand Kit

| File | What it is |
|---|---|
| `tokens.css` | Drop-in CSS variables. Link it, add `class="cta"` to a wrapper, and everything matches. |
| `logo/CTAlogo.png` | Primary logo mark. |

Full guidelines, including colour meanings, type licensing, and photography direction: [docs/BRAND.md](../docs/BRAND.md).

## Quick reference

```
Forest Green    #024E27    primary
DIYode Green    #459B46    secondary
Charcoal        #414042    body text
Ivory           #E7E8EA    backgrounds
Magenta         #D91B5D    highlight, sparingly
Safety Yellow   #D8A928    warning
Safety Red      #C82027    error, QA hold
```

Display: Gotham Rounded (licensed, install locally) / Quicksand (free fallback)
Body: Roboto Slab

Tagline: **Design • Build • Include**

## Using it

```html
<link rel="stylesheet" href="brand/tokens.css">
<div class="cta">
  <h1>Your heading</h1>
</div>
```

## Still needed

- [ ] Reversed logo for dark backgrounds
- [ ] SVG version of the mark
- [ ] Favicon set
