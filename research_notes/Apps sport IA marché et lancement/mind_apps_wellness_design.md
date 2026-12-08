# Mind / self-improvement apps with AI (iOS, FR + US) and the premium "wellness" design language — state as of 8 December 2026

Method notes (read first)
- App Store figures (rating, number of ratings, in-app prices, chart rank, subtitles) were pulled on **2026-12-08** through the Treg gateway (Litescrape App Store search + reviews, Crawl4AI scrape of the public `apps.apple.com` product pages, FR and US storefronts). Each app is cited with its public App Store URL. "IAP" = the list of in-app purchases shown on the product page; Apple lists them without always saying which duration is which, so durations are given only when the product name states it.
- Reviews: page 1 of "most helpful" + page 1 of "most recent", FR and US, for 27 apps (≈50 unique reviews per app and storefront when available). Low-star = 1 to 3 stars. Theme counts are keyword matches and are indicative only.
- Colour values: either **official** (brand guideline document, cited) or explicitly **"approximate, sampled"** from the publisher's own App Store screenshots (median-cut quantisation of the first 5–6 screenshots, share of pixels given). My own palettes are labelled **PROPOSAL**.
- Revenue: only third-party estimates or founder/company statements; each is labelled with who says it. Estimators disagree by a factor of 2 to 10 for the same app, so treat them as orders of magnitude.
- Raw data: `/tmp/claude-0/s/841276127160/scratchpad/data/mind_design/` (search_*.json, page_*.json, rev_*.json, web_*.json, scr_*.md, shots/, shot_palettes.json, pages_parsed.json). Scripts: `/tmp/claude-0/s/841276127160/scratchpad/scripts/md_*.py`.
- Treg spend: see last line of this file.

---

## 1. Which apps lead the mind / self-improvement space on the App Store in FR and US (ratings, number of ratings, price plans, core promise, revenue estimates)?

### Takeaway
The space is led by a few very large "calm" brands (Calm, Headspace, Petit BamBou in France, Finch, Motivation, Me+) and a fast-moving layer of TikTok-driven apps (screen-time blockers, "lock in"/discipline, looksmaxxing, AI companions) that reach tens of thousands of US ratings in 12–18 months but stay small in France. US rating counts are typically 10 to 150 times the French ones, and several leaders are not localised in French (Finch) or not even available in the French store (Ash).

### Cited Findings

**A. Table — verified on the App Store, 2026-12-08 (rating / number of ratings)**

| App (App Store id) | FR store | US store | Listed price points (FR / US) | Core promise (store subtitle or description) |
|---|---|---|---|---|
| Finch: Self-Care Pet (1528595748) | 4.94 / 5,046 — #149 Health & Fitness | 4.95 / 783,683 — #29 Health & Fitness | Finch Plus 5,99 € to 79,99 € / $5.99 to $69.99 | "Daily Journal & Habit Tracker"; you grow a pet by doing self-care tasks. Store metadata lists English only. — [FR](https://apps.apple.com/fr/app/id1528595748) · [US](https://apps.apple.com/us/app/id1528595748) |
| Calm (571800810) | 4.54 / 55,126 | 4.77 / 1,999,120 — #55 H&F | Calm Premium 12,99 € to 64,99 € / $14.99 to $79.99 | "Sleep, Meditation, Relaxation" — [FR](https://apps.apple.com/fr/app/id571800810) · [US](https://apps.apple.com/us/app/id571800810) |
| Headspace (493145008) | 4.75 / 21,546 | 4.84 / 973,696 — #89 H&F | Monthly 12,99 €, annual 57,99 €, Headspace Plus 94,99 € / $12.99, $69.99, $94.99 | "Mental Health, Stress, Anxiety"; includes the Ebb AI companion — [FR](https://apps.apple.com/fr/app/id493145008) · [US](https://apps.apple.com/us/app/id493145008) |
| Petit BamBou (941222646) — French | 4.74 / 167,868 — #40 Forme et santé | 4.86 / 1,867 | 9,99 € monthly, 41,99 € six months, 69,99 € one year | "Sommeil, bien être, santé" — [FR](https://apps.apple.com/fr/app/id941222646) · [US](https://apps.apple.com/us/app/id941222646) |
| Motivation – Daily quotes (876080126) | 4.72 / 39,074 — #161 H&F | 4.82 / 1,083,884 — #28 H&F | Premium 3,99 € to 59,99 € / $4.99 to $47.99 | Quotes and widgets; FR subtitle "Developpement personnel" — [FR](https://apps.apple.com/fr/app/id876080126) · [US](https://apps.apple.com/us/app/id876080126) |
| Me+ (1596403446) | 4.71 / 16,521 | 4.80 / 249,306 | 1-Year VIP 63,99 € / $59.99; monthly 10,49–14,99 € / $7.99–12.99 | "Daily Planner & Habit Tracker" — [FR](https://apps.apple.com/fr/app/id1596403446) · [US](https://apps.apple.com/us/app/id1596403446) |
| Fabulous (1203637303) | 4.50 / 10,801 | 4.42 / 89,718 | Premium 22,99 € to 52,99 € / $16.99 to $59.99 | FR "Santé Mentale & Motivation"; US "Morning Routines & ADHD Help" — [FR](https://apps.apple.com/fr/app/id1203637303) · [US](https://apps.apple.com/us/app/id1203637303) |
| Habitica (994882113) | 4.39 / 230 | 4.34 / 3,813 | 1 month 5,49 € / $4.99; 12 months 53,99 € / $47.99; gems | "Gamified Taskmanager" (RPG avatar, quests) — [FR](https://apps.apple.com/fr/app/id994882113) · [US](https://apps.apple.com/us/app/id994882113) |
| Opal (1497465230) | 4.73 / 14,187 — #94 Productivité | 4.72 / 92,756 — #84 Productivity | Yearly 99,99 € / $99.99; monthly 19,99 € / $19.99; weekly 4,99 € / $4.99 | "Focus, App Blocker & Timer" — [FR](https://apps.apple.com/fr/app/id1497465230) · [US](https://apps.apple.com/us/app/id1497465230) |
| one sec (1532875441) | 4.81 / 5,836 | 4.83 / 23,983 | Pro 1 year 14,99 € / $19.99; 1 month 4,99 € / $6.99; lifetime 99,99 € / $99.99 | "App & web bloqueur d'impulsion" (a breathing pause before opening an app) — [FR](https://apps.apple.com/fr/app/id1532875441) · [US](https://apps.apple.com/us/app/id1532875441) |
| ScreenZen (1541027222) | 4.83 / 2,490 — #118 Productivité | 4.86 / 55,945 — #107 Productivity | Free; tips only (6 € to 45 € / $5 to $40) | "App blocker, limit screen time" — [FR](https://apps.apple.com/fr/app/id1541027222) · [US](https://apps.apple.com/us/app/id1541027222) |
| Brainrot (6744338972) | 3.96 / 668 | 4.54 / 23,552 — #72 Productivity | Weekly 5,99 € / $4.99; yearly 22,99–69,99 € / $19.99–29.99 | "App Blocker & Focus Timer"; a brain that visually "rots" as you scroll — [FR](https://apps.apple.com/fr/app/id6744338972) · [US](https://apps.apple.com/us/app/id6744338972) |
| Unrot (6746537171) | 4.57 / 925 | 4.67 / 57,154 | Full access 8,99 € to 59,99 € / $9.99 to $69.99 | "Complete habits, then scroll" — [FR](https://apps.apple.com/fr/app/id6746537171) · [US](https://apps.apple.com/us/app/id6746537171) |
| Jomo (1609960918) — French-made | 4.73 / 1,839 | 4.79 / 2,641 | 6,99 € monthly, 29,99 € yearly, 99,99 € lifetime | "Combattre Addiction Téléphone" — [FR](https://apps.apple.com/fr/app/id1609960918) · [US](https://apps.apple.com/us/app/id1609960918) |
| Brick (6448794069) | 4.91 / 191 | 4.94 / 62,364 — #46 Productivity | No IAP (sold with a physical NFC device) | "Make your phone a tool again" — [FR](https://apps.apple.com/fr/app/id6448794069) · [US](https://apps.apple.com/us/app/id6448794069) |
| stoic. (1312926037) | 4.72 / 3,831 | 4.81 / 36,469 | Premium 7,99 € to 39,99 €; AI tier 14,99 € and 69,99–99,99 € / premium $6.99–39.99; AI $12.99 and $99.99; lifetime $299 | "AI journaling, Gratitude diary" — [FR](https://apps.apple.com/fr/app/id1312926037) · [US](https://apps.apple.com/us/app/id1312926037) |
| Rosebud (6451135127) | 4.55 / 38 | 4.88 / 3,426 | Bloom 14,99 € and 119,99 € / $12.99 and $107.99; Thrive 2x $24.99 and $199.99; Thrive 5x $59.99 | "AI Journal & Diary — Daily Self-Care & Habits" — [FR](https://apps.apple.com/fr/app/id6451135127) · [US](https://apps.apple.com/us/app/id6451135127) |
| Reflectly (1241229134) | 4.49 / 597 | 4.57 / 81,673 | Premium 4,99 € to 47,99 € / $4.99 to $59.99 | "Journal & AI Diary — Mood Tracker for Self-Care" — [FR](https://apps.apple.com/fr/app/id1241229134) · [US](https://apps.apple.com/us/app/id1241229134) |
| How We Feel (1562706384) | 4.90 / 416 | 4.87 / 30,592 | Free, no IAP (non-profit) | "An emotional wellbeing journal" — [FR](https://apps.apple.com/fr/app/id1562706384) · [US](https://apps.apple.com/us/app/id1562706384) |
| Endel (1346247457) | 4.64 / 2,218 | 4.64 / 34,001 — #94 H&F | 1 month 12,99 €, 12 months 59,99 € / $19.99, 12 months $59.99 and $119.99, lifetime $124.99 | FR "Sons relaxants pour dormir"; US "ADHD Productivity Timer" — [FR](https://apps.apple.com/fr/app/id1346247457) · [US](https://apps.apple.com/us/app/id1346247457) |
| Balance (1361356590) | 4.90 / 3,464 | 4.88 / 120,883 | 12,99 € and 54,99–76,99 € / $11.99 and $49.99–69.99 | "Breathe, calm anxiety & stress" — [FR](https://apps.apple.com/fr/app/id1361356590) · [US](https://apps.apple.com/us/app/id1361356590) |
| Waking Up (1307736395) | 4.91 / 487 | 4.92 / 42,797 | 22,99 € monthly, 179,99 € yearly / $19.99, $149.99 | "Insights for a Better Life" — [FR](https://apps.apple.com/fr/app/id1307736395) · [US](https://apps.apple.com/us/app/id1307736395) |
| Atoms (6474421906) | 4.69 / 173 | 4.83 / 10,853 | Pro monthly 5,99 € / $4.99; annual 44,99 € / $39.99 | "The official Atomic Habits app" — [FR](https://apps.apple.com/fr/app/id6474421906) · [US](https://apps.apple.com/us/app/id6474421906) |
| RISE (1453884781) | 4.57 / 3,682 | 4.73 / 75,589 — #24 H&F | 9,99 € to 79,99 € / $9.99 to $69.99; "AI Expert Access" $29.99 | "Become a morning person" (sleep debt, energy schedule) — [FR](https://apps.apple.com/fr/app/id1453884781) · [US](https://apps.apple.com/us/app/id1453884781) |
| Liven: AI Life Coach (6450840109) | 4.04 / 6,398 | 4.45 / 51,971 | Weekly 8,99 € / $7.99; yearly 99,99 € / $89.99 | "Stress, Anxiety & Focus skills" — [FR](https://apps.apple.com/fr/app/id6450840109) · [US](https://apps.apple.com/us/app/id6450840109) |
| Tolan (6477549878) | 4.83 / 90 | 4.78 / 195,902 — #26 H&F | Lite 12,99 € and 99,99 €; Plus 29,99 € and 229,99 € / Lite $11.99 | "Made for everyday life" — a 3D alien AI companion you talk to — [FR](https://apps.apple.com/fr/app/id6477549878) · [US](https://apps.apple.com/us/app/id6477549878) |
| Ash – AI for Mental Health (6474862947) | **Not available** (FR page returns 404) | 4.79 / 7,309 | $19.99, $39.99 (Unlimited), $169.99 | "Talk through it, privately." — [US](https://apps.apple.com/us/app/id6474862947) |
| Wysa (1166585565) | 4.82 / 388 | 4.85 / 24,570 | Annual 63,99 € / $74.99; monthly 8,49–11,99 € / $9.99–19.99 | "Selfcare for anxiety, low mood" — [FR](https://apps.apple.com/fr/app/id1166585565) · [US](https://apps.apple.com/us/app/id1166585565) |
| Hapday (1498572982) | 4.64 / 846 | 4.78 / 972 | Monthly 8,99 € / $7.99; yearly 29,99–59,99 € | FR "Coach IA & Journal — Sommeil, Stress et Motivation" — [FR](https://apps.apple.com/fr/app/id1498572982) · [US](https://apps.apple.com/us/app/id1498572982) |
| MindDay (1611158928) — French | 4.75 / 5,408 — #44 Forme et santé | 4.68 / 93 | 14,99 € ("Illimité"), 29,99 € to 79,99 € | "thérapie et bien-être — Stress, Anxiété, Sommeil" — [FR](https://apps.apple.com/fr/app/id1611158928) · [US](https://apps.apple.com/us/app/id1611158928) |
| Lock In – Reset Your Life (6746586837) | 4.70 / 46 | 4.75 / 27,826 — #199 H&F | Pro yearly 19,99 € to 39,99 € / $17.99 to $34.99 | FR subtitle "Ta vie comme un jeu vidéo"; US "#1 Ranked Self Growth App" — [FR](https://apps.apple.com/fr/app/id6746586837) · [US](https://apps.apple.com/us/app/id6746586837) |
| Unchaind (6741046019) | 4.70 / 655 | 4.83 / 54,111 — #103 H&F | PRO 5,99 € to 39,99 € / $3.99 weekly to $39.99 | "Break free from temptation" (quit-porn app; took the place of QUITTR in search) — [FR](https://apps.apple.com/fr/app/id6741046019) · [US](https://apps.apple.com/us/app/id6741046019) |
| Umax (6471026798) | 4.50 / 3,247 | 4.56 / 51,844 | Not listed on the page I parsed (gap) | "Get your ratings" (AI face rating, looksmaxxing) — [FR](https://apps.apple.com/fr/app/id6471026798) · [US](https://apps.apple.com/us/app/id6471026798) |
| PSL – Looksmax & Ascend (6753061455) | 4.55 / 874 | 4.69 / 12,776 — #39 H&F | Yearly 22,99–34,99 € / $19.99–29.99; weekly $4.99; one-time face scan 5,99–9,99 € | "AI Face Scores & Routine" — [FR](https://apps.apple.com/fr/app/id6753061455) · [US](https://apps.apple.com/us/app/id6753061455) |
| GlowUp – Taille & Attractivité (6747723891) — French developer | 4.60 / 4,588 — #143 Forme et santé | 4.6 / ~2.2K (sold as "Grow — Height & Glow Up") | Weekly 5,99 €; yearly 22,99 € to 49,99 €; lifetime 29,99 € | "Taille, look, et scan visage" — [FR](https://apps.apple.com/fr/app/id6747723891) · [US](https://apps.apple.com/us/app/id6747723891) |
| Pixelio – Habit tracker RPG (6761470365) | 4.83 / 1,148 (released May 2026) | 4.5 / 19 | Monthly 7,99 €; annual 59,99 €; lifetime 19,99 € to 79,99 € | "Objectifs, routines et défis" — [FR](https://apps.apple.com/fr/app/id6761470365) · [US](https://apps.apple.com/us/app/id6761470365) |
| Winterarc – Défi 90 jours (6808932056) — French developer | 4.77 / 380 (released Sept 2026) | 4.0 / 3 | Pro annuel 17,99 € to 29,99 €; Pro mensuel 14,99 € | "Ta transformation en 90 jours" — [FR](https://apps.apple.com/fr/app/id6808932056) |
| Habit Tracker (InnerGrow) (1438388363) | 4.69 / 8,087 — #172 Productivité | 4.79 / 149,600 — #109 Productivity | Lifetime 9,99 € / $14.95; yearly 8,99 € / $7.99 | "Goal Tracker & ADHD Planner" — [FR](https://apps.apple.com/fr/app/id1438388363) · [US](https://apps.apple.com/us/app/id1438388363) |
| Daylio (1194023242) | 4.67 / 5,577 | 4.77 / 62,839 | Premium 4,99 € to 35,99 €; lifetime 59,99 € | Mood tracker and micro-journal — [FR](https://apps.apple.com/fr/app/id1194023242) · [US](https://apps.apple.com/us/app/id1194023242) |

Other verified names from the search results (first page for their keyword, 2026-12-08): Insight Timer 4.82 / 10,252 FR, 4.90 / 450,374 US; Structured 4.74 / 22,701 FR, 4.79 / 169,814 US; Forest 4.76 / 10,801 FR, 4.79 / 49,637 US; Streaks 4.72 / 822 FR, 4.81 / 27,360 US; Day One 4.69 / 2,877 FR, 4.83 / 119,274 US; Impulse brain training 4.58 / 59,777 FR, 4.75 / 854,274 US; Headway 4.28 / 4,386 FR, 4.64 / 117,425 US; ShutEye 4.58 / 38,156 FR, 4.76 / 350,704 US; Mind (French meditation) 4.70 / 9,353 FR; Cohérence Cardiaque (Maxime Tant) 4.62 / 9,410 FR; Respire (Stephane Garzino) 4.85 / 5,458 FR — source: App Store search via Treg/Litescrape, raw files `search_*.json`; app pages reachable at `https://apps.apple.com/fr/app/id<ID>`.

- **QUITTR is no longer on the App Store.** Searches for "quittr" in the FR and US storefronts on 2026-12-08 returned no app of that name (first results: "QUITTER-Quit Habit Tracker", Unchaind, I Am Sober). Third-party pages say it was removed from the App Store and Google Play in October 2026 and that no statement from the company was found — [getsever.com (a competitor, 2026-09/10)](https://getsever.com/best-apps-to-quit-porn), [quitpornblocker.com (competitor, 2026-10-08)](https://quitpornblocker.com/compare/quittr-alternatives). Before that, a co-founder told New York magazine (March 2026) it made more than $500,000 a month with 1.5 million downloads, as relayed by [ASOitis](https://asoitis.com/case-studies/quittr) (founder claim, unverified).

**B. Public revenue / traction estimates (who says what)**

- Finch: Sensor Tower public page shows "$1M–$10M" last-month worldwide iOS revenue and 100k–500k downloads — [Sensor Tower](https://app.sensortower.com/overview/1528595748?country=us). Other estimators: $738k/month ([Peekly, Dec 2026](https://peekly.app/apps/df1675bf-ef18-4afb-809f-c8d2659ea6e2)), $2M–$5M/month US ([Noctral, 6 Dec 2026](https://noctralspy.com/en/apps/finch)), $300k–$1.9M/month, "confidence low" ([AppCurrents, Oct 2026](https://appcurrents.com/apps/finch-self-care-pet-ios-1528595748)). The spread shows how loose these estimates are.
- Opal: more than $10M ARR and over 1 million daily active users after making the core product free (paid conversion deliberately lowered from 20% to 9%), with an 11-person team — [RevenueCat Sub Club podcast, 29 Apr 2026](https://www.revenuecat.com/blog/growth/kenneth-schlenker-sub-club-podcast-2026), [Speedinvest, 19 May 2025](https://www.speedinvest.com/blog/scaling-smart-how-opal-built-a-10m-arr-business-in-just-2-years).
- Brainrot: founder-reported $400K/month in Nov 2026, up from about $25–26K/month in Aug 2025, 2 co-founders, about 2M downloads — [Starter Story, 1 Nov 2026](https://www.starterstory.com/stories/how-i-built-it-400k-month-ios-app). Contradicted by an estimator at $62K–$100K/month — [Airbridge, 19 Oct 2026](https://www.airbridge.io/en/app-revenue/brainrot). Unrot: est. $40K/month — [Airbridge](https://www.airbridge.io/en/app-revenue/unrot).
- Umax: "almost US$5M in its first year" (to Dec 2024), revenue falling since; founder told Fortune in July 2024 about $500K/month (unverified); AppMagic measured $2M since release with $173k in Aug 2024 — [Aiolum, 13 Oct 2026](https://aiolum.com/story/umax), [AppMagic, 12 Sep 2024](https://appmagic.rocks/blog/tiktok-trends-non-gaming-apps). Looksmaxxing revenue peaks fast then decays.
- Tolan: $30M raised in Oct 2026 (USV, Khosla, Homebrew), valuation above $120M, about 250,000 monthly active users and 70 million conversations in a year — [TechCrunch, 19 Oct 2026](https://techcrunch.com/2026/10/19/tolan-snags-30m-for-its-ai-companion-that-helps-users-navigate-life), [USV](https://www.usv.com/writing/tolan). Estimated $303K/month — [Airbridge](https://www.airbridge.io/en/app-revenue/tolan).
- Rosebud: $6M seed led by Bessemer (June 2025); users had journaled 500 million words — [TechCrunch, 4 Jun 2025](https://techcrunch.com/2025/06/04/rosebud-lands-6m-to-scale-its-interactive-ai-journaling-app). About 7.5K paying customers in June 2025, implying $67K–$97K/month ("reported, not verified") — [Aiolum](https://aiolum.com/story/rosebud).
- Ash (Slingshot AI): $93M raised in total (a16z, Radical, Forerunner) — [STAT, 22 Jul 2025](https://www.statnews.com/2025/07/22/slingshot-new-investors-generative-ai-mental-health-therapy-chatbot-called-ash/).
- Liven: estimates between $100K and $900K/month depending on the source and date ($300K/month in Oct 2026, down from $599K in July 2026) — [Airbridge, 19 Oct 2026](https://www.airbridge.io/en/app-revenue/liven), [Sensor Tower: $100K–$500K](https://app.sensortower.com/overview/6450840109?country=US).
- Lock In – Reset Your Life: Sensor Tower "$100K–$500K" last month, 5k–50k downloads — [Sensor Tower](https://app.sensortower.com/overview/6746586837?country=US); $480K/month per [App Store Tracker](https://www.appstoretracker.com/app/lock-in-reset-your-life-6746586837); $100K–$180K per Adapty/ScreensDesign. Wide disagreement.
- Headspace: about $140M estimated 2025 revenue and about 2 million subscribers — [Business of Apps](https://www.businessofapps.com/data/headspace-statistics); est. $2M/month through the stores — [Airbridge, Oct 2026](https://www.airbridge.io/en/app-revenue/headspace).
- Calm: estimated $210M in 2025, down 24% on the year before, about 3.5M subscribers; wellness apps as a whole made $848M in 2025, down 6.2% — [Business of Apps – Calm](https://www.businessofapps.com/data/calm-statistics), [Business of Apps – wellness market](https://www.businessofapps.com/data/wellness-app-market). (Another site quotes $596M revenue for 2024 — [getperspective.ai](https://getperspective.ai/blog/calm-ai-strategy-mental-health-app-conversational-onboarding-2026); the two figures conflict and Calm does not publish its revenue.)
- Petit BamBou: revenue "in a range of 5 to 10 million euros", profitable since creation, never raised funds, more than 12 million users of which about 7.5 million in France — [Le Journal des Entreprises, 30 Mar 2026](https://www.lejournaldesentreprises.com/article/la-rse-chez-petit-bambou-se-mesure-aux-actions-pas-aux-labels-2139801); 12.5 million users, launched a new anti-sedentary app in Oct 2026 — [La Gazette France, 23 Oct 2026](https://www.lagazettefrance.fr/article/petit-bambou-lance-une-nouvelle-application-pour-lutter-contre-la-sedentarite).
- Fabulous: estimates from $70K/month (US iPhone) to $200K–$500K/month US — [ProvenStartups](https://provenstartups.com/projects/fabulous-guided-routine-app), [Noctral](https://noctralspy.com/en/apps/fabulous). Low reliability.
- Market size: published estimates for the same category and year differ up to 19-fold; Sensor Tower observed $4.5 billion of actual in-app purchases across all health and fitness apps in 2025 — [Meadow, 10 Sep 2026](https://www.growyourmeadow.com/data/wellness-industry-statistics).

### Inferences
- Three business shapes coexist: (1) content libraries with 60–100 €/year plans (Calm, Headspace, Petit BamBou, Waking Up at 180 €); (2) utilities at 15–35 €/year or lifetime (one sec, Jomo, Habit Tracker, Atoms, Athlytic); (3) "transformation" apps with weekly plans at 5–9 € and yearly at 20–100 € (Liven, Brainrot, GlowUp, Umax-type, Lock In). The third group is where the worst billing complaints are (see question 3).
- The two fastest recent climbers on a small team are a screen-time app with a strong visual metaphor (Brainrot) and a companion with a character (Tolan); Finch shows the same thing at scale. A lovable or striking central object beats a list of features.
- Being absent or weak in French is common among US leaders: Finch (5,046 FR ratings against 783,683 US), Tolan (90 against 195,902), Rosebud (38 against 3,426), Ash (not in the store).

### Gaps
- No verified revenue for Stoic, Reflectly, How We Feel (non-profit), Balance, Waking Up, Endel, Atoms, RISE, one sec, Jomo, Me+, MindDay, Pixelio, GlowUp (FR): no public figure found in the searches I ran.
- Umax's in-app prices did not appear in the page I parsed; I did not re-check.
- Which listed price is weekly/monthly/yearly is not always stated by the App Store listing; the paywall itself was not opened.
- QUITTR's removal is reported only by competitor blogs; I found no statement from the company or from Apple.
- Download numbers per country (France specifically) are not public; French traction is inferred from rating counts.

---

## 2. Which apps combine body + mind in one product, and do users value the combination or find it unfocused?

### Takeaway
The combinations that work are anchored on one measured loop (sleep → recovery → effort) and add the mind as *stress, journal and coach chat* on top of the same data: Oura, WHOOP, Bevel, Welltory, Gentler Streak. Users praise "everything in one place" when the app explains their own data; they turn hostile when features pile up as pop-ups, upsells or AI they cannot switch off. "All-in-one glow-up / life reset" apps exist and sell, but their low ratings are about pricing tricks rather than about the mix itself.

### Cited Findings

| App (id) | FR store | US store | Prices listed | Body + mind content |
|---|---|---|---|---|
| Oura (1043837948) | 4.75 / 1,908 | 4.86 / 333,087 — **#1 Health & Fitness** | Membership sold outside the listing | Sleep, readiness, activity, daytime stress, resilience, Cumulative Stress, AI "Advisor" — [FR](https://apps.apple.com/fr/app/id1043837948) · [US](https://apps.apple.com/us/app/id1043837948) |
| WHOOP (933944389) | 4.76 / 4,621 — #95 | 4.81 / 101,310 — #67 | Membership sold outside the listing | Sleep, recovery, strain, stress monitor, Journal, WHOOP Coach (AI), Healthspan, Advanced Labs — [FR](https://apps.apple.com/fr/app/id933944389) · [US](https://apps.apple.com/us/app/id933944389) |
| Bevel: AI Health Coach (6456176249) | 4.81 / 4,361 — #69 | 4.85 / 18,688 — #59 | Pro 17,99 € monthly / 99,99 € annual ($14.99 / $99.99) + AI credit packs 5,99 € to 59,99 € | Works without its own hardware (Apple Watch, Garmin, Oura…): strain, recovery, sleep, stress & energy, nutrition, journal, "Bevel Intelligence" chat — [FR](https://apps.apple.com/fr/app/id6456176249) · [US](https://apps.apple.com/us/app/id6456176249) |
| Welltory (1074367771) | 4.38 / 1,410 | 4.74 / 136,131 — #154 | "AI health coach for 365 days" 99,99 € / $99.99; lifetime 349,99 € / $299.99 | HRV-based stress and energy — [FR](https://apps.apple.com/fr/app/id1074367771) · [US](https://apps.apple.com/us/app/id1074367771) |
| Ultrahuman (1491286709) | 4.52 / 252 | 4.51 / 7,989 | Add-ons 2,90 € to 99,99 € | Ring: sleep, movement, stress rhythm, plus paid "PowerPlugs" — [FR](https://apps.apple.com/fr/app/id1491286709) · [US](https://apps.apple.com/us/app/id1491286709) |
| Gentler Streak (1576857102) | 4.62 / 351 | 4.71 / 8,932 | Monthly 8,99 € / $8.99; yearly $39.99; lifetime 54,99–89,99 € | Workout tracker that values rest; wellbeing check-ins; "100% Privacy On-device" on its screenshots — [FR](https://apps.apple.com/fr/app/id1576857102) · [US](https://apps.apple.com/us/app/id1576857102) |
| Athlytic (1543571755) | 4.58 / 532 | 4.79 / 11,375 | 5,99 € monthly / 31,99 € yearly | Recovery/HRV coach for Apple Watch — [FR](https://apps.apple.com/fr/app/id1543571755) · [US](https://apps.apple.com/us/app/id1543571755) |
| BetterMe Well-Being Coach (1264546236) | 4.47 / 55,426 — #68 | 4.67 / 715,435 — #43 | 7,99 € to 32,99 € (many plans) | Workouts + meal plans + (separate) mental health app — [FR](https://apps.apple.com/fr/app/id1264546236) · [US](https://apps.apple.com/us/app/id1264546236) |
| Centr (1382530817) | 4.78 / 467 | 4.76 / 21,468 | 24,99 € monthly; 103,99 € 12 months | Train, eat, mind (Chris Hemsworth) — [FR](https://apps.apple.com/fr/app/id1382530817) · [US](https://apps.apple.com/us/app/id1382530817) |
| ALO Wellness Club, ex-Alo Moves (601617403) | 4.89 / 1,347 | 4.90 / 35,356 | Class packs 22,99 € to 59,99 € | Yoga, strength, pilates + "Mindfulness" and "Wellness" sections (meditation, sound baths, breathwork) — [FR](https://apps.apple.com/fr/app/id601617403) · [US](https://apps.apple.com/us/app/id601617403) |
| Lock In – Reset Your Life (6746586837) | 4.70 / 46 | 4.75 / 27,826 | See table in question 1 | Habits, discipline, "life as a video game" all-in-one |
| Version 2.0: Upgrade ton corps (6807027760) | 4.33 / 6 (released Nov 2026) | 5.0 / 1 | Annual 29,99–34,99 €; "V2 Pro annuel (offre)" 22,99 €; monthly 9,99 €; weekly 6,99 € | "Programme sur mesure, coach IA"; body version numbers (V1.5 → 2.0), recovery/effort rings, "Coach 2.0" chat — [FR](https://apps.apple.com/fr/app/id6807027760) · [US](https://apps.apple.com/us/app/id6807027760) |

- Company-level proof that the body+mind wearable model is the largest: WHOOP reports over 2.5 million members and a $1.1B bookings run rate exiting 2025, $575M Series G at $10.1B valuation — [WHOOP press release, 31 Mar 2026](https://www.whoop.com/us/en/press-center/whoop-announces-series-g-funding). Oura's IPO filing reports $1,214.5M revenue for the nine months to 30 June 2026, of which $240.5M membership, and about 5.0 million paid members — [CrowdfundedWealth summary of the S-1/A, 30 Nov 2026](https://www.crowdfundedwealth.com/articles/oura-ipo-s-1-ring-maker-revenue-membership-samsung-itc-what-the-filing-shows-2026), [Inside SEC, 22 Oct 2026](https://inside-sec.com/en/oura-sec-analysis-en).
- Bevel (no hardware): $10M Series A from General Catalyst — [TechCrunch, 30 Oct 2025](https://techcrunch.com/2025/10/30/bevel-raises-10m-series-a-from-general-catalyst-for-its-ai-health-companion); its site claims "over 2.5 million members" — [bevel.health](https://www.bevel.health/); estimated about $0.8M–$1M per month — [Peekly, Dec 2026](https://peekly.app/apps/2b561828-cfe0-4dab-a060-7698e32bfe63), [Airbridge, Oct 2026](https://www.airbridge.io/en/app-revenue/bevel), [Sensor Tower: $500K–$1M](https://app.sensortower.com/overview/6456176249?country=US).
- Oura Advisor (AI) launched 31 March 2025 and was widened in the Nov 2025 redesign to read sleep trends, activity changes and meals — [Oura blog, 31 Mar 2025](https://ouraring.com/blog/oura-advisor), [Oura blog, 5 Nov 2025](https://ouraring.com/blog/new-app-design).
- WHOOP in 2025: "ask questions anywhere in the app", Day in Review summaries, home redesign "everything in one view", Advanced Labs (blood tests linked to wearable data) — [WHOOP, 15 Dec 2025](https://www.whoop.com/thelocker/everything-whoop-launched-in-2025); Advanced Labs opened to non-members on 18 Aug 2026 — [WHOOP press](https://www.whoop.com/us/en/press-center/whoop-makes-advanced-labs-available-without-a-wearable-membership).

Review evidence (App Store, pulled 2026-12-08):
- Users who value the combination — Bevel US, 5★, 29 Jan 2026 (review id 13687212395): "It truly has everything I need in one place: workouts, health guidance, structure — all of it. What really sets this app apart is the AI." — [Bevel US reviews](https://apps.apple.com/us/app/id6456176249?see-all=reviews). Bevel FR, 5★, 27 Aug 2026 (id 14478084988): "Enfin une application qui donne du sens à mes données de santé… Je peux suivre plus facilement mon alimentation, observer l'impact réel de mes activités physiques, de mon so[mmeil]…" — [Bevel FR reviews](https://apps.apple.com/fr/app/id6456176249?see-all=reviews). Bevel FR, 5★, 15 Jan 2026 (id 13635567501): "Étant geek j'ai l'impression d'être un sims en réalité augmentée. Les scores les conseils (cheat code) sont clairement une bonne façon de s'améliorer".
- Users who find it bloated — WHOOP US, 1★, 5 Dec 2026 (id 14872871505), titled "A Bloated, Ad-Filled Nightmare": "Constant popups from a worthless AI Coach… that can't be disabled or hidden in any way and covers up the actual health data". WHOOP US, 3★, 5 Dec 2026 (id 14875342183): "The AI are a waste of time and annoying. The app is loaded with useless features and upsales." WHOOP US, 3★, 9 Aug 2026 (id 14405356198): "The piling on of AI 'features' that I can't turn off or opt out of is already irritating". WHOOP FR, 1★, 22 Sep 2026 (id 14581871046): "Too much information that is unexplained. Too many metrics. An AI assistant that gives inaccurate answers…" — [WHOOP US reviews](https://apps.apple.com/us/app/id933944389?see-all=reviews), [WHOOP FR reviews](https://apps.apple.com/fr/app/id933944389?see-all=reviews).
- Users asking for *more* interpretation — Oura FR, 4★, 30 Jan 2026 (id 13694508741), "Il manque de l'IA": "les données sont trop brutes, de l'intelligence artificielle pour expliquer nos métriques et les améliorer serait parfait." Oura FR, 3★, 4 Nov 2026 (id 14749943671): "Un suivi de grande qualité, mais l'IA reste trop limitée". Oura FR, 3★, 15 Nov 2026 (id 14795600925): "les informations données sont parfois incompréhensibles. De grands paragraphes qui ne veulent rien dire." — [Oura FR reviews](https://apps.apple.com/fr/app/id1043837948?see-all=reviews).
- Fabulous (habits + mind + body routines) US, 1★, 3 Dec 2026 (id 14867819730): "the experience of trying to use it was overwhelming, too many moving parts instead of just clear structure"; 1★, 6 Dec 2026 (id 14879903644): "AI slop 'art,' distracting and cluttered design" — [Fabulous US reviews](https://apps.apple.com/us/app/id1203637303?see-all=reviews).
- Lock In US, 1★, 17 Aug 2025 (id 13026186823): "the app preys on depressed/unmotivated people, and has a monthly plan of $18/month or a yearly plan that's $30... but if you decline them then the yearly plan will immediately go down to $20, then $15" — [Lock In US reviews](https://apps.apple.com/us/app/id6746586837?see-all=reviews). In my sample of 49 US reviews, 21 are 1–3★ and 14 of those mention price/paywall.
- French-language friction in the wearable apps: in low-star FR reviews, language/translation is mentioned in 6 of 19 (Ultrahuman), 6 of 18 (Oura), 6 of 15 (Welltory), 5 of 22 (WHOOP). Example WHOOP FR, 2★, 16 Nov 2026 (id 14797180577): "pas de prise en compte des infos données (journal), questions mal posées, traduction en français erronée, conseils infantilisants". Oura FR, 1★, 24 Sep 2026 (id 14587943591): "Aucun service client en France… chat (anglais seulement)".

### Inferences
- The combination is valued when the mind part is *derived from the body data* (stress, energy, "why do I feel like this") and delivered as one daily verdict; it is rejected when it is a second product bolted on (pop-up coach, add-on apps, upsells).
- Bevel is the most relevant reference for a hardware-free app: one annual plan near 100 €, AI sold partly as credits, 4,361 French ratings at 4.81 with a French interface, i.e. about as many French ratings as WHOOP.
- Apps that pitch "upgrade your whole life" (Lock In, Liven, Fabulous) have the largest share of 1-star reviews in my samples; the damage comes from the paywall mechanics more than from the breadth.
- No app in this list mixes a real training programme with journaling/discipline *and* keeps a premium calm look; wearables do the data side, "lock in" apps do the discipline side with a gamer look.

### Gaps
- No quantitative retention data comparing combined and focused apps; my web search on that question returned no usable study.
- WHOOP and Oura membership prices in France were not collected (sold on their sites, not as IAP).
- Samples are about 50 reviews per app and storefront; they show themes, not proportions of the full user base.

---

## 3. What do users complain about most in AI mental / coach apps?

### Takeaway
Money comes first by a wide margin (price, paywall right after a long personal quiz, renewals people did not expect), then bugs, then — specifically for AI — answers that are generic, forgetful or reworded questions, new usage caps on paid plans, and safety lapses in crisis moments. Privacy is raised less often than expected in app reviews; it shows up more around wearables and in press coverage than in the reviews of chat-based apps.

### Cited Findings
- Keyword count on low-star (1–3★) reviews from 16 AI coach / mental / wearable apps (Liven, Rosebud, Stoic, Tolan, Ash, Wysa, Hapday, MindDay, Headspace, Reflectly, Fabulous, Bevel, Welltory, WHOOP, Oura, Ultrahuman), App Store, 2026-12-08:
  - **FR store, 190 low-star reviews:** price/paywall 47%, billing/"arnaque"/refund 26%, bugs/sync 18%, language/French translation 17%, privacy/data 8%, "too much" 5%, notifications 5%, AI criticised 4%, generic/repetitive AI 1%.
  - **US store, 304 low-star reviews:** price/paywall 42%, billing/scam 24%, privacy/data 14%, bugs/sync 14%, generic/repetitive AI 9%, "too much" 6%, notifications 6%.
  - Source: App Store reviews of each app (e.g. [Liven FR](https://apps.apple.com/fr/app/id6450840109?see-all=reviews), [Rosebud US](https://apps.apple.com/us/app/id6451135127?see-all=reviews)); computed by `scripts/md_rev_themes.py`. Caveat: the "privacy/data" keyword also catches "my data is inaccurate" in wearable reviews, so 14% overstates true privacy worry.
- Billing — Liven FR: 25 of 50 sampled reviews are 1–3★ and 20 of those 25 mention unexpected charges or refunds. Examples: 1★, 20 June 2025 (id 12796313062): "Vous pensez que vous vous abonnez pour un test et au final vous découvrez que vous êtes prélevés de 70 Eur sans en avoir été averti"; 1★, 6 Dec 2026 (id 14880843869): "Je viens d'être prélevé de 50 balles 12 mois plus tard… pas un mail"; 3★, 15 Apr 2026 (id 13959960685): "L'app est bien, le tarif est vicieux" — [Liven FR reviews](https://apps.apple.com/fr/app/id6450840109?see-all=reviews). Liven's FR rating is 4.04, the lowest of the mind apps in the table.
- Paywall after a personal quiz — Hapday FR, 1★, 28 Aug 2025 (id 13068769889): "on nous demande la carte bancaire DIRECT… C'est bien dommage pour toutes les informations qu'ils prennent de nous dans les débuts, j'ai dû remplir un long questionnaire très personnel !!" — [Hapday FR reviews](https://apps.apple.com/fr/app/id1498572982?see-all=reviews). Liven US, 1★, 5 Apr 2024 (id 11125518844): "the quiz dumps you into a paywall".
- Generic / forgetful AI:
  - Rosebud FR, 3★, 8 Sep 2026 (id 14524764263): "depuis la dernière mise à jour, les réponses sont génériques, plus d'échanges fluides. Juste questions posées par une machine." Rosebud US, 3★, 6 Nov 2026 (id 14757661231): "it tends to just fall back to summarizing what you said and asking very generic questions" — [Rosebud reviews](https://apps.apple.com/us/app/id6451135127?see-all=reviews).
  - Stoic FR, 1★, 21 Oct 2025 (id 13296201445): "Les réponses sont nullissimes… Une simple reformulation sous forme de question. Même chat GPT fait 1000x mieux." Stoic US, 3★, 27 Jan 2025 (id 12235172435): "the AI became repetitive and has a short memory" — [Stoic reviews](https://apps.apple.com/fr/app/id1312926037?see-all=reviews).
  - Liven US, 1★, 19 Nov 2026 (id 14807021395): "the ai is just a chatgpt. You can use the same by training ChatGPT to be your ai coach."
  - Ash US, 3★, 26 Jul 2026 (id 14348507671): "the months of history have seemed to disappear. I find myself getting generic responses"; 1★, 1 Dec 2026 (id 14858407469): "Forgets you, misquotes you" — [Ash US reviews](https://apps.apple.com/us/app/id6474862947?see-all=reviews).
  - Wysa US, 1★, 2 Jul 2025 (id 12841518560): "nothing more than a collection of pre-scripted, generic responses repeated over and over".
  - WHOOP FR, 4★, 23 Aug 2026 (id 14462168846): "L'IA n'a pas de mémoire et est très limitée". Bevel US, 1★, 28 Jun 2026 (id 14237316766): "The AI is useless".
- Usage caps on paid AI: Rosebud US, 2★, 25 Jun 2026 (id 14222808375): "I have used up all of my words on rosebud for the month in 2 weeks! I paid $150 for an annual subscription"; Stoic FR, 3★, 22 Jan 2026 (id 13661558459): "Au bout de 15 jours d'utilisation dans le mois, il n'a plus la possibilité de dialoguer avec l'IA". Bevel sells AI credit packs on top of Pro (5,99 € to 59,99 €) — [Bevel FR page](https://apps.apple.com/fr/app/id6456176249).
- Safety and tone: Rosebud US, 1★, 5 Dec 2026 (id 14875162569), "Unsafe app": when the user mentioned suicidal thoughts "it kept asking what keeps me from doing that in a way that almost sounded like it was encouraging it". Hapday FR, 1★, 17 Jan 2025 (id 12194603941): "Je me suis faite « roastée » sans aucune raison par le chat… (en anglais, je ne sais pas pourquoi)". Liven US, 1★, 20 Jun 2025 (id 12797822990): "Harmful AI could cause a real issue to a desperate person… it ignores your messages and talks in circles."
- Price of AI support: Ash US, 1★, 24 Nov 2026 (id 14828623129): "$200 bucks ya right!!! Overly charging for AI mental is a joke!".
- Counter-example with almost no complaints: Finch (FR sample: 1 low-star of 48; US: 2 of 50) and MindDay FR (3 of 49) and Pixelio FR (0 of 50) — [Finch](https://apps.apple.com/us/app/id1528595748?see-all=reviews), [MindDay](https://apps.apple.com/fr/app/id1611158928?see-all=reviews), [Pixelio](https://apps.apple.com/fr/app/id6761470365?see-all=reviews).
- Privacy as a selling point rather than a complaint: Gentler Streak prints "100% Privacy On-device" on its second App Store screenshot; Stoic's screenshot says "Private & Secure Tools"; Ash's subtitle is "Talk through it, privately." — [Gentler Streak US](https://apps.apple.com/us/app/id1576857102), [Stoic US](https://apps.apple.com/us/app/id1312926037), [Ash US](https://apps.apple.com/us/app/id6474862947).

### Inferences
- For a French launch, three cheap protections against the dominant complaints: show the price before the long questionnaire, send a reminder before renewal, and make cancelling obvious. These alone would avoid what sinks Liven and Hapday in France.
- An AI coach is judged on memory and specificity. Reviews reward AI that reads the user's own data (Bevel, WHOOP positive reviews) and punish AI that rephrases. Tying every coach message to a concrete number from the user's week is the visible proof of "not generic".
- Do not cap a paid coach silently; if there is a cap, say it on the paywall.
- Any free-text coach needs a clear crisis path (a mental-health line, a refusal to play therapist). The "roast" tone that works on TikTok is risky inside a wellbeing chat.
- Notification fatigue exists (5–6% of low-star reviews) but is a minor theme compared with money.

### Gaps
- Keyword counts are approximate; I did not hand-label the 494 low-star reviews.
- Only two review pages per app/storefront were pulled; older or less visible complaints are not covered.
- I did not find, in the searches run, a dated consumer survey quantifying privacy worry for AI mental-health apps; the press side of that question remains unsourced here.

---

## 4. Which sub-niche shows demand with weak competition, especially in French?

### Takeaway
In French, meditation, screen time and breathing are already well served. The thin spots are (a) an AI coach / AI journal that is natively French and trustworthy, (b) the "discipline / lock-in / life as a game" trend, where demand is visible but the French apps are weeks-old solo projects, and (c) a hardware-free body+mind coach with a calm premium look, where Bevel is the only strong localised player.

### Cited Findings
(App Store search, FR storefront, first results per keyword, 2026-12-08 — Treg/Litescrape; ratings in brackets)
- "méditation": Petit BamBou (167,868), Insight Timer (10,252), Calm (55,126), Headspace (21,546), Mind (9,353) → saturated, with a dominant French leader — [Petit BamBou](https://apps.apple.com/fr/app/id941222646).
- "temps d'écran": Opal (14,187), Jomo (1,839), one sec (5,836), ScreenZen (2,490) → served — [Opal FR](https://apps.apple.com/fr/app/id1497465230).
- "respiration cohérence cardiaque": Cohérence Cardiaque (9,410), Respire (5,458), RespiRelax+ (920) → served by small French apps.
- "coach de vie IA": the first results are a weight-loss app (Simple, 11,477) and Google Health; the dedicated apps are tiny — "I'm Miri - Coach de vie IA" (0 ratings), "PrimeAI : Coach de vie IA" (1), "Macaron IA" (999). "AI life coach" in FR returns Hapday (846, 4.64) and Liven (6,398, 4.04) — both with heavy billing/bug complaints (question 3).
- "journal intime IA": Covelane (2 ratings), Dottie (1), "Journal Intime IA & Chatbot" (0), Lightly (376), Daylio (5,577, not AI-first); Rosebud has 38 FR ratings, Mindsera 3.
- "stoïcisme": stoic. (3,831) then apps with 9, 1, 8 and 23 ratings.
- "coach mental": Fokkus, coach mental du sport (25 ratings, released June 2026), Kairn (35), 7Mind (2,352), YouPrep (15), Hapday (846).
- "psy IA": LuluCare (56), Noah (15), OpenSynaps (18); Ash is not available in France.
- "confiance en soi": apps with 16, 23 and 809 ratings.
- "level up life RPG habit" / "habit tracker RPG": Pixelio (1,148 ratings since May 2026, 4.83), then Life Rank (38, Aug 2026), MyLeveling (12, July 2026), Game Changer : ta vie en RPG (4, Nov 2026), Level Up: Ascension (15, Aug 2026), Levelite (2), GameLife (102) — [Pixelio](https://apps.apple.com/fr/app/id6761470365).
- "lock in winter arc": Winterarc – Défi 90 jours (380 ratings since Sept 2026, 4.77, French developer), others with 0–11 ratings — [Winterarc](https://apps.apple.com/fr/app/id6808932056). Lock In – Reset Your Life has 46 FR ratings against 27,826 in the US.
- "glow up": GlowUp – Taille & Attractivité, by a French individual developer, 4,588 FR ratings and #143 in Forme et santé; in its FR review sample 23 of 37 are 1–3★ (21 one-star), 13 of them about price/paywall — [GlowUp FR](https://apps.apple.com/fr/app/id6747723891).
- "discipline tracker" FR: Pattrn (28), Disciplined (103), Habit Tracker InnerGrow (8,087).
- Body+mind in French: Bevel 4,361 ratings at 4.81 and ranked #69; Athlytic 532; Gentler Streak 351; Welltory 1,410 at 4.38 (not in French per store metadata, language complaints).
- French incumbents show French users pay for local, sober products: Petit BamBou (5–10 M€ revenue, profitable, no fundraising) — [Le Journal des Entreprises, 30 Mar 2026](https://www.lejournaldesentreprises.com/article/la-rse-chez-petit-bambou-se-mesure-aux-actions-pas-aux-labels-2139801); MindDay (French, 5,408 ratings, #44 Forme et santé) — [MindDay](https://apps.apple.com/fr/app/id1611158928).

### Inferences
- Demand signal + weak French supply is clearest for the **"discipline / reset / glow-up as progression"** theme: a US app at 27,826 ratings has 46 in France, while two French solo apps launched in the last 3–7 months already collected 380 and 1,148 ratings, and a French "glow up" app sits at 4,588 ratings despite a majority of angry reviews in the sample. People are downloading; quality and trust are low.
- The **French AI coach/journal** slot is open on quality: the visible players are either foreign and badly rated on billing (Liven 4.04), buggy (Hapday FR), or have under 100 ratings.
- A body+mind product that speaks French natively, explains its coach's answers with the user's own numbers, and bills cleanly would be compared mainly with Bevel (99,99 €/year) on the premium side and with the 20–35 €/year "lock in" apps on the low side.
- The RPG-habit niche in French is becoming crowded with very small apps (at least six launched in 2026); a pixel-art look is already taken by Pixelio. Differentiation there has to come from design maturity and from the body data, not from "levels" alone.

### Gaps
- Search volume per French keyword (how many people type "coach mental" or "glow up") was not measured; rating counts are a proxy for downloads, not demand.
- The "routine matinale" FR search returned an error and was not retried.
- No French download or revenue estimate for Pixelio, Winterarc, GlowUp or MindDay.

---

## 5. What visual traits define the current premium wellness look? (per reference app)

### Takeaway
The premium look in late 2026 is a quiet neutral canvas (either warm off-white or soft charcoal, rarely pure black), one accent family at a time, large calm type with real hierarchy, nature or soft-gradient imagery, rounded shapes, and data shown as rings and smooth curves with a plain-language sentence next to each number. Oura and Bevel are the clearest models; WHOOP and Ladder show the "performance" end; Headspace, Finch, Tolan and Gentler Streak show how character illustration carries warmth.

### Cited Findings
(Colour values below are **official** where a guideline is cited; otherwise **approximate, sampled from the publisher's own App Store screenshots** on 2026-12-08, with the share of pixels across the first 5–6 screenshots. Descriptions of layout come from direct viewing of those screenshots.)

- **Oura** (redesign rolled out Nov 2025). Three tabs: Today ("one big thing"), Vitals, My Health; "the new design system uses color to signal your body's different states according to your biometrics" — [Oura blog, 5 Nov 2025](https://ouraring.com/blog/new-app-design). Press: the iOS version uses Liquid Glass elements on the three core tabs and "the fonts, colors, and distribution of cards have also been rethought" — [Wareable, 21 Oct 2025](https://www.wareable.com/wearable-tech/oura-cumulative-stress-cycle-insights-advisor-update-rollout-app-redesign); the screens "lose the card-style layout for a more open style" — [Android Police, 20 Oct 2025](https://www.androidpolice.com/oura-redesigned-app-brings-new-health-tracking-powers). Agency case study: "abstract at-a-glance indicators use simple rings, bars, and color cues", then focused metrics, then "precise exploratory views"; "unified semantic color system"; experience described as "lighter, faster, and more grounded" — [Instrument](https://www.instrument.com/work/oura-app). Seen on screenshots: soft charcoal background, full-bleed mountain photograph behind the Readiness arc, a **serif** display face for the human sentence ("Go get 'em!", "Rising heart health, with a dip in stress management", "Your cardiovascular age is below your actual age.") paired with a light grotesque sans for labels, small-caps status words ("THRIVING", "NEEDS CARE"), glass-like floating tab bar, thin arcs and soft-edged curves. Approximate sampled colours: #000000 42%, #19191E 16%, #222326 14%, #33454F 8%, #2E3135 7%, #5F707B 6% — [Oura US page](https://apps.apple.com/us/app/id1043837948).
- **WHOOP** — official [Brand & Design Guidelines PDF for developers (file dated 4 July 2023)](https://developer.whoop.com/assets/files/WHOOP%20-%20Brand%20&%20Design%20Guidelines-bdea3554e94b4ea09e68695b1e8dc8e7.pdf), linked from [developer.whoop.com design guidelines](https://developer.whoop.com/docs/developing/design-guidelines): Black #000000, White #FFFFFF, **Teal #00F19F** ("used for call to actions, highlights, positive evaluations, and Sleep"), **Strain #0093E7**, Recovery Blue #67AEE6, High Recovery #16EC06 (100–67%), Medium Recovery #FFDE00 (66–34%), Low Recovery #FF0026 (33–0%), Sleep #7BA1BB, Background gradient #283339 → #101518. Type: "Prefer to use Proxima Nova for words", "Prefer to use DINPro for numbers"; headlines in bold, uppercase, 10% letter spacing. 2025 redesign: single scrolling home with Sleep, Recovery and Strain as three rings, My Day / My Plan / My Dashboard, separate Health tab — [WHOOP, "the all-new home screen"](https://www.whoop.com/thelocker/the-all-new-whoop-home-screen), [WHOOP, 15 Dec 2025](https://www.whoop.com/thelocker/everything-whoop-launched-in-2025). Seen on screenshots: blue-grey charcoal gradient (not black), thick single-colour rings with a big bold number inside, uppercase tracked labels, coach note in a bordered box. Approximate sampled colours: #11171A, #2A3941, #252C32, #1E282F (each 12–14%).
- **Bevel**. Seen on screenshots: white and very pale blue/peach washes, sky-and-clouds photograph as hero, three thin rings (orange Strain, green Recovery, violet Sleep), rounded white cards with soft shadows, coloured keyword in each caption ("Strain" in orange, "Recovery" in green), a small friendly "ghost" mascot for Bevel Intelligence. Approximate sampled colours: #FFFFFF 17%, #232123 14% (text/dark screen), #72B1CA 14% (sky blue), #EEF2FB 11%, #E6EBEB 10%, #FAF8F7 9% — [Bevel US page](https://apps.apple.com/us/app/id6456176249).
- **Gentler Streak**. Screenshots show the mascot (orange character), big rounded bold sans headlines with one orange phrase, a green "Activity Path" band, a warm orange glow behind the step count, and a dark-plum sleep screen; the listing itself displays "App of the Year & Apple Design Awards Winner", "Editors' Choice", "100% Privacy On-device". Approximate sampled colours: #FFFFFF 29%, #221020 14% (dark plum), #E1DEDE 11%, #7BB9B3 10% (soft teal), #8E6B5D 9%, #E1C09E 7% (sand) — [Gentler Streak US page](https://apps.apple.com/us/app/id1576857102).
- **Headspace** — official [Headspace Brand Guidelines, Color (updated September 2024)](https://live.standards.site/headspace/color): primary Orange 200 **#FF7300**, Warm Grey 700 **#2D2C2B** ("used as the 'black' text color"), White #FFFFFF; secondary Yellow 200 #FFCE00, Blue 200 #0061EF, Green 200 #01A652, Pink 200 #FFA1CC, Purple 200 #9E65C6, Warm Grey 100 **#F9F4F2**; warm grey scale #E2DED9, #C6C1B9, #A8A5A0, #63605D, #44423F, #141313; sleep-only Indigo #5431A5 / #3B197F / #281466 / #1A0C54 and "Winkle" #727CE5 / #6666CC / #524AA5. Rules quoted: "Orange is our most-recognizable brand color… Use orange freely, supported by white and dark grey"; accent colours "Use these colors sparingly to avoid diluting the focus and recognition of our brand." Typography: custom "Headspace Aperçu" made with Colophon Foundry, "Playful letterforms take on a friendlier feel that alludes to the curve of our iconic smile" — [Headspace Brand Guidelines, Typography](https://live.standards.site/headspace/typography); rebrand by Italic Studio — [ITAL/C, 18 Sep 2024](https://italic-studio.com/projects/headspace-rebrand). Seen on screenshots: flat yellow/orange fields, flat character illustration, short two-tone captions ("Stress less").
- **Calm**. Third-party brand libraries record Cloud Burst #1B2250 and Havelock Blue #6282E3 — [Brandfetch](https://brandfetch.com/calm.com), [Mobbin colours](https://mobbin.com/colors/brand/calm-com) (not an official guideline; treat as approximate). Seen on screenshots: full-bleed blue-to-violet sky gradient with mountain photo, handwritten white logo, light thin sans captions, laurel badges, celebrity photography. Approximate sampled colours: #33528C 19%, #4CA7EB 13%, #5EB7F1 12%, #252043 11%, #6D7FB6 11%, #8FCDF8 9% — [Calm US page](https://apps.apple.com/us/app/id571800810). Designer's description: nature used "as a trigger… through immersive imagery and abstract color landscapes", "organic gradients" — [André Coelho, Calm identity](https://www.andrecoelho.me/work/calm).
- **Endel**. Approximate sampled colours: near-black #010101/#000000 (≈60%), dusty rose-brown #795557 16%, #2F181F 17%, deep violet #37005C 5% — monochrome with slow generative gradients — [Endel US page](https://apps.apple.com/us/app/id1346247457).
- **stoic.** Seen on screenshots: strictly black and white with light grey ground, geometric rounded sans in heavy weight, lowercase greetings ("good morning."), solid black pictograms (lightbulb, moon, balloon), rounded-square tiles, one muted blue line chart as the only colour. Approximate sampled colours: #F1F2F4 38%, #080809 13%, #ECEDEF 12%, #FAFAFB 11%, #D8D8DA 10%, #656668 8% — [stoic. US page](https://apps.apple.com/us/app/id1312926037).
- **RISE**. Seen on screenshots: violet-to-orange "sunrise" gradient, dark app screens, one big number ("6.3 hrs Sleep debt"), a smooth energy curve with "Peak" and "Dip" tags, wide friendly sans with bold keywords. Approximate sampled colours: #222229 19%, #200B45 16%, #501AA2 12%, #B64E7D 8%, #452179 7% — [RISE US page](https://apps.apple.com/us/app/id1453884781).
- **ALO Wellness Club (ex-Alo Moves)**. Seen on screenshots: white and pale lavender ground, editorial lifestyle photography in warm skin and earth tones, thin uppercase sans, sharp rectangular outline buttons and black "NEXT" bar — a fashion-magazine layout. Approximate sampled colours: #F0F2FE 25%, #FFFFFF 24%, #D8D7DD 16%, #7D6D63 15% (warm taupe from photos) — [ALO US page](https://apps.apple.com/us/app/id601617403).
- **Ladder**. Seen on screenshots: black UI, white marketing ground, **volt yellow** accent on buttons and checkmarks, extended heavy uppercase type, coach photography. Approximate sampled colours: #FFFFFF 23%, #0F0F0F 14%, #2D2B28 13%, #010101 12%, **#EDFF42 9%** — [Ladder US page](https://apps.apple.com/us/app/id1502936453). This is the "performance" reference closest to a volt-on-black scheme, and it is #7 in US Health & Fitness with 232,146 ratings at 4.95.
- **Apple Fitness**. Approximate sampled colours: #F2F2F2 23%, #23231F 15%, #000000 14%, #D9DAD8 12%, with the Activity green #A4FD03 at about 1% — colour used as a tiny, precise signal on neutral ground — [Apple Fitness US page](https://apps.apple.com/us/app/id1208224953).
- **Finch / Tolan (character-led)**. Finch: pastel sky blue #9FDDFE–#B2E5FE (≈40%), sand #CEC6BB, mauve #7C6082. Tolan: cream **#F6F6EA 38%**, sage green #A4BF81 14%, sand #E1D9C6 12%, grey #6A6D6A; captions in a soft serif-like humanist face, 3D characters in a meadow — [Finch US](https://apps.apple.com/us/app/id1528595748), [Tolan US](https://apps.apple.com/us/app/id6477549878).
- **How We Feel**: near-black #181818 39% with muted clay #8A736C and soft yellow #D5D280 — dark but warm — [How We Feel US](https://apps.apple.com/us/app/id1562706384). **Balance**: #F7F8FA and white with one aqua #52CED3 16% and charcoal #32383B. **Petit BamBou**: white, pale blue #F1FAFD, navy #31468F, turquoise #40C5B4. **Liven**: pale mint #EBF4F4, olive #2E391B, lime #A4C563, blush #DCC8C0.
- Contrast case, **Version 2.0: Upgrade ton corps** (released Nov 2026): approximate sampled colours #090A0E 14%, #DFE7EF 13%, #4D5361 13%, #7F95AB 11%, #283746 11%, #212024 10%, #0D121A 8% — cold blue-black with HUD corner brackets, tick marks, condensed numerals ("V1.7 ▲0.2"), glowing teal/blue rings, 3D body render — [Version 2.0 FR page](https://apps.apple.com/fr/app/id6807027760).

### Inferences
- Background tone is the first signal. Premium wellness = off-white with a warm or lavender cast (Bevel, Stoic, ALO, Tolan, Balance) or a *soft* charcoal with a blue/green cast and gradients (Oura #19191E–#222326, WHOOP #283339→#101518). Pure #000000 with neon reads as gamer/tactical unless it is softened by photography and thin lines (Oura).
- One accent family at a time, at low coverage: Apple Fitness's green covers about 1% of pixels, Ladder's volt about 9%, Balance's aqua 16%. The accent marks state or action; it is not wallpaper.
- Serif for the human voice + sans for data is now a recognisable premium marker (Oura; Tolan's captions). All-caps condensed or extended type with wide tracking is the performance/tactical marker (WHOOP headlines, Ladder).
- Data visualisation: thin rings, arcs and smooth curves; one number big, the rest small; every score accompanied by a sentence in plain language.
- Warmth comes from one of two sources: nature photography (Oura, Calm, Bevel, ALO) or a character (Gentler Streak, Headspace, Finch, Tolan, Bevel's ghost). An app with neither tends to look like a dashboard.

### Gaps
- Typeface names for Oura, Bevel, Stoic, RISE, Endel, Calm's app, Ladder and ALO are not confirmed by an official source in what I collected; descriptions are from viewing screenshots.
- Haptics and motion cannot be observed from store screenshots; no official source describing the haptic design of these apps was collected.
- Calm has no public official guideline that I could verify; the two hex values come from third-party brand libraries.
- Apple Design Awards 2025/2026 pages were scraped (files `scr_ada.md`, `scr_ada2025.md`) but had not yet been read when this first version was saved — see update below if present.

---

## 6. Which palettes read "wellness/elegant" versus "tactical/gamer", how to keep progression calm and premium, 3 palette proposals and font pairings

### Takeaway
"Wellness" = low-saturation neutral with a warm or misty cast, large empty areas, accent used on a few percent of the surface, serif or humanist type, thin lines. "Tactical" = blue-black or pure black, neon accent on many elements, uppercase condensed type with tracking, brackets/ticks, glow. Progression stays premium when it is expressed as a slow-moving personal number with a sentence (Oura's readiness, WHOOP Age, Bevel's rings, Gentler Streak's path) rather than as XP bars, badges everywhere and loud level-up screens.

### Cited Findings
- Tactical markers observed on Version 2.0's own screenshots: HUD corner brackets and tick scales, condensed numerals with "▲0.2", glowing rings, 3D anatomical render, cold palette (#090A0E, #283746, #7F95AB; approximate, sampled) — [Version 2.0 FR page](https://apps.apple.com/fr/app/id6807027760).
- Performance brands that stay premium on dark: WHOOP uses a gradient #283339 → #101518 rather than flat black, and reserves strong colours for meaning (green/yellow/red recovery, blue strain, teal for positive/CTA) — [WHOOP guidelines PDF](https://developer.whoop.com/assets/files/WHOOP%20-%20Brand%20&%20Design%20Guidelines-bdea3554e94b4ea09e68695b1e8dc8e7.pdf). The same document forbids using "different colors for our main scores", i.e. colour is a fixed vocabulary.
- Ladder keeps a volt accent (approx. #EDFF42, sampled) but pairs it with photography of real coaches and white marketing backgrounds — [Ladder US page](https://apps.apple.com/us/app/id1502936453).
- Calm progression examples seen on screenshots: Oura labels states with words ("Optimal", "Good", "Thriving", "Needs care", "Aligned") next to scores and shows "8 years younger" as a long-term reward; WHOOP shows "WHOOP Age 29.9 — 2.3 years younger" and "Pace of Aging 0.8x"; Bevel shows three percentage rings; Gentler Streak shows a green path band ("Stay in the healthy green") and praise sentences ("You're being Productive"); Tolan shows "New insight unlocked!" on a soft star card — pages cited in question 5.
- Oura's stated principle: focus on "one big thing — the most important score or insight you need right now" — [Oura blog, 5 Nov 2025](https://ouraring.com/blog/new-app-design).
- Headspace rule that keeps a bright palette from looking childish: one dominant colour (orange) "supported by white and dark grey", accents "sparingly", text never pure black but Warm Grey 700 #2D2C2B on Warm Grey 100 #F9F4F2 — [Headspace guidelines](https://live.standards.site/headspace/color).
- Finch has the highest rating in the whole study (4.95 on 783,683 US ratings) with a fully gamified loop (pet growth, adventures, rewards) rendered in pastel colours — [Finch US](https://apps.apple.com/us/app/id1528595748). Pixelio (pixel-art RPG habits) holds 4.83 on 1,148 FR ratings — [Pixelio](https://apps.apple.com/fr/app/id6761470365).

### Inferences

**How to keep levels/scores while staying calm**
1. One hero number per screen, big, with a one-line sentence in a serif face; everything else secondary.
2. Name states with words, not only colours or numbers ("Solide", "En progrès", "À ménager").
3. Reward on a slow timescale (weekly/monthly "version" or "âge de forme") and keep daily feedback gentle; this is what Oura/WHOOP do with age-type metrics.
4. Accent colour only on progress that was earned and on the single main action; target well under 10% of the screen.
5. Replace XP bars and badge grids with a thin ring or arc, a soft glow or a slightly richer background when a threshold is passed; celebrate with motion and haptic rather than with more chrome.
6. Dark mode in soft charcoal with a slight warm or green cast; never neon on pure black for the default screens.

**Three palette PROPOSALS (my proposals — not official values of any brand; each is tied to the references above; check contrast before use)**

*Proposal A — "Sable & Sauge" (warm light, closest to Tolan / Headspace neutrals / Bevel)*
- Background: #F7F3EC (warm off-white; family of Headspace Warm Grey 100 #F9F4F2 and Tolan's sampled cream #F6F6EA)
- Surface / cards: #FFFFFF; secondary surface #EDE7DC (family of Headspace Warm Grey 200 #E2DED9)
- Text: #2D2C2B (this exact value is Headspace's official "Warm Grey 700", used as their black); secondary text #63605D (official Headspace Warm Grey 500)
- Primary accent (progress, main action): sage green #6F8F72 (inspired by Tolan's sampled #A4BF81 and Liven's olive, darkened for contrast)
- Reward accent (records, level passed): soft amber #E0A95B (inspired by Gentler Streak's sampled sand #E1C09E and Headspace Orange 100 #FFA500, desaturated)
- Alert / low state: terracotta #C4614A
- Dark variant background: #1E1F1C with surfaces #2A2B27.

*Proposal B — "Brume & Charbon" (soft dark, closest to Oura / WHOOP gradient)*
- Background gradient: #20262B → #121518 (same idea as WHOOP's official background gradient #283339 → #101518 and Oura's sampled #19191E / #222326)
- Surface: #262C31; hairlines #33454F (Oura sampled value)
- Text: #F2F0EB (warm white); secondary #9BA7AD
- Primary accent (progress): misty teal #7FC8B5 (a softened relative of WHOOP's official teal #00F19F)
- Reward accent: pale gold #E6C98A
- Data colours: sleep #7BA1BB (official WHOOP Sleep), effort #67AEE6 (official WHOOP Recovery Blue), alert #E07A5F
- Light variant background: #F4F5F3.

*Proposal C — "Craie & Encre + éclat" (editorial light, keeps a trace of the volt identity; closest to Stoic / ALO / Ladder / Apple Fitness)*
- Background: #F3F2EE (chalk; family of Stoic's sampled #F1F2F4 and ALO's whites, warmed)
- Surface: #FFFFFF; borders #D9D8D2
- Text: #141313 (official Headspace Warm Grey 800) or #1B1B19; secondary #6B6A66
- Primary accent: deep green #1F3D33 (buttons, links)
- Reward accent, used only on earned progress and at very small coverage like Apple Fitness's green (≈1% sampled): soft volt #DDF24A (a calmer relative of Ladder's sampled #EDFF42 and of the current #C8FF00), always on dark or deep-green ground, never as text on white
- Alert: #B5523B
- Dark variant: #151614 with deep-green surfaces #1F2A25.

**Font pairings available for iOS (inference from the references; licences to be checked before shipping)**
- System, zero cost: **New York** (Apple's system serif) for the sentence/hero line + **SF Pro** for UI + **SF Pro Rounded** or SF Mono-style tabular figures for numbers. Closest system equivalent of the Oura serif + sans approach; best Dynamic Type support.
- Open-licence serif + sans (SIL Open Font License, bundle in the app): **Fraunces** or **Newsreader** or **Instrument Serif** (display) + **Inter** or **Figtree** (UI). Figtree is the face a 2026 site-analysis reports Calm's website using — [shadcn.io Calm design read, 13 May 2026](https://www.shadcn.io/design/calm) (third-party observation) — and is named by a third-party tool as the closest free match to Headspace Aperçu — [PikSpec, 14 Oct 2026](https://www.pikspec.com/design-systems/headspace).
- Rounded friendly sans (Gentler Streak / Bevel feeling): **Nunito** or **DM Sans** (open) with SF Pro Rounded for numbers.
- Licensed options matching the references: **Proxima Nova** + **DIN Pro** (WHOOP's official pairing — [WHOOP guidelines](https://developer.whoop.com/assets/files/WHOOP%20-%20Brand%20&%20Design%20Guidelines-bdea3554e94b4ea09e68695b1e8dc8e7.pdf)); **Aperçu** by Colophon (basis of Headspace's custom face — [Headspace typography](https://live.standards.site/headspace/typography)).
- For an app that already uses Space Grotesk + JetBrains Mono: keeping the mono for figures is compatible with Proposal C; replacing uppercase tracked titles by a serif sentence line is the single change that moves the feel most from "HUD" to "wellness".

### Gaps
- No contrast ratios were computed for the proposals; they must be tested against the 4.5:1 body-text threshold (question 8) in both modes.
- No user test or published A/B evidence was found on whether calm vs gamer styling changes conversion for this category.
- Licence terms of the commercial fonts were not checked.

---

## 7. What do App Store screenshots of premium wellness apps look like compared with the dark sci-fi style of "Version 2.0: Upgrade ton corps"?

### Takeaway
Premium wellness listings use one calm background for the whole set, a 2-to-6-word caption per screenshot in sentence case, a clean straight-on phone (or no frame at all), and real product UI large enough to read; social proof (Editors' Choice, awards, press logos) sits on screenshot 1 or 2. Version 2.0 uses the same caption-over-phone structure but with HUD ornaments, a tilted hand-held phone, glowing rings and three type treatments per caption, which places it visually with gaming/sci-fi rather than with Oura, Bevel or Stoic.

### Cited Findings
(Direct viewing of the first 6 screenshots of each listing, 2026-12-08; montage files in `data/mind_design/shots/`.)
- **Version 2.0 (FR)**: captions "Transforme tes séances en jeu", "Découvre ta version actuelle", "Crée ton programme sur mesure", "Suis ta récup et ton effort", "Demande à Coach 2.0" — 4 to 5 words each, in three weights/greys inside one caption; blue-black gradient; corner brackets and tick marks on every frame; screenshot 1 is a hand holding a tilted phone with floating labels "BICEPS V1.5 ▲0.1"; a 3D muscular body render; Apple Watch; badges "Approuvé par nos premiers athlètes" and "Vu sur TikTok"; one screenshot switches to a white background — [Version 2.0 FR page](https://apps.apple.com/fr/app/id6807027760).
- **Oura**: black background on all screenshots, centred two-line captions in a light sans, 3 to 4 words ("Your Personal Health Companion", "Get in Tune with Your Body", "Accurate Sleep Monitoring"), frameless rounded screen crops, no badges, no people — [Oura US page](https://apps.apple.com/us/app/id1043837948).
- **WHOOP**: charcoal gradient, captions "Understand your Sleep / Recovery / Strain" (3 words), one ring per screenshot, thin-outline phone; the first screenshot shows the hardware — [WHOOP US page](https://apps.apple.com/us/app/id933944389).
- **Bevel**: sky photo on the first two, then white/pastel; captions 3 to 5 words with one coloured keyword and a small icon ("Measure daily Strain", "Track your Recovery"); realistic phone frame, straight-on; "Editor's Choice" laurel and compatible-device logos on screenshot 2 — [Bevel US page](https://apps.apple.com/us/app/id6456176249).
- **Gentler Streak**: white background; two-line bold caption with the second line in orange plus one grey explanatory sentence (the longest copy of the set, about 12 words); orange phone frame; awards on screenshot 2 ("App of the Year & Apple Design Awards WINNER", "Editors' Choice", "100% Privacy On-device") — [Gentler Streak US page](https://apps.apple.com/us/app/id1576857102).
- **stoic.**: light grey background, black type; screenshot 1 is a text-only poster ("Daily Self Care for Better Mental Health.") with two laurels ("App of the Day", "Editors' Choice"); following captions are a 2–3 word title plus a small subtitle ("AI Journal — Trusted by 4 million people") — [stoic. US page](https://apps.apple.com/us/app/id1312926037).
- **Headspace**: flat yellow/orange, 2 to 6 words with one orange word ("Stress less", "Sleep soundly", "Feel healthier and happier"), awards on screenshot 1 — [Headspace US page](https://apps.apple.com/us/app/id493145008).
- **Calm**: sky gradient continuing across all frames, light thin captions of 5 to 8 words, screenshots 1 and 2 are pure proof ("3M 5-Star Reviews", "Most Trusted Brand U.S. 2026 – Newsweek", "Editor's Choice", press logos) — [Calm US page](https://apps.apple.com/us/app/id571800810).
- **RISE**: violet/orange gradient, promise-led first screenshot ("Become a morning person", "Trusted by 5 million early risers", press logos), then benefit captions with bold keywords — [RISE US page](https://apps.apple.com/us/app/id1453884781).
- **ALO Wellness Club**: lavender-white, full-height photo of a person on screenshot 1, then one full sentence per caption in small regular type (9 to 12 words), thin phone outline — [ALO US page](https://apps.apple.com/us/app/id601617403).
- **Ladder** (performance reference): volt-to-white first frame with stacked tilted phones and press laurels, then white backgrounds with uppercase extended captions of 4 to 5 words ("A PLAN FOR EVERY WORKOUT") — [Ladder US page](https://apps.apple.com/us/app/id1502936453).
- **Tolan**: cream background, large captions in a soft humanist face (6 to 9 words), a user quote and "Loved by over 1 million people" with press logos on screenshot 2 — [Tolan US page](https://apps.apple.com/us/app/id6477549878).

### Inferences
- What the premium sets share and Version 2.0 does not: a single quiet background, one type treatment per caption, no ornament around the frame, straight-on device, and UI that is readable at thumbnail size (one ring, one sentence).
- What Version 2.0 already does like the leaders: short benefit captions, coach-chat screenshot with a concrete answer ("t'as dormi que 6 h 10 hier… Vise 00 h 15"), which is exactly the "specific, not generic" proof that reviews reward.
- Low-effort changes with high visual effect: drop the brackets/ticks, set the phone straight, use one weight per caption with one accent word (Bevel/Headspace pattern), move proof (ratings, press, awards when earned) to screenshot 2, and keep one background across the set.
- The "V1.7" body-version idea is distinctive and maps well onto the calm long-term metrics used by WHOOP ("WHOOP Age") and Oura ("8 years younger"); it can be kept while changing the dressing.

### Gaps
- No conversion data per screenshot style was found; the comparison is descriptive.
- Only the first 5–6 screenshots of the US (or FR) iPhone sets were viewed; preview videos and iPad sets were not.

---

## 8. Which Apple Human Interface Guidelines points matter most for a health app's look and accessibility?

### Takeaway
(First version — to be completed from the scraped HIG pages listed below.) The points that matter are: sufficient text contrast in both appearances, support for Dynamic Type with the system text styles, a dark mode built from semantic colours rather than an inverted light theme, never conveying a state by colour alone, and restrained use of Liquid Glass (iOS 26) on navigation layers with legibility preserved.

### Cited Findings
- Apple introduced the "Liquid Glass" material with the iOS 26 design announced on 9 June 2025 — [Apple Newsroom, June 2025](https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/) (page scraped to `scr_apple_lg.md`).
- Oura's redesigned iOS app uses Liquid Glass elements on its three core tabs — [Wareable, 21 Oct 2025](https://www.wareable.com/wearable-tech/oura-cumulative-stress-cycle-insights-advisor-update-rollout-app-redesign).
- HIG pages collected for this question: [Typography](https://developer.apple.com/design/human-interface-guidelines/typography), [Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode), [Charting data](https://developer.apple.com/design/human-interface-guidelines/charting-data).

### Inferences
- See update below.

### Gaps
- The HIG pages Color, Accessibility, Materials, HealthKit, Motion and Playing haptics could not be scraped on the first attempt (HTTP 403/424 from the scraper); their content is not yet quoted here.

---

Treg spend so far (first save): about USD 0.116 of the 0.60 cap (478 scripted calls + 3 manual calls; largest single call USD 0.001).
