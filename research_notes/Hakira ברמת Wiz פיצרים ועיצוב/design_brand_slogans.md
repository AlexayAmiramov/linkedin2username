# Distinctive design, brand and slogans for Hakira (חקירה)

Research method note: done on 2026-12-01 with web search only. Direct page fetches to wiz.io and linear.app were blocked by this session's network allowlist (DNS failure), so Wiz and Linear details come from search-result snippets of their own pages plus secondary sources. Third-party "design-token extraction" sites (shadcn.io/design, emblematic.dev, designmd) are reverse-engineered and are flagged as approximate wherever used. Everything under "Inferences" is the researcher's own recommendation or reasoning, not a sourced fact.

Brief context (from the assignment, not a web source): the current Hakira UI uses near-black #0A0F0D, a single acid-lime accent #B4F06C, identical rounded cards in a grid, a gauge score, monospace small labels and a left icon rail. Anthropic's frontend-design guidance lists near-black plus a single acid-green accent, identical rounded "SaaS cards", all-caps eyebrow labels, monospace small labels, middle-dot meta strings and gradient washes as AI-generated clichés. The current UI hits at least four of the six.

## 1. How admired products achieve a distinctive identity (Wiz, Linear, Vercel, Stripe, Israeli brands and others)

### Takeaway
Distinctive brands each own one or two assets that a template cannot reproduce: a commissioned or ownable typeface (Vercel Geist, Stripe Söhne, Wix Madefor), a colour with a stated meaning (Wiz blue for trust, pink for energy), a signature object (Stripe's gradient, Wiz's graph and magic imagery) and a voice that goes against category norms (Wiz is optimistic, not fear-based). Security as a category converges on dark backgrounds, neon blue or green, binary or grid graphics and fear slogans, which is why Hakira's current look reads as generic.

### Cited Findings

**Category sameness (the thing to escape)**
- Security brands converge through "identical design trends like dark modes, blue and green neon signs, binary code graphics and generic, fear-based marketing slogans". Companies avoid warm or playful branding for fear of looking weak, and startups copy market leaders for credibility, so "every new player recreates the same design blueprint" — [Global Cybersecurity Network](https://globalcybersecuritynetwork.com/blog/why-cybersecurity-brands-all-look-the-same-how-to-stand-out/)
- Visiting ten security or AI sites produces déjà vu: "dark backgrounds and futuristic grids"; in trying to look serious, many brands end up looking identical — [HackerNoon, "Trust by Design"](https://hackernoon.com/trust-by-design-humanizing-cybersecurity-and-ai-companies)
- Cybersecurity is "one of the most dehumanized spaces in the B2B arena: lots of diagrams and flowcharts, not many images of actual people" — [DeSantis Breindel](https://www.desantisbreindel.com/thinking/insights-cybersecurity-branding-success/)
- Some security companies now use pictures of actual people and everyday scenarios to show what security does — [Ramotion](https://www.ramotion.com/blog/cybersecurity-branding/)

**Wiz**
- Wiz's own brand essay describes a deliberately optimistic identity for a security product: a blue primary for trust, a pink accent for energy, and figurative, "magical" imagery meant to evoke wonder and surprise. The team built the brand in parallel with rapid growth rather than pausing to rebuild from scratch — [Wiz blog, "The Magic of Branding"](https://www.wiz.io/blog/the-magic-of-branding) (read via search snippet; direct fetch blocked)
- Outside reviewers say Wiz's bright colours, clean illustrations and friendly wordmark stand out among dark-mode dashboards and shield logos, and that the brand dropped the prim tone typical of B2B — [Inshi, "How Wiz Reinvented Cybersecurity Branding"](https://inshi.pro/blog/wiz-effect/); [Brandson, tech brand identity examples](https://www.brandson.digital/insights/brand-identity-examples-tech)
- Wiz's event work is part of the brand: at RSA 2024 its booth was designed as a supermarket and won a Beautiful Booth Award — [Sandra's Letter, "The design strategy behind the 32 billion valuation of Wiz"](https://www.sandrasletter.com/p/the-design-strategy-behind-the-32); [Inshi](https://inshi.pro/blog/wiz-effect/)
- Current homepage headline (cached snapshot): "Protect Everything", subhead "For the first time, defenders can move as fast as attackers - without sacrificing precision or slowing innovation" — [wiz.io](https://www.wiz.io). Earlier line: "Secure everything you build and run in the cloud" — [Wiz landing page](https://www.wiz.io/lp/nb-cloud-security-software); [Google Cloud Marketplace, Wiz](https://cloud.google.com/wiz?hl=en)
- No design studio credit for Wiz's identity was found; search results for "Wiz rebrand" were about unrelated companies — [Ana Couto "Wiz" case is a different company](https://anacouto.com.br/en/cases/wiz/)

**Linear**
- Linear rebuilt its theme generator on the LCH colour space instead of HSL because LCH is closer to human perception and lets them handle different surface elevations (backgrounds, panels, dialogs) — [Linear, "How we redesigned the Linear UI"](https://linear.app/now/how-we-redesigned-the-linear-ui) (search snippet); [Plushcap summary of part II](https://www.plushcap.com/content/linear/blog/linear-how-we-redesigned-the-linear-ui-part-ii)
- Linear uses Inter Display for headings "to add more expression to our headings while maintaining their readability" and regular Inter for other text — [Linear redesign post](https://linear.app/blog/how-we-redesigned-the-linear-ui) (snippet)
- A third-party summary says Linear limited how much blue went into the neutral calculations to give a more neutral appearance — [Plushcap summary](https://www.plushcap.com/content/linear/blog/linear-how-we-redesigned-the-linear-ui-part-ii) (secondary; unverified against the original)
- A later refresh post says the team used Claude Code to build a colour tool inside Linear's dev toolbar — [Linear, "Behind the latest design refresh"](https://linear.app/now/behind-the-latest-design-refresh)

**Vercel**
- Vercel's typeface Geist was created with the studio Basement Studio. It is Swiss-influenced and aims at "simplicity, minimalism, and speed". The brief asked for legibility at small sizes, a modern aesthetic, a "techy vibe" and consistency across weights. Members: Geist Sans, Geist Mono, Geist Pixel; licence SIL OFL 1.1 — [Fontsource, Geist](https://fontsource.org/fonts/geist/about); [Abduzeedo, Geist specimen](https://abduzeedo.com/web-design-geist-font-specimen-vercel); [Manny Becerra](https://www.mannybecerra.com/posts/vercel-geist-font); [FontAlternatives](https://fontalternatives.com/fonts/geist/). Sources disagree on the exact credit split between Vercel and Basement.

**Stripe**
- Stripe uses Söhne, a grotesque by Kris Sowersby (Klim Type Foundry), which replaced Camphor in the July 2020 stripe.com redesign — [We Love Daily, "What font does Stripe use"](https://welovedaily.net/article/stripe-font)
- Brand indigo is about #533AFD, and the signature gradient is a warm/cool mesh (orange about #FF6118, pink about #FFE0EF, purple #533AFD) — [emblematic.dev](https://emblematic.dev/sites/stripe.com); [shadcn.io/design/stripe](https://www.shadcn.io/design/stripe) (third-party extraction, approximate)

**monday.com (Israel)**
- Official brand guidelines: Poppins for brand marketing assets and presentations; Figtree for the platform (boards and screens) — [brand-monday.com/typography](https://www.brand-monday.com/typography)
- Primary purple approx #6161FF (third-party; another source says #9450FD) — [shadcn.io/design/monday](https://www.shadcn.io/design/monday). Logo: pink, yellow and green slanted bars and a dot, with a bold lowercase wordmark — [Design Your Way](https://www.designyourway.net/blog/monday-com-logo/)

**Wix (Israel)**
- Wix launched its own typeface, Madefor, in September 2020 with Dalton Maag, after five initial design concepts. It replaced Wix's legacy typeface — [Wix press room](https://www.wix.com/press-room/home/post/wix-debuts-digital-first-typeface-madefor); [TechRadar](https://www.techradar.com/news/wix-has-created-a-new-digital-first-typeface)
- The Google Fonts versions (Wix Madefor Text, 10 styles; Display, 5 styles) are OFL 1.1. The listed subsets are Latin, Cyrillic and Vietnamese, with no Hebrew — [Type Barn, Wix Madefor Text](https://typebarn.com/font/wix-madefor-text)

**Darktrace (a security brand with public guidelines)**
- Darktrace publishes a public brand hub. Its global tagline is "Defend Beyond" — [Darktrace brand foundations](https://brandhub.darktrace.com/brand-foundations); [Darktrace, "Introducing Defend Beyond"](https://www.darktrace.com/blog/introducing-defend-beyond)

### Inferences
- **What each brand specifically owns** (synthesis of the findings above):
  - Wiz: a mood (optimism and wonder) plus a two-colour system with stated meanings (blue for trust, pink for energy) plus physical-world events.
  - Linear: a perceptual colour engine (LCH) plus an expressive display cut plus restraint.
  - Vercel: a commissioned typeface plus a Swiss grid.
  - Stripe: a licensed premium grotesque plus a mesh gradient as signature object.
  - monday and Wix: a proprietary or chosen product typeface separated from the marketing typeface.

  None of them is distinctive because of cards or dark mode. Each is distinctive because of one ownable artefact.
- **What Hakira can own: "the lens and the cut."** The product idea (an attacker's path, plus the one fix that breaks it) is itself a visual signature: a graph or story in which a single edge is visibly cut. Wiz owns the "security graph". Hakira should own the moment of the cut and the closed case, not the graph itself.
- **Reframe the lime instead of deleting it.** The logo's lime dot can become "the fix". Lime then appears only where a fix is proposed or proven: the cut on the edge, the "closed" stamp, the proof-of-fix timestamp. It never appears as general chrome. A neon accent is a cliché; a colour with one meaning is a system.
- **Copy Wiz's stance, not its look.** Wiz's lesson is optimism and wonder in a fear-based category. For SMB owners, Hakira's version of that is clarity and relief ("here is the story, here is the one fix"). Blue and pink, graph-on-dark and magic imagery are Wiz's, and copying them would read as derivative, especially in the Israeli market where Wiz is a household name.
- **Risk to check:** "Hakira" may be confused in English with HaKirya (הקריה), the Tel Aviv government and IDF headquarters complex. This is from general knowledge and was not checked in this session. A Hebrew-first wordmark (חקירה) alongside the Latin one resolves the meaning for Israeli buyers.

### Gaps
- I could not verify these brands in this session (searches returned nothing relevant and direct fetch was blocked): **Tailscale, Cloudflare, Arc, Raycast, Vanta, Snyk, CrowdStrike Falcon UI, SentinelOne UI, Cato Networks.** Unverified recollections to check before citing:
  - Tailscale: light, warm backgrounds and simple illustration.
  - Cloudflare: orange cloud mark.
  - CrowdStrike: red falcon mark.
  - Snyk: dog mascot.
  - Raycast: dark UI with a red accent.
  - Arc: highly colourful and playful.
- Official Wiz hex values and typeface were not found; the brand essay snippet gave no hex codes.
- No named studio was credited for the Wiz, Vanta or Snyk identities in the results. Pentagram, Koto and Collins case studies were not reached.
- monday.com and Cato Networks rebrand details beyond monday's typography page were not found.

## 2. Layout metaphors that fit an "investigation / attacker's eye" product better than a card dashboard

### Takeaway
Investigation tools and data journalism share three proven structures: a **graph or board** for relationships (evidence board, Maltego), a **case file** that holds provenance for every claim (Maltego evidence practice), and a **stepwise narrative with a pinned visual** (The Pudding, NYT's Snow Fall). Hakira's "attacker story, then one fix, then proof" maps directly onto a narrative page with a pinned attack graph and evidence marginalia, not onto a grid of cards.

### Cited Findings
- An evidence board (also "conspiracy board", "crazy wall") is a collage of media pinned to a board and connected, usually with red string. The law-enforcement term for the related charts is Anacapa charts, used for social-network analysis — [Wikipedia, Evidence board](https://en.wikipedia.org/wiki/Evidence_board)
- A crime (or "conclusion") board organises "evidence, suspicions, testimonies, timelines" with arrows, lines, colours and codes to show connections and hypotheses — [Medium, I. Bederov, "Visualizing the investigation using the crime board"](https://medium.com/@ibederov_en/visualizing-the-investigation-using-the-crime-board-e92f7a4b893)
- Maltego's model: start from one seed entity (a domain, email or company) and run "Transforms" to pivot outward and find connections. Practitioner guidance: keep only the entities and links relevant to the objective, add a clear legend for shapes, colours and lines, and confirm each important edge against its raw source (WHOIS, Shodan banner, breach entry) attached to the case file. "Maltego does not enforce chain of custody — you do. A node without a note is not evidence" — [DEV Community, Maltego for red and blue teams](https://dev.to/mike_anderson_d01f52129fb/maltego-for-red-and-blue-teams-graph-osint-investigation-pivots-and-ai-assisted-link-analysis-4nka); [Maltego, preparing evidence for prosecutors](https://www.maltego.com/blog/how-to-store-and-prepare-osint-and-maltego-evidence-for-prosecutors/)
- Maltego's roadmap describes toggling table, map and graph views of the same investigation data side by side — [Maltego product roadmap](https://www.maltego.com/product-roadmap/)
- Attack-path analysis is framed as spotting weak points to break the attack chain and protect critical assets — [Tenable, Attack Path Analysis](https://www.tenable.com/cybersecurity-guide/learn/attack-path-analysis-apa). Proofpoint's (formerly Illusive) "Attacker View" markets "never-before-seen views of attack paths" — [Proofpoint blog](https://www.proofpoint.com/us/blog/identity-threat-defense/attacker-viewtm-upgrades-cybersecurity-solution-industry)
- The Pudding's scrollytelling: a pinned chart changes as the reader scrolls past text blocks. Each text block is a step, and the narration itself is the main annotation, with key phrases and numbers highlighted to match the visual change — [Scrollytell.ing analysis of The Pudding's "Making It Big"](https://scrollytell.ing/the-pudding-series-the-unlikely-odds-of-making-it-big/)
- The Pudding's own process notes: it uses a lighter step-by-step approach on smaller stories. Builders must handle mobile and desktop screen heights and be explicit about each visual's state at every step — [The Pudding, "Making Internet Things, part 3: Storytelling"](https://pudding.cool/process/how-to-make-dope-shit-part-3/)
- Core annotation tools for narrative visualisation are callouts, labels, captions and arrows — [MSER 521 course, narrative visualisation](https://mser521.github.io/fall2025/resources/narrative-visualization)
- NYT's "Snow Fall" is treated as the founding reference for scrollytelling — [Ben Nichol, scrollytelling design direction](https://www.bennichol.com/design/direction-7-scrollytelling-narrative.html); [The Plus Addons](https://theplusaddons.com/blog/scrollytelling/)

### Inferences
Researcher recommendations, concrete enough to brief a designer:

- **Primary metaphor: "the case file" (תיק חקירה).** Each attacker story is one page that reads like a short investigative report, not a card:
  1. **Headline sentence, not a score.** For example: "A stranger can read your customer invoices in 4 steps." In Hebrew: "זר יכול לקרוא חשבוניות של לקוחות שלכם ב־4 צעדים."
  2. **Narrative column with numbered steps.** It sits on the right in Hebrew (the reading start). Each step is one plain sentence, and key terms are highlighted the Pudding way, so the text drives the visual.
  3. **Pinned attack graph** on the other side. It updates per step: the current hop is lit and past hops are inked. This is the Pudding pinned-visual pattern applied to an attack path.
  4. **Marginalia, the evidence.** Beside each step sits a small margin note with the raw proof: the DNS record, HTTP header, certificate or screenshot, with the time checked. This answers Maltego's "a node without a note is not evidence". It also makes the passive-check method transparent, which builds trust with SMB owners.
  5. **"The cut".** One edge on the graph is drawn as severed, in the lime "fix" colour, with the minimum fix in one sentence and the owner (IT vendor, hosting, the owner themselves).
  6. **Proof of fix.** A re-check block with before and after evidence and a timestamp. The case's state changes to "closed" (תיק סגור). This turns proof-of-fix into a visible ritual, the product's signature moment.
- **Home screen: a docket, not a card grid.** A list or table of open cases ordered by impact. Each row is a sentence (story title, steps-to-impact, the one fix, status), similar to an editorial index page. This removes "identical rounded cards" and the gauge in one move.
- **Replace the gauge** with a count that matches the core idea. Options: "open attack stories", "paths broken this month", or "steps between an attacker and your money". Steps-to-crown-jewel is native to the attack-graph model and is understandable to an SMB owner.
- **Secondary views, the Maltego pattern.** The same data as Story (narrative), Map (whole-business attack graph) and Evidence (table of all checks). Same objects, three lenses. This fits the aperture logo: change the lens, not the data.
- **Timeline or film-strip variant.** For marketing and onboarding, show the attack as a storyboard of 4–6 frames running right-to-left in Hebrew, with frame 0 as "what anyone on the internet sees". This is good for a landing page and sales deck. It is less suited as the daily UI.
- **Avoid detective kitsch.** No corkboard textures, red string, fingerprints, magnifying-glass icons or "classified" stencils. Borrow the structures (case, margin notes, exhibits, closed stamp), not the props. The tone should resemble a well-set investigative report (the NYT or Pudding register), not a crime-show set.
- **Terminal metaphor: use sparingly.** A terminal look is the closest to the "AI-made dark plus monospace" cliché and is hostile to SMB owners. Keep monospace only for literal evidence strings (domains, headers, IPs).
- **RTL specifics.**
  - Step order, timelines and graph flow should run right-to-left in Hebrew.
  - Marginalia sits on the left in Hebrew and on the right in English.
  - Wrap domains, IPs and code in LTR isolation (`<bdi>` or `dir="ltr"`) inside Hebrew sentences.
  - Do not simply mirror icons that carry direction semantics (arrows yes, logos and checkmarks no). This is consistent with the warning "Do not just flip a Latin layout" in the [Israeli UI design-system reference](https://github.com/peleg-jpg/israeli-ui-design-system/blob/main/references/hebrew-typography.md).

### Gaps
- I found no primary design write-ups on BloodHound's attack-path UI, Google Timesketch or Palantir Gotham's investigation UI. Their patterns are relevant but not sourced here.
- No NYT primary documentation of its annotation system was found. The Pudding sources are partly secondary commentary.
- No security product was found that uses a document-and-marginalia layout for findings. This may be an open position for Hakira, but absence of evidence is not proof.

## 3. Typography for Hebrew plus English

### Takeaway
Free, OFL options include IBM Plex Sans Hebrew (cut to match Latin Plex, weights 100–700), Assistant (Ben Nathan / Hafontia), Frank Ruhl Libre (Fontef, a classic Hebrew serif), Alef (Hagilda), Heebo (Oded Ezer, Roboto-based), Rubik and the Noto Hebrew families. For an ownable identity, look to Israeli foundries: Fontef makes Hebrew extensions of international typefaces including Commercial Type's, and AlefAlefAlef sells web and app licences and custom exclusive fonts. Pairing rule: Hebrew letter height should sit between the Latin x-height and cap height, with optical weights matched.

### Cited Findings

**Free / Google Fonts**
- About 62 of roughly 1,959 Google Fonts families include the Hebrew subset (snapshot date not given). Hebrew-first families include Heebo, Assistant, Frank Ruhl Libre, Alef, Secular One, Miriam Libre, David Libre and the Noto Hebrew families. Most Hebrew display families are single-style. Heebo, by Oded Ezer, is based on Christian Robertson's Roboto — [Awesome Hebrew Fonts (GitHub list)](https://github.com/danielrosehill/Awesome-Hebrew-Fonts) (community list; verify counts)
- Assistant is a Hebrew and Latin family with a contemporary sans Hebrew — [Google Fonts, Assistant](https://fonts.google.com/specimen/Assistant/about). It was designed by Ben Nathan of Hafontia, a foundry in Old Jaffa — [Hafontia, About](https://hafontia.com/en/about/); [Ben Nathan, Medium, "Assistant Family"](https://medium.com/@bennathan/assistant-family-hebrew-typeface-design-for-google-fonts-6cb64efab555)
- Frank Ruhl Libre is an open-source version of Frank Rühl, "the most ubiquitous Hebrew typeface in print" — [Google Fonts, Frank Ruhl Libre](https://fonts.google.com/specimen/Frank+Ruhl+Libre/about). Its source repository is maintained by Fontef — [GitHub, fontef/frankruhllibre](https://github.com/fontef/frankruhllibre)
- IBM Plex Sans Hebrew is cut to sit with the Latin Plex UI family. It is OFL, weights 100–700, with partial nikud support — [itsbaba, IBM Plex Sans Hebrew](https://www.itsbaba.com/hebrew-fonts/ibm-plex-sans-hebrew) (low-quality aggregator); [IBM/plex GitHub](https://github.com/IBM/plex). A variable Plex Sans exists for Latin (2019). Variable support for the Hebrew cut is unconfirmed — [Wikipedia, IBM Plex](https://en.wikipedia.org/wiki/IBM_Plex)
- Alef (Hagilda) is an open-source bilingual Latin and Hebrew webfont under SIL OFL 1.1. Modified versions may not use the reserved name — [alef.hagilda.com](https://alef.hagilda.com/). Hagilda was founded by Michal Sahar and Danny Meirav, and its Hebrew fonts date mostly from 2002–2007 — [Luc Devroye, Hagilda](http://luc.devroye.org/fonts-57644.html)
- Noto Sans Hebrew is an unmodulated sans for Hebrew — [Google Fonts, Noto Sans Hebrew](https://fonts.google.com/specimen/Noto+Sans+Hebrew/about). Rubik is a sans with slightly rounded corners — [Google Fonts, Rubik](https://fonts.google.com/specimen/Rubik/about). Open Sans gained a variable version with Hebrew in March 2021 — [Wikipedia, Open Sans](https://en.wikipedia.org/wiki/Open_Sans)

**Israeli foundries (commercial)**
- **Fontef** (Tel Aviv, founded 1994 by Yanek Iontef) designs in Hebrew, Latin and Arabic. It makes Hebrew extensions for international foundries, "collaborate[s] with Commercial Type and distribute[s] Hebrew versions of their typefaces", and lists a Hebrew version of Google Sans among its projects — [Fontef, Info](https://fontef.com/info). Its Hadassah Friedlaender revival (Yanek Iontef and Daniel Grumer) adds Latin, Arabic and new weights — [Fontstand, Hadassah Friedlaender](https://fontstand.com/fonts/hadassah-friedlaender); [Typographica review](https://typographica.org/typeface-reviews/hadassah-friedlaender/)
- **AlefAlefAlef** licensing:
  - Web licence: embed as live text on one domain, registered to the site owner, up to 1M monthly page views.
  - Application (App) licence: embedding in software, capped at 50k installations.
  - Custom fonts: special licences from time-limited to unlimited exclusivity.

  Sources: [AlefAlefAlef FAQ](https://alefalefalef.co.il/en/resources/faq/); [AlefAlefAlef customized fonts](https://alefalefalef.co.il/en/resources/%D7%A4%D7%95%D7%A0%D7%98%D7%99%D7%9D-%D7%9C%D7%AA%D7%90%D7%92%D7%99%D7%93%D7%99%D7%9D/)
- **Ploni / Almoni.** One aggregator calls Ploni a geometric Hebrew and Latin sans under OFL, weights 400 and 700, not on Google Fonts, and calls Almoni "the common Israeli commercial equivalent" — [itsbaba, Ploni](https://www.itsbaba.com/hebrew-fonts/ploni). **Conflict / low confidence:** the same site is low quality, and Ploni is widely understood to be a commercial AlefAlefAlef family. Verify the licence with AlefAlefAlef directly.
- **Masterfont** describes itself as the world's leading Hebrew type foundry, established in Tel Aviv. Founding year conflicts: 1984 vs 1986 — [MyFonts, Masterfont](https://www.myfonts.com/collections/masterfont-foundry/); [Fontke](https://eng.fontke.com/foundry/1144/)

**Pairing rules**
- Rule of thumb: Hebrew letter height should sit between the Latin x-height and cap height. Smaller hurts readability; larger lets Hebrew dominate — [TypeTogether, Multiscript typography](https://www.typetogether.com/typehub/educational-resources/multiscript-typography)
- Assistant's designer placed the Hebrew letter height "slightly above the x-height" of the Latin — [Ben Nathan, Medium](https://medium.com/@bennathan/assistant-family-hebrew-typeface-design-for-google-fonts-6cb64efab555)
- "Hebrew typefaces are usually heavier than the common Latin typefaces". Latin faces with a large x-height and short capitals match Hebrew better than faces with a small x-height or tall caps — [Adobe Myriad Hebrew specimen](https://blog.typekit.com/wp-content/uploads/2013/04/myriad-hebrew-online-specimen.pdf) (attribution between this and the Assistant post comes from a search summary; both are type-designer sources)
- Practical RTL guidance:
  - List the Hebrew font first in `font-family`.
  - Give Hebrew more line-height.
  - Pair a Hebrew face with its intended Latin companion (Plex with Plex, Noto with Noto, Heebo with Roboto).
  - A heavy Hebrew next to a thin Latin "reads as two different websites glued together".

  Sources: [Israeli UI design-system reference, hebrew-typography.md](https://github.com/peleg-jpg/israeli-ui-design-system/blob/main/references/hebrew-typography.md); [itsbaba, Hebrew fonts for websites](https://www.itsbaba.com/hebrew-fonts/guide/for-websites)

### Inferences
Recommended type systems, from most ownable to fastest:

- **A. Editorial investigator (recommended direction).**
  - Hebrew narrative headlines and story titles: **Frank Ruhl Libre**, a serif. A serif in a security UI is rare, and it signals "report" and "dossier" rather than "SaaS".
  - UI text and controls: a matched sans, either **IBM Plex Sans Hebrew + IBM Plex Sans**, or a licensed Fontef or AlefAlefAlef grotesk.
  - Evidence only: **IBM Plex Mono** or **Geist Mono** (OFL), for domains, headers and IPs.

  This directly answers the "AI-made" critique. A headline serif plus prose-like layouts reads as edited, not generated.
- **B. Ownable sans.** Commission or license a distinctive Hebrew grotesk through Fontef, which extends international typefaces to Hebrew, or AlefAlefAlef (custom or exclusive licences). This is the Vercel/Geist and Wix/Madefor playbook at SMB-startup scale. Budget for an app or SaaS licence: AlefAlefAlef's standard App licence caps at 50k installs and the web licence at 1M monthly page views, so a SaaS needs a negotiated licence.
- **C. Fast and free.** Plex Sans Hebrew and Plex Sans with Plex Mono. This is coherent and well matched, but recognisably IBM, so it is less ownable.
- **Avoid Heebo and Rubik as the identity face.** Heebo is Roboto-derived, and both are ubiquitous on Israeli sites, so they read as default.
- **Kill the clichés at the type level.**
  - No monospace labels; monospace only for literal evidence.
  - No all-caps eyebrows. Hebrew has no case, so the device does not even translate. Use sentence-case labels in the text face at a slightly heavier weight.
  - No middle-dot meta strings. Write meta as a sentence: "נבדק לפני 3 ימים, מתוך רשומת DNS ציבורית" / "Checked 3 days ago from a public DNS record".
- **Weight matching.** Because Hebrew reads heavier, test Hebrew one weight step lighter than the Latin in mixed lines (for example Hebrew 400 next to Latin 500) and tune by eye. Set Hebrew line-height about 10–15% higher than the English build. These starting values are the researcher's own and need validating in specimen tests.

### Gaps
- **Taller Type** and **Mushon Zer-Aviv** returned no results. From memory, and unverified, Mushon Zer-Aviv was involved in the Alef project. Verify before citing.
- Whether IBM Plex Sans Hebrew ships as a variable font is unconfirmed.
- Whether Wix Madefor has a Hebrew cut (perhaps in Wix's private version) is unconfirmed. The Google Fonts version lists no Hebrew subset.
- Commercial pricing for Fontef, AlefAlefAlef and Masterfont SaaS licences was not found.
- No new 2024–2026 Google Fonts Hebrew additions were confirmed.

## 4. Colour beyond black + neon, and how severity colours coexist with a brand palette

### Takeaway
The category default is dark blue, navy or black with neon blue or green. Leaders differentiate by owning one hue with a meaning: CrowdStrike red for urgency, SentinelOne and Darktrace purple, Wiz blue and pink, Stripe indigo, monday purple. Blue-violet is already crowded. Hakira should use a light "paper and ink" base or a mid-dark "blueprint" base, keep its brand hue outside the red-orange-amber severity ramp, and give the existing lime one meaning: the fix.

### Cited Findings
- The dominant cybersecurity palette is dark blue, navy and black. Blues and grays dominate logos. Some commentators advise lighter palettes and moving away from the dark-blue-and-neon default — [Brandson, cybersecurity branding](https://www.brandson.digital/insights/cybersecurity-branding); [LogoCrafter, best cybersecurity logos](https://www.logocrafter.app/blog/best-cybersecurity-logos); [Speak Agency](https://www.speakagency.com/crafting-a-standout-visual-identity-for-cybersecurity-brands) (attribution among these three pages comes from a search summary)
- CrowdStrike uses bold red accents "to signify urgency and vigilance". SentinelOne's site is dominated by purple. Darktrace's consistent purple and white helped it stand out — [LogoCrafter](https://www.logocrafter.app/blog/best-cybersecurity-logos); [Przntperfect](https://www.przntperfect.com/post/cybersecurity-brand-identity); [Brandson](https://www.brandson.digital/insights/cybersecurity-branding) (exact page-to-claim attribution from a search summary)
- Wiz: blue for trust, pink for energy — [Wiz blog](https://www.wiz.io/blog/the-magic-of-branding). Stripe indigo about #533AFD — [emblematic.dev](https://emblematic.dev/sites/stripe.com). monday purple about #6161FF — [shadcn.io/design/monday](https://www.shadcn.io/design/monday)
- Linear builds themes in LCH to keep perceptual consistency across surface elevations — [Linear redesign](https://linear.app/now/how-we-redesigned-the-linear-ui)
- A generic "cyber SaaS" template palette (not any real brand): charcoal #111827, alert red #DC2626, steel gray #E5E7EB, cold blue #1D4ED8, shield green #059669 — [BizNameLab](https://biznamelab.com/saas-color-palettes/). Useful only as an example of the generic look to avoid.

### Inferences
**Palette proposals.** These are the researcher's own; WCAG contrast ratios were computed in this session with the relative-luminance formula.

**Option A: "Paper and Ink" (light-first dossier; recommended)**

| Role | Hex | Contrast on paper |
|---|---|---|
| Paper (page) | #F3EFE6 | — |
| Paper 2 (sunken / margin) | #E3DCCB | ink on it 13.0:1 |
| Ink (text, graph lines) | #16181D | 15.5:1 |
| Graphite (secondary text) | #5A606B | 5.5:1 |
| Cobalt ink (links, selection, brand) | #2438B8 | 7.8:1 |
| Fix lime (fills only, never text) | #B4F06C | ink text on lime 13.2:1; lime as text on paper only 1.17:1, so never use it as text |
| Fix green (text form of "fixed") | #256B2A | 5.7:1 |
| Severity: critical | #B3261E | 5.7:1 |
| Severity: high | #B03A0A | 5.3:1 |
| Severity: medium | #8A6100 | 4.8:1 |
| Severity: low | #52606D | 5.6:1 |

**Option B: "Blueprint" (a dark theme that is not black; reads as a plan or map)**

| Role | Hex | Contrast on blueprint |
|---|---|---|
| Blueprint (background) | #0F2742 | — |
| Chalk (text) | #E9EEF4 | 13.0:1 |
| Muted (secondary) | #9FB3C8 | 7.0:1 |
| Fix lime | #B4F06C | 11.2:1 |
| Severity: critical | #FF6B5E | 5.4:1 |
| Severity: high | #FF9F43 | 7.4:1 |
| Severity: medium | #F2C94C | 9.5:1 |

This keeps the lime logo dot vivid without the black-and-neon cliché, because the background is a saturated, named blue, not a near-black.

**Option C: "Bone and Oxblood" (most editorial)**

| Role | Hex | Contrast |
|---|---|---|
| Bone (background) | #EDEAE3 | — |
| Ink | #1A1A1A | 14.5:1 |
| Oxblood brand | #7A1F2B | 8.5:1 |
| Highlighter (fill, behind evidence text) | #FFE45C | ink on it 13.7:1 |

Risk: oxblood sits next to critical red. Choose this only if severity reds are shifted toward vermilion and always carry labels.

**Rules for brand and severity coexistence**
1. The brand hue must sit outside the severity ramp (red, orange, amber), so the brand never looks like an alarm and an alarm never looks like branding.
2. Severity colour appears only on data (story rows, graph nodes, badges), never on chrome, navigation or marketing.
3. Always encode severity redundantly with a word ("קריטי / Critical"), a shape or icon, and position (sort order). Never use colour alone; this also protects colour-blind users.
4. Lime means "fix" and nothing else. It is used only for the cut edge, the fix call-to-action and the proof-of-fix stamp. Every lime pixel then tells the story "this is the one thing to do".
5. Generate the ramps in LCH or OKLCH (Linear's precedent) so light and dark themes keep equal perceived steps.
6. Do not use gradient washes. Get texture from hairline rules, margin columns and paper tone, like a printed report.
7. Avoid blue-violet or purple as the primary hue: Stripe, monday, SentinelOne and Darktrace occupy it, and Wiz owns blue plus pink.

### Gaps
- Official hex values for Wiz, CrowdStrike, SentinelOne, Snyk, Tailscale, Vanta and Cato were not found; brand kits were not reachable.
- No sourced design-system guidance on severity versus brand colours was retrieved (for example IBM Carbon or Atlassian status tokens). The rules above are the researcher's reasoning.
- The palettes have not been tested with real Hakira screens or with colour-blindness simulation.

## 5. Security taglines: patterns that work, and slogan candidates for Hakira (EN + HE)

### Takeaway
Strong security taglines are 2–4 words, promise an outcome rather than spreading fear, and often use a two-beat "X. Y." structure ("Protect Everything", "Defend Beyond", "Cybersecurity without the chaos"). The "attacker's eyes" phrasing is crowded:
- "See what attackers see" is used by ShadowMap, SecurityScorecard and Tenable.
- "See Your Organization Through an Attacker's Eyes" is NCCS Attack Eye's tagline.
- "Attacker View™" is Proofpoint's.
- "Attacker Eye" is watchTowr's.
- "Think like an attacker" and "Break the attack chain" are generic.

Hakira's ownable territory is the **"one fix / one investigation / closed case"** half of its idea, plus the Hebrew word חקירה itself.

### Cited Findings

**Live taglines and headlines**
- Wiz: "Protect Everything" (current homepage snapshot); earlier "Secure everything you build and run in the cloud" — [wiz.io](https://www.wiz.io); [Wiz LP](https://www.wiz.io/lp/nb-cloud-security-software)
- Darktrace: "Defend Beyond" — [Darktrace brand hub](https://brandhub.darktrace.com/brand-foundations)
- Guardz (an Israeli SMB and MSP security platform): homepage headline "Cybersecurity without the chaos" — [Guardz blog](https://guardz.com/blog/best-huntress-alternatives-for-msps/) (per search summary of a 2026 page)
- Trustwave: "We eradicate threats. All day. Every day." (webinar title) — [Trustwave](https://trustwave.com/en-us/resources/library/webinars/we-eradicate-threats-all-day-every-day)
- CrowdStrike app tagline aimed at Microsoft: "Cyber risks that start with Microsoft… end with CrowdStrike" — [Enrique Dans, Medium](https://medium.com/enrique-dans/crowdstrike-cybersecurity-and-technologys-big-house-of-cards-e714a36274e1). A slogan listicle gives "Reinventing Security for the Cloud Era" — [BrandBoy](https://thebrandboy.com/cyber-security-slogans/) (low reliability, possibly outdated)

**Conflicts for "attacker's eye" phrasing**
- "See what attackers see, before attackers do" is ShadowMap's (Security Brigade) EASM homepage headline — [ShadowMap](https://shadowmap.com/)
- "See what attackers see" also appears in SecurityScorecard copy and as a Tenable video title — [SecurityScorecard](https://securityscorecard.com/blog/attack-surface-visibility-finds-third-party-risks-first/); [Tenable video](https://videos.tenable.com/watch/2vEEEy2JWzJjb97sFpfgkZ)
- "See Your Organization Through an Attacker's Eyes" is the tagline of NCCS (Pakistan) "Attack Eye", an external attack-surface tool — [NCCS Attack Eye](https://nccs.pk/NCCSProducts/ATTACKEYE.html)
- "Attacker Eye" is a watchTowr honeypot network — [third-party write-up](https://undercodetesting.com/how-watchtowrs-attacker-eye-honeypot-network-is-revolutionizing-cybersecurity-defense/)
- "Attacker View™" is a Proofpoint (Illusive) feature — [Proofpoint](https://www.proofpoint.com/us/blog/identity-threat-defense/attacker-viewtm-upgrades-cybersecurity-solution-industry)
- "Through the Attacker's Eyes: Evidence Over Assumptions" is a CSO Online brandpost series — [CSO Online](https://www.csoonline.com/brandposts/through-the-attackers-eyes-evidence-over-assumptions/). ESET uses "security through the eyes of an attacker" — [ESET](https://digitalsecurityguide.eset.com/en-uk/what-if-security-through-the-eyes-of-an-attacker). Horizon3 markets an "Attacker's Perspective" — [ITCentralStation, Horizon3](https://www.itcentralstation.com/vendors/horizon3-ai)

**Generic phrases already in use**
- "Think like an attacker", "Know your enemy", "Build like a defender" and "Break the attack chain" are used by OverArX — [OverArX](https://www.overarx.com/). "Think like an attacker" is a widely used generic phrase — [Enterprise Times](https://www.enterprisetimes.co.uk/2020/06/23/to-defend-against-attackers-think-like-an-attacker/). "Breaking the attack chain" appears in Tenable copy — [Tenable APA](https://www.tenable.com/cybersecurity-guide/learn/attack-path-analysis-apa)

**Searches that found no conflicts**
- No security-company tagline was found for "one fix", "case closed", "follow the trail" or "every attack has a story". A search for a security company named "Hakira" also found none (searches run 2026-12-01; web search only, not a trademark search).

### Inferences
**Patterns that work**
1. Two beats with a full stop ("Protect Everything." / "Defend Beyond.").
2. An outcome promise, not fear.
3. A word the brand can own as a product concept (Darktrace "Beyond", Wiz "Everything").
4. Short enough to sit under a logo: about 4 words or 30 characters.

For Hakira, the ownable words are **one fix (תיקון אחד)**, **investigation (חקירה)**, **case / file (תיק)**, **story and ending (סיפור / סוף)** and **path / cut (מסלול / חותכים)**.

**Hebrew voice notes**
- Use plural or impersonal present-tense verbs (רואים, מתקנים, חותכים) and plural "you" (אתם / שלכם). This avoids the gendered singular imperative and is the norm for Israeli B2B.
- Using the root ח־ק־ר (as in חקרנו or חקירה) echoes the brand name, an advantage no English competitor has.

**Slogan candidates** (each ends with a full stop and is short enough to sit under the logo)

| # | English | Hebrew | Why it fits / notes |
|---|---|---|---|
| 1 | **One investigation. One fix.** | **חקירה אחת. תיקון אחד.** | Says the brand name in Hebrew and states the core promise (minimum fix). Strongest Hebrew-first option. No conflict found for "one fix". |
| 2 | **Their story. Your ending.** | **הסיפור שלהם. הסוף שלכם.** | Matches the "attacker stories" UI; the customer writes the ending (the fix). Optimistic, Wiz-like stance. |
| 3 | **See the path. Cut it.** | **רואים את המסלול. חותכים אותו.** | Maps exactly onto the visual signature (the cut edge in lime). Verb-led. |
| 4 | **One fix. Attack over.** | **תיקון אחד. התקיפה נגמרת.** | Bluntest outcome promise; good for SMB owners. |
| 5 | **Seen first. Fixed once.** | **רואים ראשונים. מתקנים פעם אחת.** | Conveys the attacker-eye idea without the crowded "attacker's eyes" wording, and covers proof of fix ("once"). |
| 6 | **We looked first.** | **חקרנו לפניהם.** | Very short; Hebrew uses the root of the name. Implicit attacker ("them"). |
| 7 | **Their plan. Your one fix.** | **התוכנית שלהם. התיקון שלכם.** | Contrasts attacker effort with customer simplicity. |
| 8 | **Case closed.** | **תיק סגור.** | Investigation metaphor plus proof of fix. Very generic phrase in general culture, so it is better as the UI state name for a fixed story or a campaign line than as a registered tagline. |
| 9 | **Read your business like they do.** | **קוראים את העסק כמו תוקף.** | Attacker's-eye idea in fresher wording than "see what attackers see". Slightly long for under the logo; better as a hero line. |
| 10 | **Evidence, not guesses.** | **ראיות, לא ניחושים.** | Stresses passive checks and proof of fix. Caution: close to CSO Online's "Evidence Over Assumptions" series subtitle; more a value statement than a tagline. |

**Avoid**
"See what attackers see", "through an attacker's eyes", "Attacker View" or "Attacker Eye", "Think like an attacker", "Break the attack chain", "Protect everything", "Defend beyond", and "without the chaos". All are taken or generic, per the cited findings.

**Recommended shortlist**
- Under-logo lockup: #1 "חקירה אחת. תיקון אחד." / "One investigation. One fix."
- Campaign or hero line: #2 "הסיפור שלהם. הסוף שלכם." / "Their story. Your ending."
- Product-UI language: #3 "See the path. Cut it." and #8 "תיק סגור / Case closed" as the fixed-state label.

### Gaps
- **No formal trademark search was run.** Before adoption, the shortlisted lines need clearance in USPTO, Israel Patent Office (ILPO) and EUIPO, Nice classes 9 and 42.
- Hebrew slogans could not be checked for existing use, because the search tool is US-only and returned no Hebrew-market results.
- Official current taglines for **CrowdStrike** (believed to be "We Stop Breaches", unverified this session), **Huntress**, **Coalition** (believed to position as "Active Insurance", unverified), **Cloudflare** (mission "help build a better Internet", unverified) and **Snyk** were not confirmed in search results.
- The search did not confirm Guardz's tagline on Guardz's own homepage; it came via a search summary of a 2026 Guardz or third-party page.
