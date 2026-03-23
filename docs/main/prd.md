# Product Requirements Document (PRD): Salonnz Spa Website Builder (V3)

## 1. Overview

The Salonnz Spa Website Builder (V3) is a comprehensive, modular platform designed for high-end independent Spa and Wellness businesses. It enables users to create professional, conversion-optimized websites by separating design (themes) from structure (templates and layouts).

Version 3 expands from a minimal MVP to a scalable 14-page marketing and service platform while maintaining performance, usability, and a luxury aesthetic.

---

## 2. Target User

### Primary Users:

* Small to mid-sized spa and wellness business owners
* Non-technical or low-technical users
* Owners who cannot afford designers or agencies

### User Goals:

* Quickly create a premium-looking website
* Showcase services and credibility
* Enable easy booking via external platforms

---

## 3. User Flow

1. User enters the website builder
2. Selects a theme (default: Modern Spa Luxury)
3. Chooses a page template (Home, Services, etc.)
4. Adds or removes sections (Hero, Services, Testimonials)
5. Edits content (text, images, pricing, offers)
6. Connects external booking widget (Fresha, Calendly, etc.)
7. Previews website (mobile + desktop)
8. Publishes website

---

## 4. Core Architecture Hierarchy

The system uses a 6-layer architecture:

1. Theme
   Global design tokens (colors, typography, spacing, shadows)
   Default: Modern Spa Luxury

2. Page Template
   High-level structural blueprints (14 pages)

3. Sections
   Modular layout blocks (20+ categories)

4. Components
   Reusable UI patterns (cards, buttons, sliders)

5. Elements
   Atomic UI building blocks (text, image, icon)

6. Content
   Dynamic data mapped into layout slots (11 collections)

---

## 5. Architecture → Real Mapping

Example: Home Page

* Template → Home Template
* Sections → Hero, Services, Testimonials, CTA
* Components → Cards, Buttons, Review Slider
* Elements → Text, Image, Icon
* Content → Spa details, services, testimonials

---

## 6. Key Features & Requirements

### A. Design Goals

* High Trust
  Clean layouts, credentials, certifications, reviews

* Luxury Feel
  Large spacing (24px+)
  Soft shadows
  Serif + sans-serif typography mix
  Minimalist layout

* Calm Spa Aesthetic
  Soft color palettes
  Smooth, slow animations (200–400ms)

* Mobile-First
  Optimized for touch
  Responsive layouts
  Fast loading

---

### B. Conversion Optimization

* Sticky booking CTA (mobile)
* Booking widget integration zones
* Promotion banners (global + section)
* Social proof:

  * Reviews
  * Platform badges (Google, Yelp, Facebook)
  * Before/after galleries

---

### C. User Capabilities

Users CAN:

* Select themes
* Add/remove sections
* Edit content (text, images, pricing)
* Connect booking tools

Users CANNOT:

* Modify core layout logic deeply
* Change component behavior
* Break design consistency

---

### D. Technical Constraints

* No internal booking system (external integrations only)
* Must maintain design consistency across pages

---

## 7. Performance Requirements

* Target Lighthouse Score: 95+
* Lazy load images
* Optimize assets
* Prefer CSS-based animations over heavy JS
* Use GPU-friendly animations (transform, opacity)

---

## 8. Technical Stack Guidelines

* Framework: Astro 5.x + Preact
* Styling: Tailwind CSS 4.x (mapped to Theme layer)
* Animation: Motion One + CSS animations
* Data: Astro Content Collections (Markdown / JSON)

---

## 9. Booking Integration

Supported integrations:

* Fresha
* Calendly
* Custom iframe embeds

---

## 10. MVP vs Future Scope

### MVP Scope (Phase 1)

* Home Page
* Services Page
* Contact Page
* Basic Theme System
* Core Sections (Hero, Services, CTA, Testimonials)

---

### Future Scope (Phase 2+)

* Blog system
* Careers page
* Promotions engine
* Advanced gallery filtering
* Multi-theme marketplace

---

## 11. Global Site Structure (14 Pages)

1. Home
2. Services (Overview)
3. Individual Service Page
4. About Us
5. Meet the Team
6. Gallery (Filterable)
7. Reviews / Testimonials
8. Blog (List)
9. Blog Article
10. Promotions / Specials
11. Gift Cards
12. Contact
13. FAQ
14. Careers

---
