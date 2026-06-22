# Vernast is een Belgisch Design System

A reusable Open Design design-system package extracted from the **live Vernast CRM** and brand
assets. Use it as the visual source of truth for any future Vernast surface — public site,
internal CRM, partner portal, prototypes, or decks.

> **Start here:** read `DESIGN.md` (rules) and `colors_and_type.css` (tokens) before generating
> anything. Both are token-faithful to the real product — do not invent colours, fonts, or radii.

---

## Product Overview

**Vernast** is a Belgian (Flemish) construction company specialised in **moisture control**
(*vochtbestrijding*): wall injection against rising damp, cellar sealing, building drying,
ventilation, and finishing paintwork — solving damp problems at the source.

The design system serves two audiences from one visual language:

- **B2C — homeowners** with a moisture problem. Primary need is *reassurance*: trust, certified
  experts, guarantees (free inspection, up to 30-year guarantee, execution within 8 weeks).
- **B2B — internal staff** in the CRM at `vernast.be`: sales, planning, project leads, finance,
  partners, and logistics. Primary need is *efficiency*: dense, scannable, fast interfaces.

### Primary UI surfaces (evidenced by source)

- **Role-based app shell** (`AppLayout` → `AdminLayout` / `PartnerLayout`) with a maroon sticky
  **Topbar** and a grouped, collapsible **Sidebar**; `AdminBottomNav` on mobile.
- **Project operations** — project list + detail cards (`AdminProjectCard`) with status badges,
  workflow phase indicator, address/street-view, price, and partner assignment.
- **Agenda / planning**, **team-support** comment threads, **academy**, and **invoice/PDF**
  templates (voorschot / tussentijds / eindfactuur, EPC-QR).

### Core capabilities (evidenced)

shadcn/ui component foundation (Button, Card, Badge, Dialog/Sheet, DropdownMenu, Tooltip,
Skeleton), a full light **and** dark theme, Leaflet maps in split-view, lucide-react icons, and a
Belgian-Dutch (u-vorm) voice. Sources: `github.com/Mikail-vernast/Vernast-v2.0` and
`/home/brent/vernast/vernast-images` — see `PROVENANCE.md`.

---

## Visual system at a glance

- **Colour:** white-first canvas, one **maroon** brand accent (`#6E1212`), dark-grey text
  (`#2B303B`), light-grey borders (`#E5E7EB`). Restrained semantic status set. Full dark theme.
- **Type:** Plus Jakarta Sans (display/headings) + Inter (body/UI), 14px base.
- **Shape:** radius 10–12px, soft neutral shadows, generous whitespace, calm hierarchy.
- **Voice:** Dutch (Flemish), polite u-vorm, technically grounded, reassuring — never salesy.

---

## Source references

| Source | Location |
|--------|----------|
| GitHub repo (live CRM) | `https://github.com/Mikail-vernast/Vernast-v2.0` |
| Local brand images | `/home/brent/vernast/vernast-images` |
| Intake evidence | `context/github/…`, `context/local-code/…` |
| Provenance & token mapping | `PROVENANCE.md` |

---

## Package contents

```
DESIGN.md                  # canonical rules (theme, color, type, spacing, layout, components, motion, voice, anti-patterns)
colors_and_type.css        # reusable tokens — hex (--vn-*) + shadcn HSL channels + @import fonts + dark theme
README.md                  # this guide
SKILL.md                   # agent-usable skill entry
PROVENANCE.md              # how everything was extracted; asset & token evidence
assets/                    # brand assets (logos, icon, favicon, wordmark, branding bg)
build/                     # runtime icon assets preserved byte-for-byte (icon.png, logo.png, logo-white.png, icon.ico)
fonts/                     # font binding notes (Google-hosted; self-host instructions)
preview/                   # focused review cards (see Preview Manifest)
source_examples/           # real original TSX components from the CRM
ui_kits/app/               # runnable applied CRM interface kit (React + components/)
context/                   # intake evidence notes + file snapshots (GitHub + local)
```

**Preserved source artifacts** — captured byte-for-byte from the source repo: brand files such
as `assets/vernast-logo-dark.png` and `assets/vernast-logo-icon.png`, runtime icons such as
`build/icon.png` and `build/icon.ico`, font binding notes in `fonts/README.md`, and original
component code under `source_examples/`. Nothing is redrawn or re-encoded.

---

## Preview Manifest

Focused review cards in `preview/` — open them in the **Design System** tab. Each loads
`../colors_and_type.css`.

| Card | Inspect | Demonstrates (source-backed) |
|------|---------|------------------------------|
| `preview/colors-primary.html` | Brand & status swatches | Maroon family (`#6E1212/#9A1919/#4F0D0D`), topbar/admin maroon, brand-mark red, status set — from `src/index.css` + brief |
| `preview/colors-theme-light.html` | Light surfaces & text | Backgrounds, text, borders, composed white card — light theme tokens |
| `preview/colors-theme-dark.html` | Dark surfaces | `.dark` channel tokens, brightened primary, maroon chrome constant |
| `preview/typography-specimens.html` | Type specimens | Plus Jakarta Sans display + Inter body, scale, weights, mono numerics |
| `preview/spacing-tokens.html` | Spacing scale | 4px base scale (`--vn-space-*`) |
| `preview/spacing-radius.html` | Radius | 6 / 10 / 12 / pill radii from `--radius` tokens |
| `preview/spacing-shadows.html` | Shadows | Soft neutral `--shadow-sm/md/lg` |
| `preview/components-buttons.html` | Buttons & badges | shadcn Button variants (primary/secondary/outline/ghost/destructive), status badges, focus ring |
| `preview/components-inputs.html` | Inputs & cards | Fields, focus ring, validation, `.card-vernast`, toggle |
| `preview/brand-assets.html` | Brand assets | Real preserved files from `assets/` + `build/` via `<img>` / CSS `url(...)` |

---

## Reuse workflow

1. **Read** `DESIGN.md` and `colors_and_type.css`. Skim `preview/` for the visual feel and
   `PROVENANCE.md` for what's grounded in source.
2. **Bind tokens.** Paste `colors_and_type.css` (or `@import` it) and bind `:root` before any
   layout. Use `var(--vn-*)` for plain CSS or `hsl(var(--primary))` for shadcn-style consumers.
3. **Reuse components.** Copy from `ui_kits/app/components/` (presentational, token-driven) or
   study the originals in `source_examples/`.
4. **Respect the rules.** One maroon accent, white canvas, 10–12px radius, soft shadows, visible
   focus rings, Dutch u-vorm voice. Check the **Anti-patterns** section in `DESIGN.md`.
5. **Match density to audience.** Tight for the CRM (B2B), more breathing room for the public
   site (B2C).

## Provenance

Formalized by Open Design from candidate b9a22e97-0de2-4007-a930-100becfd7025.
