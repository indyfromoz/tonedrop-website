# ToneDrop — Marketing Website

Landing page for [tonedrop.app](https://tonedrop.app).

Single-page coming soon site with email waitlist capture.

## Stack

- Plain HTML/CSS/JS — no framework, no build step
- [Formspree](https://formspree.io) — waitlist email capture (form ID: `mnjgaked`)
- [Cloudflare Pages](https://pages.cloudflare.com) — hosting + CDN

## Files

```
index.html        Main page
tonedropapp.png   App icon (1024×1024, used as favicon + hero image)
```

## Local Development

Open `index.html` directly in a browser. No build step, no dependencies.

## Deployment

Deployed automatically via Cloudflare Pages on every push to `main`.

To deploy manually: Cloudflare Dashboard → Pages → tonedrop-website → upload assets.

## Updating the Waitlist Form

Formspree dashboard: [formspree.io/forms](https://formspree.io/forms)
Submissions forwarded to: `waitlist@tonedrop.app`

## When the App Launches

- Replace the email form with a real App Store link
- Update the "Coming to the App Store" chip with the badge SVG + link
- Add App Store screenshots to the features section
- Remove the "Coming Soon" nav badge
