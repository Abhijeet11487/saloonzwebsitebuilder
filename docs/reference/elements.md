# Reference: Atomic UI Elements (Layer 5)

Atomic elements are the building blocks for all components and sections. They follow the `/docs/system/design-system.md` logic.

## 1. Buttons
* **Primary**: `bg-primary text-background px-8 py-3 tracking-widest uppercase transition-all duration-400 hover:bg-secondary`.
* **Secondary**: `border border-primary text-primary px-8 py-3 hover:bg-primary hover:text-background`.
* **Ghost**: `p-2 text-primary opacity-80 hover:opacity-100 hover:tracking-widest`.

## 2. Inputs & Forms
* **Text Input**: `border-b border-primary bg-transparent py-2 focus:outline-none focus:border-secondary transition-colors`.
* **Label**: `text-xs uppercase tracking-widest text-primary opacity-60 mb-1`.

## 3. Cards & Containers
* **Service Card**: `p-6 border border-primary/10 hover:shadow-luxury transition-shadow duration-400`.
* **Glass Card**: `bg-background/40 backdrop-blur-md border border-white/20`.

## 4. Typography Elements
* **H1**: `font-serif text-5xl md:text-7xl leading-tight`.
* **H2**: `font-serif text-3xl md:text-5xl border-b border-primary/20 pb-4`.
* **Caption**: `font-sans text-[10px] uppercase tracking-[0.2em]`.

## 5. Icons & Shapes
* **Line Icons**: Use thin (1px) stroke icons only.
* **Separators**: 100% width, 1px height, HSL variable opacity.
