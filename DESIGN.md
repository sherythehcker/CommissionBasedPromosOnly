# Design System Strategy: The High-Conversion Editorial

## 1. Overview & Creative North Star
**Creative North Star: "The Authority Architect"**

While the original request calls for a high-energy "ClickFunnels" aesthetic, this design system elevates that raw conversion power into a sophisticated, premium editorial experience. We are moving away from the "internet marketer" tropes of the early 2010s and toward a look that feels like a high-end financial journal or a luxury tech launch.

The system breaks the "template" look by using **Intentional Asymmetry** and **Tonal Depth**. Instead of standard centered stacks, we use oversized `display-lg` typography that bleeds across container edges and layered surfaces that create a sense of physical importance. We replace "loud" with "authoritative," using massive typographic scale and deep, rich color transitions to guide the eye toward the conversion point with surgical precision.

---

## 2. Colors & Surface Philosophy

This system utilizes a high-contrast palette anchored by `primary` (#0045f1) to drive action, supported by a sophisticated `secondary` (#a73300) for urgency.

### The "No-Line" Rule
Standard 1px borders are strictly prohibited for sectioning. Boundaries must be defined through background shifts.
*   **Transitioning Logic:** Move from `surface` (#f9f5ff) for general reading to `surface-container-low` (#f2efff) for secondary info.
*   **High Impact sections:** Use `inverse_surface` (#0a082f) with `on_primary` text to create the "Dark Section" contrast requested, without using a single line.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked sheets. 
*   **Base:** `surface`
*   **Section:** `surface-container-low`
*   **Nested Card:** `surface-container-lowest` (#ffffff).
*   *Note:* By placing a `lowest` (pure white) card on a `low` (soft lilac-tint) background, the card "pops" naturally without the need for heavy shadows.

### The "Glass & Gradient" Rule
To add visual "soul," avoid flat `primary` fills on large elements.
*   **Signature Gradient:** Use a linear gradient from `primary` (#0045f1) to `primary_container` (#859aff) at a 135-degree angle for hero backgrounds and main CTAs.
*   **Glassmorphism:** For floating trust badges or sticky headers, use `surface` at 80% opacity with a `backdrop-filter: blur(12px)`.

---

## 3. Typography: The Power Scale

We use a duo-font system to balance "High-Energy" with "High-Trust."

*   **Epilogue (Display & Headlines):** This is our "Impact" font. It is wide, architectural, and commanding. 
    *   `display-lg` (3.5rem) should be used for the Primary Value Proposition. Use tight letter-spacing (-0.02em) to create a "wall of text" impact.
*   **Plus Jakarta Sans (Title, Body, Labels):** A modern, highly legible geometric sans.
    *   `body-lg` (1rem) is the workhorse for sales copy. It provides a clean, premium feel that balances the aggression of the headlines.
*   **Visual Hierarchy:** Titles (`title-lg`) should always be in `on_surface`, while labels (`label-md`) can use `on_surface_variant` (#585781) to create a secondary layer of information.

---

## 4. Elevation & Depth

We eschew "old-web" drop shadows for **Tonal Layering**.

*   **The Layering Principle:** Depth is achieved by "stacking" the surface-container tiers. High-importance forms should sit on `surface-container-highest` to feel closest to the user.
*   **Ambient Shadows:** If a floating element (like a CTA button) requires a shadow, use a "Tinted Ambient" approach:
    *   `box-shadow: 0 20px 40px rgba(0, 69, 241, 0.08);` (A soft blue-tinted shadow using the `primary` hue).
*   **The Ghost Border:** For form inputs or subtle card definitions, use `outline_variant` (#aba9d7) at **15% opacity**. This creates a "suggestion" of a container rather than a hard cage.

---

## 5. Components

### Buttons (The Conversion Drivers)
*   **Primary:** High-gloss. Background: `primary` to `primary_dim` gradient. Text: `on_primary`. Shape: `md` (0.375rem) roundedness. 
*   **Secondary:** The "Urgency" button. Background: `secondary` (#a73300). Used for limited-time offers.
*   **Interaction:** On hover, buttons should shift +2px Y-axis and increase shadow spread. No color change, just physical "lift."

### Progress Bars & Trust Badges
*   **Progress Bars:** Use `surface-container-high` for the track and `primary` for the fill. Avoid rounded ends; use `sm` (0.125rem) for a more modern, technical look.
*   **Trust Badges:** Rendered in `surface-container-lowest` with a `Ghost Border`. Icons should be monochromatic using `primary`.

### Input Fields
*   **Style:** Minimalist. No background fill (transparent), using only a bottom "Ghost Border" that transforms into a 2px `primary` underline on focus.
*   **Error State:** Text in `error` (#b41340) with the underline shifting to `error`.

### Cards & Content Sections
*   **The Divider Rule:** Forbid 1px horizontal lines. Separate content using `spacing-16` (4rem) or `spacing-20` (5rem) of vertical whitespace. If a visual break is needed, use a background color shift to `surface-container-low`.

---

## 6. Do's and Don'ts

### Do
*   **DO** use `display-lg` for headlines that break onto 3-4 lines; the density creates authority.
*   **DO** use `surface-container-lowest` for your most important conversion form to make it the brightest object on the screen.
*   **DO** utilize the `tertiary` (#913983) color sparingly for "Social Proof" elements like testimonial quotes.

### Don'ts
*   **DON'T** use 100% black (#000000) for text. Always use `on_surface` (#2b2a51) to maintain the editorial, premium feel.
*   **DON'T** use `full` (9999px) rounding on buttons. It feels too "app-like." Stick to `md` (0.375rem) for a grounded, professional aesthetic.
*   **DON'T** use standard "ClickFunnels Blue" if it's a flat hex. Always apply the subtle gradient to give it "Soul."