# Israeli / Hebrew cybersecurity news sources for Hakira's news page, and the Israeli legal position on syncing them

> **Verification status (read first).** The brief asked for every feed URL to be verified by fetching it. **No feed URL in these notes could be fetched directly from this research session.** The session's egress proxy refused a CONNECT to every target host (`curl: (56) CONNECT tunnel failed, response 403`) for geektime.co.il, calcalist.co.il, ynet.co.il, globes.co.il, themarker.com, haaretz.co.il, rss.walla.co.il, pc.co.il, israeldefense.co.il, techtime.co.il, digitalwhisper.co.il, hwzone.co.il, maariv.co.il, israelhayom.co.il, research.checkpoint.com, blog.checkpoint.com, jpost.com, timesofisrael.com, calcalistech.com, clearskysec.com, infostealers.com, www.gov.il and cert.gov.il. WebFetch also failed (`getaddrinfo ENOTFOUND … outside the session's allowed network domains`) for www.geektime.co.il, www.ynet.co.il, research.checkpoint.com and www.pc.co.il. These hosts must be allowed in the session's network settings before anyone can do a live check.
> As a substitute, each URL below is graded by **real-world corroboration**: exact URL strings found in public GitHub code via the GitHub code-search API (feed readers, calibre recipes, threat-intel aggregators). Two 2026 third-party feed-health logs were especially useful: `zehlima/blog-criia-rss` (monitoring run of 2026-09-14) and `pulsedive/certrss` (CERT registry of 2026-08-16). "Corroborated" means "used by several independent projects, some recently". It does **not** mean "fetched and confirmed today". Item counts, posting frequency, full-text vs. excerpt and caching headers could not be observed for any feed.

## 1. INCD (מערך הסייבר הלאומי) and CERT-IL: where alerts are published, and whether there is a machine-readable channel

### Takeaway
CERT-IL alerts are published on gov.il as numbered PDFs (and some HTML pages) under the INCD office. The best machine-readable candidates are gov.il's own **PublicationApi RSS endpoint** for the INCD office ID and the **PublicationApi/Index JSON** endpoint. Both are unverified, and both sit behind a Cloudflare JS challenge that returns HTTP 403 to non-browser clients in several 2026 reports. No official INCD Telegram or WhatsApp channel, email list or documented public API was found.

### Cited Findings
**Where alerts live (HTML/PDF):**
- CERT-IL alerts are PDFs at `https://www.gov.il/BlobFolder/reports/alert_NNNN/he/ALERT-CERT-IL-W-NNNN.pdf`. Examples:
  - ALERT-CERT-IL-W-1662: brute-force, password spraying and unpatched vulnerabilities, Nov 2023 — [gov.il PDF](https://www.gov.il/BlobFolder/reports/alert_1662/he/ALERT-CERT-IL-W-1662.pdf)
  - W-1755: TellYouThePass ransomware, 30/06/2024 — [gov.il PDF](https://www.gov.il/BlobFolder/reports/alert_1755/he/ALERT-CERT-IL-W-1755.pdf)
  - W-1876B: original version dated 8/5/25 — [gov.il PDF](https://www.gov.il/BlobFolder/reports/alert_1876b/he/ALERT-CERT-IL-W-1876B.pdf)
  - W-1912: HTTP/2 vulnerability — [gov.il PDF](https://www.gov.il/BlobFolder/reports/alert_1912/he/ALERT-CERT-IL-W-1912.pdf)
  - W-1967: device hygiene / BeyondTrust advisory — [gov.il PDF](https://www.gov.il/BlobFolder/reports/alert_1967/he/ALERT-CERT-IL-W-1967.pdf)
- Alerts are marked TLP:CLEAR and give the contact address 119@cyber.gov.il — [ALERT-CERT-IL-W-1876B](https://www.gov.il/BlobFolder/reports/alert_1876b/he/ALERT-CERT-IL-W-1876B.pdf). (Search-engine extraction only; the PDF text was partly garbled.)
- Some alerts also have HTML pages at `gov.il/he/pages/alert_NNNN`; alert PDFs cross-reference alert_1886 and alert_1962 — (search-result summary of the gov.il alert PDFs above; not opened directly).
- CERT unit page: "המרכז הארצי לניהול אירועי סייבר (CERT)". It handles civilian-sphere cyber incidents, sits in Beersheba and is part of INCD — [gov.il unit_cert_il](https://www.gov.il/he/departments/Units/unit_cert_il)
- The Technion's security-alerts page links to INCD alerts through a gov.il publications collector filtered by `publicationType=f2d28b83-ce5f-4ce3-a164-3fd0383b405a` (with skip/limit paging) — [Technion CIS security alerts](https://cis.technion.ac.il/en/security-alerts/). The exact full URL was seen only in a search summary.
- The INCD office ID on gov.il is `4bcc13f5-fed6-4b8c-b8ee-7bf4a6bc81c8`. It appears in `https://www.gov.il/he/collectors/publications?officeId=4bcc13f5-fed6-4b8c-b8ee-7bf4a6bc81c8` — [scafroglia93/blocklists](https://github.com/scafroglia93/blocklists)
- Volume: INCD issued 367 "alerts & warnings to the economy" in 2023 — [INCD yearly summary 2023 (EN)](https://www.gov.il/BlobFolder/news/booklet_yearly_summary_2023/en/booklet_yearly_summary_2023_eng.pdf)

**Machine-readable candidates (none fetched):**
- **RSS:** `https://www.gov.il/he/api/PublicationApi/rss/4bcc13f5-fed6-4b8c-b8ee-7bf4a6bc81c8`
  - Listed as CERT-IL's RSS (Hebrew, "English? No") in the CERT RSS directory — [pulsedive/certrss README](https://github.com/pulsedive/certrss/blob/HEAD/README.md)
  - Used as a live feed in a threat-intel report fetcher — [mthcht/ThreatIntel-Reports fetch_report_links.py](https://github.com/mthcht/ThreatIntel-Reports/blob/HEAD/automated/fetch_report_links.py)
  - Also listed in [tximista64/Augur](https://github.com/tximista64/Augur)
  - **Warning sign:** the README row for CERT-IL has an empty "Last Updated" cell, while most other rows read 2026-08-16. In the 2026-08-16 re-validated registry, CERT-IL's `news_RSS` and `alert_RSS` fields are empty, so the feed was dropped or could not be validated — [pulsedive/certrss cert-registry-2026-08-16.csv](https://github.com/pulsedive/certrss/blob/HEAD/data/cert-registry-2026-08-16.csv)
  - The same `PublicationApi/rss/{GUID}` pattern is used for other government offices, e.g. `.../PublicationApi/rss/0caee7eb-1ebb-4c12-9ed8-7dce94badcb2` ("פרסומים - מדינת ישראל") — [ThUnD3r-Gr33n/Slixfeed](https://github.com/ThUnD3r-Gr33n/Slixfeed)
- **JSON (publications):** URL template `https://www.gov.il/he/api/PublicationApi/Index?limit={limit}&OfficeId={office_id}&publicationType={publication_type}&skip={skip}` — [OpenBudget/budgetkey-data-pipelines](https://github.com/OpenBudget/budgetkey-data-pipelines)
- **JSON (legacy collectors):** `https://www.gov.il/CollectorsWebApi/api/DataCollector/GetResults?CollectorType=…&officeId=…&limit=…` — [OpenBudget/budgetkey-data-pipelines](https://github.com/OpenBudget/budgetkey-data-pipelines)
  - Another project calls the `CollectorsWebApi` path "legacy" — [zomer-g/ckan-version-tracker](https://github.com/zomer-g/ckan-version-tracker)
  - Another mentions a move from `www.gov.il/CollectorsWebApi` to `openapi-gc.digital.gov.il` — [whiletrue-industries/rebuilding-bots](https://github.com/whiletrue-industries/rebuilding-bots)
  - gov.il exposes a `CollectorsWebApi/client-config.js` that scripts read on each run — [yoavweizman94-cmyk/DAILY-BRIEF](https://github.com/yoavweizman94-cmyk/DAILY-BRIEF)
- **JSON (INCD "cybernews" dynamic collector):** `https://www.gov.il/he/api/DataGovProxy/GetDGResults?CatalogId=cybernews&Limit=20&Offset=0`, registered as category `cyber_advisory`, region IL, for INCD — [scalytics/kafSIEM source_registry.json](https://github.com/scalytics/kafSIEM/blob/HEAD/registry/source_registry.json). Only one project uses it.
- **Bot protection on gov.il (important for server-side polling):**
  - `curl` on any `www.gov.il/he/pages/...` page returns HTTP 403 with a Cloudflare "Just a moment..." JS challenge, and WebFetch gets the same 403 — [danielrosehill/Israeli-Elections-2026](https://github.com/danielrosehill/Israeli-Elections-2026)
  - The same 403 happens "even from an Israeli IP" — [danielrosehill/Israel-Research-Skills](https://github.com/danielrosehill/Israel-Research-Skills)
  - The gov.il `PublicationApi` "answers 403 'Just a moment...' / 'Attention Required! | Cloudflare'" even with Chrome impersonation — [thomasdalton9/Energy-public](https://github.com/thomasdalton9/Energy-public)
  - "HTTP 403 to `curl` and to WebFetch, readable in a real browser" (research date 2026-10-07) — [ThomasMoreAI/legal-skills-open](https://github.com/ThomasMoreAI/legal-skills-open)
  - The INCD English landing page returned "HTTP 403 to a plain fetch" — [danielmiessler/Substrate](https://github.com/danielmiessler/Substrate)
  - **Conflicting report:** "gov.il … return Cloudflare 403 to curl but 200 via reader/webfetch" — [chaim-chv/tofes101](https://github.com/chaim-chv/tofes101)
- The old `cert.gov.il` site hosted alerts such as `cert.gov.il/Updates/Alerts/SiteAssets/CERT-IL-ALERT-W-120.pdf` (an OilRig/Iran report) — [RedDrip7/APT_Digital_Weapon](https://github.com/RedDrip7/APT_Digital_Weapon). One 2026 project says it will switch "once cert.gov.il publishes a stable feed URL", i.e. it found none — [StavEitam/VeriCheckyBot](https://github.com/StavEitam/VeriCheckyBot)
- data.gov.il runs a CKAN API (e.g. `https://data.gov.il/he/api/3/action/datastore_search?resource_id=…`) — [fullstack-Ashquelon-Carmiel-2024 example](https://github.com/fullstack-Ashquelon-Carmiel-2024/Web-2024-08-01-react-nodeJS-auth-and-mongoose). No INCD alerts dataset on data.gov.il was found.

**Other channels / 119 / SMB guidance:**
- Web search found no official INCD Telegram or WhatsApp channel. INCD appears in news about WhatsApp-borne phishing and threatening messages, and reports say the public can report through the 24/7 hotline 119 — [JNS](https://www.jns.org/israel-news/israel-sees-surge-in-iranian-cyberattacks-aimed-at-government-defense-figures-media); [JPost](https://jpost.com/israel-news/article-894368); [Times of Israel](https://www.timesofisrael.com/police-dont-answer-calls-from-unknown-foreign-numbers-amid-potential-hack-attempt/)
- INCD published "7 iron rules" of cyber protection for small and medium businesses. The same article says businesses with 5–20 employees are the most frequently hit among those exposed to attacks. The rules themselves were truncated in the search result — [ICE Digital & Tech](https://www.ice.co.il/digital-140/news/article/997997)
- The INCD cyber-event report service page is `https://www.gov.il/he/service/cyber-event-report` — [skills-il/security-compliance](https://github.com/skills-il/security-compliance)

### Inferences
- The most promising automatic source for CERT-IL alerts is the gov.il PublicationApi: either the RSS URL for office `4bcc13f5-…`, or the JSON `PublicationApi/Index` filtered by that OfficeId and the alerts `publicationType` (`f2d28b83-…`). Hakira's poller should expect Cloudflare 403s from datacenter IPs, though. Options:
  - test from the production egress IP;
  - fall back to a headless browser on a low cadence (e.g. 2–4×/day);
  - ask INCD for whitelisting or an official feed (INCD exists to serve the economy, and Hakira is a natural distribution partner).
- Alert IDs are sequential (1662 in Nov 2023 → 1967 in late 2025/2026). A fallback that checks for `alert_{N+1}` PDFs is technically possible, but it is brittle, goes through the same Cloudflare front, and should only be a last resort.
- INCD alerts are Hebrew-only PDFs. For an in-app card, Hakira would store the alert number, title, date and link, and generate its own short summary.

### Gaps
- Not verified live: the PublicationApi RSS, PublicationApi/Index JSON, the DataGovProxy "cybernews" catalog, and the exact alerts-collector page URL. The registry evidence suggests the RSS may have stopped validating by Aug 2026.
- No official INCD Telegram/WhatsApp channel or email subscription list was found. The INCD English pages could not be fetched.
- Could not confirm whether INCD alerts carry an explicit reuse licence. gov.il's own portal terms of use were not found (see section 4).
- The INCD SMB guide's exact URL and content were not retrieved.

## 2. Hebrew tech/cyber news sites with RSS

### Takeaway
Most major Hebrew outlets expose RSS. URL patterns are well established and used by many independent projects, and several have tech-section feeds:
- ynet דיגיטל `StoryRss544`
- Globes גלובסטק `iID=594`
- Calcalist tech `L-3778` / `L-3928`
- Walla TECH `feed/4000`
- TheMarker `tm-technation`
- WordPress feeds for Geektime, People & Computers, Techtime and HWZone

None of these is a dedicated cyber feed, so Hakira must keyword-filter. No feed was fetched, so frequency and full-text status are unknown.

### Cited Findings
**ynet (Hebrew)** — pattern `https://www.ynet.co.il/Integration/StoryRss{ID}.xml`:
- `StoryRss2.xml` (main news) is the most-used ynet feed in public code (40+ code hits) — e.g. [5c077m4n/il-news-mcp](https://github.com/5c077m4n/il-news-mcp), [neshkoli/MMM-IsraelNews](https://github.com/neshkoli/MMM-IsraelNews)
- `StoryRss1854.xml` (מבזקים / breaking) — [neshkoli/MMM-IsraelNews](https://github.com/neshkoli/MMM-IsraelNews), [barlevalon/mklat.news](https://github.com/barlevalon/mklat.news)
- **`StoryRss544.xml` = tech section.** Calibre labels it "כל ערוץ המחשבים" — [kovidgoyal/calibre ynet.recipe](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/ynet.recipe). Other projects label it the same way:
  - "Ynet – דיגיטל" — [SepehrMohammady/FeedWell](https://github.com/SepehrMohammady/FeedWell/blob/HEAD/src/data/curatedFeeds.js)
  - "ynet דיגיטל – מדור הטכנולוגיה של ynet" — [netanelyan/openfrequency-teder](https://github.com/netanelyan/openfrequency-teder/blob/HEAD/src/sources/catalog.js)
  - `{slug:"digital", id:"StoryRss544", name:"דיגיטל"}` — [sagivo/ynet-clean](https://github.com/sagivo/ynet-clean)
- `StoryRss550.xml` is labelled "כל ערוץ הרכב" (cars) in calibre — [kovidgoyal/calibre ynet.recipe](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/ynet.recipe). Not relevant.

**Globes** — pattern `https://www.globes.co.il/webservice/rss/rssfeeder.asmx/FeederNode?iID={ID}`:
- **`iID=594` = "גלובסטק" (hi-tech).** A captured Globes HTML page carries the publisher's own autodiscovery tag `<link rel="alternate" type="application/rss+xml" title="[RSS] גלובסטק" href="…FeederNode?iID=594">` — [p-ai-org/p-web](https://github.com/p-ai-org/p-web). Calibre uses the same label — [kovidgoyal/calibre globes_co_il.recipe](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/globes_co_il.recipe)
- `iID=2`, `iID=585` ("[RSS] שוק ההון" per an autodiscovery tag in [sam-muldrow/algophish](https://github.com/sam-muldrow/algophish)) and `iID=1725` are widely used. Labels for 2 and 1725 were not captured.
- There are also keyword feeds, `…/FeederKeyword?iID={ID}` — [kovidgoyal/calibre globes_co_il.recipe](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/globes_co_il.recipe). This raises the question of whether a "סייבר" keyword feed exists; it was not found.
- An RSS index page exists at `https://www.globes.co.il/rss/` — [JacobTheJacobs/israel-newspapers-rss-mcp](https://github.com/JacobTheJacobs/israel-newspapers-rss-mcp)

**Calcalist** — pattern `https://www.calcalist.co.il/GeneralRSS/0,16335,L-{ID},00.xml`:
- `L-8` is the main feed — [nusquama/n8nworkflows.xyz "Daily Israeli Economic Newsletter using RSS and GPT-4o"](https://github.com/nusquama/n8nworkflows.xyz)
- **`L-3778` "חדשות טכנולוגיה"** and **`L-3928` "הייטק והון סיכון"**, plus `L-3772` משפט and `L-4471` תקשורת — [kovidgoyal/calibre calcalist.recipe](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/calcalist.recipe). The recipe's age is unknown; Calcalist migrated platforms, so these section IDs are the least certain.

**Walla:**
- `https://rss.walla.co.il/feed/1` (also `?type=main`) is the main feed — [5c077m4n/il-news-mcp](https://github.com/5c077m4n/il-news-mcp), [kovidgoyal/calibre walla.recipe](https://github.com/kovidgoyal/calibre/blob/HEAD/recipes/walla.recipe)
- `feed/22` is heavily used (label not captured).
- **`https://rss.walla.co.il/feed/4000` = "וואלה TECH"** — [SepehrMohammady/FeedWell](https://github.com/SepehrMohammady/FeedWell/blob/HEAD/src/data/curatedFeeds.js). Only 3 code hits, so corroboration is weak.

**TheMarker / Haaretz** (`/srv/` endpoints):
- **`https://www.themarker.com/srv/tm-technation`**, labelled "דה מרקר - היי-טק" / "TechNation" — [ThUnD3r-Gr33n/Slixfeed](https://github.com/ThUnD3r-Gr33n/Slixfeed), [TomerShech/shai](https://github.com/TomerShech/shai)
- Also `tm-all-articles`, `tm-news`, `tm-markets` — [TomerShech/shai](https://github.com/TomerShech/shai), [5c077m4n/il-news-mcp](https://github.com/5c077m4n/il-news-mcp)
- Haaretz: `https://www.haaretz.co.il/srv/htz---all-articles` (38 hits) and `https://www.haaretz.co.il/srv/rss---feedly` (21 hits) — [SepehrMohammady/FeedWell](https://github.com/SepehrMohammady/FeedWell), [benefron/israel-news-digest](https://github.com/benefron/israel-news-digest)
- No Haaretz/TheMarker cyber-specific feed was found.

**Maariv:**
- `https://www.maariv.co.il/Rss/RssChadashot` and `https://www.maariv.co.il/Rss/RssFeedsMivzakiChadashot` are the most used; there are also `RssFeedsPolitiMedini` and `RssFeedsChadashotBaOlam` — [neshkoli/MMM-IsraelNews](https://github.com/neshkoli/MMM-IsraelNews), [5c077m4n/il-news-mcp](https://github.com/5c077m4n/il-news-mcp)
- No Maariv tech/cyber feed was found.

**Israel Hayom:**
- `https://www.israelhayom.co.il/rss.xml` (48 hits) — [5c077m4n/il-news-bot](https://github.com/5c077m4n/il-news-bot)
- The English site is `https://www.israelhayom.com/feed/` — [vandenbroucke/rss-news-list](https://github.com/vandenbroucke/rss-news-list)
- No tech-section feed was found.

**Geektime:**
- `https://www.geektime.co.il/feed/` (WordPress) — [RajwanYair/FamilyDashBoard](https://github.com/RajwanYair/FamilyDashBoard/blob/HEAD/worker/src/utils/allowlists.ts), [yazanateer/tech-news-intelligence](https://github.com/yazanateer/tech-news-intelligence/blob/HEAD/scripts/seed_sources.py), [bolcancode-maker/vox-feeds](https://github.com/bolcancode-maker/vox-feeds/blob/HEAD/hebrew_feeds.opml.xml)
- A Geektime article URL appears in a 2026-09-14 trends report of a feed-collecting pipeline, which suggests Geektime content was being ingested then — [zehlima/blog-criia-rss](https://github.com/zehlima/blog-criia-rss)
- No category feed (e.g. cyber) was found in public code. Category pages such as `/category/startup/` and `/category/development/` exist — [YonatanBenezra/Bina-kidum](https://github.com/YonatanBenezra/Bina-kidum)

**People & Computers (אנשים ומחשבים):**
- `https://www.pc.co.il/feed/` — listed in a cyber-media source list, [grimland-cyber/media sources.json](https://github.com/grimland-cyber/media/blob/HEAD/sources.json), and in the active feed list of the 2026 RSS pipeline, [zehlima/blog-criia-rss data/feeds.json](https://github.com/zehlima/blog-criia-rss/blob/HEAD/data/feeds.json)
- It was not in that pipeline's 2026-09-14 error logs (only an indirect signal) — [zehlima/blog-criia-rss feed_errors](https://github.com/zehlima/blog-criia-rss/blob/HEAD/reports/monitoring/2026-09-14_1200_BRT/feed_errors.md)
- No `/category/…/feed/` usage was found.

**Techtime:**
- `https://techtime.co.il/feed/` — [zehlima/blog-criia-rss data/feeds.json](https://github.com/zehlima/blog-criia-rss/blob/HEAD/data/feeds.json), [SepehrMohammady/FeedWell](https://github.com/SepehrMohammady/FeedWell)

**HWZone:**
- `https://hwzone.co.il/feed/` — [zehlima/blog-criia-rss data/feeds.json](https://github.com/zehlima/blog-criia-rss/blob/HEAD/data/feeds.json), [grimland-cyber/media](https://github.com/grimland-cyber/media/blob/HEAD/sources.json)

**Other Hebrew tech feeds seen:**
- Gadgety: `https://www.gadgety.co.il/feed/` — [zehlima/blog-criia-rss](https://github.com/zehlima/blog-criia-rss/blob/HEAD/data/feeds.json)
- HT Mag: `https://www.htmag.co.il/xml-feed/articles.xml` — [bolcancode-maker/vox-feeds](https://github.com/bolcancode-maker/vox-feeds/blob/HEAD/hebrew_feeds.opml.xml)
- ICE: `https://www.ice.co.il/rss/all` — [RajwanYair/FamilyDashBoard](https://github.com/RajwanYair/FamilyDashBoard/blob/HEAD/worker/src/utils/allowlists.ts)
- Mako / N12: `https://rcs.mako.co.il/rss/news-military.xml`, `news-israel.xml` — [nimrodyar/Topline](https://github.com/nimrodyar/Topline)

**Israel Defense (Hebrew):**
- No Hebrew RSS URL was found in public code. A Hebrew "סייברטק" category exists under the `/en/` path (`/en/קטגוריות/סייברטק`) — [p-ai-org/p-web](https://github.com/p-ai-org/p-web)
- Others reach it through Google News RSS: `https://news.google.com/rss/search?q=site:israeldefense.co.il&hl=he&gl=IL&ceid=IL:he` — [Theicd/GROVEEMODEL](https://github.com/Theicd/GROVEEMODEL)

### Inferences
- A practical Hebrew starting set (all still to be verified from production):
  - ynet `StoryRss544`
  - Globes `iID=594`
  - Calcalist `L-3778`, falling back to `L-8` plus filtering
  - TheMarker `tm-technation`
  - Walla `feed/4000`
  - Geektime `/feed/`
  - pc.co.il `/feed/`
  - Techtime `/feed/`
  - HWZone `/feed/`
- Because none of these is cyber-only, Hakira's existing topic tagger needs Hebrew keywords: סייבר, האקרים, פריצה, דליפה, כופרה/כופר, פישינג/דיוג, התחזות, מתקפה, מערך הסייבר, איראן, Microsoft/מיקרוסופט 365, גוגל, וורדפרס, חולשה, עדכון אבטחה, הונאה. Expect low volume per feed after filtering.
- Ynet, Globes and Calcalist feeds historically carried short descriptions rather than full text. This is background knowledge only; it was not observed in this research. Store only the feed's own title and description, cut to a short excerpt.
- Google News RSS (`news.google.com/rss/search?q=site:<domain>+סייבר&hl=he&gl=IL&ceid=IL:he`) is a fallback for sites without feeds. Google's terms and the redirect-wrapped links are separate concerns that were not researched here.

### Gaps
- Not verified by fetching: every URL in this section. Item counts, posting frequency, language tags, full-text vs. excerpt, and current HTTP status are unknown.
- Labels were not found for Globes `iID=2` and `1725`, or Walla `feed/22`.
- No cyber-specific Hebrew feed was found at any outlet. Nothing at all was found for "ICT News", Digital Whisper (no RSS evidence; it has historically been a periodic PDF e-zine, and its current status is unknown), or Maariv/Haaretz/Israel Hayom cyber sections.

## 3. English-language Israeli security sources

### Takeaway
Check Point Research's feed is the strongest corroborated Israeli English security feed. Israel Defense has an English RSS feed plus a cyber taxonomy feed. Ynetnews, JPost and Times of Israel have general feeds. Calcalist's English Ctech appears to have **no working RSS**, with repeated 404 reports through Sept 2026. Times of Israel topic feeds returned 403 to automated clients in Sept 2026.

### Cited Findings
- **Check Point Research:** `https://research.checkpoint.com/feed/` is the most-used Israeli security feed in public threat-intel aggregators (45+ code hits) — [Ethan-Andrews/ThreatIntel-Aggregator](https://github.com/Ethan-Andrews/ThreatIntel-Aggregator), [JMousqueton/CTI-MSTeams-Bot](https://github.com/JMousqueton/CTI-MSTeams-Bot). The `blog.checkpoint.com/feed/` URL was not corroborated in this research.
- **Israel Defense (EN):**
  - `https://www.israeldefense.co.il/en/rss.xml` — [nadjabynadja/Periphery](https://github.com/nadjabynadja/Periphery), [mayeulpeltier-pixel/Sentinel-final](https://github.com/mayeulpeltier-pixel/Sentinel-final)
  - **Cyber-only feed: `https://www.israeldefense.co.il/en/taxonomy/term/562/feed`** (registered as "Israel Defense — Cyber") — [jeetpatel5767/CTI-Platform config/sources.yaml](https://github.com/jeetpatel5767/CTI-Platform/blob/HEAD/config/sources.yaml). Only one project uses it.
- **Ynetnews:** `https://www.ynetnews.com/Integration/StoryRss3082.xml` (news) and `StoryRss3089.xml` ("News updates"); the mirrors `https://www.ynet.co.il/3rdparty/mobile/rss/ynetnews/3082/` and `/3089/` are used by calibre — [kovidgoyal/calibre](https://github.com/kovidgoyal/calibre), [koala73/worldmonitor](https://github.com/koala73/worldmonitor), [ringgroup/shift-2.0](https://github.com/ringgroup/shift-2.0). No tech/cyber section feed was found.
- **JPost:** `https://www.jpost.com/rss/rssfeedsfrontpage.aspx`, `…/rssfeedsheadlines.aspx`, `…/rssfeedsisraelnews.aspx`, plus variants on `rss.jpost.com` — [5c077m4n/il-news-mcp](https://github.com/5c077m4n/il-news-mcp), [blorby/war-alerting-system](https://github.com/blorby/war-alerting-system). No cyber feed was found.
- **Times of Israel:**
  - `https://www.timesofisrael.com/feed/` — [danielrosehill/Geopol-Forecast-Council](https://github.com/danielrosehill/Geopol-Forecast-Council)
  - The topic feed `https://www.timesofisrael.com/topic/tech-israel/feed/` returned **HTTP 403** in repeated automated runs on 2026-09-14 — [zehlima/blog-criia-rss feed_errors](https://github.com/zehlima/blog-criia-rss/blob/HEAD/reports/monitoring/2026-09-14_1200_BRT/feed_errors.md)
  - A cyber topic feed slug was not found.
- **Ctech (Calcalist English): no working feed found.**
  - `https://www.calcalistech.com/ctechnews/rss`, `/feed`, `/rss.xml`, `/feed.xml` and `/atom.xml` all returned 404 — [Trafalgardi/game-news-aggregator](https://github.com/Trafalgardi/game-news-aggregator)
  - `ctechnews/rss` is marked "HTTP 404" — [MisterHarrow/qaiet](https://github.com/MisterHarrow/qaiet)
  - `https://www.calcalistech.com/GeneralRSS/0,16967,L-5214,00.xml` returned **http_404** on 2026-09-14 and was replaced — [zehlima/blog-criia-rss revision.csv](https://github.com/zehlima/blog-criia-rss/blob/HEAD/research/rss-review-2026-09-14/revision.csv)
  - Unverified alternatives seen once each: `https://www.calcalistech.com/ctech/rss.xml` ([bolcancode-maker/vox-feeds](https://github.com/bolcancode-maker/vox-feeds)) and `https://www.calcalistech.com/ctechnews/rss/google_rss.xml` ([ideotion/Open-Omniscience](https://github.com/ideotion/Open-Omniscience))
- **Haaretz English:** `https://www.haaretz.com/srv/haaretz-latest-headlines` — [vandenbroucke/rss-news-list](https://github.com/vandenbroucke/rss-news-list)
- INCD's English pages (`https://www.gov.il/en/departments/israel_national_cyber_directorate`) are widely linked — [code search, 27 hits](https://github.com/search?q=%22israel_national_cyber_directorate%22&type=code). The same Cloudflare 403 issue applies (section 1).

### Inferences
- For Israel- and Iran-relevant threat intel in English, Check Point Research plus Israel Defense cyber (term 562) are the best feed candidates.
- ClearSky Cyber Security (Iran-focused Israeli threat intel) and Hudson Rock (infostealer intel) are highly relevant, but were not corroborated in this research.
- Ctech should be handled by Google News RSS or skipped.

### Gaps
- Not verified: every URL above. In particular, whether `clearskysec.com/feed/` and `infostealers.com/feed/` exist; both were blocked and no corroboration was gathered.
- No Times of Israel or JPost cyber-specific feed URL was found.

## 4. Terms of use and copyright notices regarding RSS reuse

### Takeaway
The only RSS-specific terms found (Ynetnews) limit RSS to **private, non-commercial use with attribution**. ynet's Hebrew terms (seen only as snippets) prohibit robots and scrapers and building a "compilation, collection or repository" of ynet content. Government sites claim state copyright but allow fair use and quotation with attribution. For a commercial SaaS, these contract terms are a larger practical risk than copyright law.

### Cited Findings
- **Ynetnews RSS terms** — [Ynetnews Terms of Use](https://www.ynetnews.com/article/bkh7s3p7t). As summarised by search:
  - RSS is "a free service offered by Ynetnews to individuals for private, non-commercial use"
  - Ynetnews retains all rights in RSS content
  - attribution to Ynetnews is required
  - no intermediate or splash page may be inserted between the RSS link and the Ynetnews page
  - feeds and terms can change or be discontinued without notice
- **ynet.co.il terms** (snippets only; the exact page among the search results was not confirmed) — [ynet terms pages](https://www.ynet.co.il/article/bkswwa3sn); [ynet](https://www.ynet.co.il/article/hklworybp). They:
  - frame the site as for personal and private use;
  - prohibit crawlers, robots and similar software for automated search, scraping, copying or retrieval, and creating "a compilation, collection or repository" of ynet content with them;
  - bar framing;
  - allow deep links only to the full page as-is.
- **Israeli government-site pattern** (gov.il portal terms themselves not found):
  - copyright in publications belongs to the State; fair use, including "reasonable quotation", is allowed with the source cited; distortion or changes that harm the work or its author's honour are prohibited — [State Comptroller terms](https://www.mevaker.gov.il/En/Pages/Termsofuse.aspx); [Comptroller digital library terms](https://library.mevaker.gov.il/sites/DigitalLibrary/Pages/תנאי-השימוש-באתר.aspx); [National Insurance Institute terms](https://www.btl.gov.il/About/Pages/תנאי%20שימוש.aspx)
  - copying, redistributing or republishing beyond the law requires prior written consent — [Ministry of Defense terms PDF](https://www.hachvana.mod.gov.il:443/PublishingImages/PDF/תנאי%20שימוש%20באתר.pdf)
- RSS terms for Globes, Calcalist, Walla, Haaretz/TheMarker, Maariv, Israel Hayom and Geektime were **not** found; their sites and robots.txt could not be fetched.

### Inferences
- With no permission, the safest pattern is to treat each publisher's feed as a "link-out" service: show the feed's title and the publisher's own short description (or Hakira's own one-line summary), name the source prominently, and link straight to the article with no interstitial and no framing. Never store or show full text.
- Ynet/Ynetnews' "non-commercial" and "no compilation/repository" wording is the main contractual risk for a paid SaaS. Mitigations:
  - ask ynet (and others) for written permission or a syndication licence;
  - or prefer sources with permissive or no restrictive terms, such as WordPress blogs, Check Point Research, Israel Defense and gov.il quotation with attribution;
  - or show such sources only as headline plus link.
- Whether website terms of use bind a server that only reads an RSS URL (browsewrap) is an open question under Israeli contract law. It was not researched here.

### Gaps
- Full text of ynet.co.il's terms, and any RSS-specific terms for Globes, Calcalist, Walla, Haaretz, Maariv, Israel Hayom, Geektime, pc.co.il and Techtime.
- The robots.txt files of all these sites (blocked).
- gov.il's own terms of use page.

## 5. Israeli copyright law: headline + excerpt + link, aggregation precedents, linking/framing, translation and LLM summarization

### Takeaway
Under the Copyright Act 2007 these elements carry low copyright risk:
- facts and "news of the day" are not protected (s.5);
- fair use (s.19) is an open-ended, US-style test;
- Israeli courts have held that linking is not direct infringement (ALIS v. Rotter);
- a magistrate court found that republishing RSS items with attribution was not infringement (implied licence, Ofaldorf v. News1).

Translating a whole article is a derivative work and needs permission. An LLM summary that restates the facts in new words is much safer than a translation. The Ministry of Justice's 2022 AI opinion covers training only, not outputs. This is not legal advice; a firm such as Pearl Cohen, Herzog or Meitar should confirm.

### Cited Findings
**Statute:**
- **s.5:** copyright does not cover ideas, processes, mathematical concepts, facts or data, or "news of the day" (חדשות היום), except as to their expression — [Copyright Act 2007, WIPO Lex English text](https://www.wipo.int/wipolex/en/text/202010); [Hebrew text, Univ. of Haifa PDF](https://sherut.haifa.ac.il/extprojects/scill/images/pdf/Copyright_Law_2007_Hebrew.pdf)
- **Derivative works:** the exclusive rights include "making a derivative work as stated in section 16", for literary, artistic, dramatic and musical works — [WIPO Lex](https://www.wipo.int/wipolex/en/text/202010)
- Before May 2008 there was no general derivative-work right; the 1911 Act expressly covered translations — [Hamichlol: יצירה נגזרת](https://www.hamichlol.org.il/%D7%99%D7%A6%D7%99%D7%A8%D7%94_%D7%A0%D7%92%D7%96%D7%A8%D7%AA). In inference: translation is the classic derivative work.
- **s.19 fair use** is modelled on the US provision — [Pearl Cohen](https://www.pearlcohen.com/israeli-ministry-of-justice-opines-on-fair-use-of-copyrighted-content-for-ai-ml-training/). Its purpose list ("such as" private study, research, criticism, review, journalistic reporting, quotation, instruction) and four factors are in the statute text — [WIPO Lex](https://www.wipo.int/wipolex/en/text/202010). The text was not opened in this session; the section content is from the statute as commonly reported and should be checked.

**Case law:**
- **FAPL v. Ploni (CA 9183/09, Supreme Court, 13.5.2012, Rivlin, Melcer, Hendel):**
  - The 2009 district court (Agmon-Gonen J.) treated fair use as a user right; the Supreme Court largely reversed.
  - Per one summary, the site owner had no fair-use defence because the site carried ads, transmitted the work as-is, and harmed the Premier League's broadcast revenue.
  - By 2–1, the court declined to order disclosure of the anonymous operator's identity.
  - Sources: [Chamber of Commerce article (Nadel & Wagner)](https://www.chamber.org.il/newslobby/articles/14301/); [Stanford WILMap](https://wilmap.stanford.edu/node/30236); [Osgoode IP blog: "Streaming of a Live Sporting Event is not a User Right"](https://yorku.ca/osgoode/iposgoode/?p=17813); [Globes on the 2009 district ruling](https://www.globes.co.il/news/article.aspx?did=1000494851)
  - Secondary sources differ in how they describe the procedural history, so verify in Nevo.
- **ALIS v. Rotter.net** (Tel Aviv District Court): linking to infringing content is **not direct infringement**. Contributory liability may arise with actual knowledge, or for a "forbidden forum" that encourages infringement — [2jk.org](https://2jk.org/english/?p=305); [Stanford WILMap](https://wilmap.stanford.edu/node/30244). The case number cited as "CA 567-08-09" may be mislabelled.
- **Nav N Go v. Goltzman** (TA District 10695-09-09, 2011) applied the ALIS exceptions and found no contributory liability — [Stanford WILMap](https://wilmap.stanford.edu/node/30243)
- **Ofaldorf/Apfeldorf v. News1** (Petah Tikva Magistrate's Court, Judge Oshrit Rothopf, 2013):
  - News1 posting items from a blogger's RSS feed did not infringe;
  - publishing a full-text RSS feed was treated as an implied licence;
  - News1 credited the source and removed the content promptly on request;
  - the court did **not** say RSS reposting is always lawful.
  - Sources: [JPost](https://www.jpost.com/national-news/posting-rss-feed-items-not-copyright-infringement); [Eric Goldman blog](https://blog.ericgoldman.org/archives/2013/02/israeli_court_s.htm); [PlagiarismToday](https://www.plagiarismtoday.com/2013/02/21/israeli-court-rules-rss-scraping-legal/)
  - Contrast: the US 11th Circuit later found *no* implied licence for RSS scraping — [PlagiarismToday 2021](https://www.plagiarismtoday.com/2021/03/08/11th-circuit-no-implied-license-for-rss-scraping/)
  - Magistrate-level only, so not binding precedent.
- **2010 aggregation case:** an Israeli court held that online course ads were not copyrightable and that aggregating them was lawful — [Eric Goldman blog](https://blog.ericgoldman.org/archives/2010/04/in_aggregation.htm); [Techdirt](https://techdirt.com/articles/20100407/1915478927.shtml)
- **Blocking orders:** a Haifa District Court ordered ISPs to block the link site HttpShare. The order was reportedly made with the defendant's consent — [EDRi](https://edri.org/our-work/edrigramnumber6-5israel-isp-block/)

**Ministry of Justice AI/ML opinion (Dec 2022):**
- Using copyrighted works to *train* ML models is generally permitted under fair use (s.19), incidental use (s.22) and transient copies (s.26), with exceptions such as narrow datasets from a few creators feeding competing outputs.
- It expressly **does not cover outputs**; infringing outputs need case-by-case analysis.
- It is not binding on courts, but is expected to carry weight.
- Sources: [Pearl Cohen](https://www.pearlcohen.com/israeli-ministry-of-justice-opines-on-fair-use-of-copyrighted-content-for-ai-ml-training/); [Herzog](https://herzoglaw.co.il/en/news-and-insights/ministry-of-justice-opinion-on-the-use-of-copyrighted-works-for-machine-learning-purposes/); [law.co.il](https://www.law.co.il/en/news/2022/12/22/fair-use-of-copyrighted-content-for-aiml-training/)
- A 2026 Legal 500 guide says Israel has enacted no binding AI regulation and describes the opinion as still influential — [Legal 500 Israel AI 2026](https://www.legal500.com/guides/wp-content/uploads/sites/1/2026/08/Israel-AI.pdf)

**Academic overviews** of Israeli courts on disruptive technologies (linking, streaming): [Bar-Ilan chapter 48](https://sites.biu.ac.il/sites/default/files/inline-files/48%20-%20The%20Approach%20of%20Israeli%20Courts%20to%20Disruptive%20Technologies%20in%20the%20Copyright%20Field%20in%20Emerging%20Technologies%20Societal%20and%20Legal%20Challenges.pdf); [Bar-Ilan chapter 53](https://sites.biu.ac.il/sites/default/files/inline-files/53%20-%20Disruptive%20Technologies%20in%20Israeli%20Copyright%20Law%2C%20in%20Emerging%20Technologies.pdf). Not read in full.

### Inferences
- **Headline + short excerpt + link:**
  - Headlines are usually too short to be protected expression, and the underlying facts are excluded by s.5.
  - A short excerpt, especially the publisher's own feed description, with attribution and a link, fits fair use well: informational purpose, a small portion, and it drives traffic rather than replacing the original.
  - Ofaldorf adds an implied-licence argument for content the publisher itself put in its feed. Showing *full* text, or excerpts long enough to replace a click, raises the risk.
- **Linking** directly to the article is not direct infringement under ALIS v. Rotter. Avoid framing or embedding articles inside Hakira: ynet's terms bar it, and it moves closer to "making available".
- **LLM translation (EN→HE or HE→EN) of whole articles** creates a derivative work and needs permission. Translating only Hakira's own short summary, or the headline, is low risk.
- **LLM summaries:**
  - Generate a short summary that states the facts in Hakira's own words (e.g. "what happened, who is affected, what to do") from the headline and feed description, or from the article read transiently.
  - Keep it short (1–3 sentences), attribute it, and link to the original.
  - Do not reproduce distinctive phrasing.
  - Label it as an automated summary, which also addresses the moral-rights and integrity concern about distortion (cf. the government terms' "no distortion" clause).
  - The 2022 MoJ opinion does not cover outputs, so it gives no safe harbour for summaries.
  - Reading the full article for summarisation may conflict with site terms that forbid automated retrieval (ynet), even where copyright allows it.
- **INCD content:** quote the title and short excerpts with "מקור: מערך הסייבר הלאומי" and a link. Republishing whole alert PDFs would need permission (State copyright pattern).

### Gaps
- The full text of s.19, s.16 and the moral-rights sections was not opened in this session (WIPO and Haifa PDFs are cited from search).
- No Israeli ruling specifically on news-headline aggregators (ynet/Mako-type disputes) was found. Nothing on "Hamenahel" was found, and Rotter appears only in ALIS.
- No Israeli ruling on framing or embedding specifically was found.
- No Israeli ruling or authority on LLM-generated summaries or translations of news was found.

## 6. Practical polling etiquette (frequency, caching, user-agent)

### Takeaway
Nothing could be measured directly: no headers and no robots.txt, because every target host was blocked from this session. The evidence that does exist points to two real-world obstacles: bot protection (Cloudflare on gov.il; 403s on Times of Israel feeds from datacenter IPs) and rate-limiting (429). The safest pattern is conditional GETs at a low cadence (30–60 minutes for news, a few times a day for gov.il), with backoff and an honest, identifiable User-Agent.

### Cited Findings
- gov.il returns a Cloudflare JS challenge (HTTP 403) to curl, WebFetch and Chrome-impersonation clients, but is "readable in a real browser" — [thomasdalton9/Energy-public](https://github.com/thomasdalton9/Energy-public); [ThomasMoreAI/legal-skills-open](https://github.com/ThomasMoreAI/legal-skills-open); [danielrosehill/Israeli-Elections-2026](https://github.com/danielrosehill/Israeli-Elections-2026)
- A 2026 multi-feed collector running on GitHub runners:
  - logged HTTP 403 for the Times of Israel topic feed and HTTP 429 for some other feeds;
  - used six-hour collection windows, backoff and checkpointing;
  - its operating note was "do not circumvent the block; verify the official permitted endpoint".
  - Source: [zehlima/blog-criia-rss feed_errors 2026-09-14](https://github.com/zehlima/blog-criia-rss/blob/HEAD/reports/monitoring/2026-09-14_1200_BRT/feed_errors.md); [zehlima/blog-criia-rss repo](https://github.com/zehlima/blog-criia-rss)
- HTTP conditional requests (`If-None-Match` with ETag, `If-Modified-Since` with Last-Modified) and `304 Not Modified` are the standard way to poll without re-downloading — [RFC 9110 §13](https://www.rfc-editor.org/rfc/rfc9110#name-conditional-requests)
- RSS 2.0's optional `<ttl>` element gives the minutes a feed may be cached before refresh — [RSS 2.0 specification](https://www.rssboard.org/rss-specification)
- This session's own probe could not observe any `ETag`, `Last-Modified`, `Cache-Control` or `<ttl>` values: the CONNECT was refused for all hosts (research session log; see the note at the top).

### Inferences
- **Recommended poller behaviour:**
  - one request per feed every 30–60 minutes (Hakira's current "every few hours" is also fine);
  - honour `<ttl>`, `Cache-Control: max-age` and `Retry-After`;
  - send `If-None-Match` / `If-Modified-Since`;
  - stagger requests; send no parallel bursts to one host;
  - exponential backoff on 403 and 429, and disable a feed after N consecutive failures with an admin alert;
  - use a descriptive User-Agent with a contact URL (e.g. `HakiraNewsBot/1.0 (+https://<hakira-domain>/bot)`);
  - respect robots.txt where it covers the feed path.
- Do **not** try to defeat Cloudflare challenges (headless-browser evasion) for gov.il without INCD's consent, because it conflicts with the "do not circumvent" principle. Ask INCD or gov.il for an official feed or allowlisting instead. The approach most likely to succeed is a direct request to INCD, framed as amplifying its alerts to SMBs.
- Before go-live, run a one-off verification script **from the production host** for every URL in sections 1–3. Record HTTP status, content-type, item count, newest pubDate, whether `content:encoded` is present, ETag/Last-Modified, and `<ttl>`. Keep only the feeds that pass.

### Gaps
- Actual caching headers, `<ttl>` values, robots.txt rules and rate limits for each Israeli site are unknown. They need a live fetch from an allowed network. The hosts to allow are listed at the top of these notes.
