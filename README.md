# Coolant Circuit Connection Graph — ASM_0001

An interactive node-link view of step-9 hose connection output. Components are
nodes, hoses are lines, and every measurement behind a connection verdict is one
click away.

## Open it

Online from any device: **<https://daniel9321.github.io/connection-graph-explorer/>**

To use the local, offline copy:

Double-click **`connection_graph_explorer.html`**.

That is the whole procedure. No server, no install, no internet. The folder can be
copied to a USB stick, a different drive, a colleague's laptop, or emailed as a zip
and it will still open.

## Why it survives being moved

The graph data is **embedded inside the HTML file**, not loaded from `data/` at
runtime. This is deliberate: browsers block `fetch()` on `file://` URLs for
security, so a version that read `data/connection_graph.json` on open would show an
empty canvas the moment you opened it from disk instead of a web server. Inlining
the data trades a rebuild step for a file that always works.

Consequences worth knowing:

- `connection_graph_explorer.html` **works on its own**, even with no `data/` folder
  beside it. The folder keeps the source data together with the viewer for
  provenance, not because the page needs it.
- Editing `data/connection_graph.json` by hand does **not** change the page. Run
  `rebuild.py` to fold changes back in (below).

## Contents

| Path | What it is |
|---|---|
| `connection_graph_explorer.html` | The viewer. Open this. Data is embedded. |
| `data/connection_graph.json` | Raw step-9 output — the full evidence record |
| `data/connection_report.csv` | One row per hose end, with measurements |
| `data/review_required.csv` | Only the ends that failed their checks |
| `rebuild.py` | Re-embeds a `connection_graph.json` into the viewer |

## Using it

- **Drag a node** — the layout re-solves around it. The node stays pinned (small
  teal dot); double-click to release it.
- **Click a hose or component** — the inspector fills with measured values:
  opening diameter, matched ring diameter, diameter error, axial gap, lateral
  offset, axis angle.
- **Layout modes** — *Relax* runs the force simulation, *CAD* positions nodes by
  their real assembly coordinates (X–Z plan view), *Loop* arranges the circuit so
  the closed cooling path reads at a glance.
- **Sliders** — node repulsion, hose slack, and line separation feed the solver
  live. The Relaxation meter shows convergence.

### Reading the encoding

- **Each hose has its own colour**, and carries its name on the line — identity
  never depends on colour alone.
- **Solid line** = connected at both ends. **Dashed line** = at least one end needs
  review.
- **Green / amber pip** at each hose end marks which specific end passed or failed.
- Line thickness scales with hose outer diameter; node size scales with the number
  of openings on that component.

## Loading another assembly

Two ways.

**Temporary — drag and drop.** Drag any assembly's `connection_graph.json` onto the
canvas. The page re-renders immediately. Nothing is written to disk, so a refresh
returns to the embedded assembly. Good for a quick look.

**Permanent — rebuild.** Bakes the new data into the HTML:

```bash
python rebuild.py                                   # re-embed data/connection_graph.json
python rebuild.py ../output/ASM_0002/step9_connections/connection_graph.json
python rebuild.py ASM_0002.json -o ASM_0002.html    # write a separate viewer instead
```

Standard library only — any Python 3 will run it. Updating in place writes a
`.html.bak` backup first. The script reads the raw step-9 format directly, so it
works on any assembly the pipeline produces.

## Notes on the current data

ASM_0001 is a closed coolant loop:

```
Water Pump -> Engine -> Thermostat -> Radiator -> Water Pump
                                         ^
                                   Coolant Reservoir
```

Two hose ends are flagged for review, both at the water pump. HOSE_P1 and HOSE_P4
are perfectly coaxial with their pump openings (0° axis angle, near-zero lateral
offset) but the pump ports are modelled at Ø6 mm against hose bores of Ø38.1 and
Ø25.4 mm. That reads as a CAD modelling artifact on the pump geometry rather than a
topology error — the connection is real, the diameters disagree.

Component labels come from the classifier (`radiator`, `water_pump`, …), not the raw
CAD part name. The original part name is shown in the inspector when a component is
selected.
