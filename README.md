# Express Clinical Lab — Marketing Website

Bilingual (ES/EN) static marketing site for Express Clinical Lab, Guayama, Puerto Rico.

## Stack

- Vite + React 18 + TypeScript
- Tailwind CSS v3 with custom brand theme
- Framer Motion for animations
- react-router-dom v6 — `/es/*` and `/en/*` routes
- react-i18next — translation files in `src/locales/`
- qrcode.react — Jerry Rivera vCard QR code
- react-helmet-async — per-page SEO meta tags
- lucide-react — icons

## Setup

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # production build → dist/
npm run preview   # preview the production build
```

## Deploy to Vercel

1. Push this repo to GitHub
2. Import the repo at vercel.com
3. Framework: Vite (auto-detected)
4. No environment variables needed
5. `vercel.json` handles SPA fallback routing

## Updating content

### Text copy
Edit `src/locales/es/common.json` (Spanish) and `src/locales/en/common.json` (English).

### Logo
Replace `src/assets/logo.png` with updated file (same name).

### Hours of operation
Update `loc1Hours` / `loc2Hours` in both translation files.

### Client logos
Replace placeholder strings in the `clients` array with `<img>` tags once files are available.

### Real photography
Replace Unsplash URLs with production photos.

### Appointment booking (future)
Embed NexHealth widget or add a `/citas` route.

### Results portal (future)
Add a MisResultados.com link in nav and footer.

## What's still placeholder

| Item | Where to update |
|------|----------------|
| Hours of operation | `src/locales/*/common.json` → `loc1Hours`, `loc2Hours` |
| Real facility photos | Replace Unsplash URLs in page components |
| Client logo image files | `clients` arrays in Home.tsx / ForBusinesses.tsx |
| Social media URLs | Footer.tsx — Facebook and Instagram hrefs |
| Contact form endpoint | Contact.tsx `handleSubmit` (add Formspree or Web3Forms) |

## Routing

| Spanish | English |
|---------|---------|
| `/es/` | `/en/` |
| `/es/servicios` | `/en/servicios` |
| `/es/empresas` | `/en/empresas` |
| `/es/ubicaciones` | `/en/ubicaciones` |
| `/es/nosotros` | `/en/nosotros` |
| `/es/contacto` | `/en/contacto` |
| `/es/privacidad` | `/en/privacidad` |

Language preference persists in `localStorage` key `lang`.
