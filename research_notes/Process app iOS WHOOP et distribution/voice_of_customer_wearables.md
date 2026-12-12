# Voice of the customer — workout creation/tracking for people who already wear a recovery tracker (state 2026-12-12)

(Work in progress — written incrementally. Raw data: /tmp/claude-0/s/841276127160/scratchpad/data2/voc/ ; scripts: /tmp/claude-0/s/841276127160/scratchpad/scripts/voc_*.py. All counts are keyword counts from my scripts: approximate, one review can match several themes, false positives exist (e.g. "recovery" also matches "recover my account"). All quotes are copied verbatim from the data; App Store review links point to the app's App Store page because individual reviews have no public URL — the review id is given for traceability.)

## 1. Local dataset re-mined (11,365 App Store reviews, 23 apps, US/FR/CA/BE/CH; 7,779 EN / 3,009 FR) — wearable & recovery themes

### Takeaway
In this dataset, people who talk about recovery/HRV/WHOOP/Oura are almost all reviewing the readiness apps (Bevel, Athlytic); reviewers of workout loggers almost never say "HRV" or "readiness" (1 review each). What logger users ask for instead is (a) their *watch* to work (Garmin connection is the #1 wearable request in loggers, rising sharply in 2026; Apple Watch sync breakages are a top 1-2★ cause), and (b) "muscle recovery" at muscle-group level. Readiness-app users, conversely, complain that HR-based strain/recovery ignores lifting and that AI coaches "always tell me to rest". The gap the founder targets — a workout logger that *uses* recovery to adjust the session — is asked for explicitly by a handful of power users on both sides, not by the masses.

### Cited Findings
**Theme counts (keyword matches; "loggers" = all apps except Bevel & Athlytic; script `voc_themes.py`)**

| Theme | All | in loggers | loggers 2025 | loggers 2026 | in Bevel+Athlytic |
|---|---|---|---|---|---|
| WHOOP | 144 | 1 | 0 | 1 | 143 |
| Apple Watch / montre | 655 | 403 | 60 | 134 | 252 |
| Garmin | 108 | 34 | 4 | 24 | 74 |
| Oura | 36 | 1 | 1 | 0 | 35 |
| Fitbit/Polar/Coros/other wearable | 63 | 13 | 0 | 7 | 50 |
| Apple Health / Santé | 328 | 126 | 32 | 49 | 202 |
| recovery / récupération | 260 | 96 | 13 | 37 | 164 |
| HRV | 43 | 1 | 0 | 0 | 42 |
| strain | 32 | 4 | 0 | 2 | 28 |
| readiness | 16 | 1 | 0 | 1 | 15 |
| sleep / sommeil | 223 | 25 | 6 | 12 | 198 |
| deload / décharge | 8 | 8 | 2 | 4 | 0 |
| sync / synchro | 195 | 132 | 26 | 61 | 63 |
| heart rate / FC | 244 | 193 | 34 | 74 | 51 |
| Strava | 40 | 29 | 6 | 14 | 11 |

(Per-app: Garmin in loggers = Fitbod 12, Hevy 8, Freeletics 7, Gymverse 3, Ladder 3, Zing 1. "adapt/adjust" (542) and "fatigue/tired" (447) are too noisy to count meaningfully — "tired of ads" etc. Note the dataset was collected with a "most recent" bias, so 2026 volumes are inflated vs earlier years.)

**Garmin is the wearable that logger users ask for (34 reviews in loggers, 24 of them in 2026):**
- "Love the app, but we really neeeeeeedddd a Garmin Connect connectivity !!!" — Fitbod, 5★, CA, 2026-06-21 (id14210536826) — [Fitbod on App Store](https://apps.apple.com/app/id1041517543)
- "I’ve been a Fitbod user since 2022 … unfortunately the lack of Garmin integration is a big bummer and I’m finally leaving to try something new." — Fitbod, 4★, US, 2026-11-28 (id14845849378)
- "faute d’intégration à Garmin, je suis obligée de garder mon téléphone pendant ma séance de renfo et ça me gêne, je n’ai pas toujours un endroit où le poser, c’est cracra etc. J’ai lu les raisons pour lesquelles Hevy dit que ce n’est pas une possibilité." — Hevy, 3★, FR, 2026-10-22 (id14696585654) — [Hevy on App Store](https://apps.apple.com/app/id1458862350)
- "Parfaite si il y avait une intégration Garmin." — Hevy, 5★, FR, 2026-07-17 (id14312686548)
- "I wish there was an option to connect with Garmin Connect so heart rate would be captured too." — Hevy, 5★, US, 2026-12-07 (id14881971176)
- "Would be a very good app, but unfortunately no integration with Garmin. Since I track everything via Garmin, it’s not an option for me. If this were possible, I’d gladly be willing to pay the price, but not like this…" — Freeletics, 3★, CH, 2025-01-23 (id12222471601)
- "J’ai arrêté d’utiliser l’app car il n’y a pas d’application Garmin ou compatible Garmin Connect. … ( je ne considère pas l’Apple Watch comme de sport mais comme montre connectée). Si un cela devient compatible, je prendrais l’abonnement à vie." — Freeletics, 3★, FR, 2024-06-05 (id11345989762)
- "Garmin is a fitness watch. They need to make em work together." — Gymverse, 4★, US, 2026-05-05 (id14031106601)

**WHOOP inside a workout logger — only 1 review in 11,365, but explicit:**
- "my biggest wish is that it would sink too my WHOOP watch app. If this could happen, I would give five stars immediately." — Fitbod, 3★, US, 2026-08-11 (id14416188024)

**Apple Watch breakage in loggers (68 reviews 2025+ match watch + sync/bug/crash/freeze/heart-rate wording; Hevy 19, Fitbod 15, Gymverse 7, Zing 6, FitnessAI 5, Ladder 5):**
- "Most recent update broke the Apple Watch sync. And now the app no longer syncs heart rate with your workout." — Fitbod, 1★, US, 2026-11-03 (id14747265724)
- "Fitbod is no longer working with my Apple Watch! I hate carrying my phone around in the gym." — Fitbod, 3★, US, 2026-10-23 (id14700655839)
- "No longer remains connected to Apple Watch, meaning that heart rate data is not collected correctly. Have been a paying customer for several years, this issue hasn’t been fixed for many months now." — Hevy, 1★, US, 2026-12-06 (id14876967101)
- "Régression et synchro Watch HS depuis la maj … Le nouveau système de saisie du RPE est une usine à gaz : 3 actions supplémentaires par série. Sur une séance de 16 séries, c'est une friction qui casse totalement le rythme." — Hevy, 2★, FR, 2026-11-07 (id14760669428)
- "Watch app doesn’t show last weight and rep count. Hard to progress without." — Gymverse, 2★, US, 2026-04-29 (id14008794437)
- Positive mirror: "Leave your phone in your pocket and track on your Apple Watch in the gym. Love that!" — Hevy, 5★, US, 2026-11-29 (id14850268288); "I like leaving my phone in a locker and running everything from my watch, which was easy with competitors like Hevy or Strong." — Fitbod, 4★, US, 2025-09-12 (id13128481911)

**Double-counting / data-collision between logger and wearable:**
- "each set will get imported individually to Oura or Apple Watch, creating waaay too many new activities…" — Freeletics, 2★, FR storefront (English text), 2025-05-15 (id12659033478)
- "I can’t use both as one will override the other." — Fitbod, 3★, US, 2026-11-02 (id14741611940)
- "it doesn’t sync properly the exercices data from Hevy - the muscular load is translated as cardio load. Is there a world where Bevel could work and sync. exercices through other apps ? Honestly that would be a killer feature as I like keeping the two apps (they both do different jobs in their own excellent way)." — Bevel, 4★, FR, 2026-10-01 (id14614419599) — [Bevel on App Store](https://apps.apple.com/app/id6456176249)
- "ce serait top d’avoir une vraie synchronisation des exercices (type d’exercices, répétitions, poids) de musculation avec Motra ou d’autres applis de musculation … Actuellement seul l’activité est importée, sans les détails dedans." — Bevel, 5★, FR, 2026-05-20 (id14086294566)

**Readiness-app users: HR-based strain ignores lifting (14 reviews in Bevel/Athlytic match strength + strain/load/intensity wording):**
- "Not for strength trainers … The exertion measure is geared towards cardio respiratory excercise … Basically it doesn’t track the intensity of a lift and thus the information isn’t helpful to me. The type of person using apps to track data are likely already fitness enthusiasts and, to be real,our number one problem is overtraining." — Athlytic, 2★, US, 2026-05-16 (id14070887366) — [Athlytic on App Store](https://apps.apple.com/app/id1543571755)
- "My biggest gripe is it can’t calculate weight lifting load to translate that into strain or exertion. The app only uses HR to calculate excursion where as the whoop can calculate load into strain based on amount of weight lifted and reps." — Athlytic, 3★, US, 2026-02-17 (id13760414691)
- "PLEASE find a way to more accurately measure strength training workouts. I could be drop dead exhausted after working my major muscle groups, yet it records as low intensity / low effort because my heart rate wasn’t ele[vated]" — Athlytic, 5★, US, 2024-05-22 (id11295007947)
- "I am a climber … if you add climbing as a manual activity there’s no strain estimate." — Bevel, 2★, US, 2026-06-03 (id14137536447)

**Readiness-app users: "the coach always tells me to rest" (over-caution backlash):**
- "It always ask you to stay on bed and don’t go to gym." — Bevel, 1★, US, 2026-09-03 (id14504367792)
- "It never wants you to train full intensity, and is incredibly annoying about it." — Bevel, 1★, US, 2026-08-28 (id14481740367)
- "It tells me everyday to rest up and “consider training at the minimum of your exertion range.”" — Athlytic, 3★, US, 2026-05-08 (id14041970559)
- "the default answer to low recovery is - take it easy and take a walk. Great. However I will get nowhere if I follow all the time." — Bevel, 3★, US, 2026-07-06 (id14269790793)
- "after a night in which I slept over 8 hours … the AI told me: “Your HRV tank is empty,” … I think there is an important difference between suggesting that someone reduce intensity or choose gentle movement on a low-recovery day and implying that they should avoid exercise altogether based primarily on wearable-derived recovery scores." — Bevel, 3★, US, 2026-09-10 (id14533727606)
- "The recovery score last night was 17% (eg very low)… yet I feel rested and energized after waking up." — Bevel, 1★, US, 2026-04-08 (id13935953528)

**Explicit asks for recovery-adapted training (the founder's exact idea):**
- "Une direction d’entraînement à la Garmin : suggestions quotidiennes adaptatives selon Recovery, Strain, sommeil, charge et objectifs, réajustées après chaque séance … Possibilité de créer des variantes de séances en personnalisant les templates workout (suppression d’exercice) pour adapter la charge selon une blessure." — Bevel, 4★, FR, 2026-09-13 (id14544362683)
- "It would be amazing to see Hevy evolve into a more intelligent training companion that can … suggest personalized workouts based on recovery, sleep, fatigue, and performance. Integration with Apple Health, Garmin, and other fitness platforms could make those recommendations even more useful … Imagine an app that doesn’t just record what you did, but helps you decide what you should do next" — Hevy, 5★, US, 2026-10-11 (id14655397480)
- "it would be majorly helpful if it gave me some sort of recovery timer for each of my muscle groups to track when I should work them again" — Hevy, 4★, US, 2026-05-31 (id14128981149)
- "This app helps me know when to push it in the gym and when to slow it down. One of the things that I love (worth paying for) is the AI helping me determine what the weight for my sets." — Bevel, 5★, US, 2026-06-19 (id14199294652)
- "Something I think that would be nice to be added is an option for a setting to turn on a “deload week” that doesn’t change your auto progressions." — Fitbod, 5★, US, 2026-08-18 (id14443999457); "adding a deload week setting to re-adjust the suggested weights for that week and adding an active injury option" — FitnessAI, 4★, US, 2026-11-28 (id14843491284)
- "Une fonction (récupération) après une période de vacances par exemple serait pas mal pour reprendre des poids plus léger." — Fitbod, 4★, BE, 2026-08-20 (id14449951850)
- Power-user DIY: "Was my sleep quality a factor in my workout quality the next day … They added an MCP which allows me to connect Hevy to my ChatGPT account … ChatGPT can help me redesign my workout and push it back into Hevy for tracking!!!" — Hevy, 5★, US, 2026-12-04 (id14871240848)

**Consolidation is a love driver in readiness apps (people want one app instead of logger + tracker + food):**
- "The Fitbod + CalAI + MyFitnessPal combo is done." — Bevel, 5★, US, 2026-05-20 (id14085712233)
- "I used to use an app to log strength training, and an app to log food. Bevel does both of these things with excellence, on top of reading and interpreting health data from my Apple Watch" — Bevel, 5★, US, 2026-02-15 (id13750413008)
- Counter-signal: "I still utilize HEVY for logging workouts … If Bevel’s workout logging was just a bit more intuitive … it could be a true five star fitness app." — Bevel, 5★, US, 2026-07-03 (id14255797384); "on ne peut pas rentrer nos exos de musculation à la main … je m’adapte suivant les machines prises à la salle." — Bevel, 3★, FR, 2025-08-27 (id13066322203); "le renforcement musculaire n’est pas à la hauteur : référentiel d’exercices catastrophique." — Bevel, 3★, FR, 2026-08-09 (id14407897249)

### Inferences
- The mass-market voice in loggers is "make my watch work"; the recovery-adapted idea is a power-user/early-adopter request. A V1 that nails watch-free-phone logging + one honest daily "form" signal is more defensible than a full recovery engine.
- Two opposite failure modes to avoid: (1) HR-only strain that ignores lifting volume (Athlytic/Bevel complaints), (2) an over-cautious coach that always says rest (Bevel/Athlytic backlash). The app should compute load from sets×reps×weight/RPE itself, and on a low-recovery day *modulate* (lighter top set, fewer sets, mobility) rather than forbid.

### Gaps
- The dataset contains no WHOOP-app reviews by design (another researcher covers them) and no Strong/StrengthLog/Alpha Progression/Boostcamp/Gentler Streak reviews — see section 2.
