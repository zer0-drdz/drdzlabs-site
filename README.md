# drdzlabs.com — the site

Zero's brief (2026-09-09, verbatim): "all I really want in the website is maybe shit that directs to our
socials and maybe an embedded Twitch stream with the ability for people to subscribe. Pretty minimalist."

## What is here
- `index.html` — the whole site. One file, no build step. Every link lives in the `SOCIALS` config at the
  top of the script block; an empty `url` means the link is not rendered (no broken links ship).
- `CNAME` — tells GitHub Pages the custom domain. `.nojekyll` — serve the file as-is.

## Where the domain sits (verified 2026-09-09 via RDAP + DNS)
- Registrar: Squarespace Domains II LLC. Registered 2026-03-10, expires 2027-03-10, transfer-locked.
- Nameservers: ns-cloud-b1..b4.googledomains.com (Google Cloud DNS, managed from the Squarespace Domains dashboard).
- MX -> smtp.google.com: email is Google Workspace (zer0@drdzlabs.com). Untouched by any of this.
- The current "Coming Soon" page is Squarespace's parking page. No Squarespace site subscription exists.

## Hosting plan: GitHub Pages (free, static, custom domain)
1. Zero creates a PUBLIC repo `zer0-drdz/drdzlabs-site` and pushes this folder (push = Zero's action).
2. Repo Settings -> Pages -> Deploy from branch `main` / root. Custom domain: `drdzlabs.com`. Enforce HTTPS
   once the cert issues (can take up to an hour).
3. DNS at the Squarespace Domains dashboard (no KG source; confirm against GitHub's current Pages docs before typing):
   - `A` records for the apex `drdzlabs.com` -> GitHub Pages IPs (four of them, listed in GitHub's docs)
   - `CNAME` `www` -> `zer0-drdz.github.io`
   Remove the Squarespace parking `A`/`CNAME` records for the apex and `www`. Do NOT touch MX, TXT, or anything Google.
4. Twitch embed: the player only loads on hosts listed in `PARENTS` in `index.html`. drdzlabs.com, www,
   the github.io fallback, and localhost are already listed.

## Preview locally
`preview_start` -> `drdzlabs-site` (port 8023, registered in `~/.claude/registry.json`; up only during a preview).
