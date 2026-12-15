# muhammadsajid.online

Personal site for Muhammad Sajid — Local SEO & Google Business Profile specialist.
Static single-page site, no build step.

## Pipeline: GitHub → Cloudflare Pages → muhammadsajid.online

1. Create the GitHub repo `muhammadsajid-online` (private, empty — no README/.gitignore).
2. Push these files to the `main` branch.
3. In Cloudflare dashboard: Workers & Pages → Create → Pages → Connect to Git → pick `muhammadsajid-online`.
4. Build settings (exact):
   - Framework preset: **None**
   - Build command: **(leave empty)**
   - Build output directory: **/** (root)
   - Root directory: **(leave empty)**
5. Deploy, then in the Pages project: Custom domains → add `muhammadsajid.online` and `www.muhammadsajid.online`.
6. Every push to `main` after that auto-deploys.

Email is separate and already live: hello@muhammadsajid.online forwards via Cloudflare Email Routing. Do not remove the MX/SPF/DKIM records when attaching the custom domain.

## Files
- `index.html` — the whole site
- `_headers` — security + cache headers for Cloudflare Pages
- `robots.txt`, `sitemap.xml` — SEO basics
- `wrangler.toml` — Pages config (output dir = root)
