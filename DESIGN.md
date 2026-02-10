# Design System: BLVNK Consulting
**Project ID:** blvnk-consulting-web

## 1. Visual Theme & Atmosphere

**Mood:** Dark, technical, and confidently premium — like a mission control dashboard for environmental compliance. The aesthetic communicates "serious engineering capability" while remaining approachable and uncluttered.

**Density:** Spacious and airy. Generous whitespace between sections (100px desktop / 60px mobile) creates a calm, premium feel. Content breathes — nothing feels cramped or competing for attention.

**Philosophy:** The design pairs a deep obsidian canvas with electric teal accents, creating the visual language of precision instrumentation. Monospaced section headers ("// Status: Operational") reinforce the technical identity without alienating a non-technical contractor audience. The overall impression is: *reliable systems, zero noise.*

## 2. Color Palette & Roles

### Primary Palette (CSS Custom Properties)

| Descriptive Name | Hex Code | Functional Role |
|---|---|---|
| **Deep Obsidian** | `#121212` | Primary background. The dark canvas that grounds the entire interface. |
| **Elevated Obsidian** | `#1a1a1a` | Alternate section background. Creates subtle depth between content bands. |
| **Pure White** | `#FFFFFF` | Primary text color. Maximum contrast against the dark canvas. |
| **Electric Teal** | `#00D1FF` | Primary accent. Used for CTAs, active states, icons, links, and emphasis text. Communicates action and trust. |
| **Deep Teal** | `#00A8CC` | Hover/pressed state for teal elements. Used in gradient terminus. |
| **Neutral Slate** | `#4A4A4A` | Borders, dividers, and tertiary text. The quiet structural color. |
| **Soft Slate** | `#6A6A6A` | Body paragraph text on dark backgrounds. Readable but deliberately muted to create hierarchy. |

### Extended Colors (Inline Usage)

| Descriptive Name | Hex Code | Functional Role |
|---|---|---|
| **Alert Crimson** | `#EF4444` | Error/problem state icons. Used in "pain point" SVG indicators. |
| **Gradient Teal End** | `#0099CC` | Secondary gradient stop. Paired with Electric Teal in directional gradients. |

### Functional Color Combinations

- **Teal Gradient:** `linear-gradient(135deg, #00D1FF 0%, #0099CC 100%)` — Used as the CSS variable `--gradient`. Applied to CTA section backgrounds at 10% opacity overlay: `rgba(0, 209, 255, 0.1)` to `rgba(0, 153, 204, 0.1)`.
- **Glass Nav:** `rgba(18, 18, 18, 0.95)` with `backdrop-filter: blur(10px)` — Frosted glass effect on the sticky navigation.
- **Card Surface:** `rgba(255, 255, 255, 0.03)` — Near-invisible white tint that lifts cards just slightly off the obsidian background. Hover state doubles to `0.06`.
- **Section Dividers:** `rgba(255, 255, 255, 0.05)` — Whisper-thin 1px borders between major sections.
- **Teal Glow Shadow:** `rgba(0, 209, 255, 0.3)` — Soft neon glow on primary button hover. Cards use `rgba(0, 209, 255, 0.15)`.

## 3. Typography Rules

### Font Stack

| Font | Classification | Role |
|---|---|---|
| **Plus Jakarta Sans** | Geometric Sans-Serif | Primary typeface for all headings and body text. Clean, modern, with friendly geometry. |
| **JetBrains Mono** | Monospace | Section label typeface. Used exclusively for the `// Status` pattern headers. Communicates technical precision. |
| **Inter** | Neo-Grotesque Sans-Serif | Secondary/fallback for body text on inner pages. Neutral and highly readable. |
| **Montserrat** | Geometric Sans-Serif | Fallback for headings on inner pages. Bolder weight options (700, 800). |

### Weight Hierarchy

- **700 (Bold):** All headings (h1–h4), logo, primary buttons, emphasis callout text
- **600 (Semibold):** Navigation links, "Ideal for:" callout lines
- **500 (Medium):** Monospace section headers
- **400 (Regular):** Body paragraphs, card text, list items
- **300 (Light):** Available but unused in current implementation

### Sizing Strategy

Responsive typography uses CSS `clamp()` for fluid scaling:

- **Hero H1:** `clamp(2.5rem, 8vw, 5.5rem)` — Scales dramatically from mobile to desktop
- **Page Title H1:** `clamp(2.5rem, 6vw, 4rem)` — Slightly more restrained on inner pages
- **Section H2:** `2.5rem` (fixed) — Consistent section heading size across all pages
- **Subsection H2:** `2rem` — Used for case study titles and story sections
- **Card H3:** `1.3rem` — Compact but distinct
- **Case Study Subheading H3:** `1.2rem` — Colored in Electric Teal for visual scanning
- **Body Text:** `1.1rem` — Slightly larger than default for readability on dark backgrounds
- **Navigation Links:** `0.9rem` — Compact, uppercase
- **Button Text:** `0.9rem` — Uppercase, tracked
- **Mono Headers:** `0.875rem` — Small, uppercase, tracked at 1.5px
- **Footer Text:** `0.85rem` — Deliberately quiet

### Letter Spacing Character

- **Headings:** `0.5px` — Subtle openness
- **Navigation & Buttons:** `1px` — Clear uppercase tracking
- **Mono Labels:** `1.5px` — Wide, technical spacing that creates the "code comment" aesthetic
- **Logo:** `2px` — The widest tracking, creating a bold wordmark feel

### Line Heights

- **Body text:** `1.6` — Comfortable reading rhythm
- **Card paragraphs:** `1.8` — Extra open for scanning
- **Hero H1:** `1.1` — Tight, impactful
- **Story paragraphs:** `1.8` — Open and readable for longer-form content

## 4. Component Stylings

### Buttons

**Primary (`.btn`):**
- Shape: Sharp, squared-off edges (no border-radius)
- Fill: Solid Electric Teal background with Deep Obsidian text
- Border: 2px solid Electric Teal
- Text: Uppercase, bold, 1px letter-spacing
- Padding: Generous `1rem 2.5rem` (CTA variants enlarged to `1.2rem 3rem`)
- Hover: Background becomes transparent, text turns Electric Teal, lifts 2px with a soft teal neon glow shadow
- Full-width variant: Applied inline on service cards and form submit

**Secondary (`.btn-secondary`):**
- Shape: Same sharp edges
- Fill: Transparent with Neutral Slate border
- Text: Pure White
- Hover: Border shifts to Electric Teal, text shifts to Electric Teal

### Cards (`.card`)

- Background: Near-transparent white tint (`rgba(255, 255, 255, 0.03)`)
- Corners: Sharp, squared-off edges (no border-radius)
- Left accent: 3px solid Neutral Slate border — the signature structural element
- Padding: Spacious `2.5rem` interior
- Hover: Left border shifts to Electric Teal, background intensifies slightly, soft teal glow shadow appears
- Cursor: Pointer (interactive affordance)
- Height: `100%` (equal height in grids)
- List markers: Teal-colored `▸` triangles replace standard bullets

### Navigation

- Position: Sticky at top with z-index 1000
- Background: Frosted glass obsidian (`rgba(18, 18, 18, 0.95)`) with 10px backdrop blur
- Bottom border: Whisper-thin divider (`rgba(255, 255, 255, 0.05)`)
- Logo: Image-based (60px height), hovers to Electric Teal
- Links: Uppercase, semibold, 0.9rem with animated underline — a 2px Electric Teal line slides in from left on hover (CSS pseudo-element `::after` with `width` transition)
- Active state: Persistent Electric Teal color
- Mobile: Hamburger toggle (3 white bars, 25px wide, 2px thick, 5px gap) reveals slide-down panel

### Forms (Contact Page)

- Container: Same visual treatment as cards — transparent white tint background, 3px left slate border, `3rem` padding
- Labels: Electric Teal, uppercase, 0.85rem, 1px letter-spacing — positioned above inputs
- Inputs: Deep Obsidian fill, 1px Neutral Slate border, `1rem` padding, Inter font at 1rem
- Select: Same styling as inputs
- Textarea: Same styling with vertical resize enabled
- Submit: Full-width primary button with no border-radius
- No focus ring styling on form inputs beyond the global `:focus-visible` outline

### Stat Numbers

- Size: `3rem` (large, attention-grabbing)
- Color: Electric Teal
- Used for: "$1B+", "3", "100%", "Tier 1", "Gov" — credential proof points
- Displayed in centered card grids or flex layouts

### Monospace Section Headers (`.mono`)

- Font: JetBrains Mono
- Color: Electric Teal
- Size: 0.875rem (small, 0.75rem variant on article category tags)
- Transform: Uppercase
- Letter-spacing: 1.5px
- Pattern: Always prefixed with `//` mimicking code comments
- Examples: `// Status: Operational`, `// Core Capabilities`, `// Tier 1`

### Icons

- Type: Inline SVGs (Heroicons library)
- Size: 24px square with 0.5rem right margin
- Error state: Alert Crimson fill (`#EF4444`)
- Success state: Electric Teal fill (via `var(--teal)`)
- Contact icons: Emoji characters (not SVGs) — `📧`, `📍`, `⚡` at 2.5rem

## 5. Layout Principles

### Container & Grid

- **Max width:** `1200px` centered with `2rem` horizontal padding
- **Two-column grid (`.grid-2`):** `repeat(auto-fit, minmax(300px, 1fr))` with `2rem` gap — collapses to single column on mobile
- **Three-column grid (`.grid-3`):** `repeat(auto-fit, minmax(280px, 1fr))` with `2rem` gap — collapses to single column on mobile
- **Narrow content:** `max-width: 700px–900px` centered for long-form text, case studies, and forms
- **Grid top margin:** `3rem` — consistent spacing between section header and grid content

### Spacing Scale

| Token | Value | Usage |
|---|---|---|
| `section` padding | `100px 0` (desktop) / `60px 0` (mobile) | Major vertical rhythm between content areas |
| Page header padding | `80px 0 60px` | Reduced top section for inner pages |
| Hero min-height | `75vh` with `120px 0` padding | Immersive landing area |
| Card padding | `2.5rem` | Internal breathing room |
| Form padding | `3rem` | Slightly more generous than cards |
| Grid gap | `2rem` | Consistent inter-card spacing |
| Nav link gap | `2.5rem` | Desktop horizontal nav spacing |
| Button gap | `1.5rem` | Space between hero button pair |
| Stat counter gap | `3rem` | Space between credential numbers |
| Utility margins | `1rem` / `2rem` / `3rem` | `.mt-1` through `.mt-3`, `.mb-1` through `.mb-3` |

### Responsive Breakpoints

- **Single breakpoint:** `768px` — the only media query threshold
- **Below 768px:** Hamburger menu, single-column grids, reduced section padding (60px)
- **Above 768px:** Full horizontal nav, multi-column grids, generous section padding (100px)

### Section Rhythm

Sections alternate between Deep Obsidian and Elevated Obsidian backgrounds, creating a subtle banding pattern. CTA sections break this pattern with the teal gradient overlay at 10% opacity. Every page ends with a CTA section followed by the footer.

### Accessibility Features

- **Skip link:** Hidden off-screen, appears on focus — Electric Teal background with Deep Obsidian text
- **Focus visible:** 2px solid Electric Teal outline with 2px offset on keyboard navigation
- **Mouse focus:** Outline suppressed via `:focus:not(:focus-visible)`
- **Reduced motion:** All transitions and animations reduced to 0.01ms for users who prefer reduced motion
- **Semantic HTML:** Proper heading hierarchy, form labels, ARIA hidden on decorative SVGs

---

## 6. Design Debt & Inconsistencies

### Font Loading Mismatch
- **index.html** loads `Plus Jakarta Sans` + `JetBrains Mono` (correct primary stack)
- **All other pages** load `Inter` + `Montserrat` + `JetBrains Mono` instead — but the CSS still renders Plus Jakarta Sans as the primary font since it may be cached from the homepage visit. If a user lands on an inner page directly, they'll get Inter/Montserrat fallbacks instead of the intended primary font.

### Excessive Inline Styles
- ~80% of styling is applied inline in HTML rather than via CSS classes
- Font sizes, margins, colors, layout properties, and backgrounds are all set per-element
- This makes global design changes difficult and creates maintenance risk
- **Key patterns that should be extracted to CSS:**
  - Section header: `font-size: 2.5rem; margin-top: 1rem` (repeated on every page)
  - Page title: `font-size: clamp(2.5rem, 6vw, 4rem); margin: 1rem 0` (repeated on 5 pages)
  - Body paragraph: `color: var(--slate-light); font-size: 1.1rem` (repeated 30+ times)
  - Card "Ideal for" line: `margin-top: 1.5rem; color: var(--teal); font-weight: 600` (repeated 6 times)
  - CTA section background gradient (repeated on every page)
  - Form input styling (identical on all 6 form fields)

### Missing Interaction States
- No form input focus styling beyond the global `:focus-visible` outline
- No form submission success/error feedback
- No loading state on form submit button
- Mobile hamburger menu has no visual transition to X/close state
- Cards have `cursor: pointer` but most aren't actually clickable (no `<a>` wrapper)

### Undocumented Colors
- `rgba(18, 18, 18, 0.98)` used for mobile nav background — slightly different opacity than the desktop nav's `0.95`
- Form submit button has `border: none` which overrides the standard `.btn` border, creating a visual inconsistency
