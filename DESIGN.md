---
name: Aura of Elegance
colors:
  surface: '#fff8f5'
  surface-dim: '#e1d8d4'
  surface-bright: '#fff8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2ed'
  surface-container: '#f5ece7'
  surface-container-high: '#efe6e2'
  surface-container-highest: '#e9e1dc'
  on-surface: '#1e1b18'
  on-surface-variant: '#524345'
  inverse-surface: '#34302c'
  inverse-on-surface: '#f8efea'
  outline: '#857374'
  outline-variant: '#d7c1c3'
  surface-tint: '#8c4b55'
  primary: '#8a4853'
  on-primary: '#ffffff'
  primary-container: '#a6606b'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb2bc'
  secondary: '#70585b'
  on-secondary: '#ffffff'
  secondary-container: '#f8d8db'
  on-secondary-container: '#755d5f'
  tertiary: '#655b47'
  on-tertiary: '#ffffff'
  tertiary-container: '#7f735f'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9dd'
  primary-fixed-dim: '#ffb2bc'
  on-primary-fixed: '#3a0915'
  on-primary-fixed-variant: '#70343e'
  secondary-fixed: '#fbdbde'
  secondary-fixed-dim: '#debfc2'
  on-secondary-fixed: '#281719'
  on-secondary-fixed-variant: '#574144'
  tertiary-fixed: '#f0e0c8'
  tertiary-fixed-dim: '#d3c5ad'
  on-tertiary-fixed: '#221b0b'
  on-tertiary-fixed-variant: '#4f4533'
  background: '#fff8f5'
  on-background: '#1e1b18'
  surface-variant: '#e9e1dc'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '400'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 56px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '300'
    lineHeight: 28px
    letterSpacing: 0.01em
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  section-padding: 120px
---

## Brand & Style
The brand personality is defined by grace, exclusivity, and a celebration of femininity. This design system caters to a high-end luxury audience, evoking an emotional response of being pampered and cherished.

The visual direction combines **Glassmorphism** and **Tactile Luxury**. It utilizes the ethereal quality of frosted glass to create depth against organic marble textures, while metallic accents provide a physical sense of weight and value. The overall mood is sophisticated and celebratory, mirroring the meticulous detail of a curated luxury event.

## Colors
The palette is rooted in the warmth of **Rose Gold** and the softness of **Pink Marble**. 

- **Primary (Rose Gold):** Used for key interactive elements, brand signatures, and decorative strokes. It should frequently be applied as a metallic gradient to simulate light reflection.
- **Secondary (Soft Pink Marble):** Serves as the base layer for large surfaces, providing a gentle, inviting backdrop.
- **Accent (Champagne):** Used for delicate highlights, secondary buttons, and subtle divider lines to add a shimmer of luxury.
- **Neutral (Deep Charcoal):** Reserved for high-contrast typography and critical UI markers to ensure legibility against the light, shimmering backgrounds.

Backgrounds should utilize a high-resolution marble texture with integrated gold veins, kept at a low opacity (10-15%) to avoid clashing with foreground content.

## Typography
The typographic scale emphasizes the contrast between editorial classicism and modern clarity.

- **Headings:** While a custom calligraphy script is used for the brand name and decorative "hero" quotes, **Playfair Display** serves as the primary headline font. Its high contrast and elegant serifs communicate authority and style.
- **Body & Labels:** **Montserrat** is used in its lighter weights (300/400) to provide a clean, modern counterpoint to the decorative headings. 
- **Styling Note:** Display text should be treated with generous letter spacing when using Montserrat labels, while Playfair Display should remain tightly tracked to maintain its elegant silhouette.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy for desktop to maintain the "editorial magazine" feel, centering content within a refined 1200px container. 

- **Breathing Room:** Use aggressive whitespace (Section Padding) to separate narrative beats. This prevents the luxury aesthetic from feeling cluttered.
- **Responsive Reflow:** On mobile, margins tighten to 20px, and multi-column cards reflow into a single-column stacked layout. 
- **Rhythm:** All spacing (padding, margins, gutters) is a multiple of the 8px base unit to ensure a harmonious visual rhythm.

## Elevation & Depth
Depth in this design system is achieved through **Glassmorphism** rather than traditional elevation.

- **The Glass Surface:** Content containers use a semi-transparent white fill (40% opacity) with a heavy `backdrop-filter: blur(20px)`. 
- **Shadows:** Avoid harsh black shadows. Use "Rose Shadows"—diffused, multi-layered shadows with a `#B76E79` tint at very low opacity (10-15%). This creates a glow effect rather than a traditional drop shadow.
- **Outlines:** Glass containers should feature a 1px border with a Rose Gold-to-Transparent gradient to simulate the "edge" of a glass pane catching the light.

## Shapes
The shape language is soft and organic, avoiding sharp corners to maintain a gentle, feminine aesthetic.

- **Standard Corners:** Most containers and cards use a `1rem` (16px) radius.
- **Interactive Elements:** Buttons and input fields use a slightly softer approach, but stop short of a full pill shape to keep the design feeling "structured" rather than "casual."
- **Decorative Elements:** Use circular frames for portraits or floral icons to echo the logo's geometry.

## Components
Consistent component styling reinforces the premium nature of the landing page.

- **Primary Buttons:** Features the Rose Gold metallic gradient with white or champagne text. On hover, the gradient should "shimmer" via a background-position shift and a subtle scale increase (1.02x).
- **Glass Cards:** The primary vessel for content. These feature the frosted glass effect, rose-tinted soft shadows, and the 1px gradient border.
- **Input Fields:** Minimalist design with only a bottom border in Rose Gold. When focused, the border glows slightly and a subtle champagne background-fill fades in.
- **Dividers:** Use a "Lotus Divider"—a thin champagne line that breaks in the center for a small rose gold lotus icon or dot.
- **Animations:** All components must enter the viewport using a "Sophisticated Fade-In"—a 0.8s transition that combines a slight upward slide (20px) with a cubic-bezier ease-out opacity change.