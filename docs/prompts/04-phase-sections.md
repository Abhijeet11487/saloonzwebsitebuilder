# Execute Phase 4: Sections & Components (Layers 3 & 4)

**Instructions for the Human:** 
Run this prompt ONLY AFTER the atoms are built.

> **Action Required: Assemble the Sections**
> 1. Read `/docs/reference/sections.md`.
> 2. Look at the `Button.astro` and `SectionHeading.astro` atomic components you built previously.
> 3. In `/src/sections/`, build the following highly reusable section components:
>    *   `HeroSplitClassic.astro`
>    *   `ServiceGridCards.astro` (Must map to the `Service` TypeScript interface)
>    *   `AboutPhilosophyTiles.astro`
>    *   `TestimonialSlider.tsx` (Note: This is an interactive Preact "Island")
>    *   `FooterLuxuryFat.astro`
> 4. Remember the "Safety Rail" rule from `/docs/system/design-rules.md`: These sections must be block-level components that accept props (like title, description, or an array of items). They must not hardcode content if possible.
> 5. Use minimum `py-24` padding as dictated by the "Quiet Luxury" aesthetic.
