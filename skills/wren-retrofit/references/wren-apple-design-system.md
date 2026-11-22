# Universal Web App Design System: Wren Concept 2 Logo × `apple.design.md`

> **Global Standard for ALL Web App Projects (Next.js, React, Vite, HTML Apps)**  
> Brand Assets Directory (Portable Source of Truth): `~/.gemini/config/knowledge/tech-standards/wren-brand-assets/`

---

## 1. Master Brand & Logo Identity — Wren Concept 2: The Agile Code Bird (`< />` Negative Space)

Use the 6 official Concept 2 assets stored in `wren-brand-assets/` (copy into `public/brand/` and `src/app/icon.svg` when scaffolding any new web app):

| # | Variant | Filename | Background / Use Case |
|---|---|---|---|
| 1 | **Primary Horizontal Lockup (Light Mode)** | `wren-concept-2-code-bird.svg` | Studio Off-White `#F8FAFC`, Deep Slate Navy `#0F172A`, Emerald `#10B981` |
| 2 | **Primary Horizontal Lockup (Dark Mode)** | `wren-concept-2-code-bird-dark.svg` | Deep Slate Navy `#0F172A`, Emerald-Mint gradient, crisp `#F8FAFC` wordmark |
| 3 | **App Icon Squircle (Dark Edition)** | `wren-concept-2-icon.svg` | `1:1` (`rx=36`), iOS/macOS, Desktop App, GitHub Org, Avatar |
| 4 | **App Icon Squircle (Light Edition)** | `wren-concept-2-icon-light.svg` | `1:1` (`rx=36`), Light Theme Dashboards & dark-backdrop badges |
| 5 | **Standalone Symbol (Transparent)** | `wren-concept-2-symbol-transparent.svg` | Top Navbar mark (`global-nav`) or subtle watermark |
| 6 | **Micro Favicon (`W` + Emerald Chevron)** | `wren-concept-2-monogram-w.svg` | Browser tab icon (`16px`–`32px`, copy directly to `src/app/icon.svg` or `public/favicon.svg`) |

### Logo Color, Geometry & Typography Spec
- **Brand Colors**:
  - Deep Slate Navy: `#0F172A` (`RGB 15, 23, 42`)
  - Tech Emerald: `#10B981` (`RGB 16, 185, 129`) — **Light Mode badge / status pill text on `#10B981` MUST be `#042F1E` (6.2:1 WCAG AA)**
  - Mint Glow: `#34D399` (`RGB 52, 211, 153`)
  - Studio Off-White: `#F8FAFC` (`RGB 248, 250, 252`)
- **Geometry**:
  - Tail angle: `45°` | Code brackets `< >`: `32°` (`9.5px` stroke on `160px` grid) | Center slash `/`: `14°` diamond (`#10B981`)
  - Clear space: `1X` around all sides (`X` = height of `n`) | Minimum sizes: Lockup `96px` / Icon `24px` / Monogram `16px`
- **Brand Wordmark Font**: `Plus Jakarta Sans ExtraBold (800)`, `letter-spacing: -0.035em` (`Wren` + `#10B981` dot `.`)

### Inline SVG Snippets (Ready for Navbar & Favicon)

**Adaptive Navbar Symbol (`< />` Agile Code Bird — uses `currentColor` for body + `#10B981` emerald diamond):**
```tsx
<svg viewBox="0 0 140 130" className="h-6 w-6" fill="none" aria-label="Wren Logo">
  <g transform="translate(-8, -4)">
    <path d="M30 14 C23 24, 22 33, 28 42 L48 64 L57 57 L30 14 Z" fill="currentColor" />
    <path d="M46 58 L22 74 L46 90" stroke="currentColor" strokeWidth="9.5" strokeLinecap="square" strokeLinejoin="miter" />
    <path d="M61 55 L53 72 L57 93 L65 75 Z" fill="#10B981" />
    <path d="M70 58 L93 74 L70 90" stroke="currentColor" strokeWidth="9.5" strokeLinecap="square" strokeLinejoin="miter" />
    <path
      fillRule="evenodd"
      clipRule="evenodd"
      d="M74 47 C86 33, 101 28, 117 35 L134 36 L121 45 L112 80 L71 105 L85 122 L62 105 L103 76 L111 47 C101 40, 89 43, 80 53 L74 47 Z M92 49 L111 41 L107 59 L92 49 Z"
      fill="currentColor"
    />
  </g>
</svg>
```

**Micro Favicon (`wren-concept-2-monogram-w.svg`):**
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120" width="100%" height="100%" fill="none">
  <rect width="120" height="120" rx="28" fill="#0F172A"/>
  <path d="M22 34 L36 34 L46 72 L60 40 L74 72 L84 34 L98 34 L81 88 L68 88 L60 66 L52 88 L39 88 L22 34 Z" fill="#F8FAFC"/>
  <path d="M52 58 L60 38 L68 58 L60 52 L52 58 Z" fill="#10B981"/>
</svg>
```

---

## 1.5 Standard Co-Brand Header Pattern (`[โลโก้นก < />] [ชื่อระบบ] | By Wren.`)

Every Web App uses a **single-row sticky `56px` Apple Frosted Glass Bar** (`bg-[#f5f5f7]/80 dark:bg-[#1d1d1f]/80`, `backdrop-filter: saturate(180%) blur(20px)`, bottom hairline `1px solid rgba(0,0,0,0.08)` / `rgba(255,255,255,0.10)`):
- **Left**: Variant 5 Standalone Symbol (`< />` `28px–32px`, `#0F172A` body + `#10B981` emerald center diamond in Light Mode; `#F8FAFC` body + `#34D399` in Dark Mode) + **`[System Name]`** (`18px–20px` weight `600`, tight `-0.28px` tracking) + `1px` vertical divider + **`By`** (`13px` muted) + **`Wren.`** (`15px` `Plus Jakarta Sans ExtraBold 800`, `-0.035em` tracking, `#10B981` dot).
- **Tab Icon**: Always mount Variant 6 (`wren-concept-2-monogram-w.svg`) as `<link rel="icon">`.

### Option A — React / Next.js / Vite (`WrenSystemHeader.tsx`)
```tsx
export function WrenSystemHeader({
  systemName,
  centerSlot,
  rightActions,
}: {
  systemName: string;
  centerSlot?: React.ReactNode;
  rightActions?: React.ReactNode;
}) {
  return (
    <header className="sticky top-0 z-40 h-[56px] w-full bg-[#f5f5f7]/80 dark:bg-[#1d1d1f]/80 backdrop-blur-xl saturate-180 border-b border-black/[0.08] dark:border-white/10">
      <div className="mx-auto flex h-full max-w-[1440px] items-center justify-between gap-4 px-4 sm:px-8">
        <div className="flex items-center gap-3 min-w-0">
          <svg viewBox="0 0 140 130" className="h-7 w-7 shrink-0 text-[#0F172A] dark:text-[#F8FAFC]" fill="none" aria-label="Wren Logo">
            <g transform="translate(-8, -4)">
              <path d="M30 14 C23 24, 22 33, 28 42 L48 64 L57 57 L30 14 Z" fill="currentColor" />
              <path d="M46 58 L22 74 L46 90" stroke="currentColor" strokeWidth="9.5" strokeLinecap="square" strokeLinejoin="miter" />
              <path d="M61 55 L53 72 L57 93 L65 75 Z" className="fill-[#10B981] dark:fill-[#34D399]" />
              <path d="M70 58 L93 74 L70 90" stroke="currentColor" strokeWidth="9.5" strokeLinecap="square" strokeLinejoin="miter" />
              <path fillRule="evenodd" clipRule="evenodd" d="M74 47 C86 33, 101 28, 117 35 L134 36 L121 45 L112 80 L71 105 L85 122 L62 105 L103 76 L111 47 C101 40, 89 43, 80 53 L74 47 Z M92 49 L111 41 L107 59 L92 49 Z" fill="currentColor" />
            </g>
          </svg>
          <span className="truncate text-[18px] sm:text-[20px] font-semibold tracking-[-0.28px] text-[#1d1d1f] dark:text-white">
            {systemName}
          </span>
          <span className="h-5 w-px bg-black/15 dark:bg-white/20 shrink-0" aria-hidden="true" />
          <span className="inline-flex items-baseline gap-1 shrink-0 select-none">
            <span className="text-[13px] font-normal text-[#7a7a7a] dark:text-[#cccccc]">By</span>
            <span className="text-[15px] font-extrabold tracking-[-0.035em] text-[#0F172A] dark:text-[#F8FAFC]">
              Wren<span className="text-[#10B981]">.</span>
            </span>
          </span>
        </div>
        {centerSlot}
        <div className="flex items-center gap-2 shrink-0">{rightActions}</div>
      </div>
    </header>
  );
}
```

### Option B — Standalone HTML / Google Apps Script (`Index.html` / `WebApp.html`)
```html
<!-- 1. Micro Favicon W + Emerald Chevron in <head> -->
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120'%3E%3Crect width='120' height='120' rx='28' fill='%230F172A'/%3E%3Cpath d='M22 34 L36 34 L46 72 L60 40 L74 72 L84 34 L98 34 L81 88 L68 88 L60 66 L52 88 L39 88 Z' fill='%23F8FAFC'/%3E%3Cpath d='M52 58 L60 38 L68 58 L60 52 Z' fill='%2310B981'/%3E%3C/svg%3E">

<!-- 2. Inline Frosted Co-Brand Header -->
<header class="wren-apple-header">
  <div class="wren-header-inner">
    <div class="wren-brand-lockup">
      <svg viewBox="0 0 140 130" class="wren-symbol" fill="none" aria-label="Wren Logo">
        <g transform="translate(-8, -4)">
          <path d="M30 14 C23 24, 22 33, 28 42 L48 64 L57 57 L30 14 Z" fill="currentColor"/>
          <path d="M46 58 L22 74 L46 90" stroke="currentColor" stroke-width="9.5" stroke-linecap="square" stroke-linejoin="miter"/>
          <path d="M61 55 L53 72 L57 93 L65 75 Z" fill="#10B981"/>
          <path d="M70 58 L93 74 L70 90" stroke="currentColor" stroke-width="9.5" stroke-linecap="square" stroke-linejoin="miter"/>
          <path fill-rule="evenodd" clip-rule="evenodd" d="M74 47 C86 33, 101 28, 117 35 L134 36 L121 45 L112 80 L71 105 L85 122 L62 105 L103 76 L111 47 C101 40, 89 43, 80 53 L74 47 Z M92 49 L111 41 L107 59 L92 49 Z" fill="currentColor"/>
        </g>
      </svg>
      <span class="wren-system-name">ชื่อระบบของคุณ</span>
      <span class="wren-divider" aria-hidden="true"></span>
      <span class="wren-by-tag"><span class="wren-by">By</span> <span class="wren-wordmark">Wren<span class="wren-dot">.</span></span></span>
    </div>
    <!-- Existing app actions / user badge stay on the right -->
  </div>
</header>

<style>
  body { background:#f5f5f7; color:#1d1d1f; font-family:-apple-system,BlinkMacSystemFont,'SF Pro Text','Inter','Noto Sans Thai',sans-serif; font-size:17px; line-height:1.47; letter-spacing:-0.374px; }
  .wren-apple-header { position:sticky; top:0; z-index:40; height:56px; background:rgba(245,245,247,0.80); backdrop-filter:saturate(180%) blur(20px); -webkit-backdrop-filter:saturate(180%) blur(20px); border-bottom:1px solid rgba(0,0,0,0.08); }
  .wren-header-inner { max-width:1440px; height:100%; margin:0 auto; padding:0 24px; display:flex; align-items:center; justify-content:space-between; gap:16px; }
  .wren-brand-lockup { display:flex; align-items:center; gap:12px; min-width:0; }
  .wren-symbol { width:28px; height:28px; color:#0F172A; flex-shrink:0; }
  .wren-system-name { font-size:19px; font-weight:600; letter-spacing:-0.28px; color:#1d1d1f; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  .wren-divider { width:1px; height:20px; background:rgba(0,0,0,0.15); flex-shrink:0; }
  .wren-by-tag { display:inline-flex; align-items:baseline; gap:4px; white-space:nowrap; }
  .wren-by { font-size:13px; font-weight:400; color:#7a7a7a; }
  .wren-wordmark { font-family:'Plus Jakarta Sans','Inter',sans-serif; font-size:15px; font-weight:800; letter-spacing:-0.035em; color:#0F172A; }
  .wren-dot { color:#10B981; }
</style>
```

---

## 2. `apple.design.md` Design Token Specification

### Color System (Single Interactive Accent Discipline)
| Token | Light Mode | Dark Mode | Role |
|---|---|---|---|
| `primary` | `#0066cc` (Action Blue) | `#0066cc` CTA / `#2997ff` Link | **Single interactive color**: links, pill CTAs, focus signal |
| `primary-focus` | `#0071e3` | `#0071e3` | Keyboard focus ring (`outline: 2px solid`) |
| `wren-emerald` | `#10B981` (text `#042F1E`) | `#10B981` (text `#042F1E`) | Brand dot & operational healthy status signal only |
| `canvas` | `#ffffff` | `#272729` (`surface-tile-1`) | Pure card / section surface |
| `canvas-parchment` | `#f5f5f7` | `#000000` / `#1d1d1f` | Default page canvas / alternating light section |
| `surface-tile-2 / 3` | `#fafafc` (`pearl`) | `#2a2a2c` / `#252527` | Stacked dark sections & video/code frames |
| `ink` / `body` | `#1d1d1f` | `#ffffff` (muted `#cccccc`) | Primary text (never pure `#000000` on light) |
| `ink-muted-48` | `#7a7a7a` | `#98989d` | Captions, disabled text, fine print |
| `hairline` | `#e0e0e0` | `rgba(255, 255, 255, 0.12)` | `1px` card & chip border |

### Typography, Weight Ladder & Thai Font Pairing
- **Font Stacks**:
  - **Display**: `'SF Pro Display', 'Plus Jakarta Sans', 'Noto Sans Thai', system-ui, -apple-system, sans-serif`
  - **Body / UI**: `'SF Pro Text', 'Inter', 'Noto Sans Thai', system-ui, -apple-system, sans-serif`
  - **Code / Numerics**: `'JetBrains Mono', 'SF Mono', Menlo, monospace` (`font-variant-numeric: tabular-nums` on every number/currency/SLA cell)
- **Weight Ladder**: **`300 / 400 / 600 / 700`** (**Weight `500` is deliberately absent**; `800` is reserved only for the `Wren.` wordmark).
- **Scale**:
  - `hero-display`: `56px` / `600` / `1.07` / `-0.28px`
  - `display-lg`: `40px` / `600` / `1.10` / `0`
  - `tagline`: `21px` / `600` / `1.19` / `0.231px`
  - `body`: **`17px`** / `400` / `1.47` / `-0.374px` (break the `16px` SaaS default)
  - `caption`: `14px` / `400` / `1.43` / `-0.224px`
  - `fine-print` / `nav-link`: `12px` / `400` / `1.0` / `-0.12px`

### Shapes, Elevation & Component Grammar
- **Corner Radii**: `0px` (edge-to-edge tiles), `8px` (`button-dark-utility` & inner thumbnails), `11px` (`button-pearl-capsule` & form inputs), **`18px`** (`store-utility-card` & app panels), **`9999px`** (pill CTAs, `search-input`, `segmented-pill`).
- **Elevation Philosophy**: **Zero drop-shadows on cards, buttons, or text.** Card separation uses surface alternation (`#ffffff` vs `#f5f5f7`) and `1px solid #e0e0e0` hairlines. Reserve the single system shadow `3px 5px 30px rgba(0, 0, 0, 0.22)` strictly for product renders/hero media resting on a surface.
- **Navigation Chrome**:
  - **Default (Web Apps & Dashboards)**: Single-row sticky `56px` Apple Frosted Glass Co-Brand Bar (Section 1.5) with `backdrop-filter: saturate(180%) blur(20px)`.
  - **Optional (Multi-Page Marketing / Product Sites only)**: Two-Row Navigation (`44px` persistent `#000000` or `#0F172A` `global-nav` + `52px` sticky frosted `sub-nav-frosted`), plus `64px` `floating-sticky-bar` where needed.
- **Micro-interaction & Anti-Slop**: `active:scale-95` (`transform: scale(0.95)`) on all buttons; **zero emojis in UI** (use Lucide vector SVG icons).

---

## 3. Ready-to-Copy Tailwind v4 `globals.css` Template

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));

@layer base {
  :root {
    --background: 240 11% 96%;          /* #f5f5f7 Apple Parchment */
    --foreground: 240 3% 12%;           /* #1d1d1f Near-Black Ink */
    --card: 0 0% 100%;                  /* #ffffff Pure White */
    --card-foreground: 240 3% 12%;
    --popover: 0 0% 100%;
    --popover-foreground: 240 3% 12%;
    --primary: 210 100% 40%;            /* #0066cc Action Blue */
    --primary-foreground: 0 0% 100%;    /* #ffffff */
    --primary-focus: 210 100% 45%;      /* #0071e3 Focus Blue */
    --secondary: 240 20% 98%;           /* #fafafc Pearl */
    --secondary-foreground: 0 0% 20%;   /* #333333 */
    --muted: 240 11% 96%;               /* #f5f5f7 */
    --muted-foreground: 0 0% 48%;       /* #7a7a7a */
    --accent: 210 100% 40%;             /* #0066cc */
    --accent-foreground: 0 0% 100%;
    --destructive: 0 84% 60%;
    --destructive-foreground: 0 0% 100%;
    --border: 0 0% 88%;                 /* #e0e0e0 Hairline */
    --input: 0 0% 88%;
    --ring: 210 100% 45%;               /* #0071e3 */
    --radius: 1.125rem;                 /* 18px Apple Utility Card */

    /* Wren Brand Concept 2 Tokens */
    --wren-navy: #0F172A;
    --wren-emerald: #10B981;
    --wren-emerald-ink: #042F1E;
    --wren-mint: #34D399;
    --wren-offwhite: #F8FAFC;
  }

  .dark {
    --background: 0 0% 0%;              /* #000000 Pure Black */
    --foreground: 0 0% 100%;            /* #ffffff */
    --card: 240 2% 16%;                 /* #272729 surface-tile-1 */
    --card-foreground: 0 0% 100%;
    --popover: 240 2% 17%;              /* #2a2a2c surface-tile-2 */
    --popover-foreground: 0 0% 100%;
    --primary: 210 100% 40%;            /* #0066cc Pill CTA */
    --primary-foreground: 0 0% 100%;
    --secondary: 240 2% 17%;            /* #2a2a2c */
    --secondary-foreground: 0 0% 100%;
    --muted: 240 2% 15%;                /* #252527 surface-tile-3 */
    --muted-foreground: 0 0% 80%;       /* #cccccc */
    --accent: 210 100% 58%;             /* #2997ff Sky Link Blue */
    --accent-foreground: 0 0% 100%;
    --destructive: 0 72% 51%;
    --destructive-foreground: 0 0% 100%;
    --border: 240 2% 24%;
    --input: 240 2% 24%;
    --ring: 210 100% 58%;               /* #2997ff */
    --radius: 1.125rem;
  }
}

.apple-frosted {
  backdrop-filter: saturate(180%) blur(20px);
  -webkit-backdrop-filter: saturate(180%) blur(20px);
}

.apple-product-shadow {
  box-shadow: 3px 5px 30px 0 rgba(0, 0, 0, 0.22);
}

.tabular-nums {
  font-variant-numeric: tabular-nums;
}
```

---

## 4. Existing Web App Retrofit Protocol

When the user triggers `/wren-retrofit` or asks to upgrade an existing Web App (e.g., `"ปรับ UI เป็น Wren"`, `"อัปเกรดเป็น By Wren ชื่อระบบ: <ชื่อระบบ>"`, React/Vite/Next.js, or Google Apps Script `.html` apps — see `~/.gemini/config/skills/wren-retrofit/SKILL.md`), always execute a **Full Retrofit**:

1. **System Name & Color Mode Defaults**:
   - Auto-extract `<System Name>` from the existing `<title>`, top header/navbar heading, or `package.json` whenever not explicitly supplied by the user.
   - Default to **Light Mode** (`#f5f5f7` canvas / `#ffffff` cards); include Dark Mode rules only if the existing system already supports Dark Mode.
2. **Header & Favicon Upgrade**:
   - Mount Variant 6 (`W` + Emerald Chevron) as the browser tab favicon (`src/app/icon.svg` or `<link rel="icon">` data URI).
   - Replace/update the top header bar to the `56px` Apple Frosted Glass Bar displaying **`[Standalone Symbol < />]  <System Name>  |  By Wren.`** (Section 1.5).
3. **Full UI/CSS Modernization (`apple.design.md`)**:
   - Restyle page backgrounds to `#f5f5f7` Parchment (Light; `#000000`–`#1d1d1f` only when preserving existing Dark Mode), cards to `#ffffff` (`#272729` Dark) with `rounded-[18px]`, `1px solid #e0e0e0` hairline borders, and **zero card box-shadows**.
   - Restyle primary CTAs to `#0066cc` full-pill (`9999px`) buttons with `active:scale-95`, secondary actions to ghost pills (`1px solid #0066cc`), segmented filters to `AppleSegmentedPill`, inputs to `11px` / `44px` search pill, and numeric tables to `tabular-nums`.
   - Enforce `17px` body copy (`1.47` line-height), weight ladder `300 / 400 / 600 / 700` (avoiding `500`), Thai font pairing (`Noto Sans Thai`), and zero emojis in UI controls (use Lucide/inline SVG icons).
4. **Zero-Regression Functional Safety Contract (Mandatory)**:
   - **Preserve 100% of existing business logic, state hooks, form `name`/`id` attributes, DOM element IDs queried by JS, `onclick`/`onchange` handlers, API/Apps Script `google.script.run` calls, and print/export CSS rules (`@media print`).**
   - Verify after retrofitting via build/lint/tests and live browser inspection (`browser` subagent). For code pasted directly in chat (such as Google Apps Script `Index.html`), render a temporary preview at `~/.gemini/antigravity/scratch/wren-preview/preview.html` (with a preview-only `window.google` mock if needed) for `browser` inspection, then deliver clean production code without the temporary mock.
