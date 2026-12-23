# nepaliboy.com changes — Dec 22, 2026
- Installed Google Analytics 4 tag G-83T13QN8B2 in index.html, public/hot-springs-mountain/index.html, public/black-mountain/index.html (repo nepalboy/myworld commit 1b4c96d). Verified live on homepage and Hot Springs page.
- Note: public/miami-cruise-trip-blog.html and public/photo-album.html have no <head>, tag not added there.

## Travelnew cards copied to homepage (Dec 22, 2026, ~10:10 PM PST)
- Ravi: "Goto Nepaliboy.com/travel new and copy all the cards to Nepaliboy.com by date."
- Copied all 46 Travelnew posts (nepalboy.github.io/Travelnew) as cards into homepage Latest Stories (src/data/projects.ts), merged with existing Hot Springs Mountain (Dec 20, 2026), Black Mountain (Dec 15, 2026), and Miami/Icon of the Seas cruise (Nov 2026) cards. Total 49 cards, sorted by date descending, Dec 20, 2026 → Oct 6, 2006 (Life in Nanjing).
- Each Travelnew card links to https://nepalboy.github.io/Travelnew/#/post/<id> with the post's image (absolute URL) and a description from the post's first paragraphs. Existing richer descriptions kept for Cowles, Torrey Pines, Fortuna, Everest Base Camp.
- Added `date` field to Story and display it on each card (src/App.tsx, .story-date in src/App.css).
- Build passed (tsc + vite). Pushed nepalboy/myworld commit 9e69e67; GitHub Actions deploys.

## Holiday colors + Travel/Others layout (Dec 22, 2026 evening)
- Categorized 49 story cards: 20 Travel, 29 Others (category field in src/data/projects.ts), date-desc within each.
- Layout: first three columns Travel cards, last (4th) column Others, with "🎄 Travel" / "✨ Others" headings; tablet 2+1, mobile single column Travel then Others.
- Holiday colors page + cards: deep green #0b3d2e/#14532d, red #b91c1c, gold #d4af37/#fbbf24, cream #fdf6e3 background, cream cards with gold (travel) / red (others) borders.
- Removed "My Collections" from top navigation menu (route/section code kept).
- "Showcase of My Passions" (projects cards) was rendering below all 49 story cards and effectively not visible; moved above Latest Stories, heading renamed from "My Collections" to "Showcase of My Passions", holiday colors applied.
- Footer "Last updated" set to December 22, 2026.
- Commits nepalboy/myworld: 2d28f08, 987972b, c281fa1. Live bundle index-DfLlySQD.js verified on nepaliboy.com.

## China blogs moved to Travel (Dec 22, 2026, late evening)
- Ravi: "Move all china blogs to the travel section."
- Moved 10 cards from Others to Travel (2006-2007 Nanjing/China course era): The End Begins, Under Shadow Of a Green Tree, Civilization and Superiority, Placidly Quiescent, The Turning Point...!, FADED HOPE AND SILVER LINING, Numerical Illusion, Food Epiphany and Eating Etiquette, Life is Series of Unpredicted Journeys, Moving to Square One.
- "Life in Nanjing, China for a Month" was already in Travel. Now 30 Travel / 19 Others.
- myworld commit 823a106, live bundle index-2UaDuN7F.js verified.

## Card order/category tweak (Dec 22, 2026, ~10:34 PM PST)
- "2015 - Conundrum of Nature" (June 5, 2016, Others) moved to the very end of latestStories — now last card in the Others column.
- "US@May 2009 - Reminiscent of past" (September 6, 2009) moved Others → Travel, in date position. Now 31 Travel / 18 Others.
- Commit c0e3518 to nepalboy/myworld.

## My Collections bottom section removed (Dec 22, 2026, ~10:36 PM PST)
- Bottom "My Collections" section was a duplicate of Showcase of My Passions (same 8 projects cards). Its 8 cards moved into Others column as story cards dated Dec 22, 2026 (top of Others): Traversing With Time, MedicSec, Picture Speaks, San Diego Soccer, The Hope, My Muse Everest, I Love Immigration, Meet Me and Muse Everest at LinkedIn. Now 31 Travel / 26 Others, 57 cards total.
- Bottom My Collections section deleted from homepage; /collections route and CollectionsPage removed. Showcase of My Passions above Latest Stories kept.
- Commit fa8b6d5 to nepalboy/myworld.

## Showcase of My Passions section deleted (Dec 22, 2026, late evening)
- Ravi: "Move all these cards to others and delete this section" (photo of Showcase of My Passions).
- The 8 project cards (Traversing With Time, MedicSec, Picture Speaks, San Diego Soccer, The Hope, My Muse Everest, I Love Immigration, Meet Me and Muse Everest at LinkedIn) were already in the Others column of Latest Stories (dated Dec 22, 2026) — verified, no duplicates added.
- Deleted the Showcase of My Passions section from homepage (src/App.tsx), removed unused ProjectCard/projects imports. Homepage now hero → Latest Stories (31 Travel / 26 Others) → footer.
- Commit 7708424 to nepalboy/myworld.

## Lawrence-to-2015 cards moved to Travel (Dec 22, 2026, late evening)
- Ravi: "all cards from Lawrence in nutshells to 2015 should goto travel".
- Span contained: Lawrence in Nutshell (Jul 14, 2013, Others→Travel), Road Trip - Kansas City to San Diego (Mar 22, 2015, already Travel), 2015 - Conundrum of Nature (Others→Travel, repositioned by its Jun 5, 2016 date; this overrides its earlier bottom-of-Others placement per latest instruction).
- Counts: 33 Travel / 24 Others.

## Latest Stories heading lines deleted (Dec 22, 2026, late evening)
- Ravi: "Remove latest stories to trail notes" then corrected "No delete two lines" — deleted both the "Latest Stories" heading and its subtitle entirely. No replacement heading; Travel/Others column headings remain.

## Reminiscent and below → Travel (Dec 22, 2026, ~10:46 PM PST)
- Moved 13 cards from Others to Travel: Reminiscent of Carbondale 11/12 and Inspiring : Five L (Jan 6, 2013) and every card below it in Others — Fall of 2012:Reinventing Myself...., The Change.....Summer of 2012, 2012 to 2069 - The Game of Number, 24*7*365 days, Fall in Carbondale, The Summer of 2011, After Six Months...., The Wind Moves On.........., After 100 Days, After One Month, Transition I, TRANSITION (Nov 16, 2010).
- Final counts: 46 Travel / 11 Others (8 project cards + Ed Sheeran, Shakira, Petco volunteering).
- Commit c8b02c6 to nepalboy/myworld.

## Two-theme colors: Travel green / Others blue (Dec 22, 2026, ~10:48 PM PST)
- Replaced holiday red/gold card theme (Ravi: "doesn't look good") with Travel = green, Others = blue.
- Travel cards: very light green #f0fdf4 background, green #15803d border, dark green #14532d titles, #166534 dates/links.
- Others cards: very light blue #eff6ff background, blue #2563eb border, navy #1e3a8a titles, #1d4ed8 dates/links.
- Body text #1a1a1a on both tints for readability; page background neutral #f7f7f5; navbar/hero/footer deep green with gold accent, hero blends to blue.
- Commit 5fa5233 to nepalboy/myworld.

## China cards link to blogspot (Dec 22, 2026 ~10:52 PM PST)
- All 11 China/Nanjing Travel cards now link to their corresponding nepalilad.blogspot.com posts (verified exact title match in Blogger feed, each URL HTTP 200), instead of Travelnew:
  - Life in Nanjing, China for a Month → /2006/10/nanjing-in-nutshell.html
  - Moving to Square One → /2006/11/moving-to-square-one.html
  - Life is Series of Unpredicted Journeys → /2006/12/life-is-series-of-unpredicted-journey.html
  - Food Epiphany and Eating Etiquette → /2006/12/food-epiphany-and-eating-etiquette.html
  - Numerical Illusion → /2007/01/numerical-illusion.html
  - FADED HOPE AND SILVER LINING → /2007/02/faded-hope-and-silver-lining.html
  - The Turning Point...! → /2007/03/turning-point.html
  - Placidly Quiescent → /2007/04/placidly-quiescent.html
  - Civilization and Superiority → /2007/05/civilization-and-superiority.html
  - Under Shadow Of a Green Tree → /2007/06/under-shadow-of-green-tree.html
  - The End Begins → /2007/07/end-begins.html
- Commit 971ede2 nepalboy/myworld, live bundle index-CetYqiT6.js verified.

## All cards point to blogspot where match exists (Dec 22, 2026 ~10:55 PM PST)
- Ravi approved pointing all cards to blogspot where a match exists. Checked all 57 cards against nepalilad.blogspot.com feed (44 posts).
- Switched 31 cards from Travelnew to corresponding nepalilad.blogspot.com permalinks (each verified HTTP 200): Hiking Cowles Mountain in Dashain, Exploring South and North Fortuna, Torrey Pines, Shakira Shakes Snapdragon, Hiking Kilimanjaro, Hiking Mt. Whitney 2024, To Everest Base Camp and Back (blogspot title "Hiking to Everest Base Camp"), Trip to Catalina Island, Sky Diving in San Diego, Palomar Mountain, Petco COVID volunteering, Trip to Portland Oregon, Traveling in Himalayas, Hiking Anza-Borrego, 2015 - Conundrum of Nature, Road Trip Kansas City to San Diego, Lawrence in Nutshell, Reminiscent of Carbondale, Fall of 2012, The Change Summer of 2012, 2012 to 2069, 24*7*365 days, Fall in Carbondale, The Summer of 2011, After Six Months, The Wind Moves On, After 100 Days, After One Month, Transition I, TRANSITION, US@May 2009 - Reminiscent of past.
- Kept on Travelnew (no blogspot match): Knott's Berry Farm with Ryan and Ella, Ed Sheeran Live at Petco Park, Trip to Aconcagua, Paragliding in Pokhara.
- Miami cruise (Navigating Eastern Caribbean on Icon of the Seas): no blogspot match, kept existing myworld link.
- Hot Springs Mountain and Black Mountain: Ravi corrected "No don't do for those two" — kept pointing to nepaliboy.com static pages (/hot-springs-mountain/, /black-mountain/), not blogspot.
- 8 project cards in Others unchanged. China 11 already blogspot. Total blogspot card links now 42.
- Note: Traversing With Time card still points to Travelnew homepage (https://nepalboy.github.io/Travelnew/#/), left unchanged per instruction.
- Commit f4a98ea to nepalboy/myworld, live bundle index-B6szuMtK.js verified (md5 matches local build).

## Late evening — photo hosting for nepalilad posts (Dec 22, 2026)
- Hosted 36 Miami/Eastern Caribbean cruise photos at public/images/miami-cruise-2026/ (commit 1361f6d) and 11 Knott's Berry Farm photos at public/images/knotts-2026/ (commit d7b7fa8) for upcoming nepalilad.blogspot.com posts; verified live 200 image/jpeg.
- Hosted publish-ready blogspot draft bodies at public/blogspot-posts/ (blogspot-eastern-caribbean.html, blogspot-knotts-berry-farm.html, blogspot-aconcagua.html, commit 7117ec7) pending Blogger publishing.

## Late evening — remove Traversing With Time card (Dec 22, 2026)
- Removed "Traversing With Time" card from Others column (deleted from latestStories in src/data/projects.ts).
- Counts: 46 Travel / 10 Others, 56 cards total.
- Commit 219258d to nepalboy/myworld, live bundle index-hkCAygVp.js verified (md5 matches local build, title absent).

## The Hope card to top of Others + Book badge (~11:10 PM PST)
- Moved "The Hope" card to top of Others column (first in latestStories array).
- Added optional `badge` field to Story; The Hope badge "📖 Book", rendered above title as blue pill (white text on #1d4ed8, Others blue theme).
- URL/date/category unchanged. Build passed, commit df48678, live bundle index-pAtZDsqP.js md5-verified, badge present, Hope first among 10 Others.

- Cards updated to new blogspot URLs: Navigating Eastern Caribbean → nepalilad.blogspot.com/2026/11/navigating-eastern-caribbean-on-icon-of.html; Knott's Berry Farm → /2026/08/knotts-berry-farm-with-ryan-and-ella.html; Trip to Aconcagua → /2026/01/trip-to-aconcagua-22841-ft.html. Commit e0431a2.
