# Plan: Kamran Zaman — Portfolio Website

## Approach
Build one static page with plain HTML, CSS and JavaScript. No framework, no build step.
Host it for free so the link is live and easy to share.

## Files and what goes in each one

| File | What it contains |
| --- | --- |
| `public/index.html` | All sections: header, hero, marquee, work, services, why me, process, contact, footer, floating WhatsApp button, small inline script for the year and header border |
| `public/styles.css` | All styles. Colours, fonts and radius are CSS variables at the top of the file |
| `public/assets/vestra-shot.png` | Screenshot of the live Vestra Garments Store site, used in the Work card |
| `src/worker.js` | Tiny server that returns the files in `public/` for Freebuff Sites |
| `deploy.json` | Freebuff Sites manifest: entrypoint, compatibility date, module list, assets folder |
| `CLAUDE.md` | Project rules for the AI coding agent |
| `specs/website-spec.md` | What to build and the acceptance criteria |
| `specs/plan.md` | This file: how to build it |
| `specs/tasks.md` | Small, numbered tasks |
| `README.md` | What the project is, how to run it, how to deploy it |
| `.gitignore` | Files Git must never save (secrets, junk, local tool files) |

## Steps
1. Write the spec and acceptance criteria (`specs/website-spec.md`).
2. Make the file structure and put the Vestra screenshot in `public/assets/`.
3. Build the page section by section: header + hero, marquee, work, services, why me, process, contact, footer.
4. Add the small script: current year in the footer, header border on scroll.
5. Add responsive styles for 360px, 768px and 1280px. Check each width in the browser.
6. Add the page title, meta description, favicon, image alt text, `loading="lazy"`.
7. Write the README and `.gitignore`.
8. Deploy the site and check the live link on a phone.
9. Put the code on GitHub with clear commit messages and add the live link to the repository.

## Decisions
- **Host:** Freebuff Sites (free, clean link, no DNS setup). Vercel also works with Root Directory set to `public`.
- **No booking form:** a WhatsApp button is simpler and is what local customers already use.
- **Real content only:** no fake reviews or fake numbers.

## Difference from the student guide
The guide keeps `index.html` in the main folder for Vercel. Here the page lives in `public/` because Freebuff Sites serves that folder. The guide's Git and GitHub steps were skipped during the first build because the site was deployed straight from the build tool. That is fixed now: the project has Git history and a public GitHub repository.
