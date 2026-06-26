---
name: Royale Vanilla Direct
colors:
  surface: '#fbf9f4'
  surface-dim: '#dbdad5'
  surface-bright: '#fbf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ee'
  surface-container: '#f0eee9'
  surface-container-high: '#eae8e3'
  surface-container-highest: '#e4e2dd'
  on-surface: '#1b1c19'
  on-surface-variant: '#414845'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f1ec'
  outline: '#717974'
  outline-variant: '#c1c8c3'
  surface-tint: '#446558'
  primary: '#002118'
  on-primary: '#ffffff'
  primary-container: '#16372c'
  on-primary-container: '#7ea192'
  inverse-primary: '#abcebf'
  secondary: '#765a0b'
  on-secondary: '#ffffff'
  secondary-container: '#ffd880'
  on-secondary-container: '#795d0f'
  tertiary: '#052200'
  on-tertiary: '#ffffff'
  tertiary-container: '#113903'
  on-tertiary-container: '#77a563'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c6ebda'
  primary-fixed-dim: '#abcebf'
  on-primary-fixed: '#002117'
  on-primary-fixed-variant: '#2c4d41'
  secondary-fixed: '#ffdf9a'
  secondary-fixed-dim: '#e7c26c'
  on-secondary-fixed: '#251a00'
  on-secondary-fixed-variant: '#5a4300'
  tertiary-fixed: '#bff0a6'
  tertiary-fixed-dim: '#a4d48d'
  on-tertiary-fixed: '#052100'
  on-tertiary-fixed-variant: '#275018'
  background: '#fbf9f4'
  on-background: '#1b1c19'
  surface-variant: '#e4e2dd'
typography:
  display-lg:
    fontFamily: EB Garamond
    fontSize: 64px
    fontWeight: '500'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: EB Garamond
    fontSize: 40px
    fontWeight: '500'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  headline-sm:
    fontFamily: EB Garamond
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
  data-mono:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style
The design system reflects a premium B2B export operation, bridging the gap between lush Indonesian vanilla plantations and the precision of international food science. The personality is authoritative yet transparent, positioning the product as a luxury raw material backed by rigorous quality standards.

The visual style is **Scientific Minimalism**. It utilizes high-end editorial layouts—characterized by generous white space and high-contrast typography—while maintaining a structured, functional grid that evokes professional reliability. The interface uses "Quiet Luxury" as a guiding principle: avoiding excessive ornamentation in favor of perfect alignment, crisp edges, and documentary-style macro photography that emphasizes texture and purity.

## Colors
The palette is rooted in the natural lifecycle of the vanilla orchid and the professional rigor of the export industry.

- **Primary (Deep Forest):** Used for navigation headers, primary buttons, and heavy structural elements. It represents the depth of the Indonesian canopy and provides an authoritative grounding.
- **Secondary (Vanilla Gold):** Reserved for high-value signals, premium tiering, and subtle interactive highlights. It should be used sparingly to maintain its "prestige" impact.
- **Accent (Leaf Green):** Dedicated to growth indicators, certifications, and "In Stock" status badges.
- **Background (Ivory):** The primary canvas. This off-white provides a warmer, more sophisticated feel than pure white, reducing eye strain during long procurement reviews.
- **Text (Charcoal):** Provides high legibility for technical specifications and contract details.

## Typography
This design system employs a classic serif/sans-serif pairing to communicate the balance of heritage and modern logistics.

**EB Garamond** (Heads): Used for all editorial content, page titles, and section headers. It brings a sense of history and premium quality.
**Inter** (Body & Interface): Used for technical specs, forms, and navigation. It ensures clarity and a modern, scientific feel.

For B2B transparency, use `label-caps` for metadata (e.g., MOISTURE CONTENT, VANILLIN PERCENTAGE) to create a distinct visual hierarchy between narrative text and technical data.

## Layout & Spacing
The layout follows a strict 12-column professional grid. To maintain a luxury feel, whitespace is treated as a functional element rather than "empty" space.

- **Desktop:** Utilize wide margins (64px) to center-align the content container, ensuring high-end photography has room to breathe.
- **Section Gaps:** Use large vertical spacing (120px) between major thematic blocks to allow the user to digest technical information without feeling overwhelmed.
- **Data Grids:** For product specifications, use a 4-column sub-grid within cards to present laboratory results and batch numbers clearly.

## Elevation & Depth
Depth is created through **Tonal Layers** rather than aggressive shadows. 

- **Surface Tiers:** Use subtle shifts from the Ivory background to a slightly lighter pure white for interactive cards.
- **Shadows:** When necessary, use "Ambient Shadows"—extremely low-opacity (4-8%) Deep Forest tints with a wide blur radius (20px+) to make components appear as if they are resting softly on a surface.
- **Dividers:** Use 1px solid lines in a lightened version of the Primary color (10% opacity) to separate technical data without breaking the visual flow.

## Shapes
In alignment with the scientific and professional nature of the brand, the design system utilizes **Sharp (0px)** corners for all primary UI elements. 

The 90-degree angles suggest precision, architectural stability, and the formal nature of B2B contracts. This applies to buttons, input fields, images, and card containers. The only exception is for circular avatars or specific certification seals.

## Components

### Buttons
- **Primary:** Solid Deep Forest (#16372C) with Ivory text. Sharp corners.
- **Secondary:** Outlined 1px Deep Forest or Vanilla Gold. 
- **Interaction:** On hover, primary buttons shift to a slightly lighter forest green; text remains static.

### Input Fields & Selects
- Transparent backgrounds with a 1px Charcoal bottom border only (minimalist style) or a full 1px light-grey border.
- Labels use `label-caps` and sit above the field.

### Data Cards
- Used for batch details and product variants. 
- White background, sharp corners, 1px subtle divider between the "Macro Image" header and the "Technical Spec" body.

### Status Badges
- Small, rectangular tags using Leaf Green for "Certified Organic" or "Ready for Export." 
- Use `label-caps` for the text inside badges.

### Lists
- Unordered lists use a small "Vanilla Gold" square bullet rather than a standard circle to maintain the sharp geometric theme.

### Quality Certificates
- A dedicated component to display ISO or Organic certifications. These should be grayscale by default, turning to their natural brand colors only on hover to maintain the UI’s aesthetic integrity.