# Dayo — Product Intelligence Research

Solo product research package for **Dayo**, an AI-powered PWA daily planner for Indian engineering students.

Built during a single autonomous research pass. Each document is standalone — read what you need, skip what you don't.

## Repo layout

```
.
├── README.md                          ← you are here
└── docs/
    ├── competitor_analysis.md         ← Phase 1 + Phase 3
    ├── student_pain_points.md         ← Phase 2
    ├── dayo_v2_spec.md                ← Phase 4  (V2 feature spec)
    ├── dayo_ux_copy.md                ← Phase 5  (in-app UX copy)
    └── dayo_launch_kit.md             ← Phase 6 + Phase 7 (GTM + launch copy)
```

## Document index

### 1. `docs/competitor_analysis.md`
Deep-dive profiles for 8 apps, Indie-Indian (Bunk it, BunkWise, Bunk Manager, Ajack, College Attendance Tracker) and global (My Study Life, Structured, iStudiez Pro, Engross), plus Notion (student use) and Classplus (institutional) as foils.
Each profile includes: features, rating + downloads, pricing, top 3 praises, top 3 complaints, and a 6-axis checklist (attendance / bunk / photo timetable / AI / sharing / India 75%).
**Ends with**: full 20×9 Feature Gap Matrix + "Dayo's Moat" section listing 8 differentiators.

### 2. `docs/student_pain_points.md`
32 raw student comments mined from r/Btechtards, r/Indian_Academia, r/developersIndia, r/IndianEngineers, Quora, MouthShut, Play Store reviews. Clustered into 8 themes with quotes + app-failure attribution + top-3 virality quotes for marketing.

### 3. `docs/dayo_v2_spec.md`
17 V2 feature proposals. Each with: pain cluster reference, build difficulty (Easy/Medium/Hard for Next.js 15 + Firebase), impact score (1-10), differentiator flag (Y/N).
Grouped into MUST ship / Nice to have V2 / Save for V3, sorted by impact.

### 4. `docs/dayo_ux_copy.md`
Production-ready UI copy for every Dayo V1 surface: onboarding, schedule builder, morning briefing, attendance tracker, timetable sharing, error/edge states, push notifications.
Tone: smart college senior, casual Indian English, no startup-speak.

### 5. `docs/dayo_launch_kit.md`
GTM strategy + 30-day launch calendar + all launch copy.
Includes Product Hunt (tagline, description, 5 features, hunter comment), 8-tweet Twitter thread, Instagram caption, 3 angle-specific one-liners, and a peer-voice WhatsApp class-group message.

## Key findings (TL;DR)

1. **Real direct competition = 1.** Bunk it is the only Indian-built app in the same lane. Its weakness is the paste-into-Another-AI flow (it admits 95% OCR accuracy). Dayo's native Gemini photo parser is the real product wedge.

2. **Two pain clusters dominate.** (1) "I got detained and didn't see it coming" and (2) "Why do I retype my entire timetable every semester." Dayo V1 addresses both. V2 should reinforce via widgets + WhatsApp share.

3. **Strategic reframe.** Don't compete on "mass-bunk community" — Bunk it owns it and it's ethically sketchy. Pitch Dayo as the **consensual safety app** — "safe to bunk today" — to align with parents and college admin, opening institutional channels later.

## What's deliberate / what's not

- **Deliberate**: README is intentionally short. Documents are standalone; no editing-for-merge.
- **Limitation flagged in original work**: numbers in the 30-day calendar are direction-style estimates, not data projections. Theme-clusters are based on Reddit density, not represented-survey sampling.
- **Personal framing (in launch copy)**: the dev-story assumes "I got detained once." Adjust if untrue.
