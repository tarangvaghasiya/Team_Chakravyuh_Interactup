# Team Chakravyuh — InteractUp

InteractUp is a static multi-page web application for a student-led leadership, public speaking, and wellness community across Indian colleges.

## Folder Structure

```text
.
├── index.html                  # Landing page (Hero, Interactive Hub, Chat Lounge, Programs, FAQ)
├── README.md                   # Project overview and directory guide
├── .gitignore                  # Ignored OS, editor, and dependency files
├── assets/
│   ├── logo.png                # Brand logo
│   ├── cursors/                # Custom cursor assets
│   └── images/                 # Page hero illustrations and avatar media
├── css/
│   ├── core/
│   │   └── common.css          # Shared theme tokens, layout, navbar, background & components
│   └── pages/
│       ├── home.css            # Home page styles
│       ├── about.css           # About page styles
│       ├── contact.css         # Contact & application portal styles
│       ├── events.css          # Events & gallery styles
│       ├── immersion.css       # University Immersion styles
│       ├── initiatives.css     # Initiatives directory styles
│       ├── profile.css         # Member profile dashboard styles
│       └── study-planner.css   # Study planner timer & task board styles
├── js/
│   ├── core/
│   │   ├── theme-init.js       # Early theme initialization (light/dark)
│   │   └── common.js           # Background canvas, navigation, scroll reveal & hover physics
│   └── pages/
│       ├── home.js             # Entrance overlay, showcase deck, speaker booth, matchmaker, streak & lounge
│       ├── about.js            # About page entry script
│       ├── contact.js          # WhatsApp inquiry form builder
│       ├── events.js           # Events page entry script
│       ├── immersion.js        # Immersion cohort budget calculator
│       ├── initiatives.js      # Initiatives category filter
│       ├── profile.js          # Profile editor, tabs, clipboard & weekly goals persistence
│       └── study-planner.js    # Pomodoro timer, task board & weekly workload map
└── pages/
    ├── about.html
    ├── contact.html
    ├── events.html
    ├── immersion.html
    ├── initiatives.html
    ├── profile.html
    └── study-planner.html
```

## Running Locally

Open `index.html` directly in a browser or serve the root folder with any static HTTP server:

```bash
python -m http.server 8000
```
