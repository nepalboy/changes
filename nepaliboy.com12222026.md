# nepaliboy.com changes — Dec 22, 2026
- Installed Google Analytics 4 tag G-83T13QN8B2 in index.html, public/hot-springs-mountain/index.html, public/black-mountain/index.html (repo nepalboy/myworld commit 1b4c96d). Verified live on homepage and Hot Springs page.
- Note: public/miami-cruise-trip-blog.html and public/photo-album.html have no <head>, tag not added there.

## Travelnew cards copied to homepage (Dec 22, 2026, ~10:10 PM PST)
- Ravi: "Goto Nepaliboy.com/travel new and copy all the cards to Nepaliboy.com by date."
- Copied all 46 Travelnew posts (nepalboy.github.io/Travelnew) as cards into homepage Latest Stories (src/data/projects.ts), merged with existing Hot Springs Mountain (Dec 20, 2026), Black Mountain (Dec 15, 2026), and Miami/Icon of the Seas cruise (Nov 2026) cards. Total 49 cards, sorted by date descending, Dec 20, 2026 → Oct 6, 2006 (Life in Nanjing).
- Each Travelnew card links to https://nepalboy.github.io/Travelnew/#/post/<id> with the post's image (absolute URL) and a description from the post's first paragraphs. Existing richer descriptions kept for Cowles, Torrey Pines, Fortuna, Everest Base Camp.
- Added `date` field to Story and display it on each card (src/App.tsx, .story-date in src/App.css).
- Build passed (tsc + vite). Pushed nepalboy/myworld commit 9e69e67; GitHub Actions deploys.
