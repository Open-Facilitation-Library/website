# openfac.org

The Open Facilitation Library landing site, served at [openfac.org](https://openfac.org).

A zero-build static site: HTML and one stylesheet, no framework.

- `index.html` — home
- `facilitators/` — for facilitators (annotation, curation, the data-co-op vision)
- `runtimes/` — what makes a runtime capable
- `calibrate/` — criteria-review tool, generated; see below
- `styles.css` — the shared stylesheet
- `llms.txt` — machine-readable site summary ([llmstxt.org](https://llmstxt.org))

## Generated page: `calibrate/`

`calibrate/index.html` is the one generated file. It lets a practitioner review the eval criteria for a method (keep / reword / cut, add missing, note) stage by stage and submit a pre-filled GitHub issue on [`method-specs`](https://github.com/Open-Facilitation-Library/method-specs). The 44-stage corpus is baked in from the `method-specs` eval YAMLs, so the deployed site stays static. Regenerate after the specs change:

```
npm install                 # one-time, dev only (js-yaml)
npm run build-calibrate      # reads ../OFL/method-specs by default
# or: node scripts/build-calibrate.mjs <path-to-method-specs>
```

Linked from `/facilitators` ("Calibrate"). Built for HAR-1236.

Design context for keeping it on-brand lives in `PRODUCT.md` and `DESIGN.md`. The visual language coheres with the [wiki](https://wiki.openfac.org): Schibsted Grotesk, Source Sans, warm neutrals, a single sage accent.

## Hosting migration to Vercel

Artem selected Vercel on 2026-12-01. The prepared deployment is available at [ofl-website.vercel.app](https://ofl-website.vercel.app), project `ofl-website` in the Harmonica team (`prj_GM87OsfAhfw9i6CO5FcgaOYhylPt`). It serves the existing static files with no dependency installation or build step. The Navigator application and private reporting service have separate repositories and deployments under the same team.

`openfac.org` still resolves to GitHub Pages until the GoDaddy DNS records are changed. The Vercel project has both `openfac.org` and `www.openfac.org` attached; the latter is configured to redirect to the apex with HTTP 308. Attaching domains on Vercel does not change authoritative DNS.

Vercel's domain checks on 2026-12-01 returned these preferred web records:

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 216.150.1.1 |
| A | @ | 216.150.16.1 |
| CNAME | www | 36f2ed1acfbd9ff9.vercel-dns-016.com |

At GoDaddy, replace the four existing apex A records for GitHub Pages with the two A records above. Remove the four GitHub Pages apex AAAA records (`2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`) so IPv6 visitors do not continue to the old host. Replace the current `www` CNAME to `openfac.org` with the value above. Keep the existing nameservers (`ns51.domaincontrol.com`, `ns52.domaincontrol.com`) and all unrelated records, including MX and TXT.

After the DNS change, verify both domains with `vercel domains verify <domain> --scope harmonica`, confirm HTTPS and the www redirect, then compare the public routes again before disabling GitHub Pages. Until that is verified, retain `CNAME` and the current Pages deployment as the fallback. The previous apex A records were `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, with a 600-second TTL.

The prepared Vercel deployment `dpl_J4zba9Y6i2aFsMwFLVCtSCcKdXS4` passed byte comparisons for all 12 public HTML, CSS, image and text files; trailing-slash query redirects were preserved, and README, package, generator and CNAME files returned 404. The first package omitted nested directories; its ignore rules were corrected once, and the full recheck passed. No page content was changed or regenerated.

Vercel-specific configuration lives in `vercel.json` and `.vercelignore`; `.vercel` and local environment files remain ignored. A manual deployment uses `vercel deploy --prod --scope harmonica` from this checkout. Git-linked production deployments use this repository's `main` branch; the project's Git settings show the connection status. DNS cutover remains a separate operation.
