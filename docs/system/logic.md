# System Logic: Dynamic Theme Switching

## 1. The Strategy
We use **CSS Variables** + **Data Attributes** to allow real-time theme swapping without page reloads.

## 2. Implementation Logic
```javascript
// Example: Switching based on User Type or Selection
function setTheme(themeName) {
  document.body.setAttribute('data-theme', themeName);
  localStorage.setItem('salonnz-theme', themeName);
}
```

## 3. CSS Mapping Template
```css
/* base.css */
:root {
  /* Default: Modern Spa Luxury */
  --theme-primary: 30 10% 41%;
  --theme-secondary: 30 15% 95%;
  --theme-bg: 0 0% 100%;
  --theme-text: 30 10% 20%;
}

[data-theme='mist'] {
  --theme-primary: 210 20% 41%;
  --theme-secondary: 210 15% 95%;
  --theme-bg: 210 10% 98%;
}

[data-theme='forest'] {
  --theme-primary: 145 20% 41%;
  --theme-secondary: 145 15% 95%;
  --theme-bg: 145 10% 97%;
}
```

## 4. Persona Mapping Rules
| User Type | Recommended Theme | Logic |
| :--- | :--- | :--- |
| **Luxury/Elite** | Modern Spa (Mist/Stone) | High contrast, minimalist. |
| **Holistic/Organic** | Forest / Ayurvedic | Earth tones, soft greens. |
| **Modern/Urban** | Slate / Minimalist | Monochromatic, sharp edges. |

## 5. Persistence
* System must check `localStorage` on mount to prevent "Flicker of Unstyled Theme".
* Use a small blocking script in the `<head>` of the Astro template.
