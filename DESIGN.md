# Design System: BLVNK Terra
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
| **Emerald** | `#10B981` | AASB S2 / climate reporting accent. New service differentiation. |
| **Emerald Dark** | `#059669` | Hover state for emerald elements. |
| **Amber** | `#F59E0B` | Warning/attention accent (available, not yet used). |

### Extended Colors (Inline Usage)

| Descriptive Name | Hex Code | Functional Role |
|---|---|---|
| **Alert Crimson** | `#EF4444` | Error/problem state icons. Used in "pain point" SVG indicators. |
| **Gradient Teal End** | `#0099CC` | Secondary gradient stop. Paired with Electric Teal in directional gradients. |

### Functional Color Combinations

- **Teal Gradient:** `linear-gradient(135deg, #00D1FF 0%, #0099CC 100%)` — Used as the CSS variable `--gradient`. Applied to CTA section backgrounds at 10% opacity overlay: `rgba(0, 209, 255, 0.1)` to `rgba(0, 153, 204, 0.1)`.
- **Emerald Gradient:** `linear-gradient(135deg, #10B981 0%, #059669 100%)` — Used as `--gradient-emerald` for AASB S2 elements.
- **Glass Nav:** `rgba(18, 18, 18, 0.95)` with `backdrop-filter: blur(10px)` — Frosted glass effect on the sticky navigation.
- **Card Surface:** `rgba(255, 255, 255, 0.03)` — Near-invisible white tint that lifts cards just slightly off the obsidian background. Hover state doubles to `0.06`.
- **Section Dividers:** `rgba(255, 255, 255, 0.05)` — Whisper-thin 1px borders between major sections.
- **Teal Glow Shadow:** `rgba(0, 209, 255, 0.3)` — Soft neon glow on primary button hover. Cards use `rgba(0, 209, 255, 0.15)`.
- **Emerald Glow Shadow:** `rgba(16, 185, 129, 0.15)` — Used on AASB S2 service tier hover.

## 3. Typography Rules

### Font Stack

| Font | Classification | Role |
|---|---|---|
| **Plus Jakarta Sans** | Geometric Sans-Serif | Primary typeface for all headings and body text. Clean, modern, with friendly geometry. Loaded on all pages. |
| **JetBrains Mono** | Monospace | Section label typeface. Used exclusively for the `// Status` pattern headers. Communicates technical precision. |

### Weight Hierarchy

- **700 (Bold):** All headings (h1–h4), logo, primary buttons, emphasis callout text
- **600 (Semibold):** Navigation links, "Ideal for:" callout lines
- **500 (Medium):** Monospace section headers
- **400 (Regular):** Body paragraphs, card text, list items
- **300 (Light):** Available but unused in current implementation

### Sizing Strategy

Responsive typography uses CSS `clamp()` for fluid scaling:

- **Hero H1 (`.hero-title`):** `clamp(3rem, 8vw, 5.5rem)` — Scales dramatically from mobile to desktop
- **Page Title H1 (`.page-title`):** `clamp(2.5rem, 6vw, 4rem)` — Slightly more restrained on inner pages
- **Section H2 (`.section-heading`):** `2.5rem` (fixed) — Consistent section heading size across all pages
- **Subsection H2 (`.subsection-heading`):** `2rem` — Used for case study titles and story sections
- **CTA H2 (`.cta-heading`):** `2.5rem` — CTA section headings with bottom margin
- **Card H3:** `1.3rem` — Compact but distinct
- **Case Study Subheading (`.case-heading`):** `1.2rem` — Colored in Electric Teal for visual scanning
- **Body Text (`.text-body`):** `1.1rem` line-height `1.8` — Slightly larger for readability on dark backgrounds
- **Subtitle (`.text-subtitle`):** `1.1rem` max-width `700px` centered — Page intro text
- **Hero Subtitle (`.text-subtitle--hero`):** `1.25rem` max-width `650px` — Larger hero intro
- **CTA Subtitle (`.cta-subtitle`):** `1.1rem` max-width `600px` centered — CTA supporting text
- **Navigation Links:** `0.9rem` — Compact, uppercase
- **Button Text:** `0.9rem` — Uppercase, tracked
- **Mono Headers (`.mono`):** `0.875rem` — Small, uppercase, tracked at 1.5px
- **Mono Small (`.mono--sm`):** `0.75rem` — Article category tags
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
- Padding: Generous `1rem 2.5rem`
- Hover: Background becomes transparent, text turns Electric Teal, lifts 2px with a soft teal neon glow shadow

**Variants:**
- **`.btn--cta`:** Enlarged padding `1.2rem 3rem` and font-size `1.1rem` for section CTAs
- **`.btn--full`:** `width: 100%; text-align: center` for full-width card buttons
- **`.btn--emerald`:** Emerald background and border for AASB S2 CTAs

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

**Variants:**
- **`.card--emerald`:** Left border in Emerald, h3 in Emerald — for AASB S2 cards
- **`.card-callout`:** Teal text, `font-weight: 600`, `margin-top: 1.5rem` — "Ideal for:" lines
- **`.card-callout--emerald`:** Same as above but in Emerald for AASB S2 callouts

### Navigation

- Position: Sticky at top with z-index 1000
- Background: Frosted glass obsidian (`rgba(18, 18, 18, 0.95)`) with 10px backdrop blur
- Bottom border: Whisper-thin divider (`rgba(255, 255, 255, 0.05)`)
- Logo: `<picture>` element with WebP + JPEG fallback (60px height, CSS-constrained)
- Links: Uppercase, semibold, 0.9rem with animated underline — a 2px Electric Teal line slides in from left on hover (CSS pseudo-element `::after` with `width` transition)
- Active state: Persistent Electric Teal color
- Mobile: `<button>` hamburger toggle with `aria-label` and `aria-expanded` — 3 white bars that animate to X on open

### Forms (Contact Page)

- Container (`.form-container`): Same visual treatment as cards — transparent white tint background, 3px left slate border, `3rem` padding
- Labels (`.form-label`): Electric Teal, uppercase, 0.85rem, 1px letter-spacing — positioned above inputs
- Inputs (`.form-input`): Deep Obsidian fill, 1px Neutral Slate border, `1rem` padding, Plus Jakarta Sans at 1rem
- Focus state: Teal border with `0 0 0 3px rgba(0, 209, 255, 0.15)` glow shadow
- Valid state: Emerald border (on text/email/tel inputs with content)
- Select: Same base styling, neutral border when valid (no green)
- Textarea: Same styling with vertical resize enabled
- Submit (`.form-submit`): Full-width primary button

### Stat Numbers (`.stat-number`)

- Size: `3rem` (large, attention-grabbing)
- Color: Electric Teal
- Used for: "$1B+", "3", "100%", "Tier 1", "Gov" — credential proof points
- Displayed in centered card grids or flex layouts

### Step Numbers (`.step-number`)

- Size: `2.5rem`
- Color: Electric Teal
- Used for: numbered process steps (1, 2, 3)

### Monospace Section Headers (`.mono`)

- Font: JetBrains Mono
- Color: Electric Teal
- Size: 0.875rem (`.mono--sm` variant at 0.75rem for article tags)
- Transform: Uppercase
- Letter-spacing: 1.5px
- Pattern: Always prefixed with `//` mimicking code comments
- Examples: `// Status: Operational`, `// Core Capabilities`, `// Tier 1`

### Icons

- Type: Inline SVGs (Heroicons library)
- Size: 24px square with 0.5rem right margin
- Error state: Alert Crimson fill (`#EF4444`)
- Success state: Electric Teal fill (via `var(--teal)`)
- Contact icons (`.contact-icon`): Emoji characters at 2.5rem

### Announcement Banner (`.announcement-banner`)

- Background: Emerald/teal gradient at 8% opacity
- Border: 1px solid emerald at 20% opacity, 12px radius
- Layout: Flex with badge, content, and arrow
- Hover: Border intensifies, soft lift with shadow
- Badge (`.announcement-badge`): Pill shape with pulse dot animation

### Service Tiers (`.service-tier`)

- Similar to cards but with own class for independent styling
- Featured variant (`.featured`): Emerald left border by default
- Price display (`.tier-price`): 1.8rem, 800 weight with muted span for units
- Badge (`.tier-badge`): Small emerald pill for package labels

### Feature Box (`.feature-box`)

- 3px emerald left border
- Same transparent card background
- Used for "What Makes Us Different" on services page

## 5. Layout Principles

### Container & Grid

- **Max width:** `1200px` centered with `2rem` horizontal padding
- **Two-column grid (`.grid-2`):** `repeat(auto-fit, minmax(300px, 1fr))` with `2rem` gap — collapses to single column on mobile
- **Three-column grid (`.grid-3`):** `repeat(auto-fit, minmax(280px, 1fr))` with `2rem` gap — collapses to single column on mobile
- **Content narrow (`.content-narrow`):** `max-width: 900px` centered — case studies, stacked cards
- **Content narrow md (`.content-narrow--md`):** `max-width: 800px` centered — FAQ sections, external links
- **Content narrow sm (`.content-narrow--sm`):** `max-width: 700px` centered — forms, intro text
- **Grid top margin:** `3rem` — consistent spacing between section header and grid content

### Section Background Classes

- **`.bg-obsidian-light`:** Elevated Obsidian background
- **`.bg-cta-gradient`:** Teal gradient at 10% opacity, no bottom border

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
| Button gap | `1rem` | Space between hero button pair |
| Stat counter gap | `3rem` | Space between credential numbers |
| Utility margins | `1rem` / `2rem` / `3rem` | `.mt-1` through `.mt-3`, `.mb-1` through `.mb-3` |

### Responsive Breakpoints

- **Single breakpoint:** `768px` — the only media query threshold
- **Below 768px:** Hamburger menu (animated X), single-column grids, reduced section padding (60px)
- **Above 768px:** Full horizontal nav, multi-column grids, generous section padding (100px)

### Section Rhythm

Sections alternate between Deep Obsidian and Elevated Obsidian backgrounds, creating a subtle banding pattern. CTA sections break this pattern with the teal gradient overlay at 10% opacity. Every page ends with a CTA section followed by the footer.

### Accessibility Features

- **Skip link:** All 6 pages — hidden off-screen, appears on focus — Electric Teal background with Deep Obsidian text, targets `#main-content`
- **Hamburger:** Semantic `<button>` with `aria-label="Toggle navigation menu"` and `aria-expanded` toggled via JS
- **Focus visible:** 2px solid Electric Teal outline with 2px offset on keyboard navigation
- **Mouse focus:** Outline suppressed via `:focus:not(:focus-visible)`
- **Reduced motion:** All transitions and animations reduced to 0.01ms for users who prefer reduced motion
- **Semantic HTML:** Proper heading hierarchy, form labels, ARIA hidden on decorative SVGs
- **Image optimization:** `<picture>` element with WebP + JPEG fallback, explicit `width`/`height` attributes to prevent CLS

### SEO Infrastructure

- **robots.txt:** Allow all, references sitemap
- **sitemap.xml:** All 6 pages with priority and changefreq
- **Canonical links:** On every page
- **Open Graph tags:** Title, description, URL, image, type, site_name, locale on every page
- **Twitter Cards:** summary_large_image on every page
- **JSON-LD:** ProfessionalService schema on index.html (name, description, areaServed, serviceType, founder credentials)
- **Theme color:** `#121212` (Deep Obsidian)
- **Domain:** Uses `DOMAIN_PLACEHOLDER` — find-and-replace when domain is secured

---

## 6. CSS Class Reference

### Typography
| Class | Purpose |
|---|---|
| `.hero-title` | Homepage H1 — clamp(3rem, 8vw, 5.5rem) |
| `.page-title` | Inner page H1 — clamp(2.5rem, 6vw, 4rem) |
| `.section-heading` | Section H2 — 2.5rem |
| `.subsection-heading` | Story/case H2 — 2rem |
| `.cta-heading` | CTA section H2 — 2.5rem with bottom margin |
| `.text-subtitle` | Page intro — 1.1rem, max-width 700px, centered |
| `.text-subtitle--hero` | Hero intro — 1.25rem, max-width 650px |
| `.section-intro` | Section description — slate-light, max-width 800px |
| `.cta-subtitle` | CTA description — 1.1rem, max-width 600px, centered |
| `.text-body` | Body paragraphs — 1.1rem, line-height 1.8, slate-light |
| `.text-muted` | Muted text — slate-light color only |
| `.mono` | Section labels — JetBrains Mono, 0.875rem, teal |
| `.mono--sm` | Article tags — 0.75rem variant |

### Layout
| Class | Purpose |
|---|---|
| `.content-narrow` | Max-width 900px centered |
| `.content-narrow--md` | Max-width 800px centered |
| `.content-narrow--sm` | Max-width 700px centered |
| `.hero-buttons` | Flex row, centered, wrapping |
| `.flex-row` | Generic flex row with gap |
| `.bg-obsidian-light` | Elevated obsidian section background |
| `.bg-cta-gradient` | Teal gradient CTA section background |

### Components
| Class | Purpose |
|---|---|
| `.card--emerald` | Card with emerald left border and h3 |
| `.card-callout` | Teal callout text in cards |
| `.card-callout--emerald` | Emerald callout text in cards |
| `.btn--cta` | Large CTA button |
| `.btn--full` | Full-width button |
| `.btn--emerald` | Emerald-colored button |
| `.stat-number` | Large teal stat — 3rem |
| `.step-number` | Process step number — 2.5rem teal |
| `.contact-icon` | Emoji icon — 2.5rem |
| `.case-heading` | Case study subheading — 1.2rem teal |
| `.feature-box` | Emerald-bordered content box |

### Forms
| Class | Purpose |
|---|---|
| `.form-container` | Form wrapper (card-like) |
| `.form-group` | Field wrapper with bottom margin |
| `.form-label` | Teal uppercase label |
| `.form-input` | Input/select/textarea styling |
| `.form-submit` | Full-width submit button |

---

## 7. Remaining Design Debt

### Minor
- Cards have `cursor: pointer` but most aren't actually clickable (no `<a>` wrapper)
- No form submission success/error feedback
- No loading state on form submit button
- `rgba(18, 18, 18, 0.98)` used for mobile nav background — slightly different opacity than desktop nav's `0.95`
- OG image (1200x630) needs to be created for social sharing

### Domain-Dependent
- All URLs use `DOMAIN_PLACEHOLDER` — needs global find-and-replace once domain is secured
- Favicon not yet created or linked