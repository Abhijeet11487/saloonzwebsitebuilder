# System: Master Design Constraints & Validation Rules

This document dictates the absolute constraints for generating and validating code in the Spa Builder ecosystem. Every component and section must abide by these rules.

## 1. Architecture Constraints (The "Safety Rail")
* **No Internal Color Definitions**: Components cannot define their own specific colors. ALL colors must come from the global theme tokens (e.g., `bg-primary`, `text-secondary`).
* **Strict Reusability**: Sections must be entirely reusable and self-contained block-level components.
* **No Inline Styles**: The use of `style={{ }}` or `style=""` is strictly forbidden. Use Tailwind classes or CSS Modules.
* **Structural Safety**: Users can change *Content* (text/images) but the core *Layout Logic* (Grid arrays, aspect ratios) must remain protected to preserve the luxury design.

## 2. AI Auto-Correction Logic
If the AI encounters a violation during generation, it MUST self-correct:
* **IF** a hex color (`#`) is detected → **REPLACE** with nearest HSL theme token.
* **IF** inline styles are detected → **CONVERT** to Tailwind utility classes.
* **IF** UI patterns are repeated → **EXTRACT** to a shared component in `/src/components/ui/`.
* **IF** layout looks cramped → **INCREASE** padding/margin by 2 steps on the Tailwind scale (e.g., `p-4` to `p-8`).

## 3. Empty State & Content Fallbacks
* **Placeholder Assets**: Use internal `/public/assets` paths or generic Unsplash luxury IDs if a user image is missing. Never use low-quality or blank placeholders.
* **No "Lorem Ipsum"**: Always generate realistic spa-specific copy (e.g., "Rejuvenate your mind and spirit").

## 4. UX & Component Level Rules
* **The "Call to Action" Rule**: Every generated page template must feature at least two primary CTAs pushing to the booking engine.
* **Pricing Formatting**: Use `$ [Amount]`. (e.g., `$ 150`). Always append duration `[Amount] min`.
* **The "Hairline" Vibe**: When using borders, use `border border-primary/20`. Avoid thick, heavy dark borders.
