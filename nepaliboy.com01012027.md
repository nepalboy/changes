# nepaliboy.com — January 1, 2027

## 2027 brand color (homogeneous look)
- New site-wide brand palette via CSS variables: slate gray #334155 (primary), Nepal crimson #DC143C (accent), Himalayan blue #003893 (secondary), light gray #F4F4F5 background, white cards, high-contrast slate text.
- Navbar, hero, headings, buttons/badges, links, cards and footer all use the same palette. Replaced the Dec 22 green/blue two-theme colors and the older dark cyan theme variables.
- Ask Everest badge/panel unchanged (purple badge, blue underlined result links, mobile viewport-pinned panel, closes on result click).

## Hike difficulty badges, expected time and parking on cards
Every hike card now shows a corner badge — LOW (green #15803D), MEDIUM (amber #D97706), HIGH (crimson #DC143C) — plus an info strip: expected time, parking/cost, distance and elevation. Ratings corrected by Ravi: Mount Woodson = Medium, Hot Springs Mountain = High, Black Mountain = Low.

- Mount Woodson — MEDIUM · ~3h 30m · Lake Poway lot, ~$10 non-residents weekends/holidays, free weekdays · 8 mi · 2,000 ft gain
- Hot Springs Mountain — HIGH · ~4–5h · Los Coyotes Reservation permit ~$10/person · ~10 mi · 6,533 ft summit
- Black Mountain — LOW · ~2h 45m · Street parking at trailhead · 4.13 mi · 1,554 ft summit
- Cowles Mountain — MEDIUM · ~1h 30m–2h · Free lot/street parking, Golfcrest Dr · ~3 mi · ~950 ft gain
- South and North Fortuna — MEDIUM · ~2h 30m–3h · Free Mission Trails parking · ~5 mi
- Torrey Pines — LOW · ~1–2h · State Parks lot ~$15–25/vehicle; free street parking outside gate
- Aconcagua — HIGH · Multi-week expedition · Expedition permit required
- Kilimanjaro — HIGH · Multi-day trek · Park fees via licensed operator
- Mt. Whitney — HIGH · 1–2 days · Whitney Portal parking; wilderness permit required · ~22 mi
- Everest Base Camp — HIGH · ~12–14 days trek · Fly to Lukla, permits required · ~80 mi
- Palomar Mountain — MEDIUM · ~3–4h · State Park day use ~$10/vehicle · 6,138 ft summit
- Traveling in Himalayas (Nepal) — LOW · Multi-day village trek · Village trailheads
- Anza-Borrego Desert — MEDIUM · ~2–4h · State Park day-use lots ~$10/vehicle

Parking fees are approximate as of Jan 2027 and can change; check before driving out.
Commit: 3c9815d (nepalboy/myworld). Footer updated to 2027 / January 1, 2027.

## Smaller welcome heading + live San Diego / Bhaktapur top bar
- "Welcome to Nepaliboy.com" hero heading reduced from 2.8rem to clamp(1.4rem, 3vw, 1.65rem) and recolored to #FF8FA3, a bright tint of brand crimson #DC143C, for contrast on the slate-to-Himalayan-blue hero. Gradient text treatment removed.
- New fixed top bar: top-left San Diego (America/Los_Angeles), top-right Bhaktapur (Asia/Kathmandu, UTC+5:45). Each shows city, live time ticking every second, date, and current weather. Weather from Open-Meteo free no-key API, refreshed every 15 minutes, graceful "—" fallback if fetch fails. San Diego in °F, Bhaktapur in °C. Mobile stacks each city compactly without overflow; Ask Everest badge/panel unaffected.
- Commit: ed37b6f (nepalboy/myworld). Live bundle index-XgrYCaeV.js verified.

## Welcome heading much smaller + top bar in two lines (Ravi feedback 9:35 AM PT)
- Ravi verified live and said the welcome heading was still big and to keep the weather/time info in two lines.
- "Welcome to Nepaliboy.com" reduced again: clamp(1.4rem, 3vw, 1.65rem) → clamp(1rem, 2vw, 1.15rem), same #FF8FA3 brand crimson tint — a modest welcome line, not a hero headline (16px mobile, 18.4px desktop computed).
- Top bar restructured to exactly two lines per city: Line 1 "City · time · date", Line 2 weather (temperature + condition). San Diego top-left, Bhaktapur top-right, nowrap + ellipsis so mobile never wraps to a third line; date shortened to weekday/month/day so it fits. Ask Everest untouched.
- Commit: a5eec07 (nepalboy/myworld). Live bundle index-D5sYkUOn.js / index-BgP0bHN9.css verified, including hero clamp and .topbar-line rules in live CSS.

## Roomier weather bar, both °F/°C, smaller foothills tagline (Ravi feedback 9:48 AM PT)
- Ravi said the weather looked very congested, asked to show both Fahrenheit and Centigrade, and to decrease the font of the foothills tagline. He approved processing/building/deploying the repository for these updates at 9:49 AM PT.
- Top bar given breathing room: desktop padding 0.55rem 1.25rem, gap 2rem, line-height 1.45, city lines gap 0.15rem; mobile padding 0.45rem 0.7rem, gap 0.75rem, font 0.68rem. Navbar/hero offsets adjusted to match the taller bar (desktop navbar top 60px, hero margin-top 118px; mobile 51px / 192px). Still exactly two lines per city, nowrap/ellipsis, Ask Everest untouched.
- Weather now shows BOTH units for BOTH cities (e.g. "Rain 62°F / 16.8°C", "Clear 49°F / 9.5°C"): Open-Meteo fetched in Celsius, Fahrenheit computed client-side.
- "From the Foothills of the Himalayas to the Coast of California" tagline (.hero-sub) reduced 1.15rem/1rem → clamp(0.85rem, 1.6vw, 0.95rem), mobile 0.8rem, same color.
- Commit: 6d5b915 (nepalboy/myworld). Live bundle index-DFc7ezVr.js / index-CCmM0je0.css verified, including topbar padding/gap, hero-sub clamp, and °F/°C conversion in live assets.

## Search hikes by difficulty — "medium" works (Ravi feedback 10:14 AM PT)
- Ravi typed "medium" into Ask Everest and got no results: hike difficulty (Low/Medium/High badges added earlier today) was not in the search index.
- SiteSearch now indexes hikeInfo (difficulty, expected time, parking, distance, elevation) as searchable tags; "medium", "medium hikes", "low", "high", "difficulty" return matching hikes, result meta shows difficulty, and "Medium hikes" added to popular searches.
- Site-agent index builder parses hikeInfo into indexed tags/description; index.json rebuilt (60 items; 5 medium, 3 low, 5 high). Ask Everest endpoint verified: "medium hikes" returns Mount Woodson, Cowles, Fortuna, Palomar, Anza-Borrego with links.
- Commits: 11440c0 (nepalboy/myworld, live bundle index-BVnFHfVE.js verified), 77e9bae (nepalboy/site-agent).
