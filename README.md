# FamilyRoots

A responsive, local-first family heritage manager built with HTML, CSS and vanilla JavaScript.

## Features
- Dashboard with family statistics, generation count and upcoming birthdays.
- Family member directory with search and living/deceased and gender filters.
- Add, edit and delete member records.
- Record birth/death dates, occupation, contact details, parents, spouse, marriage date and notes.
- Browse member profiles and family connections.
- Family milestones timeline for births, deaths and marriages.
- JSON import/export for backups.
- Browser localStorage persistence.

## Run locally
Run a local web server from the project folder because sample data is loaded with fetch:
```bash
python -m http.server 8000
```
Then open http://localhost:8000. Alternatively, use VS Code Live Server.

## Data and privacy
The sample dataset is fictional Bennett family data. Replace it with your own data before use. Changes are stored in the current browser's localStorage. Do not publish private family contact details in a public repository. Export JSON regularly.

## Limitations
This is a front-end coursework project. It does not include a backend, authentication, cloud sync or multi-user database. Each member can have one recorded father and mother, and the current editor links one spouse at a time. The tree view is a searchable member overview rather than a full GEDCOM-compatible relationship graph.

## Structure
```
familyroots/
├── index.html
├── data/
│   └── people.json
├── README.md
└── .gitignore
```
