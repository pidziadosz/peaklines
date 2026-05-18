# Peaklines — Design Specification

Skiing across three continents: Europe, North America, and Asia. Editorial travel-site aesthetic with an alpine night-sky palette.

## Color tokens

| Token | CSS variable | Value | Use |
|-------|--------------|-------|-----|
| Background start | `--bg-start` | `#0b1220` | Page gradient top |
| Background end | `--bg-end` | `#1e293b` | Page gradient bottom |
| Surface | `--surface` | `rgba(248, 250, 252, 0.06)` | Cards, panels |
| Surface hover | `--surface-hover` | `rgba(248, 250, 252, 0.1)` | Card hover |
| Border | `--border` | `rgba(148, 163, 184, 0.2)` | Dividers, card edges |
| Text primary | `--text-primary` | `#f8fafc` | Headlines, body |
| Text muted | `--text-muted` | `#94a3b8` | Meta, captions |
| Accent | `--accent` | `#38bdf8` | Links, badges (default) |
| CTA | `--cta` | `#f97316` | Primary buttons |
| CTA hover | `--cta-hover` | `#ea580c` | Button hover |

### Region accent overrides

Applied on `<body>` via `data-region`:

| Region | `--accent` | `--accent-soft` |
|--------|------------|-----------------|
| (default / home) | `#38bdf8` | `rgba(56, 189, 248, 0.15)` |
| `europe` | `#60a5fa` | `rgba(96, 165, 250, 0.15)` |
| `north-america` | `#34d399` | `rgba(52, 211, 153, 0.15)` |
| `asia` | `#f472b6` | `rgba(244, 114, 182, 0.15)` |

## Typography

- **Headings:** [Outfit](https://fonts.google.com/specimen/Outfit) — weights 500, 600, 700
- **Body:** [Source Sans 3](https://fonts.google.com/specimen/Source+Sans+3) — weights 400, 600

| Scale | Size | Line height | Use |
|-------|------|-------------|-----|
| Display | `clamp(2.5rem, 5vw, 3.75rem)` | 1.1 | Hero headline |
| H1 | `clamp(2rem, 4vw, 2.75rem)` | 1.15 | Continent title |
| H2 | `1.5rem` | 1.25 | Section titles |
| H3 | `1.125rem` | 1.3 | Card titles |
| Body | `1rem` | 1.6 | Paragraphs |
| Small | `0.875rem` | 1.5 | Meta, tags |
| Caption | `0.75rem` | 1.4 | Footer, labels |

## Spacing scale

`--space-1` (4px) through `--space-8` (64px) in 4px increments. Section vertical padding: `--space-8` desktop, `--space-6` mobile.

## Layout

- Max content width: **1120px** (`--container-max`)
- Horizontal padding: `--space-4` (16px) mobile, `--space-6` (24px) tablet+
- Grid: CSS Grid / auto-fit `minmax(260px, 1fr)` for cards
- Breakpoints: **480px**, **768px**, **1024px**

## Components

### Site header

- Logo wordmark: **Peaklines**
- Nav links: Europe, N. America, Asia
- CTA: “Plan your season” → `#explore` on home
- Sticky state after 40px scroll: glass background + border
- Mobile: hamburger → full-width panel

### Continent card (home)

- Full-card link, gradient image area, region name, sub-regions line, “Explore →”
- Hover: translateY(-4px), brighter border, `--surface-hover`

### Resort card

- Name (H3), country code, 1-line blurb, tag pills (`Powder`, `Family`, `Expert`, etc.)

### Quick facts (continent sidebar)

- Sticky on desktop (top offset below header)
- Key-value list: peak season, snow base, known for

### Buttons

- Primary: `--cta` background, white text, rounded `--radius-md`
- Ghost: transparent + border, accent text on hover

### Tags

- Small pill, `--accent-soft` background, `--accent` text

## Copy guidelines

- Tone: enthusiastic, informative, not salesy
- Resort blurbs: one sentence, specific detail (terrain, culture, snow type)
- “Why ski here”: two short paragraphs per continent page

## Mock content

### Home hero

- Headline: **Ski Three Continents**
- Subhead: One passion. Alps to Rockies to Japan.
- CTA: Plan your season

### Stats strip

3 continents · 12 resorts · Dec–Apr seasons

### Resorts by region

**Europe:** Zermatt (CH), Chamonix (FR), St. Anton (AT), Cortina (IT)

**North America:** Whistler (CA), Aspen (US), Jackson Hole (US), Mont-Tremblant (CA)

**Asia:** Niseko (JP), Hakuba (JP), Gulmarg (IN), Yongpyong (KR)

## Accessibility

- Focus-visible: 2px `--accent` outline, 2px offset
- `prefers-reduced-motion`: disable transforms and long transitions
- Minimum touch target: 44px for nav controls
- Semantic landmarks: `header`, `nav`, `main`, `footer`

## Future enhancements (out of scope v1)

- Licensed photography and CMS
- Booking integration, interactive maps
- i18n and deployment pipeline
