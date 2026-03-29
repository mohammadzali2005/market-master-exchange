# Design System Document: High-Tech Editorial for mzcrypto

## 1. Overview & Creative North Star
**Creative North Star: "The Kinetic Observatory"**

In the volatile world of cryptocurrency, high-end design must convey both surgical precision and fluid motion. This design system moves away from the "static dashboard" trope and toward a high-tech editorial experience. We achieve this by breaking the rigid, boxed-in grid of traditional fintech. 

Instead of heavy borders and flat panels, we utilize **Tonal Layering** and **Intentional Asymmetry**. Information flows across the screen in a hierarchy that mimics a premium financial journal—bold typography, wide breathing rooms, and data that feels "projected" onto deep charcoal surfaces rather than trapped inside them. The result is a sleek, authoritative environment that feels more like a command center than a spreadsheet.

## 2. Colors & Surface Philosophy
The palette is built on deep, light-absorbing charcols contrasted with high-luminance kinetic accents.

### The "No-Line" Rule
**Borders are forbidden for sectioning.** To separate a trading panel from a price chart, do not use a 1px solid stroke. Instead, use a background shift:
- **Main Background:** `surface` (#0e0e0e)
- **Secondary Module:** `surface-container-low` (#131313)
- **Active Hover/Focus:** `surface-container-high` (#20201f)

### Surface Hierarchy & Nesting
Think of the UI as a series of physical layers. 
- **The Base:** Everything sits on `surface`.
- **The Plate:** Use `surface-container` (#1a1a1a) for primary modules (e.g., the order book).
- **The Detail:** Use `surface-container-highest` (#262626) for inner elements like input fields or nested tabs. This creates depth through value shifts, not lines.

### Glass & Gradient Rule
To achieve a "Sleek" feel, main CTA buttons or high-level status indicators must use a subtle linear gradient:
- **Positive Action:** `primary` (#8eff71) to `primary-dim` (#2be800) at 135°.
- **Negative Action:** `secondary` (#fe7e4f) to `secondary-dim` (#f7794b) at 135°.
- **Floating Overlays:** Use `surface-bright` (#2c2c2c) at 60% opacity with a `20px` backdrop-blur to create a "frosted glass" effect for modals and tooltips.

## 3. Typography
We use a dual-typeface strategy to balance technical data with editorial authority.

*   **Display & Headlines (Space Grotesk):** This is our "High-Tech" voice. Its geometric, slightly wide apertures give a sophisticated, futuristic look to large numbers and section headers.
*   **Body & UI (Inter):** This is our "Precision" voice. It provides maximum legibility for dense trading data, order books, and fine print.

**Hierarchy Usage:**
- **Display-LG/MD:** For portfolio balances and major price points. Use `on-surface` (#ffffff).
- **Headline-SM:** For module titles (e.g., "Market Depth"). Use `on-surface-variant` (#adaaaa) to reduce visual noise.
- **Label-MD:** For table headers. Always use `on-surface-variant` with uppercase tracking (+5%).

## 4. Elevation & Depth
In "The Kinetic Observatory," depth is achieved through light and layering, never shadows alone.

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` section to create a soft, natural "recessed" look.
*   **Ambient Shadows:** For floating elements (like a currency selector dropdown), use a massive blur radius (32px+) at 8% opacity using the `on-background` color as the shadow tint. This mimics a soft glow rather than a heavy drop-shadow.
*   **The Ghost Border Fallback:** If a boundary is strictly required for accessibility (e.g., an input field), use `outline-variant` (#484847) at **15% opacity**. It should be felt, not seen.

## 5. Components

### Trading Panels & Cards
*   **Rules:** No dividers. Use Spacing Scale `8` (1.75rem) to separate logical groups of data. 
*   **Styling:** Large `xl` (0.75rem) rounded corners for main containers; `sm` (0.125rem) for technical buttons to maintain a "precise" edge.

### Buttons
*   **Primary:** Gradient of `primary` to `primary-dim`. Typography `label-md` in `on-primary-fixed` (Dark Green).
*   **Tertiary (Ghost):** No background. `primary` text. Use `surface-variant` for the hover state.

### Data Tables (The Order Book)
*   **Rows:** Alternate background colors between `surface-container` and `surface-container-low`. 
*   **Negative/Positive Values:** Use `secondary` (#fe7e4f) for "Sells" and `primary` (#8eff71) for "Buys".
*   **Visual Soul:** Apply a 2% horizontal gradient to the row background on hover to "track" the user's eye.

### Input Fields
*   **State:** Background should be `surface-container-highest`.
*   **Focus:** A "Ghost Border" of `primary` at 40% opacity. No "active" glow—keep it sharp.

### Chips (Asset Tags)
*   **Style:** `surface-container-high` background with `on-surface-variant` text. Roundedness: `full`.

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical spacing. Allow more room at the top of a module than the bottom to create a "hanging" editorial look.
*   **Do** use `tertiary` (#88f6ff) for neutral data points like volume or 24h averages to avoid "color fatigue" from green and red.
*   **Do** use the Spacing Scale religiously. Consistent gaps of `2` (0.4rem) or `4` (0.9rem) create the "Precision" feel.

### Don't:
*   **Don't** use 100% white text for everything. Use `on-surface-variant` (#adaaaa) for secondary info to keep the "Dark Mode" easy on the eyes.
*   **Don't** ever use a solid 1px divider line between list items. Use a `0.1rem` (Spacing 0.5) gap of the background color instead.
*   **Don't** use "Alert Red." Only use the `secondary` coral (#fe7e4f) to maintain the premium, high-tech palette.# nameOfRepo
# Market Master
