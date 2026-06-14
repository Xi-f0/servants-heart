# Servant's Heart Mobile Mechanics — site

Conversion-focused one-page site for a local mobile mechanic. Built as the
demo for the Brady Diaz lead, structured to double as a **reusable template**
for any local service business (detailers, cleaners, groomers, etc.).

Single self-contained `index.html` (inline CSS/JS, no build step) + image assets.

## Tech
- Static HTML/CSS/JS — host anywhere (Vercel, Netlify, any static host)
- Lead form: [Web3Forms](https://web3forms.com) (emails submissions, no backend)
- Palette: warm charcoal + cream + leather-tan accent

## Reuse for a new client (clone-and-swap)
1. Copy this folder.
2. Replace `logo.png`, `brady-engine.jpg`, `brady-truck.jpg` with the new
   client's logo + photos (keep the same filenames, or update the `src`s).
3. In `index.html`, update: business name, phone (`tel:` links + display),
   email, service list, service-area towns, reviews/trust stats.
4. Set the form's `access_key` (hidden input) to the client's own Web3Forms key.
5. Update the footer Facebook + Instagram URLs.

## Local preview
```
python -m http.server 5500
```
then open http://localhost:5500

## Deploy
Push to GitHub → import the repo on Vercel → live URL. Every later `git push`
auto-redeploys.
