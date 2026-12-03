# Hegira IMPACT — Members flow

Clickable prototype of the Clinical Care Management **Members** page and the flows that start from it.
Built for the **clinical supervisor**.

## Open it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then go to <http://localhost:8000>.

To publish with GitHub Pages: Settings → Pages → Source: `main` branch, `/ (root)`.

## What is here

| Folder / file | What it is |
|---|---|
| `index.html` | Index of every screen, in flow order |
| `Main.html` | The Members page — start here |
| `Flow-*.html` | States of the list, the member record and the assign panel |
| `PathwayLibrary.html` | The seven Year 1 pathways |
| `Idea-Cards-*.html` | Four open ideas for the metric cards |
| `support.js`, `vendor/` | Runtime that renders the screens. Do not edit. |

## The Members page

- **Four cards** — All members, Not started, Incomplete, Ready. Click one to narrow the list.
- **Filter** — safety, member type, ownership, pathway and follow-up, each with a count.
- **Export** — CSV or Excel, of the list as it is filtered.
- **Select** — per row and select-all, with a bulk assign bar.
- **Row** — click anywhere to open the member record; **Assign** opens the intervention panel.

## Still open

- Which of the four card ideas to build (`Idea-Cards-*.html`).
- Whether "Waiting" should read "Pending".
- Whether the system can count members with no open intervention.
- Whether a clinician can change a member's assessment set after intake.

## Design system

Colours, type, icons and components: <https://claude.ai/artifact/QNFRDkPkse4GTLvHAucVrP>
Canvas with every board: <https://claude.ai/artifact/N41M3gGzwcA2Lje4mqcdxg>
