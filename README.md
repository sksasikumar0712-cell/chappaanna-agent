# Kumar Anna AI Project | productwithsasi

A responsive, interactive PDF-style educational guide to building a Tamil personal AI call assistant. This repository contains the guide, not a running call-screening service.

## Preview locally
Open index.html in a browser, or serve the folder using `python3 -m http.server 8000` and open http://localhost:8000. Clipboard access works on localhost or HTTPS; otherwise the guide selects text for manual copying.

## Deploy with GitHub Pages
In Settings → Pages, select Deploy from a branch, main, / (root), and Save. No build step or dependencies are required. Social metadata uses the expected GitHub Pages URL; if deploying on another host, update the absolute og:image and twitter:image URLs in index.html to the deployed cover.png.

## Files
- index.html — nine-stage guide, prompts, diagrams and author branding.
- style.css — responsive and A4 print styles.
- script.js — progress (localStorage), copy controls, navigation, print.
- cover.png — original 1200 × 630 social sharing artwork, no meme imagery.

The voice demo is reported as demonstrated in the supplied project brief. The webhook, backend, Telegram and live telephony integrations are proposed learning steps, not implemented by this static page. Never publish tokens, personal transcripts or recordings.