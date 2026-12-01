# Israel commercial and legal must-haves for launching Hakira (B2B SaaS, cybersecurity), as of December 2026

Research method note: these findings come from web searches done on 2026-12-01. Direct page fetches were blocked by this session's network allowlist (greeninvoice.co.il and pearlcohen.com failed to resolve), so most findings rely on search-result summaries of the pages, not on reading each page in full. Items marked "background knowledge" were NOT verified in this session and must be checked. Nothing here is legal or tax advice. Items marked LAWYER or ACCOUNTANT need a professional.

## 1. Payment providers with recurring billing (הוראת קבע באשראי / tokenization)

### Takeaway
Stripe still cannot pay out to an Israeli company's Israeli bank account (no confirmed Bank of Israel licence as of late 2026), so an Israeli founder selling to Israeli SMBs in ILS should use a local provider (Grow, Cardcom, PayPlus, Tranzila, Pelecard, CreditGuard/Hyp, iCredit). Published 2026 prices for small merchants are roughly 0.75% to 1.8% per transaction plus about ₪29 to ₪150 a month. All figures come from third-party comparison pages and are negotiable, so get written quotes.

### Cited Findings
- **Stripe, no local service:** Stripe "does not operate in Israel" and so "cannot assist local businesspeople in receiving payments into their Israeli bank accounts". The main route would be a Bank of Israel clearing licence. Stripe had never formally applied for one, only held preliminary talks. A later Globes piece says Stripe "is not connected to the Israeli financial system". The articles are undated in the search results and probably from 2023 to 2024 — [Globes: Stripe struggling to receive Israeli clearing license](https://en.globes.co.il/en/article-1001381078); [Globes on Collison visit](https://en.globes.co.il/en/article-Stripe-founder-Patrick-Collisons-Israel-visit-stirs-strong-feelings-1001495502)
- **Stripe, earlier groundwork:** Stripe opened an Israel office in 2022 ahead of entering the market — [Calcalist, 2022](https://www.calcalistech.com/articles/0,7340,L-3926338,00.html); [PYMNTS, 2022](https://www.pymnts.com/digital-payments/2022/us-fintech-stripe-preps-for-roll-out-in-israel/)
- **Stripe, signals in 2026:** Stripe is hiring a "Country Manager, Israel" to "establish the commercial and operational capabilities required to support Stripe's long-term presence" in Israel. A "Funded Startups – Israel" account executive job was posted on 26 Aug 2026. Neither proves the payments product is live for Israeli entities — [Stripe careers](https://stripe.com/jobs/search?gh_jid=8267857); [General Catalyst job board](https://jobs.generalcatalyst.com/companies/stripe/jobs/91147706-account-executive-funded-startups-israel)
- **Stripe via a foreign company:** a competitor page says Stripe's fees for Israel-linked businesses "depend on where your merchant entity is incorporated", which implies use through a foreign entity. This is a competitor's marketing claim — [Airwallex](https://www.airwallex.com/il/airwallex-vs-stripe)
- **Only five licensed clearers:** only five bodies hold a clearing licence in Israel (Globes, date uncertain) — [Globes](https://en.globes.co.il/en/article-1001381078)
- **Tranzila:** a licensed PSP under Bank of Israel supervision since 1999. Its developer docs cover charge, refund, token and 3DS flows — [Tranzila llms.txt](https://www.tranzila.com/llms.txt)
- **Generic card fees:** one third-party page puts Israeli card fees at about 1.5% to 3% and warns that headline rates leave out fixed per-transaction, FX and chargeback costs — [paymentproviders.io](https://paymentproviders.io/compare/tranzila-vs-paypercut?focus=fees)
- **2026 published or estimated small-merchant prices.** These come from Israeli comparison blogs and the search summary did not tie each figure to a single page — [arbiter.co.il 2026 comparison of 12 providers](https://arbiter.co.il/credit-card-clearing-comparison); [il-tools fees by turnover](https://il-tools.co.il/articles/clearing-fees-by-turnover); [il-tools small business](https://il-tools.co.il/best/best-clearing-small-business); [Sitelink 2026 guide](https://sitelink.co.il/web/ecommerce/payment-solutions-for-businesses-israel-2026/); [Orvirt developer comparison 2026](https://www.orvirt.com/blog/israeli-payment-providers); [Codix](https://codix.co/ecommerce-payment-gateway/)
  - **Grow (formerly Meshulam):** 0.75% per transaction with a ₪59/month plan (₪708/year), also quoted at ₪69/month. "Grow Light" is 1% per transaction plus ₪29/month. This is the most concrete published pricing.
  - **Cardcom:** about 1.2% to 1.8% per transaction, sometimes plus a fixed amount per transaction, with a package from ₪59/month (another source says about ₪49/month). Sources say it is negotiable.
  - **PayPlus:** 0.9% to 1.3% per transaction with ₪0 to ₪150/month, including plans with no monthly fee. An older page lists a ₪195 one-time setup, ₪59/month for up to 2,000 transactions, and 0.6% plus 1.2% fees. One source says pricing is by quote only.
- **PayPlus recurring billing:** supports recurring payments (Wix integration doc). No fees listed — [Wix help](https://support.wix.com/en/article/connecting-payplus-as-a-payment-provider)
- **Grow via a donation platform:** a donation platform says it processes ILS through Grow "starting at 1% and just 0.36% on average". This is a nonprofit-platform rate, not Grow's public merchant rate — [IsraelGives](https://israelgives.org/payments)
- **Merchants of record (Paddle, Lemon Squeezy):** Paddle's developer docs list Israel (IL) among supported countries/locales, but the snippet does not say whether that covers Israeli sellers' payouts or only buyer checkout — [Paddle supported countries](https://developer.paddle.com/concepts/sell/supported-countries-locales). Lemon Squeezy says sellers can be paid "via PayPal, Stripe, and many other direct deposit methods" (vendor claim) — [Lemon Squeezy](https://www.lemonsqueezy.com/paddle-alternative). Third-party comparisons say Paddle pays monthly and Lemon Squeezy every two weeks, with delays on international payouts — [Rework 2026 comparison](https://resources.rework.com/tools/billing-revenue/paddle-vs-lemon-squeezy)

### Inferences
- **Hosted page keeps Hakira out of most PCI work.** All the Israeli providers above offer a hosted or iframe payment page plus card tokens, which is the standard way to charge a card each month or year without Hakira storing card numbers. With a hosted page Hakira usually only needs the simplest PCI self-assessment (often called SAQ A). This is background knowledge. Confirm each provider's PCI statement.
- **Practical shortlist for Hakira:** Grow, Cardcom or PayPlus. Each has published developer APIs, tokenised recurring charges, webhooks or callbacks, and ready integrations with Israeli invoicing tools (Morning, iCount, Rivhit), so a Hebrew tax invoice or receipt can be issued automatically after each charge. Which provider pairs best with which invoicing tool must be checked case by case. Integration coverage was not verified in this session.
- **Two fee layers (background knowledge, ask every provider):** in Israel there are often two layers of fees. One is the gateway or terminal fee (the provider). The other is the acquirer's clearing commission (Isracard, Max, CAL) under a separate merchant agreement. Aggregator or "payment facilitator" style providers (Grow, PayPlus "all-in-one" plans) bundle both. Always ask whether the quoted % includes the acquirer commission.
- **USD:** most Israeli providers support USD charging, but often through a separate terminal or with FX conversion. Ask explicitly. Not verified in this session.
- **Merchant of record (Paddle / Lemon Squeezy) fits international sales only.** It fits poorly for Israeli SMB customers, who expect a Hebrew tax invoice from an Israeli supplier and want to deduct Israeli input VAT. An MoR could fit later for selling abroad. In that case Hakira's income from Paddle would likely be an export of services. ACCOUNTANT to confirm the VAT treatment. Background knowledge (unverified this session): Paddle's list price is about 5% + $0.50 per transaction, and Lemon Squeezy (acquired by Stripe in 2024) is about 5% + $0.50.
- **Cheapest launch option:** for the first few customers, a bank transfer (העברה בנקאית) plus a manually issued invoice from invoicing software costs almost nothing and needs no integration. Hakira already has manual licence codes, so this fits the current state.

### Gaps
- Official 2026 price lists for Cardcom, Tranzila, Pelecard, CreditGuard/Hyp and iCredit (Rivhit) were not found. Official pages could not be fetched (network allowlist).
- No current (2025 to 2026) news confirming or denying a Stripe licence application or launch was found. Check Stripe's official supported-countries page before deciding.
- Paddle and Lemon Squeezy eligibility for Israeli-resident sellers was not confirmed.
- API quality and webhook comparisons (beyond Tranzila's docs listing token and 3DS) were not verified.

## 2. Invoicing software APIs and the allocation-number (מספר הקצאה) rule

### Takeaway
Hakira needs invoicing software that issues Hebrew tax invoices and receipts automatically through an API. Morning (Green Invoice) has a documented API, but API access reportedly needs its "Best" plan or higher, and webhooks need "Extra". Since 1 June 2026, any tax invoice above ₪5,000 before VAT that a business buyer wants to deduct VAT on needs a Tax Authority allocation number. This hits Hakira's annual, 2-year and partner invoices, while monthly invoices are likely below the threshold.

### Cited Findings
- **Allocation-number thresholds:** an allocation number is a condition for the buyer to deduct input VAT on invoices above the threshold. The threshold was ₪10,000 from 1 Jan 2026 and ₪5,000 from 1 Jun 2026, measured before VAT — [gov.il service page](https://www.gov.il/he/service/request-assignment-number-for-tax-invoice); [Morning magazine](https://www.greeninvoice.co.il/magazine/מספר-הקצאה-לחשבונית/); [Kipa explainer 2026](https://www.kipa.co.il/כדאי-לדעת/1232040-0/)
- **Earlier threshold:** for 2025 the threshold was ₪20,000 excluding VAT (Herzog Fox Neeman, 2025 update) — [Herzog](https://herzoglaw.co.il/en/news-and-insights/vat-updates-for-2025-vat-rate-increase-israel-invoices-reform-and-the-economic-plan-bill/)
- **Consequence for the buyer:** without the number the business buyer cannot deduct the VAT, and the invoice is reportedly not recognised as an expense for income tax — [Morning, "new requirements from 1.6.26"](https://www.greeninvoice.co.il/israel-invoice/) (search summary)
- **Zero-rated invoices:** the State Comptroller notes the duty does not apply to zero-rate VAT invoices, which matters for invoices to foreign customers — [State Comptroller 2026 Economic Report 104](https://library.mevaker.gov.il/sites/DigitalLibrary/Documents/2026/Economic-Report/2026-Economic-Report-104.pdf)
- **Automation:** Morning automatically gets an allocation number for each relevant invoice above ₪5,000 once connected to the Tax Authority — [Morning](https://www.greeninvoice.co.il/israel-invoice/)
- **Morning API access:** API access "requires a Best plan or higher; webhooks require Extra plan". This is a third-party developer page, not official, so verify. There is a sandbox environment — [skillsmp Green Invoice skill](https://skillsmp.com/skills/skills-il-accounting-green-invoice-skill-md); official docs at [greeninvoice.co.il/api-docs](https://www.greeninvoice.co.il/api-docs/); plan list at [greeninvoice.co.il/pricing](https://www.greeninvoice.co.il/pricing) (prices not visible in search results)
- **Morning's own payment processing:** Morning advertises built-in clearing ("סליקה בילד אין"). The underlying processor and its fees were not shown — [Morning site](https://www.greeninvoice.co.il/מעבר-ממערכת-אחרת/)

### Inferences
- **Effect on Hakira's plans:** a monthly "monitor" or "business" plan priced under ₪5,000 before VAT does not need an allocation number. An annual or 2-year upfront invoice, or a partner (MSP) invoice, above ₪5,000 does need one if the buyer is an Israeli business deducting VAT. Choose invoicing software that requests the number automatically through the API. Morning does. iCount, Rivhit, EZcount and Invoice4U very likely do as well, since every certified Israeli invoicing system had to add it, but this was not verified here.
- **Ask the payment provider first:** pick the payment provider and the invoicing tool together. Most Israeli providers (Grow, Cardcom, PayPlus) can issue the invoice or receipt themselves or push it to Morning or iCount. Ask the provider which invoicing systems it auto-integrates with before choosing.
- **Document types:** an עוסק פטור issues only receipts (קבלה). An עוסק מורשה or company issues a tax invoice (חשבונית מס) or a combined tax invoice-receipt (חשבונית מס/קבלה). This is background knowledge. Check with an ACCOUNTANT.

### Gaps
- Morning's 2026 plan prices in ₪ were not visible. Official pages could not be fetched.
- No data was gathered on iCount, Rivhit, EZcount or Invoice4U API capabilities and prices.
- The exact 2024 thresholds (the rollout started in May 2024) were not re-verified. Only the 2025, Jan 2026 and Jun 2026 figures are sourced.

## 3. VAT and business form (עוסק פטור vs עוסק מורשה vs חברה בע"מ)

### Takeaway
Israeli VAT is 18%, in force since 1 January 2025. Sales to Israeli businesses carry 18%. Services to foreign residents can be zero-rated, subject to conditions an ACCOUNTANT should confirm. The 2026 עוסק פטור turnover ceiling is ₪122,833. A B2B security SaaS will quickly outgrow it, and B2B buyers usually prefer a supplier that issues tax invoices.

### Cited Findings
- **VAT rate:** standard VAT rose from 17% to 18% from 1 January 2025 — [Herzog Fox Neeman](https://herzoglaw.co.il/en/news-and-insights/vat-updates-for-2025-vat-rate-increase-israel-invoices-reform-and-the-economic-plan-bill/); [AWS Israel tax help](https://aws.amazon.com/tax-help/israel)
- **Zero rate:** 0% applies to exports and to services supplied to non-residents, among other categories. SaaS sold to Israeli customers is taxable at 18%. These are vendor guides, not the Tax Authority — [Kintsugi Israel VAT guide 2026](https://trykintsugi.com/sales-tax-guides/middle-east/israel)
- **עוסק פטור ceiling:** ₪122,833 for 2026. An exempt dealer must declare the previous year's turnover by 31 January each year — [Kol Zchut, עוסק פטור](https://www.kolzchut.org.il/he/עוסק_פטור); [Bizportal guide](https://www.bizportal.co.il/guides/news/article/20039167)
- **"Micro business" track (בעל עסק זעיר):** open in 2026 to Israeli-resident individuals with turnover up to the same ₪122,833, whether exempt or licensed dealers — [Bizportal](https://www.bizportal.co.il/guides/news/article/20039167); [gov.il micro-business service](https://www.gov.il/he/service/request-transfer-to-micro-business-owner)
- **Company registration fee:** about ₪2,559 online (reduced) or ₪3,123 regular, from the official 2025 fee table, which may have been updated for 2026. A commercial 2025 source quotes ₪2,497 online or ₪3,048 regular — [Companies Registrar fee table 2025](https://www.gov.il/BlobFolder/reports/companies-fee-rates-2020/he/companies-fee-rates-2025.pdf); [Morning magazine on company costs](https://www.greeninvoice.co.il/magazine/%D7%A4%D7%AA%D7%99%D7%97%D7%AA-%D7%97%D7%91%D7%A8%D7%94-%D7%91%D7%A2%D7%9E-%D7%A2%D7%9C%D7%95%D7%99%D7%95%D7%AA/)
- **Company annual fee:** ₪1,338 if paid by 31 Mar 2026, ₪1,777 from 1 Apr 2026. It is first due in the calendar year after registration — [gov.il annual fee](https://www.gov.il/he/service/company_partnership_annual_payment)
- **Total setup cost:** a commercial source estimates ₪3,000 to ₪6,000 for opening a company including services, plus an accountant retainer "from a few hundred shekels a month" (2025) — [Morning magazine](https://www.greeninvoice.co.il/magazine/%D7%A4%D7%AA%D7%99%D7%97%D7%AA-%D7%97%D7%91%D7%A8%D7%94-%D7%91%D7%A2%D7%9E-%D7%A2%D7%9C%D7%95%D7%99%D7%95%D7%AA/)

### Inferences
- **Recommended path for Hakira (ACCOUNTANT to confirm):** start as an עוסק מורשה (licensed dealer) rather than an עוסק פטור. Business customers want a tax invoice. Annual and partner deals will push turnover past ₪122,833. An exempt dealer cannot issue tax invoices.
- **When to incorporate:** move to a חברה בע"מ (company) before signing larger contracts or partner/MSP deals, or once profit makes the 23% company tax plus dividend tax cheaper than personal marginal rates. Background knowledge: the corporate tax rate is 23%. The most important reason for a security product is limited liability: if a customer is breached and blames the scanner, a company shields personal assets (together with a liability cap in the terms of service and insurance). Many Israel Innovation Authority programs and investors also require a company.
- **Foreign sales:** for customers abroad, invoices to foreign businesses will likely be zero-rated under VAT Law section 30(a)(5). That section reference is background knowledge, and the conditions (non-resident customer, service not tied to Israeli assets, and so on) need an ACCOUNTANT.
- **Accountant cost (rough estimate, not sourced):** about ₪300 to ₪800 a month for a licensed dealer and about ₪800 to ₪1,800 a month for a small company, plus an annual report fee. Get 2 to 3 quotes.

### Gaps
- No official Tax Authority guidance was fetched on the zero-rate conditions for SaaS sold to foreign customers.
- 2026 company-registration fee figures were not confirmed. The fee table found is for 2025.
- No sourced 2026 accountant price survey was found.
- Bank account opening costs and timelines for a new company were not researched.

## 4. Accessibility (נגישות): law, standard, statement, exemptions, risk

### Takeaway
Websites and apps that serve the public must meet IS 5568 at level AA, which is based on WCAG 2.0, and publish an accessibility statement (הצהרת נגישות, regulation 35ה). Violations can bring damages of up to ₪50,000 without proof of harm, and class actions are common. A business with average turnover of ₪100,000 or less (over 3 years) is reportedly fully exempt. Hakira's public marketing site and free-scan page are clearly in scope. Whether a login-only B2B app is "service to the public" is a question for a LAWYER.

### Cited Findings
- **The obligation:** the Equal Rights for Persons with Disabilities (Accessibility Adjustments for Service) Regulations, 2013 cover internet services from regulation 35. Regulation 35א requires level AA under the Israeli standard. Regulation 35ה is "accessibility statement for internet services" — [Regulations text, BGU copy](https://in.bgu.ac.il:443/logistics/DocLib/Pages/accessibility/accessibility-adjustments.pdf)
- **Who must comply:** websites and apps that serve the public in Israel must be accessible — [Kol Zchut](https://www.kolzchut.org.il/he/הנגשת_אתרי_אינטרנט_ואפליקציות_לאנשים_עם_מוגבלות)
- **Damages:** a violator may have to pay damages of up to ₪50,000 without proof of damage. One source also mentions a ₪150,000 figure — [Kol Zchut](https://www.kolzchut.org.il/he/הנגשת_אתרי_אינטרנט_ואפליקציות_לאנשים_עם_מוגבלות)
- **Standard version:** government material describes IS 5568 as based on WCAG 2.0 (2008). No official source confirmed a move to WCAG 2.1. Vendors recommend WCAG 2.1 as a safety margin, which is a commercial recommendation and not a legal requirement — [SI 5568 part 2, Sept 2023, gov.il](https://www.gov.il/BlobFolder/legalinfo/israeli_accessibility_standards_pdf/he/sitedocs_si-5568-2-september-2023.pdf); [EqualWeb](https://www.equalweb.com/p/34479/11529/israel_web_accessibility)
- **₪100,000 exemption:** businesses with average annual turnover of up to ₪100,000 (over 3 years) are fully exempt from website accessibility duties, per a secondary blog and an older college document (exempt dealers) — [User-A](https://user-a.co.il/en/legislation/website-accessibility-exemptions-israel-are-you-eligible); [SCE document](https://www.sce.ac.il/filestock/file/1553433118139-0.pdf)
- **₪1,000,000 partial exemption:** businesses with turnover of ₪1,000,000 or less are exempt from some obligations, reportedly the audio and video content requirements. That scope is unconfirmed. Businesses above the thresholds can apply for an "excessive burden" exemption, which needs 3 years of accountant-certified turnover, a repair quote, and the domain registration date — [gov.il exemption application](https://www.gov.il/he/service/application_for_exemption_internet_people_with_disabilities)
- **Class-action climate:** many class actions have been filed. Some ended in withdrawals with reduced fees, and a Tel Aviv District Court dismissed 6 claims totalling ₪33 million (date unclear) — [Maariv](https://www.maariv.co.il/news/law/article-1027996); [ICE](https://www.ice.co.il/law/news/article/997278)
- **What statements usually contain:** a claim of compliance with the 2013 regulations at level AA, a named accessibility coordinator with email and phone, a way to report problems, known limitations, and a last-updated date — [auto.co.il statement](https://www.auto.co.il/pages/accessibility/); [IDI statement](https://www.idi.org.il/about/acceciblity/); [Wix guide](https://support.wix.com/he/article/accessibility-adding-an-accessibility-statement-to-your-site)

### Inferences
- **For Hakira (low cost, high value):** before the first paying customer, make the marketing site, free-scan page, login, signup and checkout meet WCAG 2.0 AA, and preferably 2.1 AA, in both Hebrew (RTL) and English. Publish a הצהרת נגישות with a named contact. That reduces the cheapest class-action risk.
- **Do not rely on the exemption alone:** even while under ₪100,000 turnover, the exemption must be provable, and it ends as revenue grows. Building accessibly from the start is cheaper than retrofitting.
- **Overlay widgets (background knowledge):** accessibility "widgets" or overlays alone are widely considered not enough to meet the standard. Real fixes in code are needed: labels, contrast, keyboard navigation, focus, alt text, form errors.
- **Cost (rough estimate, not sourced):** a professional accessibility audit and statement for a small site typically runs a few thousand shekels. Get quotes.

### Gaps
- The exact required contents of the statement under regulation 35ה were not confirmed from the official text.
- Whether a login-only B2B SaaS dashboard (not open to the general public) is covered was not resolved. LAWYER.
- The exact scope of the ₪100,000 and ₪1M exemptions was not confirmed from the official text (secondary sources only). Whether a brand-new business can use the 3-year turnover average was also not confirmed.

## 5. Privacy: Amendment 13, holder (מחזיק) duties, DPA under regulation 15, ToS, data residency, GDPR

### Takeaway
Amendment 13 took effect on 14 August 2025. It greatly narrowed database registration (mainly public bodies and data brokers with 10,000+ people), added a DPO duty for specific categories, and gave the Privacy Protection Authority (PPA) real administrative fines. For Hakira, the practical must-haves are: a regulation-15-style data processing agreement (DPA) with each customer, a privacy policy, compliance with the 2017 Data Security Regulations as a "holder", and terms of service that cover scan authorisation and limit liability. A DPO is probably not required at launch, but a LAWYER must confirm.

### Cited Findings
- **Effective date:** Amendment 13 took effect on 14 August 2025 and aligns Israeli law more closely with EU standards — [Library of Congress, Nov 2025](https://www.loc.gov/item/global-legal-monitor/2025-11-17/israel-amendment-to-privacy-protection-law-goes-into-effect/)
- **Registration narrowed:** the duty to register databases has been "significantly narrowed" — [Herzog](https://herzoglaw.co.il/en/news-and-insights/israeli-employment-law-did-you-know-privacy-update/). It remains mainly for public bodies and direct-marketing or data-broker databases of more than 10,000 people — [Safetica guide](https://www.safetica.com/resources/guides/israel-s-amendment-13-what-the-new-data-protection-law-means-for-your-business)
- **Notification instead of registration:** a database that does not need registration but holds especially sensitive data on more than 100,000 people must be notified to the PPA. DLA Piper's page prints the figure as "100,0000", an apparent typo — [DLA Piper](https://www.dlapiperdataprotection.com/?c=IL)
- **DPO duty:** Amendment 13 requires a DPO for "various entities" — [Linklaters](https://www.linklaters.com/insights/data-protected/data-protected---israel). Baker McKenzie lists public bodies and a trigger for databases with personal data on more than 10,000 people, which applies to data brokers — [Baker McKenzie, DPOs and notification](https://resourcehub.bakermckenzie.com/en/resources/global-data-and-cyber-handbook/emea/israel/topics/dpos-and-notification-requirements). Enforcement of this obligation reportedly starts 31 Oct 2025, per a PPA announcement of 13 Aug 2025 (single secondary source) — [Vixio](https://www.vixio.com/insights/pc-regulatory-influencer-israel-modernises-privacy-law-comprehensive)
- **Fines before and after:** pre-amendment fines were ₪10,000 to ₪25,000 for corporations, and the amendment raised them significantly — [Baker McKenzie, penalties](https://resourcehub.bakermckenzie.com/en/resources/global-data-and-cyber-handbook/emea/israel/topics/regulators-enforcement-priorities-and-penalties). Secondary sources cite fines "up to ₪320,000 per violation" and, for large-scale or sensitive processing, "into the millions of shekels". These are estimates, not the statutory table, and the search summary did not tie each figure to a page — [Globes](https://en.globes.co.il/en/article-1001517426); [Global Law Experts 2026](https://globallawexperts.com/israels-privacy-reforms-bite-2026-expanded/); [BigID](https://bigid.com/blog/what-israel-amendment-13-means-for-businesses-in-2025/). The PPA can now impose financial sanctions for violating the data-security provisions — [DataGuidance](https://legacy.dataguidance.com/node/627842)
- **Data Security Regulations:** the Privacy Protection (Data Security) Regulations 5777-2017 remain in force — [official English text, gov.il](https://www.gov.il/BlobFolder/legalinfo/data_security_regulation/en/5777%E2%80%932017.pdf). They apply to any organisation established in Israel that controls or processes a database, regardless of where the data subjects are — [Hunton](https://www.hunton.com/privacy-and-cybersecurity-law-blog/israel-passes-comprehensive-data-security-breach-notification-regulations)
- **Regulation 15 (outsourcing):** it came into force in May 2018 and supplements the PPA's 2011 outsourcing guidelines, which remain valid. It requires a risk review before engaging, and regulating security and privacy by agreement with any third party that gets access to personal data — [IAPP tutorial](https://iapp.org/news/a/the-new-israeli-data-security-regulations-a-tutorial); [IAPP on 2011 guidelines](https://iapp.org/news/a/2011-01-01-israel-new-guidelines-for-outsourcing-the-processing-of-personal). The agreement must cover security-incident obligations, among other points — [Barnea practice guide](https://www.barlaw.co.il/wp-content/uploads/2020/02/011_ISRAEL-LP.pdf). The 2011 guidelines also suggest requiring an affidavit confirming deletion of all data at the end of the contract — [Mintz](https://www.mintz.com/insights-center/viewpoints/2826/2012-01-20-guest-commentary-israel-publishes-detailed-guidelines)
- **AWS Israel compliance page:** AWS publishes Israeli compliance material for financial services — [AWS](https://aws.amazon.com/financial-services/security-compliance/compliance-center/il)

### Inferences
- **Hakira's role:** for customer data (M365 user names, emails, MFA status, plus DNS, email and website data), the customer is the controller (בעל מאגר / controller) and Hakira is the holder or processor (מחזיק). For its own account and marketing data (customer contacts, users, billing), Hakira is the controller. Both roles carry duties.
- **What a regulation-15 DPA must contain (background knowledge of the regulation text; verify against the [official text](https://www.gov.il/BlobFolder/legalinfo/data_security_regulation/en/5777%E2%80%932017.pdf) and have a LAWYER draft it):**
  1. Which data Hakira may process and for what purposes.
  2. Which systems it may access.
  3. The type of processing.
  4. The term, plus how data is returned and deleted at the end, with a report or confirmation of deletion.
  5. How Hakira meets the security obligations, plus any extra measures the customer requires.
  6. A confidentiality undertaking from Hakira's authorised staff.
  7. A sub-processor rule: if allowed, the same terms flow down. List the sub-processors, for example the cloud host, email provider and payment provider.
  8. Notice of security incidents to the customer, and at least an annual report to the customer on compliance.
  Adding GDPR Article 28 terms in the same DPA makes it usable for EU customers too.
- **Security levels (background knowledge):** the 2017 regulations have security levels (basic, medium, high) based on data sensitivity, number of people and number of authorised users. Hakira's own databases are likely "basic" or "medium" at launch. At a minimum, a database definition document, security procedure, access control, logging, and incident handling are expected. A LAWYER or privacy consultant should classify this.
- **DPO (LAWYER to confirm):** Hakira is probably not a data broker or public body. Whether "monitoring" customers' M365 MFA status counts as "systematic large-scale monitoring" or processing "especially sensitive" data is the key question. At launch scale a DPO is likely not mandatory, but appointing an external privacy advisor is good practice and sells well to cyber-aware customers.
- **Privacy policy should cover (background knowledge):** who Hakira is; what data it collects (account, billing, scan targets, M365 data); purposes; legal basis or consent; whether giving data is required by law or voluntary (the Israeli section 11 notice); recipients and sub-processors; transfers abroad; retention; security; data-subject rights (access and correction); contact details; and updates.
- **Terms of service for a security scanning service (background knowledge; LAWYER):**
  - The customer warrants it owns or is authorised to scan every domain and tenant it adds. Technically, verify domain ownership (DNS TXT) before any active scanning. Unauthorised active probing could raise issues under Israel's Computers Law 1995.
  - Results are informational, with no guarantee that the customer is secure and no warranty that every issue is found.
  - A liability cap, for example fees paid in the last 12 months, and an exclusion of indirect damages.
  - Acceptable use, suspension and termination.
  - Subscription terms: auto-renewal, plan terms (monthly, annual, 2-year), cancellation and refunds, price changes.
  - Governing law (Israel) and venue.
  - The DPA incorporated by reference.
  - Read-only M365 consent scope, and how to revoke it.
- **Data residency (background knowledge):** Israeli law has no general requirement that private-sector data be hosted in Israel. Transfers abroad are governed by the 2001 transfer regulations, which permit transfers to EU/EEA countries, among others. The EU Commission's January 2024 review kept Israel's adequacy status. Hosting in AWS il-central-1 (Tel Aviv) or Google Cloud me-west1 (Tel Aviv), or in an EU region, all work legally. Israeli SMB and public-sector buyers often prefer in-Israel hosting, so it is a selling point rather than a legal must.
- **GDPR when selling abroad:** if Hakira sells to EU customers, it will be a GDPR processor for them. It then needs an Article 28 DPA, a records of processing activities (RoPA) entry, and possibly an EU representative (Article 27) if it offers services into the EU without an EU establishment. LAWYER.

### Gaps
- The full statutory fine table under Amendment 13 and the exact DPO categories were not confirmed from the law text. The Pearl Cohen client update could not be fetched.
- No PPA guidance specific to SaaS processors was found in this session.
- The holder's own direct liability after Amendment 13 was not detailed from a primary source.
- The EU adequacy status and its 2024 review were not verified in this session (background knowledge only).
- Cyber or professional liability (E&O) insurance for Hakira was not researched. It is strongly recommended to price it.

## 6. Anti-spam law (Communications Law section 30A / חוק הספאם) for B2B marketing

### Takeaway
The law applies to marketing sent to businesses too. Ads by email, SMS, automatic dialling or fax (and, per commentators, WhatsApp bots) need prior express written consent. The main B2B carve-out is one single message to a business asking for consent to receive ads, and that message must not itself be an ad. Statutory damages are up to ₪1,000 per message without proof of harm.

### Cited Findings
- **Basic rule:** sending an advertisement by certain communication means without the recipient's prior consent is prohibited. A recipient can sue for up to ₪1,000 without proof of damage, and the amount accumulates per message — [Kol Zchut](https://www.kolzchut.org.il/he/פיצוי_בגין_משלוח_דברי_פרסומת_ללא_הסכמה_של_הנמען_%28חוק_הספאם%29)
- **Real awards:** courts often award a few hundred shekels per message. One ruling gave ₪500 per ad where only distress was shown. HOT paid ₪9,400 to one plaintiff — [Bizportal spam calculator 2026](https://www.bizportal.co.il/additives/429/spam-claim.html); [Ynet](https://www.ynet.co.il/economy/article/4915701)
- **One-time offer to a business:** the law allows a single unsolicited message to a business asking it to consent to future ads. Case law holds the request must not itself be an advertisement. A 2016 amendment (section 30A(b1)) extended similar one-time requests to donations and non-commercial messages, by email only — [law.co.il, 2016](https://www.law.co.il/en/news/2016/08/19/israeli-anti-spam-law-amended-for-first-time/)
- **Two exceptions to express consent:** the one-time business message, and a prior business relationship where the recipient gave contact details while buying or negotiating, subject to further conditions — [Meitar memo](https://meitar.com/wp-content/uploads/2021/08/83-israeli_anti-spam_law.pdf); [Globes, 2008](https://en.globes.co.il/en/article-1000401125)
- **WhatsApp:** commentary says WhatsApp marketing bots often break the law — [Times of Israel blog](https://blogs.timesofisrael.com/the-law-your-whatsapp-bot-keeps-breaking/)

### Inferences
- **What Hakira should do (background knowledge of standard practice; LAWYER for edge cases):**
  - Add an unticked consent checkbox for marketing at signup and on the free scan, and keep a record of the consent (date, IP, text shown).
  - Include a working unsubscribe link in every marketing email.
  - Mark ads as "פרסומת" in the subject line, as the law requires.
  - Keep service emails (scan alerts, monitoring changes, invoices) free of promotional content, so they stay non-advertising.
  - Cold outreach to SMBs: only a single "may we send you offers?" message per business. No sales pitch in it.
- **Existing-customer exception (background knowledge):** for existing customers, you may market similar products if you told them at purchase that their details would be used for ads and gave them a chance to refuse.

### Gaps
- The exact current text of section 30A(c) and (d) (the business offer and existing-customer conditions) was not fetched.
- No recent guidance specific to WhatsApp Business messaging was found.

## 7. Legal costs and templates

### Takeaway
No reliable published ₪ price for an Israeli lawyer to draft ToS, a privacy policy and a DPA for a SaaS was found. Free generators exist, but they are generic and do not cover the security-scanning and processor issues Hakira has.

### Cited Findings
- **Free generators:** free privacy-policy and terms generators exist (Shopify, Wix, Website Planet). They are aimed at general websites. Wix itself recommends legal advice — [Shopify policy generator](https://www.shopify.com/il-he/tools/policy-generator); [Wix guide](https://support.wix.com/he/article/איך-יוצרים-תנאי-שימוש); [Website Planet GDPR template](https://www.websiteplanet.com/he/blog/התאימו-את-מדיניות-הפרטיות-שלכם-ל-gdpr/)

### Inferences
- **Lawyer cost (rough unsourced estimate; get 2 to 3 fixed-fee quotes):** an Israeli tech or privacy lawyer typically charges in the low-to-mid thousands of shekels per document, or about ₪8,000 to ₪25,000+ for a SaaS package (ToS, privacy policy, DPA). Hourly rates are commonly about ₪800 to ₪2,000+. Boutique firms and startup packages are cheaper than large firms (Meitar, Herzog, Gornitzky, Pearl Cohen, Barnea). None of these numbers come from this session's sources.
- **Cheaper path:** draft from a reputable SaaS template (for example, open-source SaaS ToS and DPA templates written to GDPR Article 28). Then pay an Israeli lawyer to adapt and review it for Israeli law, regulation 15 and scanning authorisation. This is usually cheaper than drafting from scratch.

### Gaps
- No sourced 2025 to 2026 Israeli legal-fee survey for SaaS documents was found.

## 8. Grants and support for early-stage Israeli cyber startups

### Takeaway
The Israel Innovation Authority's Tnufa (Ideation) program gives early-stage grants of roughly ₪200,000 to ₪250,000 at about 80% of the approved budget. No cyber-specific 2026 track was found.

### Cited Findings
- **Tnufa amounts:** the Authority's 2025 incubator call lists Tnufa ("Ideation") with a budget of ₪250,000 at an 80% grant rate — [IIA venture incubators call 2025](https://innovationisrael.org.il/en/calls_for_proposal/venture-incubators-2025/); program page: [IIA Ideation (Tnufa)](https://innovationisrael.org.il/en/program/ideation-tnufa-incentive-program). A third-party 2026 guide says "up to ₪200K (80% grant rate)" — [Pertama Partners 2026 guide](https://www.pertamapartners.com/funding/israel-startup-funding-guide-2026)
- **Themed Tnufa challenges:** these exist, for example Critical Minerals in 2026: ₪1,000,000 first place and ₪250,000 for places 2 to 5, with a deadline of 25 Jun 2026, now closed. It is not cyber — [IIA](https://innovationisrael.org.il/en/?p=21675)
- **Cyber's share of IIA funding:** the Authority notes cyber is about 28% of early-stage private capital but under 1% of Authority investments. The exact page could not be fetched; it appeared in the search for IIA pages — [IIA activity 2025 appendix](https://innovationisrael.org.il/en/?p=21941)
- **Other IIA programs:** Fast Track and the Startup Fund also exist — [IIA Fast Track](https://innovationisrael.org.il/en/press_release/fast-track/); [IIA Startup Fund](https://innovationisrael.org.il/en/programs/startup-fun)

### Inferences
- **Fit for Hakira:** Tnufa fits a solo founder at prototype or early-traction stage. Grants are usually repaid as royalties only if revenue is earned (background knowledge). Check whether Hakira, already selling, still qualifies as "ideation" stage.

### Gaps
- No INCD (Israel National Cyber Directorate) accelerator or support program for 2026 was confirmed. Examples such as CyberSpark (Be'er Sheva) or INCD and IIA joint calls were not verified in this session.
- Tnufa eligibility rules for 2026 (individual vs company, revenue limits) were not confirmed.

## 9. Synthesis: ranked checklist for Hakira

### Takeaway
Before the first paying customer, Hakira needs:
1. A VAT and income-tax registration (עוסק מורשה recommended).
2. Invoicing software that issues Hebrew invoices with allocation numbers.
3. A way to collect money: bank transfer first, then a local recurring-billing provider.
4. Terms of service, a privacy policy and a DPA.
5. Basic data-security documentation.
6. Accessible public pages with an accessibility statement.
7. Anti-spam-compliant marketing.

Incorporation, insurance, GDPR and grants come next.

### Cited Findings
- **VAT:** 18% since Jan 2025 — [Herzog](https://herzoglaw.co.il/en/news-and-insights/vat-updates-for-2025-vat-rate-increase-israel-invoices-reform-and-the-economic-plan-bill/)
- **Allocation number:** required above ₪5,000 before VAT since 1 Jun 2026 — [gov.il](https://www.gov.il/he/service/request-assignment-number-for-tax-invoice)
- **Exempt-dealer ceiling:** ₪122,833 in 2026 — [Kol Zchut](https://www.kolzchut.org.il/he/עוסק_פטור)
- **Accessibility damages:** up to ₪50,000 without proof of damage — [Kol Zchut](https://www.kolzchut.org.il/he/הנגשת_אתרי_אינטרנט_ואפליקציות_לאנשים_עם_מוגבלות)
- **Spam damages:** up to ₪1,000 per message — [Kol Zchut](https://www.kolzchut.org.il/he/פיצוי_בגין_משלוח_דברי_פרסומת_ללא_הסכמה_של_הנמען_%28חוק_הספאם%29)
- **Amendment 13:** in force since 14 Aug 2025 — [LoC](https://www.loc.gov/item/global-legal-monitor/2025-11-17/israel-amendment-to-privacy-protection-law-goes-into-effect/)
- **Local payments:** Grow from ₪29 to ₪69/month plus 0.75% to 1%. Cardcom about 1.2% to 1.8% plus ₪49 to ₪59/month. PayPlus 0.9% to 1.3% plus ₪0 to ₪150/month (third-party 2026 figures) — [arbiter.co.il](https://arbiter.co.il/credit-card-clearing-comparison)
- **Company:** registration about ₪2,559 online (2025 table), annual fee ₪1,777 (2026) — [Registrar fees](https://www.gov.il/BlobFolder/reports/companies-fee-rates-2020/he/companies-fee-rates-2025.pdf); [gov.il annual fee](https://www.gov.il/he/service/company_partnership_annual_payment)

### Inferences
Draft ranked checklist. Costs are estimates unless cited above.

**A. Must have before the first paying customer**

1. **Open a tax file as an עוסק מורשה** with VAT, income tax and Bituach Leumi. Registration itself is free. ACCOUNTANT.
2. **Invoicing software** that can issue a חשבונית מס/קבלה in Hebrew (and English), with an API and automatic allocation numbers. Options: Morning (API from the "Best" plan), iCount, Rivhit, EZcount, Invoice4U. Roughly tens to low hundreds of ₪/month. Prices not verified.
3. **Payment collection**, in two steps:
   - (a) For customers 1 to 5: a bank transfer plus a manual invoice and a manual licence code. Cost about ₪0.
   - (b) Next: a local provider with a hosted payment page, card tokens for recurring charges, webhooks, and automatic invoice integration. Shortlist: Grow, Cardcom, PayPlus (Tranzila is also an option). Ask for quotes on the per-transaction %, monthly fee, setup fee, USD support, and whether the acquirer commission is included.
   - Stripe is not an option for an Israeli entity, per the latest available reporting.
4. **Terms of service** covering: scan authorisation, domain verification, no guarantee, liability cap, subscription, renewal and cancellation terms, and the M365 consent scope. LAWYER.
5. **Privacy policy** in Hebrew and English. LAWYER or template plus review.
6. **DPA** under regulation 15, with GDPR Article 28 terms added, and a sub-processor list. LAWYER. The lawyer package (items 4 to 6) is estimated at about ₪8,000 to ₪25,000. This is unsourced; get quotes.
7. **Minimum security documentation** under the 2017 Data Security Regulations: database definition, security procedure, access control, logging, an incident process, and an annual review. A privacy consultant could help.
8. **Accessibility:** public pages and the signup flow at WCAG 2.0 AA (aim for 2.1 AA) in RTL and LTR, plus a הצהרת נגישות with a contact person.
9. **Marketing consent:** checkbox, unsubscribe link, "פרסומת" label, and no cold pitches beyond the single one-time consent request to a business.

**B. Soon (first months, or once revenue or deal size grows)**

10. **Incorporate a חברה בע"מ** for limited liability, partner deals, grants and investors. About ₪3,000 to ₪6,000 setup, ₪1,777 a year in fees, plus a higher accountant fee.
11. **Professional or cyber liability (E&O) insurance** for a security product. Not researched; get quotes.
12. **Hosting decision:** in-Israel (AWS il-central-1 or GCP me-west1) as a sales advantage, or an EU region.
13. **Self-serve billing:** automate plan upgrades and downgrades, prorations, failed-payment retries (dunning), and invoice emails through the provider's webhooks.
14. **Accessibility audit** of the logged-in app.

**C. Later**

15. **GDPR / EU representative** when selling to the EU.
16. **Merchant of record** (Paddle) for international self-serve sales, if a good fit.
17. **Re-check Stripe** availability.
18. **DPO** if Hakira crosses the thresholds (LAWYER review yearly).
19. **Grants:** Tnufa application (about ₪200,000 to ₪250,000 at 80%) and cyber accelerator programs.
20. **Certifications:** ISO 27001 or SOC 2 when larger customers ask.

### Gaps
- Most provider prices are third-party 2026 estimates. Written quotes are needed.
- Which accessibility, DPO and consumer-protection rules apply to a login-only B2B app needs LAWYER confirmation. Consumer Protection Law rules on cancelling ongoing transactions mostly target consumers, and whether any apply to very small business customers was not researched.
- Insurance, bank-account opening and INCD programs were not researched in this session.
