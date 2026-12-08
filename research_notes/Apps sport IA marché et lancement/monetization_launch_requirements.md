# Business model, monetization benchmarks and launch requirements for a solo, non-developer founder in France shipping an AI fitness / self-improvement subscription app on iOS (as of December 2026)

Reading notes: all amounts carry their currency (USD or EUR). "H&F" = Health & Fitness category. "Not found" means no reliable source was found during this research, not that the figure does not exist. This is general information, not legal or tax advice; points that an accountant (expert-comptable) or a lawyer/DPO must confirm are flagged "[PRO TO CONFIRM]". Items that could not be confirmed on an official page are flagged "[NOT OFFICIAL]".

## 1. Subscription benchmarks for Health & Fitness apps (RevenueCat, Adapty, Superwall)

### Takeaway
A median H&F subscription app converts about 2.9% of downloads to paid within 35 days and earns roughly USD 0.5-0.8 per install in the first months to a year; hard paywalls convert about 5x better than freemium with similar one-year retention. Revenue is extremely concentrated: across all categories the median app makes about USD 72/month one year after launch and only about 17% of new apps reach USD 1,000/month within two years.

### Cited Findings

RevenueCat, State of Subscription Apps 2026 (115,000+ apps, USD 16B revenue tracked):
- H&F download-to-trial (day 30): median 6.9%, top performers above 23% — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- H&F trial-to-paid: median 37.7%, top quartile above 51.4% — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/); the 2025 edition gave a 39.9% median and 68.3% for the top 10% — [RevenueCat 2025](https://www.revenuecat.com/state-of-subscription-apps-2025)
- H&F download-to-paid (day 35): median 2.9%, top quartile above 6.2%; iOS-only H&F median 3.5% — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Hard paywall vs freemium, all categories, download-to-paid day 35: 10.7% (top quartile above 20.0%, top 10% 38.7%) vs 2.1% (top quartile above 4.5%) — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/); the 2025 edition reported 12.11% vs 2.18% — [RocketShip HQ summary of RevenueCat 2025, secondary](https://www.rocketshiphq.com/revenuecat-state-of-subscription-apps-2025-summary)
- One-year retention is about the same for both models: freemium 28%, hard paywall 27% — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Revenue per install (RPI), H&F: USD 0.48 at day 14 and USD 0.66 at day 60 (all categories: USD 0.23 / USD 0.34). Hard paywall apps: USD 2.32 at day 14 (top quartile above USD 4.50) and USD 3.09 at day 60, vs USD 0.38 at day 60 for freemium — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Realized LTV per payer, H&F: USD 24.23 after 1 month (top quartile above USD 39), USD 35.64 after 1 year. Western Europe one-year realized LTV: USD 26.64 — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Developers headquartered in Western Europe: 2.0% day-35 conversion vs 2.6% for North America — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- H&F plan mix: 68% of subscriptions sold are annual; 59% of H&F revenue comes from annual plans — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- H&F median prices: USD 4.99 weekly, USD 9.99 monthly, USD 39.94 yearly. All-category yearly median USD 34.80 (up from USD 31.60) — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Trials in H&F: 59% of apps use a mixed strategy, only 18.3% offer no trial (lowest of all categories), 54.0% of H&F trials last 5-9 days; 82.1% of H&F trials start on day 0 — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Trial length vs conversion (all categories): trials of 4 days or less convert 25.5%, 5-9 days 37.4%, 17-32 days 42.5%; 55% of 3-day-trial cancellations happen on day 0 — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- 12-month retention (all categories): annual plans median 28% (down from 31%), monthly 8% (down from 10%), weekly about 1%; annual retention ranges 20-40% by category; by price tier 36% (low) / 26% (mid) / 23% (high); 35% of annual cancellations occur in month 1 — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Refund rates: most categories 3-4% (Productivity 4.7%, Travel 2.5%); North America 3.4%; hard paywall 2.5% vs freemium 2.9%; AI apps 4.2% vs non-AI 3.5%; outliers 9-18% — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Monthly revenue one year after launch (all categories): median about USD 72, top quartile above USD 429, top 10% above USD 2,574 (Photo & Video USD 124, Travel USD 35) — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Share of newly launched apps reaching USD 1,000 monthly revenue within two years: 17.3%; USD 10,000: 4.6%. Median time to USD 1,000 for those that get there: 58 days — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/). The 2025 edition said "nearly 20 percent" and "5 percent" — [Ars Technica on RevenueCat 2025](https://arstechnica.com/gadgets/2025/03/sobering-revenue-stats-of-70k-mobile-apps-show-why-devs-beg-for-subscriptions)
- Concentration: apps launched before 2020 hold 69% of revenue, apps launched in 2025 or later 3%; new subscription-app launches went from about 2,000/month (January 2022) to 14,700+ (January 2026); top 25% of apps grew 80% year on year while the bottom 25% shrank 33% — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- AI apps vs non-AI apps: trial start 8.5% vs 5.6%; download-to-paid 2.4% vs 2.0%; one-year realized LTV USD 30.16 vs USD 21.37; but annual one-year retention 21.1% vs 30.7% and monthly 6.1% vs 9.5% — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- Framework choice (native, React Native, Flutter) shows no material retention difference (27-30.6%) — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)

Adapty (State of In-App Subscriptions 2026, and State of Health & Fitness Apps 2026: App Store only, 7 tier-1 markets including France, September 2025-August 2026, revenue = proceeds after store fee):
- H&F has the highest median one-year install LTV of all categories: USD 1.21; H&F annual plans = 60.6% of H&F revenue in 2025 (51% in 2023), while weekly plans = 55.5% of revenue across all apps — [Adapty SOIS 2026](https://adapty.io/state-of-in-app-subscriptions-report/)
- Global install-to-trial 10.9%, trial-to-paid 25.6%; H&F trial-to-paid 35.0% — [Adapty blog](https://adapty.io/blog/mobile-app-monetization-2026)
- H&F funnel percentiles (P25 / median / P75 / P90): paywall view to paid for no-trial apps 4.43% / 7.98% / 11.33% / 15.47%; for trial apps 3.40% / 6.10% / 10.31% / 18.07%; paywall view to trial start 4.11% / 9.76% / 17.39% / 27.40%; trial to paid 27.62% / 35.26% / 45.27% / 59.03% — [Adapty H&F report PDF](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)
- H&F first-renewal rates (P25 / median / P75 / P90): weekly 43.2% / 55.6% / 65.6% / 73.2%; monthly 34.1% / 45.2% / 58.5% / 70.4%; annual 7.9% / 15.9% / 23.8% / 33.8%; "Fewer than 1 in 5 annual subscribers renew for year two" — [Adapty H&F report PDF](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)
- H&F proceeds per new install after 365 days: USD 0.37 (P25) / USD 0.81 (median) / USD 1.87 (P75) / USD 4.40 (P90); the top 10% earn more than 5.4x the median per install — [Adapty H&F report PDF](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)
- H&F plan availability: 91.0% of apps offer annual, 83.5% monthly, 52.1% weekly, 22.5% lifetime. New-subscription mix: annual 48.4%, weekly 25.4%, monthly 14.5%, other 8.0%, lifetime 3.7% — [Adapty H&F report PDF](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)
- Trial vs no trial in H&F: trial apps get 6.1 payers per 100 paywall views vs 8.0 for no-trial apps; revenue per payer at day 365 is USD 35.02 (trial apps) vs USD 42.02 (no-trial apps) — [Adapty H&F report PDF](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)
- France index vs the 7-market average: conversion 0.73x (lowest of the 7), first renewal 0.89x, day-365 LTV 1.10x — [Adapty H&F report PDF](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)
- The median European app converts 1.38% of paywall viewers vs 2.75% in the US — [Adapty blog](https://adapty.io/blog/paywall-optimization-tests)

Superwall, State of App Monetization 2026 (published 16 November 2026; 9,770 revenue-earning apps):
- 66% of revenue-earning apps make less than USD 500/month; about 1 in 4 climbed a revenue tier in 12 months; below USD 500/month, median proceeds fell 40% — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)
- iOS earns USD 1.46 net proceeds per install vs USD 0.52 on Android — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)

### Inferences
- The three providers broadly agree on H&F trial-to-paid (35-40% median) even though their samples differ; conflicts are small: RevenueCat 37.7% (2026) vs 39.9% (2025) vs Adapty 35.0-35.26%.
- Sources disagree on whether a trial helps: RevenueCat shows almost all H&F apps use trials, Adapty shows no-trial H&F apps get more payers per paywall view (8.0 vs 6.1 per 100) and more revenue per payer. These measure different things (category habit vs per-view efficiency), so "trial or no trial" is a test to run, not a settled rule.
- Annual plans dominate H&F revenue but renew poorly (median first annual renewal 15.9% at Adapty; RevenueCat all-category annual one-year retention 28%). A first-year business case should therefore count mostly on new subscribers, not on renewals.
- France converts below the tier-1 average (0.73x) but day-365 LTV is slightly above (1.10x): a French-only launch should expect lower paywall conversion than US benchmarks.
- AI positioning raises trial starts and early LTV but lowers retention (annual 21.1% vs 30.7%): AI features attract, habit features retain.

### Gaps
- H&F-specific refund rate: not found (only "most categories 3-4%").
- H&F-specific 12-month retention percentage on annual plans: not found in RevenueCat's page text (only the all-category 28% median and a 20-40% category range).
- H&F-specific median and top-quartile monthly revenue one year after launch: not found (only all-category USD 72 / USD 429 / USD 2,574).
- H&F-specific share of apps never reaching USD 1,000 MRR: not found (only all-category 17.3% reaching it within two years, i.e. about 83% not reaching it).
- RevenueCat's H&F bucket reportedly includes Medical apps (secondary source), so H&F medians are not pure fitness figures.
- All figures are in USD and US-weighted; no France-only or EUR benchmark set was found beyond Adapty's France index.

## 2. Pricing and paywall practices (price points, trials, onboarding quizzes, discounts)

### Takeaway
The H&F norm in 2026 is an annual plan around USD 40 as the anchor (median USD 39.94-39.99), a monthly plan around USD 9.99, and often a weekly plan around USD 5-7, presented after a long onboarding quiz with a paywall shown on day 0. Discounts on checkout abandonment work and are tolerated by Apple once; misleading trial toggles, oversized "per week" prices and fake urgency are the main rejection and legal risks.

### Cited Findings

Price points:
- H&F price percentiles (P25 / median / P75 / P90): weekly USD 5.99 / 6.99 / 7.99 / 9.99; monthly USD 6.86 / 9.99 / 14.99 / 19.99; annual USD 29.99 / 39.99 / 56.99 / 79.99; lifetime USD 28.59 (P25), USD 59.99 (median), USD 79.99 (P75-P90) — [Adapty H&F report PDF](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)
- RevenueCat H&F medians: USD 4.99 weekly, USD 9.99 monthly, USD 39.94 yearly — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- US competitor prices: MyFitnessPal USD 19.99/month and USD 79.99/year; Ladder USD 29.99/month and USD 179.99/year; MacroFactor USD 11.99/month and USD 71.99/year; Strong USD 4.99/month and USD 29.99/year; Apple Fitness+ USD 9.99/month and USD 79.99/year; Runna USD 19.99/month — [Trainera 2026 price survey, secondary](https://trainera.fit/blogs/ai-fitness-app-prices-2026) and [NutriScan price survey, secondary](https://nutriscan.app/research/calorie-app-prices)
- Fitbod USD 15.99/month, USD 95.99/year; Hevy Pro USD 2.99/month, USD 23.99/year, USD 74.99 lifetime — [Hevy pricing comparison](https://www.hevyapp.com/hevy-pricing-comparison/)
- France: MyFitnessPal Premium is 49,99 EUR/year or 9,99 EUR/month on its French web page — [MyFitnessPal France](https://www.myfitnesspal.com/fr/premium)
- Apps that climbed revenue tiers raised their median US annual price from USD 34.99 to USD 59.99 — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)

Trials:
- 63% of apps under USD 500/month run 3-day trials; 7-day is the norm from USD 100K/month; at USD 100K-500K/month a 7-day trial converts 35% trial-to-paid vs 29% for 3-day — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)
- Free-trial adoption rises from 58% to 77% of apps as they cross USD 10K/month; a trial reminder adds about 4% trial starts — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)
- About two thirds of apps under USD 100K/month are "pay-to-play" (hard paywall), with similar proceeds per install to freemium (USD 1.34 vs USD 1.30) — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)

Onboarding and paywall placement:
- Median onboarding length is 5 screens across apps but 12 in H&F; median completion 79.4% overall, 65.1% in H&F; onboardings of 21+ screens complete at 62.8% yet earn USD 1.39 per app open vs USD 0.36 for short ones — [Adapty State of Onboarding 2026](https://adapty.io/state-of-onboarding)
- A sample of 26 H&F apps had a median onboarding of 20.5 screens — [Lazyweb](https://design.lazyweb.com/blog/health-fitness-onboarding-length); Cal AI uses 29 screens before the paywall — [ASOitis](https://asoitis.com/blog/app-onboarding); Noom up to 113 screens — [RevenueCat blog](https://www.revenuecat.com/blog/growth/web-to-app-onboarding-funnel)
- Paywalls shown during onboarding convert 0.85% of views vs 0.23% for later paywalls; 93% of first purchases happen on install day; later paywalls still bring 38% of revenue — [Adapty State of Paywalls 2026](https://adapty.io/state-of-paywalls)
- Multi-page paywalls win 52% of tests; only 40% of test variants beat the control; apps under USD 500/month run 1.4 tests a year vs 72 at USD 500K/month — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)
- Apps that climbed tiers moved paywall-view-to-purchase from 2.9% to 6.4%, checkout abandonment from 73% to 57% and trial-to-paid from 20% to 31% — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)

Discounts and offers:
- Abandon (exit) offers bring about 11% of attributed proceeds; "Apple allows a tasteful one-time offer when someone abandons checkout; what it doesn't allow is nagging"; a deep discount beats an extended trial by 19% — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)
- A 2024 case study attributed 17% of revenue to a transaction-abandon paywall, with a 3.3% refund rate vs 6.8% for control — [Superwall case study](https://superwall.com/blog/17-revenue-boost-with-transaction-abandon-paywalls-a-case-study)
- Paid introductory offers add 45% to 12-month earnings at USD 500-10K/month, yet 66% of tests removing the paid intro offer from the main paywall won — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)
- Promotional offers are used by 9.3% of apps (14% in H&F); median intro discount is -50.1% (H&F -47%); "hobby-tier" apps get 65-99% of payers through intro offers vs 0-10% for top performers — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)

Risks:
- Apple has been rejecting "free trial toggle" paywalls under guideline 3.1.2 as confusing and misleading (reported 9 February 2026) — [RevenueCat blog](https://www.revenuecat.com/blog/growth/rip-toggle-paywall) [NOT OFFICIAL]
- Rejections under 3.1.2(c) occur when a per-week equivalent price is displayed more prominently than the amount actually billed (reported October 2026) — [Devoria](https://devoria.fr/en/blog/guideline-3-1-2-app-rejected-subscription) [NOT OFFICIAL]
- Guideline 3.1.2(c) requires clearly describing what the user gets for the price; 3.1.2(a) requires ongoing value and a minimum 7-day period; apps that trick users into subscriptions are removed (guidelines last updated 16 October 2026) — [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- The US FTC's 2022 dark-patterns report names baseless countdown timers as a deceptive practice — [FTC](https://www.ftc.gov/news-events/news/press-releases/2022/09/ftc-report-shows-rise-sophisticated-dark-patterns-designed-trick-trap-consumers)

### Inferences
- A defensible starting grid for a French launch is annual around 39.99-49.99 EUR, monthly around 9.99 EUR, optional weekly around 5.99-6.99 EUR, which matches both the H&F medians and the one French price found (MyFitnessPal 49,99 EUR/year). This is an inference from USD medians, not a tested French price.
- Weekly plans raise early cash per install but carry higher churn and more refund/complaint exposure; annual plans give cash up front but under 1 in 5 renew. A beginner who cannot run many tests is safer with annual + monthly and a single clean paywall.
- "Spin the wheel" and countdown discounts are variants of the abandon offer: the data supports one honest one-time discount; anything that repeats, fakes scarcity or hides the billed amount adds App Review (3.1.2) and consumer-law risk.
- Long quiz onboardings work because they personalise and build commitment before the paywall, but H&F completion is already the lowest (65.1%): each added screen must earn its place.

### Gaps
- French App Store EUR price points for AI fitness competitors (Cal AI, Fitbod, Ladder, Runna, etc.): not found; only MyFitnessPal's French web price was found. Checking the French App Store listings manually is needed.
- Cal AI's current price: not found on an official page.
- Evidence of App Review rejections specifically for "spin the wheel" paywalls: not found.
- French consumer-law treatment (DGCCRF) of fake countdowns and pre-ticked trial toggles was not researched on official pages [PRO TO CONFIRM].
- Measured weekly-plan refund rates for H&F: not found.

## 3. Apple rules and fees to publish and get paid from France as a company

### Takeaway
A French company enrols as an organisation (USD 99/year, D-U-N-S number required, free), should enrol in the Small Business Program to pay 15% commission instead of the standard rate, and must declare DSA trader status, which publishes its address, phone and email on EU product pages. For a beginner selling through Apple In-App Purchase, the EU's October 2026 terms change little; the review rules that matter most for an AI fitness app are 3.1.2 (subscriptions), 1.4.1 (health claims), 5.1.1/5.1.2/5.1.3 (privacy, third-party AI consent, health data) and 4.2 (minimum functionality).

### Cited Findings

Enrolment:
- The Apple Developer Program costs 99 USD per membership year. Individuals/sole proprietors are listed under their personal legal name; organisations must be a legal entity and provide a D-U-N-S number, a person with legal binding authority, a public website and a work email on the organisation's domain; organisations can pay only after Apple verifies them — [Apple, program enrolment](https://developer.apple.com/help/account/membership/program-enrollment)
- The D-U-N-S number is free; allow up to 5 business days to receive it from Dun & Bradstreet and up to 2 more business days before Apple can use it — [Apple, D-U-N-S](https://developer.apple.com/support/D-U-N-S/)
- In France a D-U-N-S number is created automatically for an organisation once it has a SIREN/SIRET, with a delay — [Altares (D&B partner in France)](https://www.altares.com/fr/notre-expertise/duns-number) [NOT OFFICIAL Apple page]

Commission:
- Standard subscription terms: the developer receives 70% in a subscriber's first year and 85% after one year of paid service — [Apple, subscriptions](https://developer.apple.com/app-store/subscriptions/)
- App Store Small Business Program: 15% commission for developers with up to 1 million USD in proceeds in the prior calendar year; new developers qualify; enrolment is required and not automatic — [Apple, Small Business Program](https://developer.apple.com/app-store/small-business-program/)
- The same Apple page states that program members with fewer than 2 million first-time downloads can use Apple Foundation Models on Private Cloud Compute "with no cloud API cost" — [Apple, Small Business Program](https://developer.apple.com/app-store/small-business-program/)

EU (Digital Markets Act) terms as of December 2026:
- Apple announced on 18 August 2026 unified business terms for EU apps effective 1 October 2026 — [Apple Newsroom](https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/)
- EU App Store commission table: 26% on sales processed by Apple In-App Purchase; 15% for Small Business Program participants and for auto-renewable subscriptions after their first year — [Apple, apps in the EU](https://developer.apple.com/support/apps-in-the-eu/)
- With alternative in-app payment processing: 20% (10% reduced rate); with link-out offers: 15% (10% reduced), on sales made within 7 days of the link tap — [Apple, payment options in the EU](https://developer.apple.com/support/payment-options-on-the-app-store-in-the-eu/)
- The Core Technology Fee was replaced by a 5% Core Technology Commission on digital transactions in apps distributed outside the App Store; the Initial Acquisition Fee and Store Services Fee were eliminated; the chosen payment option must be kept for 12 months — [Apple, apps in the EU](https://developer.apple.com/support/apps-in-the-eu/)
- With alternative payments the developer handles taxes itself and reports transactions monthly within 15 days — [Apple, payment options in the EU](https://developer.apple.com/support/payment-options-on-the-app-store-in-the-eu/)
- Lawyers note that whether these terms satisfy the DMA remains uncertain — [Ashurst / Perkins Coie](https://www.ashurstperkinscoie.com/en/insights/apple-updates-app-store-developer-terms-in-the-eu)

DSA trader status:
- Developers distributing in the EU must declare whether they are a trader; traders must provide an address or P.O. box, phone number and email, displayed on the product page in the 27 EU countries; factors include revenue, commercial practices, VAT registration and acting in a business capacity — [Apple, DSA trader requirements](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements)
- Apps without trader status have been removed from the EU App Store since 17 February 2025 — [Apple news](https://developer.apple.com/news/?id=einwn76m)

Payouts and VAT:
- Apple pays within 45 days of the last day of the fiscal month in which the sale occurred — [Apple, receiving payments](https://developer.apple.com/help/app-store-connect/getting-paid/overview-of-receiving-payments)
- Minimum payment threshold for EUR bank accounts in France: 0.02 USD — [Apple, minimum payment threshold](https://developer.apple.com/help/app-store-connect/reference/reporting/minimum-payment-threshold)
- Under the Paid Apps agreement schedules, Apple Distribution International Ltd. acts as commissionnaire for sales to EU customers — [Apple, Exhibits to Schedules 2 and 3 (French)](http://developer.apple.com/support/downloads/terms/exhibits/Exhibits-to-Schedule-2-and-3-French.pdf)
- A French accounting firm explains that Apple collects and remits consumer VAT and that the developer's own supply is a B2B service to the Irish platform — [Hayot Expertise](https://hayot-expertise.fr/blog/createur-app-mobile-monetisation-fiscalite) [NOT OFFICIAL] [PRO TO CONFIRM]
- French VAT franchise (franchise en base) threshold for services: 37,500 EUR (upper tolerance 41,250 EUR) — [economie.gouv.fr](https://www.economie.gouv.fr/entreprises/regime-tva) and [entreprendre.service-public.gouv.fr](https://entreprendre.service-public.gouv.fr/vosdroits/F21746) [PRO TO CONFIRM: a company with other activities is normally already above or outside the franchise]

App Review Guidelines (official page, "Last Updated: October 16, 2026"):
- 1.4.1: medical and health apps that could give inaccurate data face greater scrutiny; apps must not claim to measure things like blood pressure or glucose using only device sensors; "Apps should remind users to check with a doctor" — [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/)
- 1.2 now explicitly covers AI content creation apps (filtering, reporting, blocking, published contact information) — [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/); the 16 October 2026 update clarified 1.2 and added 2.5.19 on hidden or dormant features — [Apple news, 16 Oct 2026](https://developer.apple.com/news?id=vvzx6cul)
- 3.1.2(a): auto-renewing subscriptions must provide ongoing value and last at least 7 days; 3.1.2(c): clearly describe what the user gets for the price — [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/)
- 4.2: apps must offer functionality "beyond a repackaged website"; 4.2.6: apps created from commercialised templates or app-generation services are rejected unless submitted by the provider of the app's content — [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/)
- 5.1.1(i): a privacy policy link is required in App Store Connect metadata and inside the app; 5.1.1(v): apps that support account creation must offer account deletion in the app, and must not force login when no account-based feature needs it — [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Account deletion: making deletion difficult will not pass review; apps using Sign in with Apple should revoke tokens through the REST API when an account is deleted — [Apple, account deletion](https://developer.apple.com/support/offering-account-deletion-in-your-app/)
- 5.1.2(i): "You must clearly disclose where personal data will be shared with third parties, including with third-party AI, and obtain explicit permission before doing so" (wording added 13 November 2025) — [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/) and [Apple news, 13 Nov 2025](https://developer.apple.com/news/?id=ey6d8onl)
- 5.1.3: health, fitness and medical data may not be used for advertising or data mining; apps must not write false data into HealthKit nor store personal health information in iCloud — [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/)

Privacy labels, manifests, SDK and age rating:
- App Privacy details ("nutrition labels") must declare collected data even when used only for app functionality; the taxonomy has separate types for "Health" (including HealthKit and any user-provided health data), "Fitness" (exercise data) and "Photos or Videos"; a public privacy policy URL is required — [Apple, App Privacy details](https://developer.apple.com/app-store/app-privacy-details/)
- Privacy manifests: required-reason API declarations enforced since 1 May 2024; listed third-party SDKs must include a manifest and signature since 12 February 2025 — [Apple, third-party SDK requirements](https://developer.apple.com/support/third-party-SDK-requirements)
- Since 28 April 2026, uploads must be built with Xcode 26 or later using the iOS 26 SDK — [Apple, upcoming requirements](https://developer.apple.com/news/upcoming-requirements/)
- HealthKit requires the HealthKit entitlement plus usage-description keys (NSHealthShareUsageDescription, NSHealthUpdateUsageDescription) — [Apple, setting up HealthKit](https://developer.apple.com/documentation/healthkit/setting-up-healthkit)
- Age ratings: 13+, 16+ and 18+ tiers were added (announced 24 July 2025) with new required questions including "medical or wellness topics"; answers were due by 31 January 2026 — [Apple news](https://developer.apple.com/news/?id=ks775ehf); further age-rating descriptors apply from 16 November 2026 — [Apple news](https://developer.apple.com/news?id=yxkh08us); Apple also offers a Declared Age Range API — [Apple, age assurance](https://developer.apple.com/support/age-assurance)

Review volume:
- In 2025 Apple reviewed 9,100,620 submissions and rejected 2,093,244; rejections by section: Performance 1,354,418, Legal 495,673, Design 415,532, Business 283,820, Safety 151,159; 387,087 submissions were approved after rejection — [Apple transparency report 2025](https://www.apple.com/legal/app-store/transparency/2025)

### Inferences
- A company with a SIREN should enrol as an organisation (company name shown as seller, D-U-N-S normally already exists through Altares). Enrolling as an individual would show the founder's personal name and mix personal and company revenue [PRO TO CONFIRM].
- For a beginner the DMA options (alternative payments, link-outs, other marketplaces) add tax handling, reporting and a 12-month lock-in for a few points of commission: with the Small Business Program the rate is 15% either way under Apple In-App Purchase. Staying on Apple IAP is the simple path.
- 2,093,244 rejections out of 9,100,620 submissions is about 23% (calculation from Apple's figures): at least one rejection round should be planned for.
- For an AI coach, the practical checklist from the guidelines is: a consent screen naming the AI provider before any data is sent (5.1.2(i)), "not medical advice / check with a doctor" wording (1.4.1), no health data in ads or analytics profiles (5.1.3), in-app account deletion (5.1.1(v)), content reporting for AI output (1.2), and a paywall that shows the billed amount clearly (3.1.2).
- DSA trader status means a business address and phone number become public on the product page: a company address should be used rather than a home address.

### Gaps
- Apple Developer Program price in EUR for France: not confirmed on an official page (Apple states 99 USD, charged in local currency where available).
- Time Apple takes to verify an organisation enrolment: not stated by Apple; not found.
- Exact French VAT and accounting treatment of Apple proceeds (commissionnaire model, reverse charge, invoices/self-billing, DES filing): only a non-official accountant blog was found [PRO TO CONFIRM].
- Whether the EU commission table replaces the 30%/15% standard rate for sales to non-EU customers: the EU table applies to EU storefronts only; worldwide rates outside the EU were only confirmed as 70%/85% developer share on Apple's subscriptions page.
- Apple guidance specific to body-scan or progress-photo apps beyond 5.1.1/5.1.2/5.1.3: not found.
- Conditions and device availability of "Apple Foundation Models on Private Cloud Compute" for Small Business Program members were not examined in detail.

## 4. GDPR and CNIL requirements for a fitness / health app with AI

### Takeaway
Weight, calorie intake, body measurements and body photos combined with activity data are health data under CNIL's definition, so the app needs explicit, specific consent (GDPR article 9), a clear privacy policy inside the app, and a processor agreement with the AI provider; no CNIL filing is needed when explicit consent is the basis. Whether certified health-data hosting (HDS) applies to a consumer wellness app is case by case and should be confirmed by a lawyer/DPO.

### Cited Findings
- CNIL defines health data in three groups, including data that become health data by cross-referencing, for example a weight measurement combined with step counts or calorie intake — [CNIL, definition of health data](https://www.cnil.fr/fr/quest-ce-ce-quune-donnee-de-sante)
- CNIL's page on mobile health apps (dated 17 August 2018) says developing a "health" or "well-being" app requires guaranteeing personal-data protection, and that if the app stores data exclusively locally on the device, without external connection and for exclusively personal purposes, the regulation does not apply — [CNIL, mobile health apps](https://www.cnil.fr/fr/applications-mobiles-en-sante-et-protection-des-donnees-personnelles-les-questions-se-poser)
- No CNIL formality is required when the person has given explicit consent to the processing of their health data after being properly informed; the legal basis (article 6) and the article 9 exception must both be justified; the processing must be entered in the record of processing and a data protection impact assessment done "if necessary" — [CNIL, formalities for health data](https://www.cnil.fr/fr/quelles-formalites-pour-les-traitements-de-donnees-de-sante)
- CNIL's mobile application recommendation was published on 24 September 2024 and updated on 8 April 2025; it addresses publishers, developers, SDK providers, OS providers and app stores, and CNIL announced a specific inspection campaign from 2025 — [CNIL, mobile apps recommendation](https://www.cnil.fr/fr/applications-mobiles-la-cnil-publie-ses-recommandations-pour-mieux-proteger-la-vie-privee)
- The recommendation states that processing sensitive data is prohibited unless an article 9(2) exception applies, such as free, specific, informed and unambiguous consent, and that advertising profiling on such data is barred (DSA article 26) — [CNIL recommendation PDF, April 2025](https://www.cnil.fr/sites/cnil/files/2025-04/recommandation-applications-mobiles-modifiee.pdf)
- Health-data hosting: certified hosting (HDS) is mandatory when data are collected in the course of prevention, diagnosis, care or social/medico-social follow-up and entrusted to a third party; the conditions are cumulative — [CNIL, mobile health apps](https://www.cnil.fr/fr/applications-mobiles-en-sante-et-protection-des-donnees-personnelles-les-questions-se-poser); legal basis: article L1111-8 of the Code de la santé publique — [Légifrance](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000049577902); scope FAQ — [Agence du Numérique en Santé](https://esante.gouv.fr/faq/quel-est-le-champ-dapplication-de-la-legislation-relative-lhebergement-de-donnees-de-sante-caractere-personnel)
- CNIL publishes recommendations on developing AI systems in compliance with GDPR — [CNIL, AI recommendations](https://www.cnil.fr/fr/developpement-des-systemes-dia-les-recommandations-de-la-cnil-pour-respecter-le-rgpd)
- EDPB's guide for small businesses lists when a DPIA is needed, including large-scale processing of sensitive data — [EDPB SME guide](https://www.edpb.europa.eu/sme-data-protection-guide/be-compliant_en)
- OpenAI offers a Data Processing Addendum — [OpenAI DPA](https://openai.com/policies/data-processing-addendum); an EU data-residency endpoint — [OpenAI data residency](https://developers.openai.com/api/docs/guides/data-residency); default abuse-monitoring retention of 30 days with zero-data-retention on request — [OpenAI, your data](https://developers.openai.com/api/docs/guides/your-data)
- Anthropic documents API data retention and zero-data-retention arrangements — [Anthropic, API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention); its pricing page lists an `inference_geo` parameter for US-only inference (1.1x price) — [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Google: the Gemini Developer API logs prompts for abuse monitoring; zero data retention and enterprise terms are provided through Vertex AI — [Google, Gemini API ZDR](https://ai.google.dev/gemini-api/docs/zdr)
- Supabase lists SOC 2, ISO 27001 and a paid HIPAA add-on only from the Team plan; they are "not included in free" — [Supabase pricing](https://supabase.com/pricing)
- French websites and apps of a business must show legal notices (mentions légales); the sanction for missing notices can reach 375,000 EUR for companies — [economie.gouv.fr](https://www.economie.gouv.fr/entreprises/developper-son-entreprise/innover-et-numeriser-son-entreprise/mentions-sur-votre-site-internet-les-obligations-respecter)

### Inferences
- An AI fitness coach that stores weight, goals, food logs or body photos on a server is processing health data in CNIL's sense: the consent screen must be separate, explicit and specific (not bundled into terms of use), and it can be combined with Apple's 5.1.2(i) third-party-AI permission screen.
- Minimum documentary set: privacy policy (in app and on the product page), terms of sale/use with legal notices, record of processing, signed or accepted DPA with each processor (AI provider, backend host, analytics, RevenueCat), and a short DPIA given sensitive data plus AI [PRO TO CONFIRM by a lawyer/DPO].
- Keeping as much as possible on the device (HealthKit data, photos processed and then discarded) reduces both GDPR exposure and Apple review risk; body photos should not be stored server-side unless the feature truly needs it.
- EU data residency is available out of the box at OpenAI (EU endpoint) and via Google Vertex AI; for Anthropic no EU-only inference option was seen on the pricing page. Transfers to US providers then rely on the provider's DPA and transfer mechanisms [PRO TO CONFIRM].
- A consumer wellness app outside any care pathway is probably outside mandatory HDS hosting, but CNIL's conditions mention "prevention": this is a case-by-case legal question [PRO TO CONFIRM].

### Gaps
- CNIL guidance specific to body photos, progress pictures or 3D body scans (and whether they count as biometric data): not found on cnil.fr; only UK ICO material was found.
- A definitive official statement on whether HDS certification applies to consumer fitness apps: not found.
- EU-region hosting and DPA details for Supabase: not visible on the pricing page fetched; to check in Supabase's documentation.
- EU AI Act obligations (transparency for chatbots, timeline) were not researched.
- Minimum age/parental consent rules in France for such an app (digital consent age) were not researched.

## 5. Build options for a non-developer using AI coding tools

### Takeaway
The lowest-friction route without a Mac is React Native with Expo and EAS cloud builds (free tier available, submission works from Windows or Linux), driven by an AI coding agent or an AI app builder at about 20-25 USD/month. Wrapping the existing Next.js web app in a WebView (Capacitor) is the route most exposed to rejection under guideline 4.2, and HealthKit or Apple Watch features require native code and a development build whatever the route.

### Cited Findings
- Expo pricing: Free plan with 15 iOS builds per month at low priority; Starter 19 USD/month (includes 45 USD of build credit); Production 199 USD/month — [Expo pricing](https://expo.dev/pricing)
- "Expo Submit works on macOS, Linux, and Windows, so you don't need a Mac to ship iOS builds" — [Expo docs, submit to iOS](https://docs.expo.dev/submit/ios)
- HealthKit in React Native / Expo needs a native module with a config plugin and a development build; it does not run in Expo Go — [react-native-healthkit](https://github.com/Kingstinct/react-native-healthkit) and [expo-healthkit](https://github.com/appeeky/expo-healthkit)
- Apple's HealthKit setup requires enabling the capability, checking availability on the device and requesting authorisation; Apple's reference example is a workout app for Apple Watch — [Apple, setting up HealthKit](https://developer.apple.com/documentation/healthkit/setting-up-healthkit)
- AI app builders (prices as reported): Rork generates native Swift, free plan is design only, Rork Max from 20 USD/month — [Rork docs](https://docs.rork.com/introduction/subscriptions); a0.dev (Expo) Pro 20 USD/month — [Rork vs a0 guide](https://rork.com/guides/rork-vs-a0); Bolt (Expo, you run EAS yourself) 25 USD/month, Replit (Expo, uploads to App Store Connect) Core 20 USD/month, Vibecode (Swift) from 20 USD/month, FlutterFlow 39 USD/month — [Eqlo comparison, secondary](https://www.eqlo.app/blog/ai-mobile-app-builder) and [FireVibe comparison, secondary](https://www.firevibe.ai/blog/best-ai-mobile-app-builders)
- Capacitor/WebView wrappers get rejected under 4.2 when they are "a repackaged website"; Capacitor's `server.url` (loading a remote site) is not meant for production — [dev.to analysis, secondary](https://dev.to/launchray/wrapping-your-web-app-with-capacitor-what-apples-guideline-42-actually-asks-for-2m8o); the rule itself: apps must go "beyond a repackaged website" — [Apple guidelines 4.2](https://developer.apple.com/app-store/review/guidelines/)
- Capacitor is on Apple's list of SDKs that need a privacy manifest — [Apple, third-party SDK requirements](https://developer.apple.com/support/third-party-SDK-requirements)
- Native SwiftUI needs a Mac with Xcode (free); a Mac mini lists at 899 USD in the US; a cloud Mac costs about 99 USD/month — [MacYou, secondary](https://macyou.co/blog/cloud-mac-for-ios-development); apps installed with a free Apple account expire after 7 days — [AppInstitute, secondary](https://appinstitute.com/build-an-app-in-xcode/)
- Uploads must be built with Xcode 26 / iOS 26 SDK since 28 April 2026 — [Apple, upcoming requirements](https://developer.apple.com/news/upcoming-requirements/)
- On 18 March 2026 Apple blocked updates of vibe-coding builder apps (Replit, Vibecode) under guideline 2.5.2; this targeted apps that generate and run code, not apps built with AI — [MacRumors](https://www.macrumors.com/2026/03/18/apple-blocks-updates-for-vibe-coding-apps)
- App submissions rose 84% in a quarter amid AI-built apps — [The Next Web](https://thenextweb.com/news/vibe-coding-apple-app-store-surge-crackdown)
- Framework choice does not change retention (native, React Native, Flutter all 27-30.6%) — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)

### Inferences
- With an existing Next.js web app, the reusable assets are the design system, game rules (pure engine code) and backend; the screens themselves must be rebuilt in React Native (or Swift). Because the engine is plain TypeScript, the Expo route reuses more than the Swift route.
- Expo + EAS removes the need to own a Mac, but a real iPhone is still needed to test a development build, HealthKit and purchases.
- AI builders are fastest to a demo but the founder depends on the builder for native modules (HealthKit, RevenueCat, widgets); an AI coding agent working in a normal Expo repository keeps full control and costs about the same.
- Apple Watch companion apps and widgets require native Swift targets: realistic only in a second phase for a non-developer.
- A Capacitor wrapper could pass review only with real native value (offline use, HealthKit, notifications, native purchases); as a thin shell around the website it is the riskiest choice under 4.2.

### Gaps
- Reliable data on how long a non-developer takes to ship a first app with AI tools: not found (only anecdotes).
- Prices in EUR for a Mac mini or a test iPhone in France: not found in this research.
- Price of a general AI coding agent subscription (as opposed to app builders): not researched on an official page here.
- Success/rejection rates of builder-generated apps at App Review: not found.

## 6. Subscription tooling (RevenueCat, Superwall/Adapty, StoreKit 2, analytics, attribution)

### Takeaway
All the subscription and analytics tooling a first app needs is free until meaningful revenue: RevenueCat is free up to 2,500 USD of monthly tracked revenue, Adapty up to 5,000 USD, Superwall up to 10,000 USD, and product analytics have generous free tiers. Paid attribution (MMP) only becomes necessary once paid ads are run.

### Cited Findings
- RevenueCat: free up to 2,500 USD monthly tracked revenue, then 1% of tracked revenue — [RevenueCat pricing](https://www.revenuecat.com/pricing)
- Adapty: free under 5,000 USD monthly revenue, then 1% — [Adapty pricing](https://adapty.io/pricing)
- Superwall: Indie plan 0 USD up to 10,000 USD monthly attributed revenue then 1%; Startup 49 USD/month plus 1% — [Superwall pricing](https://superwall.com/pricing)
- PostHog: 1 million events free per month — [PostHog pricing](https://posthog.com/pricing); Mixpanel: free up to 1 million events per month — [Mixpanel pricing](https://mixpanel.com/pricing); TelemetryDeck: free tier 50,000 events per month since 1 July 2026 — [TelemetryDeck](https://telemetrydeck.com/blog/pricing-update-2026)
- Attribution: AppsFlyer has a Zero plan (owned media only) and 12,000 free conversions in the first year, then 0.07 USD per conversion — [AboutMartech MMP pricing, secondary](https://aboutmartech.com/blog/mmp-pricing/); Singular: free for 15,000 paid conversions then 0.05 USD — [Singular pricing](https://www.singular.net/pricing); Adjust Base: up to 1,500 monthly conversions in the first year — [Adjust pricing](https://www.adjust.com/pricing)
- RevenueCat integrates with attribution providers — [RevenueCat attribution docs](https://www.revenuecat.com/docs/integrations/attribution)
- Supabase backend: Free plan 0 USD (50,000 monthly active users, 500 MB database, projects paused after 1 week of inactivity, 2 active projects); Pro from 25 USD/month — [Supabase pricing](https://supabase.com/pricing)
- User-acquisition cost references: H&F iOS cost per install averages 5.78 USD and cost per paying user is illustrated at about 100-250 USD — [Airbridge, secondary](https://www.airbridge.io/en/blog/what-is-paid-user-acquisition-costs-when-to-start); cost per trial 20-40 USD — [Airbridge, secondary](https://www.airbridge.io/en/blog/cost-per-trial-cost-per-subscription-subscription-app-ua-metrics); a beginner UGC video costs 50-400 USD — [Insense](https://insense.pro/blog/ugc-creator-rates)

### Inferences
- A sensible beginner stack: RevenueCat (purchases, entitlements, paywalls) on top of StoreKit 2, one product-analytics tool, no MMP at launch. Adding Superwall or Adapty only makes sense once there is enough traffic to A/B test paywalls.
- Using raw StoreKit 2 alone is free of revenue share but means building receipt validation, entitlement logic and dashboards: poor value for a non-developer when RevenueCat is free under 2,500 USD/month.
- With H&F iOS installs at about 5.78 USD and median H&F proceeds per install of 0.81 USD at one year (Adapty), paid acquisition loses money at median performance; organic content (short videos, ASO) is the only realistic channel until the funnel is well above median.
- Each of these SDKs must be declared in the App Privacy details and covered by a DPA; analytics must not receive health data (guideline 5.1.3).

### Gaps
- No official Apple page was consulted comparing StoreKit 2 with third-party SDKs; the StoreKit 2 point is reasoning, not a cited fact.
- AppsFlyer's pricing was taken from a secondary source, not AppsFlyer's own page.
- Apple's own attribution framework (AdAttributionKit) costs and limits were not researched.
- French or EUR-denominated acquisition cost benchmarks: not found.

## 7. AI running costs per user

### Takeaway
At December 2026 list prices, a text-plus-photo AI coach costs from about 0.02-0.10 USD per active user per month on small models (Claude Haiku 5.5, Gemini Flash-Lite) to about 0.5-1.0 USD on mid/large models (Claude Sonnet 5.5, GPT-6.2 Sol, Claude Opus 5.5) under the usage assumptions stated below. AI cost is therefore a small share of a 9.99 USD/month plan on small models but can reach a meaningful share of a 39.99 USD/year plan on large models or for heavy users, which is why apps cap usage.

### Cited Findings
- Anthropic list prices per million tokens (input / output): Claude Haiku 5.5 0.10 USD / 0.50 USD for prompts up to 100,000 tokens; Claude Sonnet 5.5 2 USD / 10 USD; Claude Opus 5.5 4 USD / 20 USD; Batch API is 50% cheaper; cache reads cost 0.1x the input price — [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Image input cost at Anthropic: a 1000x1000 px image is 1,296 tokens; larger images are downsized on the standard tier to about 1,560 tokens; on the high-resolution tier a 4K image can reach 4,784 tokens; Anthropic advises downsampling images to control cost — [Anthropic vision docs](https://platform.claude.com/docs/en/build-with-claude/vision)
- Google Gemini API list prices per million tokens (input / output): Gemini 3.8 Flash 0.75 USD / 3.75 USD until 31 December 2026, then 1.50 USD / 7.50 USD from 1 January 2027; Gemini 3.5 Flash-Lite 0.30 USD / 2.50 USD; Gemini 2.5 Flash-Lite 0.10 USD / 0.40 USD; Gemini 3.1 Pro Preview 2.00 USD / 12.00 USD — [Google Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)
- OpenAI list prices per million tokens (input / output), standard tier: gpt-6.2-sol 2.00 USD / 10.00 USD; gpt-6.2-astra 8.00 USD / 40.00 USD; Batch is half price; on the Flex tier gpt-6.1-terra is 0.50 USD / 2.50 USD and gpt-6-luna 0.05 USD / 0.25 USD — [OpenAI API pricing](https://platform.openai.com/docs/pricing)
- Small Business Program members with fewer than 2 million first-time downloads can use Apple Foundation Models on Private Cloud Compute "with no cloud API cost" — [Apple, Small Business Program](https://developer.apple.com/app-store/small-business-program/)
- H&F median prices for comparison: 9.99 USD monthly, 39.94 USD yearly — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)

### Inferences
Assumptions (mine, to be adjusted to the real product) for one active subscriber per month:
- 60 coach chat messages (2 per day), each 1,500 input tokens (instructions + profile + recent history) and 300 output tokens.
- 4 weekly plan generations, each 3,000 input tokens and 1,500 output tokens.
- 8 photo analyses (meal, form or progress photo), each about 1,560 image tokens + 500 text input tokens and 400 output tokens.
- Totals: input = 60 x 1,500 + 4 x 3,000 + 8 x 2,060 = 118,480 tokens; output = 60 x 300 + 4 x 1,500 + 8 x 400 = 27,200 tokens.

Arithmetic (input cost + output cost = monthly cost per active user), without caching or batch discounts:
- Claude Haiku 5.5: 0.11848 x 0.10 + 0.0272 x 0.50 = 0.0118 + 0.0136 = about 0.025 USD.
- Gemini 2.5 Flash-Lite: 0.11848 x 0.10 + 0.0272 x 0.40 = about 0.023 USD.
- Gemini 3.5 Flash-Lite: 0.11848 x 0.30 + 0.0272 x 2.50 = 0.0355 + 0.0680 = about 0.10 USD.
- Gemini 3.8 Flash: 0.0889 + 0.1020 = about 0.19 USD until 31 December 2026; about 0.38 USD from 1 January 2027.
- Claude Sonnet 5.5 or OpenAI gpt-6.2-sol: 0.11848 x 2 + 0.0272 x 10 = 0.237 + 0.272 = about 0.51 USD.
- Claude Opus 5.5: 0.11848 x 4 + 0.0272 x 20 = 0.474 + 0.544 = about 1.02 USD.
- A heavy user at 10x this usage costs about 0.25 USD (Haiku 5.5), 5.1 USD (Sonnet 5.5) or 10.2 USD (Opus 5.5) per month.
- Image tokens were counted with Anthropic's rule for every provider; other providers count image tokens differently, so non-Anthropic lines are approximations.

Reading the result:
- An annual subscriber at 39.94 USD brings about 3.33 USD per month before Apple's 15% (about 2.83 USD after). On Sonnet-class models the typical user costs about 18% of that (0.51 / 2.83) and a 10x heavy user costs more than the subscription brings; on Haiku-class models AI cost stays under 1% for the typical user.
- Free-trial users and non-paying users also consume tokens: with a hard paywall, AI cost is only incurred for trialists and payers.
- Usual ways apps cap cost (practice, not sourced benchmarks): daily message and photo quotas per user, a small model by default with a larger model reserved for plan generation, prompt caching for the fixed instructions (cache reads at 0.1x), batch processing for non-urgent weekly plans (50% off), downsizing photos before upload to about 1000x1000 px (1,296 tokens), short conversation history, hard spending limits on the provider account, and on-device Apple models where quality is sufficient.

### Gaps
- Standard-tier prices for OpenAI's smaller models (gpt-6.1-terra, gpt-6-luna) were only visible in the Flex table of the page fetched: standard price not confirmed.
- Which image-resolution tier applies to Claude Haiku 5.5 was not confirmed; the 1,560-token figure is the standard-tier cap.
- No published benchmark of real per-user AI cost in fitness apps was found; the figures above are a model with stated assumptions, not observed data.
- Voice features (speech-to-text, text-to-speech, realtime audio) and video form analysis were not costed.
- Exchange rate USD/EUR not applied: all AI prices are billed in USD.

## 8. Total budget and timeline from idea to App Store approval

### Takeaway
The unavoidable cash cost is small: 99 USD/year for the Apple Developer Program plus roughly 20-25 USD/month for an AI building tool, with builds, purchases SDK, backend and analytics on free tiers at the start. Apple's own steps take days, not weeks (D-U-N-S up to 7 business days, review mostly under 48 hours), so the timeline is driven by building, testing and likely one or more rejection rounds.

### Cited Findings
- Apple Developer Program: 99 USD per year — [Apple, program enrolment](https://developer.apple.com/help/account/membership/program-enrollment)
- D-U-N-S: free; up to 5 business days from D&B plus up to 2 business days before Apple can use it — [Apple, D-U-N-S](https://developer.apple.com/support/D-U-N-S/)
- Expo: Free plan (15 iOS builds/month, low priority) or Starter 19 USD/month — [Expo pricing](https://expo.dev/pricing)
- AI builders: about 20-25 USD/month (Rork Max from 20 USD, Bolt 25 USD, Replit Core 20 USD) — [Rork docs](https://docs.rork.com/introduction/subscriptions) and [Eqlo comparison, secondary](https://www.eqlo.app/blog/ai-mobile-app-builder)
- RevenueCat: free up to 2,500 USD monthly tracked revenue — [RevenueCat pricing](https://www.revenuecat.com/pricing)
- Supabase: Free 0 USD (projects pause after 1 week of inactivity) or Pro from 25 USD/month — [Supabase pricing](https://supabase.com/pricing)
- Analytics: free tiers at PostHog (1 million events) and Mixpanel (1 million events/month) — [PostHog pricing](https://posthog.com/pricing) and [Mixpanel pricing](https://mixpanel.com/pricing)
- Legal document generator: Termly Starter about 14 USD per site per month — [Termly pricing](https://termly.io/pricing/) [figure taken from a secondary summary, to re-check]
- Optional hardware: Mac mini 899 USD (US list) or cloud Mac about 99 USD/month — [MacYou, secondary](https://macyou.co/blog/cloud-mac-for-ios-development)
- Apple commission with the Small Business Program: 15% — [Apple, Small Business Program](https://developer.apple.com/app-store/small-business-program/)
- App Review speed: Apple states it reviews "at least 50% of submissions in less than 24 hours and 90% in less than 48 hours" — [Apple, App Review](https://developer.apple.com/distribute/app-review)
- Apple said in March 2026 it handles 200,000+ submissions a week with an average review time of 1.5 days — [Forbes, 24 March 2026](https://www.forbes.com/sites/josipamajic/2026/03/24/the-apple-app-store-is-flooded-with-ai-slop-and-legitimate-developers-are-paying-for-it)
- Crowd-sourced live data on 2 December 2026: TestFlight beta review about 12 hours waiting plus 32 minutes in review — [Runway app review times](https://www.runway.team/appreviewtimes)
- 2025 rejections: 2,093,244 of 9,100,620 submissions — [Apple transparency report 2025](https://www.apple.com/legal/app-store/transparency/2025)
- Payout: within 45 days of the end of the fiscal month — [Apple, receiving payments](https://developer.apple.com/help/app-store-connect/getting-paid/overview-of-receiving-payments)

### Inferences
Itemised minimum budget (Expo route, no Mac purchase), built from the cited prices:
- One-off / annual: Apple Developer Program 99 USD; D-U-N-S 0 USD.
- Monthly while building: AI builder or coding tool about 20-25 USD; Expo 0 USD (free tier) or 19 USD; Supabase 0 USD or 25 USD; RevenueCat 0 USD; analytics 0 USD; legal generator about 14 USD or a one-off lawyer review (price not found).
- Lean scenario, 3 months of building then launch: 99 + 3 x 20 = about 159 USD before AI usage and legal documents.
- Comfortable scenario over 12 months: 99 + 12 x (20 + 19 + 25) = 99 + 768 = about 867 USD, plus AI usage (section 7), plus legal documents, plus any test device.
- Variable costs after launch: Apple 15% of sales, AI cost per active user (section 7), 1% tooling fee only above the free thresholds.

Timeline building blocks (Apple-side steps are sourced; build durations are not):
- Company enrolment: D-U-N-S check up to 7 business days, then Apple's organisation verification (duration not stated by Apple).
- Agreements, tax and banking forms and DSA trader declaration in App Store Connect before any paid app can go live.
- TestFlight: the first external build needs a beta review (about half a day per the December 2026 snapshot).
- App Review: mostly under 48 hours per submission; about 23% of submissions were rejected in 2025, so two or three rounds (a week or two in total) is a prudent allowance for a first subscription app with AI and health data.
- First money: sales in month M are paid within 45 days after the fiscal month ends, i.e. roughly 1.5 to 2.5 months after the first purchase.

### Gaps
- Realistic build duration for a non-developer (idea to submission): no reliable source found.
- Apple organisation verification time: not found on an official page.
- EUR prices for the Apple Developer Program, a test iPhone and a Mac in France: not found in this research.
- Cost of a French lawyer/DPO review of privacy policy, terms and DPIA: not found.
- Termly's price was not verified on Termly's own page.
- Cost of a domain name and simple website (required for organisation enrolment and privacy policy URL): not researched.

## 9. Realistic first-year outcomes

### Takeaway
Most first apps earn little: the median subscription app makes about USD 72/month a year after launch, 58% of new subscription apps earn under USD 1,000 in their whole first year, and roughly one in six reaches USD 1,000/month within two years. Apps that climb do so mainly through monetisation discipline (paywall on day 0, higher annual price, more tests) and a repeatable source of installs, not through more features.

### Cited Findings
- Median monthly revenue one year after launch: about USD 72; top quartile above USD 429; top 10% above USD 2,574 (all categories) — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- 17.3% of newly launched apps reach USD 1,000 monthly revenue within two years; 4.6% reach USD 10,000; median time for those that reach USD 1,000 is 58 days and USD 10,000 is 109 days — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)
- 2025 edition: after two years the top 5% of new apps earn USD 8,880 while the bottom 25% earn USD 19 or less; nearly 30% of annual subscriptions are cancelled in the first month — [TechRepublic on RevenueCat 2025](https://www.techrepublic.com/article/news-apps-revenue-developers/)
- 58% of new subscription apps earn under USD 1,000 in their first year (apps with zero revenue excluded); the top 10% take 94.5% of revenue (92.6% in H&F); only 7.9% reach USD 100,000; the number of apps grew 31% in 2025 while median revenue per new app fell 22% — [Adapty, how much does a subscription app make](https://adapty.io/blog/how-much-does-a-subscription-app-make/)
- 66% of revenue-earning apps make under USD 500/month; about 1 in 4 moved up a tier in 12 months; median time from USD 500 to USD 10,000/month for climbers is 3 months — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)
- What climbers changed: paywall view to purchase 2.9% to 6.4%, checkout abandonment 73% to 57%, trial-to-paid 20% to 31%, median US annual price USD 34.99 to USD 59.99; they run far more tests (72 a year at USD 500K/month vs 1.4 under USD 500/month) — [Superwall 2026](https://superwall.com/blog/state-of-app-monetization-2026)
- US App Store analysis (28 October 2026): 92.9% of single-app developers make no revenue; 2.33% make USD 1,000+ per month; among subscription apps 12.98% do — [GetAppNiche](https://getappniche.com/answers/how-much-does-an-app-make) and [GetAppNiche guide](https://getappniche.com/guides/how-to-make-money-from-apps) [NOT OFFICIAL, methodology not audited]
- 90% of indie apps earn under USD 100/month; 10.2% of indie iOS subscription apps earn USD 1,000+ — [Appsupa, secondary](https://www.appsupa.com/blog/solo-app-developer-income); another dataset gives a median of USD 26/month — [BigIdeasDB, secondary](https://bigideasdb.com/how-much-money-do-apps-make)
- H&F install economics: median USD 0.66 revenue per install at day 60 — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/); median USD 0.81 proceeds per install at day 365, P75 USD 1.87, P90 USD 4.40 — [Adapty H&F report PDF](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)
- The market is crowded: new subscription-app launches reached 14,700+ per month in January 2026, and apps launched in 2025 or later hold 3% of revenue — [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)

### Inferences
- Sources conflict in appearance but measure different things: RevenueCat (17.3% reach USD 1,000 per month within two years, among apps using its SDK), Adapty (58% under USD 1,000 cumulative in year one, zero-earners excluded), GetAppNiche (2.33% of all single-app developers, 12.98% of subscription apps, at USD 1,000+ per month). A fair summary: among apps that actually implement subscriptions, roughly 1 in 6 to 1 in 8 reaches USD 1,000 per month; among all first apps, far fewer.
- Install volume needed for about USD 1,000/month at median H&F monetisation: 1,000 / 0.81 = about 1,235 installs per month (Adapty day-365 proceeds per install), or 1,000 / 0.66 = about 1,515 per month (RevenueCat day-60 revenue per install, before Apple's commission). At top-quartile monetisation (USD 1.87 per install) about 535 installs per month suffice. The real constraint for a solo founder is therefore a steady source of 500-1,500 targeted installs per month.
- What separates apps reaching the first 1,000 EUR/month, from the data above: (1) paywall shown at the end of onboarding on day 0 (93% of first purchases happen on install day); (2) an annual plan priced at or above the category median rather than under-priced; (3) a trial that is tested rather than assumed; (4) one honest abandon offer; (5) continuous paywall and onboarding tests; (6) a distribution channel decided before building. None of these is an engineering problem.
- A realistic first-year expectation for a first-time solo founder is closer to tens or low hundreds of EUR per month than to 1,000 EUR; reaching 1,000 EUR/month is possible but is a top-quartile-or-better outcome.

### Gaps
- H&F-specific or France-specific first-year revenue distributions: not found.
- Outcome data specifically for first-time, non-developer founders using AI tools: not found.
- Evidence isolating the effect of organic short-video marketing on installs for fitness apps: not researched with reliable sources.
- The GetAppNiche, Appsupa and BigIdeasDB datasets are third-party estimates with undisclosed or unaudited methods; treat as orders of magnitude.
- Research cost note: total Treg spend for this research was USD 0.0425 (68 calls, no call above USD 0.02), within the USD 0.60 cap.
