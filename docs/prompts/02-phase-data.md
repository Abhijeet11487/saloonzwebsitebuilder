# Execute Phase 2: Data Models (Layer 6)

**Instructions for the Human:** 
Run this prompt ONLY AFTER Phase 1 (Foundation) is complete and compiling.

> **Action Required: Map the Data Layer**
> 1. Read `/docs/reference/collections.md`.
> 2. Create a TypeScript definition file at `/src/types/collections.ts`.
> 3. Implement the strict `Service`, `TeamMember`, `Testimonial`, `Promotion`, and `SiteConfig` types exactly as documented.
> 4. Configure Astro Content Collections in `/src/content/config.ts` using Zod schemas that perfectly match these TypeScript definitions.
> 5. Create one stub/mock markdown or JSON file in each collection folder (e.g., `/src/content/services/signature-massage.md`) so we have valid data to test with.
> 6. Ensure the `npm run build` command still passes without TypeScript errors. 
> 7. Do not build UI components yet.
