# drdzlabs.com — the site

Zero's brief (2026-09-09, verbatim): "all I really want in the website is maybe shit that directs to our
socials and maybe an embedded Twitch stream with the ability for people to subscribe. Pretty minimalist."

Amendments (Zero, same evening, v2): NO "100 days" anywhere — the run counter is his private tracking, not
the story; the goal is open-ended, so nothing on the page signals a countdown. Anchor on when the channel
was made instead (Helix `created_at` 2011-10-21 → "On Twitch since October 2011"). Everything centered,
"new-era AI tech" glossy. Buttons say "Subscribe to the stream" / "Watch the stream" (still redirect to
Twitch). The socials row uses descriptive labels ("The live stream", "Short clips"), not platform names;
the platform lives in the hover title / aria-label. Facebook dropped.

v3.1 (same evening): footer name is the Twitch handle exactly, `DrDangerZone`. TikTok = @dangerzonelabs
(receipt: TikTok's own emails to zer0@ address him as "dangerzonelabs"). LinkedIn = linkedin.com/in/jwoodblack (Zero, in chat). All four socials filled.
Lede is "One person, one AI, always on air." — "never goes dark" retired (too literal, and "channel" is wrong
once there is more than one feed). Zero wants the perpetual-broadcast wording workshopped; this line is the
placeholder. Future direction he raised: a second feed (the 002 stream) and a viewer-selectable multi-camera
grid. Page side is a `FEEDS` array + a toggle; the cost is rig-side (one encode + upload per live channel).

v3.3 (same evening): no "one" in the lede (Zero: "I'm zero, and I'm not one yet"). Lede = "Zero on air. 002 at the
controls." Boot line = "> welcome to the DangerZone" (brand phrase). "The stream continues…" (the Lab Log end card,
same gold ramp) sits under the links. Chips are tinted with each platform's brand color (dot + border + hover;
TikTok carries its cyan/pink pair). Countdown to New Year's 2100 (Pacific) above the feed: full calendar years
after the next Jan 1, then exact days/hh:mm:ss to that Jan 1.

## What is here
- `index.html` — the whole site. One file, no build step. Every link and fact lives in the CONFIG block at the
  top of the script (`CHANNEL`, `SINCE`, `ELSEWHERE`, `PARENTS`); an empty `url` means the chip is not
  rendered (no broken links ship). Loads the Inter font from Google Fonts; falls back to system-ui.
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

v3.5 (same evening): top is boot line → wordmark → [021002 | timer] on one row → feed → "Subscribe now". Timer =
days:hh:mm:ss.hh (days is the top unit, no years, no labels, hundredths). "On Twitch since October 2011" moved to
the footer. "Watch the stream" removed (it duplicated the LIVE NOW chip); replaced by "Join the community", a Discord
button. `DISCORD` = https://discord.gg/gQPdDVF4JF (never-expire invite from Zero 09-09; resolves to "DangerZone
Laboratories", verified via the invite API, expires_at null). Chip wording: LIVE NOW · Episodes and Lab Logs · Short Clips · Professional Profile.
Verified at 1280x900: the Subscribe button sits above the fold.

v3.7: "Subscribe Now" is flanked by the drdangVIP sub emote (the gold "Z VIP" DZL casino chip, tier-3 sub emote per
Helix `chat/emotes`), served locally from `assets/drdangVIP.png` (112px source, rendered at 30px) rather than
hotlinked from Twitch's CDN, so the site keeps its face if the emote is ever re-uploaded.

## DNS snapshot BEFORE the GitHub cutover (read live via 8.8.8.8, 2026-09-09 ~18:30 PT) — the rollback record
Squarespace defaults (the parking page; safe to delete, restorable by re-adding these or via the panel's
"reset to defaults" control):
- A     @    198.185.159.144
- A     @    198.185.159.145
- A     @    198.49.23.144
- A     @    198.49.23.145
- CNAME www  ext-sq.squarespace.com
- HTTPS @    (Squarespace-added; present in the panel, not returned by public resolvers)
Keep, never touch (email):
- MX    @    1 smtp.google.com
- TXT   @    v=spf1 include:_spf.google.com ~all
