# Vernast CRM — Applied UI Kit

A runnable, applied example of the **Vernast is een Belgisch Design System** built as the
internal CRM admin workspace. It mounts a real React interface (no static mockup) so reviewers
and future agents can see the tokens, chrome, and components composed into one product-like surface.

## Run it

Open `ui_kits/app/index.html` in the Design System preview (it is served over HTTP by the host).
The entry page:

1. loads React 18, ReactDOM, and Babel standalone (pinned + SRI),
2. loads `../../colors_and_type.css` (the canonical tokens),
3. loads each component from `components/` (every file exposes `window.<Name>`),
4. mounts the composed `App` into `#root`.

## Structure

```
ui_kits/app/
├── index.html              # runnable browser entry — loads CSS + components, renders <App/>
├── README.md               # this file
└── components/
    ├── App.jsx             # app shell — composes the surface, owns selection + thread state
    ├── Topbar.jsx          # maroon sticky topbar (logo, page title, notifications, user menu)
    ├── Sidebar.jsx         # grouped collapsible admin/logistics nav (maroon surface)
    ├── ProjectList.jsx     # list/rail of project dossiers with status badges
    ├── ChatArea.jsx        # main workspace / conversation — header, stat cards, workflow phase, thread
    ├── MessageBubble.jsx   # team-support comment bubble (own vs. other)
    └── InputBar.jsx        # working comment composer (Enter sends, Shift+Enter newline)
```

## Roles → components

| Role | Component | Source basis |
|------|-----------|--------------|
| App shell | `App.jsx` | `src/components/layout/AppLayout.tsx` (role-based shell) |
| Topbar | `Topbar.jsx` | `src/components/layout/Topbar.tsx` |
| Sidebar / nav | `Sidebar.jsx` | `src/components/admin/AdminSidebar.tsx` |
| List rail | `ProjectList.jsx` | `src/components/admin/AdminProjectCard.tsx` |
| Main workspace / chat area | `ChatArea.jsx` | project detail + `WorkflowPhaseIndicator` + team-support thread |
| Message / comment | `MessageBubble.jsx` | `src/components/shared/team-support/…` |
| Composer | `InputBar.jsx` | team-support comment input |

## Usage workflow

1. Read `../../DESIGN.md` and `../../colors_and_type.css` first — never hardcode colours/fonts.
2. Reuse a component by copying its file; each is self-contained and reads tokens via CSS variables
   (`var(--vn-*)` or `hsl(var(--primary))`).
3. Keep the role split when extending: shell composes; leaf components stay presentational and
   receive props.

## Design notes

- **One accent.** Maroon (`--vn-red` / `#6E1212`) is the only brand colour. Status colours
  communicate state only.
- **Chrome is maroon, content is white.** Topbar `#601010`, admin sidebar `#6B000F`; the work
  area is white cards on a light-grey canvas with hairline borders and soft shadows.
- **Radius 10–12px**, 14px base body (Inter), Plus Jakarta Sans headings.
- **Real interaction.** The composer mutates thread state and renders a new `MessageBubble`;
  the sidebar collapses; selecting a project swaps the workspace. Focus rings are visible.
- **Reduced motion** is honoured globally via `colors_and_type.css`.

## Source basis

Components model the live Vernast CRM (`github.com/Mikail-vernast/Vernast-v2.0`). The original
TSX implementations are preserved under `../../source_examples/` and intake snapshots under
`../../context/github/`. This kit is a token-faithful re-composition, not a copy of proprietary code.
