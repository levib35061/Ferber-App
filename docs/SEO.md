# SEO for ferbertimer.com: state, results and what to do next

Written for the next session (or person) picking this up. For AI assistants (ChatGPT, Claude,
Perplexity) see `docs/AI_VISIBILITY.md`; for launch tasks see `docs/MARKETING_TODO.md`. This page
is about **Google and Bing search**. Keep the log at the bottom up to date.

## The short version (as of Dec 3, 2026)

- The site went live Nov 16 (19 pages, static HTML on GitHub Pages, DNS at Cloudflare, not
  proxied). Google started showing it on Nov 18; Bing indexed the home page by Nov 25 and had
  discovered but not yet crawled the other pages (Dec 1).
- It's working and still early. 263 Google impressions and 3 clicks in the first 16 days;
  position on the days' average improved from ~32 to ~11 in the last week.
- **Standing decision: change nothing on the pages while they are settling** (Google's core-updates
  guidance, `docs/MARKETING_TODO.md`). Review again **around Dec 9** (see "Next check").
- The app (App Store id 6836394392) was waiting for Apple review on Dec 3. When it goes live, run
  `python3 tools/site/app_links.py live`, then `python3 tools/site/indexnow.py`.

## Rules (don't break these)

- Every visitor and every bot sees the same content. No hidden text, no cloaking, no pages for
  bots only (`AGENTS.md`, `docs/AI_VISIBILITY.md`).
- No keyword stuffing, no thin pages written for rankings, no deleting pages to chase a ranking.
  Pages exist to answer a parent's real question (the guides are checked against sources).
- The site must stay accurate: the chart matches `FERBER_DEFAULT_CHART` (a test fails if not),
  price is $2.99, claims about other apps come from their US App Store listing and are dated.
- Don't put the user's name on the site (byline links to `about.html`).

## How the site is set up (technical SEO, all done)

| Thing | Where / status |
| --- | --- |
| Sitemap | `site/sitemap.xml` (19 URLs). New pages must be added. Submitted in both Search Console and Bing. |
| robots.txt | `site/robots.txt`: allow everything, points to the sitemap. AI crawlers are allowed on purpose. |
| Canonicals, titles, descriptions | On every page. Titles end with `\| Check In`. |
| Structured data | Home page (software app, FAQ). App link block switches with `tools/site/app_links.py`. |
| llms.txt | `site/llms.txt` lists every page, price and the plain-text copies. |
| Markdown copies | `site/<page>.md`, regenerated with `python3 tools/site/markdown.py` (`--check` verifies). Run after every page edit. |
| IndexNow | `python3 tools/site/indexnow.py [page.html ...]`. Run **after** a deploy. Key file `site/13759054ef2113f13390855b44792667.txt` (public on purpose). Last run: Dec 1, 19 URLs, accepted (HTTP 200). |
| Search Console | Domain property verified; sitemap read OK. |
| Bing Webmaster Tools | Imported from Search Console; sitemap added; IndexNow connected. Has an **AI Performance** report (Copilot citations). |
| Cloudflare | DNS only (grey cloud). GitHub Pages has no logs. See `docs/AI_VISIBILITY.md` for the crawler-visibility option. |

Cloudflare "Search for Agents" (announced Nov 25) was looked at and **skipped for now**: it needs the
domain proxied (orange cloud), 19 pages are easy for agents to read, and it's too new to know if
assistants use it. Revisit with the proxying decision, a month or two after launch.

## Pages and what they target

| Page | Targets | Notes (Dec 3) |
| --- | --- | --- |
| `index.html` | "ferber method app", brand | Position ~25 on 23 impressions; Google AI features cite it |
| `chart.html` (+ `ferber-method-chart.pdf`) | "ferber method chart", "ferber chart", "pdf", "check in times" | Biggest recent mover: impressions 14 → 46, position 33 → 25 |
| `timer.html` | "ferber method timer", "free ferber timer" | Position ~4.7–6.4 for its main search, few impressions |
| `ferber-method-night-by-night.html` | night-by-night schedule | Position ~10, few impressions |
| `ferber-method-night-wakings-and-feeds.html` | 2am waking, feeds | Position ~13.6; got the Dec 1 click (Spain) |
| `ferber-method-not-working.html` | "not working" | Position ~9.5, few impressions |
| `ferber-check-ins-and-partners.html` | check-in length, partners | Position ~12 on 31 impressions |
| `ferber-method-after-illness-travel.html` | restarting after illness/travel | Best page: position ~7.7, 57 impressions, first click |
| `ferber-method-naps.html` | naps | **Most shown page after the above (44) but position ~61**: biggest opportunity |
| `ferber-vs-cry-it-out.html` | comparison | Position ~55; competes with ParentData, Sleep Lady, Psychology Today |
| `ferber-method-shared-room-siblings-twins.html` | twins/shared room | Position ~50 on 6 impressions; page is new |
| `ferber-method-grandparents-sitters-daycare.html` | caregivers | Not yet seen in Google |
| `ferber-timer-apps-compared.html` | "best ferber app" | Position ~8.5 on 4 impressions; rewritten Nov 19 |
| `about.html`, `press.html`, `help.html`, `privacy.html` | trust pages | Seen occasionally |

## Results log (Google Search Console, "Last 28 days" exports)

Export path: Search Console → Performance → Export → Download Excel. The zip/xlsx has Queries,
Pages, Countries, Devices and a daily Chart. Search Console runs about two days behind.

| Export date | Data through | Impressions (cumulative) | Clicks | Notes |
| --- | --- | --- | --- | --- |
| Nov 25 | Nov 23 | 67 | 1 | First impressions Nov 18. First click Nov 21 on the illness/travel page. |
| Nov 27 | Nov 25 | 100 | 2 | "ios alternative" click (home page, one-off, position 1). "ferber method timer" at position 5. |
| Dec 1 | Nov 29 | 194 | 2 | Daily impressions ~17–33. Naps page most shown, at position ~60. |
| Dec 3 | Dec 1 | 263 | 3 | Daily 34 and 35 on Nov 30 / Dec 1; daily avg position 19 then 11. Click from Spain on the night-wakings page. |

Patterns so far: mobile does far better than desktop (position ~8–18 vs ~43–48), US is ~65% of
impressions, then UK, Canada, Brazil, Australia (the UK/AU keyword work fits). Big head terms
("ferber method" ~99, "ferber method chart" ~49, "ferber intervals" ~75) are normal for a
two-week-old domain; specific long-tail searches rank first.

**Google AI features** (AI Overviews / AI Mode): 14 impressions, 1 click by Dec 1. Cited pages:
home, `chart.html`, illness/travel, twins, `help.html`.

**Bing** (Webmaster Tools exports): search impressions 2 → 10 (Nov 29 → Dec 1), 1 click.
**AI Performance: Copilot cited the site on Nov 29 (3 citations, 1 page) and Dec 1 (2, 1 page).**
Which page isn't known yet: open Bing Webmaster → AI Performance → pages, and add it here.
Bing URL Inspection on Dec 1: home page indexed; `timer.html` "Discovered but not crawled"
(discovered Nov 17; normal for a new site; indexing was requested).

## Next check: around Dec 9 (and then every one to two weeks)

1. Export Search Console (Performance, last 28 days, plus the Generative AI features report) and
   Bing (Search Performance, AI Performance). Add a row above.
2. Compare with Dec 3. Things to look at, in this order:
   - Did `ferber-method-naps.html` move from ~60? If it is still stuck, it's the best page to
     strengthen (more specific, useful content on the searches it already shows for:
     "ferber method naps", "ferber for naps", "ferber naps"). Not before.
   - Did "ferber method chart" move from ~49 toward 20–30?
   - Is `timer.html` indexed in Bing? Which page did Copilot cite?
   - Is there a Google core update in progress? (Search Status Dashboard.) If so, don't react until it ends plus a week (steps in `docs/MARKETING_TODO.md`).
3. After the App Store link goes live: pages link to the app (`app_links.py live`); check clicks
   from the site to the App Store (campaign links are in `docs/MARKETING_TODO.md`).
4. Also run the AI check in `docs/AI_VISIBILITY.md`.

## Things worth doing (none urgent, none done unless ticked)

- [ ] Bing: "Request indexing" on `chart.html`, `ferber-timer-apps-compared.html`, the night-wakings,
      illness/travel, check-ins-and-partners and not-working pages (Bing allows ~10 a day).
- [ ] Backlinks are the real lever for a new site: sleep-consultant pages, roundups, Product Hunt,
      AlternativeTo (`docs/OUTREACH.md`, `docs/LAUNCH_COPY.md`, outreach from Dec 1 onward).
      Ask them to link to the **specific guide** that fits (chart, night wakings, twins), not only the home page.
- [ ] After launch: add the App Store link and "Download on the App Store" button (script does it),
      then re-run IndexNow.
- [ ] If the naps page stays low after the Dec 9 check: a deeper, more specific naps guide section
      (answer real parent questions: when to start, what to do with short naps, how it differs from nights).
- [ ] Optionally: Cloudflare proxied + AI Crawl Control for crawler visibility (see AI_VISIBILITY.md).

## Don't

- Don't re-submit or "refresh" pages just to nudge Google; use IndexNow only for real changes.
- Don't buy links, swap links or use comment spam; it will hurt a new domain.
- Don't judge anything on a single day's numbers: daily impressions here are tens, not thousands.
