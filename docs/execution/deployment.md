# Execution: Deployment & SEO Governance

## 1. The Deployment Pipeline
* **Platform**: Vercel or Netlify (Standard for Astro).
* **Build Command**: `npm run build`.
* **Sitemap**: Automatic generation via `@astrojs/sitemap`.

## 2. Advanced SEO Rules
* **Canonical Tags**: Every page must have a canonical URL.
* **OpenGraph**: 
  - Image: Dynamic per page (Service image for Service pages).
  - Description: Max 155 characters, benefit-driven.
* **Structured Data (JSON-LD)**: 
  - `LocalBusiness` schema for Home/Contact.
  - `Service` schema for Service pages.

## 3. Performance Budget
| Metric | Target |
| :--- | :--- |
| **LCP** | < 1.2s |
| **CLS** | 0.0 |
| **Lighthouse Score** | 95-100 |
