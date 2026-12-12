# 02 — The AI that creates and adapts training plans (v1)

*12 Dec 2026. Lens: what the AI does, how it stays trustworthy, what it costs, how it is built safely. **[E]** = evidence (file § cited), **[J]** = my judgement. Every threshold marked [J] is a starting value to tune on Robin's own data, not a fact.*

**Tension.** The 12 Dec report said "Coach IA: pas en v1" (`reports/Process app iOS WHOOP et distribution.md` §6: Hevy AI backlash, WHOOP AI clause). Robin now wants AI plans. [J] Both hold if the AI is a **plan generator, not a chat coach**: rare calls, bounded output, code for everything daily, an off switch. Log the decision in the decisions file.

## 1. What the AI does in v1

| | AI (Claude, server-side) | Deterministic engine (on the phone, offline) |
|---|---|---|
| Onboarding | Generates a 4-week block (1–6 weeks allowed) from the questionnaire | Validates it; falls back to a template plan if invalid |
| Weekly review (Sunday, background) | Re-plans the *next* week from a summary of the past week | Computes that summary: adherence, e1RM trend, stagnation, recovery trend |
| On demand ("refais mon plan", new injury, new equipment) | Full re-plan, keeping what the user locked | Rate limits, quota display |
| Every day | **Nothing** | Recovery modulation (§2), loads (`suggestNextSet`), deloads, XP, explanations |

**Inputs** (all already modelled or one step away in `lib/engine`): goal (`Goal`), level (self-declared + derived from `analyzeExercise` history), days/week, session length (`timeBudgetMin`), equipment (`Equipment`), injuries (structured area + free text), history *as aggregates* (per-exercise e1RM, trend %, stagnating flag, weekly sets per muscle from `tonnageByMuscle`/`muscleZones`), adherence, 7-day recovery trend, memory notes (§3).
**Output**: a `TrainingPlan` JSON (§6), validated by the engine before it is shown.

**Why AI plans, rules adjust daily** [J, grounded in E]:
- Users change *volume*, not the decision to train, and only on multi-day trends [E: `voice_of_customer_wearables.md` §3]. A small fixed rule set: code does it better (same input → same answer, offline in the gym, free, testable).
- Composing a varied multi-week plan from a 45-exercise catalogue is where a model adds value, and where "generic" is punished: "IA générique, répétitive ou bête" = 9.5 % of negative reviews [E: `Apps sport IA marché et lancement.md`, reviews table].
- The engine already holds the safe parts: double progression capped at +5 %/session (`strength.ts` `suggestNextSet`), stagnation detection (`analyzeExercise`). `lib/ai/session-generator.ts` already uses zod + structured output + an exercise-key enum: reuse the pattern, not the prompt (Goggins/Robbins voices, §7).

## 2. Recovery adjustment rules (deterministic)

Input each morning, two taps: either a device score 0–100 or a feeling 1–5. Normalise to a band: **bas / moyen / haut** [J: feeling 1–2 = bas, 3 = moyen, 4–5 = haut; for a 0–100 score, compare to the user's own 14-day median (below by ≥15 points = bas) rather than absolute cut-offs, because people trust their own trend — E: "Your watch is a witness. Not a judge.", `voice_of_customer_wearables.md` §3].

| Situation | What changes | Evidence |
|---|---|---|
| One bas day | Session kept. First heavy set −5 to −10 %, accessories −1 set; a mobility quest offered as an *option* | "changes the volume or the ego on the first working set" (VoC §3) |
| ≥3 bas days in a row | "Séance allégée": cap RPE ~7, drop the top set, ~−30 % accessory sets; suggest bringing the planned deload forward | "Never on a single day… more than 3 days in a row" (VoC §3) |
| Score bas but feeling fine | Trust the feeling: keep the plan, show the score as info | "how you feel is what actually determines what you do" (VoC §3) |
| haut | No automatic increase beyond `suggestNextSet`; optional extra set | Progression cap already in `strength.ts` |
| No input / input >20 h old | Plan as written, no reminder nag | `mission-advisor.ts` already ignores signals >20 h |
| Stagnation on ≥2 main lifts (2+ sessions, ±2 % over 4 weeks) | Flag for the weekly AI review (change rep scheme, not load) | `analyzeExercise.stagnating` |

**Never forbid, always overridable**: every modulated session shows one button "Faire la séance prévue"; overriding costs no XP and no streak; rest days count in the streak [E: always-rest backlash — "I'd never workout if I listened to it!", "permanent alarm generator", VoC §3; "Rest is part of the plan" love driver, Process report §4]. Change to reuse: `adviseMission` currently *swaps* an intense session for Zone 2 at mood ≤2 — turn that into a reduced version of the same session with the swap as an option.

## 3. Trust

- **One-sentence explanations with the user's numbers** [E: "L'IA n'est applaudie que lorsqu'elle s'explique", market report §product table; "coach IA qui se souvient et explique ses choix" = 23.1 % of unmet requests]. Daily ones are templated by code ("Squat −7,5 kg aujourd'hui : forme basse 3 jours de suite"). The AI writes one `why` per session and one plan `rationale`; the validator rejects a `why` with no number taken from the inputs [J].
- **Memory**: a visible, editable list "Ce que le coach sait de toi" (max ~20 short notes: dislikes, constraints, injuries, schedule). Sent on every call; nothing hidden is remembered. Notes can be deleted.
- **Editable plans**: every session, exercise, order and day is editable (11 % of negative reviews = can't customise, market report §product). Edited items get `lockedByUser: true`; re-plans must keep them (validator enforces).
- **Off switch**: Réglages → "Coach IA" off → template plan + same daily rules, no data leaves the phone [E: "I just wanna an option to turn it off", r/whoop, market report].
- **Safety guardrails** [J unless cited]: injuries exclude exercises whose primary muscle is in the injured area (needs an injury→`MuscleKey` map); "douleur" (not "courbatures") during a set → exercise removed for today, swap offered from the same movement pattern, and if it repeats, "parle-en à un médecin ou kiné"; red-flag words at onboarding (douleur thoracique, malaise, essoufflement anormal, grossesse, opération récente) → no AI plan, message to see a doctor. Disclaimer "pas un avis médical" on onboarding and plan screen [E: Apple 1.4.1, market report §5]. "Signaler ce plan" button + published contact [E: Apple 1.2]. No calories, no weight-loss targets, no body judgement.
- **Minors** [J]: ask birth year; under 18 → app works with template plans, AI off (sidesteps health-data consent for minors and ad-policy rules on body promises for minors, market report §ads).
- **French**: system prompt in French, output schema descriptions in French, game vocabulary in English (ASCENT convention); tutoiement.

## 4. Architecture (non-developer team)

```
iPhone (Expo) ──JWT──▶ Supabase Edge Function `plan` ──▶ Claude API
   │ engine validates          │ checks consent flag, quota, cost cap
   │ stores plan in expo-sqlite│ builds prompt, messages.parse(zod)
   └◀──────── plan JSON ◀──────┘ validates with the same engine code, logs tokens
```
- **Key never in the app**: only `EXPO_PUBLIC_…` values ship and they are readable by anyone [E: Process report §1 quality list]. The Anthropic key lives in Edge Function secrets.
- **Structured output**: `messages.parse` + `zodOutputFormat(PlanSchema)`, exercise keys as a zod enum (as in the prototype); forced tool choice is rejected on current models [E: claude-api skill]. Then the engine's pure `validatePlan()` (shared by Edge Function and app) checks what zod can't: equipment, injuries, locked items, days/week, duration ≤ budget, sets per muscle, `statWeights` sum = 1. Failure → one repair call with the error list → template fallback. Never show an invalid plan.
- **Limits** [J]: 3 re-plans/day, 10/month; per-user monthly AI cost cap ~$1 computed from `response.usage`; a spend limit on the Anthropic account. Quotas shown openly, never hidden [E: market report: "une limite d'usage annoncée… jamais cachée"].
- **Identity**: TestFlight: Supabase anonymous sign-in, only for a JWT to count quotas; training data stays in `expo-sqlite` [E: Process report §6]. Server keeps consent timestamp + usage counters only [J]. Paid public beta: Sign in with Apple + in-app deletion [E: Apple 5.1.1(v)]. (Anonymous sign-in: verify in Supabase docs, not in the notes.)
- **Leaves the phone**: goal, level, days, session length, equipment, injuries, age bracket, aggregated history, 7-day recovery band, memory notes. Never: name, email, birthdate, raw daily scores, photos.
- **Consent screen** before the first AI call, separate from the terms [E: Apple 5.1.2(i) "including with third-party AI, and obtain explicit permission"; CNIL explicit consent for health data — `monetization_launch_requirements.md` §3, §4]: *"Pour créer ton plan, l'app envoie à Anthropic (fournisseur de l'IA Claude, États-Unis) : ton objectif, ton matériel, tes blessures déclarées, un résumé de tes séances et de ta forme. Pas ton nom ni ton e-mail. Tu peux couper le coach IA à tout moment."* [Accepter] [Continuer sans IA]. Legal to-dos: DPA with Anthropic, no EU-only Anthropic inference was seen (notes §4: "PRO TO CONFIRM"), DPIA likely.
- **WHOOP**: when the v1.2 WHOOP API arrives, its data must not go into AI prompts (terms forbid using WHOOP data to "créer, tester, entraîner ou améliorer une IA", Process report §3) [J: send only the user's own feeling then; a manually typed number is the user's own input, lawyer to confirm].

## 5. Cost per active user per month

Prices [E: `monetization_launch_requirements.md` §7 and claude-api skill, per million tokens in/out]: Haiku 5.5 $0.10/$0.50; Sonnet 5.5 $2/$10; Opus 5.5 $4/$20; Batch −50 %.

Assumptions [J]: 2 full plan generations/month (8,000 in incl. ~3,000 system + catalogue; 8,000 out incl. thinking) + 4 weekly reviews (6,000 in; 3,000 out). Totals: input 40,000, output 28,000. No chat, no photos (the notes' 60 chat messages are what made their estimate larger).

| Model | Arithmetic | $/user/month |
|---|---|---|
| Haiku 5.5 | 0.04×0.10 + 0.028×0.50 | 0.018 |
| Sonnet 5.5 | 0.04×2 + 0.028×10 | 0.36 |
| Sonnet 5.5, weekly reviews via Batch | 0.192 + 0.168/2 | 0.28 |
| Opus 5.5 | 0.04×4 + 0.028×20 | 0.72 |
| Mixed: Sonnet full plans, Haiku weekly | 0.192 + 4×0.0021 | ≈0.20 |
| Heavy user at cap (10 re-plans, Sonnet) | 10×0.096 + 0.168 | ≈1.13 |

Context: an annual subscriber at $39.94 brings ≈$2.83/month after Apple's 15 % [E: notes §7]. **Recommendation** [J]: Sonnet 5.5 for full plans (rare, credibility-critical), Haiku 5.5 for weekly reviews (the engine pre-digests everything; the model picks bounded changes). ≈$0.20 typical, capped near $1. For TestFlight with Robin alone: cents per month. Before choosing, run a small eval (10 profiles × 3 models, scored by the validator + Robin's read) and also test Opus 5.5 at low effort. Prompt-cache the fixed system prompt + catalogue (reads at 0.1×) when calls cluster (Sunday batch).

## 6. Plan schema (draft) and system prompt outline

```ts
type Band = "bas" | "moyen" | "haut";
interface PlanRequest {
  goal: Goal; level: "debutant" | "intermediaire" | "avance";
  daysPerWeek: 2|3|4|5|6; sessionMin: number; equipment: Equipment;
  injuries: { area: MuscleKey | "lombaires" | "epaule" | "genou" | "autre"; note: string }[];
  history: { exerciseKey: string; e1rm: number; trendPct: number | null; stagnating: boolean }[];
  weeklySetsByMuscle: Partial<Record<MuscleKey, number>>;
  adherence: { planned: number; done: number };   // last 4 weeks
  recovery7d: { band: Band; lowDays: number } | null;
  memory: { id: string; text: string }[];
  locked: { week: number; day: number; blockIndex?: number }[];
}
interface TrainingPlan {
  schemaVersion: 1; weeksCount: number;            // 1..6
  rationale: string;                                // 1 sentence, FR, cites a user number
  deloadWeek: number | null;
  weeks: { index: number; focus: string; isDeload: boolean; sessions: PlanSession[] }[];
}
interface PlanSession {
  day: 0|1|2|3|4|5|6; title: string; type: WorkoutType; durationMin: number;
  primaryStat: StatKey; statWeights: Partial<Record<StatKey, number>>;
  why: string;                                      // 1 sentence with a number
  blocks: {
    exerciseKey: string | null;                     // enum from EXERCISES, null = cardio/mobility
    name: string; sets: number; repsMin: number; repsMax: number;
    rpeTarget: number | null; restSec: number; detail: string;
    substitutions: string[];                        // same pattern, for pain/equipment
    lockedByUser: boolean;
  }[];
}
// planSessionToTemplate(): PlanSession -> WorkoutTemplate (existing engine type)
```
Loads are **not** in the plan: the engine computes them at session time from logged sets (`suggestNextSet`), so the AI cannot prescribe a dangerous weight. Needed engine additions: `equipment` tags on `Exercise`, injury→muscle map, `validatePlan()`, rep ranges in `WorkoutBlock`.

**System prompt outline** (not the prompt): (1) role: "tu écris un plan de 1 à 6 semaines pour un pratiquant équipé d'une montre, en français, tutoiement"; (2) hard rules mirroring `validatePlan` (catalogue keys only, equipment, injuries, locked items, budget, volume ranges, deload placement, no loads); (3) how to use history (stagnation → change rep scheme; neglected muscles → ≤2 corrective blocks); (4) explanation style: one sentence, a user number, no hype, no medical claims; (5) refusal path: red flags → return the "see a professional" variant; (6) the exercise catalogue (stable, cached); then per-request user data last. No persona of a real person.

## 7. Not in v1, and why

| Don't | Why |
|---|---|
| Chat coach | The cost driver in the notes (60 msgs/month); generic answers = top complaint; "slop" backlash on WHOOP/Hevy AI [E: market report, VoC §10]; needs moderation (Apple 1.2) |
| AI deciding the daily session | Inconsistent, needs network, costs per day; rules match observed behaviour (§2) |
| Body photo scan / physique score | Health data + biometrics, ad-policy risk, "Personne ne demande un scan du corps" [E: market report] |
| Nutrition, calories, weight-loss targets | Medical/eating-disorder risk, out of scope |
| WHOOP data in prompts | WHOOP terms AI clause [E: Process report §3] |
| Real people as coach voices (Goggins/Robbins in `coaches.ts`) | [J] Fine in Robin's private ASCENT; in a public app, image-rights and impersonation risk |
| AI touching XP, levels or streaks | The game must be fair and reproducible: engine only |
| Proactive AI push messages | Guilt messages are a 1-star driver [E: market report] |
| On-device Apple models | "with no cloud API cost" for Small Business members [E: notes §7], but Expo integration not studied: v1.x |
