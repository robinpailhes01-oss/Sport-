# Voice of the customer: creating and tracking workouts when you already wear a recovery tracker (state 2026-12-12)

How to read this file: raw data is in /tmp/claude-0/s/841276127160/scratchpad/data2/voc/ and the scripts are in /tmp/claude-0/s/841276127160/scratchpad/scripts/voc_*.py.
- **Counts are approximate.** They are keyword (regex) counts from my scripts. One review can match several themes, and false positives exist (for example, "recovery" also matches "recover my account").
- **Quotes are verbatim** and keep their original language and spelling.
- **App Store links** point to the app's App Store page, because individual reviews have no public URL. The review id is given so each quote can be traced.
- **Reddit links** go to the thread. **Dates** are the review or post date.
- WHOOP app reviews and r/whoop were deliberately excluded, because another researcher covers them.

## 1. Local dataset re-mined (11,365 App Store reviews, 23 apps, US/FR/CA/BE/CH; 7,779 EN / 3,009 FR): wearable and recovery themes

### Takeaway
In this dataset, the people who talk about recovery, HRV, WHOOP or Oura are almost all reviewing readiness apps (Bevel, Athlytic). Reviewers of workout loggers almost never write "HRV" or "readiness" (one review each).

What logger users ask for instead:
- (a) **Their watch has to work.** Garmin is the most-requested wearable in loggers and rising fast in 2026, and Apple Watch sync breakage is a leading cause of 1-2★ reviews.
- (b) **"Muscle recovery" per muscle group.**

Readiness-app users complain about the opposite side:
- HR-based strain/recovery ignores lifting.
- AI coaches "always tell me to rest".

The gap the founder targets, a workout logger that *uses* recovery to adjust the session, is asked for explicitly by a handful of power users on both sides, not by the masses.

### Cited Findings
**Theme counts (keyword matches; "loggers" = every app except Bevel and Athlytic; script `voc_themes.py`)**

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

Notes on the table:
- Garmin mentions in loggers, per app: Fitbod 12, Hevy 8, Freeletics 7, Gymverse 3, Ladder 3, Zing 1.
- "adapt/adjust" (542 matches) and "fatigue/tired" (447) are too noisy to count meaningfully ("tired of ads", etc.).
- The dataset was collected with a "most recent" bias, so 2026 volumes are inflated compared with earlier years.

**Garmin is the wearable that logger users ask for (34 reviews in loggers, 24 of them from 2026):**
- "Love the app, but we really neeeeeeedddd a Garmin Connect connectivity !!!" — Fitbod, 5★, CA, 2026-06-21 (id14210536826). [Source](https://apps.apple.com/app/id1041517543)
- "I’ve been a Fitbod user since 2022 … unfortunately the lack of Garmin integration is a big bummer and I’m finally leaving to try something new." — Fitbod, 4★, US, 2026-11-28 (id14845849378). [Source](https://apps.apple.com/app/id1041517543)
- "faute d’intégration à Garmin, je suis obligée de garder mon téléphone pendant ma séance de renfo et ça me gêne, je n’ai pas toujours un endroit où le poser, c’est cracra etc. J’ai lu les raisons pour lesquelles Hevy dit que ce n’est pas une possibilité." — Hevy, 3★, FR, 2026-10-22 (id14696585654). [Source](https://apps.apple.com/app/id1458862350)
- "I wish there was an option to connect with Garmin Connect so heart rate would be captured too." — Hevy, 5★, US, 2026-12-07 (id14881971176). [Source](https://apps.apple.com/app/id1458862350)
- "Would be a very good app, but unfortunately no integration with Garmin. Since I track everything via Garmin, it’s not an option for me. If this were possible, I’d gladly be willing to pay the price, but not like this…" — Freeletics, 3★, CH, 2025-01-23 (id12222471601). [Source](https://apps.apple.com/app/id654810212)
- "Garmin is a fitness watch. They need to make em work together." — Gymverse, 4★, US, 2026-05-05 (id14031106601). [Source](https://apps.apple.com/app/id1048454034)

**WHOOP inside a workout logger: only 1 review in 11,365, but it is explicit:**
- "my biggest wish is that it would sink too my WHOOP watch app. If this could happen, I would give five stars immediately." — Fitbod, 3★, US, 2026-08-11 (id14416188024). [Source](https://apps.apple.com/app/id1041517543)

**Apple Watch breakage in loggers.** 68 reviews from 2025+ match watch + sync/bug/crash/freeze/heart-rate wording: Hevy 19, Fitbod 15, Gymverse 7, Zing 6, FitnessAI 5, Ladder 5.
- "Most recent update broke the Apple Watch sync. And now the app no longer syncs heart rate with your workout." — Fitbod, 1★, US, 2026-11-03 (id14747265724). [Source](https://apps.apple.com/app/id1041517543)
- "Fitbod is no longer working with my Apple Watch! I hate carrying my phone around in the gym." — Fitbod, 3★, US, 2026-10-23 (id14700655839). [Source](https://apps.apple.com/app/id1041517543)
- "No longer remains connected to Apple Watch, meaning that heart rate data is not collected correctly. Have been a paying customer for several years, this issue hasn’t been fixed for many months now." — Hevy, 1★, US, 2026-12-06 (id14876967101). [Source](https://apps.apple.com/app/id1458862350)
- "Régression et synchro Watch HS depuis la maj … Le nouveau système de saisie du RPE est une usine à gaz : 3 actions supplémentaires par série. Sur une séance de 16 séries, c'est une friction qui casse totalement le rythme." — Hevy, 2★, FR, 2026-11-07 (id14760669428). [Source](https://apps.apple.com/app/id1458862350)
- The positive mirror image:
  - "Leave your phone in your pocket and track on your Apple Watch in the gym. Love that!" — Hevy, 5★, US, 2026-11-29 (id14850268288). [Source](https://apps.apple.com/app/id1458862350)
  - "I like leaving my phone in a locker and running everything from my watch, which was easy with competitors like Hevy or Strong." — Fitbod, 4★, US, 2025-09-12 (id13128481911). [Source](https://apps.apple.com/app/id1041517543)

**Double-counting and data collisions between the logger and the wearable:**
- "each set will get imported individually to Oura or Apple Watch, creating waaay too many new activities…" — Freeletics, 2★, FR storefront (text in English), 2025-05-15 (id12659033478). [Source](https://apps.apple.com/app/id654810212)
- "I can’t use both as one will override the other." — Fitbod, 3★, US, 2026-11-02 (id14741611940). [Source](https://apps.apple.com/app/id1041517543)
- "it doesn’t sync properly the exercices data from Hevy - the muscular load is translated as cardio load. Is there a world where Bevel could work and sync. exercices through other apps ? Honestly that would be a killer feature as I like keeping the two apps (they both do different jobs in their own excellent way)." — Bevel, 4★, FR, 2026-10-01 (id14614419599). [Source](https://apps.apple.com/app/id6456176249)
- "ce serait top d’avoir une vraie synchronisation des exercices (type d’exercices, répétitions, poids) de musculation avec Motra ou d’autres applis de musculation … Actuellement seul l’activité est importée, sans les détails dedans." — Bevel, 5★, FR, 2026-05-20 (id14086294566). [Source](https://apps.apple.com/app/id6456176249)

**Readiness-app users: HR-based strain ignores lifting** (14 reviews in Bevel/Athlytic match strength + strain/load/intensity wording):
- "Not for strength trainers … The exertion measure is geared towards cardio respiratory excercise … Basically it doesn’t track the intensity of a lift and thus the information isn’t helpful to me. The type of person using apps to track data are likely already fitness enthusiasts and, to be real,our number one problem is overtraining." — Athlytic, 2★, US, 2026-05-16 (id14070887366). [Source](https://apps.apple.com/app/id1543571755)
- "My biggest gripe is it can’t calculate weight lifting load to translate that into strain or exertion. The app only uses HR to calculate excursion where as the whoop can calculate load into strain based on amount of weight lifted and reps." — Athlytic, 3★, US, 2026-02-17 (id13760414691). [Source](https://apps.apple.com/app/id1543571755)

**Readiness-app users: "the coach always tells me to rest"** (backlash against over-caution):
- "It always ask you to stay on bed and don’t go to gym." — Bevel, 1★, US, 2026-09-03 (id14504367792). [Source](https://apps.apple.com/app/id6456176249)
- "It never wants you to train full intensity, and is incredibly annoying about it." — Bevel, 1★, US, 2026-08-28 (id14481740367). [Source](https://apps.apple.com/app/id6456176249)
- "the default answer to low recovery is - take it easy and take a walk. Great. However I will get nowhere if I follow all the time." — Bevel, 3★, US, 2026-07-06 (id14269790793). [Source](https://apps.apple.com/app/id6456176249)
- "I think there is an important difference between suggesting that someone reduce intensity or choose gentle movement on a low-recovery day and implying that they should avoid exercise altogether based primarily on wearable-derived recovery scores." — Bevel, 3★, US, 2026-09-10 (id14533727606). [Source](https://apps.apple.com/app/id6456176249)
- "It tells me everyday to rest up and “consider training at the minimum of your exertion range.”" — Athlytic, 3★, US, 2026-05-08 (id14041970559). [Source](https://apps.apple.com/app/id1543571755)

**Explicit asks for recovery-adapted training (the founder's exact idea):**
- "Une direction d’entraînement à la Garmin : suggestions quotidiennes adaptatives selon Recovery, Strain, sommeil, charge et objectifs, réajustées après chaque séance … Possibilité de créer des variantes de séances en personnalisant les templates workout (suppression d’exercice) pour adapter la charge selon une blessure." — Bevel, 4★, FR, 2026-09-13 (id14544362683). [Source](https://apps.apple.com/app/id6456176249)
- "It would be amazing to see Hevy evolve into a more intelligent training companion that can … suggest personalized workouts based on recovery, sleep, fatigue, and performance. Integration with Apple Health, Garmin, and other fitness platforms could make those recommendations even more useful … Imagine an app that doesn’t just record what you did, but helps you decide what you should do next" — Hevy, 5★, US, 2026-10-11 (id14655397480). [Source](https://apps.apple.com/app/id1458862350)
- "it would be majorly helpful if it gave me some sort of recovery timer for each of my muscle groups to track when I should work them again" — Hevy, 4★, US, 2026-05-31 (id14128981149). [Source](https://apps.apple.com/app/id1458862350)
- "Something I think that would be nice to be added is an option for a setting to turn on a “deload week” that doesn’t change your auto progressions." — Fitbod, 5★, US, 2026-08-18 (id14443999457). [Source](https://apps.apple.com/app/id1041517543)
- "Une fonction (récupération) après une période de vacances par exemple serait pas mal pour reprendre des poids plus léger." — Fitbod, 4★, BE, 2026-08-20 (id14449951850). [Source](https://apps.apple.com/app/id1041517543)
- Power-user DIY: "Was my sleep quality a factor in my workout quality the next day … They added an MCP which allows me to connect Hevy to my ChatGPT account … ChatGPT can help me redesign my workout and push it back into Hevy for tracking!!!" — Hevy, 5★, US, 2026-12-04 (id14871240848). [Source](https://apps.apple.com/app/id1458862350)

**Consolidation drives love in readiness apps** (people want one app instead of a logger, a tracker and a food app):
- "The Fitbod + CalAI + MyFitnessPal combo is done." — Bevel, 5★, US, 2026-05-20 (id14085712233). [Source](https://apps.apple.com/app/id6456176249)
- Counter-signal:
  - "I still utilize HEVY for logging workouts … If Bevel’s workout logging was just a bit more intuitive … it could be a true five star fitness app." — Bevel, 5★, US, 2026-07-03 (id14255797384). [Source](https://apps.apple.com/app/id6456176249)
  - "le renforcement musculaire n’est pas à la hauteur : référentiel d’exercices catastrophique." — Bevel, 3★, FR, 2026-08-09 (id14407897249). [Source](https://apps.apple.com/app/id6456176249)

### Inferences
- In loggers, the mass-market voice says "make my watch work". The recovery-adapted idea is a request from power users and early adopters.
- Two opposite failure modes must both be avoided:
  - an HR-only strain score that ignores lifting volume;
  - an over-cautious coach that always says rest.

### Gaps
- By design, the dataset holds no WHOOP-app reviews.
- It had no Strong, StrengthLog, Alpha Progression, Boostcamp or Gentler Streak reviews; section 2 adds them.

## 2. New App Store pull (Dec 2026): loggers, readiness apps, and apps that advertise WHOOP/Garmin-style metrics

### Takeaway
1,387 new unique reviews confirm section 1:
- **Strength loggers:**
  - Strong's top wearable ask is Garmin.
  - Alpha Progression's top ask is a Watch app.
  - Boostcamp and Strong users want RPE-driven next-session targets.
- **Readiness apps:**
  - Training Today is distrusted ("when I'm sick, I get an 8").
  - Gentler Streak is loved for its "no shame" tone, yet scolds lifters as "overreaching".
  - PeakWatch users ask to log sets, reps and weight so that muscle load is real. That is literally the merge the founder plans.

WHOOP is mentioned mostly as the price anchor ("Whoop without the price tag").

### Cited Findings
**Sample:** `litescrape.app_store.reviews`, US + FR storefronts, sorted by "most helpful" and "most recent", 97 pages. The FR samples are small except for Strong (132) and Gentler Streak (57).

| App (store id) | Unique reviews | US / FR | Avg ★ of sample | Total store ratings |
|---|---|---|---|---|
| Strong (464254577) | 331 | 199 / 132 | 4.08 | 108,574 |
| Gentler Streak (1576857102) | 241 | 184 / 57 | 4.1 | 8,941 |
| Alpha Progression (1462277793) | 177 | 164 / 13 | 4.65 | 2,373 |
| Boostcamp (1529354455) | 177 | 175 / 2 | 3.57 | 11,400 |
| StrengthLog (1434229662) | 169 | 167 / 2 | 4.59 | 3,829 |
| PeakWatch (6478431075) | 157 | 144 / 13 | 3.2 | — |
| Training Today (1507992127) | 129 | 108 / 21 | 3.18 | 2,656 |
| SensAI (6738963099), advertises WHOOP | 6 | 6 / 0 | — | — |

Theme counts in this set (approximate): WHOOP 11 (8 in Training Today), Garmin 17, HRV 30 (25 in Training Today), recovery 58.

**Asking for watch and wearable support in loggers:**
- Strong:
  - "Adding garmin watch compatibility would make it genuinely perfect" — Strong, 5★, US, 2026-09-09 (id14530145392). [Source](https://apps.apple.com/app/id464254577)
  - "Need Garmin Integration NOW | That’s the only thing I need from this great tracker! Integration with Health and Garmin please!" — Strong, 4★, US, 2026-09-17 (id14561774910). [Source](https://apps.apple.com/app/id464254577)
  - "Kinda wish it would sync with my Garmin though. They setup the process for it to sync with Apple Watch and it works fine but ever since I switched over I wish I could use it to sync with my Garmin workouts to." — Strong, 5★, US, 2026-11-10 (id14771759886). [Source](https://apps.apple.com/app/id464254577)
  - "l’amélioration incroyable serait de pouvoir connecter ses informations a Garmin Connect et ainsi envoyer le détail de ses performances sur Strava 😍" — Strong, 4★, FR, 2025-08-09 (id12994927341). [Source](https://apps.apple.com/app/id464254577)
  - "This app has constant issues integrating with Apple Watch which, for a fitness app, renders it useless." — Strong, 1★, US, 2026-06-26 (id14229088983). [Source](https://apps.apple.com/app/id464254577)
- Alpha Progression: "1) Apple Watch interface to start a workout, adjust and log sets. I don’t love having to carry my phone around the gym to use this app. … P.S. Please build an interface for Apple Watch!!" — Alpha Progression, 4★, US, 2026-01-21 (id13659324645). [Source](https://apps.apple.com/app/id1462277793)

**Wanting effort per set and next-session targets:**
- "I only wish it had a record for tracking the amount of perceived effort for each set." — Strong, 5★, US, 2026-06-26 (id14229911334). [Source](https://apps.apple.com/app/id464254577)
- "It would be great to set targets for the next workout at the end of the one you’re in - while your memory is still fresh." — Strong, 4★, US, 2026-11-28 (id14843611486). [Source](https://apps.apple.com/app/id464254577)
- "it would be nice knowing I hit this weight, then next week it changes based off my RPE so I don’t have to math, juggernaut AI does it, like 9k apps do it, boostcamp. Does not." — Boostcamp, 3★, US, 2026-09-02 (id14501106117). [Source](https://apps.apple.com/app/id1529354455)

**A readiness app's users ask for set logging, which is the merge the founder plans:**
- "one feature that would make the app significantly more useful for strength athletes is the ability to manually log strength training details after a workout. I’d love the option to enter: * The exercises performed * Sets and reps * Weight used * The muscle groups trained Many of us record our workouts using the Apple Watch’s “Traditional Strength Training” workout, which only captures heart rate and duration. Because of this, PeakWatch can’t accurately determine muscle load or muscle-specific fatigue. … would eliminate the need to use a separate workout-tracking app." — PeakWatch, 4★, US, 2026-07-19 (id14323883688). [Source](https://apps.apple.com/app/id6478431075)

**Gentler Streak: tone loved, but lifters get scolded.** 9 of the 19 2025+ "over-cautious" keyword hits across both datasets are in Gentler Streak.
- "I used to really like this app but now I feel that all it does is scold me. If you are someone who is experienced with exercise and in touch with your body, and like to comfortably push yourself sometimes, this app probably isn’t for you." — Gentler Streak, 3★, US, 2025-12-23 (id13546479481). [Source](https://apps.apple.com/app/id1576857102)
- "The app almost always says I’m overreaching. I’ve been working out 3x a week for one hour each morning doing moderate - intense weight training … Perhaps add a way to adjust zones or customize it based on goals." — Gentler Streak, 2★, US, 2023-03-19 (id9728688435). [Source](https://apps.apple.com/app/id1576857102)
- "I just think that for me personally it’s better for me to pick my own rest days, as the app could leave me to overexert myself." — Gentler Streak, 4★, US, 2025-05-09 (id12637405268). [Source](https://apps.apple.com/app/id1576857102)
- "Today Hume said rest, low activity, recovery. Withings said Very Ready. Apple said Favorable/Ready. … Gentler Streak was a lot easier to understand, skips past the metrics and offers simple written suggestions." — Gentler Streak, 4★, US, 2026-10-01 (id14615107929). [Source](https://apps.apple.com/app/id1576857102)

**Training Today (HRV readiness on Apple Watch): distrust, and WHOOP as the price anchor:**
- "When I'm sick, I get an 8 point readiness. When I'm recovered and feeling well, it shows 1. Really?" — Training Today, 2★, US, 2025-02-25 (id12353434632). [Source](https://apps.apple.com/app/id1507992127)
- "Whoop Without The Price Tag | Love it" — Training Today, 5★, US, 2025-12-04 (id13474082747). [Source](https://apps.apple.com/app/id1507992127)
- "I have been using the workout advisor recently to coach my swimming workouts, it’s been great how it generates a 30m-1hr swim that suits my readiness to train." — Training Today, 5★, US, 2026-04-03 (id13918518811). [Source](https://apps.apple.com/app/id1507992127)
- "My whoop is way more accurate and consistent" — PeakWatch, 2★, US, 2026-10-13 (id14659738387). [Source](https://apps.apple.com/app/id6478431075)

### Inferences
- Even the apps that *do* compute readiness lose lifters in two ways: they either don't know what was lifted (PeakWatch) or they treat lifting as overreaching (Gentler Streak).
- An app that owns the set log *and* the daily form signal answers a gap that users of both camps describe in their own words.

### Gaps
- SensAI returned only 6 reviews, so there is no usable signal on WHOOP-integrated AI coaches.
- FR samples for StrengthLog (2), Boostcamp (2) and Alpha Progression (13) are too small.
- Total store-rating counts for PeakWatch and SensAI were not captured.

## 3. Beyond the App Store: Reddit, feature boards, X

### Takeaway
Reddit (2026) shows three things:
- (1) **Wearable users mostly do not change a workout off a single morning score.** They trust their body and only back off after several bad days in a row.
- (2) **The most-upvoted asks are concrete:**
  - Hevy's BLE heart-rate feature that includes WHOOP (score 264);
  - automatic set/rep logging (Bevel board request, score 84);
  - muscle-group recovery.
- (3) **The "workout adapts to my recovery" niche is crowded with 2026 indie launches.** I saw at least 9 launch posts, most with low engagement.

X yielded almost nothing usable within budget.

### Cited Findings
**Sample:** 5 paid Reddit searches (2026 timeframe), 7 paid comment fetches, plus earlier free search files already on disk. The searches returned roughly 110 posts in total (see `social/rs_list.txt`).

**Do people actually change a workout because of recovery data?** Mostly no, or only on a multi-day trend.
- "Never on a single day. But I have eased down several times when things have looked off for more than 3 days in a row, despite feeling broadly okay." — r/AppleWatch, 2026-09-04. [Source](https://www.reddit.com/r/AppleWatch/comments/1w78byx/)
- "Most days it doesn't change the plan — it changes the *volume* or the ego on the first working set. … A single green/red morning number alone almost never cancels a session. A multi-day slide in my own trend + trash warm-up speed? Then I cut sets or swap hard intervals for easy." — r/AppleWatch, 2026-11-04. [Source](https://www.reddit.com/r/AppleWatch/comments/1w78byx/)
- "If it’s bad and you feel bad, you back off because you feel bad. If it’s bad but you feel fine, you train anyway. In both cases, how you feel is what actually determines what you do." — r/FitnessTrackers, 2026-09-04. [Source](https://www.reddit.com/r/FitnessTrackers/comments/1w77y2o/)
- Top answers on "Watch says fine, I feel wrecked: which do you trust?" (21 comments):
  - "Always trust your guts and take the watch´s high estimations as a mere hint" (score 15);
  - "Listen to your body. Your watch is a witness. Not a judge." (score 3);
  - "Love the get dressed, then warm up, then decide approach. It lets the warm up be the actual test instead of the number on your wrist" (score 2).
  - r/AppleWatchFitness, 2026-10-12. [Source](https://www.reddit.com/r/AppleWatchFitness/comments/1x47tvi/)

**The score never says what to do, and it is always red:**
- "I get a number every morning — readiness, recovery, whatever — and then... nothing. The app scores me and stops. It never says why it's low, or what habit is actually dragging it down, or what to change today. … does anyone else feel like the streak/ring stuff punishes you for taking a rest day?" — r/FitnessTrackers, 2026-09-11 (author discloses building an app). [Source](https://www.reddit.com/r/FitnessTrackers/comments/1wd7myv/)
- "it has only said I’m ready for a full workout once or twice. I generally weight train 3-4 times a week … I’d never workout if I listened to it!" — r/FitbitAir, 2026-11-25. [Source](https://www.reddit.com/r/FitbitAir/comments/1y50nyg/)
- "At that point it isn’t an indicator anymore, it’s a permanent alarm generator. A score that always says “you’re fried” says nothing at all" — r/FitbitAir, 2026-07-24 (score 11). [Source](https://www.reddit.com/r/FitbitAir/comments/1v53t5z/)
- "Looking at my monthly calendar, it’s basically only yellow. … it’s mentally draining to wake up to a yellow ring every morning." — r/bevelhealth, 2026-03-20 (score 9, 23 comments). [Source](https://www.reddit.com/r/bevelhealth/comments/1ryqgms/)
- "I slept over 9 hours. I feel fantastic … “29% Recovery Score”. How?!? … Bevel AI literally tells me “you’re just a swingy person”" — r/bevelhealth, 2026-12-05. [Source](https://www.reddit.com/r/bevelhealth/comments/1ydmo8c/)

**The wearable doesn't know what you lifted:**
- "Heavy deadlift days tank my HRV from 35 to 19 the next morning. … light upper body days barely move it. The stimulus matters way more than I expected and Fitbit never surfaces this because it doesnt know what you did in the gym." — r/QuantifiedSelf, 2026-04-11 (score 15; author links his own blog). [Source](https://www.reddit.com/r/QuantifiedSelf/comments/1sid6qa/)
- Garmin user's request: "App that integrates well with Garmin Connect? (Transfers info to inform Training Readiness and similar metrics) - App that allows easier programming of more complex weight lifting routines? (Linear progression, de-load weeks, etc)". Top reply, score 33: "No integration with garmin tho, so I just start an empty strength workout on garmin and don't log any lifts just so it can track my heart rate & body battery." — r/Garmin, 2026-09-01 (score 45, 73 comments). [Source](https://www.reddit.com/r/Garmin/comments/1w46xm3/)
- "Is there any way to sync fitness trackers like WHOOP, Fitbit, or Amazfit with this app instead of using an Apple Watch??" — r/Hevy, 2026-07-15 (score 7). [Source](https://www.reddit.com/r/Hevy/comments/1uxd3on/)
- "if you’re a Whoop and Hevy user, how do you track your workouts? What’s like the best way to do it?" — r/Hevy, 2026-04-12. [Source](https://www.reddit.com/r/Hevy/comments/1sj5l3p/)

**The most-upvoted concrete features:**
- Hevy "heart rate over Bluetooth", which pairs "Whoop, Amazfit, Fitbit, chest strap…": score 264, 69 comments, 2026-11-19. Its top comment (score 23) reports a failure: "when I finish the workout there is no data at all related to HR. Using Google Fitbit Air." [Source](https://www.reddit.com/r/Hevy/comments/1y09s39/)
- Bevel feature-board request "automatic rep and strength training logger" ("Detect when you start and finish a set, so no more tapping buttons mid-workout … Estimate how close you are to failure"): r/bevelhealth, 2026-12-02, score 84. It links feedback.bevel.health, and the post says WHOOP is bringing automatic exercise detection. [Source](https://www.reddit.com/r/bevelhealth/comments/1yb118i/)
- Muscle-group recovery:
  - "another training app I used would show you a recovery percentage next to muscle groups when you’re selecting exercises. it was huge for helping me pick muscles to train on a given day. Now I’m doing it just based on vibes" — r/Hevy, 2026-10-26. [Source](https://www.reddit.com/r/Hevy/comments/1xg9ivd/)
  - "A better recovery score (using muscle freshness)" — r/bevelhealth, 2026-11-14 (score 29). [Source](https://www.reddit.com/r/bevelhealth/comments/1xvud8y/)
  - "Muscle Recovery Details" — r/bevelhealth, 2026-12-01 (score 18). [Source](https://www.reddit.com/r/bevelhealth/comments/1ya5qr5/)
- Strong's muscle heat map, "one of the most requested feature": r/strongapp, 2026-07-23 (score 38). Replies are split: "something like a muscle heat map would be more gimmicky than useful to me" (score 8). [Source](https://www.reddit.com/r/strongapp/comments/1v4eg7s/)
- Progressive overload:
  - "How about giving them a feature to have progressive overload?" — r/Hevy, 2026-03-13 (score 55).
  - A reply describes a HevyGPT workaround. The counter-reply: "This is a good workaround, but it shouldn’t be a workaround. It should be something Hevy implements" (score 7). [Source](https://www.reddit.com/r/Hevy/comments/1rsxl9w/)

**Logging friction and the phone in the gym:**
- "can't find a way that isn't a chore … typing in every set during rest pulls me out of the session" — r/naturalbodybuilding, 2026-12-06 (165 comments). [Source](https://www.reddit.com/r/naturalbodybuilding/comments/1ydwwr1/)
- "The Apple Watch is kinda useless for weightlifting, isn’t it?" — r/AppleWatch, 2026-05-19 (score 59, 100 comments). Top replies:
  - "I just put it on “traditional strength training” and let it just track time calories and hr" (score 395);
  - "Hevy is all you need" (130);
  - "Keep my phone in the locker so I stay on task." (65).
  - [Source](https://www.reddit.com/r/AppleWatch/comments/1thkjna/)

**Competitor wave (2026 indie launches of "workout adapts to recovery" or watch-first lifting apps). Observed in my searches, not an exhaustive list:**
- Qway AI ("changes the workout when recovery is low", 2026-09-11). [Source](https://www.reddit.com/r/SideProject/comments/1wdujej/)
- Liftz ("scores your recovery before you train", 2026-11-25). [Source](https://www.reddit.com/r/promoteMyApp/comments/1y5jffs/)
- Badge & Brick ("adjusts your workout to your recovery", 2026-11-10). [Source](https://www.reddit.com/r/BeyondPower/comments/1xsk8wv/)
- VOROM (gym tracker that added Recovery/Strain/Stress, 2026-08-23). [Source](https://www.reddit.com/r/iosapps/comments/1vw4bsy/)
- Focal (workout + calorie + recovery, score 29, 110 comments, 2026-10-20). [Source](https://www.reddit.com/r/AppleWatchApps/comments/1xause1/)
- Incredible (readiness + fitness level, score 65, 2026-08-20). [Source](https://www.reddit.com/r/applewatchultra/comments/1vtscuo/)
- A one-time-purchase recovery app, "hated the subscription apps" (score 67, 2026-06-30). [Source](https://www.reddit.com/r/applewatchultra/comments/1uju0iv/)
- Cinder ("shows its working", 2026-08-18). [Source](https://www.reddit.com/r/the5krunner/comments/1vs3xbw/)
- FirstLift ("Adaptive workout tracking … Pay once", 2026-12-09). [Source](https://www.reddit.com/r/AppleWatchApps/comments/1yh1jqg/)
- Watch-first loggers:
  - Massiv ("I keep my phone in a locker"). [Source](https://www.reddit.com/r/AppleWatchApps/comments/1vfnlgj/)
  - Plus One ("The number to beat on your wrist"). [Source](https://www.reddit.com/r/AppleWatchApps/comments/1wzwnoz/)

**X (from earlier free search files only; no new paid X calls):**
- Most hits were crypto, "sleepagotchi" promotion, or off-topic.
- The one on-theme line is from a promotional account: "your apple watch, oura or whoop already tracks all your sleep data … there is only a number … so collecting data alone is useless" — @sahar1371ak, 2026-09-14. [Source](https://x.com/sahar1371ak/status/2099331234631483428)
- From a builder: "Every fitness app I’ve ever used, I eventually quit. … The problem is the apps became another job." — @DThompsonDev, 2026-09-25. [Source](https://x.com/DThompsonDev/status/2103475960058200327)

### Inferences
- The realistic behaviour to design for: "the score nudges volume or the first working set; several bad days in a row trigger a lighter session". A score that cancels sessions does not match how people behave.
- The niche is crowded with indie launches that get low engagement. Differentiation won't come from "it adapts to recovery" alone. It has to come from execution: a fast log, watch/BLE heart rate, believable advice, and the game/lifestyle layer.

### Gaps
- No X data was collected in this pass: the X endpoint's cost per call can exceed the $0.005 cap.
- Feature boards (Hevy, Strong, Bevel's feedback.bevel.health) were not fetched directly. Vote counts there are unknown; the Bevel board was seen only through Reddit.
- Reddit scores are small (mostly under 100), so these are signals rather than measurements.

## 4. Gamification: what keeps people, what feels childish, what lifestyle goals they ask for

### Takeaway
Gamification works when it is tied to the real activity and forgives rest. It fails when it punishes:
- lost streaks, especially paid streak restores;
- shaming notifications ("stop being lazy");
- no deload, vacation or injury mode;
- quests at 3 a.m.

Serious lifters and French users respond better to "fun, clear progress" (FR: *ludique*) than to an RPG skin.

Lifestyle quests (reading, stretching, steps, water, sleep) are asked for mostly by users of RPG-style apps (Arise, Leveling, Liftoff), and on rest days specifically.

### Cited Findings
**Counts (local dataset, 8,828 reviews dated 2025+, keyword):**
- "gamif/ludique": 40 reviews (Hevy 12, mostly French "ludique" praise; Liftoff 8; Arise 7).
- "childish/corny/cringe/gimmick/enfantin": 13 reviews (Liftoff 5, Arise 3).
- "streak": 66 reviews (Liftoff 28, Cal AI 13, Arise 6, Fitbod 6, Ladder 6).

Across both datasets, 21 reviews from 2025+ match lost/restore/rest-day streak wording (Cal AI 8).

**Too much, or childish:**
- "Way too gamified. In a way that is too overwhelming… I’m here to workout and log my workout. Why am I being told « it’s been 3 days you haven’t worked out, stop being lazy ». Have you ever heard of a deload ?" — Liftoff, 1★, BE, 2025-08-02 (id12966250390). [Source](https://apps.apple.com/app/id6448081563)
- "Not so adults have control but not so childish" — Liftoff, 5★, US, 2026-05-22 (id14092635277). [Source](https://apps.apple.com/app/id6448081563)
- "il n’y a pas l’aspect "jeu » que certaines applications utilisent et qui est franchement irritant." — Bevel, 5★, FR, 2026-08-03 (id14382625616). [Source](https://apps.apple.com/app/id6456176249)
- "It is simple, nothing too fancy, just what people need without gamifying everything" — Hevy, 5★, FR storefront (text in English), 2026-10-15 (id14668430064). [Source](https://apps.apple.com/app/id1458862350)
- "some of us don’t like the social/gamification stuff thrown into everything." — StrengthLog, 3★, US, 2026-09-27 (id14600019006). Also: "they made what was working worse by pushing social & gamification features to the top." — StrengthLog, 2★, US, 2026-09-18 (id14565972999). [Source](https://apps.apple.com/app/id1434229662)

**What works:**
- "gamifies weight-lifting without making it corny" — Arise, 4★, US, 2026-08-04 (id14385215490). [Source](https://apps.apple.com/app/id6743036247)
- "The way it gamifies fitness should be studied. I have gained 17 pounds of muscle in one year" — Fitbod, 5★, US, 2026-09-06 (id14518990657). [Source](https://apps.apple.com/app/id1041517543)
- "I’m usually not much for “gamification” in apps, but I have to admit that I get a kick out of the little encouraging comments and stars I get awarded." — Alpha Progression, 5★, US, 2025-08-12 (id13007826369). [Source](https://apps.apple.com/app/id1462277793)
- "I love how Gentler Streak combines a refined and elegant UI and gamification without being pushy or annoying." — Gentler Streak, 5★, US, 2026-01-28 (id13683918077). [Source](https://apps.apple.com/app/id1576857102)
- "Duolingo for working out" — Liftoff, 5★, US, 2026-11-10 (id14775337206). [Source](https://apps.apple.com/app/id6448081563)

**Streaks must forgive rest, illness, travel and injury:**
- "It doesn't give me a red 'X' or break my multi-day streak because I'm tired and need rest. Instead, it says: "Rest is part of the plan. See you tomorrow!"" — Gentler Streak, 5★, US, 2026-01-30 (id13691337113). [Source](https://apps.apple.com/app/id1576857102)
- "It has a well thought out streak system to keep you motivated that includes rest days." — Liftoff, 4★, US, 2025-04-09 (id12523312537). [Source](https://apps.apple.com/app/id6448081563)
- Paid streak restores (Cal AI):
  - "I lost my 60 day streak but I can restore it by paying $0.99! That is a disgusting business model" — Cal AI, 1★, CA, 2026-06-04 (id14143939828). [Source](https://apps.apple.com/app/id6480417616)
  - "I lost my 395-day streak. The app immediately asked for $10 to restore it. And it just kills my desire to use it from here on." — Cal AI, 4★, US, 2026-09-16 (id14557950442). [Source](https://apps.apple.com/app/id6480417616)
- Fitbod:
  - "I got an injury that kept me out of the gym for a week … which ruined the streak I was so proud of. … I’m begging for a vacation and/or injury mode." — Fitbod, 4★, US, 2026-09-02 (id14502860208). [Source](https://apps.apple.com/app/id1041517543)
  - "I’d love for there to be a vacation mode. I don’t want to lose my streak" — Fitbod, 5★, US, 2026-11-24 (id14829499335). [Source](https://apps.apple.com/app/id1041517543)
- "You cant fil it in a day later…" — Liftoff, 1★, BE, 2026-05-11 (id14053577773). [Source](https://apps.apple.com/app/id6448081563)
- Negative push notifications: "“You're about to wave adios to your streak…” Not ok. … my willpower works on POSITIVE reinforcement, not negative." — Gentler Streak, 4★, US, 2023-01-17 (id9517630241). [Source](https://apps.apple.com/app/id1576857102)

**Lifestyle quests and stats they ask for:**
- "It would be nice to be able to log things on REST DAYS to improve stats and hold people accountable for still doing things like stretching, reading, or meditating while giving the body time to recover." — Arise, 4★, US, 2025-10-10 (id13249403659). [Source](https://apps.apple.com/app/id6743036247)
- "if there could be quests for either everyday habits and routines or even steps to be more productive" — Arise, 5★, US, 2025-10-24 (id13308873772). [Source](https://apps.apple.com/app/id6743036247)
- "It would be kind of cool to have more pages read increase the intelligence stat." — Arise, 5★, US, 2026-11-06 (id14759198554). [Source](https://apps.apple.com/app/id6743036247)
- "Rest day missions tailored to keeping your body from falling back or locking up. Also some form of agility stretches like yoga, intellect activities like chess or book reading." — Leveling, 5★, US, 2025-05-05 (id12623055434). [Source](https://apps.apple.com/app/id6624294081)
- "Water Tracker … Step tracking synced with Apple Health … customizable number of rest days per week" — Liftoff, 4★, US, 2025-12-03 (id13471309132). [Source](https://apps.apple.com/app/id6448081563)
- Challenges between friends on "Best sleep consistency this week … 8,000–10,000 steps daily challenge" — Bevel, 5★, US, 2026-10-04 (id14626845101). [Source](https://apps.apple.com/app/id6456176249)

**From builders (r/gamification, 2026):**
- Ascend (a Solo Leveling-style fitness RPG, 5,000 users):
  - "Around 24% of registered users complete their first real workout";
  - "17% on iOS … complete at least one workout every week for their entire first month";
  - "25.9% on iOS" return in week 4;
  - "The progress is real, but the feedback is weak."
  - [Source](https://www.reddit.com/r/gamification/comments/1v2xfkm/)
- "XP and streaks get people through the first few weeks. After that, something else has to take over or they quit. The first thing that keeps people going is progress they can feel outside the app, like lifting more, running further or sleeping better." — 2026-12-04. Also: "Points that reset every day wear off." — 2026-11-15. [Source](https://www.reddit.com/r/gamification/comments/1xvex5o/)
- On skill decay in testing: "Some users liked it and some hated it, mostly leaning towards hating it." And: "if a person has only something like fitness goals, then most of the app is voided content." — 2026-07-08. [Source](https://www.reddit.com/r/gamification/comments/1uq5etm/)

### Inferences
- **For an "RPG lifestyle" app:**
  - XP should come from real, verifiable progress: PRs, volume, sleep regularity, steps.
  - Rest and recovery days must *earn* something (a recovery or mobility quest) instead of breaking a streak.
  - Never charge to restore a streak.
  - Offer vacation, illness and injury freezes.
  - Avoid shaming copy and night-time "urgent" quests.
  - Penalising decay is mostly disliked.
- **Keep the tone adult.** Liftoff and Arise reviewers flag "childish" and "corny". The project's tactical-HUD direction fits this better than a cartoon style.

### Gaps
- No direct data on Ascend's or Liftoff's churn beyond Ascend's self-reported numbers (founder post, unaudited).
- Sentiment classification here is manual. The keyword counts mix praise and complaints.

## 5. What French speakers say specifically

### Takeaway
French-speaking reviewers:
- Hevy is the default logger in r/FitnessFrance.
- They value "ludique" (fun, clear) and simplicity over RPG mechanics.
- They punish apps that are not in French (32 FR/BE/CH/CA reviews from 2025+ about missing or poor translation; Athlytic 7, Cal AI 7).
- They want Garmin and Strava links.
- They are price-sensitive: Bevel at €99/year is "trop cher", and WHOOP at "300e l'année" is used as the reference point.
- They value lifetime licences.

### Cited Findings
- "Hevy" was the most frequent answer in r/FitnessFrance threads:
  - "Hevy pour les exos et MyFitnessPal pour le suivi nutritionnel" (score 14);
  - "Hevy+whoop Nutrizione: Yazio";
  - "gros fichier excel".
  - 2026-03-03, 63 comments. [Source](https://www.reddit.com/r/FitnessFrance/comments/1rjm5gn/)
- "J'utilise Hevy la version gratuite est vraiment pas mal tu peux créer 5 workout" (score 18). Also: "Pour mes entraînements j'utilise excel". — r/FitnessFrance, 2026-05-24. [Source](https://www.reddit.com/r/FitnessFrance/comments/1tm3c7w/)
- "J'ai 2 ans de data sur mes entraînements et mon appli m'a jamais rien appris … j'ai stagné sur mon développé couché pendant 2 mois et l'appli m'a jamais rien signalé." Replies: "ce genre d'appli est juste faite pour logguer tes perfs, ce n'est pas un coach.." — r/FitnessFrance, 2026-03-25. [Source](https://www.reddit.com/r/FitnessFrance/comments/1s36pat/)
- "fixer des objectifs simples • voir les progrès dans le temps … idéalement être gratuite, ou avec une période d’essai … simple à utiliser, et pas trop bordélique" — r/FitnessFrance, 2026-07-02. [Source](https://www.reddit.com/r/FitnessFrance/comments/1ul9o1u/)
- "ludique" praise for Hevy, 10 FR/BE/CH reviews in 2026:
  - "Hevy me simplifie les séances d’entraînement et son côté ludique me motive." — Hevy, 5★, FR, 2026-09-08 (id14526246758).
  - "Le sport est devenu ludique, merci !" — Hevy, 5★, FR, 2026-09-05 (id14514302237).
  - [Source](https://apps.apple.com/app/id1458862350)
- "vous permet surtout d’avoir un suivi santé aussi poussé que Whoop (sans l’abonnement de location whoop à 300e l’année…)" — Gentler Streak, 5★, FR, 2025-02-15 (id12313000256). [Source](https://apps.apple.com/app/id1576857102)
- "l’application me dit en fonction de la qualité du sommeil de la nuit précédente si mon corps est prêt à se dépasser ou pas … L’application prend aussi en compte le cycle menstruel !" — Gentler Streak, 5★, FR, 2024-12-21 (id12087985391). [Source](https://apps.apple.com/app/id1576857102)
- "Seul point négatif est le prix de l’abonnement (99€/an) qui est trop cher" — Bevel, 4★, FR, 2026-05-20 (id14084555177). [Source](https://apps.apple.com/app/id6456176249)
- "je ne renouvèlerai pas mon abonnement car cette application n’est pas traduite en français." — Athlytic, 3★, FR, 2026-09-12 (id14539736212). And "une traduction en français me ferais mettre un 5emes étoiles et me fidéliserai à l’application payante." — Athlytic, 4★, FR, 2025-07-14 (id12891276746). [Source](https://apps.apple.com/app/id1543571755)
- "Après toutes ces années avec ma fidèle Garmin, l’absence d’un indicateur de forme sur l’Apple Watch était un vrai manque." — PeakWatch, 5★, FR, 2025-01-31 (id12251757334). [Source](https://apps.apple.com/app/id6478431075)
- "Si un cela devient compatible, je prendrais l’abonnement à vie." (Garmin) — Freeletics, 3★, FR, 2024-06-05 (id11345989762). [Source](https://apps.apple.com/app/id654810212)
- "J’en fait une utilisation quotidienne depuis maintenant 450jours d’après mon nombre de flamme. … Je demande juste un mode payant plus utile et je sors la carte bleu 🫣" — Liftoff, 5★, FR, 2026-07-19 (id14321408151). [Source](https://apps.apple.com/app/id6448081563)
- "quand on a une quête urgente a 3h du matin c’est pas trop possible" — Leveling, 4★, FR, 2025-04-08 (id12518369164). Also: "L’appli dit que je triche alors que non … On m’envoie des quêtes urgentes pendant mon sommeil c’est ridicule." — Leveling, 1★, FR, 2025-02-22 (id12340655391). [Source](https://apps.apple.com/app/id6624294081)

### Inferences
- For a French-first app, a complete and natural French UI is itself a selling point against Athlytic, Bevel and the US loggers.
- "Ludique + simple + progrès visibles" is the French phrasing of the value proposition, more than "RPG".

### Gaps
- r/FitnessFrance threads are small (≤63 comments).
- No French X or forum data (e.g. Doctissimo or Musculaction-style forums) was collected.

## 6. Ranked unmet needs and feature requests

### Takeaway
Ranked by volume and by how directly each need touches the "wearable + logger" case. Counts cover both review datasets, 2025+, 9,713 reviews, using the keyword regexes in `voc_needs.py`. They are approximate and include praise as well as requests.

### Cited Findings
| # | Need | Approx. count (2025+) | Where it concentrates | Example |
|---|---|---|---|---|
| 1 | Watch-based logging that works (start/log/adjust sets on the wrist, reliable HR sync) | 178 | Bevel 29, Strong 29, Hevy 26, Athlytic 20, Fitbod 15 | Alpha Progression id13659324645; Fitbod id14700655839 (sections 1-2) |
| 2 | Garmin (and other non-Apple wearables) integration | 98 (34 in loggers) | Bevel 43, Athlytic 17, Fitbod 9, Hevy 8 | Strong id14561774910; r/Garmin 1w46xm3 |
| 3 | Next-session targets / progressive overload / RPE-based next weight | 88 (praise + requests) | Hevy 24, Alpha Progression 11, Fitbod 8 | Boostcamp id14501106117; r/Hevy 1rsxl9w (score 55) |
| 4 | Lifting counted in strain/recovery (not HR only); set details passed to the readiness app | 25 (+14 in section 1's Bevel/Athlytic subset) | Hevy 8, Bevel 5 | PeakWatch id14323883688; Athlytic id14070887366 |
| 5 | Recovery that modulates rather than forbids (over-caution complaints) | 19 by regex (a lower bound; misses Bevel phrasing such as "stay on bed") | Gentler Streak 9, Athlytic 4 | Bevel id14533727606; r/FitbitAir 1v53t5z |
| 6 | Streak protection (rest days, vacation, injury, no paid restore) | 21 | Cal AI 8 | Cal AI id14557950442; Fitbod id14829499335 |
| 7 | RPE/RIR per set, logged with low friction | 17 | Hevy 7, Boostcamp 3 | Strong id14229911334; Hevy FR id14760669428 ("usine à gaz") |
| 8 | Deload / vacation / injury modes | 16 | Fitbod 10 | Fitbod id14443999457, id14502860208 |
| 9 | Muscle-group recovery map | 2 in reviews, but top Reddit asks (scores 29, 18, 38) | r/bevelhealth, r/Hevy, r/strongapp | r/Hevy 1xg9ivd |
| 10 | Explain the score, and say what to do today | 5 in reviews; strong on Reddit | Bevel | r/FitnessTrackers 1wd7myv |
| 11 | Lifestyle quests on rest days (reading, stretching, steps, water) | qualitative (RPG apps) | Arise, Leveling, Liftoff | Arise id13249403659 |
| 12 | French language | 32 FR-storefront reviews | Athlytic 7, Cal AI 7 | Athlytic id14539736212 |

Supporting evidence for rows 9-10 is in section 3. [Source](https://www.reddit.com/r/Hevy/comments/1xg9ivd/) [Source](https://www.reddit.com/r/FitnessTrackers/comments/1wd7myv/)

### Inferences
- Rows 1-3 are table stakes for any logger.
- Rows 4-5 are the founder's specific wedge: own the lift data, and turn recovery into a *modulation*.
- Rows 6 and 11 are where the game layer can differentiate.

### Gaps
- The regexes miss paraphrases and catch some praise. The ranking order is more reliable than the exact numbers.

## 7. Specific frustrations of people who combine a wearable with a separate workout logger

### Takeaway
Six recurring frustrations, in order of how often I saw them:
1. The phone has to stay in hand because the logger's watch app is missing or broken (or the user's watch is a Garmin).
2. Heart rate is not captured in the logger, or is lost.
3. The readiness app imports lifting as a bare "Traditional Strength Training" activity with no sets, so it reads lifting as cardio or as low strain.
4. Duplicate or overriding activities in Apple Health / Oura.
5. Two numbers that disagree (the readiness app says rest, the body says go), with no guidance on what to change *in the workout*.
6. Two subscriptions.

### Cited Findings
- (1) "faute d’intégration à Garmin, je suis obligée de garder mon téléphone pendant ma séance" — Hevy FR, id14696585654. [Source](https://apps.apple.com/app/id1458862350)
- (2) "the app no longer syncs heart rate with your workout" — Fitbod, id14747265724. [Source](https://apps.apple.com/app/id1041517543). Also the Hevy BLE HR thread's top complaint: no HR saved with Fitbit Air. [Source](https://www.reddit.com/r/Hevy/comments/1y09s39/)
- (3) "the muscular load is translated as cardio load" — Bevel FR, id14614419599 [Source](https://apps.apple.com/app/id6456176249). Also "only captures heart rate and duration" — PeakWatch, id14323883688 [Source](https://apps.apple.com/app/id6478431075). Also "Garmin doesn't use any of the strength data anyway." [Source](https://www.reddit.com/r/Garmin/comments/1w46xm3/)
- (4) "each set will get imported individually to Oura or Apple Watch" — Freeletics, id12659033478 [Source](https://apps.apple.com/app/id654810212). Also "one will override the other" — Fitbod, id14741611940. [Source](https://apps.apple.com/app/id1041517543)
- (5) "Fitbit never surfaces this because it doesnt know what you did in the gym" [Source](https://www.reddit.com/r/QuantifiedSelf/comments/1sid6qa/). Also "Today Hume said rest … Withings said Very Ready. Apple said Favorable/Ready." — Gentler Streak, id14615107929. [Source](https://apps.apple.com/app/id1576857102)
- (6) "sans l’abonnement de location whoop à 300e l’année" — Gentler Streak FR, id12313000256 [Source](https://apps.apple.com/app/id1576857102). Also "hated the subscription apps for recovery. So I built a one-time purchase app". [Source](https://www.reddit.com/r/applewatchultra/comments/1uju0iv/)
- Context from the sibling WHOOP note (not re-verified here):
  - WHOOP's API is read-only with no workout write-back.
  - WHOOP does not write Recovery/Strain/HRV to Apple Health.
  - Live HR is available only through BLE broadcast, which Hevy added in Nov 2026 (thread above).

### Inferences
- A V1 that reads the wearable's daily signal and owns the set-level log removes frustrations 3, 5 and part of 6.
- Live HR over BLE, which works for WHOOP, Garmin broadcast and chest straps, addresses 2 without any partner API.

### Gaps
- The WHOOP-specific API constraints come from the sibling note. Users' own WHOOP-app complaints were excluded by design.

## 8. What makes them love an app

### Takeaway
Six recurring reasons people give for loving an app:
- Speed and simplicity of logging, with "what I did last time" visible.
- Leaving the phone in the locker.
- Visible progress (graphs, PRs, "beat last time").
- A kind, non-shaming tone that respects rest.
- One app replacing several.
- Honest pricing: a generous free tier, a lifetime option, or even "let me pay you".

### Cited Findings
- "I like leaving my phone in a locker and running everything from my watch" — Fitbod, id13128481911. [Source](https://apps.apple.com/app/id1041517543)
- "It shows you what weight/reps you used for your previous workout, and auto-populates recommended increased weight/reps which are incredibly accurate for progressive overload" — Liftoff, 5★, US, 2026-02-17 (id13758023796). [Source](https://apps.apple.com/app/id6448081563)
- "Easily seeing how far I’ve progressed in a year is a real encouragement to keep going" — Alpha Progression, 5★, US, 2026-11-13 (id14785432945). [Source](https://apps.apple.com/app/id1462277793)
- "The emphasis on sustainable fitness is something that no other app seems to nail … I can still get insights into my activity without wearing my watch, thanks to step tracking" — Gentler Streak, 5★, US, 2026-01-27 (id13681820932). [Source](https://apps.apple.com/app/id1576857102)
- "The Fitbod + CalAI + MyFitnessPal combo is done." — Bevel, id14085712233. [Source](https://apps.apple.com/app/id6456176249)
- "No ads, no intrusions. … The free version is even better than any paid workout app I’ve ever used." — StrengthLog, 5★, US, 2025-06-06 (id12743421014). [Source](https://apps.apple.com/app/id1434229662)
- "I really like that the data is all stored locally in Apple Health too such that if I ever did stop using it, I still have all the history" — Gentler Streak, 5★, US, 2026-01-28 (id13686785167). [Source](https://apps.apple.com/app/id1576857102)

### Inferences
- Love comes from low friction plus felt progress plus respect. A game layer should amplify these and never add taps between sets.

### Gaps
- Love drivers were taken from 4-5★ reviews by reading, not by a statistical model.

## 9. Explicit "I would pay for X" / "I wish an app did X"

### Takeaway
47 reviews in the local dataset contain a conditional willingness to pay (29 of them from 2025+). They cluster on:
- integrations (Garmin, watch mirroring);
- small UX fixes (adjustable rest timer);
- a lower price (about $40 per year);
- trying before paying;
- removing ads.

The "wish" statements for the founder's concept are those in sections 1-3: recovery-adapted suggestions, muscle-recovery timers, deload and injury modes, and set targets.

### Cited Findings
- "If this were possible, I’d gladly be willing to pay the price" (Garmin) — Freeletics, CH, 2025-01-23 (id12222471601). [Source](https://apps.apple.com/app/id654810212)
- "Si un cela devient compatible, je prendrais l’abonnement à vie." (Garmin) — Freeletics, FR, 2024-06-05 (id11345989762). [Source](https://apps.apple.com/app/id654810212)
- "If this feature gets added, I would gladly pay the annual price." (adjustable rest timer) — Planfit, 4★, US, 2024-08-27 (id11660181137). Also "I'd pay for the pro version if it were cheaper, around $40 per year." — Planfit, 5★, US, 2024-08-23 (id11644186629). [Source](https://apps.apple.com/app/id1511876936)
- "Do this and I’ll be a customer!" (mirror the watch to the phone) — Athlytic, 4★, US, 2025-07-15 (id12892896557). [Source](https://apps.apple.com/app/id1543571755)
- "One of the things that I love (worth paying for) is the AI helping me determine what the weight for my sets." — Bevel, 5★, US, 2026-06-19 (id14199294652). [Source](https://apps.apple.com/app/id6456176249)
- "I’d even pay for a single week just to try it out, but not 3 months!" — Freeletics, 2★, US, 2024-09-11 (id11713446434). [Source](https://apps.apple.com/app/id654810212)
- "I would’ve been willing to pay to have ads removed, but there’s not even an option for that." — Leveling, 1★, US, 2025-07-25 (id12935469418). [Source](https://apps.apple.com/app/id6624294081)
- "si je change l’entraînement, je serai prêt à payer le prix pour." — Hevy, 5★, FR, 2026-02-14 (id13747349545). [Source](https://apps.apple.com/app/id1458862350)
- "I wish they had a patron so I could pay something for the free services they provide." — StrengthLog, 5★, US, 2026-01-20 (id13656240425). [Source](https://apps.apple.com/app/id1434229662)
- "my biggest wish is that it would sink too my WHOOP watch app. If this could happen, I would give five stars immediately." — Fitbod, id14416188024. [Source](https://apps.apple.com/app/id1041517543)

### Inferences
- Integrations unlock payment more often than "AI" does. Lifetime and one-time pricing keep coming up, from FR users and from indie competitors.

### Gaps
- These are stated intentions, not observed purchases.
- No price-point survey was done; the "$40/year" figure is a single review.

## 10. What this means for the first version (my inference, not data)

### Takeaway
A credible V1 for "create my workouts, track them according to my form, with game-style lifestyle goals" is:
1. a fast set logger the user owns;
2. one honest daily form signal that adjusts the session rather than cancelling it;
3. a forgiving, adult game layer.

WHOOP comes later, through BLE heart rate and an API read.

### Cited Findings
(Inference built on sections 1-9; each point links to its main evidence.)
- **Logging first.** Last time's numbers on screen, one-tap set entry, "next time" targets, optional RPE that costs no extra taps. Evidence: Hevy FR RPE friction id14760669428 and Strong id14843611486. [Source](https://apps.apple.com/app/id464254577)
- **Form signal = modulation, not prohibition.**
  - On a low day, suggest fewer sets, a lighter top set, or a mobility quest.
  - Act on multi-day trends, not one bad night.
  - Always let the user override.
  - Evidence: [Source](https://www.reddit.com/r/AppleWatch/comments/1w78byx/) and Bevel id14533727606 [Source](https://apps.apple.com/app/id6456176249).
- **Compute lifting load from the app's own sets × reps × weight (and RPE).** This is what HR-only apps miss. [Source](https://apps.apple.com/app/id1543571755)
- **Game layer:**
  - XP from real progress (PRs, volume, consistency, sleep regularity, steps);
  - rest and recovery days give XP through recovery quests;
  - streak freezes for vacation, illness and injury, never paid;
  - no shaming copy, no night-time quests;
  - an adult visual tone.
  - Evidence: [Source](https://apps.apple.com/app/id6480417616) and [Source](https://www.reddit.com/r/gamification/comments/1xvex5o/).
- **WHOOP later:**
  - Live HR over BLE broadcast; Hevy proved demand, score 264. [Source](https://www.reddit.com/r/Hevy/comments/1y09s39/)
  - Read the daily Recovery through the API (per the sibling note).
  - Write nothing back.
  - Until then, read Apple Health HRV/RHR/sleep and accept a manual "how do I feel" check-in.
- **French as a first-class language,** plus pricing that does not stack on top of a WHOOP subscription; a lifetime option is valued. Evidence: Athlytic id14539736212 [Source](https://apps.apple.com/app/id1543571755) and Gentler Streak FR id12313000256 [Source](https://apps.apple.com/app/id1576857102).
- **Not V1:**
  - a full AI coach (Hevy's AI Trainer backlash shows how much a mediocre one hurts);
  - automatic rep detection;
  - a Garmin integration (high demand, but a closed ecosystem).
  - Evidence: [Source](https://www.reddit.com/r/Hevy/comments/1rsxl9w/).

### Inferences
- The biggest risk is not demand but differentiation: at least 9 indie "adapts to recovery" apps launched on Reddit in 2026 to modest engagement.
- The combination of "my own program + form-based adjustment + adult RPG lifestyle layer + French" was not seen in any single competitor in this sample.

### Gaps
- No user interviews were done.
- No data on how many WHOOP owners also use a separate logger (the WHOOP researcher may have it).
- Gentler Streak's and Bevel's feature boards were not mined.
- X was not searched in this pass, because of the cost cap.
- **Total Treg spent by this researcher: about USD 0.0281.**
  - 97 App Store review pages × $0.00015 = $0.01455
  - 3 app searches × $0.00015 = $0.00045
  - 5 Reddit searches × $0.00188 = $0.0094
  - 7 Reddit comment fetches × $0.00053 = $0.00371
  - Every call cost at most $0.00188; the cost log is at data2/voc/cost.log.
