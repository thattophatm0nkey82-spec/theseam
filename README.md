# Seam.1 — Proxy + Game Launcher

A browser-style proxy homepage deployable on Vercel.

## Deploy to Vercel

### Option A — Vercel CLI (fastest)
```bash
npm i -g vercel
cd seam1
vercel --prod
```

### Option B — GitHub + Vercel Dashboard
1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import your repo
4. Leave all settings default → Deploy
5. Done — you get a public URL like `https://seam1.vercel.app`

## Project Structure
```
seam1/
├── api/
│   └── proxy.js        ← Edge function (the actual proxy)
├── public/
│   └── index.html      ← Seam.1 frontend
├── vercel.json         ← Routing config
└── README.md
```

## Adding Games
Drop your `cl*.html` game files into the `public/` folder alongside `index.html`.
They're already listed in the games panel inside `index.html`.

## How It Works
- Typing a URL or search in the address bar routes through `/api/proxy?url=...`
- The Edge Function fetches the page server-side and rewrites links to stay proxied
- Game files load directly from `public/` — no proxy needed
- Cloak button randomizes the tab title to blend in
