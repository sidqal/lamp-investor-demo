# Investor preview deployment checklist

1. Run `npm install` and `npm run build`; ensure `dist/` exists.
2. Check all demo pages and sidebar interactions at 360, 768 and 1280px; check light/dark.
3. Push source to a private GitHub repository. Configure Cloudflare Pages with `npm run build` / `dist`.
4. Publish first to a provider preview URL; verify HTTPS and refresh behavior.
5. Add subdomain `demo.example.com` in hosting provider's Custom Domains page.
6. In GoDaddy DNS (if it manages nameservers), add only the provider-requested CNAME/TXT records for `demo`. Avoid overwriting mail records or the live website.
7. Verify HTTPS and DNS. GoDaddy notes propagation may take up to 48 hours.
8. Remove sensitive documents; use access control if review is confidential.
9. Maintain a separate preview branch and record investor feedback; keep real app/backend private.
10. Upgrade hosting only when usage, access controls, team workflow or service requirements demand it.

Sources: https://developers.cloudflare.com/pages/configuration/build-configuration/ ; https://developers.cloudflare.com/pages/platform/limits/ ; https://www.godaddy.com/help/add-a-cname-record-19236 ; https://www.netlify.com/pricing/
