# drdzlabs.com — the site

The public front door of DangerZoneLabs. One static HTML file, hosted free on GitHub Pages, served at
https://drdzlabs.com. Built and shipped in one evening, 2026-09-09, by Zero + 002. This README is the
canonical doc: what it is, how it's wired, how to change it, how to fix it. Read it before touching anything.

Zero's brief, verbatim: "all I really want in the website is maybe shit that directs to our socials and maybe
an embedded Twitch stream with the ability for people to subscribe. Pretty minimalist." Then: "Imagine you are
the most futuristic tech AI computer imaginable, and then you have this human-facing web interface portal."

---

## 1. Where everything lives

| Thing | Where |
|---|---|
| Source of truth | GitHub repo **`zer0-drdz/drdzlabs-site`** (public, branch `main`) — https://github.com/zer0-drdz/drdzlabs-site |
| Working copy on win002 | `C:\Users\jwood\Documents\CC\drdzlabs-site\` (this folder; a normal git clone, `origin` = the repo above) |
| Working copy on the Mac | none yet — `git clone https://github.com/zer0-drdz/drdzlabs-site.git` when needed |
| Live site | https://drdzlabs.com (also https://www.drdzlabs.com → same) |
| GitHub's own URL | https://zer0-drdz.github.io/drdzlabs-site/ → 301 to drdzlabs.com |
| Board row | `~/.claude/stream/BACKLOG.md` → **KIT-23** |

Files in the repo:

- `index.html` — the whole site. HTML + CSS + JS in one file, no build step, no framework.
- `assets/drdangVIP.png` — the tier-3 sub emote (the gold "Z VIP" DZL casino chip), served locally so the site
  keeps its face if the emote is ever re-uploaded on Twitch.
- `CNAME` — contains `drdzlabs.com`. GitHub Pages reads this to bind the custom domain. **Do not delete or rename.**
- `.nojekyll` — tells Pages to serve files as-is (no Jekyll processing).
- `README.md` — this.

## 2. How the pipe works

```
edit index.html  →  git commit  →  git push origin main
                                          ↓
                          GitHub Pages builds from main / (root)   (~1 minute)
                                          ↓
                    https://zer0-drdz.github.io/drdzlabs-site/  →  301  →  https://drdzlabs.com
                                          ↑
        DNS at Squarespace Domains: drdzlabs.com A → GitHub's four IPs · www CNAME → zer0-drdz.github.io
```

**Hosting:** GitHub Pages, "Deploy from a branch," branch `main`, folder `/ (root)`. Custom domain
`drdzlabs.com`, **Enforce HTTPS on**. Certificate is issued and renewed by GitHub. Cost: $0.

**Domain:** `drdzlabs.com` is registered at **Squarespace Domains** (Squarespace Domains II LLC; it came with
the Google Workspace signup on 2026-03-10 and moved to Squarespace when Google Domains did). Registered
2026-03-10, **expires 2027-03-10**, transfer-locked. Renewal is the only recurring cost of the whole site.
Manage it at account.squarespace.com → Domains → drdzlabs.com. Nameservers are Google Cloud DNS
(`ns-cloud-b1..b4.googledomains.com`); the DNS records are edited in Squarespace's DNS panel.

**DNS records (as cut over by Zero, 2026-09-09):**

| Type | Host | Value | Purpose |
|---|---|---|---|
| A | @ | 185.199.108.153 | GitHub Pages |
| A | @ | 185.199.109.153 | GitHub Pages |
| A | @ | 185.199.110.153 | GitHub Pages |
| A | @ | 185.199.111.153 | GitHub Pages |
| CNAME | www | zer0-drdz.github.io | www → GitHub Pages |
| MX | @ | 1 smtp.google.com | **email — never touch** |
| TXT | @ | v=spf1 include:_spf.google.com ~all | **email — never touch** |

**Email** (`zer0@drdzlabs.com`) is Google Workspace and has nothing to do with the site. The site change did
not touch MX or TXT. If email ever breaks, that's a Workspace billing problem, not a DNS problem.

**GitHub account:** `zer0-drdz`, notifications to `zer0@drdzlabs.com`. It is a username + password account
with two-factor; it is **not** linked to Google sign-in. win002's Git Credential Manager holds the login (no
prompt on push). The Mac has `gh` signed in and a classic token named "Mac-Air" (both since March/April 2026).

## 3. How to change the site

1. Edit `index.html`. Everything that is a fact or a link lives in the **CONFIG block** at the top of the
   `<script>`:
   - `CHANNEL` — the Twitch login (`drdangerzone`). Drives the player, Subscribe, and the HUD channel readout.
   - `SINCE` — the "On Twitch since October 2011" footer line. Source: Twitch Helix `users.created_at` = 2011-10-21.
   - `CODE` — the code line under the wordmark (`021002`, Zero's, verbatim). A `/` anywhere in it renders as a
     dim divider. Zeros render dim, other digits bright.
   - `DISCORD` — the invite URL for "Join the Community" (`https://discord.gg/gQPdDVF4JF`, never-expire,
     resolves to "DangerZone Laboratories"). Empty string = button not rendered.
   - `ELSEWHERE` — the chip row. One object per link: `label` (descriptive, never the platform name), `platform`
     (hover title + aria-label only), `color` (brand hex for the tint + dot; TikTok also has `color2`), `url`.
     **Empty `url` = chip not rendered.** Add a row to add a link.
   - `PARENTS` — every hostname allowed to embed the Twitch player. Contains drdzlabs.com, www, the github.io
     fallback, localhost, 127.0.0.1. **Add any new host here or the player shows a blank/parent error.**
2. Preview locally (optional): from `C:\Users\jwood\Documents\CC\Twitch`, `preview_start` → `drdzlabs-site`
   (python `http.server` on port **8023**, registered in `~/.claude/registry.json`; stop it when done).
3. Commit and push:
   ```bash
   cd "C:\Users\jwood\Documents\CC\drdzlabs-site" && git add -A && git commit -m "what changed" && git push origin main
   ```
4. Wait ~1 minute. Hard-refresh https://drdzlabs.com. Pages caches aggressively; add `?v=N` if you need to be sure.

Design laws from Zero (2026-09-09), so nobody re-litigates them:
- **No "100 days," no run counter, no countdown-to-an-end.** The run is his private tracking, not the story.
  The goal is open-ended. The channel-creation date is the anchor instead.
- **No "one"** ("one person, one AI") — he is Zero, not one yet.
- **No platform names as labels.** Descriptive labels ("Short Clips"), platform in the hover title only.
  Brand colors on the chips are fine.
- **Buttons:** "Subscribe Now" flanked by the drdangVIP chip on both sides; "Join the Community" (Discord).
  "Watch the stream" was removed as a duplicate of the LIVE NOW chip.
- **The code line and the timer are not explained on the page.** They stay as they are.
- **"The stream continues…"** is the Lab Log end card; it sits under the chips in the card's gold ramp.
- Keep it simple; the top of the page (boot line → wordmark → code + timer → feed) stays uncluttered.

## 4. What the page does at runtime (so you can reason about breakage)

Top to bottom:

1. **Boot line** — types `> welcome to the DangerZone` with a blinking block cursor. Flavor only.
2. **Wordmark** — `DangerZoneLabs`, Inter 800, gold gradient text. (Descender clipping was fixed with
   `line-height:1.06` + bottom padding — don't tighten it again.)
3. **Code + timer row** — `021002` (JetBrains Mono, zeros dim) beside the timer. The timer is
   **days:hh:mm:ss.hh until 2100-01-01 00:00 Pacific** (= 2100-01-01T08:00Z), days as the top unit, no years,
   no labels, hundredths, updated every animation frame. No network, pure arithmetic on the visitor's clock.
4. **HUD frame** — glass card with gold corner brackets. Readout bar: `CHANNEL drdangerzone` · `FEED LIVE/OFFLINE`
   · `SAN FRANCISCO hh:mm:ss` (Intl clock in America/Los_Angeles, ticks every second).
   - **Feed status is real**, not hardcoded: it listens to Twitch's embed API events (`ONLINE`, `OFFLINE`,
     `PLAYING`). Until an event fires it shows `—`.
5. **The player** — Twitch's interactive embed (`https://player.twitch.tv/js/embed/v1.js`), muted autoplay,
   sized to the card, `parent` = `PARENTS`. If that script is blocked (ad blockers do this) the page falls back
   to a plain `player.twitch.tv` iframe — video still works, status readout stays `—`.
6. **Buttons** — Subscribe Now → `twitch.tv/subs/drdangerzone`; Join the Community → the Discord invite.
7. **Chips** — LIVE NOW (Twitch) · Episodes and Lab Logs (YouTube @DangerZoneLabs) · Short Clips
   (TikTok @dangerzonelabs) · Professional Profile (LinkedIn /in/jwoodblack). Tinted via CSS `color-mix`.
8. **"The stream continues…"** — Bahnschrift, gold ramp `#FFECB2→#F0C878→#CD9B46`, same as the Lab Log card.
9. **Footer** — Interface 002 · DrDangerZone · On Twitch since October 2011 · San Francisco · zer0@drdzlabs.com.

External dependencies (each fails soft):
- Google Fonts (Inter, JetBrains Mono) → system fonts if blocked.
- Twitch player script → plain iframe if blocked.
- Nothing else. No analytics, no trackers, no cookies, no backend.

Theme: gold-on-black to match the stream overlays (`#ffd97a` gold, `#ffb52e` amber, `#07070a` ground), fine
grid + breathing radial glow, glass surfaces. Motion is opacity/transform only and honors `prefers-reduced-motion`.

## 5. Troubleshooting

**Site shows Squarespace's "Coming Soon" page.**
Either a DNS cache (fine, wait) or the Squarespace parking records came back. Ask the authoritative server,
not your ISP:
```bash
nslookup -type=A drdzlabs.com ns-cloud-b1.googledomains.com
```
Should return the four `185.199.108–111.153` addresses. If it returns `198.185.159.x` / `198.49.23.x`,
someone restored the defaults (Squarespace's panel offers this; decline it). Re-enter the records from §2.

**GitHub 404 page at drdzlabs.com.**
Pages is off, the `CNAME` file is missing/changed, or the custom domain was cleared. Repo → Settings → Pages:
Source = Deploy from a branch, `main` / root; Custom domain = `drdzlabs.com`. Make sure the repo still has
`CNAME` containing exactly `drdzlabs.com`.

**Certificate error / "not secure".**
Enforce HTTPS got unticked or the DNS check is failing. Fix DNS first (above), wait for the check to go
green, then tick Enforce HTTPS. A fresh certificate can take up to an hour.

**Twitch player is blank or says the parent is invalid.**
The page is being served from a hostname that isn't in `PARENTS`. Add it, push. (New domain, a staging host,
a different port — all need to be listed.)

**Feed readout stuck at "—" while the video plays.**
The embed script was blocked and the iframe fallback kicked in. Cosmetic. Nothing to fix.

**Timer looks wrong.**
It's anchored to Pacific time and computed from the visitor's device clock. A wrong device clock = wrong timer.

**Chips have no color / plain gold border.**
Old browser without `color-mix`. Falls back gracefully. Nothing to fix.

**Push fails / asks for a login.**
win002: Git Credential Manager normally has it; if it prompts, complete the GitHub sign-in in the browser
as `zer0-drdz` (password + 2FA; **not** Google sign-in — the account was never linked to Google). Password
reset goes to `zer0@drdzlabs.com`. The Mac is an alternative: it has `gh` signed in.

**Email stopped working after a DNS edit.**
Someone touched MX or TXT. Restore them from the table in §2 (and the snapshot in §6). Then check Workspace
billing — that is the more likely cause of email trouble than DNS.

**Everything is fine but the change isn't showing.**
Pages cache. Hard-refresh, or open `https://drdzlabs.com/?v=<anything>`.

Quick verification from any shell:
```bash
curl -sI https://drdzlabs.com | head -3
```
Expect `HTTP/2 200` and `server: GitHub.com`.

## 6. DNS snapshot BEFORE the GitHub cutover (read live via 8.8.8.8, 2026-09-09 ~18:30 PT) — the rollback record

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

## 7. Short history

Built 2026-09-09, evening, in one session, because the MITAS Founder Co-working application (Goodwin,
2026-09-10) needed a Website field and drdzlabs.com had been a Squarespace "Coming Soon" page since March.

- v1 — minimal: wordmark, run counter, Twitch iframe, buttons, socials. Rejected: "get rid of all the 100 shit."
- v2/v3 — futuristic portal skin, HUD frame, real feed status, "On Twitch since 2011" from Helix.
- v3.1–3.2 — all four socials filled (TikTok handle from TikTok's own emails; LinkedIn from Zero).
- v3.3 — brand-colored chips, "The stream continues…", first 2100 countdown.
- v3.4–3.5 — lede replaced by `021002`; timer as `days:hh:mm:ss.hh`; since-line to footer; Subscribe Now;
  "Watch the stream" removed; Discord slot added.
- v3.6–3.7 — Discord invite live; Subscribe Now flanked by the drdangVIP chip.
- Repo pushed 18:14 PT; Pages + custom domain + HTTPS by Zero; DNS cut over at Squarespace by Zero; verified
  live from outside ~18:45 PT. Cost: $0.

Future direction Zero raised (not built): a second feed (the 002 stream) and a viewer-selectable multi-camera
grid. Page side = a `FEEDS` array + a toggle; the real cost is rig-side (one encode + upload per live channel).
