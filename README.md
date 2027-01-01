# LocalVoice Website

Minimalist static landing page for **LocalVoice** hosted on GitHub Pages at **https://localvoice.app/** (configured via `CNAME`).

## Routes

- `https://localvoice.app/` — Home & Feedback/Support (`index.html`)
- `https://localvoice.app/pro/` — LocalVoice Pro (`pro/index.html`)
- `https://localvoice.app/byok/` — BYOK Quick Setup Guide for OpenAI, DeepSeek, OpenRouter & Local Ollama (`byok/index.html`)
- `https://localvoice.app/privacy/` — Privacy Policy (`privacy/index.html`)
- `https://localvoice.app/licenses/` — Open-Source Compliance & GNU LGPLv3 Qt 6 DLL Replacement Guide (`licenses/index.html`)

## Deploying to GitHub Pages

1. Push this repository to GitHub (`main` branch).
2. In your repository **Settings → Pages**, set **Source** to **Deploy from a branch** (`main` / `/ (root)`) with custom domain `localvoice.app` (`CNAME`) and HTTPS enforced.
3. Update the placeholder checkout URL in `pro/index.html` (`https://example.com/checkout`) once the payment store is live.
