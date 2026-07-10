---
name: Vapor Valve
colors:
  surface: '#061423'
  surface-dim: '#061423'
  surface-bright: '#2d3a4b'
  surface-container-lowest: '#020f1e'
  surface-container-low: '#0f1c2c'
  surface-container: '#132030'
  surface-container-high: '#1e2b3b'
  surface-container-highest: '#293646'
  on-surface: '#d6e3f9'
  on-surface-variant: '#bfc8d0'
  inverse-surface: '#d6e3f9'
  inverse-on-surface: '#243142'
  outline: '#89929a'
  outline-variant: '#3f484f'
  surface-tint: '#82cfff'
  primary: '#a1d9ff'
  on-primary: '#00344b'
  primary-container: '#66c0f4'
  on-primary-container: '#004d6c'
  inverse-primary: '#00658d'
  secondary: '#bae72e'
  on-secondary: '#283500'
  secondary-container: '#9fcb00'
  on-secondary-container: '#3f5200'
  tertiary: '#b9de87'
  on-tertiary: '#203600'
  tertiary-container: '#9ec26e'
  on-tertiary-container: '#335007'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#c6e7ff'
  primary-fixed-dim: '#82cfff'
  on-primary-fixed: '#001e2d'
  on-primary-fixed-variant: '#004c6b'
  secondary-fixed: '#c5f33a'
  secondary-fixed-dim: '#aad616'
  on-secondary-fixed: '#161f00'
  on-secondary-fixed-variant: '#3b4d00'
  tertiary-fixed: '#c9ef96'
  tertiary-fixed-dim: '#aed27d'
  on-tertiary-fixed: '#112000'
  on-tertiary-fixed-variant: '#324f06'
  background: '#061423'
  on-background: '#d6e3f9'
  surface-variant: '#293646'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  price-display:
    fontFamily: JetBrains Mono
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  discount-tag:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '800'
    lineHeight: 18px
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
  gutter: 12px
  margin-mobile: 16px
---

## Brand & Style
The brand personality is utilitarian, authoritative, and deeply rooted in PC gaming culture. It prioritizes information density and clarity, mirroring the "library" feel of high-end gaming platforms. The target audience consists of enthusiasts who value data accuracy, historical price trends, and immediate visual cues for value.

The design style is **Corporate / Modern** with a focus on **Tonal Layers**. It avoids excessive ornamentation, instead using color temperature and depth to organize complex datasets. The UI evokes a sense of being an "insider tool"—professional enough for financial tracking but aesthetically aligned with the digital storefronts gamers frequent.

## Colors
The palette is built on a foundation of deep, cool neutrals to reduce eye strain during long browsing sessions. 
- **Primary (#66c0f4):** Used for interactive elements, links, and selection states.
- **Secondary (#a3cf06):** Reserved exclusively for positive price action, such as discounts and "lowest price" indicators.
- **Backgrounds:** Use the deep charcoal (#171a21) for the main canvas and the navy (#1b2838) for primary containers.
- **Surfaces:** The slate blue (#2a475e) serves as a tertiary surface for headers or elevated card states.

## Typography
The system utilizes **Inter** for all UI and narrative text to ensure maximum legibility at small sizes. **JetBrains Mono** is introduced specifically for price points and percentage data, lending a technical, "data-heavy" feel to the financial aspects of the app. 

Headlines should use tighter letter spacing to maintain a compact, punchy look. Labels for categories (e.g., "ON WISH LIST") should be set in uppercase with slight tracking for better scanning.

## Layout & Spacing
The layout follows a **Fluid Grid** model optimized for high-density information. On mobile, a 4-column grid is used with 12px gutters.

Padding within components is kept tight (8px-12px) to maximize the number of visible deals on a single screen. Vertical rhythm is established using an 8px base unit. Elements like game cards should span the full width of the margins or be arranged in a 2-column masonry layout for "Discovery" sections.

## Elevation & Depth
This design system uses **Tonal Layers** rather than heavy shadows to indicate hierarchy. 
- **Level 0 (Background):** #171a21 (Deepest)
- **Level 1 (Cards/Lists):** #1b2838 (Standard surface)
- **Level 2 (Modals/Popovers):** #2a475e (Highest contrast surface)

Subtle 1px inside borders (stroke) should be used on cards using hex #ffffff at 5% opacity to provide definition against the dark background without creating visual clutter.

## Shapes
The shape language is **Soft** (0.25rem/4px). This creates a modern feel that isn't overly "bubbly," maintaining the professional, tool-like aesthetic. 
- **Buttons and Inputs:** 4px radius.
- **Game Artwork/Thumbnails:** 4px radius.
- **Discount Badges:** 2px radius (near-sharp) to differentiate them as "stamps" or "tags."

## Components
### Game Cards
Horizontal layout for search results, vertical for featured lists. Use a 1px border (#2a475e). The right side of the card is reserved for the "Price Block," which groups the original price, the discount badge, and the current price.

### Discount Badges
High-contrast containers using #a3cf06 background with black text. Use `discount-tag` typography. These should appear in the top-left corner of game thumbnails or integrated into price blocks.

### Price Tags
Current prices should use `price-display` (JetBrains Mono). Original prices (strikethrough) should use a muted grey (#67707b) and `body-md` sizing.

### Buttons
- **Primary:** Background #66c0f4, text #171a21, bold weight.
- **Secondary:** Transparent background, 1px stroke of #66c0f4, text #66c0f4.

### Input Fields
Darker than the surface (#171a21), with a subtle #2a475e border. The focus state uses a 2px #66c0f4 border.

### Status Chips
Small, low-profile badges for "New Release," "Historical Low," or "Ending Soon." Use #2a475e background with white `label-caps` text.