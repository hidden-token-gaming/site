# site

[hiddentoken.com](https://hiddentoken.com): the Hidden Token Gaming website, built with
[Hugo](https://gohugo.io) and hosted on Cloudflare Pages.

This repo holds everything HTG publishes: the home, games and join pages, the rules
(`content/policy/`), the publisher rules, required notices, privacy policy and terms
(`content/legal/`), and the brand kit (`brand/`). The staff handbook, with the plan, runbooks and
questions for counsel, is private. Playbooks are members-only and live in Discord, not on the site.

## Working on it

Needs Hugo 0.162+.

```bash
TZ=America/Chicago hugo server                         # http://localhost:1313
TZ=America/Chicago hugo --gc --minify --panicOnWarning # what CI builds
npx markdownlint-cli2                         # what the lint workflow runs
```

The brand kit's SVGs and PNGs are generated: change `brand/tools/build.py`, never the files. See
[`brand/README.md`](brand/README.md).

## How it fits together

- **The rules and legal pages** are written to read on GitHub too, so they link to each other with
  relative `.md` paths. `layouts/_markup/render-link.html` resolves those to site pages, and a link
  that doesn't resolve fails the build.
- **The footer** is the "Site footer" block of `content/legal/notices.md`, so the publisher
  notices have one source. The build fails if the block or the Star Citizen notice is missing.
- **Brand colours and mark files** are mounted from `brand/` (`hugo.toml`), so a brand change is
  one PR here. The mark is also published at stable paths (`/brand/htg-mark-noglow.svg`,
  `/brand/htg-mark-mono.svg`, `/brand/htg-mark-auto.svg`, `/brand/png/htg-mark-noglow-32.png`,
  `/brand/png/htg-mark-256.png`) because the hub on hub.hiddentoken.com loads its logo and favicon from the site; the pages
  themselves use the fingerprinted copies. `htg-mark-auto.svg` switches between the full-colour
  and one-colour mark with the viewer's colour scheme, and has its own CSP in `static/_headers`
  so its internal style also applies when it's opened directly.
- **Link previews:** every page has Open Graph and Twitter-card tags (`layouts/baseof.html`). The
  card image is `brand/social/og-image-1200x630.png`, generated like the other brand files, and the
  build fails if it's missing. A page's `description` front matter feeds the preview, falling back
  to the site's.
- **Games:** `data/games.yaml` lists the games in grid order with each one's art source, blurb,
  playbook channel, invite and page. The grid (`layouts/_partials/games-grid.html`) and each game's
  page (`content/games/<page>.md`, laid out by `layouts/games/single.html`) take the name, art and
  invite from there, so a game's invite lives in one place. Art is fetched from Steam at build time
  (`layouts/_partials/game-art.html`). The build fails if a game's page and its entry don't match,
  if a game with a page has no invite, or if art can't be fetched.
- **Events:** `/events` lists the next two weeks from Muster's public calendar
  (`CalendarService/ListUpcoming` on hub.hiddentoken.com, `params.musterCalendar`), read at build
  time with no token (`layouts/_shortcodes/upcoming.html`). That's the weekly anchors from Muster's
  playbooks and the sessions members schedule; the feed carries no member data. Times are US
  Central, so the build runs with `TZ=America/Chicago` (`layouts/_partials/local-time.html` fails
  the build otherwise). A failed read fails the build, so the last good page stays up. CI rebuilds
  every six hours to keep it current.
- **No third-party anything:** no scripts, fonts, analytics or game logos. `static/_headers` sets a
  strict CSP.

## CI and deploys

`site.yml` builds with a checksum-pinned Hugo, checks every internal link and anchor with lychee,
and deploys with Wrangler: `main` to production (also every six hours, for the events page), same-repo PRs to a preview whose URL is in the job
summary. It needs the `CLOUDFLARE_PAGES_TOKEN` secret (Pages edit only) and the
`CLOUDFLARE_ACCOUNT_ID` variable. The Pages project, domain and DNS are OpenTofu in
[`deploy`](https://github.com/hidden-token-gaming/deploy) (`tofu/cloudflare/`). `lint.yml` runs
markdownlint. Dependabot keeps the workflow actions current.

The site is moving to the maintainer's GitLab with HTG's other repositories. `.gitlab-ci.yml`
runs the same checks there: `markdown`, `functions` (the join page's headers test), `site` (the
checksum-pinned Hugo build, then lychee) and `deploy` (Wrangler: `main` to production, a merge
request's branch to a preview; never for the dependency bot's merge requests). The deploy reads two
project CI/CD variables, `CLOUDFLARE_API_TOKEN` (Pages edit only; masked and hidden) and
`CLOUDFLARE_ACCOUNT_ID`; without them it builds, checks, and says it did not deploy. A pipeline
schedule on `main` every six hours rebuilds and deploys for the events page. A merge request also
gets the framework's two rules (a Conventional title, a CHANGELOG entry). On GitHub the file does
nothing.
