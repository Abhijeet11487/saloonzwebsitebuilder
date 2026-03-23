# Execute Phase 3: Atomic UI Elements (Layer 5)

**Instructions for the Human:** 
Run this prompt ONLY AFTER the Data Layer is strictly typed.

> **Action Required: Build the Atoms**
> 1. Read `/docs/system/design-rules.md` to understand your strict constraints (No inline styles, no component colors, hairline borders).
> 2. Read `/docs/reference/elements.md`.
> 3. In `/src/components/elements/`, build reusable Astro or Preact components for the following:
>    *   `Button.astro` (Supports primary, secondary, ghost variants)
>    *   `Badge.astro` (For small tags/categories)
>    *   `SectionHeading.astro` (An H2 wrapper with the correct serif typography and tracking)
>    *   `Input.astro` (A minimal luxury text input)
> 4. Ensure all elements strictly use the Tailwind theme tokens from our design system (e.g., `bg-primary`, `text-secondary`).
> 5. Do not build complex sections or grid layouts yet. Only the atomic pieces.
