# AGENTS.md

## Architecture
A static, single-file site. `index.html` holds all of the markup, styles (Tailwind via the Play CDN plus a small `<style>` block) and the countdown/redirect script. There is no build step, framework, backend or database.

## Key files
- `index.html`: the whole landing page.
- `netlify.toml`: publishes the repository root and sets basic security headers.

## Conventions and decisions
- The owner supplied the page as complete HTML. Keep it a plain static page and keep the owner's design and copy unless they ask for changes.
- The Telegram invite URL appears in four places: the `targetTelegramUrl` constant and three anchor `href`s. Keep them in sync.
- The countdown length is `totalSeconds`. The initial `15` values in the markup must match it.
