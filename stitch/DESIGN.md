---
name: Cyber-Kinetic Arcade
colors:
  surface: '#0d1515'
  surface-dim: '#0d1515'
  surface-bright: '#323b3b'
  surface-container-lowest: '#071010'
  surface-container-low: '#151d1d'
  surface-container: '#192121'
  surface-container-high: '#232c2b'
  surface-container-highest: '#2e3636'
  on-surface: '#dbe4e3'
  on-surface-variant: '#b9cac9'
  inverse-surface: '#dbe4e3'
  inverse-on-surface: '#293232'
  outline: '#839493'
  outline-variant: '#3a4a49'
  surface-tint: '#00dddd'
  primary: '#ffffff'
  on-primary: '#003737'
  primary-container: '#00fbfb'
  on-primary-container: '#007070'
  inverse-primary: '#006a6a'
  secondary: '#ffe2ab'
  on-secondary: '#402d00'
  secondary-container: '#ffbf00'
  on-secondary-container: '#6d5000'
  tertiary: '#ffffff'
  on-tertiary: '#5b005b'
  tertiary-container: '#ffd7f5'
  on-tertiary-container: '#b300b3'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#00fbfb'
  primary-fixed-dim: '#00dddd'
  on-primary-fixed: '#002020'
  on-primary-fixed-variant: '#004f4f'
  secondary-fixed: '#ffdfa0'
  secondary-fixed-dim: '#fbbc00'
  on-secondary-fixed: '#261a00'
  on-secondary-fixed-variant: '#5c4300'
  tertiary-fixed: '#ffd7f5'
  tertiary-fixed-dim: '#ffabf3'
  on-tertiary-fixed: '#380038'
  on-tertiary-fixed-variant: '#810081'
  background: '#0d1515'
  on-background: '#dbe4e3'
  surface-variant: '#2e3636'
typography:
  display-lg:
    fontFamily: sora
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: sora
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
  headline-md:
    fontFamily: sora
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: jetbrainsMono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: jetbrainsMono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

This design system is built for high-velocity interaction and immediate visual impact, drawing inspiration from retro-futuristic arcade interfaces and cyberpunk aesthetics. It targets a demographic that values speed, precision, and a "high-tech, low-life" aesthetic. 

The visual style is **High-Contrast / Vaporwave** mixed with **Glassmorphism**. It utilizes deep, immersive backgrounds to make neon accents "pop" with an emissive quality. The UI should feel like a physical terminal—tactile, responsive, and alive with energy. Every interaction should evoke a sense of digital momentum, using glows and sharp contrasts to guide the eye through dense information environments.

## Colors

The palette is anchored in **Deep Space (#0B0E14)** to provide maximum contrast for neon elements. 

- **Primary (Neon Cyan):** Used for "pulses," active states, and primary actions. It represents flow and connectivity.
- **Secondary (Amber):** Reserved for "blockers," warnings, or critical alerts that require immediate attention.
- **Surface (Midnight Navy):** Used for glassmorphic panels and secondary containers to create depth without breaking the dark immersion.
- **Accents:** Neon Magenta is used sparingly for decorative elements or tertiary data points to complete the retrowave spectrum.

All interactive elements must utilize an outer glow (box-shadow) using the primary or secondary color to simulate light emission.

## Typography

The typographic hierarchy balances futuristic character with extreme legibility. 

- **Headlines:** Uses **Sora** for its geometric, high-tech feel. Large display type should be tightly tracked and bold to command attention.
- **Body:** Uses **Inter** for its neutral, highly readable qualities, ensuring that dense data remains accessible despite the vibrant surroundings.
- **UI Labels/Data:** Uses **JetBrains Mono** to reinforce the "terminal" aesthetic. The monospaced nature helps in aligning data points and gives the UI a technical, precise vibe.

All headlines should have a subtle text-shadow of the primary color when used in a "Hero" context to simulate a CRT bleed effect.

## Layout & Spacing

The layout follows a **Fluid Grid** model with a hard-coded 8px baseline rhythm. 

- **Desktop:** A 12-column grid with generous 24px gutters. Content is typically housed in "modules" that can span multiple columns. 
- **Mobile:** A 4-column grid with 16px margins. Elements stack vertically, but maintain horizontal "scan-line" separators.
- **Logic:** Spacing is used to create "zones" of information. Use `lg` and `xl` spacing to separate major content blocks, while `sm` and `xs` are used for internal component architecture to maintain a dense, high-information-density feel.

## Elevation & Depth

Depth is achieved through **Glassmorphism** and **Emissive Lighting** rather than traditional shadows.

1.  **Level 0 (Background):** Deep Space (#0B0E14) - the void.
2.  **Level 1 (Sub-surface):** Midnight Navy (#1A1F2B) with 40% opacity and a 12px backdrop blur.
3.  **Level 2 (Floating):** Surface color with 60% opacity, 20px backdrop blur, and a 1px inner border of 20% white to catch "rim light."
4.  **Interaction:** Elements do not "lift" with shadows; instead, they "energize." On hover or focus, an element’s border-color increases in brightness and gains an outer glow (bloom) of the primary cyan or secondary amber.

## Shapes

The design system utilizes **Sharp (0px)** roundedness to maintain a precise, aggressive, and industrial look. 

While containers are strictly rectangular, certain interactive triggers (like "Action" buttons) may use a 45-degree chamfer on one or more corners to break the monotony and lean into the futuristic sci-fi aesthetic. Large panels should feel like rigid sheets of glass or metal.

## Components

- **Buttons:** Sharp-edged with a 1px solid border of the primary color. Fill is transparent or 10% primary color. On hover: 100% primary color fill, black text, and a "shimmer" (a high-speed diagonal white gradient sweep).
- **Chips/Status Tags:** Small, monospaced text inside a thick left-hand border of the status color (Cyan for active, Amber for blocked).
- **Input Fields:** Bottom-border only by default, turning into a full 1px glow-border on focus. Placeholder text uses the label font in a dimmed grey.
- **Cards/Panels:** Semi-transparent Midnight Navy with backdrop-blur. The top-left corner often features a small "ID tag" or "Serial Number" in JetBrains Mono to enhance the technical feel.
- **Progress Bars:** Known as "Pulse Tracks." They should be segmented (dashed) rather than a solid line, with the "filled" segments glowing intensely.
- **Checkboxes/Radios:** Square-only. When checked, they should fill with a "crosshair" or "X" pattern rather than a checkmark to fit the arcade theme.