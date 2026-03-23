# System Architecture: Salonnz V3 (The 6-Layer Engine)

## 1. The 6-Layer Hierarchy
The system separates concern into six distinct levels to ensure scalability and design consistency.

### Layer 1: Theme (Design Tokens)
* **Definition**: Global HSL variables, typography scales, spacing, and shadows.
* **Implementation**: Tailwind 4.x theme configuration and CSS variables.

### Layer 2: Page Template
* **Definition**: Structural blueprints for the 14 defined pages (Home, Services, etc.).
* **Implementation**: Astro Page layouts.

### Layer 3: Sections (Modular Blocks)
* **Definition**: High-level layout blocks (Hero, Service Grid, Testimonials).
* **Implementation**: Astro Components that accept content props.

### Layer 4: Components (UI Patterns)
* **Definition**: Reusable UI patterns (Cards, Sliders, Buttons).
* **Implementation**: Preact components for interactivity.

### Layer 5: Elements (Atomics)
* **Definition**: Basic UI nodes (Text, Image, Icon).
* **Implementation**: Base HTML/Utility classes.

### Layer 6: Content (Data Layer)
* **Definition**: Dynamic data mapped into slots (Collections).
* **Implementation**: Astro Content Collections (Markdown/JSON).

## 2. Technical Mapping
* **Framework**: Astro 5.x + Preact.
* **Styling**: Tailwind CSS 4.x.
* **Animation**: Motion One.
* **State**: Static-first with Preact signals for booking widgets.

## 3. Directory Structure
```text
/src
  /content      # Content Collections (Data Layer)
  /layouts      # Page Templates (Structural Layer)
  /sections     # Modular Blocks (Layout Layer)
  /components
    /ui         # Reusable UI Patterns (Molecules)
    /elements   # Atomics (Buttons, Inputs)
  /lib          # Helpers, Utilities, Integrations
  /styles       # Theme Tokens (CSS Variables)
  /types        # TypeScript Definitions (CRITICAL)
```

## 4. Rendering Pipeline (Data Flow)
The system operates on a unidirectional data and rendering flow to prevent UI fragmentation.
```text
Content (Collections in /content)
  ↓ Injected via Astro into...
Page Layouts (/layouts)
  ↓ Passed as props into...
Modular Sections (/sections)
  ↓ Composed using...
UI Components (/components/ui)
  ↓ Built from...
Atomic Elements (/components/elements)
  ↓ Styled globally via...
Theme Tokens (/styles)
```

## 5. Static vs Interactive (Astro Islands)
Strict governance over what ships JavaScript to the client.

**Static (Astro - Zero JS):**
* Base Pages (`/layouts`)
* Content Rendering (Text, Images, Grids)
* Standard Layout Sections (Hero, Features, Footer)

**Interactive (Preact - `client:load` / `client:visible`):**
* Image/Testimonial Sliders
* Custom Booking Widgets
* Advanced Filtering (Gallery)
* Interactive Modals / Lightboxes
