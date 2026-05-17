# Garena UI Design System

## Overview

This document outlines the UI Design System for Garena's e-commerce platform, specifically tailored for gaming commerce environments like shop.garena.sg. The system is engineered to facilitate rapid micro-transactions while maintaining the high-stakes excitement of the gaming industry. It balances professional utility with bold, aggressive accents, evoking a sense of reliability and speed essential for gamers.

## Design Principles

The brand personality is **authoritative, energetic, and streamlined**. The visual style is **Corporate / Modern with a High-Contrast edge**, utilizing a "surgical white" canvas to make the primary red brand color and vibrant game assets pop.

## Color Palette

The palette is anchored by a high-intensity **Garena Red**, used strategically for primary actions and brand presence.

-   **Primary Red (#D81A0D):** Reserved for "Call to Action" buttons, active states, and critical brand headers.
-   **Rich Black (#151515):** Used for primary text and high-contrast navigation bars to ground the design.
-   **Premium Gold (#F2B13E):** Utilized exclusively for rewards, special offers, and VIP status indicators.
-   **Neutral White & Greys:** A clean `#FFFFFF` background is paired with `#EFEFEF` for sectioning and containment, ensuring the UI feels airy and organized despite dense content.

### Detailed Color Specifications:

```yaml
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#5d3f3a'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#926f69'
  outline-variant: '#e7bdb6'
  surface-tint: '#c00300'
  primary: '#ae0300'
  on-primary: '#ffffff'
  primary-container: '#d81a0d'
  on-primary-container: '#ffedea'
  inverse-primary: '#ffb4a8'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#734e00'
  on-tertiary: '#ffffff'
  tertiary-container: '#926400'
  on-tertiary-container: '#ffeed9'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410100'
  on-primary-fixed-variant: '#930200'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474646'
  tertiary-fixed: '#ffdeae'
  tertiary-fixed-dim: '#fdbb47'
  on-tertiary-fixed: '#281900'
  on-tertiary-fixed-variant: '#604100'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
  surface-muted: '#EFEFEF'
  border-light: '#E0E0E0'
  danger-red: '#D81A0D'
  premium-gold: '#F2B13E'
```

## Typography

This design system uses **Metropolis** across all levels to maintain a geometric, modern, and technical feel. The typographic hierarchy is designed for quick scanning, prioritizing clarity in transaction amounts and game titles.

-   **Headlines:** Use heavy weights (700-800) with slight negative letter-spacing to create a compact, impactful look.
-   **Labels:** Use uppercase for functional elements like category tags or input headers to differentiate them from body content.
-   **Numerical Data:** Price points and diamond/currency counts should always use the `headline-md` or `headline-lg` weight for maximum visibility.

### Detailed Typography Specifications:

```yaml
typography:
  headline-xl:
    fontFamily: metropolis
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: metropolis
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: metropolis
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 30px
  headline-md:
    fontFamily: metropolis
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
  body-lg:
    fontFamily: metropolis
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: metropolis
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: metropolis
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 20px
  label-sm:
    fontFamily: metropolis
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
```

## Layout & Spacing

The layout utilizes a **12-column fixed grid** on desktop (max-width 1200px) and a **4-column fluid grid** on mobile.

-   **Game Grid:** Game icons are housed in square or 3:4 aspect ratio containers within a flexible grid. On desktop, use a 6-item row; on mobile, transition to a 2-item or 3-item row.
-   **Rhythm:** An 8px base unit governs all padding and margins. Vertical spacing between logical sections (e.g., "Select Game" vs "Select Region") should be a consistent 48px or 64px to prevent visual clutter.
-   **Account Section:** The login and user profile area is pinned to the top right, utilizing a high-contrast background to isolate it from the game browsing area.

### Detailed Spacing Specifications:

```yaml
spacing:
  base-unit: 8px
  margin-mobile: 16px
  margin-desktop: 32px
  gutter: 24px
  container-max-width: 1200px
```

## Elevation & Depth

To maintain a "Clean & Modern" aesthetic, this design system avoids heavy shadows in favor of **Tonal Layers and Low-Contrast Outlines**.

-   **Surface Levels:** The primary background is `#FFFFFF`. Secondary containers (like card backgrounds or sidebar filters) use `#EFEFEF`.
-   **Active States:** Instead of elevation, active cards are indicated by a 2px solid border in the Primary Red.
-   **Floating Elements:** Modals and dropdowns use a single, ultra-diffused "Ambient Shadow" (0px 8px 24px rgba(0,0,0,0.08)) to distinguish them from the base plane without appearing "heavy."

## Shapes

The shape language is **Soft (0.25rem)**, leaning towards a more professional and precise appearance.

-   **Game Icons:** Use a slightly larger `rounded-lg` (0.5rem) to soften the visual impact of high-energy game keyart.
-   **Action Buttons:** Standard buttons use the base 0.25rem corner radius.
-   **Input Fields:** Sharp, clean 0.25rem corners to reinforce a sense of security and structure during the payment process.

### Detailed Rounded Specifications:

```yaml
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
```

## UI Components

### Buttons
-   **Primary:** Solid Primary Red with White text. Bold weight. Minimal 0.25rem rounding.
-   **Secondary:** Solid Black or Outline Red for less critical actions like "View History."
-   **Ghost:** Used for navigation items, turning Red or Light Grey on hover.

### Game Cards
Game cards are the core component. They consist of a vertical stack: a high-resolution image with a subtle 1px inner border, followed by a center-aligned or left-aligned title in `label-bold`.

### Login/Account Section
The account portal should be styled as a distinct "Header Utility" area. When logged out, the "Login" button is a Primary Red ghost button. When logged in, the user avatar and balance are displayed in a contained `#EFEFEF` capsule.

### Inputs & Selection
Payment method selections and top-up amounts should be styled as "Selectable Tiles." When selected, the tile gains a 2px Primary Red border and a small checkmark icon in the top right corner.

### Chips & Tags
Use `#F2B13E` (Gold) backgrounds for "Hot" or "Best Value" tags to draw immediate attention within the grid.

## Mockups/Screenshots

Here's a visual representation of the UI design:

![Garena UI Screenshot](Screenshot%202026-05-17%20212307.png)
