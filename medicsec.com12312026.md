# medicsec.com — Dec 31, 2026

## On-site search assistant (Dec 31, 2026)
- Added React SiteSearch in navbar (all pages): indexes 40 items — articles, 15 templates incl. 13 eSTAR, section pages.
- Article/template data extracted to src/data/content.ts as single source of truth for pages + search.
- Popular chips: eSTAR, SBOM, threat model, ISO 14971, code signing, homomorphic encryption.
- No backend/API key/cost. Build verified locally; dist deployed to gh-pages.

- Fix: search icon alignment — search container self-centers in navbar so icon sits inside input pill (reported by Ravi from screenshot).

## Ask Everest live AI agent (Dec 31, 2026)
- Same as nepaliboy.com: navbar search bar replaced by Ask Everest avatar badge; panel with agent info, Ask Everest input, primer questions (eSTAR deliverables, SBOM, threat model, ISO 14971/AI safety, homomorphic encryption), AI answer + results.
- Backend: nepalboy/site-agent Cloudflare Worker, site=medicsec, index-medicsec.json (23 items), medicsec persona, CORS medicsec.com.
- medicsec main 3fd917a, gh-pages a849b90. Avatar public/everest-avatar.jpg.
- Fixes: hash-route agent links (/#/articles/...), mobile panel pinned, blue underlined result links, panel closes on click. Verified live click-through.
