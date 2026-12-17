# Hegira IMPACT prototype (Lumenore IMPACT)

Clinical care management and Risk management for Hegira Health, for two people:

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

`index.html` is the start page: pick **Supervisor** or **Clinician** and the prototype opens on that person's home screen (Members or Today). Click through it from there. The bar at the top switches role.

Live link: https://uiuxpriti-oss.github.io/HEGIRA/

Opening files straight from the filesystem (`file://`) will not work: the boards load their runtime from `_runtime/` with `<script>` tags, which browsers block on `file://`.

GitHub Pages works as-is: **Settings → Pages → Deploy from branch → `main` / root**. Keep the `.nojekyll` file: without it Pages hides the `_runtime/` folder and the boards show raw `{{ }}` placeholders.

## What is in here

```
index.html          start page
Final-*.dc.html     supervisor boards (Members, Tasks, Pathway library, member record, assign, Risk management)
Clin-*.dc.html      clinician boards (Today, My members, pathway review and override, assessments, safety follow-up, Risk management)
canvas.json         board titles and canvas positions
_runtime/           support.js (board runtime) and React, loaded by every board
lib/                older copy of the runtime
Flow-*, Idea-*      earlier versions, kept for reference
```

Keep the boards at the root under their real names: they link to each other by file name.
