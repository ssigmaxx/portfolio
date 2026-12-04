# abhishekbhardwaj.de

Static portfolio: plain HTML/CSS, no build step. The site lives in `public/`; edit `public/index.html`, push, done.
Cloudflare deploys it with `npx wrangler deploy` using `wrangler.jsonc`.

## Deploy (Cloudflare Pages)
1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick this repo.
2. Framework preset: None. Build command: empty. Output directory: `/`.
3. After the first deploy: project → Custom domains → add `abhishekbhardwaj.de` and `www.abhishekbhardwaj.de`.
4. DNS: easiest is moving the domain's nameservers to Cloudflare (it shows you two; set them at your registrar).
   Otherwise add at your registrar: `CNAME www → <project>.pages.dev`, and for the apex use ALIAS/ANAME if offered.

## Deploy (Netlify)
1. Add new site → Import from Git → this repo. No build command, publish directory `public`.
2. Domain management → add `abhishekbhardwaj.de`; Netlify shows the DNS records
   (apex `A 75.2.60.5`, `CNAME www → <site>.netlify.app`) or its nameservers. HTTPS is automatic.

.de domains need valid nameservers before they resolve; DNS changes can take up to a few hours.

## Deploy (Vercel)
1. Add New → Project → import this repo. Framework preset: Other, no build command, output directory `public`.
2. Settings → Domains → add `abhishekbhardwaj.de` and `www.abhishekbhardwaj.de`, then add the DNS records Vercel shows
   (typically apex `A 76.76.21.21`, `CNAME www → cname.vercel-dns.com`).
3. Security headers are configured in `vercel.json` (the `_headers` file is for Cloudflare/Netlify).
