# 🌟 Shyam Kishor Sah — Ultra-Premium Portfolio Website

> **The complete, everything-included documentation** for rebuilding [shyamkishorsah.com.np](https://shyamkishorsah.com.np/) as a modern, animated, 3D-rich Next.js application — from project vision to final deployment, with every implementation task broken down step by step.

| | |
|---|---|
| **Owner** | Shyam Kishor Sah 👋 |
| **New project location** | `d:\shyam\portfolio-next` (scaffolded in Task 1) |
| **Legacy site (content source)** | `D:\ShyamPortfolio\portfolio` · [https://shyamkishorsah.com.np/](https://shyamkishorsah.com.np/) |
| **Live target** | GitHub Pages → custom domain **shyamkishorsah.com.np** |
| **Session** | Next.js + Three.js + GSAP/Framer Motion premium rebuild |

---

## 📑 Table of Contents

1. [About This Repo](#1-about-this-repo)
2. [About the Owner (Portfolio Content Source)](#2-about-the-owner-portfolio-content-source)
3. [Project Vision & Goals](#3-project-vision--goals)
4. [Full Technology Stack](#4-full-technology-stack)
5. [Site Architecture (Multi-Route)](#5-site-architecture-multi-route)
6. [Complete Route-by-Route Content Map](#6-complete-route-by-route-content-map)
7. [Design System & Theming Specification](#7-design-system--theming-specification)
8. [Animation & 3D Specification](#8-animation--3d-specification)
9. [Planned Repository Structure](#9-planned-repository-structure)
10. [SEO Specification](#10-seo-specification)
11. [PWA Specification](#11-pwa-specification)
12. [Performance, Accessibility & QA Targets](#12-performance-accessibility--qa-targets)
13. [Implementation Tasks — Very Detailed Step-by-Step](#13-implementation-tasks--very-detailed-step-by-step)
14. [Environment Variables Reference](#14-environment-variables-reference)
15. [Local Development Commands](#15-local-development-commands)
16. [Deployment to GitHub Pages — Step by Step](#16-deployment-to-github-pages--step-by-step)
17. [Testing Strategy](#17-testing-strategy)
18. [Maintenance & Content Updates Guide](#18-maintenance--content-updates-guide)
19. [References & Attribution](#19-references--attribution)
20. [License](#20-license)

---

## 1. About This Repo

This repository (workspace) documents and hosts the implementation of the **complete rebuild** of Shyam Kishor Sah's personal portfolio website.

- **What it replaces:** a multi-page, hand-written static HTML/CSS/JS portfolio (`index.html`, `projects.html`, `certificates.html`, `experience.html`, `gallery.html`, `notes.html`, `contact.html`) with vanilla animations (AOS, custom CSS loaders, canvas particles), PWA files, and sitemap/robots.
- **What it becomes:** a **Next.js (App Router, TypeScript)** application statically exported to GitHub Pages, featuring:
  - 🧊 a real **3D hero scene** (Three.js via React Three Fiber),
  - 🎬 **GSAP ScrollTrigger choreography** (pinned scenes, staggered reveals, animated counters, progressive timelines),
  - ✨ **Framer Motion micro-interactions** and route transitions,
  - 🌈 a **light-first multi-gradient color identity** (12 rotating accent hues) with a polished **dark mode toggle**,
  - 😀 **meaningful animated emojis** in every section,
  - 🔍 **best-in-class SEO** (per-route metadata, JSON-LD, sitemap, robots, OG/Twitter),
  - 📱 **fully responsive** desktop → mobile experiences,
  - 📲 **PWA support** (manifest + Serwist service worker + offline fallback).
- **Content philosophy:** every word of portfolio copy lives in **typed data modules**, never hard-coded in components. Data drives pages; components drive presentation. This makes future edits (new project, new certificate) a one-file change.
- **This README is the master plan:** it contains the agreed requirements, the full architecture, and **every implementation task written as a detailed step-by-step checklist**, so the build can proceed milestone by milestone with demos at each stage.

### Agreed Decisions (locked with the owner)

| Decision | Choice |
|---|---|
| Site structure | **Multi-route** (mirrors the legacy site's pages) |
| Theme strategy | **Light-first multi-gradient palette + dark mode toggle** |
| Hosting | **GitHub Pages** (static export, custom domain via CNAME) |
| Contact form | **Web3Forms/Formspree** client-side endpoint + mailto fallback |
| Animation approach | **GSAP + Framer Motion + R3F** with Aceternity/Magic-UI-style premium patterns, fully customized |
| Content management | **Typed data modules** (no CMS) |
| PWA | **Kept** — manifest + service worker + offline support (Serwist) |
| Assets | **Copied from the legacy repo** (resume, OG image, icons, project images, gallery, notes, background music) |
| Design references | Brittany Chiang, Joshua Comeau, Rauno Freiberg, Aceternity UI, Magic UI, GSAP demos |

---

## 2. About the Owner (Portfolio Content Source)

All content below is sourced verbatim/digitally from the legacy portfolio repo and live site; it becomes the typed data layer (Task 3).

### Identity

| Field | Value |
|---|---|
| **Name** | Shyam Kishor Sah |
| **Title** | Full Stack Developer & AI/ML Enthusiast |
| **Roles (hero typewriter)** | Full Stack Developer · AI/ML Engineer · Computer Vision Enthusiast · Researcher |
| **Education** | Final-year BE Computer Engineering — NCIT, Pokhara University (2023 – Present, expected 2025) |
| **Location** | Balkumari, Lalitpur, Nepal (Kathmandu Valley) · UTC +5:45 |
| **Availability** | Open to internships, freelance, full-time roles, collaboration · open to remote · replies within 24h |
| **Email** | shyamkishorsah950@gmail.com |
| **GitHub** | https://github.com/SKS-650 |
| **LinkedIn** | https://www.linkedin.com/in/shyamkishorsah789/ |
| **YouTube** | https://www.youtube.com/@ShyamKishorSah789 |
| **Instagram** | https://www.instagram.com/shyamkishorsah789 |
| **Facebook** | https://www.facebook.com/ShyamKishorSah650 |

### Stats counters (animated on the home page)

| Stat | Value | Emoji |
|---|---|---|
| Projects Built | 7 | 🚀 |
| Certificates | 15 | 📜 |
| Technologies | 22 | 🧪 / 🔑 |
| Research Areas | 4 | 🧪 |

### Projects (7 — complete list for the data layer)

| # | Project | Category | Tech | Description |
|---|---|---|---|---|
| 1 | **AI Healthcare Assistant for Rural Areas** | 🤖 AI/ML | Python, TensorFlow, FastAPI, NLP | Intelligent healthcare assistant providing symptom analysis, disease prediction, and medical guidance for rural communities lacking specialist access |
| 2 | **Face Disease Detection System** | 👁️ Computer Vision | OpenCV, PyTorch, CNN, Medical AI | Deep learning CV system detecting facial skin diseases using CNNs; high accuracy on dermatological classification |
| 3 | **Smart Home Automation using ESP32** | 🤖 IoT/Robotics | ESP32, C++, IoT, Firebase | Complete smart home system: mobile app control, voice commands, sensor automation, Firebase cloud integration |
| 4 | **Student Management System** | 💻 Full Stack | Python, FastAPI, PostgreSQL, Flutter | Attendance tracking, grade management, reports, Flutter mobile app; FastAPI + PostgreSQL backend |
| 5 | **ShopNepal — Online Shopping App** | 🛒 Full Stack/Django | Django 5.2, Bootstrap 5, eSewa, SQLite3 | Production-ready e-commerce: cart, smart coupons, eSewa/PhonePe gateways, wishlist, order tracking, Chart.js admin analytics |
| 6 | **Automobile Suspension System Simulation** | 🚗 Simulation | Python, NumPy, Matplotlib, ODE solvers | Quarter-car suspension dynamics modeled with ODE solvers; displacement/velocity visualization for bump response |
| 7 | **Gate Virtual Calculator** | 🧮 Tools | Python, Tkinter, GUI, logic gates | Simulates digital logic gates (AND, OR, NOT, NAND, NOR, XOR, XNOR) with Boolean expression evaluation |

Additional real-world systems referenced in highlights: Automobile Detection (YOLOv8), Gate Virtual Assistant (Raspberry Pi + AI), Smart Healthcare Dashboard.

### Skill domains (9 cards with proficiency levels)

| Domain | Emoji | Level |
|---|---|---|
| Programming | 💻 | Advanced |
| Frontend Dev | 🎨 | Proficient |
| Backend Dev | ⚙️ | Proficient |
| Artificial Intelligence | 🤖 | Advanced |
| Machine Learning | 📊 | Advanced |
| Deep Learning | 🌊 | Proficient |
| Computer Vision | 📷 | Advanced |
| Robotics | 🤖 | Intermediate |
| Problem Solving | 🦾 | Advanced |

### Technology categories (with emoji per tech)

- **Languages:** 🐍 Python · 🔑 Java · 🟨 JavaScript · ⚙️ C · 🔧 C++ · 🎯 Dart
- **Frontend:** 🌐 HTML5 · 🎨 CSS3 · 🟨 JavaScript · 📱 Flutter
- **Backend:** 🧩 FastAPI · 🟩 Node.js · 🔗 REST API
- **Databases:** 🗄️ PostgreSQL · 🗄️ MySQL · 🪶 SQLite · 🔥 Firebase
- **AI/ML:** 🧠 TensorFlow · 🔥 PyTorch · 📊 Scikit-learn · 📷 OpenCV · 🔢 NumPy · 🐼 Pandas · 🤗 Transformers · 👁️ Computer Vision · 🌊 Deep Learning
- **Tools:** 🌿 Git · 🐙 GitHub · 💻 VS Code · 🐳 Docker · 🐧 Linux · 🎨 Figma

### Research areas (9)

🤖 Artificial Intelligence (Core Interest) · 📊 Machine Learning (Active Study) · 🌊 Deep Learning (Research Focus) · 📷 Computer Vision (Project Active) · ⚡ Medical AI (Passion Area) · 🤖 Robotics (Exploring) · 🎓 Human-Computer Interaction (Interest) · 🧩 Edge AI (Future Focus) · 🖥️ Smart Healthcare (Mission)

### Services (6)

🤖 AI Solutions (model design/training, API integration, consulting) · 📊 Machine Learning (predictive models, data analysis, pipelines) · 📷 Computer Vision (detection, segmentation, medical imaging) · 🌐 Web Development (full stack apps, REST APIs, UI/UX) · 📱 Mobile Development (Flutter, Firebase, cross-platform) · 🧪 Research & Prototyping (POC, technical research, innovation)

### Certificates (15 across 7 groups)

| Group | Emoji | Count | Items |
|---|---|---|---|
| Research Conference | 🔬 | 1 | ICOIICS 2026 — Intelligent Computing & Security (International) |
| Academic Excellence | 🎓 | 3 | 4.0 GPA (4th sem) · 3.95 GPA (2nd sem) · 3.87 GPA (1st sem) — NCIT, Pokhara University |
| Web Development | 🌐 | 2 | Django Web Development · Git & GitHub (Udemy · Simplilearn) |
| Hardware Fellowship | 🔧 | 2 | NCIT · Pulchowk Campus |
| Events & Competitions | 🏆 | 3 | National AI Hackathon 2026 · TEDx NCIT · 3rd Position Elocution |
| Scholarship & Recognition | 📜 | 1 | Samman Patra — Full Municipality Scholarship |
| Skills Certification | ⌨️ | 1 | 52 WPM typing speed (verified) |

Related affiliations: IEEE member · IEEE Computer Society member · INSSC-2026 paper presenter.

### Timeline / Journey

| Period | Entry |
|---|---|
| 2021 | Completed SEE — science education foundation |
| 2023 | Completed Plus 2 Science (Computer Science & Mathematics) |
| 2023 – Present | BE Computer Engineering at NCIT (final year, AI/ML focus) |
| 2022 – Present | Personal projects & open source (GitHub @SKS-650) |
| 2023 – Present | AI research & learning — Medical AI, CV, Edge Computing |
| 2025 – Future | Seeking internship / full-time AI-ML or full-stack roles |

### Achievements / Highlights (6 cards)

🎓 Final-year BE at NCIT (AI/ML + CV focus) · 🚀 7+ real-world projects · 📜 15+ verified certifications (IEEE, ICOIICS 2026, hackathons, scholarships) · 🧠 Medical AI research for rural Nepal · 🌐 17+ technologies mastered · 🏆 Open source & community (GitHub @SKS-650, LeetCode practice).

### GitHub pinned repos (static data strip)

AI-powered healthcare assistant for rural Nepal (Python) · Facial skin disease classification CNN (Python) · IoT smart home automation with ESP32 + Firebase (C++). Primary focus: AI/IoT.

### FAQ (6 Q&As)

1. 🏥 What are you currently studying? — Final-year BE Computer Engineering at NCIT, Pokhara University; focus AI/ML, CV, Full Stack.
2. 💼 Are you open to internships or jobs? — Yes: AI/ML, full stack, CV internships/freelance/full-time; remote or on-site.
3. 🤖 Main AI interest? — Medical AI for rural/resource-limited settings; also CV, Deep Learning, Edge AI.
4. 🌐 International clients/teams? — Yes; asynchronous collaboration across time zones.
5. 🧩 Learning speed? — Fast learner with deep fundamentals; adapts to new tech quickly.
6. 📧 How to contact? — Email shyamkishorsah950@gmail.com; LinkedIn/GitHub; replies within 24 hours.

---

## 3. Project Vision & Goals

**Problem being solved:** the legacy site already has great content, SEO files, and PWA plumbing, but it is hand-written HTML with vanilla animations. The rebuild preserves everything that works and upgrades the experience to an ultra-premium, modern standard.

**Experience goals**

1. 🎬 **Choreographed scroll storytelling** — GSAP ScrollTrigger drives pinned scenes, staggered text reveals, animated stat counters, and timelines that draw in as the user scrolls.
2. 🧊 **Real 3D** — a lightweight particle/neural-network hero scene rendered with React Three Fiber; pointer parallax; paused when off-screen; static aurora fallback for reduced motion or low-power devices.
3. ✨ **Ultra-premium feel** — Aceternity UI / Magic UI-inspired patterns rebuilt in-repo and customized: aurora backgrounds, bento grids, spotlight glow cards, marquees, magnetic buttons, gradient text.
4. 🌈 **Multi-color identity** — light-first gradients; each section/component rotates through the 12-hue palette; polished dark mode mirrors it.
5. 😀 **Alive with emojis** — every section heading, card, tag, and stat pairs meaningful emojis with float/pop animation loops.
6. 📱 **Responsive & smooth everywhere** — desktop ultra-wide down to small phones; touch-friendly; `prefers-reduced-motion` respected.
7. 🔍 **SEO excellence** — per-route metadata, canonical URLs, OG/Twitter cards, JSON-LD Person + WebSite, sitemap, robots.
8. 📲 **Installable + offline** — manifest, precached shell, offline fallback page.

**Non-goals (explicitly out of scope)**

- No server runtime, API routes, or database (GitHub Pages static export only).
- No headless CMS — typed data files are the content source of truth.
- No runtime analytics beyond what static hosting permits.

---

## 4. Full Technology Stack

| Layer | Technology | Why |
|---|---|---|
| Framework | **Next.js (App Router) + TypeScript** | Modern React meta-framework; static export to GitHub Pages |
| Styling | **Tailwind CSS + CSS custom-property tokens** | Utility speed + themeable multi-gradient token system |
| Component style | **shadcn-style primitives** (in-repo) | Owned, customizable premium components |
| 3D | **Three.js + React Three Fiber + drei** | Declarative, React-lifecycle-safe WebGL scenes |
| Scroll animation | **GSAP + ScrollTrigger** | Best-in-class scroll choreography, pinning, stagger |
| Micro-animation | **Framer Motion** | Hover/press states, layout animation, route transitions (`template.tsx`, AnimatePresence) |
| Smooth scroll | **Lenis** (+ GSAP ticker) | Buttery scroll feel integrated with GSAP |
| Theming | **next-themes** (class strategy) | Light-first with persisted dark toggle, no flash |
| Fonts | **Space Grotesk + Inter** via `next/font` | Continuity with legacy site; zero layout shift |
| Forms | **Web3Forms/Formspree** client fetch | Static-hosting-compatible contact form |
| PWA | **Serwist** (`@serwist/next`) + manifest | Maintained SW generation that supports static export |
| Testing | **Vitest + Testing Library** (+ Lighthouse CI) | Data integrity, component render, form state machine, perf budgets |
| CI/CD | **GitHub Actions → GitHub Pages** | Automated build + deploy with CNAME preserved |
| Hosting | **GitHub Pages** + custom DNS | Keeps shyamkishorsah.com.np live |

---

## 5. Site Architecture (Multi-Route)

```mermaid
flowchart TD
  subgraph Data["Data Layer — src/data (typed modules)"]
    D1[profile.ts · socials.ts]
    D2[skills.ts · stats.ts]
    D3[projects.ts]
    D4[certificates.ts]
    D5[timeline.ts · research.ts · services.ts · achievements.ts]
    D6[faq.ts]
    D7[gallery.ts · notes.ts]
  end
  subgraph Core["App Core — src/app"]
    L1[layout.tsx — fonts · theme provider · SEO metadata · JSON-LD]
    L2[Navbar — emoji links · mobile drawer · theme/music toggles]
    L3[Footer · scroll progress · custom cursor · back-to-top]
    L4[template.tsx — Framer Motion route transitions]
    PWA[manifest · Serwist SW · offline route]
    SEO[sitemap.ts · robots.ts · per-route metadata]
  end
  subgraph UX["Experience Layer — src/components · src/lib"]
    U1[ui kit — GlowCard · Bento · Marquee · GradientText · AnimatedEmoji · Button · Accordion · Lightbox · AuroraBackground · StatCard · Timeline]
    A1[GSAP — ScrollTrigger scenes · reveals · counters]
    A2[Framer Motion — micro-interactions · transitions]
    T1[R3F hero scene + reduced-motion fallback]
    B1[Lenis smooth scroll · background music player]
    C1[Web3Forms contact flow + mailto fallback]
  end
  subgraph Routes["Pages"]
    R1["/ Home"]
    R2["/projects"]
    R3["/certificates"]
    R4["/experience"]
    R5["/gallery"]
    R6["/notes"]
    R7["/contact"]
  end
  Data --> Routes
  UX --> Routes
  Core --> Routes
  Routes --> BUILD["Static export (out/) → GitHub Actions → GitHub Pages → shyamkishorsah.com.np"]
```

**Layering rules (enforced throughout the build)**

- Pages compose; they never hard-code content strings — everything comes from `src/data/*`.
- GSAP owns scroll-linked properties; Framer Motion owns hover/press/transition properties; a given element/property is never animated by both.
- All GSAP animations are created inside `gsap.context()` (custom `useGsapContext` hook) and reverted on unmount — no leaked tweens between routes.
- All interactive elements ship keyboard support and visible focus styles; all animation ships a reduced-motion path.

---

## 6. Complete Route-by-Route Content Map

| Route | Emoji | Sections (in order) | Data modules consumed |
|---|---|---|---|
| `/` | 🏠 | Hero (3D scene, typewriter roles, availability badge, animated stats) → About (bio, quick facts, journey timeline — the single pinned section) → Skills preview (emoji tech grid + proficiency cards) → Featured projects (spotlight cards → link to `/projects`) → Research areas (bento grid) → Services (glow cards) → Achievements highlights → GitHub pinned repos strip → FAQ accordion → CTA banner | profile, stats, skills, projects, research, services, achievements, faq, socials |
| `/projects` | 🚀 | Page hero → category filter chips (AI/ML · Computer Vision · IoT/Robotics · Full Stack · Simulation · Tools) → animated project grid (GlowCards with emoji tags + tech chips) → per-project detail modal (AnimatePresence: description, highlights, imagery, links) | projects, socials |
| `/certificates` | 📜 | Page hero → seven category groups (🔬 🎓 🌐 🔧 🏆 📜 ⌨️), each a reveal-animated card cluster with group counts → lightbox for certificate imagery | certificates |
| `/experience` | 💼 | Page hero → education timeline (progressive path draw-in) → experience timeline → research highlights → closing availability card with tags (Internships · Freelance · Full-time · Collaboration) | timeline, research, achievements |
| `/gallery` | 🖼️ | Page hero → filterable masonry grid (hackathons · conferences · campus life) → keyboard-navigable animated lightbox | gallery |
| `/notes` | 📓 | Page hero ("open to share knowledge") → notes card grid with subject tags → view/download actions on ported note assets | notes |
| `/contact` | 📧 | Page hero with availability badges → contact-detail cards (Email · LinkedIn · GitHub · YouTube · Instagram · Facebook · Location) each in its brand hue → resume download (gradient/magnetic button) → map placeholder card → animated Web3Forms form (validation, loading/success/error states, mailto fallback) → FAQ reuse → footer CTA | profile/socials, faq |

Every route also renders: navbar, footer, scroll progress, page transition wrapper, per-route SEO metadata.

---

## 7. Design System & Theming Specification

### Token architecture

- CSS custom properties define **two token sets**: `:root[data-theme="light"]` (default) and `[data-theme="dark"]`.
- `next-themes` applies the class; an inline no-flash script restores the persisted choice before hydration.
- Tokens include: surfaces (`--bg`, `--surface`, `--surface-glass`), text (`--text-primary/muted/faint`), borders, radii, shadows, spacing scale, typography scale, motion durations/easings, and **12 accent tokens** `--accent-green`, `--accent-cyan`, `--accent-blue`, `--accent-purple`, `--accent-pink`, `--accent-orange`, `--accent-red`, `--accent-mint`, `--accent-lime`, `--accent-maroon`, `--accent-navy`, `--accent-brown`.

### Palette rotation rule

Sections and sequential cards cycle accents in this order so no two adjacent sections share a hue:

> green → cyan → blue → purple → pink → orange → mint → lime → maroon → navy → brown → red → (repeat)

Each accent exposes three gradient stops (`-strong`, `-base`, `-soft`) and a translucent glow tint (`rgb(<accent> / 0.15)`) for spotlight cards and tag backgrounds. Headings use `GradientText` with the current section accent; body text stays high-contrast neutral.

### Light vs dark

- **Light (primary):** near-white gradient surfaces, colored aurora meshes at low opacity, saturated accents, soft multi-layer shadows, glass cards with white translucency.
- **Dark (toggle):** deep navy-charcoal surfaces, same accent hues brightened, stronger glows, noise overlay retained.

### Component inventory (`src/components/ui`)

| Component | Purpose | Signature behaviors |
|---|---|---|
| `GradientText` | Gradient-accented headings | Accent-prop gradient spans |
| `GlowCard` | Premium cards everywhere | Cursor-following spotlight glow + hover lift |
| `BentoGrid` / `BentoCard` | Research/achievement layouts | Mixed-size animated tiles |
| `Marquee` | Tech strips, GitHub repos | Infinite CSS scroll, pause on hover |
| `Tag` | Tech chips, availability badges | Accent-tinted translucent backgrounds |
| `SectionHeading` | Eyebrow + emoji + title + divider | GSAP staggered reveal |
| `AnimatedEmoji` | All decorative emojis | Float/pop keyframe loops, hover bounce |
| `Button` | CTA variants | Gradient, magnetic (pointer-attract), ghost |
| `StatCard` | Home counters | GSAP count-up on scroll into view |
| `Timeline` / `TimelineItem` | Journey/education/experience | Progressive draw-in via ScrollTrigger |
| `Accordion` | FAQ | Height-animated open/close, single-expand |
| `Lightbox` | Certificates/gallery imagery | Focus-trapped, Esc/arrow navigation |
| `AuroraBackground` | Section/page backdrops | Layered animated gradient mesh |

A `/dev-kit` showcase route renders every component in both themes (gated out of production build/sitemap).

---

## 8. Animation & 3D Specification

### GSAP (scroll choreography)

- `ScrollTrigger` registered once in a client-only module.
- Custom `useGsapContext` hook wraps animation creation; `context.revert()` on unmount.
- `useReveal` hook applies fade-up/blur-in reveals with stagger to any `[data-reveal]` subtree.
- Stats counters tween from 0 → value when entering viewport.
- Journey timeline is the **single pinned section**; everything else staggers normally (performance rule).
- Timeline path lines animate `stroke-dashoffset` progressively with scroll.

### Framer Motion (micro-interactions & transitions)

- Route transitions in `template.tsx`: fade + slide with a gradient sweep overlay.
- Cards/buttons: hover lift, press scale, magnetic pointer-follow on CTAs.
- Project grid filtering uses layout animations; modals/lightboxes use `AnimatePresence`.
- Mobile drawer animates with spring physics.

### Three.js / React Three Fiber (hero)

- Scene concept: **particle field + neural-network nodes/edges** evoking AI — accent-colored points, slow drift, pointer parallax, gentle depth rotation.
- Performance rules: lazy-mount below fold concerns n/a (hero) but scene pauses when tab/section hidden (`frameloop` control), DPR capped (max ~1.5), minimal draw calls, no post-processing.
- Fallbacks: `prefers-reduced-motion`, WebGL-unsupported, and low-power heuristics render the static `AuroraBackground` instead.
- Loader: first-visit animated loader (percentage counter + avatar orbit) hidden after mount.

### Motion accessibility

- `useReducedMotion` gates: reveals become instant, marquees stop, 3D replaced by static gradient, loader minimal.

---

## 9. Planned Repository Structure

```
portfolio-next/
├─ public/
│  ├─ assets/               # ported from legacy repo
│  │  ├─ images/            # site imagery, OG image
│  │  ├─ icons/             # favicons, maskable icons
│  │  ├─ project/           # project imagery
│  │  ├─ resume/            # resume.png (+ pdf if provided)
│  │  ├─ BackgroundMusic/   # audio for music toggle
│  │  ├─ gallery/           # photos (hackathons/conferences/campus)
│  │  └─ notes/             # handwritten notes files
│  ├─ CNAME                 # shyamkishorsah.com.np
│  ├─ .nojekyll
│  ├─ robots.txt            # (emitted; see sitemap note)
│  └─ manifest.webmanifest
├─ src/
│  ├─ app/
│  │  ├─ layout.tsx         # fonts · ThemeProvider · JSON-LD · global metadata
│  │  ├─ template.tsx       # route transitions
│  │  ├─ page.tsx           # / (home)
│  │  ├─ projects/page.tsx
│  │  ├─ certificates/page.tsx
│  │  ├─ experience/page.tsx
│  │  ├─ gallery/page.tsx
│  │  ├─ notes/page.tsx
│  │  ├─ contact/page.tsx
│  │  ├─ offline/page.tsx   # Serwist offline fallback
│  │  ├─ sitemap.ts         # static-export-compatible sitemap.xml
│  │  ├─ robots.ts          # static robots.txt
│  │  └─ dev-kit/page.tsx   # env-gated showcase
│  ├─ components/
│  │  ├─ ui/                # design-system kit (section 7)
│  │  ├─ layout/            # Navbar, Footer, ScrollProgress, Cursor, Loader, MobileMenu
│  │  ├─ three/             # HeroScene, Particles, NeuralGraph, fallbacks
│  │  ├─ sections/          # home + route section compositions
│  │  └─ contact/           # ContactForm, ContactCards, MapPlaceholder
│  ├─ data/                 # profile, socials, skills, stats, projects,
│  │                        # certificates, timeline, research, services,
│  │                        # achievements, faq, gallery, notes
│  ├─ lib/
│  │  ├─ gsap.ts            # registration + useGsapContext/useReveal/useCounter
│  │  ├─ motion.ts          # shared Framer variants
│  │  ├─ lenis.ts           # smooth-scroll setup
│  │  ├─ seo.ts             # metadata/JSON-LD builders
│  │  └─ form.ts            # Web3Forms submit + validation
│  ├─ hooks/                # useThemePersistence, useMusic, useReducedMotion…
│  └─ types/                # centralized content types
├─ tests/                   # Vitest suites (data integrity, ui, form)
├─ .github/workflows/deploy.yml
├─ .env.example
├─ next.config.ts
├─ tailwind.config.ts
├─ tsconfig.json
└─ package.json
```

---

## 10. SEO Specification

- **Per-route `metadata` exports** (title/description/keywords/canonical/OG/Twitter) — titles follow the legacy pattern, e.g. `Contact | Shyam Kishor Sah — Full Stack Developer & AI/ML Enthusiast`.
- **Canonical base:** `https://shyamkishorsah.com.np` with `trailingSlash: true` (matches static directory URLs).
- **Open Graph / Twitter:** route-specific titles/descriptions; shared OG image (`/assets/images/profile/og-image.svg` ported asset) with `summary_large_image` card.
- **Structured data:** JSON-LD `Person` (name, role, alumniOf NCIT, address Lalitpur Nepal, sameAs → all five social profiles, email) + `WebSite` (name, url, inLanguage).
- **sitemap.xml:** every route root URL; generated via `app/sitemap.ts` (compatible with `output: 'export'`).
- **robots.txt:** allow all + sitemap pointer, ported semantics.
- **Semantics:** one `<h1>` per route, logical heading order, descriptive alt text, nav landmarks, `lang="en"`, viewport meta, `theme-color` continuity (per light/dark).
- **Extras:** preconnect/preload patterns carried into `next/font` handling; `manifest` linked; favicon + apple-touch-icon continuity; `llms.txt` can be re-emitted into `public/` for LLM discoverability parity with the legacy site.

## 11. PWA Specification

- **Manifest:** name "Shyam Portfolio", `theme_color` per palette (`#2563EB` continuity), icons (192/512 + maskable), standalone display, start_url `/`.
- **Service worker (Serwist):** precache of exported app shell + critical assets (resume, notes, key images), runtime cache for audio/gallery, navigation fallback to `/offline/`.
- **Offline page:** themed, emoji-friendly fallback with "reconnect" hint.
- **Installability:** meta tags (`mobile-web-app-capable`, apple-touch-icon, apple-mobile-web-app-title "Shyam Portfolio") ported from the legacy head block.

## 12. Performance, Accessibility & QA Targets

| Metric | Target |
|---|---|
| Lighthouse Performance (mobile) | ≥ 90 |
| Lighthouse SEO | ≥ 95 |
| Lighthouse Accessibility | ≥ 90 |
| Lighthouse Best Practices | ≥ 90 |
| Hero 3D frame budget | Steady 60fps on mid-tier mobile; DPR ≤ 1.5; paused off-screen |
| Motion policy | Full content parity with animations disabled |
| Keyboard parity | Every interactive element operable; lightbox/modal focus-trapped with Esc |
| Data integrity | stats values = data lengths (7 projects, 15 certificates); zero broken asset references |

---

## 13. Implementation Tasks — Very Detailed Step-by-Step

> Every task ends demoable on top of the previous one. Each lists **Steps**, **Files**, **Tests/Verification**, and **Demo**. Do not start a task before the previous one is verified.

### Task 1 — Project scaffold, theming foundation, deployable static shell

**Objective:** a running Next.js static-export app deployable to GitHub Pages with the light-first gradient token system and dark mode wired end-to-end.

**Steps**
1. Scaffold `d:\shyam\portfolio-next` with Next.js App Router + TypeScript + Tailwind CSS + ESLint.
2. Configure `next.config.ts`: `output: 'export'`, `trailingSlash: true`, `images: { unoptimized: true }`, `basePath: process.env.NEXT_PUBLIC_BASE_PATH ?? ''`.
3. Install `next-themes`; add `ThemeProvider` (class strategy) and the pre-hydration inline script that reads the persisted theme (no flash).
4. Author the token system in global CSS: light set as default with the 12 accent hue tokens (green, cyan, blue, purple, pink, orange, red, mint, lime, maroon, navy, brown — each with strong/base/soft stops + glow tint), dark set mirroring with deep surfaces and brightened accents; map tokens into the Tailwind config.
5. Add fonts with `next/font`: Space Grotesk (headings), Inter (body), self-hosted with `display: swap`.
6. Copy legacy assets from `D:\ShyamPortfolio\portfolio\assets` into `public/assets/` (images, icons, resume, OG image, project imagery, BackgroundMusic, gallery photos, notes files); port `CNAME` (shyamkishorsah.com.np) and add `public/.nojekyll`.
7. Add `.env.example` with `NEXT_PUBLIC_BASE_PATH` and `NEXT_PUBLIC_FORM_ACCESS_KEY` placeholders.
8. Create `.github/workflows/deploy.yml`: install → build → verify `out/` contains `CNAME`/`.nojekyll` → deploy to GitHub Pages.

**Files:** `next.config.ts`, `tailwind.config.ts`, `src/app/layout.tsx`, `src/app/globals.css`, `.env.example`, `.github/workflows/deploy.yml`, `public/**` (ported assets).

**Tests/Verification:** `npm run build` emits valid `out/`; `npx serve out` loads shell with fonts/theme/favicon; theme toggle persists across reloads in both modes; CI workflow passes on a branch.

**Demo:** local static shell with working theme toggle and visible gradient tokens.

---

### Task 2 — App shell: navbar, footer, transitions, loader, cursor, music

**Objective:** persistent chrome and site-wide behaviors on every page.

**Steps**
1. Build `Navbar`: logo mark + "Shyam" text; emoji-labeled links (🏠 Home, 👤 About → `/#about`, 🧠 Skills → `/#skills`, 🚀 Projects, 📜 Certificates, 💼 Experience, 🖼️ Gallery, 📛 Notes, 📧 Contact); active-route highlight; glass blur once scrolled.
2. Implement mobile drawer with Framer Motion spring animation; focus trap; close on route change and Esc.
3. Add `ScrollProgress` bar (accent gradient) computed from scroll ratio.
4. Add Resume download button (ported `resume.png`, `download` attribute) in navbar actions and mobile menu.
5. Add theme toggle (sun/moon icon swap, aria-pressed) and background-music toggle (ported audio asset), both persisted via `localStorage` hooks (`useThemePersistence` covered by next-themes; custom `useMusic` hook with `<audio>` ref).
6. Implement first-visit animated `Loader` (percentage counter, avatar orbit, status line) stored in session state; instant-minimal variant under reduced motion.
7. Implement desktop-only custom cursor + follower (pointer: fine media query; hidden on touch).
8. Create `src/app/template.tsx` route transition (fade/slide + gradient sweep) via Framer Motion.
9. Integrate Lenis smooth scroll bound to the GSAP ticker; disable under reduced motion.
10. Build `Footer`: emoji section header, social strip from `socials.ts` (added minimally in Task 3; temporarily inline then swapped), back-to-top button, copyright.

**Files:** `src/components/layout/*`, `src/app/template.tsx`, `src/lib/lenis.ts`, `src/hooks/useMusic.ts`.

**Tests/Verification:** unit tests for music/theme persistence hooks; loader shows once per session; keyboard navigation across navbar/drawer with visible focus; mobile breakpoint resize behavior correct.

**Demo:** click through placeholder routes showing transitions, loader, music toggle, scroll progress, drawer.

---

### Task 3 — Typed content data layer

**Objective:** single source of truth for all content, replacing every legacy HTML string.

**Steps**
1. Define centralized types in `src/types/content.ts`: `Profile`, `Social`, `SkillCategory`, `SkillDomain`, `Project`, `Certificate`, `CertificateGroup`, `TimelineEntry`, `ResearchArea`, `Service`, `Achievement`, `FaqItem`, `Stat`, `GalleryItem`, `NoteItem`, `TechTag`.
2. Author data modules in `src/data/`: `profile.ts`, `socials.ts`, `skills.ts`, `stats.ts`, `projects.ts`, `certificates.ts`, `timeline.ts`, `research.ts`, `services.ts`, `achievements.ts`, `faq.ts`, `gallery.ts`, `notes.ts` — populated **exactly** with the inventory catalogued in section 2 of this README (7 projects, 15 certificates in 7 groups, 9 domains, 9 research areas, 6 services, 6 achievements, 6 FAQs, stats 7/15/22/4, journey/timeline entries, all socials).
3. Keep emojis as data fields (e.g., `emoji: "🤖"`) so components render them via `AnimatedEmoji`; add an ESLint custom note/rule discouraging content-bearing literals inside components.
4. Wire gallery/notes entries to the asset paths copied in Task 1 (typed asset-path helper with existence checks).
5. Create a temporary dev-only `/debug-data` page rendering every module for eyeball verification.
6. Write Vitest integrity suite: stats equal array lengths; every referenced asset path exists under `public/`; every required field non-empty; every certificate assigned to exactly one group; every project has ≥1 category and ≥1 tech tag.

**Files:** `src/types/content.ts`, `src/data/*.ts`, `tests/data.test.ts`, `src/app/debug-data/page.tsx` (env-gated).

**Tests/Verification:** full Vitest suite green; debug page renders all modules.

**Demo:** debug page walkthrough mapped against the legacy site.

---

### Task 4 — Premium design-system component kit

**Objective:** reusable animated primitives implementing the premium look, palette-driven and reduced-motion safe.

**Steps**
1. Build each component from section 7's inventory in `src/components/ui/`: `GradientText`, `GlowCard`, `BentoGrid`/`BentoCard`, `Marquee`, `Tag`, `SectionHeading`, `AnimatedEmoji`, `Button` (gradient/magnetic/ghost), `StatCard`, `Timeline`/`TimelineItem`, `Accordion`, `Lightbox`, `Badge`, `AuroraBackground`.
2. Implement `src/lib/gsap.ts`: single client-safe ScrollTrigger registration, `useGsapContext`, `useReveal` (targets `[data-reveal]` with stagger), `useCounter`.
3. Implement `src/hooks/useReducedMotion.ts` gate consumed by marquee/3D/marquee-heavy components to swap instant states.
4. Wire accent cycling: components accept an `accent` prop resolving to the token set; section compositions follow the palette rotation order from section 7.
5. Implement magnetic Button (pointer-attract transform) and GlowCard spotlight (radial gradient tracking cursor within card bounds).
6. Create `/dev-kit` route rendering every component with accent samples in both themes; exclude route from sitemap/robots and gate production inclusion behind env flag.
7. Write Vitest + Testing Library suites per component: mounts, exposes roles/labels, applies accent classes, reduced-motion class swaps.
8. Manual visual smoke pass on `/dev-kit` at mobile/desktop widths, both themes.

**Files:** `src/components/ui/*`, `src/lib/gsap.ts`, `src/lib/motion.ts`, `src/app/dev-kit/page.tsx`, `tests/ui/*.test.tsx`.

**Tests/Verification:** component suites green; no console errors; keyboard-operable accordion/lightbox.

**Demo:** `/dev-kit` page tour — every component animating, palette rotation visible.

---

### Task 5 — Home page: hero 3D scene and choreographed sections

**Objective:** the flagship immersive landing page.

**Steps**
1. **Hero:** lazy-mount the R3F canvas inside `src/components/three/HeroScene` (particle field + neural nodes/edges in accent hues); pointer parallax; DPR cap; pause when hidden; dispose geometries/materials on unmount.
2. Add hero fallbacks: `AuroraBackground` replaces the canvas under reduced motion / WebGL-unsupported / low-power heuristics.
3. Add GSAP staggered headline reveal + typewriter role rotation cycling roles from `profile.ts`; availability badge ("available for opportunities") with pulsing status dot.
4. Add animated `StatCard` counters (7/15/22/4) using `useCounter` on first viewport entry.
5. **About:** bio paragraphs, quick-facts chip cluster (NCIT, degree, focus areas, languages, mission), and the **journey timeline — the single pinned ScrollTrigger section** with progressive draw-in.
6. **Skills preview:** marquee/emoji tech grid by category + nine proficiency `GlowCard`s from `skills.ts`.
7. **Featured projects:** spotlight `GlowCard`s (top 4 by data order) linking to `/projects`.
8. **Research areas:** `BentoGrid` of 9 cards cycling accents.
9. **Services:** glow cards (6) with deliverable tag lists.
10. **Achievements:** bento highlight cards (6).
11. **GitHub strip:** `Marquee` of pinned repos (static data) + "View GitHub Profile" CTA.
12. **FAQ:** `Accordion` from `faq.ts`; then CTA banner (gradient button → `/contact`).
13. Metadata for `/` (title/description/keywords/canonical/OG/Twitter).

**Files:** `src/app/page.tsx`, `src/components/sections/home/*`, `src/components/three/*`.

**Tests/Verification:** render assertions that every section renders from data (no hard-coded copy); reduced-motion mode shows full content; hero fallback visible when canvas unsupported; GSAP contexts revert on route exit.

**Demo:** full home-page scroll tour — 3D hero, counters, pinned timeline, palette rotation per section, emoji animations.

---

### Task 6 — Projects route with animated filtering

**Steps**
1. Page hero (🚀 eyebrow, gradient title, subtitle, metadata export).
2. Derive category chips from `projects.ts` (AI/ML · Computer Vision · IoT/Robotics · Full Stack · Simulation · Tools) + "All".
3. Implement filter state with Framer Motion **layout animations** when the grid reflows.
4. Project `GlowCard`s: category badge, emoji tech tags, description clamp, links.
5. Detail modal per project with `AnimatePresence`: full description, highlights list, project imagery from `public/assets/project`, external links, Esc/backdrop close, focus trap, body-scroll lock.
6. Alternate accent hues across cards.
7. Metadata export for the route; optional `llms.txt` refresh mention of the route.

**Files:** `src/app/projects/page.tsx`, `src/components/sections/projects/*`, `tests/projects.test.tsx`.

**Tests/Verification:** filtering logic covers every category present in data; all projects render unfiltered; modal open/close/Esc works; grid animates without layout jumps at mobile width.

**Demo:** filter "Computer Vision" → open Face Disease Detection modal → resize mobile → re-verify.

---

### Task 7 — Certificates and Experience routes

**Steps**
1. Certificates hero (📜) + seven group sections in fixed order (🔬 🎓 🌐 🔧 🏆 📜 ⌨️), each with count badge and staggered `GlowCard` cluster; accent per group.
2. Lightbox for certificate imagery (shared `Lightbox` component) with arrow-key navigation.
3. Experience hero (💼) + education timeline and experience timeline as paired `Timeline` columns drawn progressively via `stroke-dashoffset` tweening with scroll.
4. Research highlights strip (achievements/research data) + closing "Seeking Opportunities 🚀" card with availability tags.
5. Metadata exports for both routes.
6. GSAP cleanup verification on route leave.

**Files:** `src/app/certificates/page.tsx`, `src/app/experience/page.tsx`, matching section components, `tests/{certificates,experience}.test.tsx`.

**Tests/Verification:** 15 certificate cards distributed across the correct 7 groups; timeline tweens revert on unmount; both routes carry metadata.

**Demo:** scroll each page showing group reveals and timeline draw-ins, in both themes.

---

### Task 8 — Gallery and Notes routes

**Steps**
1. Gallery hero (🖼️) + category filter (hackathons · conferences · campus life).
2. Responsive masonry via CSS columns with Framer Motion stagger on items; lightbox with keyboard navigation and focus trap.
3. Notes hero (📓, "share knowledge" copy) + card grid with subject tags; view/download actions wired to ported note assets (typed path helper).
4. Metadata exports for both routes; asset-reference tests.

**Files:** `src/app/gallery/page.tsx`, `src/app/notes/page.tsx`, section components, `tests/{gallery,notes}.test.ts`.

**Tests/Verification:** every gallery/notes entry resolves to an existing `public/` asset; lightbox focus trap passes; filters operate.

**Demo:** browse gallery, cycle lightbox with arrow keys; filter notes by subject and trigger a download.

---

### Task 9 — Contact route with Web3Forms integration

**Steps**
1. Contact hero with availability badges (Available · Open to Remote · Lalitpur, Nepal · replies < 24h).
2. Contact-detail `GlowCard`s for Email, LinkedIn, GitHub, YouTube, Instagram, Facebook, Location — each in its brand accent (YouTube red, Instagram pink, LinkedIn blue, GitHub neutral, Facebook blue, location green) with hover arrow animation.
3. Resume download gradient/magnetic button; map-placeholder card (Balkumari, Lalitpur · NCIT 5 min · UTC+5:45 tags).
4. Availability tags card (Internships · Freelance · Full-time · Collaboration).
5. Implement `src/lib/form.ts`: field validation (name/email/subject/message), submission to Web3Forms endpoint using `NEXT_PUBLIC_FORM_ACCESS_KEY`, typed response handling.
6. Build the form UI: inline validation messages, animated loading state, success confirmation state (animated 🎉/✅), error state revealing a **mailto fallback link** prefilled with form values when the key is missing or the request fails.
7. Reuse FAQ accordion; footer CTA.
8. Metadata export for the route (mirrors legacy contact page meta).

**Files:** `src/app/contact/page.tsx`, `src/components/contact/*`, `src/lib/form.ts`, `tests/contact-form.test.tsx`.

**Tests/Verification:** state-machine unit tests with mocked fetch for success/failure/missing-key paths; validation unit tests; success/fallback states render correctly.

**Demo:** submit against a mock endpoint (loading → success), then force failure to show the mailto fallback.

---

### Task 10 — SEO, PWA, and final integration polish

**Steps**
1. Finalize per-route `metadata` (titles/descriptions/keywords/canonical/OG/Twitter) via `src/lib/seo.ts` builders consuming `profile.ts`.
2. Add JSON-LD `Person` + `WebSite` to the root layout (sameAs socials, alumniOf, email, address).
3. Implement `app/sitemap.ts` and `app/robots.ts` (static-export compatible), covering all seven routes with `trailingSlash` URLs.
4. Integrate Serwist: `@serwist/next` config, SW with precache + runtime caches (audio, gallery images), offline fallback route `/offline/` themed with an emoji-friendly reconnect message.
5. Finalize/refresh `manifest.webmanifest` (icons incl. maskable, theme color per tokens, app name "Shyam Portfolio", standalone display) and port install meta tags.
6. Gate `/dev-kit` + `/debug-data` behind env so production export excludes them; confirm they're absent from sitemap and `out/`.
7. Integration sweep: every route reachable from navbar/footer/sitemap; back-to-top; broken-link crawl of `out/` HTML.
8. Lighthouse pass on built export; fix regressions against section 12 targets (image weight, font swap, 3D budget, hydration size).
9. Reduced-motion + keyboard parity sweep across all routes; mobile device QA matrix.
10. Deploy via the workflow; verify live URLs on shyamkishorsah.com.np, OG preview debuggers, Rich Results test for JSON-LD, and offline reload behavior.

**Files:** `src/lib/seo.ts`, `src/app/sitemap.ts`, `src/app/robots.ts`, `src/app/offline/page.tsx`, `public/manifest.webmanifest`, serwist config, workflow tweaks.

**Tests/Verification:** `out/` contains sitemap.xml/robots.txt/manifest/SW with correct per-route titles; Lighthouse thresholds met; offline reload serves fallback; JSON-LD validates.

**Demo:** full seven-route walkthrough (desktop + mobile), Lighthouse report shared, production site live.

---

## 14. Environment Variables Reference

| Variable | Required | Purpose |
|---|---|---|
| `NEXT_PUBLIC_BASE_PATH` | No (empty in prod) | Sub-path for preview deployments; empty because the custom domain serves from root |
| `NEXT_PUBLIC_FORM_ACCESS_KEY` | Yes (placeholder until provided) | Web3Forms/Formspree access key for the contact form; missing key triggers mailto fallback |
| `NEXT_PUBLIC_SHOW_DEV_KIT` | No | Enables `/dev-kit` + `/debug-data` routes in non-production builds |

## 15. Local Development Commands

```powershell
# from d:\shyam\portfolio-next (after Task 1 scaffolding)
npm install          # install dependencies
npm run dev          # development server
npm run build        # production static export -> ./out
npm run test         # Vitest suites
npx serve out        # serve the exported site locally to verify Pages parity
```

> Long-running commands like `npm run dev` should be run manually in your terminal rather than left blocking automation.

## 16. Deployment to GitHub Pages — Step by Step

1. Push `portfolio-next` to a GitHub repository (owner: `SKS-650`).
2. Repository **Settings → Pages → Source: GitHub Actions**.
3. Confirm DNS: the domain's DNS keeps the existing records that point `shyamkishorsah.com.np` at GitHub Pages (CNAME/A/AAAA as currently configured), and Pages custom-domain settings retain the domain (HTTPS enforced).
4. On push to the default branch, `.github/workflows/deploy.yml` runs: install → build → verify `out/` (CNAME + `.nojekyll` present) → deploy.
5. Verify the deployment: homepage, all seven routes, resume download, OG previews, sitemap.xml, robots.txt, manifest, and offline reload.
6. If previewing under `username.github.io/repo`, set `NEXT_PUBLIC_BASE_PATH=/repo` for that build only.

## 17. Testing Strategy

- **Data integrity (Vitest):** counts match stats; asset paths exist; required fields present; group/category membership sound.
- **Component render (Vitest + Testing Library):** mounts, roles/labels, accent application, reduced-motion class swaps, accordion/lightbox keyboard behavior.
- **Form state machine (Vitest):** mocked fetch success/failure/missing-key; validation rules.
- **Build/output checks:** sitemap/robots/manifest/SW presence; per-route titles; dev routes excluded from production.
- **Lighthouse CI:** budgets from section 12.
- **Manual QA matrix:** desktop ultra-wide/laptop/tablet/mobile widths; light + dark themes; reduced-motion OS setting; keyboard-only navigation.

## 18. Maintenance & Content Updates Guide

| Change | Where | Effort |
|---|---|---|
| Add a project | Append to `src/data/projects.ts` (+ optional image under `public/assets/project/`) | One entry — appears on home (if featured) + projects route automatically |
| Add a certificate | Append to `src/data/certificates.ts` under its group | One entry — stats update via integrity tests |
| Update bio/roles | `src/data/profile.ts` | Typewriter/hero update automatically |
| Add a skill/tech | `src/data/skills.ts` | Grids/marquees update automatically |
| Update resume | Replace `public/assets/resume/resume.png` | Navbar/footer buttons update |
| Add gallery photos | Drop files into `public/assets/gallery/` + add entries in `src/data/gallery.ts` | Masonry/lightbox pick them up |
| Add notes | Drop files into `public/assets/notes/` + entries in `src/data/notes.ts` | Notes grid updates |
| Rotate contact key | `.env` → `NEXT_PUBLIC_FORM_ACCESS_KEY` | Rebuild/redeploy |

## 19. References & Attribution

- **Pattern references only** (all implementation is original): [Aceternity UI](https://ui.aceternity.com/), [Magic UI](https://magicui.design/), GSAP ScrollTrigger demos and showcase gallery, Brittany Chiang's portfolio, Joshua Comeau's site and animation articles, Rauno Freiberg's interaction gallery.
- **Content source of truth:** the legacy repo at `D:\ShyamPortfolio\portfolio` and the live site [shyamkishorsah.com.np](https://shyamkishorsah.com.np/) (including its `llms.txt` inventory).
- **Tooling docs:** Next.js static export, next-themes, React Three Fiber/drei, Lenis, Serwist, Web3Forms.

## 20. License

- Portfolio content © **Shyam Kishor Sah**. All rights reserved for personal content (bio, projects, certificates, imagery).
- Code implementation in this repo may be licensed per the owner's choice (suggest MIT for the code layer) — confirm before publishing publicly.

---

*From Nepal, for the world.* 🇳🇵🚀 — Built with Next.js · Three.js · GSAP · Framer Motion · Tailwind CSS.
