# lefkona.com — company website

Static site for Lefkona, hosted on GitHub Pages from this repository (`lefkona/website`, branch `main`, folder `/`). No build step, no trackers, no third-party requests: fonts are self-hosted.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page (HTML, CSS and a small script for the poplar-grove animation) |
| `favicon.svg` | Logo mark D2: amber square, navy "l", diagonal stripes |
| `fonts/` | Commissioner variable font (Latin, Latin Extended) for text; Archivo 800 (Latin, Latin Extended) for the wordmark. Both SIL Open Font License, see `fonts/OFL-*.txt` |
| `CNAME` | Custom domain for GitHub Pages (`lefkona.com`) |
| `navspaces/index.html` | Navspaces product page, lefkona.com/navspaces/ |
| `navspaces/manual/index.html` | Navspaces user manual, lefkona.com/navspaces/manual/ |
| `navspaces/navspaces.css` | Styles shared by the two Navspaces pages (copied from `index.html`'s fonts, palette, header and footer) |
| `navspaces/images/` | The manual's pictures and the app icon, from lefkona/Navspaces |

Brand palette (logo D v2): navy `#1C1B33`, amber `#FF9E1B`, stripes `#FF9E1B` `#FF6F61` `#F2559A` `#A64AC9` `#5B4BC4`. On light backgrounds the header uses logo D1 (navy label, amber wordmark); the favicon and avatar always use the D2 mark.

## Navspaces pages

The pages under `navspaces/` are plain HTML with no JavaScript, and use root-absolute paths (`/fonts/…`, `/navspaces/…`) so they work at both `/navspaces` and `/navspaces/`.

When the app's user manual changes in [lefkona/Navspaces](https://github.com/lefkona/Navspaces), update the copy here:

1. `navspaces/manual/index.html` holds `docs/08-user-manual.md` word for word; the comment at the top names the commit it was copied from. Copy the changed text and update that commit.
2. `navspaces/images/*.svg` are `docs/images/*.svg` with their `@media (prefers-color-scheme: dark)` block removed, so they always show the light look on this light site. `app-icon.svg` is `Assets/AppIcon.svg`.

## Publishing on GitHub Pages

1. **Verify the domain first** (prevents domain takeover): organization `lefkona` → Settings → Pages → *Add a domain* → `lefkona.com`, then add the TXT record GitHub shows at the DNS provider (Spaceship) and click *Verify*.
2. Repository settings → Pages → Source: *Deploy from a branch*, `main`, `/ (root)`. Custom domain: `lefkona.com`.
3. DNS for `lefkona.com` at Spaceship (remove the parking records first):

   | Type | Name | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | lefkona.github.io |

4. Once the certificate is issued (minutes to a few hours), tick **Enforce HTTPS**.

Other domains (`lefkona.tech`, `lefka.tech`): redirect them to `https://lefkona.com` at the registrar. GitHub Pages serves one custom domain per repository.

## Before going live

- Replace the placeholders in the footer (address, registry court, KRS, NIP, share capital), required on a Polish company's website by art. 206 KSH.
- Set up the `hello@lefkona.com` mailbox, or change the address in `index.html` (3 places).
