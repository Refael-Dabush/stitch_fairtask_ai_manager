---
name: Modern Enterprise
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#434655'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#505f76'
  on-secondary: '#ffffff'
  secondary-container: '#d0e1fb'
  on-secondary-container: '#54647a'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#d3e4fe'
  secondary-fixed-dim: '#b7c8e1'
  on-secondary-fixed: '#0b1c30'
  on-secondary-fixed-variant: '#38485d'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  h1:
    fontFamily: Manrope
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Manrope
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
  label-xs:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.01em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 20px
  container-margin: 32px
---

## Brand & Style

This design system is engineered for high-stakes task orchestration within enterprise environments. The brand personality is rooted in **Reliability**, **Intelligence**, and **Organization**. The visual language follows a **Corporate Modern** aesthetic, prioritizing clarity and functional efficiency over decorative elements.

The UI leverages a structured hierarchy with significant whitespace to reduce cognitive load during complex data management. By blending the precision of a data-heavy dashboard with the approachability of soft corners and subtle depth, the system fosters a sense of calm control. Every element is optimized for Right-to-Left (RTL) locales, ensuring that the Hebrew-speaking user experience feels native, logical, and fluid.

## Colors

The palette is anchored by a calm, authoritative primary blue, selected to evoke trust and professional stability. Neutral grays are utilized to build structural layers and secondary text, ensuring that the primary actions remain the focal point.

Status colors are high-chroma but balanced, designed to be instantly recognizable in an admin context without causing visual fatigue. The background strategy uses a cool-toned white-to-gray spectrum to define different functional areas of the dashboard, supporting high data density without clutter.

## Typography

This design system utilizes **Manrope** for headlines to provide a modern, refined character that remains professional. For body copy and interface labels, **Inter** is the standard due to its exceptional legibility at small sizes and its robust support for Hebrew characters.

The typographic scale emphasizes a clear vertical rhythm. In RTL (Hebrew) contexts, line-heights are slightly increased (approx. 5-10%) to account for the unique vertical metrics of Hebrew letterforms, ensuring that text remains breathable and easy to scan in dense task lists.

## Layout & Spacing

The layout utilizes a **Fixed-Fluid Hybrid Grid**. Sidebars and navigation menus occupy fixed widths, while the primary workspace fluidly adapts to the viewport width to maximize data visibility. A 12-column system is used for dashboard layouts, with a 20px gutter to maintain separation between dense data modules.

For RTL layouts, the grid orientation is mirrored: the primary navigation resides on the right, and the content flows from right to left. Spacing is strictly based on a 4px baseline grid to ensure mathematical harmony across all components.

## Elevation & Depth

Visual hierarchy is established through **Tonal Layering** and **Ambient Shadows**. The design system avoids heavy shadows, opting instead for light, diffused blurs that suggest depth without creating visual noise.

*   **Level 0 (Base):** The primary background color, usually the most neutral gray.
*   **Level 1 (Cards/Surface):** White surfaces with a soft 1px border (#E2E8F0).
*   **Level 2 (Dropdowns/Modals):** Elements that float above the surface use a subtle shadow (Y: 4px, Blur: 12px, Opacity: 6% Black) to indicate interactivity.
*   **Active States:** Interactive elements like pressed buttons or selected list items use tonal shifts (darkening or lightening) rather than shadow changes.

## Shapes

The design system employs **Soft Corners** to balance the rigidity of enterprise data. A base radius of 0.25rem (4px) is applied to most UI components including input fields, buttons, and small containers. For larger containers like cards and dashboard modules, a `rounded-lg` (8px) radius is used to create a modern, approachable feel. This subtle rounding maintains the professional "Grid" feel while making the interface feel less clinical.

## Components

### Buttons
Primary buttons use a solid fill of the Primary Blue with white text. Secondary buttons use a light gray ghost style with a subtle border. All buttons feature a 4px corner radius and clear hover/active states via color tinting.

### Input Fields & Controls
Form fields are defined by a light gray border that thickens and changes to Primary Blue on focus. Labels are always positioned above the input, aligned to the right for RTL support. Checkboxes and radios use the Primary Blue for their selected state to ensure high visibility.

### Cards & Modules
Cards are the primary container for dashboard data. They feature a white background, an 8px corner radius, and a very subtle 1px border. Card headers should be separated by a light horizontal divider to segment titles from content.

### Task Chips & Status Indicators
Status chips use a "subtle fill" approach: a very light background version of the status color (e.g., light green) with dark, high-contrast text in the same hue. This ensures accessibility while maintaining the "Modern Enterprise" look.

### Data Tables
Tables are optimized for density. Row heights are kept tight, and cell padding is biased horizontally. Alternating row colors (zebra striping) are used sparingly to guide the eye across wide datasets in the admin view.