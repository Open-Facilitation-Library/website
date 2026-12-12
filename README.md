# openfac.org

The Open Facilitation Library landing site, served at [openfac.org](https://openfac.org).

A zero-build static site: HTML and one stylesheet, no framework.

- `index.html` — home
- `facilitators/` — for facilitators (annotation, curation, the data-co-op vision)
- `runtimes/` — what makes a runtime capable
- `calibrate/` — criteria-review tool, generated; see below
- `styles.css` — the shared stylesheet
- `llms.txt` — machine-readable site summary ([llmstxt.org](https://llmstxt.org))
- `sitemap.xml` — the eight public HTML pages, using their canonical `https://openfac.org/` URLs
- `robots.txt` — allows crawling and points to the sitemap

## Search identity

Each public HTML page declares its own absolute canonical URL and the Open Facilitation Library site name. The homepage also includes `WebSite` structured data. The Vercel alias serves the same pages with apex-domain canonicals; existing HTTP and `www` redirects are unchanged.

When adding a public page, give it a self-canonical URL with the trailing slash used by `vercel.json`, add it to `sitemap.xml`, and keep any page generator in sync. Keep private services, records and repositories out of the sitemap. These signals help search engines discover and identify the site; they do not establish indexing or guarantee a ranking. Search Console inspection remains a separate owner-side check.

## Generated page: `calibrate/`

`calibrate/index.html` is the one generated file. It lets a practitioner review the eval criteria for a method (keep / reword / cut, add missing, note) stage by stage and submit a pre-filled GitHub issue on [`method-specs`](https://github.com/Open-Facilitation-Library/method-specs). The 44-stage corpus is baked in from the `method-specs` eval YAMLs, so the deployed site stays static. Regenerate after the specs change:

```
npm install                 # one-time, dev only (js-yaml)
npm run build-calibrate      # reads ../OFL/method-specs by default
# or: node scripts/build-calibrate.mjs <path-to-method-specs>
```

Linked from `/facilitators` ("Calibrate"). Built for HAR-1236.

Design context for keeping it on-brand lives in `PRODUCT.md` and `DESIGN.md`. The visual language coheres with the [wiki](https://wiki.openfac.org): Schibsted Grotesk, Source Sans, warm neutrals, a single sage accent.

## Hosting

[openfac.org](https://openfac.org) has been served by Vercel since 2026-12-05. The project is `ofl-website` in the Harmonica team (`prj_GM87OsfAhfw9i6CO5FcgaOYhylPt`), also available at [ofl-website.vercel.app](https://ofl-website.vercel.app). It serves the existing static files with no dependency installation or build step. The Navigator application and private reporting service have separate repositories and deployments under the same team.

Cloudflare manages authoritative DNS through `emma.ns.cloudflare.com` and `trace.ns.cloudflare.com`. The web records are **DNS-only**, with a 300-second TTL, so HTTP traffic reaches Vercel directly:

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 216.150.1.1 |
| A | @ | 216.150.16.1 |
| CNAME | www | 36f2ed1acfbd9ff9.vercel-dns-016.com |

The cutover replaced the four GitHub Pages apex A records, removed its four apex AAAA records, and changed the `www` CNAME. All nine unrelated zone records, including email records, were verified unchanged. No nameservers were changed during this cutover. GitHub Pages was disabled after the Vercel checks passed, and the legacy repository `CNAME` file was removed.

### Verified on 2026-12-05

Production deployment `dpl_J4zba9Y6i2aFsMwFLVCtSCcKdXS4` serves all 12 public HTML, CSS, image and text files with the same bytes as the repository. No page content was changed or regenerated for the migration. HTTPS works for both hostnames; HTTP redirects to HTTPS, and `www.openfac.org` redirects to the apex with HTTP 308 while preserving paths and query strings. Both domains pass Vercel's configuration checks.

Development files remain excluded by `.vercelignore`. Vercel-specific configuration lives in `vercel.json`; `.vercel` and local environment files remain ignored.

### Releases and Git connection

The existing Vercel project is connected to [`Open-Facilitation-Library/website`](https://github.com/Open-Facilitation-Library/website), with `main` as its production branch. For a normal release, push the approved changes to `main` and check the resulting Git-triggered deployment in the project's [Git settings](https://vercel.com/harmonica/ofl-website/settings/git) or deployment history. Confirm that it is **Ready**, targets production and records the intended commit before treating the release as live.

Manual production releases remain available from this checkout as a fallback:

```sh
vercel project inspect ofl-website --scope harmonica
vercel deploy --prod --scope harmonica
```

Repository connection and deployment success are separate checks. If a push does not produce the expected deployment, inspect its Git status and Vercel build logs before retrying or using the manual fallback.
