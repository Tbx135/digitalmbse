# Digital MBSE Solutions LLC — Brand, Style & Content Guide

Source of truth for the digitalmbse.com website and any Digital MBSE marketing copy.

## 1. Positioning

**Tagline / intro (canonical):**
> Digital MBSE Solutions is a specialized engineering consulting firm delivering advanced solutions across Model-Based Systems Engineering (MBSE), Artificial Intelligence, Robotics, and Physical AI.

- Primary audience (approved by Dan, Nov 30 2026): regulated medical device makers and hospitals & health systems, while keeping robotics, nuclear & energy, and the team's systems/software background visible.
- Hero eyebrow: `Medical devices · Robotics · Nuclear & energy · AI`
- Hero headline: "Systems engineering, V&V, and test automation for regulated medical devices, accelerated by AI"
- "Who we help" (home): medical device manufacturers; hospitals & health systems; robotics & safety-critical programs; nuclear & energy.
- Experience wording: team-level only ("our team brings experience in surgical robotics, medical device software, nuclear safety-critical systems, and systems and software engineering"). Do not add new year counts or metrics.
- **Approved "Standards we work to" list (only these):** IEC 62304 with AAMI TIR45 next to it, ISO 14971, IEC 62366-1, ISO 13485, 21 CFR 820, IEC 60601-1, ASME NQA-1. Plain-text badges, never certification logos. Do not add others (e.g. IEC 81001-5-1, FDA cybersecurity) without Dan's OK.
- AI positioning: "AI-accelerated engineering, human-verified results." Speak generically about AI in implementation (requirements, architecture, code, tests, documentation/traceability, V&V support). Guardrails stay generic: human review, traceability, tools validated for intended use, fits the client's quality system.
- Engagement models: assessments, defined projects, embedded engineering; commercial models fixed price, T&M with a cap, T&M, or a mix. No specific durations or prices. Contact is by email; "We respond within one business day. NDAs welcome before any technical discussion."
- Team description (approved Nov 30, 2026): "A senior-led firm. You work directly with experienced engineers, backed by a trusted network of specialists." Keep team-experience framing and the founder credit.
- Our values (About, alongside "How we think"): Traceability · Ownership stays with you · Safety first · Practical AI, each with a one-line explanation.
- Additive lab: FDM printer farm; materials PLA, PETG, ABS/ASA, TPU, and nylon and carbon-fiber-filled engineering filaments. Never name printer or filament brands. "Test fixtures for V&V" section uses existing `printed-fixture.png`; no turnaround times until Dan supplies them; no disclaimers.
- On hold pending Dan: Results/case studies, founder bio/headshot/credentials, fixture turnaround times, the detailed AI table. No contact form or booking link (email only).
- Location: **Pennsylvania** (never a town or street address).
- Robot-as-a-Service (RaaS) and high-hazard-cell work is *one application* under AI, Robotics & Physical AI — never the headline.

## 2. Color palette (from `css/styles.css`)

| Token | Hex | Use |
|---|---|---|
| `--bg` | `#0a0e17` | Page background (near-black) |
| `--bg-alt` | `#0f172a` | Alternating section background |
| `--surface` | `#111827` | Cards, figures, callouts |
| `--surface-raised` | `#1e293b` | Raised surfaces |
| `--text` | `#f8fafc` | Body text (off-white) |
| `--text-muted` | `#94a3b8` | Secondary text |
| `--white` | `#ffffff` | Headings, button text |
| `--accent` | `#2563eb` | Primary blue (buttons, numbers, callout bar) |
| `--accent-bright` | `#3b82f6` | Links, nav underline, area numbers |
| `--accent-hover` | `#1d4ed8` | Button hover |
| link hover | `#60a5fa` | Link hover |
| eyebrow | `#93c5fd` | Hero eyebrow text |
| `--border` | `#1e3a5f` | Card/section borders |
| `--border-soft` | `#334155` | Soft dividers |
| footer bg | `#060912` | Footer |
| CTA gradient | `#0f172a → #1e3a5f → #1e40af` (135°) | CTA band |

Scheme is strictly **blue / black / white**. No other accent colors.

## 3. Typography

- Font stack: `"Segoe UI", system-ui, -apple-system, BlinkMacSystemFont, "Helvetica Neue", Arial, sans-serif` (no web fonts).
- Body: 1.05rem, line-height 1.65.
- Hero H1: `clamp(1.85rem, 4vw, 2.55rem)`, weight 700, white, max 20ch.
- Page-hero H1: `clamp(1.6rem, 3vw, 2.1rem)`.
- Section H2: `clamp(1.45rem, 2.5vw, 1.85rem)`, white; area H2 `clamp(1.35rem, 2.4vw, 1.7rem)`.
- Eyebrow / pills / logo-sub: uppercase, 0.72–0.8rem, letter-spacing 0.04–0.08em, weight 600.
- Nav: 0.9rem, weight 500, muted; active/hover = white with 2px bright-blue underline.
- Sentence case for headings ("Our approach", not "Our Approach"), except proper service names.

## 4. Layout & spacing

- Max content width 1100px (`.container`).
- Sections: 3.25rem vertical padding; alternate `.section` and `.section-alt`.
- Section header: max 42rem; H2 + one muted sentence.
- Grids: `.grid-2`, `.grid-3` (1.25rem gap); collapse to one column on mobile.
- Radius 10px (cards/figures), 8px (buttons), 999px (pills).
- Shadow: `0 1px 3px rgba(0,0,0,.35), 0 12px 32px rgba(0,0,0,.28)`.

## 5. Components

- **Buttons:** `.btn-primary` (solid blue, white text), `.btn-secondary` (transparent, bright-blue border), `.btn-outline`. Header CTA: "Start a conversation" → contact.html#get-in-touch (on the Contact page itself it is a mailto link).
- **Cards:** surface background, 1px border, H3 + muted paragraph. One card per sub-service.
- **Area numbers:** `01`–`06` in bright blue (`.area-num` / `.card-icon`) beside the area title.
- **Checklists:** `.list-check` for short capability bullets.
- **Stack rows:** numbered blue circles (`.stack-row`, `.stack-num`) for process steps (Approach page).
- **Callout:** left 4px blue bar on surface — for a short invitation, never a disclaimer.
- **CTA band:** blue gradient, centered H2 + one sentence + "Go to Contact" button at the bottom of every page except Contact.
- **Nav (all pages):** Home · Capabilities · Medical Devices · AI-Enabled Engineering · Approach · About · Contact + header CTA. Systems Engineering and Additive Lab pages stay live and are linked from the footer and from capabilities areas 02 and 05.
- **Footer:** company name + one-line descriptor ("Engineering consulting across MBSE, AI, Robotics, and Physical AI for medical device, robotics, and safety-critical programs. Pennsylvania."), company email `info@digitalmbse.com`, Services column linking to the eight capability anchors, Navigate column (all nine pages), © line, and "Founded 2023".

## 6. Imagery

- Reuse existing `images/*.png`: `hero-raas-cell.png`, `forward-deployed-engineering.png`, `systems-engineering-consulting.png`, `fdm-printer-farm.png`, `fdm-printer-single.png`, `printed-fixture.png`.
- Wrap in `<figure class="media">`; aspect 4:3 (`.media-tall`) or 1:1 (`.media-square`); rounded with border and shadow.
- Descriptive `alt` text always. **No captions** that mention generation tools or "illustrative"; captions optional and plain.
- No product logos or identifiable branded equipment.

## 7. Voice & tone

- Plain, confident, engineering-precise. Short sentences. Active voice.
- Describe what we do and how; no hype ("revolutionary", "world-class"), no superlatives without substance.
- No disclaimers, hedges, or "draft/preview" language.
- Team-level framing: "we", "our team". The approved exception is the founder credit: "Daniel S. Menoher, Founder" and "Founded in 2023 by Daniel S. Menoher." No other individual names, and no former employers.
- Never invent customers, partners, contracts, or lab relationships.

## 8. Glossary

| Term | Usage |
|---|---|
| **MBSE** | Model-Based Systems Engineering. Spell out on first use per page. The same rule applies to every acronym (V&V, HIL, SIL, SysML, UML, FDM). |
| **SysML/UML** | Modeling languages for system models. |
| **Forward-deployed engineering** | Engineers who work alongside the client team (in their lab, on their floor, or in their test cell) with a ready toolkit of templates, models, automation frameworks, and AI-assisted workflows. Do not use the shorthand "FDE accelerator" on the site; say it in plain English. |
| **Physical AI** | Machine learning deployed onto physical hardware that senses and acts in the real world. |
| **Digital twin** | High-fidelity model connected to system models / live data for monitoring, prediction, optimization. Lowercase unless starting a sentence. |
| **HIL / SIL** | Hardware-in-the-loop / software-in-the-loop testing. Spell out HIL on first use. |
| **V&V** | Verification & validation. Write `V&amp;V` in HTML. |
| **RaaS** | Robot-as-a-Service. Application example only, not a headline. |
| **Labs** | Say "research labs" or "labs" — never a specific agency or lab name. |

## 9. Page structure

| Page | Title | Content |
|---|---|---|
| `index.html` | Medical Device Systems Engineering, V&V & Test Automation \| Digital MBSE Solutions | Medical-device hero, Who we help, Standards we work to, eight-area grid (with canonical intro), AI teaser → ai.html, model-driven section, Why us, CTA |
| `medical-devices.html` | IEC 62304 & ISO 14971 Systems Engineering and V&V Support | Design-controls support by approved standard, hospitals & health systems, why teams choose us, CTA |
| `ai.html` | AI-Enabled Engineering for Regulated Medical Devices | Where AI supports implementation (generic), guardrails, CTA. Dan will supply a detailed AI table later. |
| `capabilities.html` | Capabilities: Systems Engineering, V&V, Test Automation & AI | Eight areas numbered 01–08, card per sub-service, "Typical deliverables" on new services, one generic AI line per area |
| `approach.html` | Our Approach & Ways to Work With Us | Discover → Model → Simulate → Build → Verify; forward deployed engineering; where we apply it; Ways to work with us (`#ways-to-work`) |
| `systems-consulting.html` | Systems & Software Architecture | Area 02 deep dive |
| `additive-manufacturing.html` | Prototyping & Rapid Manufacturing | Area 05 deep dive, materials, Test fixtures for V&V (`#test-fixtures`), lab gallery |
| `about.html` | About | Tagline, senior-led team description + team experience, How we think, Our values, company (Pennsylvania; founded in 2023 by Daniel S. Menoher, Founder) |
| `contact.html` | Contact | Company email `info@digitalmbse.com`, response/NDA line; legal name + Pennsylvania + founded 2023 |

Capability anchors: `#product-development`, `#systems-software-architecture`, `#ai-robotics-physical-ai`, `#simulation-digital-twins`, `#prototyping-manufacturing`, `#verification-validation-testing`, `#engineering-benchmarking`, `#offshore-distributed-teams`.

### SEO & sharing
- Every page: unique `<title>` ending in "| Digital MBSE Solutions", unique meta description, canonical link, and Open Graph/Twitter tags (title, description, image).
- `index.html` and `contact.html` carry `ProfessionalService` JSON-LD: name, URL, `info@digitalmbse.com`, founder credit, region PA only (no city or street).
- Keep `sitemap.xml`, `robots.txt`, and `404.html` current when pages change.

## 10. Do / Don't

**Do**
- Use the canonical service taxonomy below, wording close to verbatim.
- Say "research labs" or "labs".
- Frame experience at team level ("an experienced team in robotics, surgical robotics and medtech software, nuclear engineering, systems engineering, software verification, and regulated product development").
- Keep blue / black / white; reuse existing images.
- Use "Pennsylvania" as the location.
- Credit the founder as "Daniel S. Menoher, Founder" and note that the company was founded in 2023.
- Use `info@digitalmbse.com` as the only published contact method.

**Don't**
- Publish personal contact info (phone, street address, LinkedIn, or personal email). The company contact is `info@digitalmbse.com` only.
- Name any government agency, sponsor, or specific lab (say "research labs" or "labs").
- Publish Phase I/II plans, pitches, or roadmaps about our own company.
- Add a "proof points" section.
- Name specific robotic devices or products, or equipment brands; cite power plant statistics.
- Add disclaimers of any kind, or "Generated by…"/"Illustrative" captions.
- Add draft/preview notices.
- Name individuals or their employers, except the approved founder credit: "Daniel S. Menoher, Founder."
- Invent customers, partners, or lab relationships.

## 11. Canonical service taxonomy (content source of truth)

Capabilities & Core Services

Digital MBSE Solutions is a specialized engineering consulting firm delivering advanced solutions across Model-Based Systems Engineering (MBSE), Artificial Intelligence, Robotics, and Physical AI.

0. Product Development & Roadmapping
- End-to-End Product Engineering: Comprehensive product development services from initial concept exploration and early-stage engineering through implementation.
- Discovery & Requirements Workshops: Collaborative discovery sessions for greenfield projects to elicit business objectives, conduct mission analysis, and define target customer use cases.
- Human Factors & User Research: Human factors engineering combined with user feedback studies and iterative design activities to optimize user experience and product ergonomics. For medical devices: use specifications, task analysis, use-related risk analysis, and formative and summative study planning aligned with IEC 62366-1.
- Roadmapping & Specification: Translation of research insights into structured product feature catalogs, long-term development roadmaps, and detailed prototype requirements.

1. Systems & Software Architecture
- End-to-End Systems Engineering: Comprehensive system architecture design, requirements definition, functional decomposition, and interface control management.
- Model-Based Systems Engineering (MBSE): Development of robust SysML/UML system models to streamline engineering workflows and maintain single-source-of-truth traceability.
- Software Architecture & Enterprise Acceleration: Scalable enterprise software architecture, delivered by forward-deployed engineers who work alongside your team and bring a ready toolkit of templates, models, automation frameworks, and AI-assisted development pipelines, so the work starts fast.
- Custom Software Development: Custom engineering software, test tools, simulators, data pipelines, and device-side software, built to the documentation expectations of a regulated software lifecycle.

2. AI, Robotics & Physical AI Integration
- Robotics & Autonomous Systems: Custom software and system development for autonomous robotics, motion control, perception systems, and computer vision integration.
- Physical AI & Smart Edge Systems: Deployment of machine learning algorithms onto physical hardware for real-time edge processing, adaptive control, and intelligent sensing.

3. Simulation, Digital Twins & Emulation
- Digital Twin Creation: Development of high-fidelity digital twins connected to system models for real-time monitoring, predictive analytics, and operational optimization.
- Custom Simulators & Emulators: Design and implementation of tailored simulation and emulation environments for rapid virtual testing and hardware-in-the-loop (HIL) verification.

4. Prototyping & Rapid Manufacturing
- In-House Additive Manufacturing Lab: Rapid prototyping, proof-of-concept fabrication, and custom component manufacturing leveraging our dedicated additive lab facilities.
- Hardware-Software Integration: Seamless merging of custom physical prototypes with embedded software and sensor networks.

5. Verification, Validation & Testing Services
- Full-Suite V&V Testing: Rigorous integration testing, system-level validation, custom test fixture design, and automated test execution to ensure quality and compliance.
- V&V Lab Design & Setup: Lab architecture, equipment and instrumentation, test fixtures, procedures, data management, staffing, and validation of tools and test systems.
- Automated Test Architecture: Automation frameworks, HIL/SIL test benches, CI/CD integration, and automated reporting traced to requirements.
- Test Fixture Design & Prototyping: Custom fixtures, jigs, and test tooling designed and printed in the in-house additive lab and integrated with sensors and automation (also referenced under area 4).

6. Engineering Benchmarking & Organizational Analysis
- Benchmarking & Organizational Analysis: Benchmark processes, tools, cycle times, and test coverage against industry practice; assess team structure, roles, and handoffs; deliver a prioritized improvement roadmap.

7. Offshore & Distributed Team Review, Setup & Organization
- Distributed Team Review & Setup: Assess existing offshore teams, design the operating model for new ones, define roles, interfaces, and quality gates, and set up processes and tooling that keep distributed work traceable and compliant.

On the website, areas 0–7 display as **01–08**. Areas 6 and 7 and the new sub-services were approved by Dan on Nov 30, 2026.
