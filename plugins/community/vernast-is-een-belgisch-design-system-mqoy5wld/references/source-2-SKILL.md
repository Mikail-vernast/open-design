---
name: vernast-belgisch-design-system
description: Vernast is een Belgisch Design System — the visual source of truth for Vernast (Belgian moisture-control company): public site + internal CRM. White-first canvas, one deep maroon brand accent (#6E1212), Plus Jakarta Sans + Inter, radius 10–12px, soft shadows, Dutch (u-vorm) voice. Use when generating any Vernast surface — landing pages, CRM/admin tools, partner portal, prototypes, decks, or brand assets — so colour, type, spacing, components, and tone stay on-brand.
user-invocable: true
---

# Vernast is een Belgisch Design System

Agent-usable skill entry for the Vernast design-system package. It tells you what is in the
package, where it came from, and how to generate on-brand artifacts.

## What's inside

- **`DESIGN.md`** — canonical rules: visual theme, color, typography, spacing, layout, components,
  motion, voice, anti-patterns. Read this first.
- **`colors_and_type.css`** — reusable tokens as ready-to-use hex (`--vn-*`) **and** shadcn/ui HSL
  channels (`--primary`, …), plus the font `@import` and a full dark theme. Paste/`@import` it and
  bind before building.
- **`README.md`** — package guide: Product Overview, source references, contents, Preview Manifest,
  reuse workflow.
- **`PROVENANCE.md`** — how tokens/assets were extracted and what each is grounded in.
- **`preview/`** — focused review cards (colors, typography, spacing, radius, shadows, components,
  brand assets).
- **`assets/`** + **`build/`** — real brand & runtime icon files (logos, V mark, favicon, wordmark,
  branding background) preserved byte-for-byte.
- **`fonts/`** — font binding notes (Google-hosted Inter + Plus Jakarta Sans; self-host steps).
- **`source_examples/`** — original CRM TSX components (Topbar, AdminSidebar, AdminLayout,
  AppLayout, AgendaDaySidebar, PersonalityProfileCard).
- **`ui_kits/app/`** — a runnable applied CRM interface (React) composing role-based components.

## Source context

Extracted from the live Vernast CRM (`github.com/Mikail-vernast/Vernast-v2.0`, read via
`git-clone`) and local brand images (`/home/brent/vernast/vernast-images`). Tokens come from the
repo's `src/index.css` (shadcn `:root` + `.dark`), reconciled with the setup brief. Evidence lives
under `context/`. Vernast is a Belgian moisture-control company serving homeowners (B2C,
reassurance) and internal staff (B2B, efficiency).

## When to use this skill

Use it for **any Vernast surface**: marketing/landing pages, the internal CRM or admin tools, the
partner portal, dashboards, mobile screens, prototypes, decks, or brand-asset work. Whenever the
task is Vernast-branded, bind these tokens instead of inventing a palette.

## How to use

1. Read **`README.md`**, then **`DESIGN.md`** and **`colors_and_type.css`**. Skim **`preview/`**
   for the look and **`PROVENANCE.md`** for what's source-backed.
2. Bind `colors_and_type.css` into `:root` before generating layout. Use `var(--vn-*)` (plain CSS)
   or `hsl(var(--primary))` (shadcn-style).
3. Reuse components from **`ui_kits/app/components/`**; study originals in **`source_examples/`**.
4. Pull real brand marks from **`assets/`** / **`build/`** — never redraw the logo.
5. Obey the **Anti-patterns** in `DESIGN.md`: one maroon accent, white canvas, 10–12px radius,
   soft shadows, visible focus rings, Dutch u-vorm voice, density matched to audience.

## Design system highlights

- **Colour:** white base + one maroon accent (`#6E1212`; light `#9A1919`, dark `#4F0D0D`; topbar
  `#601010`, admin sidebar `#6B000F`). Brand-mark red `#C81E1E` is for the logo only. Status:
  success `#22C35D`, warning `#F59F0A`, info `#2662D9`, error `#EF4343`. Full dark theme included.
- **Type:** Plus Jakarta Sans (display) + Inter (body), 14px base, distinct heading family.
- **Shape:** radius 10–12px, soft neutral shadows, generous whitespace.
- **Chrome vs content:** maroon topbar/sidebar, white cards on light-grey canvas with hairline
  borders.
- **Voice:** Belgian Dutch, polite u-vorm, technically grounded, reassuring — never salesy.
