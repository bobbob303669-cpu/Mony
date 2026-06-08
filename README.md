# DollarDoors — Donation Landing Page

## What This Is
A clean, honest single-page donation site that asks people for $1 with no strings attached. The pitch: *"Give $1, no strings attached — help me ask 300,000 people."*

## Tech Stack
- **Plain HTML/CSS/JS** — lightweight, no framework, no build step
- **Cash App** — payment via $cashtag link (`https://cash.app/$303569b/1`)
- **Zero dependencies** — just static files

## Files

| File | Purpose |
|------|---------|
| `public/index.html` | The landing page (fully self-contained, responsive) |
| `public/counter.json` | Donor count — edit this to update the counter without touching HTML |
| `public/_redirects` | Netlify redirect rules (SPA-ready) |
| `public/_headers` | Netlify security headers |
| `vercel.json` | Vercel deployment config |
| `README.md` | This file |

## Features

### 🧮 Dynamic Donor Counter
The counter updates automatically, with fallback priority:
1. **Query param**: `?donors=123` — useful for testing or social campaigns
2. **localStorage override**: Open console, type `DD.setDonor(123)`
3. **`counter.json`**: Edit this file to update the count without touching HTML
4. **Hardcoded fallback**: 47 (ships default)

### 📊 Click Tracking (localStorage)
Button clicks and page visits are stored in `localStorage` (never leaves the browser).
- First visit & return visits recorded with timestamps
- Cash App button clicks tracked with timestamps
- View stats: open console and type `DD.stats()`
- No cookies, no third-party scripts, no data sent anywhere

### 🚀 One-Click Deploy

**Vercel:**
```bash
npx vercel --prod
```
Just point it at the `dollardoors/` directory. `vercel.json` handles the rest.

**Netlify:**
Drag-and-drop the `public/` folder onto Netlify. `_redirects` and `_headers` are included.

**Locally:**
```bash
python3 -m http.server 8080 --bind 0.0.0.0 -d public
```

## Configuration

### Cash App $cashtag
The cashtag is set to `$303569b`. To change it, update in `index.html`:
1. Button href: `https://cash.app/$303569b/1`
2. Display text in `.cashtag-display` span
3. FAQ text mentioning the cashtag

### Updating the Donor Count
Edit `public/counter.json`:
```json
{ "count": 123 }
```
No HTML changes needed. The page fetches this file on load.

### Developer Console Shortcuts
Open browser dev tools and type:
- `DD.stats()` — view all tracked events
- `DD.setDonor(500)` — override counter for testing
- `DD.clearDonorOverride()` — revert to server value

## Design Principles
- **Honest**: No deception, no manufactured urgency, no false claims
- **Simple**: One ask, one dollar, one page
- **Transparent**: Clear FAQ answering the obvious questions
- **Accessible**: Mobile-first, works on any device
- **Fast**: ~7KB HTML, no external resources, no third-party scripts

## Contact
DollarDoors Team — hello@dollardoors.com