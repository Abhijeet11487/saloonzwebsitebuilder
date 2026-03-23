# Design System: Aesthetic & Tailwind 4.x Tokens

This document serves as the single source for the "Quiet Luxury" visual philosophy and its technical implementation in Tailwind 4.x.

## 1. Visual Philosophy ("The Quiet Sanctuary")
* **Vibe**: Minimalist, intentional, and expensive-looking.
* **Atmospheric Space**: Focus on high whitespace ("breathability") and serene imagery.
* **Borders**: Hairline borders (`1px`) or soft shadows instead of heavy, brutalist boxes.
* **Glassmorphism**: Subtle frosted glass effects (`backdrop-blur`) on overlays.

## 2. Core Color Palettes (Theme Tokens)
All components must use these CSS variables, never hardcoded hex codes.

```css
@theme {
  --color-primary: var(--theme-primary);     /* Mapped dynamically */
  --color-secondary: var(--theme-secondary);
  --color-background: var(--theme-bg);
  --color-text: var(--theme-text);
}
```

*Theme Examples:*
* **Mist**: Soft cool grays and blues. `Primary: hsl(210, 20%, 30%)`
* **Forest**: Earthy greens. `Primary: hsl(145, 15%, 25%)`
* **Stone**: Warm neutrals. `Primary: hsl(30, 10%, 30%)`

## 3. Typography & Spacing
* **Headings (Serif)**: `font-serif` (Playfair/Cinzel). Must use generous tracking (`tracking-widest`).
* **Body (Sans)**: `font-sans` (Montserrat/Lato). Clean and highly legible.
* **Section Padding**: Minimum `py-24` (96px) to maintain the "Luxury Feel".
* **Gap Scale**: Minimum `gap-8` for grid elements. 

## 4. Animation Token (Motion One)
* **Default Ease**: `cubic-bezier(0.4, 0, 0.2, 1)` (Extremely slow and smooth).
* **Default Duration**: `400ms`. 
* **Micro-interactions**: Use "fade-in-up" on scroll or soft parallax. Avoid bouncy, rapid animations.
