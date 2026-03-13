# Snap Test — Waitlist Landing Page

Pre-launch waitlist page for **Snap Test**, an AI-powered Git diff reviewer for QA engineers and developers.

---

## What This Is

A single-file HTML landing page (`snaptest-v27.html`) that:
- Captures early access signups via email
- Explains the product value (paste diff → AI analysis → testing checklist)
- Submits waitlist emails to Formspree

---

## How to Run

### Option 1 — Direct open (simplest)
Just double-click `snaptest-v27.html` in your file explorer. It opens in any browser with no server needed — it's a fully self-contained HTML file.

### Option 2 — Local server (recommended for testing form submissions)
```bash
# Python (built-in, no install needed)
python -m http.server 8080

# Then open:
# http://localhost:8080/snaptest-v27.html
```

### Option 3 — VS Code Live Server
1. Install the **Live Server** extension in VS Code
2. Right-click `snaptest-v27.html` → **Open with Live Server**

---

## Deploy to Production

### Netlify (recommended — free)
1. Go to [netlify.com](https://netlify.com) → **Add new site → Deploy manually**
2. Drag and drop the `snaptest-v27.html` file
3. Done — live URL in ~30 seconds

### Vercel
```bash
npx vercel --name snaptest
# Upload snaptest-v27.html when prompted
```

### GitHub Pages
1. Create a repo, add `snaptest-v27.html` renamed to `index.html`
2. Go to Settings → Pages → Deploy from branch (main)

---

## Configuration

### Waitlist Form (Formspree)
The form submits to Formspree. To use your own endpoint:
1. Sign up at [formspree.io](https://formspree.io)
2. Create a new form → copy your form ID
3. In `snaptest-v27.html`, find and replace:
```js
var FORMSPREE_URL = 'https://formspree.io/f/xkoqjglr';
```

### Waitlist Counter
The displayed count is a static number. To update it:
```js
var waitlistCount = 347; // change this number
```

---

## File Structure

```
snaptest-v27.html     ← entire app: HTML + CSS + JS in one file
README.md             ← this file
CLAUDE.md             ← AI session context
```

---

## Design System

| Token | Value |
|---|---|
| Background | `#060A0D` |
| Card | `#0D1520` |
| Accent (lime) | `#00FFA3` |
| Secondary | `#00D9CC` |
| Display font | Syne 800 |
| Body font | DM Sans |
| Mono font | JetBrains Mono |

---

## Dependencies

All loaded via CDN — no npm install needed.

- [Google Fonts](https://fonts.google.com) — Syne, DM Sans, JetBrains Mono  
- [Formspree](https://formspree.io) — form backend (no server required)
