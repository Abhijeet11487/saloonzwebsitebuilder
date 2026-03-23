# Reference: 25+ Section Categories & Variations (V3 Library)

This document defines the highly-modular section variations available to the user. Each acts as a blueprint for the Astro/Preact components in Layer 3.

---

## 1. Hero Categories (First Impressions)
Hero sections focus on immersive media, elegant typography, and primary conversion.

* **`hero_full_video`**: A full-viewport (100vh) ambient, auto-playing, muted `.webm` video. Centered overlay text with a prominent "Book Now" CTA and glassmorphism navbar.
  * **JSON Content**: `title`, `subtitle`, `video_url`, `cta_label`, `cta_link`
* **`hero_split_classic`**: 50/50 split layout. Left side: Solid theme background with headline, text, and dual CTAs (Primary/Ghost). Right side: High-resolution vertical image filling the column.
* **`hero_elegant_offset`**: Minimalist. Large serif headline scaling off-grid. A slightly overlapping, elegant treatment image in the center-right. High whitespace.
* **`hero_minimal_center`**: Solid background color. Extremely large centered serif text. A single primary button. Small artistic badge or logo mark in the top center.
* **`hero_slider_fade`**: A 3-slide cross-fade hero. Each slide has a different background image but text remains consistent. 

---

## 2. About & Philosophy Categories (Trust Building)
Focus on establishing authority, spa philosophy, and staff credentials.

* **`about_founder_story`**: 2-column layout. Column 1: A warm, natural portrait of the founder. Column 2: A letter style text block with an elegant signature image at the bottom.
* **`about_philosophy_tiles`**: "Our Approach" - 3 or 4 vertical cards side-by-side. Each contains a thin-line SVG icon, a one-word title (e.g., "Purity", "Balance"), and 2 lines of text.
* **`about_team_grid`**: A clean CSS grid of team members. High-end black-and-white or muted color portraits. Hover effect reveals their specialties and credentials.
* **`about_timeline`**: A vertical, elegant timeline showing the history/evolution of the spa or the journey of a treatment.
* **`about_facility_tour`**: A masonry grid of 4-5 images showcasing the luxurious interior of the spa, accompanied by a brief establishing paragraph.

---

## 3. Services & Pricing Categories (Conversion Focused)
Designed to clearly communicate luxury value and drive frictionless booking.

* **`service_grid_cards`**: 3-column interactive grid. Image on top, service name (H3), short descriptive emotional copy, duration, and price. Subtle hover-lift animation.
* **`service_list_minimal`**: A classic "restaurant style" elegant list. Service Name on the left, dotted leader line `..........`, Price on the right. Duration underneath in small tracking font.
* **`service_featured_spotlight`**: Used to push high-margin treatments. 60/40 layout. Large beautiful image on one side, detailed breakdown of the treatment benefits on the other, with a sticky "Book This Treatment" button.
* **`service_accordion_categories`**: For spas with many treatments. Categories (e.g., "Facials", "Massage") act as elegant accordion headers folding out to reveal minimalist lists.
* **`service_packages`**: 3 tier "cards" side by side (e.g., Silver, Gold, Platinum spa days). Featured/Middle card is slightly elevated with a subtle shadow and border.

---

## 4. Social Proof & Authority Categories
Crucial for premium positioning. Focuses on authentic luxury experiences.

* **`social_slider_minimal`**: Single large quote taking up the screen width. Fades between reviews. Minimalist author name below and 5 small gold stars.
* **`social_grid_cards`**: 3-column grid of review cards. Includes the platform logo (Google/Yelp) in the corner to establish authentic trust.
* **`social_before_after`**: Visual interactive slider. Users drag a handle left/right to reveal before and after states. Perfect for MedSpas and aesthetics.
* **`social_ugc_masonry`**: An Instagram-style feed or a masonry layout of "User Generated Content" showing clients enjoying the spa.
* **`social_press_logos`**: A subtle, low-opacity band of logos (e.g., "As featured in Vogue, Harper's Bazaar, Allure"). Provides instant elite credibility.

---

## 5. Call to Action (CTA) Categories
Strategically placed sections dedicated solely to pushing the user to the booking platform.

* **`cta_simple_band`**: A solid theme-colored full-width band. One bold headline (e.g., "Ready for Tranquility?") and one central button.
* **`cta_image_bg`**: A highly atmospheric background image with a heavy dark overlay. White serif text centered with a gold or primary-color button.
* **`cta_split_booking`**: Left side: Romantic text about self-care. Right side: The actual embedded `iframe` or widget from Fresha / Calendly directly on the page.

---

## 6. Utility & Footer Categories
* **`utility_faq_accordion`**: A clean, border-bottom only accordion for frequently asked questions (cancellation policies, what to wear).
* **`utility_location_map`**: A stylized, desaturated Google Maps embed matching the theme, with address details and opening hours overlaying one side.
* **`footer_luxury_fat`**: A 4-column large footer. Column 1: Logo and brand philosophy. Column 2: Quick Links (Services). Column 3: Contact & Hours. Column 4: Newsletter subscribe minimal input.
* **`footer_minimal_centered`**: Just the logo, a copyright line, and 4 icon links for social media, centered at the bottom of the page.
