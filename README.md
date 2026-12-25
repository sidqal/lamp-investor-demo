# Lamp Design System + Investor Demo v1.1

Static, investor-facing React/Vite application built on Microsoft Fluent UI React v9. **No backend, login or live market data.** The blue/amber logo is AI-generated. All financial values are illustrative and not investment advice.

## Build validation
TypeScript source checking passed in the authoring environment; a complete Vite production bundle could not be verified because the isolated environment did not finish downloading dependencies. Run `npm install` and `npm run build` before deploying.

## Run locally
```bash
npm install
npm run dev
npm run build
```

## Deploy free to Cloudflare Pages (recommended)
1. Create a GitHub repository, commit these files, and push to GitHub.
2. In Cloudflare dashboard choose Workers & Pages > Create > Pages > connect Git repository (dashboard wording may change).
3. Set framework Vite, build command `npm run build`, output directory `dist`, root directory `/`.
4. Deploy. Cloudflare provides a `*.pages.dev` URL.
5. In Pages project > Custom domains, add `demo.yourdomain.com`.
6. If your DNS stays at GoDaddy, follow the Cloudflare-provided verification/CNAME instructions in GoDaddy DNS. Do not modify MX records or the main site's A records. For apex/root domain, Cloudflare may require nameserver changes; a subdomain is safer.

## Netlify alternative
Import the repository; build command `npm run build`, publish `dist`. `netlify.toml` and `public/_redirects` are included. Add a custom domain in Netlify, then create the DNS record it specifies at your DNS provider.

## Deploy to existing static hosting
Run `npm run build` and upload **contents of `dist/`** to the web root (e.g., `public_html` for a subdomain). Configure SPA fallback to `/index.html` for client-side routes if you add them later.

## Investor demo precautions
- Publish only sample data. Never embed private credentials or proprietary investor materials in static assets.
- Site is public by default. For private investor review, use a provider's access controls or an authenticated gateway; an unlisted URL is not protection.
- Review logo/branding, responsive design, accessibility and all disclaimers before sharing.
- Generated logo is a draft, not a trademark clearance or vector master.

## Included
- `src/`: responsive static demo pages and interaction logic.
- `docs/`: five LDS v1.1 standards including hover/pin navigation.
- `public/lamp-logo.png`: generated brand icon.
- `.github/copilot-instructions.md`: persistent Copilot instructions.
- `netlify.toml` and `public/_redirects`: static hosting configuration.

Visual in this file was generated with Microsoft Copilot.
