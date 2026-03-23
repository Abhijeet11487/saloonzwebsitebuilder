# Quality: Performance & Animation (Astro V3)

## 1. Animation Decision Tree
```
IF animation is simple
  → USE Tailwind transitions / CSS @keyframes.

ELSE IF animation is complex/interactive
  → USE Motion One (Lightweight alternative to GSAP).

ELSE IF animation affects layout
  → REJECT.
```

## 2. Astro Optimization Rules
* **Islands Architecture**: Use `client:visible` or `client:idle` for interactive components (Sliders, Widgets).
* **Assets**: Use `<Image />` for all content-driven images.
* **Loading**: Lazy-load all sections below the fold.

## 3. SEO Governance
* **Score**: 95+ Baseline.
* **Metadata**: Dynamic generation for all 14 pages based on Content Collections.
