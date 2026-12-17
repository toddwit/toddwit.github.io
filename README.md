# toddwit.com

Personal website for Todd Wit, hosted via GitHub Pages.

**Design & Tone:** Clean, minimal, modern editorial design featuring warm off-white tones, dark charcoal typography, and muted blue accents.

---

## Directory Structure

```text
toddwit.github.io/
├── CNAME                              # Custom domain configuration (toddwit.com)
├── README.md                          # Documentation and local preview instructions
├── index.html                         # Homepage (branding, hero intro, featured project, footer)
├── about/
│   └── index.html                     # About page
├── projects/
│   ├── index.html                     # Projects directory
│   └── college-football/
│       ├── index.html                 # Legacy route redirecting to /cfb/
│       └── NCAA_D1_College_Football_Conference_Editor_v14.html # Original source file (v14)
├── cfb/
│   ├── index.html                     # CFB Realignment Lab (integrated interactive application)
│   ├── proposals/                     # Published realignment proposals
│   │   ├── manifest.json              # Proposals registry (manifest: id, title, description, date, file, order)
│   │   └── sample-proposal.json       # Proposal reference template
│   ├── turf.min.js                    # Turf.js v6.5.0 (MIT License) for geometry & spatial analysis
│   ├── us-states.js                   # US States GeoJSON boundary dataset (Public Domain)
│   └── us-states.json                 # US States GeoJSON raw data
└── assets/
    ├── css/
    │   └── style.css                  # Core editorial stylesheet (vanilla CSS)
    ├── data/
    │   ├── us-states.js               # Fallback US States GeoJSON boundary dataset
    │   └── us-states.json             # Fallback US States GeoJSON raw data
    ├── js/
    │   ├── main.js                    # Core script (nav toggle, smooth scroll, year)
    │   └── turf.min.js                # Fallback Turf.js v6.5.0 library
    └── images/
        ├── cfb-preview.png            # Actual application screenshot
        └── cfb-preview.svg            # Vector illustration asset
```

---

## Interactive Application: CFB Realignment Lab

- **URL:** [https://toddwit.com/cfb/](https://toddwit.com/cfb/) (local path: `/cfb/index.html`)
- **Tagline:** Explore. Realign. Reimagine.
- **Current Version:** `v17`
- **Features:**
  - **Map Views:** Road, Satellite, States (conference dominant fills and striped patterns for split states), and Footprint (conference cluster territory hulls with adaptive buffer radii).
  - **Category Filtering:** Quickly view FBS Power, FBS Group, and FCS conference tiers.
  - **Vertically Resizable Map Legend:** Drag handle on the top edge anchored bottom-left with mouse and touch support. Prevents map panning during drag, clamps between minimum height and available map height, preserves vertical scrolling for conference lists, supports double-click auto-fit, and persists user height across Road, Satellite, States, and Footprint views (`cfb-legend-height-v1`).
  - **Adjustable Footprint Styling:** Real-time controls for footprint fill opacity (10–70%, 1% step) and boundary thickness (1.0–4.0px, 0.1px step, default 2.2px) with live numeric readouts, reset-to-default button, session persistence (`cfb-footprint-style-v1`), and preservation of active/inactive contrast in the footprint editor without geometry mutations.
  - **Classification-Based Marker Sizing ("Size by Tier"):** Toggleable map toolbar setting scaling stadium marker reference diameters by subdivision (FBS Power: 14px, FBS Group: 11px, FCS: 8px) with descriptive tooltip ("Use different marker sizes for FBS Power, FBS Group, and FCS schools."). Integrates cleanly with map zoom scaling, preserves conference colors and popup interactions, persists in local session (`cfb-marker-size-class-v1`, default off), and never mutates underlying school data.
  - **Centralized Conference Color Editor:** Full modal dialog grouped by FBS Power, FBS Group, and FCS with search filtering, conference abbreviations, swatches, map marker preview dots, validated hex inputs, interactive native color pickers, and individual/global reset buttons. Changes preview live on map markers, footprints, and UI swatches in real time, with Apply (committing to scenario storage) and Cancel (cleanly reverting all previews) actions, full JSON export/import integration, and protection for read-only historical alignments.
  - **Proposed 7×10 Coordinated Color Palette:** Convenient one-click preset action within the Conference Color Editor to preview and apply approved FBS Power (#E53935 NAC, #F28E2B ACC, #3498DB Big Ten, #E5B700 SEC, #A66B42 Big Eight, #159D91 SWC, #8055C7 Pac-10) and preliminary FBS Group (#174B9B EAC, #239447 MAC, #606870 MCC, #9C841C Sun Belt, #00C5DF GCC, #DA65B5 WAC, #B29AE8 Mountain West) to the active editable working copy using stable conference IDs without overwriting defaults, published files, or named custom alignments.
  - **Proposed FCS Coordinated Color Palette:** Dedicated one-click preset action in the Conference Color Editor applying coordinated preliminary colors across all 14 FCS conferences and FCS Independents (#00735B Big Sky, #8C173B CAA, #C7C5CA FCS Independents, #A5D7B5 Ivy League, #BA3983 MEAC, #ED9FAD MVFC, #708CB0 NEC, #C5A47E OVC, #4D315F Patriot League, #9A503D Pioneer, #817CBB Southern, #A9CF39 Southland, #ED694C SWAC, #3F4349 UAC). Operates independently from the FBS palette, preserves all FBS colors, previews live across all 4 map views, and integrates cleanly with Apply, Cancel, and scenario persistence without overwriting named alignments or baseline defaults.
  - **Interactive Footprint Editor:**
    - Direct editing of automatically generated footprints via smooth cubic Bézier curves without redrawing from scratch.
    - Automatic curve fitting using Douglas–Peucker simplification and Catmull–Rom tangent fitting with member school containment guarantees.
    - Manual boundary drawing with real-time curve previews and click-to-close boundary snapping.
    - Anchor and tangent handle manipulation with decluttered controls (tangent handles on active anchor only; dynamic hover midpoint insertion `+`).
    - Anchor insertion, deletion, and smooth/corner anchor type toggling.
    - Multi-region support for geographically disconnected conferences.
    - Session management: Clear Footprints, Reset to Automatic, Discard/Cancel session, and Done.
    - History: Full Undo (`Ctrl+Z`) and Redo (`Ctrl+Y` / `Ctrl+Shift+Z`).
    - Real-time validation: Warnings for self-intersecting boundaries and uncontained member schools.
    - Deferred mutation: Merely inspecting automatic footprints leaves alignments untouched until a mutating edit begins.
  - **Scenario Builder & Organization:** 2026 actual and 1978 historical alignments, custom alignment management, travel distance analysis, and unified JSON export/import.
  - **Conference Reordering:** Drag-and-drop horizontal reordering of conference columns within each category (FBS Power, FBS Group, FCS) using unobtrusive drag handles, real-time insertion markers, and touch support. Conference ordering is preserved per-alignment using stable conference IDs, exported/imported via unified JSON, fully supported in published proposals, and reflected consistently across conference columns, toggle lists, map legends, and travel distance analysis tables. Includes a dedicated "Reset order" action to restore the default alphabetical sequence.
  - **Published Proposals ("My Proposals"):** Owner-managed published alignments available for site visitors to explore. Proposals support custom conferences, color themes, manual footprints with multiple disconnected regions, conference ordering, travel distance analysis, and branching into visitor-owned custom scenarios without overwriting published proposals. Includes the published **7×10 Model** proposal (7 Power and 7 Group conferences with 10 teams each, 140 FBS / 126 FCS, Chattanooga and Eastern Kentucky in FBS Mid-Central, custom footprints, and coordinated palette).

### Owner Workflow: Publishing Realignment Proposals

The CFB Realignment Lab includes an owner-managed collection called **"My Proposals"**. This feature allows the website owner to publish curated custom alignments for all visitors to explore, without requiring backend authentication, user accounts, or databases.

#### Proposal Storage Architecture

Proposals live in the static directory `cfb/proposals/`:
- **`cfb/proposals/manifest.json`**: Registry file defining available proposals and their presentation metadata.
- **`cfb/proposals/<filename>.json`**: Individual alignment data files containing school assignments, custom conferences, conference colors, and manual footprint boundaries.

#### Manifest Schema (`cfb/proposals/manifest.json`)

```json
{
  "proposals": [
    {
      "id": "regional-power-conferences",
      "title": "Four 16-Team Regional Superconferences",
      "description": "Geographic consolidation of the Power 4 into compact regional divisions.",
      "date": "2026-12-14",
      "file": "regional-power-conferences.json",
      "order": 1
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `id` | String | Unique stable identifier for the proposal (e.g., `"p4-regional"`). |
| `title` | String | Proposal title displayed in the **My Proposals ▾** dropdown and app header. |
| `description` | String (optional) | Summary or rationale displayed in the unobtrusive proposal banner and item tooltip. |
| `date` | String (optional) | Publication or revision date (`YYYY-MM-DD`). |
| `file` | String | Filename of the alignment JSON located inside `cfb/proposals/`. |
| `order` | Number | Numeric sort order for listing in the dropdown (1, 2, 3...). |

#### How to Publish a New Proposal

1. **Design the Alignment:** Open the CFB Realignment Lab in your browser and build your desired alignment (assign schools, create custom conferences, configure colors, and edit geographic footprints as needed).
2. **Export the JSON:** In the alignment toolbar, click **"Export JSON"**. Enter a descriptive filename (e.g. `regional-power-conferences.json`) and save the file.
3. **Move to Proposals Directory:** Place the exported JSON file into `cfb/proposals/`.
4. **Register in Manifest:** Open `cfb/proposals/manifest.json` and add an entry with the proposal's `id`, `title`, optional `description`, `date`, `file`, and `order`.
5. **Verify Locally:** Run your local preview server (`python -m http.server 8000`), open `http://localhost:8000/cfb/`, click **My Proposals ▾**, and confirm your proposal loads with all school assignments, colors, and footprints intact.

> **Note:** Adding a proposal requires only saving its JSON file and updating `manifest.json`. No changes to application JavaScript or HTML are needed.

#### How to Update an Existing Proposal

1. Make edits to the alignment in the Lab and click **"Export JSON"**.
2. Overwrite the existing JSON file in `cfb/proposals/`.
3. If desired, update the `title`, `description`, or revision `date` in `cfb/proposals/manifest.json`.

#### How to Reorder Proposals

In `cfb/proposals/manifest.json`, adjust the `order` integer values (or the sequence of objects in the `proposals` array). Lower numbers appear first in the dropdown.

#### How to Remove a Proposal

1. Remove the proposal object from `cfb/proposals/manifest.json`.
2. Delete the corresponding `.json` file from `cfb/proposals/`.

#### Visitor Behavior & Data Safety

- **Read-Only Server Files:** Visitors load proposals as an editable copy. The **Save** button is disabled for published proposals, preventing accidental overwriting.
- **Branching to Custom:** Visitors can modify any loaded proposal and click **"Add new"** to save their changes to their browser's local custom alignments.
- **Unsaved Changes Protection:** Switching away from a modified proposal triggers standard unsaved-change confirmation warnings.
- **Storage Isolation:** Published proposals are fetched on demand and do not interfere with or consume visitor `localStorage` scenario slots.

### Geometry Dependencies & Attribution
- **Turf.js v6.5.0:** Distributed under the MIT License (Copyright (c) 2019 Turfjs). Provides spatial algorithms for buffering, convex/concave hulls, polygon smoothing, point-in-polygon containment, and Bézier conversions.
- **US States GeoJSON:** Sourced from the US Census Bureau / Leaflet examples (Public Domain). Provides state boundaries for States territory view and footprint reference overlays.

---

## Local Preview Instructions

You can preview the website locally using any standard static file server:

### Option 1: Python 3 (built-in)
In the repository root folder, run:
```bash
python -m http.server 8000
```
Then open your browser to [http://localhost:8000](http://localhost:8000) (or [http://localhost:8000/cfb/](http://localhost:8000/cfb/) for the app).

### Option 2: Node.js / npx serve
```bash
npx serve .
```

### Option 3: VS Code Live Server
Right-click `index.html` and select **"Open with Live Server"**.
