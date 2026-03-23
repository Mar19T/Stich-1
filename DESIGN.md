```markdown
# Design System: The Editorial Cafe

## 1. Overview & Creative North Star: "The Urban Alchemist"
This design system moves away from the sterile, "tech-first" aesthetic of modern apps to embrace the tactile, sensory experience of a premium urban coffee house. Our Creative North Star is **"The Urban Alchemist"**—a philosophy that balances the raw, organic nature of coffee (the bean, the steam, the sage leaf) with the precision of high-end architectural design.

To achieve this, we reject the rigid, "boxed-in" layout of traditional mobile interfaces. Instead, we utilize **Intentional Asymmetry** and **Tonal Layering**. The goal is to make the user feel like they are leafing through a high-end lifestyle magazine rather than using a utility tool. We use breathing room (whitespace) not just as a gap, but as a luxury element.

---

## 2. Color & Atmospheric Depth
Our palette is rooted in the earth but refined by the city. We utilize a sophisticated range of espresso tones (`primary`), creamy neutrals (`surface`), and a muted sage (`secondary`) to create a calm, focused environment.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to define sections. We define boundaries through tonal shifts. 
- Use `surface-container-low` for secondary sections sitting on a `surface` background.
- For high-priority content, use `surface-container-highest` to create a "recessed" or "elevated" feel without a single stroke of a pen.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked, fine-paper sheets. 
- **Base Layer:** `surface` (#fbf9f5)
- **Content Cards:** `surface-container-lowest` (#ffffff) for a crisp, elevated lift.
- **Background Insets:** `surface-container` (#efeeea) for search bars or secondary groupings.

### The Glass & Gradient Rule
To prevent the design from feeling flat or "template-like," use **Glassmorphism** for floating headers and bottom navigation. Use `surface` with a 70% opacity and a `20px` backdrop-blur. 
- **Signature CTA Texture:** Apply a subtle linear gradient from `primary` (#33210d) to `primary_container` (#4b3621) on main action buttons to give them a "roasted" depth that flat hex codes cannot replicate.

---

## 3. Typography: Editorial Authority
The typography system relies on the tension between the classic `notoSerif` and the architectural precision of `manrope`.

*   **The Display Scale (`notoSerif`):** Used for "The Hook." High-end coffee names and hero headlines should use `display-lg`. It conveys heritage and craftsmanship.
*   **The Body Scale (`manrope`):** Used for "The Information." Its clean, geometric nature ensures readability in low-light cafe environments. Use `body-lg` for descriptions to maintain a premium feel.
*   **The Label Scale (`manrope`):** Always uppercase with `0.05rem` letter spacing when using `label-md` to denote categories (e.g., "ORIGIN," "ROAST LEVEL").

---

## 4. Elevation & Depth: Tonal Layering
We do not use shadows to simulate height; we use light and opacity.

*   **The Layering Principle:** Depth is achieved by "stacking." A `surface-container-lowest` card placed on a `surface-container-low` section creates a natural, soft lift.
*   **Ambient Shadows:** If a floating element (like a FAB) is required, use a shadow with a 24px blur, 0px spread, and 6% opacity using the `on-surface` color. It should feel like a soft glow, not a dark drop-shadow.
*   **The "Ghost Border" Fallback:** If a boundary is strictly required for accessibility, use `outline-variant` at 15% opacity. Never use 100% opaque lines.
*   **Glassmorphism:** Use semi-transparent `surface_variant` for overlays to let the "creamy" background bleed through, maintaining the "warm" atmosphere even when menus are open.

---

## 5. Components & Interaction

### Buttons
*   **Primary:** `primary` background with `on_primary` text. Use `lg` (0.5rem) roundedness for a modern but stable feel. Apply the subtle "espresso" gradient mentioned in Section 2.
*   **Secondary:** `surface-container-high` background with `primary` text. No border.
*   **Tertiary:** Ghost style. `manrope` bold text with an underline using `secondary` (sage) at 30% opacity.

### Input Fields
*   **Text Inputs:** No bottom line or box. Use `surface-container-low` as a subtle background fill. The label should be `label-md` in `primary` text, floating above the container.
*   **Error State:** Use `error` (#ba1a1a) for text, but the container should shift to `error_container` with a 20% opacity.

### Cards & Lists (The "No-Divider" Rule)
*   **Cards:** Use `surface-container-lowest` (#ffffff) with `lg` rounding. Separate content using the `spacing-6` (2rem) scale rather than lines.
*   **Lists:** For menu items, use `surface_variant` as a 1px height "visual spacer" that only spans 80% of the width, centered, to maintain an open, editorial feel.

### Specialized Component: The "Bean Maturity" Chip
*   A custom selection chip using `secondary_container` (#d6e7a1) background and `on_secondary_container` text. Use `full` rounding (pill shape) to represent the organic shape of a coffee bean or leaf.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical margins. For example, a hero image may have a `spacing-8` left margin but a `spacing-0` right margin to bleed off the screen.
*   **Do** use `secondary` (sage) sparingly. It is a garnish, like a sprig of mint on a cold brew.
*   **Do** prioritize vertical whitespace. If it feels like "too much" space, it's likely just right for a premium brand.

### Don't:
*   **Don't** use pure black (#000000). Always use `primary` (#33210d) for dark text to maintain the warmth of the espresso palette.
*   **Don't** use "Default" roundedness (0.25rem) for large containers. Use `xl` (0.75rem) to soften the urban edge.
*   **Don't** use standard "Select" dropdowns. Use a bottom-sheet with `surface-container-lowest` and a backdrop blur to keep the user immersed in the cafe experience.

---

**Director’s Final Note:** This design system is about the *pause*. Every interaction should feel as intentional and satisfying as the first sip of a well-poured latte. If a layout feels cluttered, remove an element; if it feels cold, add a tonal layer.```