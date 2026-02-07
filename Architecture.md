# Architecture

Technical architecture and design decisions for the portfolio site.

## Component Structure

```
App.tsx
├── Navbar.tsx          # Fixed nav, scroll detection, mobile hamburger
├── Hero.tsx            # Dark-themed landing, social links
├── About.tsx           # 4 skill groups, stats counters
├── Projects.tsx        # Search, category filter, 22 project cards
├── Donation.tsx        # Stripe, BTC, ETH with clipboard copy
├── Contact.tsx         # EmailJS form with Snackbar notifications
└── Footer.tsx          # Links, social icons, copyright
```

## Data Flow

All project data lives in `src/utils/constants.ts` as typed arrays. Components import and render this data. There is no backend, API calls, or database — the site is entirely static except for the EmailJS contact form.

```
constants.ts
  ├── PROJECTS[]     → Projects.tsx (filtered/sorted)
  ├── SOCIAL_LINKS[] → Hero.tsx, Footer.tsx
  ├── CONTACT_INFO[] → Contact.tsx
  └── NAV_ITEMS[]    → Navbar.tsx
```

## Type System

All data structures are typed in `src/types/index.ts`:

| Interface | Properties |
|-----------|-----------|
| `Project` | id, title, description, technologies[], githubUrl, liveUrl?, category, features[] |
| `SocialLink` | icon, url, label |
| `ContactInfo` | icon, label, value, url, color |

## Styling Architecture

### Tailwind CSS Configuration

The `tailwind.config.js` defines two custom color scales:

- **`primary`** — Blue tones (50-900) for accent elements
- **`surface`** — Slate tones (50-950) for backgrounds, text, borders

### CSS Layers

The `index.css` uses three Tailwind layers:

| Layer | Purpose |
|-------|---------|
| `@layer base` | HTML defaults, smooth scroll, body font |
| `@layer components` | `.btn`, `.section-title`, `.container`, `.loading-screen` |
| `@layer utilities` | `.text-gradient`, `.line-clamp-2`, `.line-clamp-3` |

### Design Token Summary

| Token | Value | Usage |
|-------|-------|-------|
| Font | Inter 300-800 | All text |
| Radius | `rounded-lg` (8px), `rounded-xl` (12px) | Cards, buttons |
| Max width | `max-w-6xl` (72rem) | Container |
| Section padding | `py-24` | Vertical rhythm |

## Animation Strategy

Framer Motion is used for:

1. **Page load** — Hero text staggers in with 0.1s delays
2. **Scroll reveal** — Sections fade up with `whileInView`
3. **Loading screen** — Simple opacity fade

No floating/bouncing animations or decorative motion. Animations serve to establish visual hierarchy on scroll.

## Email Integration

Contact form uses EmailJS (client-side):

1. EmailJS SDK initialized on component mount
2. Form validates name, email (regex), message
3. Sends via `emailjs.send()` with service/template IDs
4. Shows success/error via Snackbar component

No backend server needed. Credentials are public keys (not secrets) per EmailJS design.

## Build & Deploy

```
npm run build → react-scripts build → build/
npm run deploy → gh-pages -d build → GitHub Pages
```

The site is hosted at `davidagustin.github.io` via the `gh-pages` branch.

## Performance

The production bundle after gzip:
- JS: ~93 KB
- CSS: ~5 KB

Key optimizations:
- No per-project icon imports (removed ~30 unused icons)
- Minimal dependencies (React, Framer Motion, EmailJS, react-icons)
- Static data, no runtime API calls
- Tailwind CSS purges unused styles
