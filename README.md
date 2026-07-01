# GlitchFi Reports

Static hosting for GlitchFi DOOH audience & end-of-campaign reports.

- `public/index.html` — branded landing page linking every report
- `public/*.html` — self-contained EoC / campaign / POC reports (images inlined)
- `public/*.pdf` — printable PDF versions
- `server.js` — zero-dependency Node static server (serves `public/`)

## Run on Glitch
Import this repo into Glitch (`glitch.com/edit/#!/import/github/<owner>/glitchfi-reports`).
Glitch runs `npm start` automatically — no dependencies to install. The live URL
serves the landing page at `/`.

## Run locally
```
npm start   # → http://localhost:3000
```
