# 03 — La couche jeu (game designer's view)

State 2026-12-12. Tags: **[E]** = evidence from a file in the repo (file + section cited); **[J]** = my judgement. Every number marked [J] is a starting value to tune in `game_config`, not a fact.

## 0. What already exists in ASCENT (summary)

- **Avatar = sum of an append-only XP ledger** (`xp_events`); levels are derived (`100 × n^1.6`), so curves re-tune without migration [E: PLAN.md §2; `xp.ts`].
- **5 stats** Force, Moteur, Skill, Discipline, Mental + a /100 score (each stat capped at 20) [E: `types.ts`, `xp.ts`].
- **Run loop**: template (`baseXp`, `statWeights`) → roguelike modifiers + risk tier STANDARD→REDLINE → log → `computeOutcome` (XP by stat, level-ups, "flawless") [E: `run-generator.ts`, `scoring.ts`].
- **Records**: 9 hardcoded movements with Robin's targets; PR = fixed 40 XP [E: `records.ts`; `mock.ts` addRecord]. **Strength**: Epley e1RM, 30 vs previous-30-day trend, stagnation, double progression capped +5 % [E: `strength.ts`].
- **Season**: hardcoded 90-day protocol from 2026-07-13, 4 Hyrox phases, retest on day 90 [E: `season.ts`]. **Habits**: 6 × 10 XP, first check only, +10 full-journal bonus, savings goal [E: `habits.ts`].
- **Daily streak** counting runs, validated journals and "sea days" [E: `mock.ts` computeStreak]. **Voices**: Goggins/Robbins quotes, rule-based chat, "Oracle" weekly report, mood-based swap [E: `coaches.ts`, `comms.ts`, `analyst.ts`, `mission-advisor.ts`].

## 1. Engine inventory — keep / adapt / drop

| File | Verdict | Why |
|---|---|---|
| `xp.ts` | **Keep as-is** | Pure, tunable, ledger-friendly. Drop only the /100 `totalScore` from the UI (one hero number per screen [E: market report §4, rule 1]). |
| `strength.ts`, `exercises.ts` | **Keep as-is** | This is the "real progress" detector: e1RM trend, stagnation, next-set suggestion. Generalise the bodyweight ratios (built for Robin). |
| `records.ts` | **Keep the logic, drop the data** | `isImprovement`, `bestOf`, `formatDelta`, `parseTimeValue` are generic. `MOVEMENTS` targets and `HABIT_TARGETS` are Robin's. **Bug to fix [E: `isImprovement` returns true when `prevBest === null`]**: the first log of every exercise becomes a "PR" — in a new app that floods week 1 with fake records. First entry = *baseline*, not record. |
| `scoring.ts` | **Adapt** | Keep "performance → immutable outcome snapshot". Remove `riskMult`: today an incomplete run at a high tier loses up to 45 % of XP (`failPenalty`) [E]. That is a punishment, and it contradicts "light version = full credit". |
| `run-generator.ts` | **Drop for v1** | Risk tiers and rare/epic modifier rolls are casino mechanics; they reward pushing harder, the opposite of training to recovery [J]. Could return later as an opt-in "défi" that only adds, never subtracts. |
| `season.ts` | **Adapt** | Keep the idea (fixed length, phases, retest at the end). Replace the hardcoded start date and Hyrox phases with a per-user season generated with the AI plan. |
| `program.ts` | **Adapt** | Keep the `DayPlan` shape; the content comes from the AI-generated plan. |
| `mission-advisor.ts` | **Adapt** | Right idea (morning signal filters the plan), wrong action: it swaps a hard session for Zone 2. Evidence says *modulate* (fewer sets, lighter top set) rather than replace, act on multi-day trends, always allow override [E: WHOOP report §4 "Ils ne changent pas leur séance sur un seul chiffre"]. Remove the "5/5 → go up a risk tier" line. Input becomes the manual morning recovery. |
| `habits.ts` | **Adapt** | Keep "XP only on first check of the day" (anti-farming). Replace Robin's list (alcohol, visualisation…) with user-chosen lifestyle quests (sleep, steps, mobility). Drop savings (personal finance, off-scope). Replace emoji glyphs with icons [J: adult tone]. |
| `analyst.ts` | **Adapt** | Becomes the weekly review and the "toi vs toi" engine. Remove savings section. |
| `coaches.ts`, `comms.ts` | **Drop** | Real people's names and quotes in a commercial product is a rights question [J]; the tone ("everyone else is weak", "Stay hard") is the shaming register reviewers reject [E: VoC §4]. A future AI coach gets its own neutral voice. |
| `types.ts` | **Adapt** | Drop `BodyScan`/`ScanAnalysis` (body-rating worries: "body dysmorphia" [E: market report §2 Reddit]; body scan praised in only 2.1 % of 5★ reviews [E: §2]); drop `Equipment: "bateau"`. Add `RecoveryEntry`, `Quest`, `Freeze`, `Season`. |
| streak in `mock.ts` | **Adapt** | Already forgiving (sea days, today not counted until over). Generalise "sea day" into free freezes and move to a weekly unit (§2.5). |

## 2. The game system

### 2.1 Principle
XP only pays for things that happened in real life and that the user can feel outside the app. "XP and streaks get people through the first few weeks. After that… progress they can feel outside the app" [E: VoC §4, r/gamification]. So the XP layer is the *wrapper*; records and "toi vs toi" are the *content*.

### 2.2 What earns XP [J for amounts]
| Source | XP | Rule |
|---|---|---|
| Session done (planned or own) | template `baseXp` (ASCENT range) | Credit = blocks done vs **the version chosen today**. Intensity never multiplies XP, so there is no reason to ignore a bad recovery. |
| Light version done on a low day | **same as full** | Not a bonus (that would invite lying in the morning input), just equal. |
| Record (true PR, not baseline) | fixed, as ASCENT's 40 | e1RM PR, reps-at-weight PR, time/distance PR. Max a few per session to avoid spam. |
| Recovery quest on a rest/low day | small (habit-sized, ASCENT used 10) | Mobility 10 min, walk, stretching. Asked for explicitly by RPG-app users [E: VoC §4 Arise, Leveling]. |
| Lifestyle quests (sleep regularity, steps, mobility), entered manually | small, first check only | Max 3 active, user-chosen. |
| Morning recovery input | tiny, once/day | Rewards the habit of checking in, never its value. |
| Week held (§2.5) | weekly bonus | The main consistency reward. |

Never earn XP for: app opens, time in app, sharing, raw volume (rewards junk sets) [J].

### 2.3 Levels → "version"
One global level derived from the ledger (curve from `xp.ts`), shown as the hero number; stat levels one tap deeper. The level-up is checked and shown **at the weekly review**, not mid-set: "reward on a long time scale, daily stays soft" [E: market report §4 rule 3]. Caution [J]: "Version" is also the name of the competitor that inspired the project ("Version 2.0", market report §1) — pick another word (e.g. "Niveau", "Palier", "Saison 2 · Palier 4") unless Robin wants the echo.

### 2.4 The 5 stats — keep five, redefine from real data [J]
| New stat | Fed by (real data) | Replaces |
|---|---|---|
| **Force** | strength sessions + e1RM trend from `strength.ts` | Force |
| **Moteur** | cardio sessions, time/distance PRs | Moteur |
| **Mobilité** | mobility sessions and quests | Skill (gymnastics was Robin-specific) |
| **Régularité** | weeks held, sessions done vs plan (light versions count) | Discipline + Mental — matches the market report's option A, "mental" as a stat computed from behaviour [E: market report §2 "Corps + mental"] |
| **Récup** | morning input logged, sleep regularity, steps, rest-day quests | new — makes resting visible as progress |

Stats never decay: skill decay was "mostly hated" in testing [E: VoC §4].

### 2.5 Recovery and the bad day
Morning: 2 taps (Haute / Normale / Basse; optional WHOOP % typed) [E: WHOOP report §6 "deux taps"]. Rules [E: WHOOP report §4, VoC §10]:
- one low day → the session is offered in its **light version** (fewer sets, lighter top set) or swapped for a recovery quest;
- several low days → lighter session by default;
- the user can always override, with no warning copy;
- never a "give everything" quest on a red day [E: WHOOP report §3, WHOOP terms].
Doing the light version = full credit for the session, the stat and the week.

### 2.6 Consistency: the held week, not the daily streak
Unit = week: a week is "tenue" when the planned sessions are done (any version) — rest days are part of the plan, so they never break anything. Rationale: Liftoff is praised for "a streak system… that includes rest days", Gentler Streak for "Rest is part of the plan" [E: VoC §4]. Plus:
- free freezes for vacation, illness, injury (declared by the user, never paid) [E: VoC §4 Cal AI, Fitbod];
- logging allowed after the fact ("You cant fil it in a day later" is a complaint [E: VoC §4]);
- a broken run of weeks keeps its history ("meilleure série : 11 semaines").

### 2.7 Goals / quests
- **Weekly**: the plan's sessions + up to 3 lifestyle quests. Shown Monday morning, closed by the Sunday review.
- **Seasonal** (default 12 weeks [J]; ASCENT used 90 days [E: `season.ts`]): 2–3 measurable targets proposed by the AI from the user's baselines (e.g. a lift, a time, a held-weeks count), ending in a retest week, as ASCENT's TEST phase.
- **Lifestyle** (manual): sleep regularity, steps, mobility; small XP, first check only [E: `habits.ts` rule].

## 3. Anti-patterns (with evidence)

| Avoid | Evidence |
|---|---|
| Shaming copy / guilt notifications | "stop being lazy… Have you ever heard of a deload?" (Liftoff 1★); "about to wave adios to your streak… Not ok" (Gentler Streak) [E: VoC §4] |
| Paid streak restore | "I lost my 395-day streak. The app immediately asked for $10" (Cal AI) [E: VoC §4] |
| Punishments (XP loss, decay, failed-run penalty) | decay "mostly hated" [E: VoC §4]; ASCENT's own `failPenalty` [E: `scoring.ts`] must go |
| Night / "urgent" quests | quests at 3 a.m. [E: WHOOP report §4, Leveling]. Rule: no notification after the user's declared bedtime [J] |
| Always-"rest" verdicts | "I'd never workout if I listened to it!"; "mentally draining to wake up to a yellow ring" [E: WHOOP report §4]; Gentler Streak "scolds lifters" [E: VoC §2] |
| Comparison with strangers | Explicit consent required for WHOOP data; preference for personal progress [E: WHOOP report §6 "Non: classements entre inconnus"] |
| Childish / too much game | "childish/corny" 13 reviews (Liftoff, Arise); "gamifies… without making it corny" praised; StrengthLog users dislike gamification pushed to the top [E: VoC §4]. Calm progression rules: one hero number, words for states, accent <10 % of screen, a ring that fills rather than XP bars and badge grids [E: market report §4]. Finch proves a game can be calm (4.95) [E: §4]. |
| Loot / rarity rolls | [J] reads as casino; drop `run-generator.ts` |

## 4. The long game

- **Month 1** [E: VoC §4]: XP, held weeks, first true PRs carry it. Ascend's self-reported week-4 return is 25.9 % on iOS (unaudited) — the first month is the cliff.
- **Month 3**: season end. Retest week, then a **season card**: start vs end per target. "Toi vs toi il y a 3 mois": `analyzeExercise` already compares last 30 days to the previous 30 [E: `strength.ts`]; extend to 90 days. This is the "progress you feel outside the app" moment.
- **Month 12**: the **book of records** (every PR with date and delta, `formatDelta` exists [E: `records.ts`]), the archive of 4 seasons, longest run of held weeks, a year card. New season = new targets from the AI based on what moved and what stalled (`stagnating` flag [E: `strength.ts`]).
- Never reset levels or prestige [J]: the history *is* the reward for an adult; a reset says "your year doesn't count".

## 5. Reward moments and the share card [J, built on E]

- **True record**: at the end of the set, a short, dry moment: value, delta vs previous best, date of previous best. Hevy's "stupid gold medals… for PRs" are loved [E: market report §2] → a sober medal per PR, no confetti.
- **Level up**: at the weekly review, one line + the ring closing.
- **Season end**: full-screen summary, then the card.
- **Share card shows**: season name and dates, 2–3 headline deltas ("Squat +12,5 kg", user's real numbers), sessions done, weeks held, level. **Does not show**: body photos, weight, recovery scores or any WHOOP data/branding (forbidden in ads without agreement [E: WHOOP report §3]), any ranking. Format: one calm background, legible small [E: market report §4 store rules].

## 6. Tone — adult lifestyle voice (FR microcopy)

1. Jour bas : « Forme basse ce matin. On garde la séance, en version légère — elle compte pareil. »
2. Override : « Compris, séance complète. Écoute-toi pendant l'échauffement. »
3. Repos : « Jour de repos. Dix minutes de mobilité si l'envie est là, sinon à demain. »
4. Record : « Nouveau record : 82,5 kg × 5. Ton meilleur datait du 3 octobre. »
5. Semaine tenue : « Semaine tenue — la 6ᵉ d'affilée. C'est ça, la vraie progression. »
6. Gel : « Pause blessure activée. Ta série t'attend, soigne-toi d'abord. »
7. Retour après une absence : « Content de te revoir. On reprend où tu en étais, en douceur. »
8. Fin de saison : « Saison 1 bouclée. Il y a 12 semaines, tu tirais 100 kg. Aujourd'hui, 117,5. »
(Numbers in 4 and 8 are placeholders for the user's own data.)

## 7. Open points for Robin
- The WHOOP report puts "Coach IA" out of v1 [E: §6] while the founder wants AI-generated plans: the game layer works either way (plans can be templates first).
- The word for the level ("version" collides with the competitor's name).
- Season length (12 weeks proposed, ASCENT used 90 days).
