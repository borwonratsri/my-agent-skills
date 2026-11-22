---
name: wren-retrofit
description: >-
  Full UI/UX retrofit skill applying Wren Concept 2 (< /> Co-Brand Header, Favicon W) and
  apple.design.md tokens to existing React/Next.js/Vite, Google Apps Script (Index.html), or
  standalone HTML/CSS/JS apps while preserving 100% of existing business logic. Trigger on
  /wren-retrofit, "ปรับ UI เป็น Wren", "อัปเกรดเป็น By Wren", or requests to apply Wren design
  to an existing system.
---

# Wren Design System Full Retrofit (`/wren-retrofit`)

Upgrade any existing Web App (React/Next.js/Vite, Google Apps Script `.html`, or standalone HTML/CSS/JS) to the **Wren Concept 2 × `apple.design.md`** standard.

## Design System & Brand Assets
Read the design specification before editing styles or layout components:
- **Bundled standalone spec (always available):** `references/wren-apple-design-system.md` and 6 SVG logos in `assets/`
- **Local Knowledge Vault override (if present):** `~/.gemini/config/knowledge/tech-standards/wren-apple-design-system.md` and `~/.gemini/config/knowledge/tech-standards/wren-brand-assets/`

Also consult `ui-taste` / `website-design` as needed for spacing and polish.

## Settled Operating Rules

1. **Always Full Retrofit (Header + Favicon + Full UI/CSS):**
   - **Co-Brand Header (`56px` sticky Apple Frosted Glass Bar):** Mount `[< />] <System Name> | By Wren.` using Section 1.5 of `wren-apple-design-system.md` (Option A TSX for React/Next.js/Vite; Option B inline HTML/CSS for standalone HTML or Google Apps Script).
   - **Favicon:** Mount Variant 6 (`W` + Emerald Chevron) via `src/app/icon.svg` or `<link rel="icon" type="image/svg+xml" ...>` data URI.
   - **Full `apple.design.md` Restyling:**
     - Page canvas `#f5f5f7` Parchment; cards `#ffffff` with `18px` radius, `1px solid #e0e0e0` hairline borders, and **zero card box-shadows**.
     - Primary CTAs as `#0066cc` full-pill (`9999px`) buttons with `active:scale-95`; secondary actions as ghost pills (`1px solid #0066cc`); form inputs with `11px` radius (or `44px` search pill).
     - `17px` body copy (`1.47` line-height), weight ladder `300 / 400 / 600 / 700` (avoid `500`), Thai font pairing (`Noto Sans Thai`), and `font-variant-numeric: tabular-nums` on numeric tables and KPIs.
     - Replace UI emojis in buttons, nav links, and headers with clean inline Lucide SVG icons.

2. **Auto-Detect `<System Name>` Without Asking:**
   - If the user provides `<System Name>`, use it directly.
   - If omitted, extract `<System Name>` automatically from the existing `<title>`, top header/navbar heading, or `package.json` (`name`) without stopping to ask.

3. **Light Mode Default:**
   - Apply Light Mode (`#f5f5f7` canvas / `#ffffff` cards) by default.
   - Include Dark Mode styles/toggles **only** when the existing codebase already implements Dark Mode.

4. **Zero-Regression Functional Safety Contract (Mandatory):**
   - Preserve 100% of existing business logic, React/Vue/vanilla state hooks, form `name`/`id` attributes, all DOM element IDs and selectors queried by JS, `onclick`/`onchange`/event handlers, API endpoints, `google.script.run` calls, and `@media print` rules.

## Verification Workflow (`Prove It Works`)

Choose the verification path matching how the user provided the code:

- **Path A — Local Repo / Workspace Files:**
  1. Edit the files in place (copying SVG assets from `assets/` or `wren-brand-assets/` into `public/brand/` / `src/app/icon.svg` when applicable).
  2. Run the project's lint, typecheck, and build/test commands.
  3. Inspect the running UI and console/network state via the `browser` subagent (`Model: "flash"`).

- **Path B — Pasted Code in Chat (e.g., Google Apps Script `Index.html`):**
  1. Write a temporary preview HTML file at `~/.gemini/antigravity/scratch/wren-preview/preview.html`.
  2. For Google Apps Script templates containing `google.script.run` or Apps Script `<?!= ... ?>` tags, add a non-intrusive `window.google = window.google || { script: { run: new Proxy({}, { get: () => () => {} }) } };` stub **strictly inside the preview file** (and strip server-template tags safely in preview) so the UI renders cleanly without console errors.
  3. Open and inspect the preview via the `browser` subagent (`Model: "flash"`) to check header alignment, Thai typography, table layout, contrast, and zero console errors.
  4. Output the clean, complete production code **without** the temporary `window.google` preview mock so the user can copy-paste directly back into Apps Script.
