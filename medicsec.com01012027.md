# medicsec.com — Jan 1, 2027

- Published technical article "How I Designed My First Multi-Agent System" (byline Dec 31, 2026; listed 01 Jan 2027) at https://www.medicsec.com/#/articles/how-i-designed-my-first-multi-agent-system — Ravi approved publish Jan 1, 2027. Medicsec only; no nepaliboy.com card per Ravi.
  - Opens with 2015 IBM Big Data Hub multiagent article hook + analysis paragraph; Ask Everest site-search agent focus (Cloudflare Worker + Gemini, grounded retrieval, index building, panel UX, failures); brief ThinkPad stock agents; agent security/RBAC section. API keys blacked out.
  - Added to src/data/content.ts (featured, technical, tags), ArticleDetail.tsx body, homepage Latest Insights (technical badge).
  - Static share page public/how-i-designed-my-first-multi-agent-system/ with new og image public/images/multi-agent-system-jan2027.png (1200x627).
  - Commits: medicsec main af20277, gh-pages 4c5aec3; live bundle index-C8lclmbr.js verified matching local dist.
  - Ask Everest index rebuilt: site-agent f42a488, index-medicsec.json 24 items including new article.
- Added Ravi's exact 2015 IBM closing paragraph as quoted block after IBM analysis paragraph in multi-agent article, attributed "Ravi Dhungel, IBM Big Data Hub, September 18, 2015" with archive link. Commits: medicsec main b2e6393, gh-pages fcce3cf; bundle index-BGImU0O8.js.
- Ravi edits Jan 1, 2027 ~10:35 AM PT to multi-agent article: removed "I did not build it."; opening now "models and tooling to build it cheaply and easily didn't exist then. Now, after 11 years, the concept has become reality." Removed whole "The panel, and verifying like an engineer" section; removed "Design so the worst case is boring" line; rewrote "What I would do next": 2027 experimentation, maybe local agent on existing hardware, no new hardware purchase, Muse + Muse Charm enough to tame. Draft file updated same edits.
- Article reading layout (all articles): 800px column, body 1.125rem/1.75 line-height (1.0625rem mobile), paragraph/heading spacing, clearer blockquote/code/table/link styles via .article-body in src/index.css.
- Commits: medicsec main 8a1c382, gh-pages de22374; live bundle index-DO-0wZ6F.js / index-B3JFlfzP.css verified, removed text absent from live JS.

## Precision line in multi-agent article (~10:42 AM PT)
- Ravi approved adding honest precision sentence, talking about stock experiment in that line: Ask Everest is one agent serving two sites (one Worker, one model, two indexes/personas, deterministic retrieval scaffolding); multi-agent system is the stock experiment (Agent 1 fetches, Agent 2 predicts, orchestrator coordinates through files).
- Added to "What I built: Ask Everest" section, live article + draft. Commits main 722c3e3, gh-pages 07006fe, live bundle index-DvI9zWsm.js verified containing sentence.

## Multi-agent article edits (~11:08 AM PT, Ravi)
- Linked every prose mention: nepaliboy.com -> https://www.nepaliboy.com/ and medicsec.com -> https://www.medicsec.com/ (3 links each: intro, Ask Everest visitor line, index section; code blocks unchanged).
- Panel section "The panel, and verifying like an engineer" confirmed absent (removed 8a1c382; Ravi's 10:58-11:06 AM photos showed stale cached bundle — no service worker; GitHub Pages Cache-Control max-age=600 on index.html + already-open tab holding old JS in memory; live already served index-DvI9zWsm.js without it).
- Security section replaced with teaser heading "Trust, safety and security: how I think about agents" — next article, coming soon. Entire "Agent RBAC is administered by the platform owner..." paragraph and remaining controls/lanes paragraphs deleted.
- Marked "Score the stock predictions..." paragraph confirmed absent; What-next remains 2027 experimentation / maybe local agent / no new hardware / Muse + Muse Charm enough to tame.
- Closing line added: "For now, look at the wind and rain from the window. Happy New Year 2027 — the agent year 😄😄" (disclaimer below kept).
- Commits: medicsec main f94c6db, gh-pages 6f6d157; live bundle index-DDtXVtuf.js md5 matches local dist; live grep present teaser/closing/links, absent panel/RBAC/score paragraph.
