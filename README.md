# brabbletc.com

Marketing site for Brabble Trading Corporation — AI-native workflow customization and implementation.

Static single-page site. Plain HTML/CSS + a small inline script (mobile nav + ECCP-OS email gate), no build step. Mobile-first responsive. Design: codex system (typeui).

All three product cards (ECCP-OS, vDeal, TreeCodex) use inline logo panels — no screenshot assets. The ECCP-OS card is gated: clicking it asks for an email, fires a `mailto:hello@brabbletc.com`, then opens the live demo (remembered via localStorage on return visits).

## Deploy
GitHub Pages from `main` / root. Custom domain `brabbletc.com` via `CNAME` (DNS on Cloudflare).

## Local preview
```bash
python3 -m http.server 8000
```
