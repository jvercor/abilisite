# Motion Guidelines

## Overview
Motion makes a page feel alive. It never carries content: every page must be complete and readable if no motion runs at all. All motion is CSS. It does not need JavaScript.

---

## When to Use Motion

The brief's **Movement** field decides:
- **No**: no animations, scroll effects or page transitions. Only short hover and focus transitions
- **Yes**: use motion
- **Agent decides**, or the field is missing: decide from the style dials. Choose none if that suits the business better

## How Much

The style dials decide:

| Dial | Effect on motion |
|---|---|
| Richness | How many kinds of motion a page gets. Minimal: one or two. Balanced: up to three. Rich: up to four, such as a hero entrance, sections that rise in on scroll, staggered cards and a slow image zoom |
| Mood | How strong each one is. Serious: short distances and soft easing. Playful: more travel and some bounce |

- The hero gets the strongest moment
- Keep entrances under 0.8s, and tie scroll effects to scroll, never to a timer
- Never animate body text word by word
- Nothing loops forever, except a decorative motif

---

## Rules

- Put every animation, `@view-transition` and `@starting-style` inside `@media (prefers-reduced-motion: no-preference) { … }`. Short transitions on hover and focus are allowed anywhere
- Put scroll-driven animations (`animation-timeline: view()` or `scroll()`) inside `@supports (animation-timeline: view()) { … }` as well, so that browsers without them show the finished page
- Hidden or moved starting states live only in `@keyframes` or `@starting-style`. Never set `opacity: 0`, `visibility: hidden` or an offset on an element outside them, or its content can stay hidden. Only `::before` and `::after` decoration may start hidden elsewhere
- Animate only `opacity`, `transform`, `translate`, `scale`, `rotate`, `clip-path` and `filter`. Nothing that changes layout
- For transitions between pages, write the same `@view-transition { navigation: auto; }` rule in the CSS of every page. It only works when both pages have it

```css
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .section {
      animation: rise linear both;
      animation-timeline: view();
      animation-range: entry 0% entry 60%;
    }
  }
}

@keyframes rise {
  from { opacity: 0; translate: 0 2rem; }
}
```

---

## Checklist

- [ ] The amount of motion matches the brief's Movement field and dials
- [ ] With reduced motion turned on, the page is complete and nothing moves except hover and focus transitions
- [ ] No content is hidden outside `@keyframes` and `@starting-style`
- [ ] Nothing that changes layout is animated
