---
name: Living Green Market
colors:
  surface: '#e8ffee'
  surface-dim: '#bae4c9'
  surface-bright: '#e8ffee'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#d3fee2'
  surface-container: '#cdf8dc'
  surface-container-high: '#c8f2d6'
  surface-container-highest: '#c2ecd1'
  on-surface: '#002112'
  on-surface-variant: '#3f4940'
  inverse-surface: '#103725'
  inverse-on-surface: '#d0fbdf'
  outline: '#6f7a6f'
  outline-variant: '#bfc9bd'
  surface-tint: '#106d39'
  primary: '#006030'
  on-primary: '#ffffff'
  primary-container: '#247a45'
  on-primary-container: '#b0ffc2'
  inverse-primary: '#84d99a'
  secondary: '#8b5000'
  on-secondary: '#ffffff'
  secondary-container: '#fea541'
  on-secondary-container: '#6d3e00'
  tertiary: '#3e5c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#517600'
  on-tertiary-container: '#cffc81'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#a0f5b4'
  primary-fixed-dim: '#84d99a'
  on-primary-fixed: '#00210c'
  on-primary-fixed-variant: '#005228'
  secondary-fixed: '#ffdcbe'
  secondary-fixed-dim: '#ffb870'
  on-secondary-fixed: '#2c1600'
  on-secondary-fixed-variant: '#693c00'
  tertiary-fixed: '#c5f177'
  tertiary-fixed-dim: '#a9d55f'
  on-tertiary-fixed: '#131f00'
  on-tertiary-fixed-variant: '#354e00'
  background: '#e8ffee'
  on-background: '#002112'
  surface-variant: '#c2ecd1'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '800'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '500'
    lineHeight: 24px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  price-display:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '800'
    lineHeight: 32px
    letterSpacing: -0.02em
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '700'
    lineHeight: 18px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.03em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-mobile: 0.75rem
  margin: 1.5rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style

This design system establishes an agricultural direct-to-retailer commerce experience rooted in the agricultural heartland of South India. The brand mood strikes a balance between grounded earthiness and contemporary operational efficiency: warm, dependable, transparent, and vibrant. It avoids overly sanitized enterprise fintech aesthetics in favor of a sunlit, harvest-grounded palette that feels authentic to farmers (Vyavasayigal) and urban retail vendors (Mandi merchants and Kirana owners).

The overall design movement is **Warm Tactile Minimalism**:
- Generous, organic touch surfaces designed for field visibility under direct sunlight.
- High-contrast visual hierarchy prioritizing iconographic and color cues to support varying bilingual literacy levels.
- Tactile visual affordances (elevated cream-and-white card beds, deep organic borders, high-impact CTA containers) that evoke the feel of organized physical produce crates.

## Colors

The palette balances lush agricultural vitality with functional market readability:

- **Primary Green (`#247A45`)**: Symbolizes mature crop vigor, reliability, and transactional integrity. Applied to main navigation anchors, primary confirmation flows, verified farmer tags, and core headers.
- **Secondary / Harvest Orange (`#F29B38`)**: Evokes early-morning harvest, mandi auctions, and time-critical transactions. Reserved for critical calls to action, urgent inventory bids, and pending pickup alerts.
- **Tertiary / Fresh Lime (`#B7E36B`)**: Represents tender shoots, newly listed harvests, quality grades (Grade A), and positive status tags. Pair with deep forest text to preserve contrast.
- **Deep Forest (`#173D2A`)**: The principal dark neutral. Replaces harsh blacks with an organic deep chlorophyll tone for body text, price units, structural dividing lines, and dominant headers.
- **Canvas Base (`#FFF8E9`)**: A sun-warmed grain cream that reduces glare under outdoor sunlight compared to stark white.
- **Surface Layer (`#FFFFFF`)**: Pure white reserved for cards and modular panels to provide clean product separation over the cream canvas.
- **Border Stroke (`#E8E1CE`)**: A low-contrast oat tone used to delineate product grids without visual clutter.

## Typography

The typography scale utilizes **Plus Jakarta Sans**, chosen for its friendly geometric curves, broad apertures, and exceptional legibility at rapid glances. In multilingual regional deployment, it pairs natively with system fonts like **Noto Sans Tamil** by aligning x-heights and line-weight profiles.

Rules of usage:
- Minimum readable body copy is capped at `14px` (`body-sm`) to ensure complete accessibility for users with developing literacy or presbyopia in outdoor environments.
- Critical transaction details (e.g., metric weights in quintals/kg, prices in ₹) must use `price-display` or `headline-md` paired with prominent currency signs.
- All headers default to `#173D2A` (Deep Forest) to guarantee high contrast over cream or white cards.

## Layout & Spacing

The layout embraces a mobile-first fluid approach calibrated for hand-held field operations on mid-range Android devices, while gracefully scaling to tablet dashboards for aggregate mandi traders:

- **Mobile Viewport (up to 599px)**: 4-column fluid layout with `margin-mobile` (16px) canvas edges and `gutter-mobile` (12px) between cards. Bottom-affixed action docks keep critical interactions within thumb radius.
- **Tablet Viewport (600px - 1023px)**: 8-column layout with `margin` (24px) gutters, shifting single-column product streams into dual-column comparison boards.
- **Desktop Viewport (1024px+)**: 12-column layout centered within a max-width container of `1200px`.

Spacing Rhythm:
- Component internals rely on `space-md` (16px) for spacious touch comfort.
- Tight semantic pairings (e.g., vegetable title and agricultural grade badge) use `space-xs` (4px) to `space-sm` (8px).
- Vertical stack modules (e.g., Order Summary, Farmer Identity Verification, Transport Selection) separate via `space-lg` (24px) or `space-xl` (32px).

## Elevation & Depth

Visual hierarchy uses warm, organic elevation rather than heavy, synthetic drop shadows:

- **Level 0 (Flat Canvas)**: The natural earth background (`#FFF8E9`).
- **Level 1 (Structural Cards & Modules)**: Pure white (`#FFFFFF`) surfaces bound by a 1px solid stroke of `#E8E1CE`. Shadow: `0 2px 8px rgba(23, 61, 42, 0.04)`.
- **Level 2 (Interactive Cards & Daily Lots)**: Pure white surfaces with an elevated atmospheric shadow: `0 4px 20px rgba(23, 61, 42, 0.08)`. This creates separation against both the canvas and adjacent listings.
- **Level 3 (Sticky Bottom Bars & Modals)**: Bottom sheets, sticky purchase trays, and voice interaction panels. Shadow: `0 -4px 24px rgba(23, 61, 42, 0.12)`, grounding the element at the base of the viewport.

## Shapes

The design uses a balanced rounded geometry (`roundedness: 2` — default base `0.5rem` / 8px) that mirrors organic forms like leaves and crates:

- **Containers & Product Cards**: `rounded-lg` (16px / 1rem) to create approachable, friendly touchpoints.
- **Primary CTAs, Badges & Inputs**: `rounded-xl` (24px / 1.5rem) or fully pill-shaped (`9999px`) to invite confident, error-free finger tapping.
- **Media Previews (Produce Photos)**: Nested inside `rounded-lg` containers with an inner radius of `12px` to preserve visual rhythm.

## Components

### Buttons
- **Touch Targets**: Strictly 52px to 56px height to comfortably accommodate rough hands and fast, one-handed field taps.
- **Primary CTA (Harvest Orange)**: Background `#F29B38`, text `#FFFFFF`, bold `16px` label. Used for primary commercial transitions: "Bid Now", "Book Truck", "Accept Lot".
- **Secondary CTA (Crop Green)**: Background `#247A45`, text `#FFFFFF`, bold `16px` label. Used for workflow actions: "Add Harvest", "View Receipt".
- **Voice-Assisted Button**: Circular 56px floating or embedded pill with a microphone icon, styled in `#247A45` with subtle pulse cues to assist non-typing users.

### Cards & Marketplace Lots
- **Produce Lot Card**: White surface, 1px `#E8E1CE` border, `rounded-lg` (16px) corners, and Level 2 elevation (`0 4px 20px rgba(23, 61, 42, 0.08)`).
- **Structure**: High-resolution produce thumbnail on top, accompanied by a Fresh Lime (`#B7E36B`) Grade badge ("Grade A1") with `#173D2A` text, farmer district tag ("Dindigul"), price in large bold numerals (`₹34/kg`), and a primary action trigger.

### Badges & Chips
- **Quality / Status Badges**: Background `#B7E36B` for fresh/top quality; `#FFF8E9` with a 1px `#F29B38` outline for limited stock / urgent harvests. Text must always remain `#173D2A` for high contrast outdoors.
- **Filter Chips**: 44px min-height, border `#E8E1CE`, surface `#FFFFFF`. When selected, transitions to background `#247A45` with text `#FFFFFF`.

### Form Inputs & Voice Search
- **Height**: 54px minimum with a 1.5px `#E8E1CE` resting border.
- **Focus State**: 2px solid `#247A45` border with an inner background glow of `#FFF8E9`.
- **Integrated Voice Feature**: All key search and numeric fields (e.g., Quintals, Price per Kg) feature a dedicated right-aligned microphone icon button (minimum 44x44px target) enabling regional voice input.

### Selection Controls (Radio / Checkbox)
- Custom rounded-md (8px) checkboxes and full circular radio buttons with a 24px diameter. Active states fill with `#247A45` featuring a 2.5px white checkmark.