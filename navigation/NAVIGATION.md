# Navigation

A quick map of this branch's structure, kept up to date as content is
added. This is a manually-maintained substitute for an automated
code-graph tool (graphify) — that needs local system tooling this
environment doesn't reliably have, so we're doing the cheap version by
hand instead. See CLAUDE.md's "Repo navigation map" section.

## Current structure

```
/
├── README.md              — subject overview
├── CLAUDE.md              — rules for sessions working in this branch
├── handover/
│   └── HANDOVER.md        — progress so far, current level, next steps
├── navigation/
│   └── NAVIGATION.md      — this file
└── curriculum/            — lecture slide decks (PDF originals + .md companions)
    ├── Chapter 21 (1).pdf / .md          — Electric Charge and Electric Field (177 slides)
    ├── Chapter 22 (1).pdf / .md          — Gauss's Law (126 slides)
    ├── Chapter 23宽版.pdf / .md           — Electric Potential, full deck (144 slides)
    ├── Chapter 23宽版1009 (1).pdf / .md   — Electric Potential, short copy = slides 1–37 of the full deck
    ├── Chapter_24.pdf / .md              — Chapter 24 (Capacitance) TEST paper, 18 multiple-choice questions, blank
    ├── Chapter 24宽版.pdf / .md           — Capacitance and Dielectrics, slides (136 slides)
    └── Exp15_Electro-optic_effect_of_liquid_crystal.pdf / .md — physics EXPERIMENTS course:
                                             lab 15, liquid crystal electro-optic effect (19 slides)
```

## Navigation paths

- New session start: read `CLAUDE.md` → `handover/HANDOVER.md` → this
  file, in that order.
- Curriculum: university-level electromagnetism lecture slides following
  *University Physics* (Young & Freedman), one PDF per chapter in
  `curriculum/`. The originals' author metadata was stripped for privacy.
  Read the `.md` companion, not the PDF (see CLAUDE.md "Curriculum file
  formats"). Each `.md` tags content with `[sN]` = slide number in the PDF,
  so you can point to (or, when needed, check) the exact original slide.
- Finding material on topic X: each `.md` is organized by textbook section
  (e.g. `## 21.3 Coulomb's Law`), then worked examples under `### Example
  N.M`. Each file ends with a concept summary, and Ch 21 and Ch 23 end with
  the assigned homework problems (no homework slide in Ch 22).
- Assigned homework: Ch 21 → 21.33, 21.44; Ch 23 → 23.20. Full problem text
  is at the bottom of the matching `.md`.
- The full electromagnetism unit (chapters 21–32) is listed in the Ch 21
  `.md` under "Course context". Slides received: 21–24 (Ch 24 covers
  24.1–24.4 only). Ch 24 also has a test paper (`Chapter_24.md`; its 3
  circuit figures are described in words, and no answers are stored there).
  The Ch 24 slides end with problems 24.59 and 24.71.

- Physics experiments (lab) course: a separate course from the lecture
  slides. Lab handouts sit in `curriculum/` with an `Exp` prefix. Exp 15
  (liquid crystal) is her lab for 2026-12-16. Its cover slide's institution
  banner was removed before committing.

## Maintenance

Update this file whenever the folder structure changes — new files, new
folders, new organization. A stale map is worse than no map.
