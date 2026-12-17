# Saiyan Mode: rules for Claude
Apoorva's personal gym tracker (iPhone web app on GitHub Pages: https://akrishnammlp2-debug.github.io/saiyan-mode/). Only for her. Planned for ~3 months from Dec 2026, may run longer. Separate from Inemuri (repo Docks): never touch that repo for this app.
- Single file `index.html` + `sw.js` + `manifest.webmanifest`. Data lives on the phone in localStorage key `saiyan.v1` (export/import in Settings). No money, no patient data.
- Exercise list: `data/exercises.json`, slimmed from free-exercise-db (public domain). Pictures load from jsDelivr, cached once opened.
- Look: own dark "power-up" theme (gold/orange glow). Original art only: no Dragon Ball characters, logos or names beyond the app name.
- Her goals: fat loss + strength + muscle + general fitness; headline metric is body weight. She picks training areas herself. Logs sets × reps × kg. Wears a Fitbit.
- Work style: plain language, small batches, plan → OK → build → test → push. Bump `V` in sw.js on every release. Test at 390 px before pushing.
- Batch 2 (planned): Fitbit sync (verify current Fitbit/Google API first), deeper progress analysis, power level and streaks.
- v1.1 (17 Dec 2026): 3-day split Chest & Triceps → Back & Biceps → Legs & Shoulders (started 17 Dec with Chest & Triceps). Rest on duty days and Sundays; the split waits on rest days and follows what she actually logs. Duty dates were copied once from Inemuri's data/posting.json (Dec 2026 posting) into `S.duties`; she edits them in the Calendar. Never link or sync with Inemuri (her choice).
