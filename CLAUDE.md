# Project: Kamran Zaman — Portfolio Website

## Tech rules
- Plain HTML, CSS and JavaScript only. No frameworks, no build step.
- Structure: `public/index.html`, `public/styles.css`, `public/assets/` (images), `src/worker.js` (tiny server for Freebuff Sites), `deploy.json` (deploy manifest).
- Why `public/`: the host serves every file inside `public/` as a static asset. Do not move `index.html` out of `public/` without updating `deploy.json`.
- Mobile-first and responsive (must work at 360px, 768px and 1280px).
- Use semantic HTML: header, nav, main, section, footer.
- Every image needs alt text. Keep good colour contrast.
- Keep all colours, fonts and radius in the CSS variables at the top of `public/styles.css`.

## Working rules
- Read `specs/website-spec.md` before you change anything.
- Do ONE task at a time, then stop and tell me what you changed.
- Do not add libraries or new files without asking me first.
- Never put passwords, API keys or secrets in the code. Never commit `.env`.
- Use real content only: name "Kamran Zaman", city Karachi, WhatsApp 0347 3027130, live links that actually open.
- After every change, check the page at 360px, 768px and 1280px width.
