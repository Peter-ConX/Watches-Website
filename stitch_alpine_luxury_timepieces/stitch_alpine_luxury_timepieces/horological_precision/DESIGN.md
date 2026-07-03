---
name: Horological Precision
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#c5c6ca'
  on-secondary: '#2e3034'
  secondary-container: '#47494d'
  on-secondary-container: '#b7b8bc'
  tertiary: '#ffffff'
  on-tertiary: '#313030'
  tertiary-container: '#e5e2e1'
  on-tertiary-container: '#656464'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#e2e2e6'
  secondary-fixed-dim: '#c5c6ca'
  on-secondary-fixed: '#1a1c1f'
  on-secondary-fixed-variant: '#45474a'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '300'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '300'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.15em
  mono-metric:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
spacing:
  unit: 4px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 20px
  max-width: 1440px
---

## Brand & Style

This design system embodies the rigorous discipline of Swiss horology—where luxury is defined by precision, heritage, and the mastery of mechanical complexity. The brand personality is quiet but authoritative, catering to a discerning audience that values technical excellence over ostentation.

The visual style is a fusion of **High-End Minimalism** and **Corporate Modernity**. It relies on a mathematical grid to convey order, while utilizing macro-photography of watch movements to provide a tactile, human connection to the craft. The emotional response should be one of "timelessness"—a digital experience as enduring and stable as a mechanical caliber. Whitespace is used as a luxury commodity, giving content room to breathe and emphasizing the exclusivity of the products.

## Colors

The palette is strictly monochromatic to mirror the materials of fine watchmaking: brushed steel, polished silver, and deep obsidian dials. 

- **Primary (White):** Used for critical typography and high-contrast calls to action. It represents the "sparkle" of a polished watch hand.
- **Secondary (Cool Silver):** A technical gray used for supporting text, dividers, and subtle borders. It mimics the sheen of stainless steel.
- **Tertiary (Charcoal):** Used for elevated surface containers and structural elements that sit slightly above the background.
- **Neutral (Deep Black):** The foundation. A pure, deep black creates a high-end "vault" feel, making imagery and white text pop with maximum clarity.

## Typography

Typography functions as the primary decorative element. We use a high-contrast serif for editorial storytelling and a systematic sans-serif for technical data.

- **Headlines:** Use Playfair Display in Light or Regular weights. The goal is an editorial look that feels like a premium print magazine. Letter spacing should be slightly tight for large headings to maintain visual tension.
- **Body:** Inter provides a clean, neutral balance to the serif headers. It ensures that technical specifications and brand stories remain highly legible even at small sizes.
- **Labels:** Use uppercase Inter with generous letter spacing (15%) for category labels and small metadata to evoke the precision of a watch dial’s printed markings.

## Layout & Spacing

The layout is governed by a **12-column fixed grid** on desktop, shifting to a **4-column fluid grid** on mobile. The spacing rhythm is based on a 4px baseline, but emphasizes large, "unnecessary" gaps to signify luxury.

- **Vertical Rhythm:** Sections are separated by large blocks of whitespace (typically 120px - 160px) to force focus on one concept at a time.
- **Dividers:** Use ultra-thin (0.5px or 1px) lines in Cool Silver (#A8A9AD) to separate content sections. These dividers should feel as sharp as a machined edge.
- **Grid Alignment:** Elements must strictly align to grid edges. Images should either span the full width or exactly half the grid, never breaking the alignment unless for specific macro-detail callouts.

## Elevation & Depth

To maintain a minimal and high-end aesthetic, this design system avoids traditional drop shadows. Depth is achieved through **Tonal Layers** and **Macro Photography Focus**.

- **Surfaces:** The background is the lowest level (#0A0A0A). Secondary information lives on Charcoal (#1A1A1A) surfaces.
- **Ghost Borders:** Instead of shadows, use low-opacity white or silver borders (10-15% opacity) to define interactive areas or container edges.
- **Visual Depth:** Depth is created by the imagery itself. Macro shots with shallow depth of field (bokeh) create a sense of three-dimensional space behind the flat UI elements.

## Shapes

The shape language is strictly **Sharp (0px)**. Rounding is avoided to maintain the architectural and mechanical feel of the brand. Every button, input field, and image container must have 90-degree corners, suggesting the precision of a diamond-cut watch case.

## Components

- **Buttons:** Primary buttons are "ghost style" with a 1px white border and no fill. On hover, they fill with white and invert the text to black. Secondary buttons are simple underlined text in `label-caps`.
- **Inputs:** Underlined only (bottom border), no box. Labels sit above the line in `label-caps`. Focus state is indicated by a shift from silver to white border color.
- **Cards:** Cards do not have background fills or shadows. They are defined by their contents and separated by thin vertical or horizontal dividers.
- **Chips:** Small, rectangular tags with a 1px silver border, used for technical specs (e.g., "72H POWER RESERVE").
- **Lists:** Technical data is presented in a two-column key-value format (Key: `label-caps`, Value: `body-md`) separated by a subtle horizontal divider.
- **Imagery:** Every page must feature at least one high-resolution macro shot of a watch movement or dial detail, acting as a centerpiece for the layout.