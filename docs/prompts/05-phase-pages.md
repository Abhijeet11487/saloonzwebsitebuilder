# Execute Phase 5: Page Assembly (Layer 2)

**Instructions for the Human:** 
Run this prompt ONLY AFTER the sections are built and tested.

> **Action Required: Build the Pages**
> 1. Read `/docs/main/architecture.md` to understand the routing layout.
> 2. Create the base page wrapper at `/src/layouts/Layout.astro` that includes the HTML shell, the `<head>` metadata, and the dynamic theme switching logic (the `data-theme` attribute).
> 3. Build `/src/pages/index.astro` (The Home Page). 
>    * Import and stack the `HeroSplitClassic`, `AboutPhilosophyTiles`, `ServiceGridCards`, `TestimonialSlider`, and `FooterLuxuryFat` sections.
>    * Query the Astro Content Collections to pass real mock data into these sections.
> 4. Ensure `TestimonialSlider.tsx` is loaded with the `client:load` or `client:idle` directive to respect the Astro Islands architecture.
> 5. Run a build and ensure the site renders seamlessly.
