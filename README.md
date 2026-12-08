<!-- Top Animated Wave Hero Banner -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:030712,50:0A0F1D,100:10B981&height=230&section=header&text=YESH.BUILDS&fontSize=58&fontColor=F8FAFC&fontAlignY=36&animation=fadeIn&desc=Cinematic%20Open-World%20Developer%20Portfolio%20-%20React%2018%20%26%20Canvas%20Engineering&descSize=17&descColor=00F0FF&descAlignY=58" width="100%" alt="YESH.BUILDS Animated Banner" />

  <!-- Live Animated Typing Subtitle -->
  <a href="https://yesh-builds.vercel.app/" target="_blank" rel="noopener noreferrer">
    <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=850&color=22C55E&center=true&vCenter=true&width=820&height=44&lines=30-Frame+Scroll+%26+Drag+Turntable+%2B+63-Frame+Chamfer+Cutout;Zero-Dependency+Web+Audio+Synthesizer+with+Dynamics+Limiter;8.2s+Canvas+Tire+Smoke+Intro+%2B+Multi-Depth+Parallax+Particles;Interactive+SVG+Bezier+Career+Highway+%2B+6+Showcase+Deployments" alt="YESH.BUILDS Key Technical Features" />
  </a>

  <br />

  <!-- Primary Action & Tech Stack Badges -->
  <p>
    <a href="https://yesh-builds.vercel.app/" target="_blank" rel="noopener noreferrer">
      <img src="https://img.shields.io/badge/LIVE_PORTFOLIO-yesh--builds.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/React_18-TypeScript_5.6-030712?style=for-the-badge&logo=react&logoColor=00F0FF" alt="React 18 and TypeScript" />
    <img src="https://img.shields.io/badge/Vite_5-Manual_Chunks-0A0F1D?style=for-the-badge&logo=vite&logoColor=F59E0B" alt="Vite 5" />
    <img src="https://img.shields.io/badge/Tailwind_CSS_3-HUD_Tokens-030712?style=for-the-badge&logo=tailwindcss&logoColor=00F0FF" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Framer_Motion_11-Lenis_Scroll-0A0F1D?style=for-the-badge&logo=framer&logoColor=FF2A85" alt="Framer Motion and Lenis" />
    <img src="https://img.shields.io/badge/Web_Audio_API-HTML5_Canvas-030712?style=for-the-badge&logo=html5&logoColor=22C55E" alt="Web Audio API and HTML5 Canvas" />
  </p>

  <!-- Quick Navigation -->
  <p>
    <a href="#live-walkthrough"><b>Live Walkthrough</b></a> &bull;
    <a href="#system-architecture"><b>System Architecture</b></a> &bull;
    <a href="#features"><b>Features</b></a> &bull;
    <a href="#making-of-blueprint"><b>Making-Of Blueprint</b></a>
  </p>
</div>

---

## Project Vision

Most developer portfolios settle for static template cards or heavy WebGL embeds that stall initial paint. **YESH.BUILDS** was engineered as a **static-first cinematic open-world showcase** combining smooth 60 FPS HTML5 Canvas frame scrubbers, a real-time procedural Web Audio synthesizer, a tangent-aligned SVG Bezier career highway, and a structured mission briefing interface — deployed on **Vercel Edge CDN** with zero external audio assets or runtime database overhead.

> *Note: This public repository documents the system architecture, engineering decisions, build prompts, plain-language pseudocode, and visual walkthroughs. Production assets and full codebase reside in the private portfolio workspace.*

---

<a id="live-walkthrough"></a>

## Live Walkthrough

<div align="center">
  <a href="https://yesh-builds.vercel.app/" target="_blank" rel="noopener noreferrer">
    <img src="./assets/demo.gif" width="90%" alt="YESH.BUILDS Interactive Portfolio Walkthrough" />
  </a>
  <p><sub><b>Walkthrough:</b> Drop a recorded screen capture at <code>./assets/demo.gif</code> to animate the 8.2s Intro Sequence, 30-Frame Hero Turntable, Jawa Career Highway, and 6-Build Mission Dossier.</sub></p>
</div>

---

<a id="system-architecture"></a>

## System Architecture

Because **YESH.BUILDS** is a pure client-side React 18 SPA, every runtime pipeline runs cleanly in the browser and edge CDN — keeping secrets out of the bundle while orchestrating progressive media caching, GPU-composited motion, and safe outbound handoffs.

<div align="center">
  <img src="./assets/architecture.svg" width="95%" alt="YESH.BUILDS Animated System Architecture Diagram" />
</div>

<br />

<details>
<summary><b>Click to Expand: Core Engineering Pillars &amp; Runtime Guardrails</b></summary>
<br />

| Pillar | Architectural Implementation |
| :--- | :--- |
| **Security &amp; Link Hygiene** | Zero private API keys or credentials in client code; strict `vercel.json` headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`); all external project, repo, WhatsApp, and PDF links enforce `target="_blank" rel="noopener noreferrer"`. |
| **State &amp; Data Registries** | Compile-time TypeScript schemas (`src/data/*.ts`) drive 6 featured projects, 12 verified credentials, categorized skills, and 5 career checkpoints; `sessionStorage` gates the once-per-session intro, while `localStorage` remembers audio mute preferences. |
| **Performance &amp; Caching** | Isolated Supra LCP preload + non-blocking async font loading (`media="print"` swap), Vite 5 manual vendor chunks (`react`, `motion`, `icons`, `utils`), `requestIdleCallback` batch-4 WebP frame preloading, and `visibilitychange` RAF/Audio suspension. |
| **Mobile UX &amp; Accessibility** | Dedicated desktop (`1000x660`) and mobile (`380x840`) SVG Bezier career paths, adaptive canvas particle counts (`22` mobile vs `65` desktop), `(pointer: fine)` cursor gating, `[ESC]` menu shortcuts, and `prefers-reduced-motion` fallbacks. |
| **Edge Deployment** | Deployed via `vercel.json` with 1-year `immutable` caching for hashed `/assets/*`, 30-day `stale-while-revalidate` headers for `/media`, `/projects`, `/certificates`, and `/brand`, plus a clean SPA fallback rewrite to `/index.html`. |

</details>

---

<a id="features"></a>

## Showcase Tour &amp; Interactive Sections

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/01-intro-sequence.png" alt="Cinematic Intro Sequence" /><br/>
      <b>01 · 8.2s Cinematic Intro Sequence</b><br/>
      <sub>Dual-wheel 75-particle canvas tire smoke, chrome sweep typography, and synchronized Web Audio risers with ESC skip</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/02-hero-turntable.png" alt="Hero and 30-Frame Turntable" /><br/>
      <b>02 · Sticky Hero &amp; 30-Frame Turntable</b><br/>
      <sub>Scroll-driven and pointer-draggable 16:9 WebP sequence with nearest-frame fallback and idle batch preloading</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/03-about-academy.png" alt="Developer Profile and Academic Record" /><br/>
      <b>03 · Developer Dossier &amp; Academic Record</b><br/>
      <sub>Operative bio card, active development priorities, and two-stage schooling to Anna University IT record</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/04-skills-inventory.png" alt="Skills and Technology Inventory" /><br/>
      <b>04 · Categorized Skills &amp; Item Inspector</b><br/>
      <sub>Filterable technical loadout slots paired with a live side inspector detailing real production build usage</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/05-featured-projects.png" alt="Featured Projects Mission System" /><br/>
      <b>05 · Featured Projects Mission System</b><br/>
      <sub>6-build grid (CampusFix AI, AngadiFlow, Travroidd, Parambariyam Cashews, YESH.BUILDS, Oasis Pizza) with Live &amp; Repo CTAs</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/06-career-highway.png" alt="Jawa Highway Career Map" /><br/>
      <b>06 · Jawa Highway Career Trajectory</b><br/>
      <sub>Scroll-synchronized SVG cubic Bezier road steering a lean-angled Jawa rider across 5 verified checkpoints</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/07-achievements-vault.png" alt="Verified Credentials Vault" /><br/>
      <b>07 · Verified Credentials Vault &amp; Modal</b><br/>
      <sub>Category-filtered 12-certificate archive with high-resolution lightbox previews and direct official PDF downloads</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/08-contact-footer.png" alt="WhatsApp Relay and Mission Complete Footer" /><br/>
      <b>08 · WhatsApp Relay, Finale &amp; 63-Frame Scrubber</b><br/>
      <sub>Validated wa.me enquiry transmitter, confetti back-to-top finale, and floating Chamfer-cutout portrait scrubber</sub>
    </td>
  </tr>
</table>

---

<a id="making-of-blueprint"></a>

## Making-Of Blueprint

Explore the complete engineering documentation behind **YESH.BUILDS**:

| File | Description |
| :--- | :--- |
| **[HOW-WE-MADE.md](HOW-WE-MADE.md)** | Design palette tokens, modular TypeScript schemas, Chamfer 3-4 defringing, Web Audio synthesis, mobile UX, and performance audit fixes |
| **[PROMPTS.md](PROMPTS.md)** | Step-by-step architectural and section-level prompt playbook for reconstructing and refining each module cleanly |
| **[PSEUDOCODE.md](PSEUDOCODE.md)** | Plain-language algorithms for the 30-frame scrubber, Chamfer alpha feathering, Web Audio limiter chain, SVG Bezier lean math, and smoke canvas |

---

<div align="center">
  <p><b>Engineered &amp; Deployed by Yeshwanth Akbar</b> &bull; B.Tech IT (Anna University) &bull; Tamil Nadu, India</p>
  <a href="https://yesh-builds.vercel.app/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/VISIT_LIVE_PORTFOLIO-https%3A%2F%2Fyesh--builds.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white" alt="Visit YESH.BUILDS Live" />
  </a>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:10B981,55:0A0F1D,100:030712&height=120&section=footer" width="100%" alt="YESH.BUILDS Footer Wave" />
</div>
