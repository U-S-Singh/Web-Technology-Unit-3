# Unit 3 — CSS Fundamentals and Layout

## Rule syntax
```css
selector {
  property: value;
}
```

## Selectors
Element `p`; class `.card`; ID `#header`; descendant `.menu a`; pseudo-class `a:hover`; attribute `input[type="email"]`.

## Cascade
Conflicts are resolved through origin, importance, specificity, and source order. Prefer simple class selectors and avoid unnecessary `!important`.

## Box model
Elements consist of content, padding, border, and margin. `box-sizing: border-box` makes sizing more predictable.

## Layout systems
Flexbox is useful for one-dimensional row/column layouts. Grid handles two-dimensional rows and columns. Positioning includes static, relative, absolute, fixed, and sticky.

## Responsive design
Use flexible widths, relative units, responsive images, and media queries. Test narrow and wide viewports.

## Accessibility
Maintain readable contrast, visible keyboard focus, logical source order, and layouts that remain usable when zoomed.
