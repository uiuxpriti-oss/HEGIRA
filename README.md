# Hegira IMPACT prototype (Lumenore IMPACT)

Clinical care management and Risk management for Hegira Health, designed for two people:

- **Clinical supervisor** (Dana Ortiz): boards named `Final-*`. Starts on `Final-Members.dc.html`.
- **Licensed clinician** (Marcus Webb): boards named `Clin-*`. Starts on `Clin-Today.dc.html`.

Live design canvas: https://claude.ai/artifact/N41M3gGzwcA2Lje4mqcdxg
Updated: Dec 11, 2026

## Open it

No build step. Every board is plain HTML.

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

`index.html` lists every board with its title, plus two buttons: **Open as supervisor** and **Open as clinician**.

Opening files straight from the filesystem (`file://`) will not work: the boards load their runtime from `lib/` with `<script>` tags, which browsers block on `file://`.

GitHub Pages works as-is: **Settings → Pages → Deploy from branch → `main` / root**.

## What is in here

```
index.html          start page: all boards grouped by supervisor and clinician
Final-*.dc.html     supervisor boards (Members, Interventions, Pathway library, member record, assign, Risk management)
Clin-*.dc.html      clinician boards (Today, My members, pathway review, assessments, safety follow-up, Risk management)
canvas.json         board titles and canvas positions
lib/                support.js (board runtime) and React
Flow-*, Idea-*      earlier versions, kept for reference
```

Keep the boards at the root under their real names: they link to each other by file name.
