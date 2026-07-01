# How AI Works — Plain-English AI for Business Owners

A 20-part, jargon-free guide that explains AI to business owners who want to build their own AI tools — every concept compared to **working on a car** or **renovating a house**. The goal isn't to sell a premade app; it's to help owners understand AI well enough to build the right tool for their business, with hands-on education and guidance.

**Live site:** _https://seed0001.github.io/how-ai-works_ (once GitHub Pages is enabled — see below)

## Structure
- `index.html` — the hub, with all 20 lessons grouped into 4 parts
- **The Basics:** what-is-ai, ai-model, machine-learning, neural-networks, large-language-models
- **How It's Built:** data, training, parameters, tokens, compute-gpus
- **How It Works:** prompts, context-window, inference, hallucinations, fine-tuning
- **Going Further:** memory-rag, tools, ai-agents, ai-safety, local-vs-cloud
- `work-with-me.html` — education & guidance services (learn / guide / build together)

## Tech
Plain HTML + CSS + a little JavaScript. No build step, no dependencies. Fonts from Google Fonts; everything else is local.

- `css/styles.css` — all styling
- `js/main.js` — mobile nav, active links, scroll animations
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Deploy to GitHub Pages
1. Push these files to the `main` branch of `seed0001/how-ai-works`.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / root**.
3. Wait a minute, then visit `https://seed0001.github.io/how-ai-works`.

Created by Travis Bollenbach.
