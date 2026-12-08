# Section-by-Section Prompt Playbook — YESH.BUILDS

A structured prompt sequence for building and refining **YESH.BUILDS** layer by layer with an AI coding agent, starting from design tokens and static schemas through custom canvas engines, procedural audio, and production performance tuning.

---

## Phase 0 — Architectural Brief & Design System Foundation

> **Prompt 0:**
> Scaffold a static-first React 18 + TypeScript + Vite 5 + Tailwind CSS 3 portfolio codebase for **YESH.BUILDS** deployed on Vercel (`vercel.json`).
> - Define dark tactical/nocturnal color tokens in `tailwind.config.js` and `src/index.css`: `#030712` (`cyber-dark`), `#0a0f1d` (`cyber-card`), `#00f0ff` (cyan), `#22c55e`/`#10b981` (emerald), `#f59e0b` (amber), and `#ff2a85` (neon pink).
> - Pair Google Fonts (`Teko`, `Oswald`, `Bebas Neue`, `Rajdhani`, `Space Grotesk`, `Inter`, `JetBrains Mono`) using non-render-blocking `media="print" onload="this.media='all'"` in `index.html`.
> - Isolate all portfolio content into strongly typed modules inside `src/data/`: `profile.ts`, `skills.ts`, `projects.ts` (`FEATURED_PROJECTS`), `experience.ts` (`MISSION_LEVELS`), `achievements.ts`, `socialLinks.ts`, and `portfolioData.ts`.
> - Configure `vercel.json` with `immutable` 1-year caching for `/assets/*`, 30-day `stale-while-revalidate` headers for media/certificates/projects, strict security headers (`nosniff`, `SAMEORIGIN`, `strict-origin-when-cross-origin`), and an SPA fallback rewrite to `/index.html`.

---

## Phase 1 — Zero-Dependency Procedural Web Audio Engine (`src/utils/audio.ts`)

> **Prompt 1:**
> Build a singleton `SoundSystem` class in `src/utils/audio.ts` using only the browser Web Audio API (no external audio files).
> - Route all synthesized sounds through `masterGain -> 15.5kHz lowpass filter -> DynamicsCompressor (-6dB threshold, 8:1 ratio)` to prevent harsh digital peaks or clipping.
> - Implement intro cues (`startIntroDrone`, `playCityAtmosphere`, `playHeadlightClick`, `playEngineIgnition`, `playSmokeWhoosh`, `playCinematicRiser`, `playTitleImpact`, `playLoadingComplete`, `playPortfolioTransition`) plus subtle debounced (`80ms`) UI cues (`playHover`, `playClick`, `playProjectTab`, `playProjectLaunch`, `playModalOpen`, `playMilestoneEnter`, `playUnlock`, `playFormSuccess`, `playFormError`).
> - Persist mute state in `localStorage`, unlock `AudioContext` on the first user gesture (`click`, `keydown`, `touchstart`, `pointerdown`), fade and suspend audio on `document.hidden`, and keep background music disabled once the main portfolio loads.

---

## Phase 2 — Live Multi-Depth Atmosphere & Fine-Pointer Cursor

> **Prompt 2:**
> 1. Create `LiveCinematicEnvironment.tsx` wrapped in `React.memo`:
>    - Layer three GPU-composited radial glow orbs (`translate3d`/`scale3d` keyframes), a diagonal atmospheric light beam, a subtle tactical grid, CRT scanlines, and an HTML5 `<canvas>` particle simulation.
>    - Split particles into `45%` far starlight, `40%` mid dust, and `15%` near radial bokeh with adaptive counts (`22` mobile, `38` tablet/low-core, `65` desktop), smooth mouse/scroll parallax lerping, `visibilitychange` loop pause, and static fallback rendering under `prefers-reduced-motion`.
> 2. Create `CustomCursor.tsx` gated on `window.matchMedia('(pointer: fine)')`, updating position directly via `ref.style.transform = translate3d(...)` and expanding ring state when hovering interactive controls or `[data-cursor-text]` targets.

---

## Phase 3 — 8.2-Second Cinematic Intro Sequence (`IntroSequence.tsx`)

> **Prompt 3:**
> Implement `IntroSequence.tsx` with a 4-phase 8,200ms timeline (`0–1.6s` teaser, `1.6–4.5s` chrome `PORTFOLIO` sweep, `4.5–6.0s` `YESH.BUILDS` morph, `6.0–8.2s` CTA reveal).
> - Render a `<picture>` WebP Toyota Supra night backdrop as the prioritized LCP element with slow camera drift (`transform-gpu`), pulsing LED taillight clusters, and a 75-particle canvas burnout smoke emitter around the rear tires and exhaust.
> - Drive the bottom progress bar width and percentage text directly via DOM refs inside `requestAnimationFrame` to avoid React re-render overhead.
> - Allow immediate skip via `SKIP INTRO`, `Escape`, `Space`, or `Enter`, bypass automatically under `prefers-reduced-motion`, and record `yesh_intro_seen` in `sessionStorage`.

---

## Phase 4 — Sticky Hero & 30-Frame Portrait Turntable (`CinematicHero.tsx`, `PortraitTurntable.tsx`)

> **Prompt 4:**
> 1. Build `CinematicHero.tsx` inside a sticky `180vh` / `220vh` scroll track featuring the rotating `DEV CYCLE` typewriter badge (`CODE`, `BUILD`, `LEARN`, `SHIP`, `REPEAT`), oversized headline, bio card, `EXPLORE PROJECTS` + `VIEW RESUME` CTAs, and centered scroll indicator.
> 2. Build `PortraitTurntable.tsx` rendering 30 `854x480` WebP frames (`/frames-main/ezgif-frame-001..030.webp`) with `.png` fallback on a single `<canvas>`.
>    - Load Frame 0 immediately, then batch-load frames 1–29 in groups of 4 during `requestIdleCallback`.
>    - Implement `getNearestAvailableImage()` outward lookup so rapid scrubbing never blanks the canvas.
>    - Map sticky hero scroll (`Math.floor(progress * 30)`), horizontal pointer-capture drag (`12px/frame`), scrub-bar clicks, and keyboard `ArrowLeft`/`ArrowRight`/`Home`/`End` navigation seamlessly, synced to a rotating pedestal azimuth indicator.

---

## Phase 5 — HUD Navigation Bar & Fullscreen `[ESC]` Start Menu

> **Prompt 5:**
> Build `HUDNavigation.tsx` and `BrandLogo.tsx`:
> - Fixed top telemetry bar displaying the 3D `Y` emblem, pill section links driven by `App.tsx` scroll tracking (`hero`, `profile`, `academy`, `skills`, `missions`, `journey`, `achievements`, `contact`), direct `RESUME` PDF link, live `24h` clock, and `MENU [ESC]` toggle.
> - Fullscreen `[ESC]` start menu overlay pairing interactive sound-enabled nav items on the left with an operative cutout card on the right.

---

## Phase 6 — Dossier Sections: About, Academy & Skills Inventory

> **Prompt 6:**
> Build `CharacterProfile.tsx`, `AcademySection.tsx`, and `SkillsInventory.tsx` following a uniform dark vignette backdrop + `max-w-6xl` card grid:
> - **About Me:** Operative cutout avatar, narrative bio, academic/project metrics, and active engineering priorities list.
> - **Education & Credentials:** Two-stage progression bar and side-by-side cards for Vivekananda Matric Higher Secondary School (SSLC/HSC scores) and B.Tech IT at MAMCET (Anna University, CGPA & Reg No).
> - **Skills & Technologies:** Category filter tabs, interactive icon grid, and right-hand inspection panel showing practical build usage and status pills (`USED IN PROJECTS`, `CURRENTLY LEARNING`, `EXPLORING`).

---

## Phase 7 — Featured Projects Mission System (`MissionSystem.tsx`, `projects.ts`)

> **Prompt 7:**
> Build `MissionSystem.tsx` backed by `FEATURED_PROJECTS` in `src/data/projects.ts`:
> - Render a balanced `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3` selector grid for all 6 builds (**CampusFix AI**, **AngadiFlow**, **Travroidd**, **Parambariyam Cashews**, **YESH.BUILDS Portfolio**, and **Oasis Pizza**).
> - Display the selected project dossier with mission/type badges, tagline, prose summary, core capabilities list, tech stack pills, preview image card (`OPEN SITE`), and dual CTA links: `VIEW LIVE PROJECT` (`liveUrl`) plus conditional `GITHUB REPO` (`repoUrl`).
> - Enforce `target="_blank" rel="noopener noreferrer"` on every outbound anchor and verify clean wrapping on `375px` mobile and `1280px` desktop viewports.

---

## Phase 8 — Scroll-Synced Jawa Highway Career Map (`CareerMap.tsx`)

> **Prompt 8:**
> Build `CareerMap.tsx` mapping 5 milestones (`MISSION_LEVELS`) along interactive SVG cubic Bezier highways:
> - Define `DESKTOP_ROAD_PATH` (`1000x660`) and `MOBILE_ROAD_PATH` (`380x840`) with pre-computed waypoint ratios (`0.0`, `0.28`, `0.55`, `0.84`, `1.0`).
> - Sample `path.getTotalLength()` and `path.getPointAtLength()` (`+5` lookahead tangent) to orient the Jawa rider and clamp realistic lean angles (`-12°..+12°` desktop, `-15°..+15°` mobile).
> - Sync highway progress bidirectionally with viewport scroll while allowing users to click checkpoints or Prev/Next buttons for smooth `easeInOutCubic` rider travel.

---

## Phase 9 — Credentials Vault, WhatsApp Relay & Confetti Finale

> **Prompt 9:**
> 1. `AchievementBoard.tsx`: Filterable 12-certificate grid with lazy previews and an `AnimatePresence` lightbox modal featuring full resolution preview, verification note, and `VIEW OFFICIAL PDF` download.
> 2. `ContactMission.tsx`: Two-column directory + enquiry form validating non-empty name, email format regex, and message, sanitizing the WhatsApp phone number, encoding a structured enquiry into `https://wa.me/...`, and opening safely with a fallback anchor if popups are blocked.
> 3. `MissionCompleteFooter.tsx`: `MISSION COMPLETE` finale banner with `canvas-confetti` celebration burst on `BACK TO TOP`, smooth nav links, and verified social icons.

---

## Phase 10 — Floating 63-Frame Cutout Scrubber (`ViceCitySignature.tsx`)

> **Prompt 10:**
> Build `ViceCitySignature.tsx` pinned to the bottom-left corner once the intro finishes:
> - Map full-page scroll progress across `Math.min(62, Math.floor(progress * 63))` on `/frames/frame_001..063.png` (isolated from the hero 30-frame sequence).
> - In `getCutoutMiniCanvas()`, run a left/right/top brightness-saturation perimeter scan, a 2-pass Chamfer 3-4 distance transform, sub-pixel edge alpha feathering (`d < 2.5`), and light-halo darkening so the floating figure blends seamlessly onto `#030712` without boxy borders or white fringing.

---

## Phase 11 — Performance & Mobile Refinement Rounds

> **Prompt 11 (Audit & Polish):**
> Perform a targeted performance and responsiveness pass:
> 1. Configure Vite `manualChunks` (`vendor-react`, `vendor-motion`, `vendor-icons`, `vendor-utils`) and remove unused library overhead.
> 2. Isolate the true LCP preload (`intro_supra_bg.webp`) and eliminate duplicate `LiveCinematicEnvironment` background loops.
> 3. Verify WCAG text contrast across muted labels (`slate-300`/`slate-400`), test `0px` horizontal overflow across `375×812`, `768×1024`, and `1280×900` viewports, and confirm zero console errors in `vite preview`.
