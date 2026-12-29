# Spec: Kamran Zaman — Portfolio Website

## Goal
A one-page portfolio that shows who Kamran Zaman is, shows his live work, lists his services and prices, and makes it easy for a shop or small business owner to send a WhatsApp message and start a project.

## Audience
Shopkeepers, small business owners and service businesses in Karachi, Pakistan. Most will open the page on a phone.

## Sections (in this order)
1. Header: brand "Kamran Zaman — Website Designer", nav links (Work, Services, Process, Contact), WhatsApp button; sticky with a border after scroll
2. Hero: eyebrow "Karachi, Pakistan · Available for new projects", headline, one-line intro, 2 buttons ("Start on WhatsApp", "See my work"), phone mockup, 2 feature cards
3. Marquee: store websites, landing pages, business websites, mobile friendly, fast loading, WhatsApp orders
4. Work: Vestra Garments Store card (preview, description, feature list, "Visit live website" button to the Vercel link); Bijli Alert app card ("Open live app" button); Noor-e-Quran Academy card (English + Urdu Quran classes website for Qari Muhammad Yousuf, "Visit live website" button to https://noor-e-quran-academy-rho.vercel.app); Nazm Salon & Studio card (sample salon website in Gulberg, Lahore, 5 pages, English + Urdu, PKR prices, "Visit live website" button to https://nazm-salon-website.vercel.app); + 3 cards ("Your store could be next", "Coming soon" Gym/Fitness, "Coming soon" Restaurant/Cafe)
5. Services: 4 cards (Store Website, Business Website, Landing Page, Website Refresh) with no fixed prices; one hourly-rate box: $10–15 per hour, total depends on the hours the project takes, paid when the work is done, no advance payment; plus a note that domain and hosting are paid by the client
6. Why work with me: mobile first, WhatsApp orders ready, fast and light, clear hours and total before start
7. Process: 4 steps — share details, show a plan, build the site, changes and go live
8. Contact: big WhatsApp button (0347 3027130), Call button (0318 5593973), name and city
9. Footer: brand, © year, "Back to top" link
10. Floating WhatsApp button on every screen

## Design
- Dark background (`#0f1115`), light text, one warm orange accent (`#e8a15d`)
- Fonts: Fraunces (headings) and Inter (body), loaded from Google Fonts
- Smooth scrolling, small hover effects, no heavy animation
- Fully responsive: phone (360px), tablet (768px), laptop (1280px)

## Content rules
- Real name, real city, real WhatsApp number and real live links only
- Sample projects are marked "Sample Project"
- No fake reviews, no fake stats, no fake client names
- Prices in USD, charged per hour ($10–15/hour); no fixed project prices and no advance payment

## Out of scope
- No backend, no database, no contact form that sends email
- No login, no payments, no online shop checkout
- No analytics or tracking scripts

## Acceptance criteria (the site is DONE when...)
- [x] All sections exist and the nav links scroll to them
- [x] It looks good at 360px, 768px and 1280px width
- [x] No errors in the browser console
- [x] Every image has alt text
- [x] Page title and meta description are set
- [x] Every WhatsApp button opens chat with the prefilled message
- [x] "Visit live website" opens the live Vestra Garments Store link
- [x] Noor-e-Quran Academy card links to its live website
- [x] The site is live on the internet and opens on a phone
- [x] The code is on a public GitHub repository with a clear commit history
- [x] The live link is added to the GitHub repository About section
