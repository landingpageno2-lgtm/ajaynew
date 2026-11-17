# Toss King Ajay — Telegram Landing Page

A single, mobile-first landing page for the official **Toss King Ajay** Telegram channel. It shows the brand, social-proof stats and channel highlights, along with a 15-second countdown that sends visitors to the Telegram channel automatically. Several join buttons let them go straight there.

## Technologies

- Plain HTML with no build step
- Tailwind CSS (Play CDN), Font Awesome 6 and Google Fonts (Outfit, Rajdhani)
- A small inline script that runs the countdown and redirect
- Hosted on Netlify (`netlify.toml` publishes the repository root)

## Run locally

Open `index.html` in a browser, or run:

```bash
netlify dev --port 8889
```

## Customizing

- **Telegram link:** update `targetTelegramUrl` in the script and the three `href="https://t.me/..."` links.
- **Countdown length:** change `totalSeconds` in the script, plus the `15` placeholders in the markup.
