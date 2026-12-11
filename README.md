# sgkslabs.in

Static landing site for SGKS Labs, showcasing nine mobile apps:
**CalorieLogger**, **AutoPulse**, **ExpenseDiary**, **CoinVault**,
**WealthPulse**, **Everything I Own**, **Salary Tracker**, **UnHook**, and
**REC FLOW**.

Plain HTML/CSS/JS — no build step, no framework, no dependencies.

Live at https://www.sgkslabs.in · Repo: https://github.com/sgkslabs/website

## Structure

```
.
├── index.html                  # single-page site (app cards, about, contact)
├── styles.css
├── script.js                   # footer year + YouTube demo modal
├── assets/
│   ├── favicon.svg
│   ├── og-image.png            # 1200×630 link-preview image (WhatsApp, X, LinkedIn…)
│   └── logos/                  # one 512×512 PNG per app
│       ├── calorielogger.png
│       ├── autopulse.png
│       ├── expensediary.png
│       ├── coinvault.png
│       ├── wealthpulse.png
│       ├── everythingiown.png
│       ├── salarytracker.png
│       ├── unhook.png
│       └── recflow.png
├── policies/                   # per-app privacy policies (+ CalorieLogger usage policy)
├── app-ads.txt                 # AdMob publisher verification
├── robots.txt
├── sitemap.xml
├── CNAME                       # custom domain for GitHub Pages
├── .nojekyll                   # tells GitHub Pages to skip Jekyll processing
└── .github/workflows/deploy.yml
```

## Deploying

Every push to `main` redeploys automatically via the GitHub Actions workflow
in `.github/workflows/deploy.yml` (Settings → Pages → Source → GitHub
Actions). No manual `gh-pages` branch step is needed.

The site is served on `www.sgkslabs.in`; the apex `sgkslabs.in` redirects to
it. DNS for the apex points at GitHub Pages:

| Type  | Host | Value                |
|-------|------|----------------------|
| A     | @    | 185.199.108.153      |
| A     | @    | 185.199.109.153      |
| A     | @    | 185.199.110.153      |
| A     | @    | 185.199.111.153      |
| CNAME | www  | `sgkslabs.github.io` |

## Updating content

- **Add an app**: copy an `<article class="app-card">` block in `index.html`,
  add its logo to `assets/logos/`, add a policy page under `policies/`, and
  update the app list in the `<meta name="description">` / `og:description`
  tags and the "apps shipped" count in the hero.
- **Store links**: each card's `.app-downloads` block holds the Google Play
  and iPhone buttons. A not-yet-live store is a
  `<span class="btn btn-store btn-store-disabled">` — swap it for an
  `<a class="btn btn-store" href="…">` when the listing goes live.
- **Demo videos**: set `data-video-id` on the card's `.btn-video` button to
  the YouTube video ID.
- **Policy changes**: update the `Last updated: Month D, YYYY` line at the top
  of the policy page.
- **Swap a logo**: replace the PNG in `assets/logos/` (square, ~512×512, same
  filename). If the app set changes, regenerate `assets/og-image.png`.
