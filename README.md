# AI / Tech / Cyber Briefs

## Live: https://manthanlabs.cv/Daily-Briefs

Public mirror of Manthan Darji's daily AI, tech and cybersecurity briefs, lessons and critical incident learnings.
Auto-synced from the internal Briefs workspace after every brief. Read-only mirror.
Live endpoint: **https://manthanlabs.cv/Daily-Briefs**

## Structure

```
.
├── index.html          # site shell, fetches data/ JSON live
├── README.md
└── data/
    ├── manifest.json   # counts, M.IMP./Important keys, topics, org notes
    ├── briefs.json     # all briefs, newest first, stories nested
    ├── lessons.json    # generic lessons
    └── learnings.json  # critical incident case files
```

All data is plain JSON. `briefs.json` entries: `id, date, time, type, title, stories[]`
(story: `key, headline, points[], learn, topics[], cves[], explainers[], mimp, important`).
