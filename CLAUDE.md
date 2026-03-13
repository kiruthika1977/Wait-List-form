# CLAUDE.md — Snap Test Waitlist Page

Project context for AI-assisted development sessions.

---

## Project

**Snap Test** — AI-powered Git diff reviewer for QA engineers and developers.  
**This file:** `snaptest-v27.html` — the pre-launch waitlist landing page (single-file HTML).

---

## File Architecture

```
snaptest-v27.html
├── <head>
│   ├── Google Fonts (Syne, DM Sans, JetBrains Mono)
│   └── <style> — all CSS (CSS custom properties + utility classes)
└── <body>
    ├── .bg-lines / .bg-glow-* — decorative background
    ├── <nav> — logo + "Join waitlist" CTA
    ├── Hero section — headline, subheadline, email form
    ├── Features grid — 3 feature cards
    ├── How it works — 4-step flow
    ├── Second CTA — waitlist form repeat
    ├── Footer — links, social icons
    └── <script> — form submission logic (inline, no frameworks)
```

---

## Design System

```css
--bg:     #060A0D   /* page background */
--bg2:    #0A1018   /* slightly lighter bg */
--card:   #0D1520   /* card backgrounds */
--border: #1A2535   /* borders */
--lime:   #00FFA3   /* primary accent */
--lime2:  #00D9CC   /* secondary accent */
--text1:  #F0F6FF   /* primary text */
--text2:  #8899AA   /* secondary text */
--text3:  #3A4A5A   /* muted text */

--display: 'Syne', sans-serif        /* headings, weight 800 */
--body:    'DM Sans', sans-serif     /* body copy */
--mono:    'JetBrains Mono', mono    /* code, badges */
```

---

## Key JS Variables / Functions

| Name | Purpose |
|---|---|
| `waitlistCount` | Static number shown as "X developers waiting" |
| `FORMSPREE_URL` | `https://formspree.io/f/xkoqjglr` — form endpoint |
| `submitWaitlist()` | Validates email, POSTs to Formspree, shows success state |
| `scrollToWaitlist()` | Smooth scrolls to `#waitlist` section |

---

## Form Integration

- **Provider:** Formspree (no backend needed)
- **Endpoint:** `https://formspree.io/f/xkoqjglr`
- **Subject line:** `New Snap Test Waitlist Signup`
- **Fields sent:** `email`, `_subject`
- **Success state:** hides input row, shows confirmation message inline

---

## Sections & IDs

| ID / Class | Section |
|---|---|
| `#waitlist` | Main waitlist form section (scrolled to by CTAs) |
| `#email-row` | Email input + submit button wrapper |
| `#f-email` | Email input field |
| `#btn-txt` | Text inside submit button |
| `.wl-section` | Waitlist section wrapper |
| `.feat-card` | Feature cards (3 total) |
| `.step-*` | How it works step items |

---

## What's Already Done

- ✅ Responsive layout (mobile + desktop)
- ✅ Animated background grid lines + glow
- ✅ Email validation with inline error state
- ✅ Formspree form submission with loading + success states
- ✅ Smooth scroll to waitlist
- ✅ Dark editorial aesthetic with lime accent
- ✅ All fonts loaded from Google Fonts CDN
- ✅ No npm, no build step — pure HTML/CSS/JS

---

## Common Tasks for Claude

**Change waitlist count:**
```js
var waitlistCount = 347; // update this number
```

**Change form endpoint:**
```js
var FORMSPREE_URL = 'https://formspree.io/f/YOUR_ID';
```

**Add a new feature card:** Find `.feat-card` blocks and duplicate the pattern.

**Change accent color:** Update `--lime` and `--lime2` in `:root`.

**Add a new section:** Follow the `.wrap` + `.wl-section` pattern with an `a4` animation class.

---

## Pending / Future Work

- [ ] Replace static `waitlistCount` with live Formspree submission count API
- [ ] Add OG meta tags for social sharing preview
- [ ] Add analytics (Plausible or Fathom — privacy-friendly)
- [ ] Connect to real domain (snaptest.app or similar)
- [ ] Add privacy policy page (linked in footer)
- [ ] Animate hero headline on load
- [ ] A/B test headline copy
