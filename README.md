# Hegira IMPACT — Members (supervisor) prototype

Clinical Care Management, designed for the **clinical supervisor**. This is the V2 of the PM's
V1 prototype: the same data, reorganised around the one question a supervisor actually opens the
product to answer — *who needs me, and what do I do about it?*

Live design canvas: https://claude.ai/artifact/N41M3gGzwcA2Lje4mqcdxg

## Open it

No build step, no dependencies to install. Every board is plain HTML.

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

The URL opens straight into the **Members** screen. From there every link works — the module tabs,
the member rows, the assign flow, interventions, ongoing care mapping. A quiet **All boards** link
sits in the bottom-left corner and lists all 41 boards grouped by flow.

Opening the files directly from the filesystem (`file://`) will not work — the boards load their
runtime with relative `<script>` tags, which browsers block on `file://`.

GitHub Pages works as-is: **Settings → Pages → Deploy from branch → `main` / root**.

## What is in here

```
index.html          the Members screen — what the URL opens
all-boards.html     all 41 boards, grouped by flow
*.dc.html           one file per board, each one runnable on its own
canvas.json         board titles and canvas positions
lib/                support.js (board runtime) and React
```

Every board sits at the root under its real name, because the boards link to each other by that
name — `Flow-Interventions.dc.html`, `Flow-Member-Overview.dc.html` and so on. Move them into a
subfolder and every link inside the prototype breaks.

`index.html` is a copy of `Main.dc.html` with the **All boards** link appended. If you change
`Main.dc.html`, regenerate it:

```bash
sed 's#<script src="./support.js"></script>#<script src="lib/react.js"></script><script src="lib/react-dom.js"></script><script src="lib/support.js"></script>#' \
  Main.dc.html > index.html
# then re-append the All boards anchor before </body>
```

## The authoring format

A `.dc.html` file is one screen, completely self-contained — no shared CSS, no imports between
boards. Markup with `{{ bindings }}`, `<sc-if>` and `<sc-for>` for branches and loops, and a
`class Component extends DCLogic` block at the bottom holding the data and the handlers. The only
line that differs from the design-canvas export is the `<script>` tag that loads the runtime.

## The boards that matter

| Board | What it is |
|---|---|
| `Main` | Members list. Metric cards that filter, column-level filter menus, bulk assign. |
| `Flow-Member-Overview` | Member record. Evidence, assessments, next decision, assign. |
| `Flow-Member-Timeline` | Service history grouped by category, with a "today" axis line. |
| `Flow-Interventions` | Everything assigned to the care team: past due, returned, due soon. |
| `Flow-CareMapping` | Members already in care before go-live, mapped to a standard pathway. |
| `Flow-Assign-*` | The assign flow, step by step. |
| `Flow-Bulk-*` | Bulk assign: selection, then review before sending. |
| `PathwayLibrary` | The seven Year 1 pathways and what each one comes with. |
| `Idea-*`, `Main-Rounded`, `Groups`, `Member` | Earlier explorations. Kept because they are the decision history — why square corners, why action cards. Listed at the bottom of `boards.html`, outside the flow. |

## Rules this design holds to

- **The supervisor cannot approve a pathway.** Only a licensed clinician can (spec CCM-04). Every
  supervisor action is assign, reassign, escalate or close — never approve, keep or change a pathway.
- **Buckets never overlap.** If a card says 43 and three cards under it say 7, 9 and 11, those add up.
  Counts that double-count the same member were the single biggest comprehension bug in V1.
- **Nothing says "how many" twice.** A number lives in one place.
- **Square corners, no gradients, 24px icons, `Plus Jakarta Sans`.** Navy `#0E4569`, sky `#2F6AA3`,
  ground `#FEFCF6`. Danger `#B42318`, warning `#D9A400` / text `#8A5A00`, success `#18723A`.
  Control heights 32 / 38 / 40 / 44.
- **Real buttons, links and labels**, 4.5:1 text contrast, severity carried by words as well as colour.

The one exception to the flat styling is the Ask Me button, which is a circular gradient — deliberately
the only thing on screen that looks like that, so AI never gets mistaken for a clinical control.

## Related

The clinician product (my work, finish assessments, decide the level of care, hand off, my clients)
is a separate canvas: https://claude.ai/artifact/VKAYAxxuMhSU47ty2HREUQ
