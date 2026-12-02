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
│   └── index.html                     # CFB Realignment Lab (integrated interactive application)
└── assets/
    ├── css/
    │   └── style.css                  # Core editorial stylesheet (vanilla CSS)
    ├── js/
    │   └── main.js                    # Core script (nav toggle, smooth scroll, year)
    └── images/
        ├── cfb-preview.png            # Actual application screenshot
        └── cfb-preview.svg            # Vector illustration asset
```

---

## Interactive Application: CFB Realignment Lab

- **URL:** [https://toddwit.com/cfb/](https://toddwit.com/cfb/) (local path: `/cfb/index.html`)
- **Tagline:** Explore. Realign. Reimagine.
- **Source tracking:** Retains version identifier `v14` (integrated from `NCAA_D1_College_Football_Conference_Editor_v14.html`).
- **Features:** Interactive Leaflet maps, 2026 actual and historical alignments, scenario builder, geographic travel analysis, and custom conference editing.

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
