# nepaliboy.com — Dec 31, 2026

- Added Real-Time Celebrations Map at https://www.nepaliboy.com/celebrations-map/ (public/celebrations-map/index.html, exported from Muse space real-time-celebrations-map).
- Added "Real-Time Celebrations Map" card at top of projects grid and Latest Stories (badge: 🎆 Live) in src/data/projects.ts.
- Commit ae27854896adde371c7ccaad0df2ce6c098cd526 on nepalboy/myworld main.

## On-site search assistant (Dec 31, 2026)
- Added SiteSearch component in the navbar (all pages): client-side search indexing projects + latestStories (title, description, tags, category, date), fuzzy/typo-tolerant, ranked top 8, popular-search chips (Everest, Kilimanjaro, Black Mountain, MedicSec, immigration, San Diego soccer), keyboard support (Esc/Enter/arrows).
- Files: src/components/SiteSearch.tsx, src/components/SiteSearch.css, src/App.tsx, src/App.css.
- No backend, API key, or cost. Build verified locally before deploy.

## 101: How My Site Works article (Dec 31, 2026)
- New technical article at /how-my-site-works-101/ with connection/model-query diagram: static stack, outbound-only VM, ephemeral ports, htons(443), SSH on 443 with ECDSA P-384 (Ed25519 deprecated per Dec 30 NSA/CISA/NIST), agent loop.
- Card added at top of projects + latest stories (searchable via navbar search).

## Live AI search agent (Dec 31, 2026)
- New separate project nepalboy/site-agent: Cloudflare Worker (site-agent.ravi-dhungel.workers.dev) + Gemini gemini-3.5-flash-lite, GEMINI_API_KEY in Worker secrets, CORS locked to nepaliboy.com, index of 59 items from projects.ts rebuilt daily by GitHub Actions.
- Navbar search panel gains "🏔️ Ask AI about this" button: POST /ask returns AI answer (grounded in site content, cited) on top + ranked results below.
- myworld commit 46501a5 (SiteSearch.tsx/css). Build verified, bundle contains endpoint.
- UX fix same day: Ask Everest AI panel always visible on search focus with primer question chips (mountains climbed, MedicSec, The Hope book, San Diego soccer, immigration journey); clicking a primer asks immediately. Placeholder now "Ask or search: ...".
- 101 article updated: new architecture diagram v3 (Cloudflare Worker site-agent, Gemini, both sites, ThinkPad agents) + section 7 explaining the live agent; og:image switched to diagram-v3.png.
- Ask Everest UX final: no navbar search bar (badge only, input in panel), mobile panel pinned to viewport, result titles blue underlined links, panel closes on link click.
