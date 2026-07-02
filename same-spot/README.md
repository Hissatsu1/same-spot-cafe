# Same Spot — Cafe Website

## Folder structure
```
same-spot/
├── index.html          the page itself (content lives here)
├── assets/
│   ├── styles.css       all styling (colors, fonts, layout)
│   └── script.js         small bit of JS (auto-updates footer year)
└── README.md            this file
```

## Before you publish, update:
- **Menu prices** — in `index.html`, replace every `Rs. —` with your real price
- **Hours** — in `index.html`, inside the "Hours" section
- **Address** — in `index.html`, inside the "Find Us" section, plus the Google Maps link (`href="#"`)

## Colors & fonts
All colors and fonts are defined as variables at the top of `assets/styles.css`
(look for the `:root { ... }` block) — change a value there and it updates
everywhere on the site.

## Deploy for free

### Netlify (easiest)
1. Go to https://app.netlify.com/drop
2. Drag the whole `same-spot` folder into the browser window
3. You'll get a live URL instantly

### Vercel
1. Go to https://vercel.com and sign up free
2. "Add New Project" → upload the `same-spot` folder (or push it to a GitHub repo and import that repo)
3. Deploy — you'll get a live URL

Either way, whenever you edit a file, just re-upload the folder to update the live site.
