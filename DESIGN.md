---
name: Ackerman Iron & Earth
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#414844'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#727974'
  outline-variant: '#c1c8c2'
  surface-tint: '#456556'
  primary: '#042419'
  on-primary: '#ffffff'
  primary-container: '#1b3a2d'
  on-primary-container: '#83a493'
  inverse-primary: '#accebc'
  secondary: '#a63b10'
  on-secondary: '#ffffff'
  secondary-container: '#fd7a4c'
  on-secondary-container: '#681d00'
  tertiary: '#221f15'
  on-tertiary: '#ffffff'
  tertiary-container: '#383429'
  on-tertiary-container: '#a39c8e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c7ebd8'
  primary-fixed-dim: '#accebc'
  on-primary-fixed: '#012115'
  on-primary-fixed-variant: '#2e4d3f'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#ffb59d'
  on-secondary-fixed: '#390c00'
  on-secondary-fixed-variant: '#832600'
  tertiary-fixed: '#eae2d2'
  tertiary-fixed-dim: '#cdc6b6'
  on-tertiary-fixed: '#1f1b12'
  on-tertiary-fixed-variant: '#4b463b'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  headline-xl:
    fontFamily: Barlow Condensed
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Barlow Condensed
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Barlow Condensed
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Barlow Condensed
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Roboto Flex
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Roboto Flex
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Roboto Flex
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  section-gap: 80px
---

## Brand & Style
The design system is built on the principles of reliability, grit, and blue-collar authority. It avoids the polished, fragile aesthetics of Silicon Valley in favor of a "Tools-of-the-Trade" visual language. The brand personality is honest and direct—evoking the feeling of a heavy-duty workbench or a well-maintained piece of industrial equipment. 

The style utilizes **Industrial Minimalism**: a blend of high-contrast typography, structural grid lines, and a utilitarian layout. Every element should feel heavy and permanent. The design system prioritizes "Work-First" functionality, ensuring that information regarding service, trust, and contact is never obscured by decorative flair.

## Colors
The palette is grounded in earthy, masculine tones that represent the physical nature of HVAC work.
- **Deep Forest Green (Primary):** Used for primary actions, branding headers, and status indicators. It represents growth and the "Environment" aspect of climate control.
- **Burnt Sienna (Accent):** Reserved for high-priority calls to action, emergency service alerts, and heating-related iconography.
- **Off-White/Cream (Background):** Replaces clinical whites with a warmer, more approachable "canvas" that feels like heavy-duty paper or limestone.
- **Charcoal Iron (Text):** Used for all primary legibility. It provides a softer but equally authoritative alternative to pure black.
- **Light Stone (Neutral):** Used for structural boundaries, secondary containers, and background textures to provide subtle depth without using shadows.

## Typography
The typography strategy is built on the contrast between industrial impact and mechanical precision. 

Headings utilize **Barlow Condensed** in heavy weights. The condensed nature of the font allows for large, impactful headlines that feel like stamped metal or vintage technical manuals. All primary headlines should be set in uppercase to maximize authority and "grit."

Body text is set in **Roboto Flex**. Its systematic and neutral construction ensures high readability across long-form service descriptions or technical specifications. Use tight letter-spacing for headlines to increase visual density, while maintaining generous line-heights for body text to ensure clarity for users who may be viewing the interface in high-glare outdoor environments.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy to maintain a sense of structural integrity. 

- **Desktop:** A 12-column grid with a maximum container width of 1280px. Use 24px gutters to allow elements enough room to breathe without losing their "solid" connection to the grid.
- **Mobile:** A 4-column fluid grid with 16px margins. 
- **Rhythm:** All spacing (padding, margins, component heights) must be multiples of the 8px base unit.

Components should be aligned to a strict vertical axis. Avoid staggered or "masonry" layouts; instead, use block-based stacking that mimics the compartmentalized nature of a mechanical blueprint. Large section gaps (80px+) are encouraged to separate service categories clearly.

## Elevation & Depth
This design system rejects soft, ambient shadows in favor of **Tonal Layers** and **Low-Contrast Outlines**. 

Depth is communicated through the stacking of surfaces. The base layer is the Off-White background. Level 1 containers (cards) use the Light Stone neutral color with a subtle 1px "Charcoal" border at 10% opacity. 

To emphasize an element's importance (like a primary CTA or a "Request Service" card), use a **Hard Offset Shadow**: a solid, non-blurred 4px offset in Charcoal Iron or Deep Forest Green. This creates a "cut-out" or "stamped" effect that reinforces the rugged, tactile nature of the brand. Backdrop blurs should not be used, as they feel too "digital" for this industrial context.

## Shapes
Shapes are intentionally conservative and sturdy. The system uses a **Soft (0.25rem)** corner radius for standard UI elements like buttons and input fields. This provides just enough refinement to feel modern while maintaining the appearance of heavy-duty rectangular equipment. 

Avoid circles or high-roundedness (pill shapes) except for specific status indicators or "Trust Badges." Large containers and hero sections should remain sharp-cornered (0px) to maximize the "architectural" feel of the interface.

## Components
- **Buttons:** Rectangular with a 0.25rem radius. Primary buttons are Deep Forest Green with White text; Accent buttons (Emergency) are Burnt Sienna. Use heavy, uppercase Barlow Condensed for button labels.
- **Input Fields:** Thick 2px Charcoal Iron borders. Backgrounds should be pure white or very light stone to contrast against the cream background. Labels should sit above the field in uppercase Roboto Flex.
- **Cards:** Use Light Stone backgrounds with hard 1px borders. Header sections of cards can be capped with a Deep Forest Green "title bar" to mimic the look of a technical clipboard.
- **Trust Badges:** Circular or shield-shaped elements containing "Certified," "Licensed," or "Insured" text. These should use the Burnt Sienna color sparingly to draw the eye to credibility markers.
- **Contact Strips:** A persistent, high-contrast bar (Deep Forest Green) at the top or bottom of the screen featuring the phone number in a large, bold Barlow Condensed font.
- **Lists:** Use "check-mark" icons in Deep Forest Green for service lists to reinforce the concept of completed, reliable work.