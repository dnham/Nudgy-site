# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Nudgy is a static landing page for a mobile app that sends humorous screen time reminders. The entire site is a single `index.html` file with inline CSS and JavaScript — no build system, no dependencies, no package manager.

## Development

To develop locally, serve `index.html` with any static file server:

```bash
# Using Python
python3 -m http.server 8000

# Or open directly in browser
open index.html
```

There are no build, lint, or test commands — changes are made directly to `index.html`.

## Architecture

- **Single file:** All markup and styles live in `index.html`; images are in `img/`
- **No frameworks:** Pure HTML5 and vanilla CSS, no JavaScript
- **Dark theme:** Deep indigo background (#140d26) with amber (#f59e0b) and violet (#8b7cf0) accents, matching the App Store screenshots
- **Responsive:** Grid layout with a breakpoint at 760px

## Key Sections in index.html

1. **Hero**: headline, App Store button (`https://apps.apple.com/app/id6759178031`), lock-screen screenshot
2. **Example nudges**: four real messages
3. **Dashboard**: screenshot and what the projections show
4. **Why not a blocker**: three feature cards
5. **FAQ**: price, supported apps, privacy
6. **Final download button and footer**

The `<head>` carries the Smart App Banner tag, Open Graph and Twitter tags (`img/og.png`) and JSON-LD. Keep the price and free-tier details in the FAQ in step with `support.html` and the app.
