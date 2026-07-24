# ClinicalKB Study PWA

Daily clinical study app for ED nursing. Pulls from the ClinicalKB Obsidian vault and presents a scenario-based study session each day.

## Structure
- `app/` — working source (index.html, app.js, styles.css, sw.js, manifest.json)
- `build/export_kb.py` — parses vault `.md` files into `app/data.json`
- `update.bat` — double-click to re-export data after vault changes
- Root-level copies of app files are for GitHub Pages deployment

## How It Works
1. Each day picks a Condition, related Pharmacology, related Concept, and Clinical Pearls
2. Walks through: Scenario presentation > Differential > Pathophysiology > Management > Pearls > Pharm Flash > Concept Check
3. Pharm and Concept are selected based on relevance to today's condition (graph + mention scoring)
4. Progress tracked in localStorage; session note picks persist for the day

## Hosting
GitHub Pages: https://spaceport729.github.io/clinicalkb-study/

## Iteration To-Dos

### Next Up (after a few days of use)
1. **Symptom/diagnostic explanation step** — For each condition's classic presentation, explain WHY each finding appears (why is BP high/low, why is HR elevated, why is there lung consolidation, etc.). Ties pathophysiology to bedside reasoning. Will need classic/typical presentations for each condition.
2. **Realistic case presentations** — Rethink how scenario cases are built. Currently some include findings that wouldn't be known on presentation (e.g. "hepatomegaly" before any diagnostics, "occasional compression of other organs" as a complaint). Cases should read like an ED triage note: chief complaint, vitals, brief HPI — not a textbook description.

### Completed (Session 11)
- Proper markdown rendering (bullets, headers, numbered lists, tables)
- Concept selection tied to condition (via knowledge graph)
- Pharm selection ranked by relevance (mention scoring in management/patho)
- Fixed lateral scrolling / overflow on mobile
- "THE BIG PICTURE" first-principles bridge in pathophysiology step
- Plain-language concept summaries (hand-written for all 22 concepts)
- ED-specific management prioritization (skips screening/surveillance)
- Related pharm and pearls (pulls from graph when condition has none)
- Service worker switched to network-first for reliable updates
- Session persistence (same notes all day, fresh progress each open)
- Back button in topbar (works on iOS)
- Placeholder pearl filtering in export script
