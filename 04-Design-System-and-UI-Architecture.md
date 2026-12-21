# 04. Design System & UI Architecture

UrjaNex implements a clean, enterprise energy intelligence interface inspired by modern Google Cloud, Linear, and Stripe clarity — prioritizing legible telemetry, restrained motion, and WCAG 2.2 AA contrast.

---

## Color Palette & Semantic Tokens

| Token | Hex | Usage |
|---|---|---|
| **Primary (Emerald)** | `#10B981` | Active telemetry status, savings highlights, positive forecast accuracy, primary CTAs |
| **Secondary (Electric Blue)** | `#2563EB` | DISCOM enterprise views, baseline curves, action badges |
| **Accent (Cyan)** | `#06B6D4` | Real-time meter pulse rings, AI forecast lines, live energy flow vectors |
| **Dark Surface Base** | `#07111F` | Primary dark workspace canvas (`#0B1526` / `#101B2E` card hierarchy) |
| **Light Surface Base** | `#F8FAFC` | Crisp light-mode workspace surface with high-contrast slate ink |
| **Warning** | `#F59E0B` | Peak-hour alerts, budget threshold warnings, Under Review incidents |
| **Critical** | `#EF4444` | High-severity anomalies, transformer load alerts, meter offline notices |

---

## Typography & Accessibility

- **Font Families:** `Inter` (dense analytics & forms), `Manrope` (UI body & labels), and `Space Grotesk` (hero metrics & display headings).
- **Contrast & Semantics:** Text contrast exceeds WCAG 2.2 AA (`>= 4.5:1` for body text), focus-visible outlines are preserved across keyboard navigation, and telemetry status always pairs color with explicit text labels (`Live`, `Demo Data`, `Under Review`).
- **Theme Switching:** Instant dark/light mode toggle persisted in Zustand (`useAppStore.ts`) across Landing, Consumer Dashboard, DISCOM Dashboard, and Settings.

---

## Visual Asset Pipeline (`frontend/public/assets/`)

All primary imagery is cleanly integrated and served locally without external hotlink fragility:
- `urjanex-logo.jpg` — Official UrjaNex AI brand emblem (`UrjaNexLogo.tsx`)
- `urjanex-hero-visual.jpg` & `urjanex-cloud-hero.jpg` — Clean enterprise energy grid & cloud telemetry visuals
- `urjanex-hardware-dark.jpg` & `urjanex-arch-dark.jpg` — Dark-surface smart meter hardware & architecture visuals
- `smart-meter-login-bg.jpg` — Split authentication side visual
- `default-avatar.jpg` — Generated professional user profile avatar

---

## Navigation & Layout Discipline

- **Desktop (`1440px` / `1920px`):** Fixed collapsible left navigation sidebar + persistent top bar (global search, meter selector, date range, live WS status pill, 14-language selector, theme toggle, notifications, user profile).
- **Mobile (`360px`–`430px` & Tablet):** Zero horizontal overflow, compact responsive header, touch-friendly ECharts toolbars, and a fixed 5-tab bottom bar (**Home, Analytics, AI Assistant, Alerts, Profile**).
