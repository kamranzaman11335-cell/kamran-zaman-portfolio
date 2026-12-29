# Kamran Zaman — Website Designer Portfolio

One-page portfolio for **Kamran Zaman**, a website designer in Karachi, Pakistan. It shows his live work, his services and prices, and makes it easy for a business owner to start a project on WhatsApp.

**Live link:** https://kamran-zaman-portfolio.vercel.app (also on Freebuff: https://kamran-zaman-portfolio-4evmis.freebuff.site)
**Featured work:** [Vestra Garments Store](https://vestra-garments-store-vercel.vercel.app) · [Bijli Alert](https://bijli-alert-one.vercel.app) · [Noor-e-Quran Academy](https://noor-e-quran-academy-rho.vercel.app) · [Nazm Salon & Studio](https://nazm-salon-website.vercel.app)

## What is on the page
- Hero with a clear offer and a WhatsApp button
- Work section with live projects: Vestra Garments Store, Bijli Alert, Noor-e-Quran Academy and Nazm Salon & Studio
- Services (Store, Business, Landing Page, Website Refresh) with a simple hourly rate: $10–15 per hour
- Why work with me, and a simple 4-step process
- Contact on WhatsApp and by call (0347 3027130)
- Floating WhatsApp button on every screen, fully responsive

## Tech used
Plain HTML, CSS and JavaScript. No framework, no build step, no dependencies.

| File | Purpose |
| --- | --- |
| `public/index.html` | The page: all sections and the small inline script |
| `public/styles.css` | All styles; colours and fonts are CSS variables at the top |
| `public/assets/vestra-shot.png` | Screenshot of the live Vestra Garments Store site |
| `src/worker.js` | Tiny server that serves the `public/` folder (Freebuff Sites) |
| `deploy.json` | Freebuff Sites deploy manifest |
| `CLAUDE.md` | Project rules for the AI coding agent |
| `specs/` | Spec, plan and task list (spec-driven development) |

## Run it locally
Open `public/index.html` in a browser. Or serve the folder:

```bash
cd public
python3 -m http.server 8080
# open http://localhost:8080
```

There is nothing to install and nothing to build.

## Deploy
The live site runs on **Freebuff Sites**. `deploy.json` tells it to serve the `public/` folder through `src/worker.js`.
On **Vercel**, import this repo and set Root Directory to `public`; the framework preset is "Other".

## Easy updates
- **Hourly rate:** edit the `.rate-box` block in `public/index.html`.
- **WhatsApp number:** search for `923473027130` in `public/index.html`.
- **New sample project:** add a screenshot to `public/assets/` and copy the Vestra card in the Work section.
- **Colours and fonts:** edit the variables at the top of `public/styles.css`.
