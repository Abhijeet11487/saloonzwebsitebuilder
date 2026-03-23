# Quality: Frontend Compliance Checklist

## 1. The "Architect" Audit (Pre-Commit)
Before submitting any UI code, the AI must pass this checklist:

### A. Design Fidelity
* [ ] Does the color palette match the selected HSL Theme (`/docs/context/`)?
* [ ] Are headings following the Serif + Tracking rules?
* [ ] Is there sufficient whitespace (minimum `80px` between sections)?

### B. Implementation Integrity
* [ ] Are there **ZERO** hardcoded hex colors?
* [ ] Is the code free of inline styles?
* [ ] Is the section modularized in `/src/components/sections/`?

### C. Performance & Accessibility
* [ ] Only `transform` and `opacity` are being animated.
* [ ] Images have descriptive `alt` tags (Premium Spa copy).
* [ ] Interactive elements have a unique ID for testing.
