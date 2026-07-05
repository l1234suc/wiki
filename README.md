# flowly — *Lernen ohne Chaos*

**Study smarter. Stay focused.**
An AI-native, ADHD-first learning workspace for higher-education students — built to advance **SDG 4 (Quality Education)** and **SDG 10 (Reduced Inequalities)** by closing the structural gap between neurodivergent students and the tools that were never designed for them.

---

## Project assets

This repo is the documentation layer for flowly. The product itself lives across three linked assets:

| Asset | What it is | Link |
|---|---|---|
| **Venture Wiki** | The complete documentation: problem research, persona, business model, prototype validation, corrected financial model, competitor landscape, go-to-market roadmap, team | [`flowly_wiki.html`](./flowly_wiki.html) (open directly in a browser) |
| **Prototype Demo** | Clickable, narrated walkthrough of the core features (Dashboard, Material-Hub, AI extraction, Mindmap, Gamification, Panik-Modus) | [prototype-demo-vrti.vercel.app](https://prototype-demo-vrti.vercel.app) — arrow keys to navigate, `N` for speaker notes, `F` for fullscreen |
| **MVP Prototype** | The actual working app build | [flowly-study-network.lovable.app](https://flowly-study-network.lovable.app) — setup, stack, and run instructions live in that repo's own README on GitHub, not duplicated here |

> **Note on trying the AI features:** the code is hosted on GitHub, but GitHub alone does not run it. To actually try the AI features (Material-Hub upload, AI extraction, KI-Tutor, etc.), open the live app at **[flowly-study-network.lovable.app](https://flowly-study-network.lovable.app)** — the Lovable preview link, not the GitHub repo page.

---

## Why flowly exists

Between 4–6% of German university students live with ADHD — roughly 120,000–170,000 people, concentrated disproportionately in MINT (STEM) programmes (Deutsches Studierendenwerk, 2024; Hennig & IBS, 2023). Their disengagement from higher education is not a knowledge problem. It is a *structure* problem: executive-function deficits make planning, prioritising, and linking material across the 3–5 disconnected apps a typical student juggles (Zoom, Word, Notion, Anki, ChatGPT, Spotify) cognitively unaffordable. The result is measurable and severe — only 49% of students with ADHD complete their degree, versus 59% of their neurotypical peers, and their dropout risk is roughly double (DuPaul et al., 2021; Winkler, 2025).

Existing study tools each solve a fragment: Quizlet is easy to start but distracting across many modes; Anki is laser-focused but manual and card-only; StudySmarter is feature-rich but fragments attention across features. None solve the actual bottleneck — **object permanence**: what isn't visible in one place effectively does not exist for an ADHD brain (Kofler et al., 2020).

flowly is a single, AI-structured workspace that unifies **Understanding → Retention → Recall** so a student never has to leave the app to learn. This directly serves SDG 4 by making tertiary education genuinely accessible to neurodivergent learners, and SDG 10 by reducing the structural inequality between students whose cognitive profile is supported by mainstream tools and those it excludes.

---

## What flowly does

| Feature | What it solves |
|---|---|
| **Material-Hub** | Every file, summary, and flashcard for a subject lives in one place — eliminates the Split-Attention Effect (Sweller; Álvarez-Godos et al., 2023). |
| **AI-Strukturierung** | Upload a PDF; the AI extracts 6–12 key concepts and auto-generates summaries, explanations, and flashcards. |
| **Synapsen-Mindmap** | A radial concept map with colour-coded "memory-strength" rings replaces flat lists — visual-spatial encoding measurably improves ADHD focus and motivation (Cuber et al., 2024). |
| **KI-Tutor (Split-Screen)** | A context-aware AI tutor sits beside your material at all times — no tab-switching, no lost context. |
| **Panik-Modus** | A 30-second-per-card, high-stakes exam-simulation mode. Counterintuitively validated in user testing as the single strongest engagement feature: external urgency reliably triggers dopamine-driven hyperfocus (Bettis et al., 2017). |
| **Pomodoro-Timer** | Configurable 25/45/50-minute focus sessions that externalise time-structuring for students affected by time blindness. |
| **Gamification (XP, Streaks, Levels)** | Immediate, visible feedback compensates for ADHD's blunted reward-anticipation system (Gabriely et al., 2020). |

---

## Pricing tiers

| Tier | Price | Caps |
|---|---|---|
| Free | €0 | 2 subjects, 20 AI extractions/month, 50 tutor messages/month |
| Premium | €5.99–7.99/month | Unlimited subjects, fair-use cap at 400 extractions / 1,000 tutor messages per month |
| Premium Max | €14.99/month | No caps, priority response time, larger tutor context window (rolling out post-MVP, once usage data allows fair-use calibration) |

---

## User Guide

### 1. Onboarding
Sign up and create your first **Fach** (subject). Onboarding is deliberately under 5 minutes — validated in usability testing (n=4, 0 navigation problems).

### 2. Add material
Drag a PDF, TXT, or Markdown file into the Material-Hub. flowly's AI reads it, extracts key concepts, and generates a summary and flashcard deck automatically — no manual setup required.

### 3. Navigate by concept, not by folder
Open the **Synapsen-Mindmap** to see your subject as a network of concepts, each ringed by your current memory strength (sage = ready, red = critical). Click any node to jump straight into that concept's material.

### 4. Choose a learning mode
Switch freely between **Zusammenfassung** (summary), **Karteikarten** (flashcards), **KI-Tutor** (ask anything about your material), **Panik-Modus** (timed exam simulation), and **Pomodoro** (focus timer) — all without leaving the subject.

### 5. Track progress
Your dashboard shows XP, streaks, minutes studied, and concepts at risk of being forgotten, so motivation stays externally visible rather than relying on self-assessment (a known ADHD weak point).

---

## Tech stack & setup

The actual codebase, dependencies, environment variables, and run/deploy instructions live in the **MVP Prototype repo's own README on GitHub** (built with Lovable) — that is the single source of truth for setup, not this file. See the link in [Project assets](#project-assets) above.

For reference, the architectural rationale (why AWS Frankfurt, why a hybrid Mistral/Bedrock AI layer, why EU-only hosting) is documented in the Tech-Architecture context of the Venture Wiki, since those choices are cost- and compliance-driven decisions explained alongside the financial model in Chapter 6.

---

## Learn more

For the full venture documentation — problem research, persona analysis, business model, prototype validation, corrected financial model, competitor landscape, and go-to-market roadmap — see [`flowly_wiki.html`](./flowly_wiki.html).

## References (selected)

Deutsches Studierendenwerk (DSW). (2024). *Neurodivergente Studierende: Mit AD(H)S, Autismus, Legasthenie und Dyskalkulie an der Hochschule*. https://www.studierendenwerke.de/beitrag/neurodivergente-studierende-mit-adhs-autismus-legasthenie-und-dyskalkulie-an-der-hochschule

DuPaul, G. J., Gormley, M. J., Anastopoulos, A. D., Weyandt, L. L., Labban, J., Sass, A. J., Busch, C. Z., Franklin, M. K., & Postler, K. B. (2021). Academic trajectories of college students with and without ADHD: Predictors of four-year outcomes. *Journal of Clinical Child & Adolescent Psychology, 50*(6), 828–843. https://doi.org/10.1080/15374416.2020.1867990

Kofler, M. J., et al. (2020). Working memory and ADHD: A meta-analytic review. *Neuropsychology*. https://doi.org/10.1037/neu0000641
