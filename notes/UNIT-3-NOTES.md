# Unit 3 — CSS Fundamentals and Layout

## CSS rule structure
```css
selector {
  property: value;
}
```

CSS can be added through an external stylesheet (`link`), a `style` element, or an inline style. External stylesheets are usually easiest to maintain.

## Selectors
- Element: `p`
- Class: `.card`
- ID: `#header`
- Descendant: `.menu a`
- Pseudo-class: `a:hover`
- Attribute: `input[type="email"]`

## Cascade and specificity
When declarations conflict, the cascade considers origin, importance, specificity, and source order. Prefer simple class-based selectors and avoid unnecessary `!important`.

## Box model
Every element has content, padding, border, and margin. Use `box-sizing: border-box` to make sizing more predictable.

## Layout
- Flexbox: one-dimensional row or column alignment.
- CSS Grid: two-dimensional rows and columns.
- Positioning: static, relative, absolute, fixed, sticky.

## Responsive design
Use flexible widths, relative units, responsive images, and media queries. Start with a narrow viewport and add breakpoints when the layout needs them.

## Accessibility
Maintain readable contrast, visible keyboard focus, logical source order, and text that remains usable when zoomed.
