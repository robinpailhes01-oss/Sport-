# 04 — User advocate: would anyone switch, and what is the smallest v1 worth TestFlight?

*Written 2026-12-12 by a critic agent. Sources: `reports/Apps sport IA marché et lancement.md` (R1), `reports/Process app iOS WHOOP et distribution.md` (R2), `research_notes/Process app iOS WHOOP et distribution/voice_of_customer_wearables.md` (VoC), `research_notes/Apps sport IA marché et lancement/` `app_store_reviews.md` (ASR), `reddit_x_feedback.md` (RX), `app_store_landscape.md` (ASL), `docs/decisions.md` (DEC). **[E]** = evidence (source + section). **[J]** = my judgement. Every count below is from those notes; I add no new numbers.*

**Bottom line [J].** The idea as stated ("AI plans + game + lifestyle + manual recovery") is a feature bundle, not a reason to switch. Every piece already exists somewhere for free or cheap. The one thing nobody does well is **turning "how I feel today" into a concrete change to *today's* sets, inside a logger as fast as Hevy, without guilt**. Build that, make it Robin's daily habit, and keep AI and the game as thin layers until they earn their place.

---

## 1. Three personas

| | **A. "Robin" — the equipped lifter (FR)** | **B. The Hevy loyalist** | **C. The planner-averse returner** |
|---|---|---|---|
| Who | Lifts 3-5×/week, wears WHOOP/Watch/Garmin, French, pays for one subscription already | Intermediate/advanced, runs a known template, logs everything | Beginner or returning after a break, 25-45, doesn't want to design a program |
| Current tools | Wearable app + Hevy (or notes), sometimes pastes sets into WHOOP's AI. "Hevy + coller ses séries dans l'IA de WHOOP" (R2 §4, r/whoop post at 70 votes) [E] | Hevy free / Strong / notebook / Excel. r/naturalbodybuilding thread: Hevy 88 pts, Strong 45, notebook 41 (RX §1) [E]; FR: "Hevy… gros fichier excel" (RX §1) [E] | ChatGPT plan, Fitbod, or a random TikTok program; "Débutant, 90 jours guidé par IA" (RX §1) [E] |
| Job hired for | "Tell me how to adjust *today's* session to my state, and keep my lifts in one place" | "Log a set in one tap, show me last time, show me PRs" | "Tell me what to do today and show me I'm progressing" — 34.9% of 5★ praise "plan made for me" (ASR §10) [E] |
| Would switch if | Recovery input changes the workout (volume/first set), not just a score; one app instead of two; French; honest price. VoC §7: "two numbers that disagree… with no guidance on what to change *in the workout*" [E] | Almost nothing. Maybe: progressive-overload targets done natively (r/Hevy 55 pts, "it shouldn't be a workaround", VoC §3) [E] | A plan that feels made for them, editable, explained, in French, no paywall ambush |
| Quits when | Phone must stay in hand (VoC need #1, 178 reviews, R2 §4) [E]; app says "rest" every day (R2 §4) [E]; double subscription (VoC §7) [E] | Logging gets slower ("3 actions supplémentaires par série", R2 §4) [E]; "AI slop" (RX §1) [E] | Generic/wrong AI plan (Fitbod "22 x 20 in four sets", RX §1) [E]; surprise charge (42% of negative reviews, R1 §2) [E]; XP wears off after "the first few weeks" (RX §1) [E] |

**[J]** A is the right user zero (DEC 2026-12-12). B is the wrong target: do not try to steal them in v1. C is where the AI plan is actually wanted (RX §1 inference: AI accepted "mostly by beginners who do not want to plan") — which conflicts with A. Pick A for TestFlight; treat AI plans as "a starting template A edits", not a coach.

---

## 2. The switching test

| Alternative | Honest reason a user stays [E unless marked] | What this app must do strictly better [J] |
|---|---|---|
| **Hevy free** | Free, fast, French, "la moins bloat" (RX §1); 4.9★ with 12,696 FR ratings, 0% distrust signal in very negative reviews (R1 §1-2); PR medals already deliver the game dopamine (RX §1); now has Hevy Trainer AI and "Hevy in ChatGPT" (809 pts, RX §1); BLE heart rate incl. WHOOP (264 votes, VoC §3) | Be **as fast** at logging (non-negotiable), then add the one thing Hevy lacks: today's state → today's prescription (sets/load adjusted, overridable). If logging is slower than Hevy, nothing else matters. |
| **Strong** | Simple, lifetime licence $79.99-99.99 (R2 §4); users already own their history | Same as Hevy + "set targets for the next workout" done for you (Strong reviewers ask for it, R2 §4 need #3, 88 reviews). Offer import or easy re-creation of templates. |
| **Fitbod** | Generates sessions + muscle recovery map; a beginner who doesn't want to plan likes it (RX §1) | Plans the user can edit without fighting ("I'm having to change reps and weights on almost every exercise", RX §1); far cheaper than €81.99-99.99/yr (R1 §1); visible "why". |
| **Liftoff** (and FR clones Fibi, IRONIQ, LEVELING) | Ranks give a "dopamine hit every time the bar goes up" (RX §1); Liftoff has 8,554 FR ratings untranslated (R1 §1) | Adult, forgiving game tied to real lifts, no "stop being lazy" (R2 §4), no paywall trap ("$80" ×19 in Liftoff low-star reviews, ASR §5). Game must reward rest and adjusted days. |
| **ChatGPT plan + notes app** | Free; power users feed it their own rules and get good results (RX §1, HevyGPT example); many reviewers say "ask chatgpt" instead of paying (ASR §6) | Memory + execution: the plan lives where you log, remembers last session and injuries (LLM "finira par oublier… blessures", RX §1), auto-progresses. A chat that writes a PDF is not a product. |
| **Wearable's own app** (WHOOP, Bevel, Garmin) | Already paid; WHOOP added AI-built sessions, PR trends, and ships MotionTrace (auto set/rep detection, 200+ exercises) in Feb 2027 (R2 §3) | Do what WHOOP did **not** announce: multi-week progression and a real forgiving game (R2 §3). And respect the score as "a witness, not a judge" (R2 §4) instead of nagging. Never position as "WHOOP is bad at lifting" (R2 §3). |

**[J] Verdict:** strictly better is achievable on one axis only — *readiness-adjusted prescription inside a fast logger*. On logging speed alone you tie Hevy at best; on AI you tie ChatGPT; on game you tie Liftoff.

---

## 3. The promise (FR)

1. « Ta séance s'adapte à ta forme du jour. Tu notes, elle ajuste, tu progresses. »
2. « Le carnet de muscu qui écoute ta récup, sans jamais te culpabiliser. »
3. « Ton programme, ton rythme : l'IA l'écrit, ta forme l'ajuste, tes records le prouvent. »

**Pick: n°1** [J]. It names the only defensible gap (VoC §1 takeaway: "a workout logger that *uses* recovery to adjust the session"), it is testable by Robin in one morning, and it avoids the two weak words "IA" (actively disliked by lifters, RX §1; "AI slop", ASR §2) and "jeu" (unproven for this audience, R2 §4). #3 tries to say everything, which is the current problem. #2 is a good App Store subtitle variant. Avoid "upgrade ton corps" (taken by Version 2.0, R1 §1) and any WHOOP mention (WHOOP terms, R2 §3; Apple 4.1c, R2 §5).

---

## 4. Minimum lovable v1 (TestFlight, Robin + 10 testers)

### Must-have (8)

| # | Item | Evidence |
|---|---|---|
| 1 | **Set logging in one tap, last time's numbers pre-filled, works offline, no account** | Love driver #1 (VoC §8); "typing in every set… pulls me out of the session" (VoC §3); R2 §6 |
| 2 | **Create/edit own templates** (exercises, order, sets) — French exercise names | Customization = 11% of negative reviews (R2 §6); FR language complaints 11.1% (R1 §2) |
| 3 | **Morning check-in in ≤2 taps**: score 0-100 from any device *or* feeling 1-5, plus optional "jambes lourdes / douleur" | DEC 2026-12-13 (manual recovery); R2 §6 |
| 4 | **The adjustment**: low day → fewer sets / lighter first working set / swap to mobility; multi-day low → lighter session; always overridable, with a one-line "why" | "changes the *volume* or the ego on the first working set" (VoC §3); "never on a single day" (VoC §3); anti-"always rest" (R2 §4) |
| 5 | **Next-session targets** (simple progressive overload) shown at the end | Need #3, 88 reviews (R2 §4); r/Hevy 55 pts (VoC §3) |
| 6 | **PRs + per-exercise curve** | "visible progress" 26.7% of 5★ (R1 §2); WHOOP PR update 53 votes (R2 §6) |
| 7 | **AI plan starter**: one-shot generation of a 4-8 week template from a short form, then it becomes a normal editable template. No chat coach. | DEC 2026-12-13 (AI is in); AI accepted when it plans for non-planners (RX §1); hated when it hallucinates or can't be turned off (RX §1) |
| 8 | **Thin forgiving game**: XP on real sets/PRs + check-ins, rest days count, streak freeze free, no shaming notifications | R2 §4 table; Cal AI paid streak restore = 1★ (R2 §4) |

Plus non-feature basics: rest timer with local notification (R2 §6), crash-free ≥99.9% (R2 §5), Sentry.

### Tempting but not v1

| Item | Why not yet |
|---|---|
| Chat AI coach | "Whoop AI is legit slop" 164 pts; "How do I make AI coach stop?" 128 pts (RX §1); 9.5% of negatives = generic AI (R1 §2) |
| Avatar/RPG skin, 5 stats, lifestyle quests beyond rest-day mobility | Lifestyle quests asked mostly by RPG-app users (VoC §4); FR prefer "ludique" over RPG (VoC §5); XP fades after weeks (RX §1) |
| Apple Health / WHOOP / Garmin | DEC: later; Health = v1.1 (R2 §6); WHOOP API 10-member cap, strict terms (R2 §3) |
| Apple Watch app | Need #1 (178 reviews) but native Swift (R2 §4) — the biggest *real* gap, scheduled for later, not ignored |
| Muscle heat map, body scan, leaderboards, nutrition, mind, accounts, paywall | Heat map "gimmicky" (VoC §3); scan 2.1% of 5★ + dysmorphia backlash (R1 §2); no demand for mind (R1 §2); paywall not needed for internal TestFlight (R2 §6) |

### Riskiest assumptions → cheapest test

| Assumption | Cheapest test (Robin = user zero, then 10 testers) |
|---|---|
| **People will enter recovery manually every morning** | Before any code: Robin logs score + feeling in Notes for 14 days. In beta: check-in rate on training days, D1-D14. [J] If Robin misses >3 of 14, the premise is wrong. |
| **The adjustment is useful, not ignored** | Count overrides vs accepts. If testers override >70% (my threshold, not sourced), the rules are wrong or the feature is noise. Ask: "did it change what you did today?" |
| **Logging is as fast as Hevy** | Robin times one full session in Hevy vs the app; testers who already use Hevy do one session in each. Taps per set. |
| **AI plan beats a free template** | Wizard-of-Oz: for 5 testers, Robin generates plans with ChatGPT + a fixed prompt, imports them by hand. If they edit >half the exercises, AI adds nothing over templates. |
| **The game moves behaviour for adult lifters** | A/B by hand: 5 testers with XP visible, 5 hidden (setting). Compare W2-W4 sessions. Ask if they'd miss it. |
| **Robin keeps using it** | The real gate: 4 consecutive weeks of Robin logging every session *in this app, not Hevy*. If he drifts back to WHOOP+Hevy, stop and ask why. |

Beta metrics (from R2 §5): first session within 24h, D1/D7 return (category ~20-27% / ~8%), crash-free ≥99.9%, top 3 frictions.

---

## 5. Red flags and how to defuse them

| Red flag | Evidence | Defuse [J] |
|---|---|---|
| **"Adapts to recovery" is crowded** | ≥9 indie launches in 2026, mostly low engagement (VoC §3) | Compete on execution of the adjustment (concrete set changes + multi-day trend + override), not on the claim. Test with Robin before positioning. |
| **AI plan generation is a commodity and disliked by lifters** | ChatGPT free; "ChatGPT => poubelle" (RX §1); Hevy, WHOOP, Fitbod all have AI (RX §1, R2 §3) | AI as invisible starter + progression engine with deterministic rules; never market "IA" first; always editable and switch-off-able. |
| **R2 vs DEC conflict** | R2 §6 says "Pas en v1: Coach IA"; DEC 2026-12-13 says AI is part of the product | Reconcile: one-shot plan generation (in), chat coach (out). Robin should confirm this split. |
| **Manual entry friction** | Need #1 is "my watch should do it" (R2 §4); apps "became another job" (VoC §3) | 2 taps max, widget/notification at wake-up, default = yesterday's value, skippable without penalty. Apple Health read is the real fix (v1.1). |
| **Game unproven for this audience** | "Presque aucune demande de jeu par-dessus WHOOP" (R2 §4); RPG app: 24% first workout, 25.9% W4 (R2 §4, self-reported) | Keep it a thin, removable layer; measure it (A/B above); don't let it consume build time before the logger is great. |
| **WHOOP closes the lifting gap** | MotionTrace Feb 2027 (R2 §3) | Don't build on "WHOOP is bad at lifting". Own multi-week progression + adjustment, which WHOOP didn't announce. |
| **Crowded French market, same price/same pitch** | IRONIQ, Fibi, Version 2.0 etc. all ~€9.99/€39.99 (R1 §1); "leave the gym app idea alone" 576 pts (R1 §2) | Don't pitch to that TikTok audience; target equipped lifters via device communities (R2 §5). Honest pricing later (free core, lifetime option, R2 §4). |
| **No Watch app = phone in hand** | 178 reviews; "phone in locker" love driver (R2 §4, VoC §8) | Accept for v1, make phone logging glanceable; Watch = #1 v2 candidate. Reuse ASCENT's engine for XP math only, not its avatar/5 stats. |

**Open questions for Robin (not facts, must ask):** Is the morning number you'd type a WHOOP %, or a feeling? Do you currently change your sets on a red day — how exactly? Would you delete Hevy if this worked?
