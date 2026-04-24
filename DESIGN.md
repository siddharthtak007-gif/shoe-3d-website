---
name: Cinematic Wilderness
colors:
  surface: '#101414'
  surface-dim: '#101414'
  surface-bright: '#363a3a'
  surface-container-lowest: '#0b0f0f'
  surface-container-low: '#181c1c'
  surface-container: '#1c2020'
  surface-container-high: '#272b2b'
  surface-container-highest: '#313535'
  on-surface: '#e0e3e2'
  on-surface-variant: '#becab7'
  inverse-surface: '#e0e3e2'
  inverse-on-surface: '#2d3131'
  outline: '#899483'
  outline-variant: '#3f4a3b'
  surface-tint: '#77dd6a'
  primary: '#77dd6a'
  on-primary: '#003a03'
  primary-container: '#3fa539'
  on-primary-container: '#003202'
  inverse-primary: '#006e0c'
  secondary: '#ffb5a0'
  on-secondary: '#601400'
  secondary-container: '#ff5625'
  on-secondary-container: '#541100'
  tertiary: '#abcdcd'
  on-tertiary: '#143535'
  tertiary-container: '#769797'
  on-tertiary-container: '#0c2f2f'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#92fa83'
  primary-fixed-dim: '#77dd6a'
  on-primary-fixed: '#002201'
  on-primary-fixed-variant: '#005307'
  secondary-fixed: '#ffdbd1'
  secondary-fixed-dim: '#ffb5a0'
  on-secondary-fixed: '#3b0900'
  on-secondary-fixed-variant: '#872000'
  tertiary-fixed: '#c6e9e9'
  tertiary-fixed-dim: '#abcdcd'
  on-tertiary-fixed: '#002020'
  on-tertiary-fixed-variant: '#2c4c4c'
  background: '#101414'
  on-background: '#e0e3e2'
  surface-variant: '#313535'
typography:
  display-xl:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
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
  container-padding: 32px
  gutter: 24px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

This design system targets high-end outdoor enthusiasts who demand the same level of precision from their gear as they do from their digital experiences. The aesthetic is defined as **Cinematic Glassmorphism**, blending the rugged atmosphere of the deep wilderness with the refined clarity of high-fidelity 3D rendering.

The UI evokes an emotional response of "Professional Exploration"—feeling both technologically advanced and grounded in nature. By leveraging Unreal Engine 5-inspired lighting and depth of field, the interface creates a sense of physical presence. The style utilizes translucent surfaces to mimic high-tech tactical HUDs, while soft, ambient shadows ensure the depth feels natural rather than artificial.

## Colors

The palette is optimized for a dark-mode-first environment to simulate twilight or deep forest lighting conditions. 

- **Primary (Forest Green):** Used for primary actions and success states, symbolizing the environment.
- **Secondary (Sunset Orange):** A high-visibility accent reserved for critical call-to-actions, alerts, and active tracking markers, providing a sharp contrast to the dark surroundings.
- **Tertiary (Slate Grey):** The foundation for surface layers and structural elements, providing a cool, metallic undertone.
- **Background:** A deep, near-black charcoal (#0D1111) is used to maximize the "pop" of 3D icons and glass effects.

## Typography

This design system utilizes **Inter** for its utilitarian precision and exceptional readability in varied lighting conditions. The typographic hierarchy is designed to mirror technical instrumentation. 

Headlines use tight tracking and heavy weights to command attention, while body text maintains generous line height for legibility against translucent backgrounds. Labels are frequently used in uppercase with increased letter spacing to evoke the feeling of mapped coordinates or gear specifications.

## Layout & Spacing

The layout philosophy follows a **Fixed-Fluid Hybrid Grid**. Main content areas are constrained to a maximum width to maintain readability, while atmospheric elements like blurred background textures and 3D icons are allowed to bleed into the edges of the frame.

Spacing is generous, prioritizing "visual breathability" to reflect the openness of the outdoors. A consistent 8px base unit drives all padding and margin decisions, ensuring that even complex data-heavy screens maintain a structured, rhythmic feel.

## Elevation & Depth

Depth is the primary driver of the visual hierarchy in this design system. It is achieved through three specific techniques:

1.  **Backdrop Blurs:** Every surface container uses a `20px` to `40px` Gaussian blur with a low-opacity Slate Grey fill (`rgba(47, 79, 79, 0.4)`).
2.  **Inner Glow / Rim Lighting:** To simulate Unreal Engine lighting, glass panels feature a 1px internal white stroke on the top and left edges to catch "light," and a darker 1px stroke on the bottom and right.
3.  **Z-Axis Shadows:** Higher elevation elements cast extremely large, soft, low-opacity shadows (`blur: 60px, spread: -10px, opacity: 0.5`) to create a floating effect.
4.  **Field of View:** Background elements are intentionally blurred when modals or overlays are active, simulating a shallow depth-of-field lens effect.

## Shapes

The shape language balances organic curves with industrial precision. A **Rounded (2)** setting is applied to most containers, providing a modern, premium feel that avoids the "cheapness" of fully pill-shaped buttons or the "aggressiveness" of sharp corners.

Progress bars and sliders should use rounded caps, while specialized 3D icons for gear (e.g., backpacks, compasses) should feature hyper-realistic textures with soft edges to integrate seamlessly with the glass UI.

## Components

### Buttons
Primary buttons use a solid Forest Green fill with a subtle "inner glow" on the top edge. Secondary buttons use the glassmorphic style with a semi-transparent Slate Grey fill and a white "rim light" border.

### 3D Gear Icons
These are the centerpiece of the system. Icons are not flat vectors; they are ultra-realistic 3D renders with cinematic lighting. They should appear to sit "behind" or "inside" the glass containers, interacting with the translucency.

### Cards & Containers
Cards feature the signature backdrop blur. They do not have solid backgrounds; they rely on the texture of the imagery behind them, filtered through the frosted glass effect.

### Input Fields
Inputs are minimalist, defined only by a bottom-border "shelf" in Slate Grey. When focused, the shelf glows in Sunset Orange with a soft outer neon-diffuse effect.

### Chips & Tags
Used for gear specs (e.g., "Waterproof," "Ultra-light"). These are small, pill-shaped glass elements with high-contrast Label-Caps typography.

### Additional Components
- **Topographic Maps:** Interactive maps should use a dark mono-style with orange path-finding lines.
- **Depth-of-Field Modals:** When a user selects a gear item, the rest of the UI blurs significantly to pull the 3D asset into the foreground.