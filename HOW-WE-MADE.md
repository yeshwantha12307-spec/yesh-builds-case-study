# How We Made YESH.BUILDS

## 1. Visual Direction & Design Token System

Rather than adapting a standard light/minimalist template, **YESH.BUILDS** was crafted around an **open-world tactical HUD and nocturnal Vice City skyline** aesthetic — pairing deep obsidian backdrops with crisp neon telemetry accents and a multi-font editorial hierarchy:

* **Surface & Background Tokens (`tailwind.config.js` & `src/index.css`):**
  * Deep Canvas Dark (`#030712`), Card Surface (`#0a0f1d`), Midnight Backdrop (`#070d1e`), Subtle Card Border (`#1e293b`), and Smoked Glass HUD panels (`.hud-corner-box` with `backdrop-filter: blur(12px)`).
* **Telemetry Accent Tokens:**
  * Signature Emerald (`#22c55e` / `#10b981`) for active mission states and primary CTAs.
  * Cyber Cyan (`#00f0ff`) for technical stacks, radar rings, and tactical crosshairs.
  * Vice Amber / Gold (`#f59e0b` / `#fbbf24`) for navigation active states, academic honors, and hero milestones.
  * Neon Pink (`#ff2a85`) for verified credential badges and celebration accents.
* **Typography Hierarchy:**
  * **Display Headings (`font-heading`):** `Teko`, `Oswald`, and `Bebas Neue` for uppercase monumental titles and section headers.
  * **HUD Labels (`font-display`):** `Rajdhani` and `Space Grotesk` for crisp tactical badges, navigation pills, and action buttons.
  * **Prose (`font-sans`):** `Inter` with negative tracking (`-0.011em`) for scannable bios and project briefings.
  * **Telemetry Metadata (`font-mono`):** `JetBrains Mono` for system tags, timestamps, and stack pills.

---

## 2. Typed Static Data & Client State Architecture

**YESH.BUILDS** intentionally runs as a **100% static-first React 18 + TypeScript SPA** with zero runtime backend dependencies or exposed secrets:

* **Modular Data Registries (`src/data/*.ts`):**
  * `projects.ts` (`FEATURED_PROJECTS`) defines strongly typed `ProjectMission` records for all six primary builds (**CampusFix AI**, **AngadiFlow**, **Travroidd**, **Parambariyam Cashews**, **YESH.BUILDS Portfolio**, and **Oasis Pizza**), holding both `liveUrl` and optional `repoUrl` links alongside accent/theme tokens.
  * `skills.ts`, `experience.ts`, `achievements.ts`, `profile.ts`, `socialLinks.ts`, and `portfolioData.ts` isolate all portfolio copy, 12 verified credential previews/PDFs, and 5 highway checkpoints from presentation components.
* **Session & Preference Persistence:**
  * `sessionStorage` (`yesh_intro_seen`) ensures the 8.2-second cinematic startup sequence plays once per session without annoying repeat visitors on reload.
  * `localStorage` (`yesh_portfolio_sound_preference`) persists user mute/unmute preferences across sessions.
* **Module-Level In-Memory Media Caches:**
  * `imageCache` (`Map<number, HTMLImageElement>`) and `miniCanvasCache` (`Map<number, HTMLCanvasElement>`) preserve decoded frames and processed transparent cutouts across React component updates.

---

## 3. Custom Motion, Canvas & Web Audio Craftsmanship

Instead of shipping multi-megabyte 3D scene bundles or `.mp3` sound packs, every sensory layer is engineered directly on native browser APIs:

* **8.2-Second Cinematic Intro Sequence (`IntroSequence.tsx`):**
  * Coordinates 4 timeline phases (`0–1.6s` teaser, `1.6–4.5s` metallic `PORTFOLIO` chrome sweep, `4.5–6.0s` `YESH.BUILDS` morph, `6.0–8.2s` CTA reveal) backed by a 75-particle HTML5 Canvas dual-wheel burnout smoke simulator and animated LED taillight blooms.
  * Supports immediate bypass via `SKIP INTRO`, `Escape`, `Space`, or `Enter`, plus automatic completion under `prefers-reduced-motion`.
* **Zero-Dependency Procedural Web Audio Engine (`src/utils/audio.ts`):**
  * Synthesizes every sound effect mathematically using Web Audio oscillators (`sine`, `triangle`), white/pink noise buffers, biquad filters, and exponential gain ramps.
  * Routes all cues through a master chain (`MasterGain → 15.5kHz Warmth Low-Pass Filter → DynamicsCompressor (-6dB threshold, 8:1 ratio)`) to prevent digital clipping.
  * Enforces an `80ms` per-key debounce, unlocks cleanly on first user interaction (`click`, `keydown`, `touchstart`, `pointerdown`), and disables background portfolio music while keeping tactile click/transition feedback.
* **30-Frame Hero Turntable & 63-Frame Floating Cutout Scrubber (`PortraitTurntable.tsx` & `ViceCitySignature.tsx`):**
  * Maps sticky hero scroll progress (`Math.floor(progress * 30)`), horizontal pointer-capture dragging (`12px/frame`), and keyboard arrows to an `854×480` WebP frame sequence on `<canvas>`.
  * Applies an **in-browser 2-pass Chamfer 3-4 Distance Transform** on the bottom-left 63-frame mini portrait (`640×360`) to strip neutral studio backdrops, feather sub-pixel edges (`d < 2.5`), and defringe light halo pixels against the `#030712` background.
* **Jawa Highway Career Progression (`CareerMap.tsx`):**
  * Samples SVG cubic Bezier path geometry via `getTotalLength()` and `getPointAtLength()` to steer and lean a Jawa motorcycle rider (`±12°` desktop / `±15°` mobile) across 5 career milestones, syncing bidirectionally with vertical scroll and supporting smooth `easeInOutCubic` click-to-travel transitions.

---

## 4. Mobile Responsiveness Decisions

Mobile layouts (`375×812`) were engineered with dedicated structural rules rather than shrinking desktop containers:

* **Dual SVG Road Geometries (`CareerMap.tsx`):** Desktop uses a wide horizontal S-curve (`DESKTOP_ROAD_PATH`, `viewBox="0 0 1000 660"`), while mobile switches to a vertical serpentine path (`MOBILE_ROAD_PATH`, `viewBox="0 0 380 840"`) so waypoints never collide on narrow viewports.
* **Balanced Project Grid (`MissionSystem.tsx`):** Uses `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3` across the 6 featured builds so desktop renders a balanced `3×2` grid, tablet renders `2×3`, and mobile stacks cleanly with `flex-wrap` Live/Repo CTA buttons (`min-h-[48px]` touch targets).
* **Adaptive Canvas Budgets (`LiveCinematicEnvironment.tsx`):** Automatically caps particle density to `22` on mobile (`< 768px`), `38` on tablets or low-core devices (`hardwareConcurrency <= 4`), and `65` on high-power desktops.
* **Fine-Pointer Cursor Gating (`CustomCursor.tsx`):** Checks `window.matchMedia('(pointer: fine)')` on mount so touchscreens never render a floating crosshair overlay.

---

## 5. Security, Privacy & Link Validation Rules

* **Zero Exposed Secrets:** No API keys, OAuth secrets, database connection strings, or server credentials exist anywhere in client source or static bundles.
* **Strict Outbound Link Protection:** Every project demo link, GitHub case-study repository link, certificate PDF link, and social channel enforces `target="_blank" rel="noopener noreferrer"` to block reverse tab-nabbing.
* **Contact Enquiry Sanitization (`ContactMission.tsx`):** Trims and validates name, email regex, and message body client-side, strips non-numeric characters from the WhatsApp destination, and constructs an encoded `https://wa.me/...` deep link with a safe same-tab fallback if popups are blocked.
* **Edge Security Headers (`vercel.json`):** Enforces `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, and `Referrer-Policy: strict-origin-when-cross-origin` across all routes.

---

## 6. Performance Optimizations (Problem → Fix Audit)

| Problem Identified | Engineering Fix Implemented |
| :--- | :--- |
| **Main-thread React re-renders during 8.2s intro progress updates** | Replaced React percentage state updates inside `requestAnimationFrame` with direct DOM updates via `progressBarRef` and `progressTextRef` in `IntroSequence.tsx`. |
| **Duplicate animated background mounts between Intro and App** | Mounted `LiveCinematicEnvironment` cleanly once per active view and wrapped it in `React.memo`, eliminating duplicate particle canvas loops. |
| **LCP contention from heavy PNG hero sequences & render-blocking Google Fonts** | Converted all 30 hero frames to lightweight WebP (`/frames-main/ezgif-frame-*.webp`), isolated `<link rel="preload" as="image" href="/media/backgrounds/intro_supra_bg.webp">` for true LCP, and loaded Google Fonts asynchronously via `media="print" onload="this.media='all'"`. |
| **Early network saturation from 93 combined turntable frames** | Load Frame 0 immediately, then batch remaining frames in groups of 4 inside `requestIdleCallback` with `50ms` main-thread yields and `getNearestAvailableImage()` fallback lookup. |
| **Non-composited CSS animations & hidden-tab GPU drain** | Standardized volumetric orbs, chrome sweeps, and radar sweeps on hardware-composited `translate3d`/`scale3d`/`rotate3d` transforms, and paused particle `RAF` + suspended `AudioContext` on `document.hidden` (`visibilitychange`). |
| **Single monolithic vendor JS bundle** | Configured `manualChunks` in `vite.config.ts` separating `vendor-react`, `vendor-motion`, `vendor-icons`, and `vendor-utils` alongside 1-year `immutable` `/assets/*` CDN caching in `vercel.json`. |
