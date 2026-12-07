# Site audit log (maintenance bot)

Technical SEO, AI visibility, usability and ad-readiness checks. Content (patch news, guides) is handled by the weekly bot (UPDATING.md).

## 2026-11-20 (owner request): games redesign, Red Scarf, new home page
**Added:** Red Scarf (ninja stealth game in a generated labyrinth, `/xx/red-scarf/`, 5 languages); shared character painter `src/chibi.js`; stories for every game (`src/stories.json`) shown on each game page; animated home-page covers (`src/home.js`).
**Changed:** Night Drop now a neon rain city with a sonar mechanic; MOBA games got three worlds (sky islands with night fog, ink-painted seasons, volcanic arena with rising lava); all characters redrawn as faced figures; new home page (featured banner + cards with live covers + teasers).
**Checked:** clean build (50 pages), no JS errors on home and game pages at 390 px and 1280 px, no horizontal scroll, Red Scarf takedowns/traps/death/level-clear tested headless.

## 2026-11-20 (owner request): PickRadar is now a games site
**Why:** owner reports search traffic had fallen to about zero and asked to turn the whole site into a browser-games site (explicit exception to the "no traffic drop" rule in POLICY.md).
**Added:** five original games in 5 languages: Night Drop (top-down battle royale vs 11 bots), Crown Clash (5v5 MOBA, 3 lanes), Jade Lanes (3v3 MOBA, 2 lanes), Duel Peak (1v1 MOBA duel), Color Gradient (puzzle). MOBA games share one engine (`src/moba.js`, set-ups in `src/moba.json`).
**Changed:** new home page (game cards), header menu = games, footer, About and Privacy texts (`src/site.json`), llms.txt, manifest.
**Removed:** hero, tier-list, draft, tool, news and guide pages are no longer built (`LEGACY = false` in build.js; data files kept). `_redirects` sends old sections with 301 to the matching game (mlbb → crown-clash, honor-of-kings → jade-lanes, wild-rift → duel-peak, free-fire → night-drop, brawl-stars/news/guide → home).
**Bots:** the weekly content/update bots must stay paused: their work (hero data, news) is no longer published.
**Checked:** clean build (45 pages), 0 broken internal links, every page loads without JS errors at 390 px and 1280 px, full bot-vs-bot matches end correctly in all games.

## 2026-11-20 (owner request, earlier)
**Added:** Color Gradient, a small hue-sorting puzzle game, as a new standalone page in 5 languages: `/en|tr|id|es|pt/color-gradient/` (own script `src/colorgame.js`, texts `src/colorgame.json`, styles inline on the page). Owner asked for it explicitly, as an exception to "no new page types".
**Not changed:** no existing page, title, menu, footer or internal link was touched; the build diff vs. before is only the 5 new pages, `assets/colorgame.js` and 5 new sitemap entries. The page is reachable via the sitemap only until the owner decides whether to link it.
**Checked:** `node build.js` (2,960 pages); headless play-test at 390 px and 1280 px: levels 1–9 solved, drag and tap-to-swap work, progress survives reload, no horizontal scroll, no JS errors, all 5 languages load.

## 2026-11-09 (maintenance bot)
**Checked:** `node build.js` (2,955 pages, OK); static audit (0 broken internal links, JSON-LD valid, canonical everywhere except 404, no undefined/NaN); live = build (robots.txt, sitemap, llms.txt, ads.txt identical); all 2,955 sitemap URLs 200 (incl. today's Brawl Stars November article); real 404; headless 360 px on EN/TR homes and 10 random hero/brawler/news pages in 4 languages: no overflow, canonical = URL, no JS errors.
**Monday Google re-read:** not done this run: WebFetch was blocked by an unanswered permission prompt for all six pages (no workaround used). POLICY.md left as reviewed on 2026-11-02; retry next Monday.
**Fixed:** nothing needed.
**AdSense readiness:** ~35%. Blockers unchanged: (1) ~2,800 template hero/brawler/character pages vs ~20 articles per language; (2) About does not name who runs the site; (3) tool pages mostly JS; (4) CMP not live.
**Proposals (owner):** name a person or business on About; decide on noindexing hero pages without a kit summary (`sd`) or sourced matchups.

## 2026-11-09 (weekly content bot)
**Changed pages with possible impressions (additive only, no title/URL/structure changes):** kit summaries (`sd`) added to Honor of Kings Chano and Dolia (from hokstats.gg). New article: Brawl Stars November 2026 update. Check these pages in Search Console around 2026-11-16.
**Not done this week (sources unreachable from the bot: mlbbhub, mlcounters, brawlify, brawltime.ninja, hokbuild, fandom, wildriftcore, seemeta):** tier list refreshes, MLBB `wr` refresh (mlcounters data of 2026-10-14 turns 30 days old on 2026-11-13; remove it next run if it cannot be refreshed), Surge `mu` re-check, hero guides (no sourced build/matchup data). No new patches for MLBB (2.2.16a), HoK (S16) or Free Fire (OB56 not yet live); Wild Rift 7.3e (Nov 4) is ARAM augments only.

## 2026-11-06 (maintenance bot)
**Checked:** `node build.js` (2,950 pages, OK); static audit (0 broken internal links, JSON-LD valid, canonical everywhere, no undefined/NaN); live = build (llms.txt, robots.txt, ads.txt, sitemap identical); all 2,950 sitemap URLs 200; real 404; headless 360 px on EN/TR homes, MLBB hub, About/Privacy/Contact and 10 random pages in 5 languages: no overflow, canonical = URL, no page JS errors (only Cloudflare beacon / Google CSP report-only console notices).
**Fixed:** nothing needed.
**AdSense readiness:** ~35%. Blockers unchanged: (1) ~2,800 template hero/brawler/character pages vs ~20 articles per language; (2) About does not name who runs the site; (3) tool pages mostly JS; (4) CMP not live.
**Proposals (owner):** name a person or business on About; decide on noindexing hero pages without a kit summary (`sd`) or sourced matchups.

## 2026-11-04 (maintenance bot)
**Checked:** `node build.js` (2,950 pages, OK); static audit (0 broken internal links, JSON-LD valid, canonical everywhere, no undefined/NaN); live = build (home, llms.txt, robots.txt, ads.txt, sitemap identical); all 2,950 sitemap URLs 200; real 404; headless 360 px on EN/TR homes, About and 8 random hero/brawler/character pages in 5 languages: no JS errors, no overflow.
**Fixed:** nothing needed.
**AdSense readiness:** ~35%. Blockers unchanged: (1) ~2,800 template hero/brawler/character pages vs ~20 articles per language; (2) About does not name who runs the site; (3) tool pages mostly JS; (4) CMP not live.
**Proposals (owner):** name a person or business on About; decide on noindexing hero pages without a kit summary (`sd`) or sourced matchups.

## 2026-11-02 (maintenance bot)
**Checked:** `node build.js` (2,950 pages, OK); static audit (0 broken internal links, JSON-LD valid, canonical on every page, no undefined/NaN); live: all 2,950 sitemap URLs return 200, today's weekly update (Wild Rift 7.3d, Shyvana) is deployed; headless 360 px run on home, MLBB hub/draft/tier list/Brody, TR home, news, About/Privacy/Contact and random tr/id/es/en hero pages: no JS errors, no horizontal overflow, real 404; ads.txt matches the pub ID in the page code. Monday re-read of the six Google pages: no rule change (POLICY.md date updated).
**Fixed:** nothing needed.
**AdSense readiness:** ~35%. Blockers unchanged: (1) ~2,800 template hero/brawler/character pages vs ~20 articles per language (rejected 25 Oct for "low value content"); (2) About does not name who runs the site; (3) tool pages mostly JS; (4) CMP not live.
**Proposals (owner decides):** name a person or business on About; Terms of use page (needs a footer link = template change, not done).

## 2026-11-02 (weekly content bot)
**Changed pages with possible impressions (additive only, no title/URL/structure changes):** kit summaries (`sd`) added to MLBB Barats, Sun, Valir, Brody, Layla, Balmond, Lunox, Arlott, Vexana, Lylia and Wild Rift Tristana, Zed, Lucian, Xayah, Yunara, Jayce, Shyvana; MLBB tiers refreshed from mlbbhub (Nov 1, 19 heroes moved); Valir build/emblem and Shyvana build/rune (AD bruiser, per 7.3d guides) set on their hero pages. Check these pages in Search Console around 2026-11-09.

## 2026-10-28
**Checked:** `node build.js` (2,935 pages, OK); static audit (0 broken internal links, JSON-LD valid, canonical everywhere except 404, no template leaks such as undefined/NaN, no future dates); live: root, EN/TR/ID homes, game hubs, tier lists (sources match About), news, About/Privacy/Contact, robots.txt, sitemap, llms.txt (= build), ads.txt (valid); 40 random sitemap URLs (200, canonical = URL, hreflang present); headless 360 px run: no JS errors, no overflow.
**Fixed:** nothing needed.
**AdSense readiness:** ~35%. Blockers unchanged: (1) ~2,800 template hero/brawler/character pages vs ~18 articles per language; (2) About does not name who runs the site; (3) tool pages mostly JS; (4) CMP not live.
**Proposals (owner decides):** there is no Terms of use page (not required by AdSense, but a common trust page; adding it needs a footer link = template change, so not done); name a person or business on About.

## 2026-10-26
**Checked:** `node build.js` (2,935 pages, OK). Monday policy re-read (see DutyLens log: spam policies 2026-08-28 add manipulating AI answers; helpful content 2026-10-05 on creator identity and AI disclosure); POLICY.md updated. Live site checked by an independent reviewer subagent (canonical, hreflang, OG, JSON-LD valid, real 404, ads.txt valid) and compared with own build audit.
**Fixed:**
- Brawl Stars counter pages recommended brawlers that the target beats (Shelly, an anti-tank brawler, got Ash/Bibi/Bolt, all tanks, while the same page said Shelly is strong against tanks). The engine now lowers picks whose class or strengths the enemy beats; pages and the live assistant no longer contradict themselves.
- Contact address was hidden by Cloudflare Email Obfuscation ("[email protected]" without JS) on Contact/About/Privacy; wrapped in `<!--email_off-->` so reviewers and crawlers see it.
- About page (5 languages) named Timesaver.gg as a tier source; the Brawl Stars tier list now uses SeeMeta. Corrected.
- Meta descriptions over ~165 characters (229 Free Fire pages at 260–276, some news) are now cut at a sentence or word boundary.
- Copy: Brawl Stars / Free Fire tier FAQ said "S-tier heroes" → brawlers / characters (5 languages, new keys in sync); MOBA "strong against squishy mages and marksmen, marksmen" duplicate removed.
**AdSense readiness:** ~35% (reviewer 20–30%). Blockers: (1) ~2,800 template hero/brawler/character pages vs 18 articles per language; same-class pages 60–80% identical (Layla/Miya, Hanzo/Saber), Brawl Stars counters are class rules + tier list; (2) About does not name who runs the site; (3) tool pages are mostly JS with little static text; (4) CMP not live.
**Open (owner):**
- Decide: noindex (and drop from the sitemap) hero/brawler/character pages without a hand-written kit summary (`sd`) or sourced matchups (`mu`) until enrichment reaches them, then reapply. The bot can do this on request.
- Add a name (person or business) to About; publish Google's EEA/UK/CH consent message in AdSense.
- Minor, for later runs: Turkish "Retri" shown for Retribution (gamer slang, reads as truncated); mixed English terms in TR/ID/PT pages.

## 2026-10-22
**Checked:** `node build.js` (2,905 pages, OK); live site now reachable: home, game hubs, hero/brawler/character pages, tools, tier lists, articles, About/Privacy, robots.txt, sitemap, llms.txt, ads.txt (valid, matches config) in several languages. Independent reviewer subagent (strict AdSense reviewer / first-time visitor / AI engine) compared with own findings.
**Fixed:**
- Privacy policy (5 languages): removed the untrue "may contain affiliate links"; added Google's partner-sites link, EEA/UK/CH consent via Google's certified message, local storage, Google Fonts and Cloudflare hosting; links are now real links.
- About page (5 languages): who runs it (one-person independent project), how the 0–10 scores are computed (matchup rules + tier bonus + MLBB public win rates), named data sources, AI-assistance disclosure, error reports.
- AI-assistance note under every article (POLICY.md §3).
- Root language-redirect page no longer loads the AdSense script (page has no content); verification meta kept.
- Template leaks: "is a assassin" → "is an assassin" (EN hero/brawler pages); Free Fire and Brawl Stars tier lists say characters/brawlers instead of heroes (title + intro, 5 languages); Brawl Stars tool says "Brawlers I play"; EN meta description lost the "(ct)" slang; "A fixed build … not added yet" reworded so it no longer reads as unfinished; llms.txt calls Free Fire characters characters.
**AdSense readiness:** ~40% (reviewer 30–35%). Blockers: (1) near-duplicate programmatic pages: Brawl Stars brawler pages share one counter block per class (Shelly / 8-Bit / Spike ~97% identical), MLBB marksmen share the same counter list, 23/52 Free Fire pages share the "Rusher" combo; (2) little editorial content (13 articles, none for Brawl Stars) vs ~2,900 URLs; (3) no CMP live yet; (4) hero-page counters can contradict the site's own guides (Brody page vs Brody guide) and ignore lanes (Wild Rift Aatrox → Janna/Morgana).
**Open (owner):**
- Decide whether to noindex (and drop from the sitemap) hero/brawler/character pages whose counter block is identical to their class, until they carry hero-specific content; the bot can do this on request.
- AdSense → Privacy & messaging → European regulations: publish Google's consent message. Cloudflare → Scrape Shield → turn off Email Address Obfuscation so the contact address is visible without JavaScript.

## 2026-10-21
**Checked:** `node build.js` (2,905 pages, OK); robots.txt (all major search and AI crawlers allowed explicitly), llms.txt (accurate), ads.txt (pub ID matches config), sitemap; static audit of every built page (titles, descriptions, canonical, H1, JSON-LD validity, image alt text, internal links: 0 broken); web search visibility.
**Live site not checked:** this run's sandbox could not reach pickradar.net (network allowlist), so the deploy was verified only via the build.
**Fixed:**
- Game tool pages (MLBB / HoK / Wild Rift) and draft pages shared identical meta descriptions across games; they now start with the game name (5 languages, no new i18n keys).
- Free Fire character descriptions (up to ~300 chars) put the skill text first, so the best combo was cut off in search results; the combo now comes first.
- Root `/` language-redirect page: proper title and canonical to `/en/`.
**Open (owner):**
- The site does not show up yet in the bot's search backend (Bing-based). Check Bing Webmaster Tools (verify, submit sitemap) and Google Search Console coverage.
- Allow pickradar.net in the Claude network settings so future audits can check the live site.

## 2026-11-20 – Palmera Heat
- Added Palmera Heat (/:lang/palmera-heat/): original top-down open-world crime game (GTA-style genre, own city/characters/story, 8 missions, police wanted system, radio). Featured on the home page. Page text names GTA only descriptively, with a non-affiliation note.

## 2026-11-20 – İstanbul Heat (3D)
- /:lang/palmera-heat/ now hosts İstanbul Heat: 3D open-world game (three.js r187 MIT, bundled as assets/three.min.js) on a stylised Istanbul map. Slug kept so the URL already sent to Search Console stays valid. src/palmera.js (2D) removed.

## 2026-11-21 – Teacher Tycoon (3D)
- Added Teacher Tycoon (/:lang/teacher-tycoon/, 5 languages): original 3D classroom game on three.js r187 (already bundled). Teach at the board, manage six students with their own behaviour, three tasks per lesson, surprise events (paper fight, pop quiz, principal visit), stars and lesson/rank progress saved in localStorage. Desktop and touch controls.
- Additive only: one new page per language, one new game card and nav link (appended at the end of the games list), sitemap entries, own OG image (static/og/teacher-tycoon.png) and card image (static/img/teacher-tycoon-card.webp). No existing titles, URLs, headings or links changed.
- Page text written for people: how to play, the six students, events, controls, tips, FAQ (FAQPage JSON-LD mirrors the visible FAQ), about. All 3D models and sounds are generated in code.

## 2026-11-21 – Teacher Tycoon LIVE mode
- Teacher Tycoon gets a LIVE mode for streamers on the same URL (`?live=1`, stream output `?live=1&clean=1`); no new pages, canonical unchanged.
- Viewers become part of the school: commenters take a seat as students, gifts make the sender teacher / vice principal / principal / inspector / Minister of Education (fictional characters, thresholds set by the streamer), top supporters become class president and vice president. Fixed, stated effect per gift; no chance-based rewards. Name and word filter, blocked-user list, duplicate-event protection.
- Data source today is a clearly labelled simulator (SIMULATION / DEMO on screen). Not connected to TikTok; official TikTok LIVE access is pending, third-party providers stay off unless the owner approves.

## 2026-11-21 – Teacher Tycoon LIVE: TikFinity source (beta)
- LIVE panel gets an opt-in data source "TikFinity · on your own computer (beta)". The page connects to the creator's own TikFinity desktop app at ws://localhost:21213 and maps chat/like/follow/gift events into the existing ingest() pipeline (dedupe, filters, rate limit unchanged).
- Nothing passes through PickRadar servers; no keys. Off by default; turned on by the creator (panel button) or `&src=tikfinity` in the OBS link. No demo/fake viewers while it is on.
- Gift streaks are applied once, at the streak's final message. Unknown events are ignored.
- Owner asked for a creator-run solution on 2026-11-21. TikFinity is third-party and unofficial; labelled beta in the UI. Official TikTok access row stays "waiting for partner access".
- Additive only: no change to page titles, URLs, links or the normal game.

## 2026-11-22 – Teacher Tycoon LIVE panel in es / pt / id
- Creator panel texts (incl. TikFinity setup help) translated to Spanish, Portuguese and Indonesian; previously fell back to English. Text-only, additive.

## 2026-11-22 – Teacher Tycoon LIVE: Twitch, YouTube Live, Kick (+ others)
- Owner asked on 2026-11-22 to support all streaming platforms and put it live.
- New opt-in data sources in the creator panel, all mapped into the same ingest() pipeline (dedupe, filters, rate limit unchanged):
  - Twitch: official Twitch chat (IRC WebSocket, anonymous read-only). Bits and subs count as gifts.
  - YouTube Live: official YouTube Data API v3 with the creator's own API key. Super Chat / Super Sticker / memberships count as gifts. Old backlog is skipped.
  - Kick and others: the creator's own Social Stream Ninja session (third-party tool, labelled beta).
- Donations are converted to the coin table at a stated fixed rate ($1 ≈ 75 coins). Fixed effects, no chance mechanics.
- Nothing passes through PickRadar servers; keys stay in the creator's browser / OBS link (UI warns not to share it).
- Profanity filter now also catches stretched words (e.g. "biiitch").
- Additive only: no change to page titles, URLs, links or the normal game.

## 2026-11-22 – Teacher Tycoon LIVE: full-screen fix
- LIVE / OBS view now sits above the site header (container moved to <body>). Normal game page unchanged.

## 2026-11-22 – Teacher Tycoon page: streamer section
- Added a "For streamers: LIVE mode (TikTok, Twitch, YouTube, Kick)" section and one FAQ entry to the Teacher Tycoon page in 5 languages. Title, description, URL and links unchanged; LIVE button is rel=nofollow. lastmod 2026-11-22.

## 2026-11-24 – Rope Rumble (3D tug of war) + LIVE mode
- New game page `/{lang}/rope-rumble/` in 5 languages (own title, description, FAQ JSON-LD, OG image, card). Added to the games list, nav and sitemap like earlier games. No existing page titles, URLs or links changed.
- Normal mode: red team vs CPU, tap/click/SPACE to pull, 2 rounds per match, levels saved in the browser.
- LIVE mode (`?live=1`, OBS output `&clean=1`): viewers join RED/BLUE by comment keyword (5 languages + emoji), others auto-join the smaller team. Comments and likes add short pull bursts; gifts add extra people to the sender's team until the end of the round at a fixed, stated rate (default 20 coins = 1 person, min 1 per gift, configurable). No chance mechanics.
- Data sources reuse the Teacher Tycoon adapters (simulator, TikFinity, Twitch, YouTube API key, Social Stream Ninja). Nothing passes through PickRadar servers.
- 2026-11-24: Streamer can rename both teams, pick their colours and add extra join words (panel, saved in the OBS link). Viewers join by team name words, 1 / 2 or the extra words. No club names, logos or colours are shipped as presets.
- 2026-11-24: Owner asked to put streamer games in front. Added hub page `/{lang}/streamer-games/` (5 languages, CollectionPage + FAQ JSON-LD), a "Streamer games" band on the home page above the existing games grid, and a first nav link "🔴 Streamer games". Nothing removed or renamed; existing titles and URLs unchanged.
- 2026-11-24: Rope Rumble rules changed to last team standing (owner request): each lost pull sinks the front of the losing team (gift helpers first, ~1/8 of the team in LIVE), match timer (default 3 min LIVE / 2 min normal) decides by sunk count, tie = golden pull. Late viewers join the next match after a 30 s joining window. Page texts updated in 5 languages.

## 2026-11-24 (owner request): Chat FC – live football league for streamers
**Added:** new game page `/{lang}/chat-fc/` in 5 languages (own title, description, VideoGame + FAQ JSON-LD, OG image `og/chat-fc.png`, card `img/chat-fc-card.webp`, script `src/chatfc.js`, texts `src/chatfc.json`). Listed first on the streamer-games hub and in the home streamer band; added to the games list, nav and sitemap like earlier games.
**Game:** 3D football, 90-second matches. Normal mode: tap = pass with the ball / pressing without it, 11 passes → one-on-one tap duel; quick match with levels and a saved 6-team league. LIVE mode: team comment codes (or 1 / 2), every comment is a pass or pressing, comment duel decides goal or save (no randomness for viewers or gifts), diminishing returns + 1.2 s per-user limit, CPU fills in for an unsupported opponent at the chat's level. League of 6/10/18 teams or derby, saved locally; table + top scorers after each match, PNG export. Fixed gift effects (+3 power; star player 10 s, max 3; free kick / keeper mode, max 2). No real clubs, crests or league brands are shipped; streamer types names, sponsor board text with a paid-promotion reminder. Same data sources as Rope Rumble (TikFinity, Twitch, YouTube API, Social Stream Ninja).
**Not changed:** no existing page title, URL or link changed (additive only).
**Checked:** clean build (75 pages), headless play: full LIVE demo match to full time, table and next week; custom team names/codes/sponsor; gifts; normal quick match; no JS errors at 390 px and 1280 px; no horizontal scroll.

## 2026-11-24 (owner request): Chat FC – viewers as players and fans
- LIVE: the 11 players of each team show the names of that team's most active viewers; the stands are recoloured by the fan split; every gift hangs a banner with the sender's name in the stand; a 99+ gifter is the star striker for 10 s and a goal in that time is credited to them (team power effect unchanged: fixed +30%, max 3); crowd meter filled by comments/likes/gifts gives a fixed 6 s +15% "stand on fire" moment. No random effects added.
- Page texts (5 languages) updated to describe this. No title, URL or link changes.

## 2026-11-24 (owner request): Chat Reads – read a book together with the live chat
**Added:** new game page `/{lang}/chat-reads/` in 5 languages (own title, description, VideoGame + FAQ JSON-LD, OG image `og/chat-reads.png`, card `img/chat-reads-card.webp`, script `src/chatreads.js`, texts `src/chatreads.json`, `src/jszip.min.js` (MIT, loaded only when an EPUB is opened)). Listed on the streamer hub and home streamer band after Chat FC; added to games list, nav and sitemap like earlier games.
**Game:** faded page text turns to ink word by word. Normal mode: type the next word (speed + streak). LIVE: viewers comment the next word (in-order mode) or any word on the page (free mode); small words can open by themselves, stuck words skip after a set time, pause after each page for reading aloud, Bookworms ranking saved per book. Fixed gift effects (any gift: next 3 words; 99+ coins: rest of the sentence; supporter name under the page). Books (EPUB/TXT/paste) are parsed in the browser and stored only in localStorage; copyright notice shown in the loader and panel; original sample story in each language. "Stream window" popup for window capture shares the same book.
**Fixed:** Chat FC – a viewer's first comment within the first second after page load was ignored by the rate limit.
**Not changed:** no existing page title, URL or link changed (additive only).

## 2026-11-25 (owner request): layout-shift (CLS) fix on game pages
Cloudflare Web Analytics showed poor CLS on Rope Rumble (#rrHost). Cause: each game's sizing CSS sat in a <style> at the end of <body>, so the game box first rendered with no height and then jumped; in LIVE mode the box also moved to full screen after load. Fix: a small copy of the host CSS is now inlined right before each game box (Istanbul Heat, Red Scarf, Teacher Tycoon, Rope Rumble, Chat FC, Chat Reads), and LIVE pages (`?live=1`) get an `lvpre` class before the box renders so it is full-screen from the first paint. Chat Reads keeps the page text hidden until its font size is fitted. Measured CLS in headless Chrome: 0.24–0.57 → under 0.01 on all game pages. No titles, URLs, links or visible content changed.

## 2026-11-25 (owner request): Chat Reads – ranking and badges
LIVE: the bottom bar shows this stream's top 3 (resets each stream so newcomers can win), a 👑 notice when the lead changes, and badges for the book total (📖 Reader 10, 🐛 Bookworm 50, 🏛️ Librarian 100) next to names and on word chips. Panel option to hide ranking/badges/notices. Page texts (5 languages) updated. No titles, URLs or links changed.

## 2026-11-26 (owner request): Chat Reads – hidden boxes
LIVE: the streamer can hide 1–3 boxes per page (default 1, can be turned off). The viewer whose comment opens a box word gets a pop-up with the next prize from the streamer's list (default prizes are non-monetary, e.g. reading their comment aloud). Gifts and the stuck-word skip never open box words; finders get a 🗝️ next to their name in the ranking. Panel note: prizes must not be money, gifts or coins. Page text (5 languages) gained one line. No titles, URLs or links changed.

## 2026-11-26 · Chat Reads LIVE: league table (season)
- Additive, game-only change (no titles, links or site structure touched). Off by default; the streamer turns it on in the creator panel.
- Live league table on the right (top 10/20/30): this stream, week, month, year, season, plus last week/month/year champions; rotates every 10 s or a fixed period.
- Points: 1 per word opened by a comment, +5 for a hidden box. Gifts give no points (first place cannot be bought).
- Streamer can set a league name, sponsor name and https logo link, and their own prize text for #1 of the week/month/year.
- Data stays in the browser where the game runs (localStorage `cr.league`, days rolled into months after 62 days); saved only with a real stream connection, never in simulation/demo. Backup download/load, new season, table as PNG (1080×1350).
- Panel and "Open stream window" share one table (the stream window records, the panel follows via storage events).
- Fix (all LIVE games): OBS links whose base64 settings contained "+" lost their settings; the parser now restores "+".
- Page text: one LIVE bullet and one FAQ entry in 5 languages on the Chat Reads page.

## 2026-11-26 · Chat Reads: shareable league link
- New panel button "Copy league link": the table (top 30 for week/month/year/season, champions, league name, sponsor name, prize texts) is compressed into the link hash: `/<lang>/chat-reads/#lig=…`.
- Opening the link shows the table inside the existing Chat Reads game box with tabs, "Read it yourself" and "Start your own league" buttons. No new URL, no server storage, hash is not indexed (no SEO impact).
- Shared names and texts pass the same word filter as the stream; logos are not shown in shared links; a note says the streamer shared it and PickRadar does not verify results.

## 2026-12-04 · Chat Reads LIVE: gift goal, supporters, big-gift moments
- Additive, game-only change; no titles, URLs or site structure touched. Goal bar is off by default.
- Gift ladder (fixed, shown in the legend): any gift 3 words, 5+ coins 5 words, 99+ rest of the sentence, 299+ 30 s speed reading (each comment opens one extra word), 999+ turns the page. Thresholds editable (0 = off). Gifts now jump over hidden box words instead of stopping at them; boxes still open only by comment.
- Gift goal bar ("kasa"): gifts fill a shared bar; each goal unlocks a promise the streamer writes (e.g. read in a whisper); `[box 3]` drops hidden boxes. 3/5-minute countdown buttons; reaching the goal in time adds 3 boxes. Reset button. Saved only with a real connection.
- Supporters strip: top 3 gifters of this stream by name (thanks only). Big gifts show a 4-second centre card with sound.
- Policy: gifts still give no league points; nothing is paid out or raffled; panel text tells streamers not to promise money, coins or gifts in return.

## 2026-12-05 · Chat Reads LIVE: phone streaming (TikTok without a computer)
- Additive, game-only change. New source "📱 TikTok · from your phone (Euler Stream, beta)" next to "💻 TikTok · from a computer (TikFinity, beta)".
- Creator enters their TikTok username and their own free Euler Stream key; the page connects to `wss://ws.eulerstream.com` directly from the phone. Key is stored only on that device (never sent to our servers); OBS link shows the key warning.
- Handles Euler close codes: bad key (stop, message), not live yet (retry 15 s), too many connections (retry 30 s), 8-hour lifetime (reconnect). Gift streaks counted once at streak end.
- "📱 Start on this phone" opens the stream view in the same tab (`&phone=1`): keeps the screen awake (Wake Lock) and goes full screen on the first tap.
- Fix: the connect button label in the source list now targets the right button.
- Page text: one LIVE bullet in 5 languages about phone streaming.

## 2026-12-05 · Chat Reads LIVE: built-in Turkish book (Nasreddin Hoca)
- Additive. Panel button "📚 Nasreddin Hoca" (Turkish UI) and `cfg.book = 'hoca'` load ten classic Nasreddin Hoca tales retold in our own words (folk tradition, no copyrighted text). Progress is remembered per book.

## 2026-12-05 · Chat Reads LIVE: soft reading music + long public-domain Turkish books
- Additive, game-only. Optional "🎵 soft reading music" (off by default): generated live in the browser with Web Audio (slow pad + piano, A minor/C major), volume slider; nothing recorded or licensed.
- Two longer Turkish books, fetched only when chosen: `/books/kurk-mantolu-madonna.json` (Sabahattin Ali, 1943 first-edition text from Vikikaynak; author died 1948 → public domain in Turkey since 2019) and `/books/omer-seyfettin.json` (18 stories; author died 1920). Texts taken from the public-domain Vikikaynak transcriptions (source revision links kept in each file). JSON files, not HTML pages: no new indexable pages, no sitemap change.

## 2026-12-05 · Chat Reads LIVE: landscape stream layout
- When the stream view is wider than tall (phone turned sideways for TikTok's landscape mobile-game LIVE, or a 16:9 OBS source), the game scales to the width and hides the long legend so the page and the league table fill the frame. Portrait is unchanged.

## 2026-12-06 — Chat Reads: AI page reader, gift actions, supporters league, English long books
- Additive only (no titles, URLs, links or site structure changed).
- LIVE: optional AI page reader (device speechSynthesis, nothing sent to a server). When a page is finished the page is read aloud sentence by sentence with word highlight and music ducking, then the next page opens. Comments are ignored while it reads; safety time limit if the voice never ends.
- LIVE: gift → action table by gift name (help: words / sentence / page / speed; harmless timed sabotage: scramble, lock 15 s, unlock, blur 10 s, mirror 10 s; any other text = a dare card for the streamer). Shown on stream under the league. Effects are fixed; no money, coins, prizes or chance. Unmapped gifts keep the coin ladder.
- League: 💎 Supporters view (this stream / this week), recognition only, stored per day like the reader league. Optional toggle so gift-opened words also give reader points (off by default, with a warning when prizes are given).
- Books: The Adventures of Sherlock Holmes and Alice's Adventures in Wonderland (Project Gutenberg #1661 and #11, public domain) as /books/*.json with lang "en"; buttons in every UI language.

## 2026-12-07 — Chat Reads: AI host voice
- Additive only. Optional, off by default (panel toggles): spoken welcome for viewers who join (grouped, at most one every 12 s), thank-you for gifts and follows by name, a short game explainer every N minutes, and a fixed answer to "how do I play?" comments (at most every 45 s).
- Uses the device voice (speechSynthesis); never speaks over the page reading; names with profanity, links or long numbers are not read aloud (generic line instead). Join events added for Euler Stream (WebcastMemberMessage) and TikFinity (member).
- 2026-12-07 follow-up: the host voice answers each viewer in the language they write in (Turkish, English, Spanish, Portuguese, Indonesian) when the device has a voice for it; otherwise the stream language.
