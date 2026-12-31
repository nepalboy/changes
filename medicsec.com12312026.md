# medicsec.com — Dec 31, 2026

## On-site search assistant (Dec 31, 2026)
- Added React SiteSearch in navbar (all pages): indexes 40 items — articles, 15 templates incl. 13 eSTAR, section pages.
- Article/template data extracted to src/data/content.ts as single source of truth for pages + search.
- Popular chips: eSTAR, SBOM, threat model, ISO 14971, code signing, homomorphic encryption.
- No backend/API key/cost. Build verified locally; dist deployed to gh-pages.

- Fix: search icon alignment — search container self-centers in navbar so icon sits inside input pill (reported by Ravi from screenshot).
