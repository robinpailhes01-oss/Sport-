# 01 — Daily loop and retention

*Lens: what makes the app opened every day and kept after 30 days. Written 2026-12-12. **[E]** = evidence (file § given), **[J]** = my judgement. Sources: `reports/Apps sport IA marché et lancement.md` (= R1), `reports/Process app iOS WHOOP et distribution.md` (= R2), `research_notes/Process app iOS WHOOP et distribution/voice_of_customer_wearables.md` (= VoC), `research_notes/Apps sport IA marché et lancement/reddit_x_feedback.md` (= RX), `docs/decisions.md`.*

**Thesis.** The habit is not "open the game", it is "log my training faster than anything else, and see that I'm progressing". The game, the AI and the recovery check-in are amplifiers of that loop, never steps inside it. [E] Love drivers in loggers = speed, last time's numbers on screen, visible progress, respect (VoC, "Love drivers" l.453-470: "A game layer should amplify these and never add taps between sets"). [E] XP/streaks carry only "the first few weeks"; what takes over is "progress they can feel outside the app" (VoC l.330; RX l.349).

## 1. The daily loop, screen by screen

| Moment | Screen | User does | App gives back | Cost |
|---|---|---|---|---|
| Morning | **Check-in** (from the one daily notification, at a time the user chose, or a home-screen widget) | Taps one of 5 feelings (Épuisé → Au top). Optional: types his watch score 0-100 on a numeric pad (the app remembers "I use a score" and opens the pad first next time) | One sentence + the concrete effect on today: "Forme basse 2e jour → séance gardée, 1 série de moins sur squat et développé, 1re série lourde −5 %. [Ignorer]". 7-day trend line underneath | 2 taps, ~5 s |
| Before training | **Aujourd'hui** (home) | Taps "Commencer" | Today's session card, with the check-in adjustments shown as a visible diff (struck-through set) | 1 tap |
| During | **Séance en cours** | Each set row is prefilled (last time's weight × reps, or the progression target). One tap on the check = logged as shown. Different? ± steppers (2.5 kg / 1 rep), never the keyboard | Rest timer starts by itself (local notification at the end, R2 §6); a medal appears *on the set* the instant it's a record; after an exercise's last set, three optional chips "Facile / Juste / Dur" (ignored = nothing asked) | **1 tap per set** |
| After | **Récap** (one screen) | Reads, taps "Terminer" (share card optional) | XP split by *why* (record, volume vs last time, plan kept); stat changes; **next-time targets already written** ("Prochaine fois : 82,5 × 8") | ~10 s |
| Rest day | **Aujourd'hui** | Check-in as usual; optionally ticks one recovery quest (mobility 10 min, walk) | "Repos prévu. Ça compte." Streak intact; the quest gives a little XP | 2-3 taps |
| Evening | Nothing by default | If plans changed: "Demain pas dispo" (1 tap) | The week is reshuffled silently, no reproach | 0-1 tap |
| Sunday | **Ma semaine** (30-second recap) | Swipes through | Sessions kept, tonnage, records, form trend vs performance, next week preview | ~30 s |

Design rules behind it:
- [E] One-tap set + prefilled numbers + next-time target is need #3 and the main "love driver" (R2 §4 table rows 3, 7; §6 "Construire"). RPE must cost zero extra taps: Hevy's per-set RPE was called "une usine à gaz : 3 actions supplémentaires par série" (R2 §4 row 7). Hence the per-exercise optional chips, not per set.
- [E] Recovery must **modulate, never forbid**: "A single green/red morning number alone almost never cancels a session" (R2 §4 "Ils ne changent pas leur séance"); "always rest" apps get "I'd never workout if I listened to it!". Product rule from R2: low day = fewer sets / lighter first heavy set / mobility quest; several low days = lighter session; always overridable.
- [J] **The check-in survives only if it visibly changes something.** Every check-in returns a consequence, even "Forme OK → séance telle quelle, vise le record au squat".
- [J] **The plan stays stable inside a block** (4-6 weeks) so "beat last time" exists. The AI works at block boundaries and on request.
- [E] Watch logging is need #1 (R2 §4) but native; [J] v1 compensates with screen awake, big targets, rest notification.

## 2. "Why I can't delete it": accumulated value, shown

Lock-in by value, never by hostage. [E] "I really like that the data is all stored locally in Apple Health too such that if I ever did stop using it, I still have all the history" (Gentler Streak 5★, VoC l.467). So export is free and visible; the switching cost is the *meaning* the app adds, not the rows.

| Accumulated value | How it is shown | Why it's costly to leave |
|---|---|---|
| Full set history | "Mon carnet" header: "142 séances · 3 118 séries · depuis le 4 janv." | Re-typing months into another app is impossible |
| Records | Records wall per exercise with date and the session it came from; per-exercise curve titled in words ("Squat : +12,5 kg en 10 semaines") | [E] Records/curves praised (R2 §6, WHOOP PR update 53 votes); "I can see my progress" = 26.7 % of 5★ (R1 §2) |
| Plan memory | **"Ce que le coach sait de toi"**: editable list (genou gauche fragile, pas de barre le mardi, préfère 45 min, a calé au développé en mars → bloc décharge) | [E] Most-requested missing thing: a coach that remembers and explains (23.1 %, R1 §2). A new app starts amnesic |
| Form ↔ performance | After ~6 weeks: "Quand ta forme est < 40, ton volume baisse de X %" (computed from *his* data, only shown once enough points exist) | [J] A personal insight no other app has, because nobody else has his manual check-ins + his sets |
| Slow level / stats | Level moves weekly-monthly, not daily | [E] Design rule 3, long-horizon reward (R1 §4). Months of level = sunk value |

[E] The flip side is fatal: "I had dozens of workouts saved and when I got a new phone, they all got deleted" (Gymverse 1★, app_store_reviews.md l.162). **R2's v1 is local `expo-sqlite` without an account (R2 §6). Fine for Robin alone; before the 10-50 beta, a backup/restore path is mandatory** [J]. Note R2 §3 table: Apple Health data must not go to iCloud (5.1.3); manual entries + sets should go through the planned Supabase backup. To decide with the tech owner.

## 3. Week 1, week 4, month 3

- **Week 1: activation.** Goal: first session logged within 24 h. Onboarding asks for the current working weight on 3-5 main lifts so session 1 already has "last time" numbers (prefill from day one). Day 1 entries are *baselines*, not fake records [J: fake PRs cheapen the medal]. Early levels come fast (ASCENT engine). End of week 1 = first Sunday recap. [E] Benchmark to beat: Ascend, 24 % of sign-ups finish a first real session (self-reported, R2 §4 "Le jeu").
- **Week 4: the novelty cliff.** XP alone fades here (VoC l.330). What must take over: (a) visible overload ("Développé +5 kg depuis le début"); (b) the first block ends and the AI proposes block 2 *with reasons in his own numbers* (1 sentence each, editable, can be turned off: R1 §5 step 2); (c) a **weekly** streak (weeks with planned sessions kept), rest and injury never break it, freeze is free (R2 §4; Cal AI paid restore "kills my desire to use it", VoC l.308). [E] Ascend: 25.9 % back at week 4 on iOS (self-reported).
- **Month 3: identity.** Records curves worth being proud of; form-vs-performance insight; AI-proposed deload when the multi-day trend drops; a personal goal as a quest ("Objectif 100 kg : 87,5 aujourd'hui"); a 4-week challenge as an in-app event (R2 §5). [J] The app stops being "a game" and becomes "my log that understands me".

## 4. Three beta metrics

Counted in **training weeks**, not daily opens: rest days are legitimate, so DAU would punish the behaviour we want.

| Metric | Definition | Benchmark found | Beta target |
|---|---|---|---|
| Activation | % of testers who log a full session within 24 h of install | None (R2 §5 "Mesurer": "fixe le tien en bêta"); Ascend 24 % of sign-ups (R2 §4) | [J] ≥ 60 % (hand-recruited testers) |
| Week-4 training retention | % of testers logging ≥ 1 session in week 4 | Ascend 25.9 % W4 (self-reported); market D7 ~8 % Health & Fitness, D1 20-27 % (Adjust, R2 §5); Quittr: 92 % gone by day 30 (R1 §2) | [J] ≥ 40 %; alarm below 26 % |
| Loop friction | Median seconds per set logged + % of sessions with zero keyboard use; crash-free sessions | Crash-free ≥ 99.9 % (R2 §5, market median 99.95 %); no benchmark for log time | [J] < 2 s per set, ≥ 80 % keyboard-free sessions, ≥ 99.9 % crash-free |

Secondary: % of check-ins done before a training session (does the check-in live?). [E] R2 §5: at 30 days, if retention is missing, "répare l'activation avant toute promo".

## 5. Top 5 reasons to delete, and the prevention

1. **Logging is slower than paper / Hevy** ("the apps became another job", RX l.74; "If I have to go through 4 menus… uninstalling", RX l.228). → One tap per set, prefilled, no keyboard, no game screen between sets, rewards only in the recap.
2. **Lost data or bugs** (reliability = 40 % of 1-3★; login/lost data 13.2 %, R1 §2 and app_store_reviews.md l.61-72; Arise: 124 of 350 low-star after one release). → Autosave on every tap, backup before beta, free export, every update via TestFlight first (R2 §5).
3. **Shame and punishment**: broken streaks, "stop being lazy", paid restores, guilt pushes (R2 §4 "Le jeu"; VoC l.304-313). → Weekly streak, rest counts, free freeze (vacation/injury/illness), max one notification a day at his chosen time, positive wording only, no quest at night.
4. **Advice that's wrong for him**: "always rest" recovery, generic AI, plan he can't change (29 % of 1-3★ are about the product; 9.5 % generic AI, R1 §2; Gentler Streak "all it does is scold me", VoC l.161). → Recovery modulates and can be ignored; every AI choice explained in one sentence with his numbers; everything editable; AI can be switched off.
5. **Money surprise** (42 % of 1-3★, R1 §2). Not relevant to TestFlight, decisive after. → Price stated early, paywall closable, reminder before trial ends (R1 §5 step 3); never charge for a streak.

## 6. What to cut (looks attractive, hurts the loop)

- **Daily login rewards, daily mandatory quests, streak-loss warnings.** [E] "Points that reset every day wear off" (VoC l.330); urgent quests at 3 am (R2 §4).
- **A new AI-generated workout every day; AI chat as home; AI pop-ups mid-session.** [J] Destroys "beat last time". [E] "Constant popups from a worthless AI Coach" (R1 §2).
- **Multi-field morning form (sleep, HRV, soreness…) and mandatory per-set RPE.** [J] Breaks the 10-second rule; [E] Hevy RPE backlash (R2 §4).
- **Badge grids, XP bars everywhere, cosmetics shop, leaderboards with strangers, social feed.** [E] R1 §4 rules 4-5, R1 §5 "À éviter". A share card is enough.
- **Body scan, nutrition, mental coach.** [E] 2.1 % of praise for scans; no demand for mental (R1 §2). [J] Nutrition (15.3 % of requests) is a second product.
- **Review prompt before value.** [E] Only after a completed session (R2 §5).

**Open point for Robin (not decided):** R2 §6 says "Pas en v1 : Coach IA", while decisions.md (2026-12-13) puts an AI that builds plans in the product. This loop resolves it: the AI writes and revises *plans* (onboarding, block end, on request), never sits between sets.
