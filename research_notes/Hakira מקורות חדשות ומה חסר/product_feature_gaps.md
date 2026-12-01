# Hakira product feature gaps (v0.15): what competitors, MSPs and cyber insurers expect, with implementation specifics (as of December 2026)

Method note for the report writer: research done 1 December 2026. Several primary sites could not be fetched from this research session because the network blocked them: haveibeenpwned.com, gov.il, crn.com.au and smallbizsecuritytips.blog. For those, the facts below come from search-engine excerpts of the primary pages, and are marked "(search excerpt)". Currency: USD to ILS conversions use an ASSUMED rate of 1 USD = 3.3 ILS (roughly the late-2025 level). Update it to the current Bank of Israel rate before publishing. Items marked "Inference" are my analysis, not sourced facts.

---

## Q0. Ranked gap analysis: value to buyer vs build effort vs legal risk

### Takeaway
The best new items for 2026 are cheap, evidence-backed ones, not big platforms:
1. 2FA or passkeys for Hakira's own logins.
2. Credential-exposure monitoring through the HIBP Pro tier, which since 2025-2026 explicitly allows MSP and customer domains.
3. An "insurance-readiness" view mapped to the questions insurers actually ask (MFA by system, offline backups, EDR, remote access).
4. Israeli regulation mapping: Amendment 13, the 2017 Data Security Regulations and the INCD 7 iron rules. This can include a new cheap passive check, "is there a privacy notice on the website?".
5. A basic DMARC aggregate-report (RUA) receiver.

Phishing simulation and dark-web scraping should stay out of scope. The legal and operational risk is high relative to their value.

### Cited Findings
- The first Amendment 13 enforcement round (July-September 2026) included a small leisure business that was fined over an incomplete online privacy notice. Small businesses are therefore already being enforced against for website-visible issues — [StarAudit](https://staraudit.org/news/israel-s-first-administrative-fines-under-amendment-13-a-new-enforcement-era-for-privacy-c)
- HIBP now sells Pro plans "designed for MSPs and organisations managing customer domains". All Pro plans include stealer-log access — [HIBP subscription page (search excerpt)](https://haveibeenpwned.com/Subscription); [HIBP support: MSP article](https://support.haveibeenpwned.com/hc/en-au/articles/7627506052111-We-re-an-MSP-can-we-monitor-the-domains-of-other-organisations-we-provide-services-to)
- Insurer applications ask which services enforce MFA, split into email, remote access (VPN/RDP) and privileged or admin accounts. They also ask about weekly offline backups — [Coalition application mapping (third party)](https://cyber-application-mapper.theartofservice.com/carriers/coalition/); [biz59 application check](https://biz59.net/tools/cyber-application-check)
- At-Bay says businesses "can save up to 15%" on premium by implementing high-priority Microsoft 365 security controls — [At-Bay premium savings](https://at-bay.com/?p=2952)
- Gmail began ramping up enforcement in November 2025, with temporary and permanent rejections for non-compliant senders. Microsoft has required SPF, DKIM and DMARC for senders of more than 5,000 messages a day to Outlook.com since 5 May 2025 — [Google sender FAQ](https://support.google.com/a/answer/14229414); [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/exchange/exchange-online-to-require-authentication-for-high-volume-senders/4399730)
- INCD appears to have launched a "National Cyber Portal" with free tools for citizens and businesses. The page slug suggests 4 November 2026 — [gov.il page title (search excerpt; page not fetchable)](https://www.gov.il/he/pages/portal041126)

### Inferences
Ranked table. Scores are 1-5 estimates; Value = buyer value, Effort = build effort (5 = largest), Legal = legal risk (5 = highest).

| Rank | Feature | Value | Effort | Legal | Why now / key specific |
|---|---|---|---|---|---|
| 1 | 2FA (TOTP plus passkeys) and optional SSO for Hakira users | 4 | 1-2 | 1 | Table stakes before MSPs put many clients in one account. HIBP itself added passkeys ([Troy Hunt](https://www.troyhunt.com/passkeys-k-anonymity-searches-massive-speed-enhancements-bulk-domain-verification-api/)). Without it, Hakira fails buyers' own vendor questionnaires. |
| 2 | Insurance-readiness view: insurer question to Hakira evidence (M365 MFA, admin MFA, forwarding, DMARC) plus short self-attestation for backups and EDR | 5 | 2 | 2 | Questions are standardised (see Q3). At-Bay ties M365 controls to premium savings. Must not claim "insurer-approved". |
| 3 | Credential exposure: HIBP Pro API (breaches plus stealer logs) for verified customer domains; free-scan teaser via Hudson Rock counts | 5 | 2 | 3 | Pro 1 is about $379 a month for 50 domains (see Q1). Stealer-log data is sensitive: never store or show passwords. |
| 4 | Israeli compliance mapping: Amendment 13, Data Security Regs basic level, INCD 7 iron rules, plus a new "privacy notice present" website check | 5 (Israel) | 2 | 2-3 | The first PPA fine on a small business was for its online privacy notice. Wording must say "supporting evidence", never "compliant". |
| 5 | Basic DMARC RUA receiver (aggregate only, no RUF) | 4 | 3 | 2 | Driven by Gmail and Microsoft enforcement. parsedmarc proves the pattern (see Q2). Competitors hide MSP pricing, so there is room for a bundled offer. |
| 6 | Passive exposed-services detection (RDP, VPN gateways, admin panels) from third-party internet scan datasets, with CVE and KEV matching on confirmed versions only | 4 | 3 | 2 | Insurers ask about RDP and VPN, and insurer scanners see them. Banner CVEs are noisy: a USENIX 2025 paper found 95% of Shodan banner CVEs were false positives. |
| 7 | MSP console add-ons not in the earlier analysis: bulk domain verification by email to admin@ or postmaster@ (HIBP pattern), co-branded PDF, risk acceptance, PSA ticket push | 4 (MSP) | 3 | 1 | Matches what HIBP and Flare ship for MSPs (see Q5). |
| 8 | Alerts on WhatsApp (utility templates), Slack and Teams webhooks | 3 | 2 | 1 | Israel utility rate is about $0.0053 per message (see Q6). Slack and Teams incoming webhooks are trivial. |
| 9 | Google Workspace read-only, limited to Admin SDK directory and reports scopes (sensitive, not restricted) | 3 | 3 | 1-2 | Avoid Gmail settings scopes, which likely trigger restricted-scope CASA (see Q8). No Israeli market-share data found. |
| 10 | Awareness: monthly Hebrew tip email plus partner referral (KnowBe4-type) | 2-3 | 1 | 1 | At-Bay already bundles KnowBe4 discounts. Building phishing simulation is 5/5 effort and 4/5 legal risk; defer. |
| 11 | Scheduled reports, audit-ready history (keep at least 24 months), public API, benchmark | 3 | 2-3 | 1 | Regulation commentary cites 24-month retention of security logs. Benchmark needs scan volume first. |
| 12 | Dark-web forum and market scraping (own collection) | 3 | 5 | 5 | Buy, don't build. Vendors such as Flare do not publish prices. |

- Inference: INCD's new free portal may give SMBs a free government "check your security" path, like the UK NCSC's free "Check Your Cyber Security" ([CSO Online](https://www.csoonline.com/article/3691132/uk-ncsc-launches-new-tools-to-help-small-businesses-tackle-cybersecurity-issues.html)). That makes a one-off free scan less of a differentiator. Continuous monitoring, M365 evidence, insurance and regulatory mapping, and MSP tooling become more important. The portal could also be a channel, by aligning wording with INCD recommendations.

### Gaps
- No Israeli buyer survey or win/loss data was found. Value scores are estimates.
- The INCD portal content could not be read (gov.il blocked), so I could not check whether it includes an external scan.

---

## Q1. Credential leaks and dark web: HIBP for MSPs and partners, alternatives, prices, legal risk

### Takeaway
HIBP is now the clear low-cost, legally clean choice for an MSP-style service. Its Pro plans (from about $379 a month for 50 domains, billed annually) explicitly allow monitoring customer domains, include stealer logs, and support domain verification without DNS access (email to admin@ or postmaster@). Hudson Rock's free Cavalier endpoints are suitable for a free-scan teaser that shows counts only. Enterprise dark-web vendors (Flare, SpyCloud, KELA, Cyberint) do not publish prices.

### Cited Findings
**HIBP: structure and prices (2025-2026)**
- The current plan families are Core, Pro and High RPM. Each is priced "from" $4.39 (Core), $379 (Pro) and $1,150 (High RPM) per month when paid annually. Enterprise is a fourth option — [HIBP subscription page (search excerpt)](https://haveibeenpwned.com/Subscription); [CRN Australia 2026 (search excerpt)](https://www.crn.com.au/news/2026/cybersecurity/have-i-been-pwned-now-supports-msps)
- Pro 1 to Pro 5 cover 50, 100, 200, 400 and 800 domains, at effective monthly rates from $379 to $4,599. Checkout bills the full term upfront. "Pro is designed for MSPs and organisations managing customer domains" — [HIBP subscription page (search excerpt)](https://haveibeenpwned.com/Subscription)
- An HIBP support article lists different monthly-billing figures: Pro 2 at US$849 per month monthly or US$699 per month annually, and Pro 3 and Pro 4 at $1,599 and $2,999 monthly. This may be out of date — [HIBP support: choosing a tier](https://support.haveibeenpwned.com/hc/en-au/articles/8144327776783)
- MSPs "can purchase a Pro or Enterprise plan to monitor the domains of the organisations they support". All Pro plans include unlimited breached addresses per domain, so plan size depends only on domain count — [HIBP support: MSP article](https://support.haveibeenpwned.com/hc/en-au/articles/7627506052111-We-re-an-MSP-can-we-monitor-the-domains-of-other-organisations-we-provide-services-to)
- Verification: Pro subscribers can verify through a DNS TXT record via the API, or through an email link sent to admin@ or postmaster@ when they don't control the customer's DNS. Auto subdomain verification covers subdomains once the apex is verified — [HIBP support (search excerpt)](https://support.haveibeenpwned.com/hc/en-au/articles/7627506052111-We-re-an-MSP-can-we-monitor-the-domains-of-other-organisations-we-provide-services-to); bulk domain verification API: [Troy Hunt](https://www.troyhunt.com/passkeys-k-anonymity-searches-massive-speed-enhancements-bulk-domain-verification-api/)
- The Terms of Use restrict using domain search for third parties "unless you have purchased a Paid Service which expressly allows you to do so" — [HIBP Terms of Use (search excerpt)](https://haveibeenpwned.com/TermsOfUse)
- In February 2025 HIBP said it would likely ban resellers from buying subscriptions, citing poor behaviour and support burden. A white-label "HIBP inside Hakira" offer must therefore stay within the Pro/MSP terms — [The Register, 13 Feb 2025](https://www.theregister.com/2025/02/13/hibp_reseller_ban/)
- Older or conflicting figures: the 2023 "Pwned 1-4" tiers ($3.95 to $115 a month) are superseded — [Troy Hunt, 2023](https://www.troyhunt.com/welcome-to-the-new-have-i-been-pwned-domain-search-subscription-service/). A 2026 guide cites a "Pwned 5" at $326 a month as of June 2025, from support correspondence. This is unverified — [tech-insider](https://tech-insider.org/ca/have-i-been-pwned-setup-2026/)

**HIBP stealer logs**
- February 2025: HIBP added two APIs to query stealer logs by email domain and by website domain. They require verified control of the domain and "an appropriately sized subscription" — [Troy Hunt: experimenting with stealer logs](https://www.troyhunt.com/experimenting-with-stealer-logs-in-have-i-been-pwned/)
- The ALIEN TXTBASE corpus added 284M unique email addresses, with the websites they were entered into and the passwords used. It is searchable by email domain and by target-website domain — [Troy Hunt](https://www.troyhunt.com/processing-23-billion-rows-of-alien-txtbase-stealer-logs/); [BleepingComputer](https://www.bleepingcomputer.com/news/security/have-i-been-pwned-adds-284m-accounts-stolen-by-infostealer-malware/)
- Synthient threat data (2025): website addresses are searchable by verified domain owners via the API — [Troy Hunt: inside the Synthient threat data](https://www.troyhunt.com/inside-the-synthient-threat-data/)

**Alternatives**
- Hudson Rock (Israeli, infostealer intelligence): a Hudson Rock staff member described a domain query on the Cavalier API as a "complementary endpoint [that] will be always free". The thread also lists email, username and IP lookups, but it is about 2.5 years old — [GitHub rengine issue #1276](https://github.com/yogeshojha/rengine/issues/1276). Hudson Rock offers a free API key "for development and testing purposes", with requests reviewed manually — [Hudson Rock free API key](https://www.hudsonrock.com/free-api-key). A free account can track 3 emails, 3 domains and 3 usernames; commercial Cavalier pricing is on request — [Hudson Rock](https://www.hudsonrock.com/)
- Flare: prices are not published. Its MSSP program has an Entry Partner tier and a full MSSP Partner tier with co-branded reporting, portal white-labelling and SIEM/SOAR integrations. List pricing is in the partner guide and portal only — [Flare plans](https://flare.io/?p=15485); [Flare Reseller Program Guide](https://flare.io/wp-content/uploads/Flare-Reseller-Program-Guide.pdf); [Channel Futures](https://www.channelfutures.com/channel-sales-marketing/flare-unveils-enhanced-mssp-partner-program). Capterra and TrustRadius list no prices — [Capterra](https://www.capterra.com/p/251535/Firework/pricing/)

### Inferences
- Unit economics (estimate): HIBP Pro 1 costs about $379 a month (about ₪1,250) for 50 domains, which is about $7.6 (about ₪25) per domain per month. Pro 5 costs about $5.75 (about ₪19) per domain per month. A credential-monitoring add-on therefore needs a list price of at least about ₪49-79 per domain per month, or a minimum account size, before buying Pro 1 makes sense. Until there are about 20 or more paying domains, start with the Hudson Rock free teaser plus manual HIBP Core for Hakira's own domains only. Core cannot legally be used for customers' domains under the third-party clause.
- Implementation (HIBP): store the customer domain together with its HIBP verification state. Trigger verification by DNS TXT, reusing Hakira's existing DNS checks, or by email to admin@. Poll the breached-domain endpoint daily, diff against the last snapshot, and raise "new breached account" events in the existing what-changed and alerts pipeline. For stealer logs, store only email, website domain and date. Never fetch or store passwords. Show "N employees with credentials captured by infostealer malware; reset and check device".
- Legal (Israel): leaked employee emails are personal data, so Hakira acts as a processor for the customer. This needs a DPA or terms clause, access limited to owner and admin roles, and retention limits. Stealer-log details (which sites an employee logged into) can reveal private life, so show only work-domain sites by default. Do not scrape or buy from criminal markets yourself.
- Free-scan teaser: Hudson Rock domain lookups return counts only ("X employee or user devices infected"), with no emails shown until the domain owner verifies. This lowers privacy risk. Confirm the commercial-use terms with Hudson Rock first.

### Gaps
- SpyCloud, DeHashed, Constella, KELA, Cyberint (Check Point) and Webz.io dark-web API prices: no public prices found in this session.
- I could not confirm the current HIBP monthly-billing (not annual) prices. HIBP pages were blocked, and the support article conflicts with the plan page.
- Whether Hudson Rock's free endpoints may be used commercially inside a paid SaaS is unverified.

---

## Q2. DMARC management: competitor RUA ingestion, MSP programs and pricing; effort to build a basic receiver; 2024-2025 mailbox-provider rules

### Takeaway
Gmail (enforcement ramp-up from November 2025) and Microsoft Outlook.com (from 5 May 2025, for senders of more than 5,000 messages a day) now reject or junk mail that is not authenticated or aligned. That makes DMARC reporting a concrete SMB pain, not an abstract one. Competitors do not publish MSP prices. Open-source parsedmarc shows that a basic RUA receiver is a modest build: a mailbox plus XML parsing plus aggregation. RUF (forensic) reports carry message content and should be skipped.

### Cited Findings
- Microsoft: domains sending more than 5,000 emails a day to Outlook.com, Hotmail and Live must pass SPF, DKIM and DMARC from 5 May 2025. DMARC needs at least p=none, aligned with SPF or DKIM (preferably both). Non-compliant mail goes first to Junk and may later be rejected with error 550 5.7.515 — [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/exchange/exchange-online-to-require-authentication-for-high-volume-senders/4399730); [Microsoft support: 550 5.7.515](https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com)
- Google: "Gmail is ramping up its enforcement on non-compliant traffic", with temporary and permanent rejections, rolled out gradually. Error texts cover missing SPF, DKIM failure and a missing DMARC policy — [Google Email sender guidelines FAQ](https://support.google.com/a/answer/14229414). Vendors describe this as a November 2025 shift to active rejections, with the bulk threshold at 5,000 or more messages a day — [Red Sift](https://redsift.com/resources/blog/gmails-enforcement-ramps-up-what-bulk-senders-need-to-know); [Valimail](https://www.valimail.com/?p=11424)
- EasyDMARC MSP plan: per-domain monthly pay-as-you-go with a 10-domain minimum (sources conflict on the minimum), and no published price. DMARC and DNS Manager are included; Sender Insights and Threat Intelligence are add-ons — [Palisade](https://www.palisade.email/learning/easydmarc-pricing); [DMARCguard MSP guide](https://dmarcguard.io/blog/dmarc-for-msps/)
- EasyDMARC direct plans: Plus at $35.99 a month (2 domains) and Premium at $71.99 a month (4 domains), billed yearly — [Reachkit](https://reachkit.ai/directory/tools/easydmarc)
- MSP or wholesale prices for EasyDMARC, PowerDMARC, Sendmarc, Red Sift, dmarcian and Valimail are "Not disclosed". Lower-cost tools publish wholesale per-domain prices from about $0.50 (VerifyDMARC) to $4.00 (Albaspot, DMARCeye). This is a vendor's own comparison — [DMARCguard](https://dmarcguard.io/blog/dmarc-for-msps/)
- parsedmarc (open source, Python) parses aggregate (RUA, draft and 1.0 formats) and forensic (RUF) reports, plus SMTP TLS reports (RFC 8460). It ingests over IMAP, Microsoft Graph or the Gmail API and outputs to Elasticsearch, Splunk or Kafka. Its docs warn you "may not want to save forensic reports" in regulated settings, because they contain real message samples. Aggregate reports arrive at least daily; forensic reports are rare. A `strip_attachment_payloads` option exists — [parsedmarc on PyPI](https://pypi.org/project/parsedmarc/8.3.0/); [parsedmarc docs](https://github.com/domainaware/parsedmarc/blob/76a8f61d408fd09c76f37c786fbb371ec22ed0d3/docs/index.rst)

### Inferences
- Build outline, estimated at about 2-4 developer-weeks for the MVP:
  1. A dedicated receiving domain (for example reports.hakira.example) with an MX record into an inbound-mail service or a self-hosted mailbox. Each customer adds `rua=mailto:<tenant-token>@reports...` to their DMARC record.
  2. Cross-domain reporting needs the receiver to publish the authorisation record `<customer-domain>._report._dmarc.<receiver-domain> TXT "v=DMARC1"`, or a wildcard. This is from my recollection of RFC 7489 §7.1; verify against the RFC.
  3. Unzip and gunzip each report, parse the XML with a hardened parser (no external entities, size limits against zip bombs), and keep only the aggregate rows: source IP, count, disposition, DKIM and SPF results and alignment.
  4. Enrich source IPs with reverse DNS and ASN to recognise known senders (Microsoft 365, Google, SendGrid, Mailchimp, local Israeli SMS and email platforms).
  5. UI: show "unauthorised senders", "legitimate senders not aligned" and "ready to move to quarantine or reject" with a guided p= progression.
  6. Do not offer RUF, or offer it only as off by default. Reuse parsedmarc as a library (Apache-2.0 licence; verify) rather than writing the parser from scratch.
- Hakira's existing differentiator is the daily DNS diff. Combined with RUA data, it can say: "you added SPF include X, and now Y% of mail aligns".
- Pricing room (estimate): since big vendors hide MSP prices and low-cost tools quote $0.50-$4 per domain wholesale, a bundled "DMARC monitoring included" in Hakira's plan, rather than a separate SKU, competes well for SMBs.
- Legal: aggregate reports contain IP addresses and volumes, low privacy risk. RUF contains headers and possibly bodies, high privacy risk under Amendment 13. That is another reason to skip it.

### Gaps
- Exact current Valimail, dmarcian, PowerDMARC, Red Sift OnDMARC and Sendmarc MSP prices and partner terms were not found. All are quote-based.
- No data on how many Israeli SMBs send more than 5,000 messages a day. Most SMBs are below the bulk threshold, but they are still affected by alignment-based filtering. That last point is an inference.

---

## Q3. Cyber insurance: what Israeli and global SMB insurers require, whether scans are accepted, partnership models

### Takeaway
Global SMB insurer applications converge on a short list: MFA on email, remote access and admin accounts; offline or segregated backups (weekly or more often, tested); EDR coverage; patching; and exposed RDP or VPN. Carriers such as Coalition and At-Bay run their own external scans. I found no evidence that any carrier formally accepts a third-party scanner report in place of its own scan. Partnership models are discounts, premium credits and policyholder perks rather than "scan acceptance". Israeli insurers' actual application forms were not publicly findable.

### Cited Findings
- Coalition's application (as reproduced by third parties) asks which services enforce MFA: email; VPN, remote desktop or other remote access; and network or cloud administration and other privileged accounts. It also asks whether the insured keeps "at least weekly backups of all sensitive or otherwise critical data and all critical business systems offline or on a separate network" — [Coalition application mapper (third party)](https://cyber-application-mapper.theartofservice.com/carriers/coalition/); [biz59](https://biz59.net/tools/cyber-application-check)
- A CFC application wording asks "What percentage of endpoints do not have EDR deployed and why". Brokers note that "EDR deployed" means an active, monitored agent — [Managed Nerds](https://www.managednerds.tech/blog/cyber-insurance-mfa-edr-questions); [biz59](https://biz59.net/tools/cyber-application-check)
- Vendor and broker commentary says underwriters increasingly reject self-attestation on critical controls and want screenshots, RMM or PSA exports, and third-party verification. No carrier is named — [Capital Techies](https://capitaltechies.com/cybersecurity-requirements-for-cyber-insurance-and-how-to-prove-it); [search summary]
- Coalition and At-Bay scan the applicant's external attack surface. Sources conflict on cadence: Coalition is described as monthly or continuous, At-Bay as a pre-quote snapshot — [BindLedger](https://www.bindledger.com/blog/what-underwriters-see-when-they-google-your-company); [CoverCompete](https://covercompete.com/blog-cyber-risk-report.html)
- At-Bay partner model: every policyholder gets the At-Bay Security Partner Network, including a 15% discount on Rapid7 InsightVM. KnowBe4 offers 20% off a 3-year awareness subscription for At-Bay policyholders. Approved MDR may earn premium credits, and M365 high-priority controls can save "up to 15%" on premium — [At-Bay Security Partner Network](https://www.at-bay.com/security-partner-network/); [KnowBe4 At-Bay offer](https://www.knowbe4.com/at-bay-offer); [At-Bay premium savings](https://at-bay.com/?p=2952); [Stance MDR broker FAQ](https://www.at-bay.com/wp-content/uploads/2023/10/Stance-MDR-Broker-FAQ.pdf)
- AIG US small business: policyholders with annual premium of $899 or less get loss-control tools, including an external security rating — [AIG cyber loss control for small businesses (PDF)](https://AIG.com/content/dam/aig/america-canada/us/documents/business/cyber/02_aig-cyber-loss-control-services-for-small-businesses-ua.pdf). AIG UK's digital cyber application is tiered, so a quote is possible on the minimum mandatory questions — [AIG UK application infographic](https://www.aig.co.uk/content/dam/aig/emea/united-kingdom/documents/Financial-lines/Cyber/cyber-infographics.pdf)
- Israel: AIG Israel launched a digital SMB insurance platform in May 2023 and cited more than 500,000 small businesses in Israel — [Walla](https://finance.walla.co.il/item/3579595); [Funder](https://www.funder.co.il/article/148462)
- Israeli brokers say SMB cyber underwriting uses a company questionnaire covering turnover, data and security measures. Without 2FA, regular backups and antivirus, insurers refuse or charge a high premium. These are broker and commercial-site claims, not insurer documents — [Hashomer insurance](https://hashomer-ins.co.il/business-insurance/comparison); [BSITE](https://bsite.co.il/security/cyber-and-information-security-small-businesses/)
- Indicative Israeli SMB cyber premiums: ₪1,800-4,500 a year for basic cover (one broker) versus ₪3,000-8,000 (another). Sources diverge — [Hibur insurance](https://hibur-ins.co.il/%D7%91%D7%99%D7%98%D7%95%D7%97-%D7%A1%D7%99%D7%99%D7%91%D7%A8/); [Hamaarav](https://hamaarav.co.il/%D7%A1%D7%99%D7%99%D7%91%D7%A8-%D7%9C%D7%A2%D7%A1%D7%A7%D7%99%D7%9D-%D7%A7%D7%98%D7%A0%D7%99%D7%9D-%D7%9B%D7%9E%D7%94-%D7%A2%D7%95%D7%9C%D7%94-%D7%94%D7%92%D7%A0%D7%94-%D7%91%D7%A1%D7%99%D7%A1%D7%99/)

### Inferences
- Insurance-readiness module. Map each typical question to a Hakira evidence source and a status (verified by Hakira / self-attested / unknown):
  - MFA on email → M365 MFA coverage (verified).
  - MFA on privileged accounts → M365 admins without MFA (verified).
  - Conditional access or security defaults (verified).
  - Mail-forwarding rules, a BEC indicator (verified).
  - SPF, DKIM and DMARC at enforcement (verified).
  - Remote access (RDP or VPN) exposed to the internet → gap; needs feature 6 (passive exposed services).
  - Backups offline, weekly, tested (self-attested, with an upload slot for a screenshot).
  - EDR on what share of endpoints (self-attested; later read from Defender for Business via Graph — check scopes and licensing).
  - Patching cadence (self-attested; partly the passive version findings).
  - Awareness training (self-attested).
- Output: an "insurance pack" PDF in Hebrew and English that a broker can attach. Wording: "Prepared to help answer common cyber-insurance application questions. Not an insurer form; the insurer's own questions and scan prevail."
- Partnership model to pursue (estimate): broker and agency partnerships, where Israeli insurance agencies give the free scan to SMB clients before renewal, rather than direct carrier "scan acceptance". Also policyholder-perk listings, like the At-Bay Security Partner Network. At-Bay was founded by Israelis and has R&D in Israel (background knowledge; verify), so it is a plausible first conversation.

### Gaps
- No public cyber application forms were found for Phoenix, Harel, Migdal, Clal, Menora, AIG Israel, Shomera or Ayalon. Obtaining them likely needs a licensed agent.
- No source confirms any carrier (global or Israeli) formally accepting third-party external-scan reports in underwriting.
- Coalition's own current application PDF was not retrieved; the wording above comes from third-party mappings. Cowbell and Beazley SMB application specifics were not retrieved.

---

## Q4. Israeli regulation mapping: Data Security Regulations 2017, Amendment 13, INCD guidance; safe "supporting evidence" wording

### Takeaway
Amendment 13 (in force 14 August 2025) brought administrative fines, and the Privacy Protection Authority (PPA) has already fined a small business over an online privacy notice. The 2017 Data Security Regulations' "basic" level applies to most SMB databases that hold no sensitive data. Hakira's checks can serve as supporting evidence for a few concrete requirements: securing internet-connected systems, encrypting transfers, mapping systems, and detecting incidents. They can never show "compliance". The INCD "7 iron rules" for SMBs is the natural plain-language checklist to map to.

### Cited Findings
**Amendment 13**
- In force 14 August 2025. Basic obligations (notably the duty to inform under s.11) apply to every business that collects personal information. Small businesses with non-sensitive data fall into a lighter tier but still need baseline documents and customer notices — [Appotto](https://appotto.com/en/articles/amendment-13-privacy-law); [Simple-web](https://www.simple-web.co.il/en/blog/privacy-law-amendment-13-business-guide)
- Database registration now applies mainly to public bodies and data brokers (s.8A). A collection holding only names and contact details on up to 100,000 people is not a "database" for this purpose — [search summary of Appotto, Simple-web and Ayit](https://ayit.io/blog/privacy-law-amendment-13)
- Fines: reported as fixed amounts of ₪15,000 to ₪300,000 depending on the violation, plus per-person components, with reduced amounts for "micro" and "small" businesses. Other sources cite up to ₪320,000 per violation, ₪640,000 per offence, or 5% of turnover. These are inconsistent and need checking against the statute — [S-law](https://s-law.io/en/blog/new-fines-privacy-law); [BigID](https://bigid.com/blog/what-israel-amendment-13-means-for-businesses-in-2025/); [RecordingLaw](https://www.recordinglaw.com/world-laws/world-data-privacy-laws/israel-data-privacy-laws/)
- Statutory damages without proof of harm are reported as up to ₪10,000 for a closed list of breaches by one source, versus up to ₪100,000 per person by another. This conflict is unresolved — [Simple-web](https://www.simple-web.co.il/en/blog/privacy-law-amendment-13-business-guide); [RecordingLaw](https://www.recordinglaw.com/world-laws/world-data-privacy-laws/israel-data-privacy-laws/)
- First enforcement (July-September 2026): three PPA fine decisions, against a health fund, a small leisure business (incomplete online privacy notice) and a municipality — [StarAudit](https://staraudit.org/news/israel-s-first-administrative-fines-under-amendment-13-a-new-enforcement-era-for-privacy-c)

**Data Security Regulations 2017 (תקנות הגנת הפרטיות (אבטחת מידע), התשע"ז-2017)**
- Levels: an individually managed database (limited track), basic, medium and high. Basic is the default for any database not listed in the first or second schedule and not managed by an individual. In practice that means non-sensitive, non-public-body databases — [SEC-IT](https://sec-it.co.il/security-levels/); [full text at DPO Israel](https://dpoisrael.com/law/security-regulations/)
- Basic-level obligations, per a law-firm summary: a security procedure; a document on database structure and an inventory; suitability checks and training before granting access; a list of valid permissions; an incident-handling procedure; and a supplier agreement under Reg. 15. The same summary cites retaining security data for 24 months — [Melnik law office](https://www.melnik.org.il/database-security-level-israel/)
- At basic level the security procedure applies only partly, there is no periodic review of incidents, and of Reg. 11 only (a) and (b) apply (documenting incidents and a handling procedure) — [SEC-IT](https://sec-it.co.il/security-levels/)
- Sources differ on whether the "database definitions document" (מסמך הגדרות מאגר) is part of the individual-track obligations or of basic level and above — [SEC-IT](https://sec-it.co.il/security-levels/) vs. [Adv. Asaf Shalev presentation](https://www.idu.org.il/wp-content/uploads/2022/03/%D7%AA%D7%A7%D7%A0%D7%95%D7%AA_%D7%94%D7%92%D7%A0%D7%AA_%D7%94%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA_-_%D7%90%D7%91%D7%98%D7%97%D7%AA_%D7%9E%D7%99%D7%93%D7%A2__%D7%91%D7%A8%D7%A0%D7%A2.pdf)

**INCD SMB guidance**
- "7 iron rules for cyber protection for small and medium businesses" (gov.il). Rules seen in search excerpts: a security procedure known to all employees; limiting employee access by need and banning unapproved software installs and unknown removable media; making sure the ISP router firewall is on and configured, and PC firewalls enabled; software licensing and updates (INCD: 90% of attacks identified "last year" exploited an unpatched vulnerability); and securing Wi-Fi with encryption and a strong router password. The remaining rules were not visible — [INCD 7 iron rules (search excerpt; gov.il not fetchable)](https://www.gov.il/he/pages/iron_rules_for_cyber_protection_for_small_and_businesse)
- INCD SMB backup-policy guidance (v1.4 PDF) — [gov.il PDF](https://www.gov.il/BlobFolder/generalpage/smb_backup/he/%D7%93%D7%92%D7%A9%D7%99%D7%9D%20%D7%9C%D7%9E%D7%93%D7%99%D7%A0%D7%99%D7%95%D7%AA%20%D7%92%D7%99%D7%91%D7%95%D7%99%20%D7%91%D7%A2%D7%A1%D7%A7%D7%99%D7%9D%20%D7%A7%D7%98%D7%A0%D7%99%D7%9D%20%D7%91%D7%A8%D7%90%D7%99%20%D7%94%D7%92%D7%A0%D7%AA%20%D7%94%D7%A1%D7%99%D7%99%D7%91%D7%A8%20v1.4.pdf). The 3-2-1 backup rule is presented as an INCD recommendation — [search summary](https://www.sba.org.il/hb/Pages/cyber.aspx). An older INCD small-business recommendations document dates from June 2018 — [search summary]
- National Cyber Portal, launched (per its title) as INCD's first portal with free tools for citizens and businesses — [gov.il](https://www.gov.il/he/pages/portal041126)

### Inferences
- Mapping table (Hakira check → requirement it supports). The clause references are from my recollection of the regulation text; verify each against [the full text](https://dpoisrael.com/law/security-regulations/) before publishing:
  - TLS certificate validity and protocol, HSTS → Data Security Regs: secure communication when transferring data over the internet (I believe Reg. 14); INCD rule on updates.
  - Disclosed server versions and outdated software → Regs: securing database systems and updates (I believe Reg. 13); INCD rule 4 (licensing and updates).
  - Subdomain inventory (CT logs) and takeover → Regs: inventory and mapping of database systems (basic-level "structure and inventory" document, per Melnik); helps the customer keep that inventory current.
  - M365 MFA and admin MFA → Regs: identification and authentication for access (access-control regulation; verify number); INCD rule 2 (limit access).
  - External forwarding rules → Regs: documenting security incidents (Reg. 11(a)-(b) at basic level); an unexpected forwarding rule is a reportable-incident indicator.
  - Monitoring history and change events (24-month retention) → supports the reported 24-month security-data retention (Melnik).
  - SPF, DKIM and DMARC, lookalike domains → no direct clause; supports the "reasonable security" duty and phishing prevention. Map to the INCD SMB guidance instead.
  - NEW cheap check: "privacy notice present and linked from the homepage, in Hebrew" → Amendment 13 duty to inform (s.11). This is exactly what the first small-business fine was about. Passive, low effort: crawl the homepage and footer links for "מדיניות פרטיות", "privacy". Report presence only, not adequacy.
- Safe wording (suggested): "Hakira's findings can serve as supporting technical evidence for selected requirements of [regulation]. They do not assess legal compliance, do not cover organisational, physical or documentation requirements, and are not legal advice." Avoid "compliant", "approved" and "certified". In Hebrew: "ממצאים אלה עשויים לשמש ראיה טכנית תומכת לחלק מהדרישות… אינם מהווים חוות דעת משפטית או אישור עמידה". The Hebrew wording should be checked by an Israeli privacy lawyer.

### Gaps
- Could not read the gov.il pages (blocked). Need the full list of the 7 iron rules, the "Cyber Defense Methodology v2" SMB profile and current PPA guidance documents on Amendment 13 for SMBs.
- Exact Amendment 13 fine schedule for small and micro businesses: conflicting secondary sources. Check the statute (ספר החוקים) or the PPA.

---

## Q5. MSP needs from a multi-tenant console; Israeli MSP landscape

### Takeaway
MSPs are a growth channel for security (Kaseya 2025-2026). Their main obstacle is "client apathy", so tools that produce persuasive client-facing reports matter. Concrete patterns competitors already ship for MSPs: bulk or alias-based domain verification (HIBP), co-branded or white-label reports, and SIEM/SOAR/PSA integrations (Flare). No Israeli MSP market data was found.

### Cited Findings
- Kaseya 2025 Global MSP Benchmark: 67% name cybersecurity among their fastest-growing revenue categories. "Client apathy towards cyber risks" became the number 1 hurdle when offering security, up from 7th in 2024 — [Kaseya blog](https://www.kaseya.com/blog/key-findings-from-kaseyas-2025-global-msp-benchmark-report/). 33% count enhanced security services as a top revenue source (Kaseya snapshot), versus "73% derive the most revenue from security services" (Techzine on Kaseya research). These figures are inconsistent — [Techzine](https://www.techzine.eu/news/security/117261/kaseya-research-security-biggest-driver-of-revenue-for-msps)
- Kaseya 2026 State of the MSP: about 71% of MSPs reported year-over-year growth in cybersecurity revenue, the highest of any service category — [Kaseya 2026 State of the MSP (PDF)](https://www.kaseya.com/wp-content/uploads/dlm_uploads/2026/04/Kaseya_2026-State-of-the-MSP_report_2026.pdf)
- HIBP MSP features: Pro plans for customer domains, DNS-TXT verification via API, verification by email to admin@ or postmaster@ when the MSP doesn't control DNS, auto-subdomain verification, and a bulk domain verification API — [HIBP support](https://support.haveibeenpwned.com/hc/en-au/articles/7627506052111-We-re-an-MSP-can-we-monitor-the-domains-of-other-organisations-we-provide-services-to); [Troy Hunt](https://www.troyhunt.com/passkeys-k-anonymity-searches-massive-speed-enhancements-bulk-domain-verification-api/)
- Flare's MSSP program: tiers with co-branded reporting, white-labelled portal and SIEM/SOAR integrations — [Flare plans](https://flare.io/?p=15485); [Channel Futures](https://www.channelfutures.com/channel-sales-marketing/flare-unveils-enhanced-mssp-partner-program)

### Inferences
- MSP console specifics that go beyond the earlier analysis:
  1. Bulk onboarding by CSV of domains, auto-running the free scan for each.
  2. Prospecting mode: scan a domain without verification, produce a teaser PDF with the MSP's logo, and limit detail until the prospect verifies.
  3. Domain verification by DNS TXT or by email to admin@ (copy HIBP), needed before showing credential leaks or any personal data.
  4. Per-client plan or licence and a per-client invoice export. Billing itself can wait.
  5. Risk acceptance per finding (reason, expiry date, approver), so recurring daily scans don't nag.
  6. A PSA ticket push. Start with a generic webhook plus email-to-ticket, which works with any PSA via its email parser. Add native HaloPSA, Autotask and ConnectWise APIs later, if demand is proven.
  7. MSP-level roles (technician vs account manager) and audit log.
- Client apathy as the top hurdle supports investing in executive PDFs, insurance packs and what-changed narratives over more checks.

### Gaps
- No Israeli MSP landscape data found: number of MSPs, typical client counts, or which PSA or RMM tools dominate in Israel. Suggest interviews or the Israeli IT-services association.
- Typical clients per MSP: not found in the Kaseya excerpts.

---

## Q6. CVE/KEV matching from passive banners: value vs noise; how ratings vendors label confidence

### Takeaway
Banner-based CVE matching is very noisy: an academic study found 95% of Shodan's banner-based CVE detections were false positives. SecurityScorecard handles this by scoring only when product, CVE and version all match exactly. Otherwise it files the item as a "Potential Vulnerability". Hakira should copy this two-level labelling and add KEV only as a priority signal on confirmed matches.

### Cited Findings
- SecurityScorecard scanning is passive: "We do not do intrusive scans to determine if a device or system is actually vulnerable." The result "is a finding as a Potential Vulnerability, unless we can 100% determine the version externally through metadata." A score-impacting vulnerability needs a product-to-CVE match, a CVE that applies to specific versions, and an identified matching version — [SecurityScorecard CVE Detection FAQ](https://support.securityscorecard.com/hc/en-us/articles/20478766517019-CVE-Detection-FAQ); API issue name `potentially_vulnerable` — [SecurityScorecard support](https://support.securityscorecard.com/hc/en-us/articles/10771255494427)
- USENIX Security 2025: Nuclei found 95% of Shodan's banner-based detections to be false positives. Three commercial services and Nuclei scans showed significant discrepancies — [USENIX Security 2025 paper](https://www.usenix.org/system/files/usenixsecurity25-huang-szu-chun.pdf)
- Vendor-neutral guidance: banner-derived results are more likely to be false positives, for example when the banner shows a base version but a patched, backported build is installed — [IBM QRadar docs](https://www.ibm.com/support/knowledgecenter/en/SSKMKU/com.ibm.qradar.doc_cloud/c_qvm_fp_how_detect.html)

### Inferences
- Implementation:
  1. Normalise disclosed versions (Hakira already collects server and framework versions from headers) to CPE.
  2. Match against NVD or CVE data and the CISA KEV catalogue, a free JSON feed (background knowledge; verify the current URL).
  3. Show three labels: "Confirmed version, known exploited (KEV)", "Confirmed version, CVE", and "Possible, version not confirmed (distribution backports likely)".
  4. Never let unconfirmed items change the score or trigger alerts.
  5. Add an "end-of-life software" signal (for example via endoflife.date data; verify its licence), which is lower-noise than CVE matching.
- Value for Israeli SMBs: moderate. Most SMB sites are hosted (Wix and similar) with no banner, but self-hosted WordPress, Exchange or OWA, and VPN appliances are high-value finds. Combine with the exposed-services gap (feature 6).

### Gaps
- No UpGuard methodology document found on banner-version confidence.
- Not verified: the licensing and commercial-use terms for passive internet-scan datasets (Shodan InternetDB, Censys) that would power an exposed-services check.

---

## Q7. Alerts channels: WhatsApp Business Cloud API pricing in Israel, Slack and Teams, channel preference

### Takeaway
WhatsApp utility templates in Israel cost roughly $0.0053 per message (about ₪0.02) on 2026 rate cards, which is negligible for security alerts. Marketing templates cost about $0.0353. The cost of WhatsApp is setup work (Meta business verification, template approval, opt-in), not per-message fees. No data was found on Israeli SMB channel preference.

### Cited Findings
- Israel 2026 rates (third-party summaries of Meta's rate card): marketing $0.0353, utility $0.0053, authentication $0.0053 — [QuickWA](https://quickwa.com/blog/whatsapp-business-api-pricing-israel); [FlowCall (Nov 2026)](https://www.flowcall.co/blog/whatsapp-business-api-pricing). Whale says this is about ₪0.02 and that the July 2026 rate update did not affect Israel — [Whale](https://whale.co.il/en/blog/meta-whatsapp-pricing-2026)
- Volume tiers: utility steps down from $0.0053 to $0.0050 and lower at higher volumes — [Srileo calculator](https://srileo.com/tools/whatsapp-api-pricing-calculator/israel/)
- Conflict: one source says utility templates sent inside an open 24-hour customer-service window have been free since 1 July 2025. Another says that from 1 October 2026 in-window utility templates are charged — [Srileo](https://srileo.com/tools/whatsapp-api-pricing-calculator/israel/); [Sleekflow](https://sleekflow.io/blog/whatsapp-business-price)
- Older rate: a January 2026 card listed Israel utility at $0.0067. An outlier Times of Israel blog claims about ₪0.08 to ₪0.045 — [Times of Israel blog](https://blogs.timesofisrael.com/israels-quiet-q2-2026-bot-pricing-reset/)

### Inferences
- Cost model (estimate): 1,000 customer accounts × 2 recipients × 10 alerts a month = 20,000 utility messages, about $106 (about ₪350) a month. Daily digest templates keep it lower.
- Implementation: Meta Cloud API directly (no BSP margin), or an Israeli BSP for Hebrew support. Use pre-approved Hebrew and English utility templates such as "ממצא חדש באבטחת {{domain}}: {{title}}. פרטים: {{link}}". Record opt-in on the user profile. Rate-limit to critical events plus a weekly digest. Never put sensitive details (leaked emails) in the message body; send a link that requires login.
- Slack and Teams: incoming webhooks are low effort, about 1-2 days each. Teams now uses Workflows or Power Automate webhooks after the retirement of Office 365 connectors (background knowledge; verify current Microsoft guidance). These channels matter mostly to MSPs and tech-savvy SMBs.

### Gaps
- Meta's official pricing page was not fetched. Confirm the Israel rate and the in-window rule there.
- No survey data on Israeli SMB owners' preferred alert channel. The common belief that WhatsApp dominates in Israel is plausible but not sourced here.

---

## Q8. Google Workspace read-only connection: scopes, verification and CASA, cost

### Takeaway
Keep a Workspace connector to Admin SDK Directory and Reports read-only scopes. Google's process puts "sensitive" scopes through a free verification review that typically takes 3-5 business days. "Restricted" scopes (Gmail data) need a paid third-party security assessment (CASA), with estimates from about $500 to tens of thousands of dollars. Workspace admins may also need to mark Hakira's OAuth client as trusted.

### Cited Findings
- Sensitive scopes require Google's review before users can grant access, and Workspace admins may restrict them to trusted client IDs. Sensitive verification typically takes 3-5 business days. Restricted scopes require verification, and "if you store or transmit restricted scope data on servers, then you need to complete a security assessment" — [Google: sensitive scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification); [Google: restricted scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification); [Google: Workspace considerations](https://developers.google.com/identity/protocols/oauth2/production-readiness/google-workspace)
- `admin.directory.user.readonly` covers only retrieving users and aliases — [Directory API authorization](https://developers.google.com/admin-sdk/directory/v1/guides/authorizing). I could not confirm its sensitivity label from the search; Google says the consent-screen configuration page shows it.
- CASA cost estimates vary: Google-cited assessor fees of about $500-$4,500 — [DeepStrike](https://deepstrike.io/blog/google-casa-security-assessment-2025); Tier 2 via TAC Security at about $540-$1,800 a year — [Bright Softwares](https://bright-softwares.com/blog/en/google-workspace/the-50000-gmail-add-on-myth-what-google-s-casa-certification-really-costs); claims of $15,000-$75,000 are called outdated or premium-tier. A Google Groups thread says Tier 2 self-scan is no longer an option for restricted scopes — [Google Groups](https://groups.google.com/g/google-apps-script-community/c/XgsHT2Fr7u8)

### Inferences
- MVP scope set (verify each label in the Cloud Console):
  - `admin.directory.user.readonly`: users, isEnrolledIn2Sv, isEnforcedIn2Sv, isAdmin. This gives an MFA-coverage parallel to M365.
  - `admin.directory.domain.readonly`
  - `admin.reports.audit.readonly`: admin and login audit, including suspicious logins and settings changes.
  - Possibly `apps.alerts` (Alert Center), read-only.
  - Avoid `gmail.settings.basic` and `gmail.settings.sharing`. I believe these are restricted, which means CASA; verify. Use the Admin audit or Reports events for forwarding-setting changes instead, where available.
- Alternative path: a service account with domain-wide delegation, granted by the customer admin in the Admin console. This may avoid the consumer consent-screen verification, but it is a heavier setup for SMB admins. Verify Google's current policy.

### Gaps
- No data found on Google Workspace vs Microsoft 365 share among Israeli SMBs.
- Admin SDK scope sensitivity labels not confirmed from a primary source in this session.

---

## Q9. Security awareness: low-effort options vs building phishing simulation; Israeli employee-privacy concerns

### Takeaway
Use low-effort options: a monthly Hebrew tip email tied to the customer's own findings, plus a referral or partner link to an established awareness vendor. Insurers already broker discounts for these, as with At-Bay and KnowBe4. Building phishing simulation conflicts with Israeli employee-privacy case law, which centres on proportionality and consent (the Isakov ruling), and with deliverability rules. No Israeli ruling directly on phishing simulations was found.

### Cited Findings
- At-Bay policyholders get 20% off a 3-year KnowBe4 Security Awareness Training subscription — [KnowBe4 At-Bay offer](https://www.knowbe4.com/at-bay-offer)
- Isakov (ע"ע 90/08, National Labor Court, 2011) is the leading Israeli ruling on employer access to employee email and computer use. Commentators describe it as one of the central rulings in the field — [Bizportal](https://www.bizportal.co.il/general/news/article/264033); [HUJI Law Journal article](https://lawjournal.huji.ac.il/sites/default/files/2024-12/%D7%90%D7%9C%D7%91%D7%99%D7%9F%20%D7%95%D7%A2%D7%95%D7%9E%D7%A8.pdf)
- Kol Zchut: employers must protect employee privacy, and technological monitoring should be used only with employees who explicitly consent (stated in the context of location tracking) — [Kol Zchut](https://www.kolzchut.org.il/he/%D7%A9%D7%9E%D7%99%D7%A8%D7%94_%D7%A2%D7%9C_%D7%A4%D7%A8%D7%98%D7%99%D7%95%D7%AA_%D7%94%D7%A2%D7%95%D7%91%D7%93%D7%99%D7%9D_%D7%91%D7%9E%D7%A7%D7%95%D7%9D_%D7%94%D7%A2%D7%91%D7%95%D7%93%D7%94)
- A labour court awarded ₪20,000 to an employee whose employer accessed her Facebook account and phone — [Kol Zchut](https://www.kolzchut.org.il/he/פיצויים_לעובדת_שפוטרה_לאחר_שהמעסיק_חדר_לחשבון_הפייסבוק_ולטלפון_הנייד_שלה)

### Inferences
- Phishing simulation in Israel would need, at least: a written employer policy, prior general notice to employees, data minimisation (store click or no-click, not credentials), and no individual disciplinary use. Under Amendment 13 the results are personal data about employees. It would also need allow-listing in M365 or Google, which is complex for SMBs. Effort is high (sending infrastructure, templates, landing pages, reporting); legal and reputation risk is medium to high. Recommendation: don't build; partner.
- Low-effort version: a monthly "3 things to do this month" email per tenant, generated from open findings plus one general tip. Add an "awareness" self-attestation item feeding the insurance pack.

### Gaps
- No Israeli court ruling or PPA guidance specifically on phishing simulations. Recommend a legal opinion before any build.

---

## Q10. Other commonly expected capabilities still missing

### Takeaway
Beyond the named features, the expected "platform hygiene" items are cheap and strengthen the regulatory and insurance story: 2FA or passkeys, risk acceptance with expiry, scheduled PDF reports, at least 24 months of audit history, an asset inventory view, a partner API and webhooks, and multi-domain per tenant. Benchmarking should wait until there is enough scan data.

### Cited Findings
- HIBP added passkeys and a bulk domain verification API for its own users and MSPs, a competitor-level baseline for account security and partner APIs — [Troy Hunt](https://www.troyhunt.com/passkeys-k-anonymity-searches-massive-speed-enhancements-bulk-domain-verification-api/)
- Data Security Regulations commentary cites retaining security data for 24 months — [Melnik](https://www.melnik.org.il/database-security-level-israel/)
- Rating vendors expose findings through an API with machine-readable issue types (for example SecurityScorecard `potentially_vulnerable`) — [SecurityScorecard support](https://support.securityscorecard.com/hc/en-us/articles/10771255494427)
- Flare's MSSP offering includes SIEM/SOAR integrations and co-branded reporting — [Flare](https://flare.io/?p=15485)
- Underwriters increasingly want evidence (screenshots, exports, third-party verification) rather than self-attestation, which supports audit-ready history and exports — [Capital Techies](https://capitaltechies.com/cybersecurity-requirements-for-cyber-insurance-and-how-to-prove-it)

### Inferences
- Priority order (estimates):
  1. TOTP 2FA plus passkeys (WebAuthn), with owners able to enforce 2FA for their tenant. About 1 week.
  2. Risk acceptance: status, reason, expiry and approver, with the audit trail in the evidence report. About 3-5 days.
  3. Scheduled monthly PDF by email. About 3 days, reusing the evidence report.
  4. Retain scan snapshots and change events for 24 months or more, with export to CSV or JSON. Check the storage cost.
  5. Asset inventory view (domains, subdomains, IPs, mail providers, M365 tenant) built from existing data. About 1 week.
  6. Read-only REST API plus signed outbound webhooks (findings created or resolved), which also serves PSA and Jira. About 1-2 weeks.
  7. Multi-domain per tenant, if not already supported.
  8. Benchmark vs peers by industry: only after there are hundreds of scans per sector, to avoid misleading comparisons.
- Payments (out of scope here but blocking): Israeli SaaS typically needs a local provider supporting ILS and tax invoices (חשבונית מס). No research was done in this session.

### Gaps
- No direct buyer survey evidence ranking these hygiene features. Prioritisation is an estimate.
- Israeli payment and invoicing providers and their fees were not researched.
