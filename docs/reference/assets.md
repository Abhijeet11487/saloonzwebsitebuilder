# Reference: Asset Management Layer

To ensure "Lighthouse 95+" performance and a luxury feel, assets must be handled with a specific pipeline.

## 1. Image Strategy (2024 Standards)
* **Formats**: Use `AVIF` as primary, `WebP` as fallback (standard in Astro).
* **Optimization**: All images must be processed through the Astro `<Image />` component with `quality="mid"` or `high`.
* **Dimensions**: 
  - Hero: `1920x1080` (Desktop), `720x1280` (Mobile).
  - Cards: `400x300` or `1:1`.

## 2. Video Strategy
* **Format**: `.webm` (H.264 fallback).
* **Constraints**: Loop videos must be `< 2MB`.
* **Behavior**: `autoplay`, `muted`, `loop`, `playsinline`.

## 3. Directory Logic
* `/public/assets/branding/`: Logos, Favicons.
* `/src/assets/sections/`: Hero backgrounds, service images (processed by Astro).
* `/src/assets/vectors/`: SVG Icons only.

## 4. AI Prompting for Assets
"Generate a high-end wellness image with [Mist/Forest/Stone] color grading, deep shadows, and high-contrast lighting. Focus on [Detail: Water droplets, hot stones, linen texture]."
