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
- **Current Version:** `v15`
- **Features:**
  - **Map Views:** Road, Satellite, States (conference dominant fills and striped patterns for split states), and Footprint (conference cluster territory hulls with adaptive buffer radii).
  - **Category Filtering:** Quickly view FBS Power, FBS Group, and FCS conference tiers.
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
