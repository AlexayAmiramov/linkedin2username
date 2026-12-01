# Trust Requirements and Go-to-Market Essentials for Hakira (Israeli SMB/MSP Cybersecurity SaaS), December 2026

Research method note (read first): All findings come from web search results gathered on 2026-12-01. Direct page fetching was blocked by this session's network allowlist for kamaze.co.il, guardz.com, betterstack.com, gov.il and persistsec.com. Several facts therefore rest on search-engine extracts of those pages rather than a full read, and are marked "(snippet)". USD figures are converted to ILS at an **assumed ~3.3 ILS/USD, which I did not verify**. Recompute with the current rate. Everything under "Inferences" is my estimate or synthesis, not sourced fact.

---

## Q1. Account security of the product itself: 2FA (TOTP, passkeys), SSO with Microsoft/Google, email verification, session and device management

### Takeaway
For a security vendor, MFA and SSO are now baseline expectations rather than premium features. CISA's Secure by Design pledge explicitly asks that MFA and SSO be available at no extra cost. NIST's final SP 800-63B-4 (July 2025) folds syncable passkeys into the main guidance. Hakira's current lack of 2FA and email verification is the most visible trust gap and the cheapest to close.

### Cited Findings
- CISA's Secure by Design pledge (launched 8 May 2024, 68 initial signers) covers enterprise software including SaaS. It says products should be secure out of the box, with MFA, logging and single sign-on available at no extra cost. The pledge is voluntary and self-reported. — [CISA Secure by Design Pledge](https://www.cisa.gov/securebydesign/pledge); [CISA announcement (archived)](https://cisa.gov/news-events/news/cisa-announces-secure-design-commitments-leading-technology-providers); [The Register, May 2024](https://www.theregister.com/2024/05/09/68_tech_firms_sign_cisas/)
- Security vendors that sell to SMBs and MSPs signed and report progress on the pledge. Examples include Sophos, Snyk and Bugcrowd, and CISA's progress-report page lists AWS, Microsoft and Fortinet. — [Sophos progress](https://www.sophos.com/en-us/blog/sophos-provides-progress-on-its-pledge-to-cisas-secure-by-design-initiative); [Snyk](https://snyk.io/blog/snyk-joins-cisas-secure-by-design-pledge/); [Bugcrowd](https://www.bugcrowd.com/blog/bugcrowds-commitment-to-cisas-secure-by-design-pledge/); [CISA progress reports](https://www.cisa.gov/secure-design-progress-reports)
- NIST SP 800-63B-4 was finalized on 31 July 2025, superseding the March 2020 version. The interim 2024 supplement on syncable authenticators (SP 800-63Bsup1) was withdrawn on 1 Aug 2025 and is "superseded in its entirety" by 800-63B-4. — [NIST CSRC SP 800-63B-4 final](https://csrc.nist.gov/pubs/sp/800/63/b/4/final); [NIST SP 800-63B Supplement 1](https://csrc.nist.gov/pubs/sp/800/63/b/sup/final)
- NIST's supplement treated synced passkeys as phishing-resistant when deployed per the guidance. According to vendor blogs, synced passkeys meet AAL2 and device-bound passkeys are the AAL3 option. I did not verify that mapping against the primary PDF. — [FIDO Alliance](https://fidoalliance.org/?p=77512); [Yubico blog](https://yubico.com/blog/new-nist-guidance-on-passkeys-key-takeaways-for-enterprises); [Corbado](https://www.corbado.com/blog/nist-passkeys)
- Google's Hebrew security checklist for 1–100-user businesses tells SMBs to enable two-step verification. Israeli SMB owners are therefore being taught to expect 2SV on their own accounts. — [Google Workspace Hebrew SMB checklist](https://knowledge.workspace.google.com/admin/security/security-checklist-for-small-businesses-1-100-users?hl=he)
- Microsoft 365 Business Basic lists at USD 6/user/month and Business Premium at USD 22 (annual plan) on Microsoft's Israeli site. Business Premium includes Defender-based protection. Many Hakira targets will already have an Entra ID tenant. — [Microsoft he-IL M365 compare (snippet)](https://www.microsoft.com/he-il/microsoft-365/compare-all-microsoft-365-products?tab=2)

### Inferences
- **2FA (TOTP plus recovery codes)** is the P0 fix. Enforce it for Owner/Admin roles and for all MSP-staff accounts, and make it optional but nudged for read-only users. Estimated effort is 3–5 dev-days with no license cost.
- **Passkeys (WebAuthn)** are P1. Estimated effort is 5–10 dev-days. They are a strong marketing point ("phishing-resistant sign-in", aligned with NIST 800-63B-4), and a security product that preaches anti-phishing should offer them.
- **"Sign in with Microsoft" (Entra multi-tenant OIDC) and "Sign in with Google"** are P1. Hakira already integrates read-only with M365, so Microsoft sign-in is natural and removes a password. Estimated effort is 3–7 dev-days with no license cost. If you follow CISA's pledge framing, SSO should not be paywalled. SAML/SCIM for MSPs can wait for demand.
- **Email verification** is P0 (1–2 days). Without it, anyone can create accounts with someone else's address. That is especially risky for a product that monitors a domain, and domain-ownership checks should be tied to verified email or DNS TXT.
- **Session and device management** is P0/P1 (3–5 days). It covers a list of active sessions with device, IP and location, revoke one or all sessions, an email alert on new-device sign-in, idle and absolute timeouts, and re-authentication for sensitive actions (adding an M365 connection, changing roles, exporting reports).
- Add a customer-visible audit log (logins, role changes, M365 connect/disconnect, exports). MSPs managing many tenants value it, and it feeds later ISO 27001 evidence.

### Gaps
- I found no Israeli-specific survey showing what share of SMB buyers check for 2FA or SSO in a vendor. The expectation is inferred from CISA and NIST norms and from vendor practice.
- I did not verify the exact NIST 800-63B-4 wording on syncable passkeys and AAL levels from the primary PDF.

---

## Q2. Public security posture: security page, security.txt (RFC 9116), vulnerability disclosure policy, bug bounty platforms and costs

### Takeaway
A /security page, a /.well-known/security.txt file and a VDP with safe-harbor language cost almost nothing and are what CISA asks signers to publish. Paid bug bounty platforms cost tens of thousands of dollars a year (Intigriti's buyer-reported median is about USD 42–44k), which is premature for Hakira at this stage.

### Cited Findings
- RFC 9116 (April 2022) defines security.txt, served at `/.well-known/security.txt`. "Contact" and "Expires" are the required fields. Optional fields include Encryption, Policy, Acknowledgments, Preferred-Languages, Canonical and Hiring, and the file should be digitally signed. — [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)
- Under CISA's pledge, signers commit to publish a VDP within one year. The VDP should authorize public testing, commit not to pursue legal action against good-faith researchers, provide a clear reporting channel, and allow coordinated public disclosure. — [CISA announcement (archived)](https://cisa.gov/news-events/news/cisa-announces-secure-design-commitments-leading-technology-providers); [CISA pledge PDF](https://www.cisa.gov/sites/default/files/2024-05/CISA%20Secure%20by%20Design%20Pledge_508c.pdf)
- **Intigriti** pricing is quote-based. The median contract is USD 42,500/year (CostBench, from 11 Vendr buyer-reported purchases), and Vendr separately lists a USD 44,000 median. CostBench says most companies start with a free two-week trial. Intigriti claims it charges only for valid findings (vendor claim). — [CostBench Intigriti](https://costbench.com/software/bug-bounty-pentest/intigriti/); [Vendr Intigriti](https://www.vendr.com/marketplace/intigriti); [Intigriti pricing](https://www.intigriti.com/pricing)
- **YesWeHack** sells annual subscription licenses with bounty payouts budgeted separately, and its UK G-Cloud pricing document says it charges no uplift or commission on payouts. An AWS Marketplace "Starter" listing at USD 99,999 looks like a placeholder and is unreliable. — [UK G-Cloud 15 YesWeHack pricing doc (Dec 2025)](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/documents/723920/539484723838229-pricing-document-2025-12-22-1155.pdf); [Vendr YesWeHack](https://www.vendr.com/marketplace/yeswehack)

### Inferences
- **P0 (1–2 days, about 0 ILS):** Publish security.txt (Contact: security@ address, Expires, Policy, Preferred-Languages: he, en, Canonical). Add a bilingual /security page covering architecture, encryption at rest, scrypt hashing, CSP, M365 read-only permission scopes listed explicitly, data retention and deletion, hosting location, sub-processors, and a backup/DR statement. Add a VDP with safe harbor. An optional Israeli lawyer review of the VDP and privacy pages would cost about 2–5k ILS (estimate).
- **Bug bounty:** Defer paid platforms. Start with a self-hosted VDP plus a "hall of fame". If you later want a platform, ask YesWeHack and Intigriti for startup or private-program pricing, since both are EU-based and work with Israeli companies. Do a pentest before any bounty.

### Gaps
- No HackerOne pricing for small or startup programs was found in this search round.
- I did not confirm whether Intigriti or YesWeHack have startup programs or restrictions for Israeli entities. The working assumption is that they don't, but it is unverified.

---

## Q3. External penetration test cost in Israel (ILS) for a small web app

### Takeaway
I found no published ILS price list. International benchmarks for a single small web app run from USD 3.4k (fixed, about 3 days, black box) to USD 5–15k (about 11k–50k ILS). An Israeli boutique test of Hakira, a single web app plus API with role-based access and an M365 OAuth flow, will most likely fall around 15k–45k ILS including retest. That range is an estimate.

### Cited Findings
- Pentest-Tools.com sells a fixed-price black-box web app pentest at USD 3,400 (about 11k ILS), with about 3 working days. — [Pentest-Tools.com](https://pentest-tools.com/services/web-app-penetration-testing)
- A basic web application assessment typically costs USD 5,000–15,000, and web app pentests overall range from USD 5,000 to 30,000. — [Bright Defense 2026](https://www.brightdefense.com/resources/penetration-testing-pricing); [CyCognito](https://cycognito.com/learn/penetration-testing/penetration-testing-costs)
- Mad Devs (via Clutch) packages run USD 6,500 / 13,000 / 24,000 by API-endpoint count, with "Small" covering up to 10 API endpoints. — [Clutch – Mad Devs](https://clutch.co/profile/mad-devs/it-security2-package)
- Israeli providers include AppSec Labs (specializing in web, REST API and mobile pentests) and Komodo Consulting ("available on demand"). Persist Security publishes an Israel pricing guide ("מחיר בדיקות חדירה בישראל – מדריך מקיף 2025"), but its figures could not be retrieved because the host was blocked. Astra lists Israel with a scan-plus-pentest subscription from USD 1,999/year. — [AppSec Labs](https://www.appsec-labs.com/); [Persist Security guide](https://persistsec.com/he/penetration-testing-pricing-israel/); [Astra Israel](https://www.getastra.com/pentest-services/israel)
- The INCD publishes rules for running penetration and resilience tests that require manual testing alongside automated tools. The Bank of Israel also publishes resilience-test rules for its clients. — [Bank of Israel resilience test rules (2022)](https://www.boi.org.il/media/e4witjil/נספח-שאלה-41-כללים-לביצוע-בדיקות-חוסן-מסמך-ללקוחות-גירסה-18-07112022.pdf)

### Inferences
- Budget **15k–45k ILS** (estimate) for a grey-box test of the web app and API, covering multi-tenant isolation, role escalation, the M365 OAuth token handling path, and the free-scan endpoint (SSRF and abuse). Insist on a retest and a short shareable attestation letter you can put on /security.
- For MSP buyers, "independent pentest within the last 12 months plus attestation letter" is probably more persuasive per shekel than any certification at this stage.

### Gaps
- No verified Israeli ILS price lists or daily rates for pentesters were found, since the Persist guide could not be fetched. The writer should treat the 15k–45k ILS figure as an estimate.

---

## Q4. SOC 2 Type I/II and ISO 27001 for a tiny startup: cost, time, automation platforms (Vanta, Drata, Secureframe, Sprinto, Scytale, Cypago), Standards Institution of Israel (SII), and whether Israeli SMBs and MSPs ask for them

### Takeaway
A first-year SOC 2 Type I for a lean startup typically costs USD 15–40k all-in (about 50k–130k ILS), and ISO 27001 for an SME about USD 8–30k (about 26k–100k ILS), with renewals often 30–50% higher. I found no evidence that Israeli small businesses ask vendors for either certification. MSPs, insurers and larger Israeli customers doing supply-chain checks are the likelier askers. Certification is a 6–18-month item, triggered by demand.

### Cited Findings
- **Platform price points:** Drata's Foundation package for 1–50 FTE is USD 15,000 per 12 months (AWS Marketplace). Vanta starts from about USD 10,000/year for SOC 2 only (third-party estimate). Sprinto's Starter Platform is USD 7,500 for up to 100 employees plus USD 2,000 for the first framework (AWS Marketplace). Scytale is estimated "from USD 7,500" (not vendor-confirmed). — [UnderDefense Drata pricing (Aug 2026)](https://underdefense.com/blog/drata-pricing/); [UnderDefense Vanta pricing (Jul 2026)](https://underdefense.com/blog/vanta-pricing/); [soc2auditors – Scytale pricing](https://soc2auditors.org/insights/scytale-pricing/); [Sprinto vs Scytale (vendor page)](https://scytale.ai/lp/sprinto-new/)
- **Vendr-based medians:** One source puts Drata Advanced at a USD 20,300 median (range 16.6k–39.7k, N=94). Year-1 startup discounts are often 20–40% and rarely locked in, and renewal quotes commonly land 30–50% higher. — [UnderDefense compliance automation pricing (Aug 2026)](https://underdefense.com/blog/compliance-automation-pricing/)
- **All-in SOC 2:** A lean startup pursuing SOC 2 Type 1 in 2026 should budget USD 15k–40k for year one (auditor, platform and internal time). Drata's own guide cites about USD 25k for a small startup. In one worked example a SOC 2 Type II audit adds about USD 12k from a CPA partner. Platform fees do not include the auditor. — [Drata SOC 2 cost](https://drata.com/learn/soc-2/cost); [TraceLayer SOC 2 cost 2026](https://tracelayer.it.com/blog/soc2-compliance-cost-2026); [soc2auditors Vanta pricing](https://soc2auditors.org/insights/vanta-pricing/)
- **ISO 27001:** SME first-year investment is typically USD 8k–30k. One 50-person example has preparation at USD 10–39k and Stage 1+2 audits at USD 14–16k. Surveillance audits are needed in years 2 and 3, with recertification in year 3. Internal staff time is the most underestimated cost. — [Vanta ISO 27001 cost](https://vanta.com/collection/iso-27001/iso-27001-certification-cost); [IT Governance](https://itgovernance.co.uk/iso27001-certification-costs); [Factorial](https://factorialhr.com/blog/how-much-does-iso-27001-certification-cost/)
- **SII:** The Standards Institution of Israel certifies information security management systems to ת"י 27001 (ISO/IEC 27001:2022) and does not publish prices. — [SII ISO 27001 page](https://www.sii.org.il/he/iso-27001)
- **Scytale** (Israeli-founded) bundles software with human compliance experts and supports SOC 2 and ISO 27001. Its pricing is on request. I found no search results for Cypago pricing. — [soc2auditors – Scytale SOC 2](https://soc2auditors.org/insights/scytale-soc-2/); [Capterra Scytale](https://www.capterra.com/p/246264/Scytale)
- **Demand signal from Israeli enterprises:** The INCD published (2022, v1.2) a supply-chain guidance document for the customer side, so larger Israeli organizations are being told to assess their suppliers' cyber posture. — [INCD supply chain guide (gov.il PDF)](https://www.gov.il/BlobFolder/guide/supply_chain_guide/he/%D7%98%D7%99%D7%95%D7%98%D7%94%20%D7%9C%D7%94%D7%AA%D7%99%D7%99%D7%97%D7%A1%D7%95%D7%AA%20%D7%94%D7%A6%D7%99%D7%91%D7%95%D7%A8%20-%20%D7%94%D7%A8%D7%97%D7%91%D7%94%20%D7%9E%D7%A7%D7%A6%D7%95%D7%A2%D7%99%D7%AA%20%D7%91%D7%A0%D7%95%D7%A9%D7%90%20%D7%A9%D7%A8%D7%A9%D7%A8%D7%AA%20%D7%90%D7%A1%D7%A4%D7%A7%D7%94-%20%D7%93%D7%92%D7%A9%D7%99%D7%9D%20%D7%A2%D7%91%D7%95%D7%A8%20%D7%A6%D7%93%20%D7%94%D7%9C%D7%A7%D7%95%D7%97%20%D7%92%D7%A8%D7%A1%D7%94%201.2%20v1.17.pdf)
- A Drata customer story (Sept 2026) frames compliance as "the gap standing between a startup and enterprise sales". This is vendor content that applies to enterprise buyers, not SMBs. — [Drata customer story](https://drata.com/customers/wins/the-compliance-gap-standing-between-a-startup-and-enterprise-sales)

### Inferences
- **For Israel, ISO 27001 (ת"י 27001) is the more locally recognized certificate**, from SII or another accredited body. SOC 2 matters mainly if you sell to US MSPs. My estimated year-1 ISO 27001 cost for a 2–5-person company using an automation platform is **about 60k–150k ILS**: platform 25k–50k, certification body audits about 25k–50k, and optional consultant time. Allow 4–9 months to certificate.
- **Do Israeli SMBs ask?** Probably almost never. Expect MSPs (who carry liability for tools they deploy), insurers and mid-market customers to ask a security questionnaire first. A good /security page, a pentest letter and a completed standard questionnaire (CAIQ-lite or SIG-lite) cover most early asks for less than 10% of the certification cost.
- Start "ISO-ready" hygiene now at little cost: an asset inventory, access reviews, a backup restore log, an incident response plan, a vendor list and change management notes. Certification then becomes faster when a channel partner demands it.

### Gaps
- No direct evidence (survey or article) was found on how often Israeli SMBs or Israeli MSPs require SOC 2 or ISO 27001 from SaaS vendors.
- No SII price for small-company 27001 certification, and no Cypago pricing, were found.

---

## Q5. Operational reliability: status page tools, uptime monitoring, backups and disaster recovery

### Takeaway
A public status page with external uptime checks can be had for free to about USD 20/month (about 0–70 ILS). The INCD's own SMB guidance stresses backups and restore testing, so Hakira should practice and publish what it preaches: documented RPO/RTO, off-site encrypted backups and tested restores.

### Cited Findings
- Instatus has a free tier and a USD 20/month Pro tier, with unlimited subscribers on free (guide updated June 2026). — [Dupple best status pages 2026](https://dupple.com/learn/best-status-page-services)
- Atlassian Statuspage gates full CSS/HTML/JS customization to its USD 399/month Business plan, and its pricing scales with subscriber count. It also needs third-party integration for monitoring. These claims come from a Better Stack-authored comparison. — [Better Stack: Statuspage vs Instatus](https://betterstack.com/community/comparisons/statuspage-vs-instatus/); [Better Stack vs Statuspage](https://betterstack.com/community/comparisons/better-stack-vs-statuspage/)
- Better Stack's pricing is page-based, with one public status page included in every paid plan, and it bundles uptime monitoring. This is vendor-authored. — [Better Stack vs Statuspage](https://betterstack.com/community/comparisons/better-stack-vs-statuspage/)
- openstatus (open source) publishes a 2026 price comparison of Atlassian, Instatus, Better Stack and Datadog, but the figures were not retrievable. — [openstatus comparison](https://www.openstatus.dev/guides/how-openstatus-compares-to-other-status-page-tools)
- INCD guidance "דגשים למדיניות גיבוי בעסקים קטנים בראי הגנת הסייבר" (June 2021) says small organizations often neglect backups and may discover after an incident that they cannot restore. — [INCD SMB backup guidance (gov.il PDF)](https://www.gov.il/BlobFolder/generalpage/smb_backup/he/%D7%93%D7%92%D7%A9%D7%99%D7%9D%20%D7%9C%D7%9E%D7%93%D7%99%D7%A0%D7%99%D7%95%D7%AA%20%D7%92%D7%99%D7%91%D7%95%D7%99%20%D7%91%D7%A2%D7%A1%D7%A7%D7%99%D7%9D%20%D7%A7%D7%98%D7%A0%D7%99%D7%9D%20%D7%91%D7%A8%D7%90%D7%99%20%D7%94%D7%92%D7%A0%D7%AA%20%D7%94%D7%A1%D7%99%D7%99%D7%91%D7%A8%20v1.4.pdf)
- In a Ministry of Economy and SME Agency survey of 902 Israeli businesses, periodic backups were the most common protective measure (63% of businesses that use any measure). The survey date was not confirmed. — [ICE](https://www.ice.co.il/digital-140/news/article/997997)

### Inferences
- **P0 (about 0.5 day, 0–70 ILS/month):** Set up external uptime checks on the app, API and the free-scan endpoint, plus a public status page at status.hakira.* (Instatus free or Better Stack free/paid). Self-hosted options such as Uptime Kuma or openstatus are possible, but a status page hosted on the same infrastructure defeats the purpose.
- **P0 (2–3 days, about 20–100 ILS/month storage):** Run nightly encrypted Postgres backups to a different provider or region, with 30-day retention and an immutable or object-lock copy, plus a quarterly restore drill logged as evidence. Publish targets such as "RPO ≤ 24h, RTO ≤ 8h" (example values to adapt), and keep the backup encryption key separate from the data-at-rest encryption key.
- Write a one-page incident response plan and customer notification commitment, which also feeds Amendment 13 obligations (see Q6).

### Gaps
- Better Stack's exact 2026 free-tier limits were not verified because its pricing page was blocked.
- I found no Israeli-specific buyer expectations for SaaS uptime SLAs.

---

## Q6. Vendor's own insurance (Tech E&O and cyber) and Israeli privacy-law obligations

### Takeaway
US benchmarks put Tech E&O for SaaS at about USD 1.1k–1.5k/year average (Vouch's startup median is USD 3.7k), roughly 3.6k–12k ILS. I found no Israeli premium data for vendor E&O. Separately, Israel's Privacy Protection Law Amendment 13 took effect on 14 Aug 2025 with stronger enforcement and fines, and Hakira holds customer data (M365 metadata, findings, user accounts), so a DPA and privacy documentation are trust items.

### Cited Findings
- Insureon puts the SaaS average at USD 126/month (USD 1,516/year) for Tech E&O. Its sister site TechInsurance gives USD 91/month (USD 1,094/year). Most IT businesses (51%) choose USD 1M per-occurrence and 1M aggregate limits. — [Insureon SaaS cost](https://www.insureon.com/technology-business-insurance/saas-companies/cost); [TechInsurance SaaS cost](https://www.techinsurance.com/technology-business-insurance/saas-companies/cost); [Insureon IT cost](https://www.insureon.com/technology-business-insurance/cost)
- Vouch's 2026 startup median for Tech E&O is USD 3,700/year, with a typical range of USD 1,300–12,400. — [Vouch Tech E&O cost](https://www.vouch.us/insurance101/tech-errors-and-omissions-insurance-cost)
- In Israel, The Phoenix (הפניקס) sells SMB office and shop policies ("EXTRA") with a cyber extension covering security breaches, privacy violation, ransomware and resulting loss of income. — [Phoenix office EXTRA](https://www.fnx.co.il/business-insurance/office-extra-insurance-policy/); [Phoenix shop EXTRA](https://www.fnx.co.il/business-insurance/store-extra-insurance-policy/)
- Israeli cyber premiums have reportedly fallen in recent years despite rising risk (Israel Hayom). An older Israel Defense article quotes an insurer saying a basic SMB cyber product starts at "a few hundred ILS per year" (dated, likely about 2016). — [Israel Hayom](https://www.israelhayom.co.il/tech/article/18218716); [Israel Defense via Makor Rishon](https://www.makorrishon.co.il/nrg/online/1/ART2/776/838.html)
- **Amendment 13** to the Privacy Protection Law (1981) took effect on **14 Aug 2025**. It expands enforcement powers and adds DPO requirements for certain organizations and larger financial sanctions. Sanctions are tied to the database's security level under the Privacy Protection (Data Security) Regulations 2017. The Federation of Israeli Chambers of Commerce published member guidance on it. — [Chamber of Commerce – Amendment 13](https://www.chamber.org.il/serviceslobby/legal/74023/164240/); [Goldfarb](https://www.goldfarb.com/he/%d7%9b%d7%a0%d7%99%d7%a1%d7%aa-%d7%aa%d7%99%d7%a7%d7%95%d7%9f-13-%d7%9c%d7%97%d7%95%d7%a7-%d7%94%d7%92%d7%a0%d7%aa-%d7%94%d7%a4%d7%a8%d7%98%d7%99%d7%95%d7%aa-%d7%9c%d7%aa%d7%95%d7%a7%d7%a3/); [RSM Israel](https://www.rsm.global/israel/he/node/228); [Maariv](https://www.maariv.co.il/news/law/article-1214933)
- Calcalist reports 2025 as the year the state's regulatory approach shifted, so that cyber security "moved from nice-to-have to mandatory". — [Calcalist](https://www.calcalist.co.il/article/r15yigbc1g)

### Inferences
- Get combined **Tech E&O and cyber liability** cover through an Israeli broker before the first paying MSP contract. Estimated budget is **4k–15k ILS/year** for 1–2M USD limits, but Israeli quotes may differ, and MSP contracts may require naming them as additional insured.
- Amendment 13 works both ways for Hakira. Hakira must publish a privacy policy and offer a DPA (a processor agreement with sub-processors, data location, retention and breach notification). Amendment 13 is also a **marketing hook** for SMBs, since external exposure and email-spoofing posture fall under "reasonable security".

### Gaps
- No Israeli premium quotes for vendor Tech E&O or cyber were found, and no data on Harel, Migdal, Clal, Menora, Direct or AIG Israel cyber products surfaced.
- The specific Amendment 13 and 2017 Data Security Regulations obligations for SaaS processors (contract terms, audit rights) were not confirmed from primary text.

---

## Q7. How Israeli SMBs buy cybersecurity, and the channel landscape (telcos, insurers, associations, government programs)

### Takeaway
Israeli SMBs mostly buy cyber as a cheap add-on from their telco or ISP (from about 10 to 49 ILS/month, about 119 ILS for endpoint protection) or through their IT provider. Adoption is driven by low awareness and price sensitivity. I found **no dedicated government cyber voucher or subsidy** for SMBs, only INCD guidance, the 119 hotline and MAOF's general subsidized consulting. Insurers have historically partnered with Israeli cyber-risk startups (Phoenix–Cytegic, Sayata–AXA), so insurer partnership is a plausible but unproven channel.

### Cited Findings
**Market size and behavior**
- Israel had about 685,000 businesses in 2024. 56.6% have no employees, 30.4% have 1–4 employees (11.2% of employment), 9.9% have 5–19 (17.6%), and 2.6% have 20–99 (20.1%) (OECD 2026). — [OECD Financing SMEs and Entrepreneurs 2026 – Israel](https://www.oecd.org/en/publications/financing-smes-and-entrepreneurs-2026_075d8058-en/full-report/israel_e39ce641.html)
- In a Ministry of Economy and SME Agency phone survey of 902 businesses (June–July of an unconfirmed year, likely 2023 or 2024), 5% said they suffered a cyberattack in the past year and 20% of those were seriously harmed. Businesses with 5–20 employees had the highest exposure (11%). The most common measures were backups (63%), built-in protection software (58%), regular updates (46%) and firewall (40%). — [ICE](https://www.ice.co.il/digital-140/news/article/997997)
- **Conflicting figure:** A mako op-ed cites a Central Bureau of Statistics survey finding about 44% of SMBs (up to 250 employees) experienced a cyberattack in the past year. The definitions ("attempt" vs "suffered") likely differ. — [mako](https://www.mako.co.il/nexter-news/Article-4ac4fb12b81d381027.htm)
- The Cybiz CEO (quoted by Israel Hayom) names known-vulnerability exploitation and phishing as the main entry routes. He gives three reasons for lack of protection: low awareness, not understanding the solutions, and unwillingness to invest. He says owners pick the base package without checking whether it is enough. — [Israel Hayom](https://www.israelhayom.co.il/tech/article/18218716)
- A Calcalist op-ed by the Cybiz CEO forecasts a ransomware wave aimed at SMBs, with attack attempts up more than 50% (industry forecast, not data). — [Calcalist](https://www.calcalist.co.il/calcalistech/article/by3vhj9dkg)

**Telcos (prices in ILS/month; all need direct confirmation)**
- **HOT / Cybiz** (a HOT and Code Blue venture) offers modular SMB security covering infrastructure, email and website scanning, data-leak protection and intelligence, monitoring and backup. Base packages start at **49 ILS/month**. — [Calcalist shopping](https://www.calcalist.co.il/shopping/article/bkigt44vjx)
- HOT Business lists **Cybiz Defense** (endpoint protection against ransomware and zero-day attacks) at **119 ILS/month** in a cloud PBX bundle (2 extensions, 1,000 minutes, 1 Cybiz Defense user), with prices valid as of 1.7.2025. — [kamaze HOT Business (snippet)](https://www.kamaze.co.il/Companies/7494/Hot/Business)
- **Bezeq Business** sells BCyber Watch (real-time attack detection) and BCyber Reports (scans for security gaps in computers and workstations), plus "Security Pro" (EDR, firewall and BCyber, custom-quoted). No business price was published. Bezeq launched Bcyber for businesses in 2015. Consumer reference points (kamaze, July 2026) are a Be router with built-in AI cyber protection at +21.90 ILS/month and antivirus at 9.90 ILS/month. Calcalist ran a Bezeq-sponsored article on its SMB cyber toolset. — [kamaze Bezeq Business (snippet)](https://www.kamaze.co.il/Reviews/14597/Com/Bezeq-Business); [Globes 2015](https://en.globes.co.il/en/article-1001077023); [kamaze Bcyber bundle (snippet)](https://www.kamaze.co.il/Deals/39625/Bezeq/bundle-100Mb-Be-Bcyber); [Calcalist sponsored](https://www.calcalist.co.il/article/hkzqp81cc)
- **Partner**'s CyberGuard is network-level browsing protection on cellular, with Fortinet, at **9.90 ILS/month** (undated review). It is a mobile product, not an SMB suite. — [kamaze Partner CyberGuard (snippet)](https://www.kamaze.co.il/Reviews/14545/Cellular/CyberGuard-partner)
- **Cellcom**'s "Cyber Mobile" is network-based protection for business, mainly small, customers (2018 review, no current price). — [kamaze Cellcom cyber (snippet)](https://www.kamaze.co.il/Reviews/14540/Cellular/cellcom-cyber)
- HOT Business also resells Check Point Harmony monthly with no commitment (no price). — [ICE](https://www.ice.co.il/digital-140/news/article/1041383)

**Insurers**
- The Phoenix sells cyber extensions inside SMB office and shop policies (see Q6). — [Phoenix office EXTRA](https://www.fnx.co.il/business-insurance/office-extra-insurance-policy/)
- **Phoenix + Cytegic**: a partnership to automate cyber-risk analysis and underwriting for Israeli SMBs (about 2019). — [InsuranceNewsNet](https://insurancenewsnet.com/oarticle/cytegic-and-phoenix-insurance-partner-for-cyber-risk-underwriting)
- **Sayata Labs** (Tel Aviv) scans SMBs from outside so insurers can underwrite cyber risk. It raised a USD 6.5M seed led by Elron and partnered with AXA (2019). This is the closest analog to "Hakira as an insurer data provider". — [Insurance Journal 2019](https://insurancejournal.com/news/international/2019/03/28/521827.htm); [Help Net Security](https://www.helpnetsecurity.com/2019/03/27/sayata-labs-seed-funding/)
- **At-Bay** (Israeli-founded cyber insurer) partnered with CrowdStrike to offer MDR to SMBs. JPost reports Munich Re agreed to acquire At-Bay at a USD 575M enterprise value (article date not confirmed). — [Calcalistech](https://www.calcalistech.com/ctechnews/article/rk3dscwq6); [JPost](https://www.jpost.com/business-and-innovation/tech-and-start-ups/article-906061)
- When a claim occurs, the insurer immediately brings in an incident-response firm, which is the typical SMB cyber policy structure in Israel. — [Israel Hayom](https://www.israelhayom.co.il/tech/article/18218716)

**Associations and government**
- **Lahav** (Bureau of Self-Employed and Business Organizations) groups about 40 (other sources say about 70) organizations, including the Bar Association and the accountants' and insurance agents' chambers. No cyber member benefit was found. — [Hamichlol – Lahav](https://www.hamichlol.org.il/להב_–_לשכת_ארגוני_העצמאים_והעסקים_בישראל)
- The **Federation of Israeli Chambers of Commerce** publishes legal guidance to members on Privacy Amendment 13. — [chamber.org.il](https://www.chamber.org.il/serviceslobby/legal/74023/164240/)
- The **SME Agency** delivers services through the **MAOF** branch network, and its phone line is 1-800-800-622 (Kol Zchut, updated July 2026). MAOF's subsidized business consulting covers, among other topics, **computing and digitization**, with extra hours for businesses in the north and the "Tkuma" region. No dedicated cyber subsidy was found. — [Kol Zchut – SME Agency](https://www.kolzchut.org.il/he/הסוכנות_לעסקים_קטנים_ובינוניים); [Bank of Israel webinar deck](https://boi.org.il/media/4app2iii/וובינר-קידום-עסקים.pdf)
- The SME Agency's acting head stressed raising cyber awareness among SMBs during the national emergency. The INCD developed "7 golden rules" for SMB cyber defense (contents not retrieved). — [ICE](https://www.ice.co.il/digital-140/news/article/997997)
- **INCD resources:** the 119 incident hotline and team@cyber.gov.il, SMB backup guidance (2021), and "Cyber Defense Doctrine for the Organization". — [Bank Hapoalim referencing INCD 119](https://www.bankhapoalim.co.il/he/data-security-and-digital-scams/business-cyber-space-security); [INCD doctrine PDF](https://www.gov.il/BlobFolder/guide/cyber_security_methodology_for_organizations_test/he/%D7%AA%D7%95%D7%A8%D7%AA%20%D7%94%D7%94%D7%92%D7%A0%D7%94%20%D7%91%D7%A1%D7%99%D7%99%D7%91%D7%A8%20%D7%9C%D7%90%D7%A8%D7%92%D7%95%D7%9F.pdf)
- The State Comptroller published a 2025 report on small businesses in the "Swords of Iron" war. It is useful context on SMB distress and government support, though not cyber-specific. — [State Comptroller 2025 – Small Businesses](https://library.mevaker.gov.il/sites/DigitalLibrary/Documents/2025/Swords-of-Iron-3/2025.6-Small-Businesses.pdf)
- Banks (e.g., Bank Hapoalim) publish SMB cyber guidance pages, so they are a possible content and co-marketing channel. — [Bank Hapoalim](https://www.bankhapoalim.co.il/he/data-security-and-digital-scams/business-cyber-space-security)

### Inferences
- **Price anchor in the Israeli SMB's mind is 10–120 ILS/month**, bundled with connectivity. Hakira should not try to beat telco bundles on price. It should position as "what an attacker sees plus the one fix", which telco endpoint bundles don't show, and as complementary to whatever endpoint and AV the business has.
- **Channel ranking for an early-stage company (estimate):**
  1. **Israeli MSPs and IT providers**: shortest cycle, and they need prospecting tools. Guardz's "Cyber Risk Prospecting Reports" show this is a proven hook.
  2. **Accountants (רואי חשבון) and lawyers** via Amendment 13 webinars: they reach many micro businesses, and Lahav includes their chambers.
  3. **Chambers of Commerce and MAOF consultants**: content partnerships and member discounts. MAOF digitization consultants could include a Hakira scan in their engagements.
  4. **Insurers and brokers**: a pre-underwriting external scan or post-binding risk-reduction tool, in the Sayata and Cytegic precedent. It is longer-cycle but high-leverage.
  5. **Telcos**: white-label or wholesale "external exposure report" module. These are big partners with long, procurement-heavy cycles, so attempt this only after traction.
- Because no cyber voucher exists, the **free scan is Hakira's own "voucher"**. Frame it as "the free check the state doesn't give you".

### Gaps
- No 012/Xfone business cyber offer was found. Cellcom's current SMB cyber price and Bezeq's business BCyber price were not found, and all telco figures need direct confirmation. kamaze.co.il was not fetchable.
- No info on Harel, Migdal, Clal, Menora, Direct, AIG Israel or Shirbit-successor cyber products, or on current scanner partnerships, was found.
- No Manufacturers Association small-business cyber program was found, and no information on the INCD's 7 golden rules content or any 2025–2026 INCD SMB program.
- I could not confirm the year of the 902-business survey.

---

## Q8. Competitors and pricing in ILS (Guardz, Cynomi, Coro, Cybiz and others), SMB willingness to pay, price anchoring

### Takeaway
The Israeli-founded SMB and MSP security platforms (Guardz, Coro, Cynomi) mostly hide MSP pricing behind "contact us". Public reference points are about USD 4–18 per user/month (about 13–60 ILS) for Coro, a legacy Guardz Pro at about USD 5/user/month, and local telco bundles at 49–119 ILS/month. Hakira's per-domain or per-tenant model differs from per-user endpoint suites, which helps avoid direct price comparison.

### Cited Findings
- **Guardz** (Israeli, MSP-only) prices per user with endpoint flexibility and asks buyers to contact sales. Capterra lists a free Community plan, Pro per user, and Ultimate on custom quote, with Ultimate including 24/7 MDR, compliance monitoring, cyber insurance and "free SMB leads". A legacy plan listed Pro at USD 5/user/month (about 16.5 ILS). Reviews mention a 100-user minimum for best pricing (anecdotal). A Capterra sidebar figure of "USD 395/user/month" looks erroneous. — [Guardz pricing (snippet)](https://guardz.com/pricing/); [Capterra Guardz pricing](https://capterra.com/p/10011525/Guardz/pricing/); [yespress](https://yespress.io/guardz); [Flamingo review Jul 2026](https://www.flamingo.run/blog/guardz-review-for-msps)
- Guardz reportedly raised a USD 56M Series B (aggregator source, verify). — [yespress](https://yespress.io/guardz)
- **Coro** (Israeli-founded) per Capterra has a free tier, Annual at USD 6.99 and Flexible at USD 8.99 per user/month. TrustRadius shows Flexible plus Cyber Advisor at USD 11.99 with 25% off annual, and SASE at USD 5.99. A 2023 press release says modules start at USD 4/user/month and all 14 modules cost under USD 18. Essentials is about USD 6/month (Coro site). — [Capterra Coro pricing](https://www.capterra.com/p/182368/Coronet/pricing/); [TrustRadius Coro pricing](https://www.trustradius.com/products/coro-cybersecurity/pricing); [BusinessWire 2023](https://www.businesswire.com/news/home/20231206915824/en); [Coro essentials](https://coro.net/essentials)
- **Cynomi** (Israeli, vCISO platform for MSPs) prices "per account", with one-time assessments and license types, and doesn't publish prices. Its guide says MSPs charge SMB clients USD 1,500–8,000/month for vCISO retainers (about 5k–26k ILS), and USD 4k–10k for larger companies. — [Cynomi pricing](https://cynomi.com/pricing/); [Cynomi vCISO costs guide](https://cynomi.com/learn/vciso-costs/); [Cynomi 2026 vCISO pricing models](https://cynomi.com/blog/vciso-pricing-models-for-msps-how-to-price-security-advisory-services-in-2026/)
- **Cybiz (HOT and Code Blue)** offers base packages from 49 ILS/month and Cybiz Defense at 119 ILS/month. Its scope includes infrastructure, email and website scanning, which overlaps directly with Hakira's external checks. — [Calcalist](https://www.calcalist.co.il/shopping/article/bkigt44vjx); [kamaze HOT Business (snippet)](https://www.kamaze.co.il/Companies/7494/Hot/Business)
- **ESET Israel** sells SMB bundles, MDR and a paid "health check" service, all priced on request. — [ESET IL small business](https://www.eset.com/il/business/small-business); [ESET IL health check](https://www.eset.com/il/business/services/healthcheck/)
- **Microsoft** reference: M365 Business Premium is USD 22/user/month (about 73 ILS), including Defender. — [Microsoft he-IL](https://www.microsoft.com/he-il/microsoft-365/compare-all-microsoft-365-products?tab=2)
- A free government external scan exists in the US: CISA offers free vulnerability scanning of internet-facing systems with weekly reports. This is a "free baseline" analog, and no Israeli equivalent was found. — [FTC page on CISA scanning](https://www.ftc.gov/node/54509)
- Astra (pentest plus scanning) lists Israel, from USD 1,999/year. — [Astra Israel](https://www.getastra.com/pentest-services/israel)

### Inferences (pricing proposal, all estimates)
- **Free:** one-off external scan with "the one fix", no sign-up (already built), used as the lead magnet.
- **SMB "Basic":** about **49–79 ILS/month per domain**, matched to the Cybiz 49 ILS anchor, covering daily monitoring, lookalike domains, email (SPF/DKIM/DMARC) and alerts.
- **SMB "Business":** about **149–249 ILS/month**, adding read-only M365 posture, the evidence report for insurer or accountant, and a monthly fix-verification report. That is still below one M365 Premium seat for a 3-person company.
- **Annual:** about 2 months free (≈17%) or up to 25% off, in line with Coro's 25% annual discount.
- **MSP wholesale:** per tenant per month (not per user). Estimated MSRP 79–149 ILS with a 25–35% partner discount, plus NFR. Plan for the MSP to resell at 150–400 ILS inside a managed bundle.
- Avoid per-user pricing. Hakira's value is per external attack surface (domain or tenant), which also separates it from Guardz and Coro per-user endpoint suites.

### Gaps
- No ILS pricing from Guardz, Cynomi or Coro in Israel was found. Israeli MSP resale prices are unknown.
- No hard data on Israeli SMB willingness to pay per month for cyber was found beyond telco anchors. A survey or 10–20 customer interviews would close this gap.
- Local MSSPs (e.g., Code Blue, Cybiz parents) and their SMB pricing were not researched in depth. CyberProof is enterprise MDR and was not researched.

---

## Q9. MSP partner programs: margins and discounts, NFR, co-branding, deal registration, and how Guardz, Coro and Cynomi structure them

### Takeaway
Typical security MSP programs give a **25–35% discount off MSRP in tiers**, with deal registration stacking roughly 5 points more. They also offer free NFR or internal-use licenses, MDF and co-branded prospecting assets. Guardz's playbook (free NFR Community Shield, prospecting risk reports, a referral bounty of up to USD 1,000 and a Growth Hub) is the template Israeli MSPs will compare Hakira against.

### Cited Findings
- **Coro** MSP tiers: registered "Pay as You Grow", Strategic (50–499 users) and Growth (500+ users), at **25%, 30% and 35% off MSRP**. It gives free internal-use licenses for active partners, and another Coro page uses different tier thresholds. **Coro Compass** (June 2025) is a two-tier program with MDF, deal protection and first right of refusal on expansions. Coro says MSPs set their own resale prices and margins, and the ConnectWise Marketplace listing highlights a multi-tenant console. — [Coro MSP partners](https://coro.net/partners/msps); [Channel Insider – Compass](https://www.channelinsider.com/news-and-trends/coro-compass-channel-program/); [BusinessWire Jun 2025](https://www.businesswire.com/news/home/20250605015943/en); [ConnectWise Marketplace – Coro](https://marketplace.connectwise.com/coro)
- **Guardz:** The free **Community Shield** plan is NFR for MSPs' internal use, and NFR or community licenses are granted on request to eligible partners. A referral program pays **up to USD 1,000 per MSP conversion**. The Growth Hub provides sales and marketing assets including SMB-facing decks, plus free **Cyber Risk Prospecting Reports** and ROI and risk-assessment reports for MSPs. Guardz MSP "can be licensed on a commission basis" (2023). — [MSSP Alert](https://msspalert.com/news/guardz-builds-msp-business-with-no-cost-community-shield-plan); [Dark Reading](https://darkreading.com/cybersecurity-operations/guardz-launches-free-community-shield-plan-to-empower-msps); [Channel Futures – Growth Hub](https://channelfutures.com/security/guardz-rolls-out-growth-hub-for-msps); [Guardz llm-info](https://guardz.com/llm-info/); [MSSP Alert – ROI reports](https://msspalert.com/news/guardz-offers-roi-reports-risk-assessments-for-msps); [CSO Online 2023](https://www.csoonline.com/article/3692628/israeli-cybersecurity-firm-launches-managed-services-offering-for-msps.html)
- Guardz grows the channel through distributors and partners (Channel Sales Pro, C-Data, Rain Networks, Foxpointe). — [Guardz – Channel Sales Pro](https://guardz.com/blog/guardz-partners-with-channel-sales-pro-to-accelerate-global-msp-channel-expansion/); [Guardz – C-Data](https://guardz.com/blog/guardz-and-c-data-partner-to-bring-scalable-cybersecurity-to-msps-serving-the-smb-market/)
- **Cynomi** prices per account with tiered plans and positions against RealCISO's "per-client/year affiliate tiers". It has an academy on building and selling vCISO offerings. — [Cynomi pricing](https://cynomi.com/pricing/); [Cynomi vs RealCISO](https://cynomi.com/compare/cynomi-vs-realciso/); [Cynomi Academy](https://cynomi.com/academy/building-selling-vciso/building-vciso-offering)
- Generic industry: base margins land "in the low twenties", and with a deal-reg bump and SPIFFs "many partners hit the thirty-percent mark" (sponsored-style roundup, anecdotal). Sophos offered an extra 5% on top of deal-registration discounts for MDR (promo ended March 2024). WatchGuard lists front-end discounts, back-end rebates, deal registration, co-op and MDF, and SPIFFs. — [Nerdbot 2026](https://nerdbot.com/2026/03/12/5-cybersecurity-partner-programs-for-resellers/); [Sophos partner news](https://partnernews.sophos.com/en-us/?p=7525); [WatchGuardONE benefits](https://www.watchguard.com/wgrd-partners/watchguardone-benefits)

### Inferences (proposed Hakira MSP program v1, estimates)
- **Registered partner:** 20–25% off MSRP, 2 free NFR tenants, a co-branded (MSP logo) free-scan link and evidence report, and a monthly-billed multi-tenant console.
- **Silver (10+ paid tenants):** 30% off, plus deal registration (+5 points and 90-day protection) and joint webinars.
- **Gold (40+ tenants):** 35% off, MDF or co-op for Hebrew webinars, first look at the roadmap, and a white-label option.
- **Referral (non-reseller, e.g., accountants):** 15–20% of first-year revenue, or a fixed bounty (e.g., 300–1,000 ILS). Guardz pays up to USD 1,000 per MSP conversion.
- The **prospecting report is the killer feature for MSPs**. A free external scan of a prospect's domain, co-branded and in Hebrew, that the MSP brings to a sales meeting maps exactly onto Hakira's existing free scan and evidence report.
- Billing must be monthly, per tenant, with no long commitment, matching HOT's "no commitment, monthly" style for Israeli SMB products.

### Gaps
- No public Guardz or Cynomi discount percentages, and no Israeli-market MSP margin norms, were found.
- No Israeli MSP community data (size, WhatsApp/Facebook groups, events) was found. Israeli MSP communities and distributors (e.g., local Atera, ConnectWise or N-able user groups) need primary discovery.

---

## Q10. Product-led growth: free-scan-to-paid conversion, time to value, referrals, Hebrew content and SEO, communities, webinars, landing page, launch sequence

### Takeaway
B2B freemium converts about 3–5% (good) to 8–12% (great), and the 2026 cross-model median is 8%. Product-qualified-lead targeting roughly triples conversion. Hakira's free scan is a strong top-of-funnel, but it must lead to a "verify ownership and start monitoring" activation step, and the landing page must show Hebrew pricing and trust proof.

### Cited Findings
- 2026 survey (about 200 B2B products; Kyle Poyar, ChartMogul and ProductLed): median free-to-paid conversion is 8%. ChartMogul benchmarks by model:
  - Freemium: 3–5% good, 8–12% great.
  - Trial without credit card: 4–6% good, 10–15% great.
  - Trial with credit card: 25–35% good, 50–60% great.
  - B2B-focused products: 6–10% good, 15–20% great.

  Conversion is counted as paying within 6 months. — [ChartMogul Conversion Report](https://chartmogul.com/reports/saas-conversion-report/); [Crazy Egg summary](https://www.crazyegg.com/blog/free-to-paid-conversion-rate/?gad=1)
- Per 1,000 site visitors, freemium produces about 90 signups vs about 45 for free trials, and trials produce about 3.6 paying customers. — [Crazy Egg](https://www.crazyegg.com/blog/free-to-paid-conversion-rate/?gad=1)
- Companies using PQLs convert at about 3x the roughly 9% average, but only about a quarter use them (ProductLed). — [Userpilot](https://userpilot.com/blog/freemium-to-premium)
- First Page Sage reports 18.2% organic opt-in trial-to-paid and 48.8% opt-out (card required). — [Powered by Search](https://www.poweredbysearch.com/learn/b2b-saas-trial-conversion-rate-benchmarks/)
- Freemium in B2B "only works at scale" (opinion). — [Userpilot freemium SaaS](https://userpilot.com/blog/freemium-saas/)
- Israeli SMB-facing Hebrew content is dominated by vendors (Microsoft he-IL, ESET IL blog, Google Workspace Hebrew checklist, Mastercard IL SMB trust center, banks). These are the pages Hakira must out-rank for "סייבר לעסקים קטנים" or "אבטחת מידע לעסקים קטנים". — [Microsoft he-IL SMB security](https://www.microsoft.com/he-il/security/small-medium-business?rtc=1); [ESET IL SMB readiness blog](https://www.eset.com/il/blog/business/data-and-business-protection/smb-cyber-readiness-road-to-resilience); [Mastercard IL SMB trust center](https://www.mastercard.com/il/he/business/ענף-תעשייה/small-medium-business/trust-center.html)
- **Payment:** Stripe's availability for Israeli-registered entities was not confirmed. A WooCommerce request for Israeli Stripe support remains open, and an October 2026 headline says Stripe is planning an Israel expansion and recruiting a country manager. Paddle operates as merchant of record that collects and remits taxes. — [WooCommerce feature request](https://woocommerce.com/feature-request/israel-stripe-support); [Placera Oct 2026](https://www.placera.se/telegram/stripe-planerar-expansion-i-israel-soker-landschef-20261020); [Paddle supported countries](https://developer.paddle.com/concepts/sell/supported-countries-locales)

### Inferences
- **Funnel targets (estimates, derived from the benchmarks):**
  - Free scan to account: 10–20%.
  - Account to activated: 40–60% within 24h. "Activated" means domain ownership verified via DNS TXT or email, monitoring on, and ideally M365 connected.
  - Activated to paid: 8–15% within 60 days (between the B2B "good" and "great" ranges).
  - Free scan to paid overall: about 1–3%.
- **Time-to-value targets:** free scan result in under 60 seconds; "one fix" shown on first screen; first fix verified in under 7 days, measured.
- **Landing page must-haves (Hebrew first, RTL, English toggle):**
  1. A one-line promise ("רואים את העסק שלך כמו שתוקף רואה אותו – ומתקנים דבר אחד").
  2. The free-scan box above the fold.
  3. A pricing page in ILS including VAT clarity (מחיר כולל/לא כולל מע"מ).
  4. A trust strip: 2FA and passkeys, encryption, read-only M365 scopes, Israeli company, pentest date, link to /security and the status page.
  5. A sample evidence report.
  6. Case studies (start with 3 design partners).
  7. An "For IT providers (MSP)" page.
  8. An Amendment 13 explainer.
  9. WhatsApp contact button, since Israeli SMB owners expect it.
  10. Accessibility statement (Israeli accessibility regulations; not researched here).
- **Hebrew SEO clusters to build (no volume data):**
  - סייבר לעסקים קטנים / אבטחת מידע לעסקים קטנים / הגנת סייבר לעסק
  - בדיקת אבטחה לאתר / סריקת אתר חינם
  - SPF DKIM DMARC מה זה / זיוף מייל של העסק / דומיין מתחזה
  - אבטחת Microsoft 365 לעסק
  - תיקון 13 חוק הגנת הפרטיות עסק קטן
  - ביטוח סייבר לעסק מה דורשים
- **Communities:** LinkedIn (Hebrew posts by founder), Facebook groups for Israeli small-business owners and IT managers, WhatsApp communities of accountants and MSPs, and monthly 30-minute Hebrew webinars co-hosted with an accountant, lawyer or insurance agent.
- **Referral:** give one month free per referred paying SMB, plus a cash or credit bounty for accountants and IT providers.
- **Launch sequence (estimate):**
  - Weeks 0–4: close trust P0 items; build the Hebrew landing, pricing and /security pages; set up payment.
  - Months 1–3: 5–10 MSP design partners with NFR and co-branded reports; 20–30 SMB pilots; 3 case studies.
  - Months 3–6: formal MSP program; webinars with accountants and Chambers; PR in Geektime/Calcalist around an "Israeli SMB external exposure" data report built from anonymized free-scan data.
  - Months 6–12: insurer and broker pilots; telco white-label conversations; ISO 27001 if partners demand it.

### Gaps
- No Hebrew keyword search-volume data was found (needs Google Keyword Planner or Ahrefs with Israel locale).
- No security-tool-specific free-scan-to-paid benchmarks were found. The figures above are generic B2B SaaS.
- Israeli payment options were not researched: local processors such as Cardcom, Tranzila and Grow/Meshulam, Paddle's eligibility for Israeli sellers, and Israel Tax Authority invoice-allocation-number ("חשבוניות ישראל") thresholds for B2B invoices. All need verification.
- Israeli web accessibility regulation requirements for the landing page were not researched.

---

## Q11. Metrics to track from day one, and privacy-friendly product analytics (Plausible, PostHog self-hosted)

### Takeaway
Track a small North Star around fixes, not scans: activation, time to first verified fix, monthly verified fixes per tenant, and churn. For a security product with a strict CSP, use cookieless Plausible on the marketing site and server-side PostHog events (EU cloud free tier or self-hosted) for the app.

### Cited Findings
- **Plausible:** hosted Starter is USD 9/month for up to 10k pageviews (Growth USD 14, Business USD 19). There is a 30-day trial and no free plan, but the self-hosted Community Edition is free (sources differ on feature parity). — [Seline – Plausible pricing (Aug 2026)](https://seline.com/blog/plausible-analytics-pricing); [OpenPanel open-source analytics 2026](https://openpanel.dev/articles/open-source-web-analytics)
- **PostHog:** the cloud free tier includes 1M analytics events/month, 5,000 session recordings and 1M feature-flag requests, with usage-based pricing beyond that. Sources conflict on self-hosted parity: one says self-hosting is now community-only and missing features, another says it is the same codebase. Self-hosting needs ClickHouse and Kafka, which is operationally heavy. — [PostHog pricing](https://posthog.com/pricing); [DEV – PostHog pricing teardown 2026](https://dev.to/beton/posthog-pricing-teardown-2026-57oo); [ossalt comparison](https://ossalt.com/guides/plausible-vs-matomo-vs-posthog-2026)
- Conversion is benchmarked as a free signup that pays within six months (ChartMogul definition), which is useful for consistent internal measurement. — [ChartMogul](https://chartmogul.com/reports/saas-conversion-report/)

### Inferences (metric set, definitions proposed)
- **Acquisition:** free scans per week, scan-to-signup %, and source (organic, MSP co-branded link, partner, webinar).
- **Activation:** % of new accounts that verify a domain and enable monitoring within 24h, % that connect M365 within 7 days, and time to first value (minutes from signup to first finding view).
- **Core value (North Star): monthly verified fixes per active tenant.** A fix is verified when a re-scan confirms the issue closed. Also track **median time to first verified fix** (days) and % of tenants with at least one verified fix in their first 30 days.
- **Revenue:** activated-to-paid % (60-day window), MRR, ARPA in ILS, annual-plan share, and expansion (domains or M365 added).
- **Retention:** monthly logo churn and revenue churn, plus "silent" tenants (no login and no fix in 30 days) as an early churn signal.
- **MSP:** active MSPs, tenants per MSP, prospect reports generated to tenants won, and time from MSP signup to first paid tenant.
- **Trust and ops:** 2FA adoption % (target 100% for admins), uptime %, backup restore test pass, open vulnerability reports, and mean time to remediate.
- **Implementation:** keep third-party JS out of the authenticated app (CSP). Send PostHog events server-side, with no session recording on pages showing customer findings. Use Plausible, cookieless, only on public pages, and document both in the privacy policy as sub-processors.

### Gaps
- No security-SaaS-specific churn benchmarks for SMB were found in this round.
- PostHog's current self-hosted feature parity (2026) is unresolved, with conflicting sources.

---

## Q12. Synthesis: prioritized trust checklist with effort and cost

### Takeaway
About 3–4 developer-weeks plus under 10k ILS of cash closes the trust gaps that an Israeli SMB or MSP will actually notice. Pentest and insurance (about 20k–60k ILS) come next. Certifications (60k–150k ILS or more) should wait for a partner who demands them.

### Cited Findings
- Expectation anchors: CISA pledge (MFA and SSO at no extra cost, VDP), NIST 800-63B-4 (passkeys), RFC 9116 (security.txt), INCD backup guidance, and Amendment 13 (privacy enforcement since 14 Aug 2025). — [CISA pledge](https://www.cisa.gov/securebydesign/pledge); [NIST 800-63B-4](https://csrc.nist.gov/pubs/sp/800/63/b/4/final); [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116); [INCD backup guidance](https://www.gov.il/BlobFolder/generalpage/smb_backup/he/%D7%93%D7%92%D7%A9%D7%99%D7%9D%20%D7%9C%D7%9E%D7%93%D7%99%D7%A0%D7%99%D7%95%D7%AA%20%D7%92%D7%99%D7%91%D7%95%D7%99%20%D7%91%D7%A2%D7%A1%D7%A7%D7%99%D7%9D%20%D7%A7%D7%98%D7%A0%D7%99%D7%9D%20%D7%91%D7%A8%D7%90%D7%99%20%D7%94%D7%92%D7%A0%D7%AA%20%D7%94%D7%A1%D7%99%D7%99%D7%91%D7%A8%20v1.4.pdf); [Chamber – Amendment 13](https://www.chamber.org.il/serviceslobby/legal/74023/164240/)
- Cost inputs come from Q3–Q6 above (pentest, SOC 2 and ISO, status page, insurance).

### Inferences: Prioritized checklist (effort = developer-days unless noted; costs are estimates in ILS)

| # | Priority | Item | Effort | Cash cost | Why |
|---|---|---|---|---|---|
| 1 | P0 | TOTP 2FA + recovery codes; enforced for Owner/Admin/MSP roles | 3–5 d | 0 | Most visible gap; CISA "MFA at no extra cost" |
| 2 | P0 | Email verification + domain ownership verification (DNS TXT) | 2–3 d | 0 | Prevents account and domain spoofing; needed before monitoring third-party domains |
| 3 | P0 | Session/device list, revoke, new-device email alert, timeouts, re-auth for sensitive actions; login rate-limit and lockout | 3–5 d | 0 | Account-takeover containment |
| 4 | P0 | security.txt (RFC 9116) + bilingual /security page + VDP with safe harbor | 1–2 d | 0–5k (legal review) | Cheap, expected by researchers and MSPs |
| 5 | P0 | Privacy policy, DPA and sub-processor list (Amendment 13) | 2 d + lawyer | 5k–15k | Legal exposure since Aug 2025; MSPs need a DPA |
| 6 | P0 | Off-site encrypted backups, restore drill, published RPO/RTO, 1-page IR plan | 2–3 d | 20–100/mo | Practice what INCD preaches |
| 7 | P0 | Uptime monitoring + public status page | 0.5 d | 0–70/mo | Transparency; free tiers suffice |
| 8 | P0 | Customer-visible audit log | 2–4 d | 0 | MSP requirement; future ISO evidence |
| 9 | P1 | Passkeys (WebAuthn) | 5–10 d | 0 | Phishing-resistant; strong differentiator for a security vendor |
| 10 | P1 | Sign in with Microsoft (Entra multi-tenant) and Google | 3–7 d | 0 | Fewer passwords; fits the M365 integration |
| 11 | P1 | External grey-box pentest by Israeli firm + retest + attestation letter | 2–3 weeks of vendor time | 15k–45k | Most persuasive proof per shekel |
| 12 | P1 | Tech E&O + cyber liability insurance | broker time | ~4k–15k/yr | Required by MSP contracts; protects against "your scan missed X" |
| 13 | P1 | Trust center: security questionnaire answers (CAIQ-lite), architecture diagram, M365 scopes, data residency | 2–3 d | 0 | Pre-empts questionnaires |
| 14 | P2 | ISO 27001 (ת"י 27001) via SII or another accredited body, with automation (Scytale, Drata, Vanta, Sprinto) | 4–9 months | ~60k–150k year 1 | Only when MSPs, insurers or mid-market demand it |
| 15 | P2 | SOC 2 Type I → II | 3–12 months | ~50k–130k year 1 | Mainly for US or global MSP expansion |
| 16 | P3 | Paid/private bug bounty (YesWeHack/Intigriti) | ongoing | often >100k/yr | After pentest and scale |
| 17 | P3 | SAML SSO + SCIM for larger MSPs | 5–10 d | 0 | Demand-driven |

### Gaps
- All costs in this table are estimates built from international USD benchmarks at an assumed ~3.3 ILS/USD, plus engineering judgment. None are Israeli quotes.

---

## Q13. Synthesis: go-to-market playbook for Israel (channels, partners, price benchmarks in ILS)

### Takeaway
Lead with MSPs and IT providers as the primary channel, using the free co-branded external scan as their prospecting tool. Use accountants, lawyers and Chambers, with an Amendment 13 and "reasonable security" message, as the SMB demand channel. Price per domain or tenant at 49–249 ILS/month, anchored against telco bundles (49–119 ILS). Approach insurers and telcos once there are 3+ case studies.

### Cited Findings
- Price anchors: Cybiz from 49 ILS/month; Cybiz Defense 119 ILS/month (July 2025); Partner CyberGuard 9.90 ILS/month; Bezeq consumer Be cyber +21.90 ILS/month (July 2026); Coro USD 6.99–8.99/user/month (about 23–30 ILS); Guardz legacy Pro USD 5/user/month (about 16.5 ILS); M365 Business Premium USD 22/user/month (about 73 ILS). — [Calcalist](https://www.calcalist.co.il/shopping/article/bkigt44vjx); [kamaze HOT](https://www.kamaze.co.il/Companies/7494/Hot/Business); [kamaze Partner](https://www.kamaze.co.il/Reviews/14545/Cellular/CyberGuard-partner); [kamaze Bezeq](https://www.kamaze.co.il/Deals/39625/Bezeq/bundle-100Mb-Be-Bcyber); [Capterra Coro](https://www.capterra.com/p/182368/Coronet/pricing/); [yespress Guardz](https://yespress.io/guardz); [Microsoft he-IL](https://www.microsoft.com/he-il/microsoft-365/compare-all-microsoft-365-products?tab=2)
- MSP program norms: 25/30/35% tiered discounts (Coro); NFR, prospecting reports and up to USD 1,000 referral (Guardz); deal-reg stacking about +5% (Sophos). — [Coro MSPs](https://coro.net/partners/msps); [Channel Futures](https://channelfutures.com/security/guardz-rolls-out-growth-hub-for-msps); [Sophos](https://partnernews.sophos.com/en-us/?p=7525)
- Insurer precedent: Phoenix–Cytegic SMB underwriting automation; Sayata external-scan underwriting with AXA. — [InsuranceNewsNet](https://insurancenewsnet.com/oarticle/cytegic-and-phoenix-insurance-partner-for-cyber-risk-underwriting); [Insurance Journal](https://insurancejournal.com/news/international/2019/03/28/521827.htm)
- Target pool: about 685k businesses, of which about 43% have employees (about 295k), with about 85k at 5–99 employees (computed from OECD shares). The 5–20-employee band had the highest attack exposure (11%) in the SME Agency survey. — [OECD 2026](https://www.oecd.org/en/publications/financing-smes-and-entrepreneurs-2026_075d8058-en/full-report/israel_e39ce641.html); [ICE](https://www.ice.co.il/digital-140/news/article/997997)

### Inferences
- **Ideal customer profile:** businesses with 5–50 employees, their own domain and M365, and an external IT provider. Typical sectors are accountants, law firms, clinics, real estate and insurance agencies. Many of these are Lahav member professions with client-data duties under Amendment 13.
- **Channel order:**
  1. 5–10 MSP design partners (NFR, co-branded scan link and report, Hebrew sales deck).
  2. Accountant and lawyer referral network plus Chambers and Lahav webinars.
  3. MAOF digitization consultants (add the free scan to their toolkit).
  4. Insurance brokers and agents (the scan as a pre-quote "risk hygiene" report).
  5. Insurers (Phoenix first, given its SMB cyber extension and history).
  6. Telcos (HOT/Cybiz and Bezeq Business) as a white-label external-exposure module, attempted last.
- **Messaging:** "תראה מה התוקף רואה – ותקן דבר אחד השבוע", plus "Hakira is complementary to your antivirus or telco package". Avoid fear-heavy claims and cite INCD and the SME Agency survey for credibility.
- **Price ladder (ILS, excluding VAT, estimates):**

  | Tier | Price | Notes |
  |---|---|---|
  | Free scan | 0 | |
  | Basic | 49–79/month per domain | |
  | Business (M365 + reports) | 149–249/month | |
  | MSP | MSRP 79–149/tenant/month | 25–35% discount tiers; 2–5 NFR tenants |
  | Annual | 2 months free | |

- **Launch sequence:** Trust P0 (≈4 weeks) → Hebrew landing and pricing plus payment → design partners (months 1–3) → MSP program, referrals and webinars (months 3–6) → data-driven PR report ("מה רואה תוקף ב-1,000 עסקים ישראליים", from anonymized free scans) plus insurer pilots (months 6–9) → certification and telco talks if demand (months 9–18).

### Gaps
- No Israeli MSP count or market size, Israeli MSP margin norms, or MSP community venues were found.
- No direct telco or insurer partnership terms (revenue share, wholesale pricing) for third-party SMB scanners in Israel were found. These need direct outreach.
- No evidence was found of any government cyber voucher or subsidy for Israeli SMBs in 2025–2026. This is a negative finding from search only, so confirm with the SME Agency (1-800-800-622) and the INCD.
