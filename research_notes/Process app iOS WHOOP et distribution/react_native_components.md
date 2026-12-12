# React Native / Expo component stack for a premium iOS fitness app with game-like progression (state: 12 December 2026)

Method note: versions and dates come from the npm registry (`registry.npmjs.org`, read 12 Dec 2026), GitHub repository data (stars, last release; fetched through Treg `crawl4ai.github.repo.profile` on 12 Dec 2026 because direct GitHub API access was blocked in this session), docs.expo.dev Markdown pages (SDK 58 = "latest" docs), the Expo SDK 58 changelog, the local copy of the official Expo agent skills (commit 6ec5639, 11 Dec 2026), and web search results (Perplexity via Treg). Raw outputs: `/tmp/claude-0/s/841276127160/scratchpad/data2/components/`. Where a vendor wrote a comparison about its own category, this is flagged.

Context for every section: **Expo SDK 58 is the current stable SDK** (npm `expo` latest = 58.1.3; `expo@58.0.0` published 2026-09-29; the SDK 58 changelog post is dated 2026-10-15) and SDK 59 packages are already on the npm `next` tag (59.0.1, 12 Dec 2026). SDK 58 "is built for iOS 27 and includes React Native 0.88" — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58); [npm expo](https://www.npmjs.com/package/expo). React Native latest on npm is 0.89.0 (2026-12-09) — [npm react-native](https://www.npmjs.com/package/react-native).

---

## Native-feeling UI in Expo: Expo UI, native tabs, Liquid Glass, SF Symbols — maturity, and native vs custom-drawn

### Takeaway
In SDK 58 the "native" building blocks are production-grade: `@expo/ui` (real SwiftUI/Jetpack Compose, in Expo Go, now with recycling lists), Expo Router native tabs (declared **stable** in SDK 58, new import `expo-router/native-tabs`), `expo-glass-effect` (Liquid Glass, iOS 26+) and `expo-symbols` (SF Symbols, plus Material Symbols on Android). For a beginner the rule is: use native components for chrome and standard controls (tabs, stack headers, sheets, menus, toggles, pickers, settings lists, date pickers) and draw custom only for the brand moments (logging screen layout, XP/level screen, progress rings, charts, share cards).

### Cited Findings
- **Expo UI (`@expo/ui`)**: "a set of native input components that allows you to build fully native interfaces with Jetpack Compose and SwiftUI"; "Expo UI is not another UI library. It brings Jetpack Compose and SwiftUI primitives to React Native"; "You can write an entire app with it, or adopt it one screen at a time. You can also mix React Native components, DOM components, and 2D components drawn with react-native-skia." Platforms: Android, iOS, tvOS, "Included in Expo Go"; recommended version ~58.1.2 — [docs.expo.dev Expo UI](https://docs.expo.dev/versions/latest/sdk/ui/)
- Expo UI docs link a demo described as "the production-ready Expo UI package available in SDK 56 and later" — [docs.expo.dev Expo UI](https://docs.expo.dev/versions/latest/sdk/ui/)
- npm `@expo/ui` latest 58.1.2 (2026-12-12); `next` 59.0.1 — [npm @expo/ui](https://www.npmjs.com/package/@expo/ui)
- SDK 58 Expo UI changes: `List`, `LazyVStack`, `LazyHStack` (iOS) and `LazyColumn`/`LazyRow` (Android) "now virtualize and recycle rows"; new iOS navigation components (`NavigationStack`, `Toolbar`, `NavigationLink`…); SwiftUI modifiers accept any ShapeStyle "so a view can be painted with a material or a gradient"; `BottomSheet` gains `contentPadding`, `containerColor`, `contentColor`; every component now has a screenshot in the docs. Breaking: on iOS `<Host>` now top-aligns content; `HStack`/`VStack`/`GlassEffectContainer` default spacing changed — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58)
- The SwiftUI layer documents `Gauge` and `ProgressView` (useful for simple native progress indicators), `Form`, `Section`, `Toggle`, `Slider`, `Picker`, `DatePicker`, `ContextMenu`, `BottomSheet`, `ColorPicker` — [docs.expo.dev Expo UI SwiftUI](https://docs.expo.dev/versions/latest/sdk/ui/swift-ui/)
- **Native tabs**: "The examples use `expo-router/native-tabs`, available in SDK 58 and later. In SDK 54 through 57, use `expo-router/unstable-native-tabs` instead." (page modified 10 Nov 2026) — [docs.expo.dev Native tabs](https://docs.expo.dev/router/advanced/native-tabs/)
- SDK 58: "Native tabs, toolbars, and the standard navigation integration are also stable"; on Android, `expo-symbols` must be installed for `NativeTabs.Trigger.Icon` with the `md` prop; "@expo/ui and expo-symbols are now optional peer dependencies" of expo-router — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58)
- Official skill: the native tab bar "automatically adopts liquid glass appearance on iOS 26+"; `NativeTabs.BottomAccessory` renders content above the tab bar (iOS 26+) — [expo/skills expo-router tabs.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-router/references/tabs.md) (note: this skill copy still shows the older `unstable-native-tabs` import and says "SDK 55 recommended", i.e. it lags the SDK 58 docs on this point)
- **expo-glass-effect**: "React components that render a liquid glass effect using iOS's native UIVisualEffectView"; "`GlassView` is only available on iOS 26 and above. It will fallback to regular `View` on unsupported platforms"; iOS/tvOS only, included in Expo Go; Apple does not recommend `opacity` below 1 on GlassView; `isGlassEffectAPIAvailable()` exists "because some iOS 26 beta versions do not have the Liquid Glass API available, which can lead to crashes" — [docs.expo.dev GlassEffect](https://docs.expo.dev/versions/latest/sdk/glass-effect/)
- SDK 58: "expo-glass-effect reports isLiquidGlassAvailable as true in apps built with the iOS 27 SDK" — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58). npm `expo-glass-effect` latest 58.0.6 (2026-11-26) — [npm](https://www.npmjs.com/package/expo-glass-effect)
- **expo-symbols**: "A library that allows access to native symbols"; platforms Android, iOS, tvOS, Web, included in Expo Go; some APIs iOS-only; `Symbol.unstable_getMaterialSymbolSourceAsync` still prefixed unstable — [docs.expo.dev Symbols](https://docs.expo.dev/versions/latest/sdk/symbols/). npm latest 58.0.5 (2026-11-11) — [npm](https://www.npmjs.com/package/expo-symbols)
- Official skill rule: use `expo-symbols` (SymbolView) "for SF Symbols on iOS, not @expo/vector-icons"; SF Symbols are Apple-only, Android needs a Material source — [expo/skills expo-native-ui](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-native-ui/SKILL.md)
- Official skill: `@expo/ui/swift-ui` is iOS-only and importing it on Android "will crash at runtime"; `@expo/ui` "is versioned with the Expo SDK … and its API can change between SDK versions" — [expo/skills expo-ui](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-ui/SKILL.md)
- A third-party comparison judges Expo UI: "platform-native controls with zero styling effort and very little visual control. Good for settings screens and forms that should look like the OS; wrong for a branded design system." — [allreactnative.com shadcn for React Native](https://allreactnative.com/shadcn-react-native/)
- Other SDK 58 maturity labels seen: `expo-app-intents` "is in alpha"; "Expo Modules 2.0 is in beta"; Expo Router data loaders/SSR/middleware "now stable" — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58)

### Inferences
- Maturity summary for SDK 58: Expo UI = production-ready (no alpha/beta label on the SDK 58 page; API still changes between SDKs); native tabs = stable since SDK 58 (was `unstable-` path in 54–57); expo-glass-effect = stable package, feature depends on iOS 26+ (falls back to plain View); expo-symbols = stable package, a few `unstable_` APIs.
- Native vs custom for this app: native → tab bar, stack headers/large titles, form sheets, menus, settings screen, pickers/steppers for weight, date pickers, haptic-backed toggles. Custom (React Native views + Reanimated/Skia) → set-logging rows, rest timer face, XP bar/level screen, progress rings, charts, share card. A branded "premium" look comes from typography, spacing and motion on custom screens, while native chrome gives the "real iOS app" feel for free (Liquid Glass tab bar included).
- Because `@expo/ui` changes API between SDKs, an AI agent should read the installed `.d.ts` types rather than rely on memory (the skill says the same).

### Gaps
- No explicit "stable/beta" label for `@expo/ui` itself was found on the SDK 58 page; the "production-ready" wording comes from the linked demo description.
- Exact behaviour of native tabs on iOS 27 vs iOS 26 not checked beyond the changelog.

---

## Component kits compared: React Native Reusables, NativeWind, HeroUI Native, gluestack-ui, Tamagui, React Native Paper, Unistyles (plus Uniwind)

### Takeaway
There is no single "best" kit. In late 2026 the Tailwind-style world splits on the styling engine: **NativeWind 4.2.7 is the stable release (Tailwind v3); NativeWind v5 (Tailwind v4) is still a release candidate (5.0.0-rc.2, 30 Nov 2026)**, while **Uniwind 1.14.1 (Tailwind v4) is stable**. React Native Reusables (shadcn model, MIT, ~8.8k stars) works on either engine; HeroUI Native 1.x (Apache-2.0, stable since March 2026) runs on Uniwind; gluestack-ui v5 is stable but sits on NativeWind v5 RC. Tamagui 3.x and Unistyles 3.x are mature non-Tailwind options but need more learning or a development build; React Native Paper is Material Design (wrong look for a premium iOS app). For an AI-assisted beginner, the most widely documented path is Tailwind classes + copy-in components (Reusables) with Uniwind; the Expo team's own guidance is plain inline styles + a small token theme + native components.

### Cited Findings
Version/date data (npm registry) and GitHub data (stars, last release), read 12 Dec 2026:

| Kit | What it is | npm latest (date) | Pre-release | GitHub stars | Last GitHub release | Licence |
|---|---|---|---|---|---|---|
| React Native Reusables | shadcn/ui port, copy-in source via CLI | CLI `@react-native-reusables/cli` 0.7.1 (2026-03-14); `@rn-primitives/slot` 1.5.2 (2026-07-02) | — | 8,756 (founded-labs/react-native-reusables, pushed 2026-11-17) | rn-primitives@1.4.0 (2026-03-28) | MIT |
| NativeWind | Tailwind for RN (styling, not components) | 4.2.7 (2026-09-14) | 5.0.0-rc.2 (2026-11-30) | 8,134 | 5.0.0-rc.2 (2026-11-30) | MIT |
| Uniwind | Tailwind v4 bindings, from Unistyles author | 1.14.1 (2026-12-07) | — | 1,761 | v1.14.1 (2026-12-07) | MIT |
| HeroUI Native | npm component package on Uniwind | 1.1.2 (2026-12-07); 1.0.0 = 2026-03-21 | — | 3,735 | v1.1.2 (2026-12-07) | Apache-2.0 |
| gluestack-ui | copy-in components (own API) | `@gluestack-ui/core` 5.0.16 (2026-12-01) | alpha/preview tags | 5,386 | v5.0.16 (2026-12-01) | MIT per npm/article (GitHub API returned none) |
| Tamagui | styling system + compiler + kit | 3.3.3 (2026-11-13); 2.0.0 = 2026-05-23; 3.0.0 = 2026-10-10 | beta/canary | 14,339 | v3.3.3 (2026-11-13) | MIT |
| React Native Paper | Material Design 3 kit | 5.15.5 (2026-11-16) | 6.0.0-alpha.5 (2026-12-02) | 14,512 | v6.0.0-alpha.5 (2026-12-02) | MIT |
| Unistyles | StyleSheet superset (C++/Nitro) | 3.9.1 (2026-12-08); 3.0.0 = 2025-07-07 | — | 2,983 | v3.9.1 (2026-12-08) | MIT (npm) |

Sources: [npm nativewind](https://www.npmjs.com/package/nativewind), [npm uniwind](https://www.npmjs.com/package/uniwind), [npm heroui-native](https://www.npmjs.com/package/heroui-native), [npm @gluestack-ui/core](https://www.npmjs.com/package/@gluestack-ui/core), [npm tamagui](https://www.npmjs.com/package/tamagui), [npm react-native-paper](https://www.npmjs.com/package/react-native-paper), [npm react-native-unistyles](https://www.npmjs.com/package/react-native-unistyles), [npm @react-native-reusables/cli](https://www.npmjs.com/package/@react-native-reusables/cli); GitHub: [founded-labs/react-native-reusables](https://github.com/founded-labs/react-native-reusables), [nativewind/nativewind](https://github.com/nativewind/nativewind), [uni-stack/uniwind](https://github.com/uni-stack/uniwind), [heroui-inc/heroui-native](https://github.com/heroui-inc/heroui-native), [gluestack/gluestack-ui](https://github.com/gluestack/gluestack-ui), [tamagui/tamagui](https://github.com/tamagui/tamagui), [callstack/react-native-paper](https://github.com/callstack/react-native-paper), [jpudysz/react-native-unistyles](https://github.com/jpudysz/react-native-unistyles)

- **NativeWind**: "Nativewind v5 is a release candidate using Tailwind CSS v4 and react-native-css… For the stable Tailwind 3 release, see v4.2.7 docs." — [nativewind.dev/v5](https://www.nativewind.dev/v5). The RC0 install notes say "V4 remains the stable release" and the tested target was "Expo 57.0.22, React Native 0.86.3 … Reanimated 4.5.1" — [nativewind.dev v5 installation](https://www.nativewind.dev/v5/getting-started/installation). A maintainer opened a "Nativewind 5.0 → latest: release plan" on 17 Jun 2026 — [GitHub discussion #1818](https://github.com/nativewind/nativewind/discussions/1818). NativeWind 4.2.7 release notes: "Support the Expo SDK 57 toolchain while preserving the Nativewind v4 Tailwind 3 configuration" — [GitHub releases](https://github.com/nativewind/nativewind/releases)
- Expo docs: "Standard Tailwind CSS supports only web platform. For universal support, use a library such as NativeWind or Uniwind" — [docs.expo.dev Tailwind](https://docs.expo.dev/guides/tailwind/)
- **Uniwind**: "The fastest Tailwind bindings for React Native"; "Styles are computed at build time"; dark mode and themes; claims to be a "drop-in replacement for NativeWind" and "3.0x faster than NativeWind 4" (vendor benchmark) — [npm uniwind](https://www.npmjs.com/package/uniwind); [uniwind.dev](https://uniwind.dev/). Has a paid "Pro Version" — [npm uniwind README](https://www.npmjs.com/package/uniwind)
- **React Native Reusables**: "This is not a component library. It is how you build your component library"; supports Nativewind or Uniwind; uses RN Primitives ("A universal port of Radix UI primitives"); needs a `PortalHost`; "No cascading styles"; uses Reanimated; Lucide icons via an `Icon` wrapper; some components (DropdownMenu) are controlled via `ref` — [reactnativereusables.com docs](https://reactnativereusables.com/docs)
- Third-party review of Reusables: CLI "calls the shadcn CLI under the hood"; templates `init` (NativeWind) or `init -t minimal-uniwind`; caveat: "the CLI has not had a release since March 2026 … updates are yours to pull" — [allreactnative.com](https://allreactnative.com/shadcn-react-native/)
- **HeroUI Native**: "a React Native component library built on Tailwind v4 via Uniwind", Apache 2.0 — [heroui.com native intro](https://heroui.com/en/docs/native/getting-started). v1.0.0 (19 Mar 2026 per release page; npm 2026-03-21) is "the first stable release … graduation from beta and release candidate" and made `@gorhom/bottom-sheet` optional — [heroui.com v1.0.0](https://heroui.com/en/docs/native/releases/v1-0-0). v1.1.1 (Nov 2026) "moves BottomSheet to native" (TrueSheet-based per HeroUI Pro notes) — [heroui.com releases](https://heroui.com/en/docs/native/releases); [heroui.pro 1.0.0](https://heroui.pro/docs/native/releases/v1-0-0). Peers: react-native ≥0.81, Reanimated ^4.1.1, Worklets, Gesture Handler ^2.28 or ^3 — [npm heroui-native](https://www.npmjs.com/package/heroui-native). Paid tier "HeroUI Native Pro" exists — [heroui.pro](https://heroui.pro/docs/native/releases)
- **gluestack-ui v5**: GitHub release v5.0.0 "Stable Release" dated 25 Jun 2026 — [GitHub release v5.0.0](https://github.com/gluestack/gluestack-ui/releases/tag/v5.0.0); announcement says v5 has "full support for Tailwind CSS v4, NativeWind v5" — [gluestack blog](https://gluestack.io/blogs/gluestack-ui-v5-stable-release) (the blog index shows a conflicting date "Mar 11, 2026" for the same post — [gluestack.io/blogs](https://gluestack.io/blogs)). Caveat from a reviewer: "NativeWind v5 is still 5.0.0-rc.0 on npm … so a gluestack v5 project runs on a release candidate styling engine today"; gluestack has its own API (`ButtonText`, `ButtonIcon`) so shadcn snippets don't paste across — [allreactnative.com](https://allreactnative.com/shadcn-react-native/)
- **Tamagui**: v2 GA 2026-05-23, v3.0.0 2026-10-10 on npm (two majors in 2026) — [npm tamagui](https://www.npmjs.com/package/tamagui). Described as "a styling system plus optimizing compiler plus component kit … Pick it when the web build matters as much as the native one" — [allreactnative.com](https://allreactnative.com/shadcn-react-native/)
- **Unistyles 3**: requires "React Native 0.85+ with the New Architecture", "Expo SDK 56+ (if you use Expo, development builds only, Expo Go is not supported)", plus `react-native-nitro-modules` — [npm react-native-unistyles README](https://www.npmjs.com/package/react-native-unistyles)
- **React Native Paper**: v5 stable, v6 in alpha (6.0.0-alpha.5, 2026-12-02) — [npm](https://www.npmjs.com/package/react-native-paper). Described as giving "Material Design 3 components" — [docodehere.com](https://docodehere.com/editors-and-ai-coding/best-react-native-ui-component-libraries/)
- **State of React Native 2025** (latest edition found; results pages dated 2026): NativeWind used by 42.1% of respondents (styling); react-native-paper is the most used component library (37% "used"); Reanimated 93.2% used; Expo Router 71% — [State of RN 2025 styling](https://results.2025.stateofreactnative.com/en-US/styling/), [component libraries](https://results.stateofreactnative.com/en-US/component-libraries/), [daily.dev summary](https://app.daily.dev/posts/3jRmoGbOi)
- Community "typical 2026 stack": "NativeWind for styling, React Native Reusables or gluestack-ui for components, and Reanimated for motion" — [motionary.dev (Aug 2026)](https://motionary.dev/blog/best-react-native-ui-libraries-2026) (vendor-adjacent blog)
- One reviewer's pick for late 2026: "Tailwind v4 is the target, which means Uniwind today or NativeWind once v5 leaves release candidate. React Native Reusables supports both"; "For a small team that wants a good-looking app this month and will never edit a button's source: HeroUI Native" — [allreactnative.com](https://allreactnative.com/shadcn-react-native/)
- The official Expo design-system skill works "with existing NativeWind, Tamagui, Restyle, and Unistyles systems" but its own default is a token theme in `src/theme/` with inline styles; the native-ui skill says "CSS and Tailwind are not supported - use inline styles" (its own default convention) — [expo/skills expo-design-system](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-design-system/SKILL.md); [expo-native-ui](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-native-ui/SKILL.md)
- New Architecture: SDK 58 runs RN 0.88; Reanimated 4 (needed by Reusables, HeroUI, gluestack animations) "needs react-native-worklets and the New Architecture. On Expo SDK 58 both are the default" — [allreactnative.com](https://allreactnative.com/shadcn-react-native/); Reanimated 4.8.1 peers worklets 0.14.x which peers react-native 0.87–0.89 — [npm react-native-worklets](https://www.npmjs.com/package/react-native-worklets)
- Paid kits exist with comparison articles written by their vendors (ExpoKit, Appetite UI, Patine, NativeWindUI) — e.g. [expokit.in](https://expokit.in/docs/best-react-native-ui-libraries), [appetiteui.com](https://www.appetiteui.com/blog/best-react-native-ui-kits), [patine.dev](https://patine.dev/docs/resources/comparison) (all self-interested)

### Inferences
- Learning cost for an AI-assisted beginner (judgement): lowest = plain StyleSheet/inline styles + tokens (what Expo's skills teach agents); low-medium = Tailwind classes (agents know Tailwind very well from the web) with Uniwind or NativeWind 4; medium = HeroUI Native (one package, but its own API and many peers); higher = Tamagui (own token/theme model, compiler, two majors in 2026) and Unistyles (dev build only, Nitro).
- Avoid React Native Paper for this project: Material look contradicts a premium iOS feel.
- Picking gluestack v5 today means building on NativeWind v5 RC; picking NativeWind 4 means Tailwind v3 and a later migration. Uniwind avoids both but is younger (created July 2025, 1.7k stars) and has a paid Pro tier.

### Gaps
- GitHub licence field for gluestack-ui and victory-native-xl returned "none" via the API; licence taken from npm/third-party.
- Exact New Architecture compatibility matrices per kit were not read from each project's docs beyond peer dependencies.
- No primary survey data later than State of React Native 2025 was found.

---

## Motion and graphics: Reanimated, Gesture Handler, Skia, Lottie, Rive

### Takeaway
Reanimated 4 (current 4.8.x; Expo SDK 58 recommends 4.7.1) + react-native-worklets + Gesture Handler 3 (SDK 58 recommends ~3.3.0) are the motion base. Skia is the canvas for progress rings, gradients, confetti and image snapshots — but in late 2026 **Skia has two npm packages**: `@shopify/react-native-skia` 2.14.0 (what Expo SDK 58 recommends and bundles in Expo Go) and the new `react-native-skia` 3.x (Graphite/WebGPU, maintained under wcandillon, needs a development build). Lottie (7.5.2) is the simple choice for designer-made celebration animations; Rive has a new Nitro runtime (`@rive-app/react-native` 0.5.x) still pre-1.0.

### Cited Findings
- Reanimated npm latest 4.8.1 (2026-12-04); 4.0.0 released 2025-07-23; GitHub 11,140 stars — [npm](https://www.npmjs.com/package/react-native-reanimated); [GitHub](https://github.com/software-mansion/react-native-reanimated). Expo SDK 58 docs: recommended 4.7.1, included in Expo Go — [docs.expo.dev reanimated](https://docs.expo.dev/versions/latest/sdk/reanimated/)
- react-native-worklets 0.14.1 (2026-12-01), peer react-native 0.87–0.89 — [npm](https://www.npmjs.com/package/react-native-worklets)
- Gesture Handler npm latest 3.5.1 (2026-12-01); 3.0.0 released 2026-05-28; 6,813 stars — [npm](https://www.npmjs.com/package/react-native-gesture-handler); [GitHub](https://github.com/software-mansion/react-native-gesture-handler). Expo SDK 58 recommends ~3.3.0, included in Expo Go — [docs.expo.dev gesture-handler](https://docs.expo.dev/versions/latest/sdk/gesture-handler/)
- Skia: Expo SDK 58 page is for `@shopify/react-native-skia`, "Recommended version: 2.14.0", "Included in Expo Go" — [docs.expo.dev skia](https://docs.expo.dev/versions/latest/sdk/skia/). npm `@shopify/react-native-skia` latest 2.14.0 (2026-10-01) — [npm](https://www.npmjs.com/package/@shopify/react-native-skia)
- New package `react-native-skia` latest 3.14.0 (2026-12-03), repository github.com/wcandillon/react-native-skia; README: "We use Graphite, Skia's new GPU backend built on WebGPU (Dawn)" — [npm react-native-skia](https://www.npmjs.com/package/react-native-skia). The GitHub repo Shopify/react-native-skia now resolves to wcandillon/react-native-skia (8,811 stars, release v3.14.0 on 2026-12-03) — [GitHub](https://github.com/wcandillon/react-native-skia)
- Skia v3 migration doc: "Expo Go bundles the native code of v2, so v3 needs a development build" (`npx expo install react-native-skia expo-build-properties`), and Android `minSdkVersion` must be raised — [React Native Skia migration to v3](https://wcandillon.github.io/react-native-skia/docs/getting-started/migration/)
- Expo animation skill decision table: Reanimated CSS transitions for state changes; layout animations for mount/unmount; shared values + Gesture for touch; "Lottie — for illustration only, never for UI state" (celebration, empty states); Skia "for when the view hierarchy itself is the bottleneck"; "Tab switches never slide"; haptics "same frame as the visual", "one per user action"; reduced motion ships with the animation — [expo/skills expo-animation](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-animation/SKILL.md)
- Lottie: `lottie-react-native` latest 7.5.2 (2026-12-08), 8.0.0-rc.0 on `next`; 17,230 stars; Apache-2.0; peer react-native ≥0.84 — [npm](https://www.npmjs.com/package/lottie-react-native); [GitHub](https://github.com/lottie-react-native/lottie-react-native). No Lottie page was found in the SDK 58 Expo docs (`/sdk/lottie` returned "Page not found").
- Rive: old `rive-react-native` 9.8.6 (2026-10-15) says "The new Rive React Native runtime is now available. Built with Nitro"; new `@rive-app/react-native` latest 0.5.20 (2026-11-26) — [npm rive-react-native](https://www.npmjs.com/package/rive-react-native); [npm @rive-app/react-native](https://www.npmjs.com/package/@rive-app/react-native)
- Number roll-ups: `number-flow-react-native` 0.5.1 (2026-08-19, created 2026-02), "digit-by-digit rolling transitions", View renderer with zero deps or Skia renderer, "Built-in TimeFlow for animated clocks, countdowns, and stopwatches", "Works with Expo" — [npm number-flow-react-native](https://www.npmjs.com/package/number-flow-react-native). `react-native-animated-rolling-numbers` 2.0.0 last published 2025-02-20 — [npm](https://www.npmjs.com/package/react-native-animated-rolling-numbers)
- Confetti: `react-native-fast-confetti` 2.0.2 (2026-07-17) peers `@shopify/react-native-skia` >=2 <3 and Reanimated 4 — [npm](https://www.npmjs.com/package/react-native-fast-confetti). `react-native-confetti-cannon` last published 2021-03-03 — [npm](https://www.npmjs.com/package/react-native-confetti-cannon)
- Moti 0.30.0 last published 2025-01-29 — [npm moti](https://www.npmjs.com/package/moti)
- Shareable cards as images: Skia's docs list "View snapshots: draw a snapshot of any React Native view" — [React Native Skia WebGPU page](https://wcandillon.github.io/react-native-skia/docs/webgpu/); `react-native-view-shot` (see building blocks) is the Expo-documented route.

### Inferences
- Per need: progress rings → Skia `Path` with animated `end` (or react-native-svg + Reanimated as a lighter alternative); number roll-ups (XP, kg) → `number-flow-react-native` (young, single maintainer: keep a fallback of a simple Reanimated text) or a hand-made Reanimated digit wheel; level-up moment → Lottie file (designer asset) + haptic `notificationAsync(Success)`; confetti → `react-native-fast-confetti` on `@shopify/react-native-skia` 2.x; share card → render a normal React Native view and capture with `react-native-view-shot`.
- Stay on `@shopify/react-native-skia` 2.x (Expo Go compatible) until Expo's docs switch to `react-native-skia` 3.x; do not install both.

### Gaps
- Why the Skia project moved from the Shopify org/package to `react-native-skia` under wcandillon was not found in a primary announcement.
- No verified Expo Go status for `@rive-app/react-native` and `number-flow-react-native`.

---

## Charts: victory-native (Skia), react-native-gifted-charts, Wagmi charts, others

### Takeaway
`victory-native` (the Skia-based "XL" rewrite) is the most capable for custom, animated training curves and is actively released (44.0.0 on 2026-12-01), but **since v43 it peers on the new `react-native-skia` package (>=2.15.5 <3), not `@shopify/react-native-skia`** — a version trap with Expo's recommended Skia. `react-native-gifted-charts` (SVG-based, 1.4.83, Nov 2026) is the easiest for a beginner (bar/line/pie/donut). `react-native-wagmi-charts` 3.0.1 (Sep 2026) does only line and candlestick charts.

### Cited Findings
- victory-native latest 44.0.0 (2026-12-01); 42.0.0 (2026-08-25) peers `@shopify/react-native-skia` >=2.6.0 <3.0.0; 43.0.0 (2026-10-20) and 44.0.0 peer `react-native-skia` >=2.15.5 <3.0.0, Reanimated >=4.1.7 <5, Gesture Handler >=2 <4, worklets >=0.7 — [npm victory-native](https://www.npmjs.com/package/victory-native). Repo FormidableLabs/victory-native-xl: 1,239 stars, release victory-native@44.0.0 on 2026-12-01 — [GitHub](https://github.com/FormidableLabs/victory-native-xl)
- Expo has an official `with-victory-native` example — [expo/skills expo-examples catalog](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-examples/references/catalog.md)
- react-native-gifted-charts 1.4.83 (2026-11-17); install `npx expo install react-native-gifted-charts react-native-svg`; below RN 0.87 also needs a linear-gradient package; 1,377 stars; latest GitHub release "Virtualisation_Beta" (2026-12-02); MIT — [npm](https://www.npmjs.com/package/react-native-gifted-charts); [GitHub](https://github.com/Abhinandan-Kushwaha/react-native-gifted-charts)
- react-native-wagmi-charts 3.0.1 (2026-09-04): "The library currently comes with 2 types of charts: Line & Candlestick"; needs Reanimated, Gesture Handler, react-native-svg; npm licence field empty — [npm](https://www.npmjs.com/package/react-native-wagmi-charts). (`@wagmi/charts` does not exist on npm.)
- HeroUI Native lists a "Charts" component category — [heroui.com components](https://heroui.com/en/docs/native/components)
- Web chart libraries (recharts, chart.js) can be used through Expo DOM components, at webview cost — [expo/skills expo-dom](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-dom/SKILL.md)

### Inferences
- For "training history" (bars per week) and "progress curves" (1RM over time): start with gifted-charts (fast, SVG, Expo Go) or pin victory-native 42.x with `@shopify/react-native-skia` 2.x if richer gestures/animation are wanted; move to victory-native 43/44 only once the project switches to the `react-native-skia` package (development build).
- Wagmi charts is finance-oriented; fine for a single scrubbable line chart, not for bars/rings.

### Gaps
- Not verified whether `react-native-skia` 2.15.x (new name) runs in Expo Go (Expo Go bundles native code for `@shopify/react-native-skia`); treat as "needs a development build" until tested.

---

## Other building blocks: sheets, lists, haptics, images, fonts, share/capture, keyboard, forms, storage, notifications, widgets/Live Activities, background timers

### Takeaway
Almost everything a fitness logger needs is first-party Expo and runs in Expo Go on SDK 58; the main exceptions needing a **development build** are widgets/Live Activities (`expo-widgets`), RevenueCat/Superwall, MMKV/Unistyles (Nitro), push notifications on Android, and Skia v3. Bottom sheets: prefer native (`formSheet` route or `@expo/ui` BottomSheet); `@gorhom/bottom-sheet` has not released since May 2026 and lags Reanimated 4.6+.

### Cited Findings
- **Bottom sheets**: Expo skills: use `@expo/ui` `BottomSheet` for in-screen sheets ("not Reanimated or @gorhom/bottom-sheet") and Expo Router `presentation: 'formSheet'` for sheet screens ("a real UISheetPresentationController"); `@expo/ui/community/bottom-sheet` is an API-compatible drop-in for `@gorhom/bottom-sheet` — [expo/skills expo-ui](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-ui/SKILL.md); [expo-animation](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-animation/SKILL.md); [drop-in-replacements.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-ui/references/drop-in-replacements.md)
- `@gorhom/bottom-sheet` latest 5.2.14 (2026-05-09), 9,113 stars, last push 2026-05-09; README says "Compatible with Reanimated v1-3" — [npm](https://www.npmjs.com/package/@gorhom/bottom-sheet); [GitHub](https://github.com/gorhom/react-native-bottom-sheet). Open issue: "Reanimated >= 4.6 'Dependencies should only be used on the web' warnings from 28 hook call sites" (Oct 2026) — [issue #2785](https://github.com/gorhom/react-native-bottom-sheet/issues/2785); feature request "Support react-native-reanimated v4" (#2600, Jan 2026, closed) — [issue #2600](https://github.com/gorhom/react-native-bottom-sheet/issues/2600)
- Native alternatives: `@lodev09/react-native-true-sheet` 4.2.1 (2026-12-07) — [npm](https://www.npmjs.com/package/@lodev09/react-native-true-sheet); `@swmansion/react-native-bottom-sheet` 1.1.1 (2026-11-29, created Feb 2026) — [npm](https://www.npmjs.com/package/@swmansion/react-native-bottom-sheet)
- **Lists**: FlashList 2.3.3 (2026-10-01), v2.0.0 on 2025-07-31, 7,261 stars; Expo SDK 58 recommends ~2.3.2, in Expo Go — [npm](https://www.npmjs.com/package/@shopify/flash-list); [docs.expo.dev flash-list](https://docs.expo.dev/versions/latest/sdk/flash-list/). Legend List 3.9.4 (2026-12-08), 4.0.0-next.5 on `next`, 3,451 stars — [npm @legendapp/list](https://www.npmjs.com/package/@legendapp/list); [GitHub](https://github.com/LegendApp/legend-list). Expo UI `List` now virtualizes in SDK 58 — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58)
- **Haptics**: `expo-haptics` ~58.0.8 (Android, iOS, web via Vibration API) — [docs.expo.dev haptics](https://docs.expo.dev/versions/latest/sdk/haptics/); usage table in [expo-animation skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-animation/SKILL.md)
- **Images**: `expo-image` ~58.0.19, in Expo Go — [docs.expo.dev image](https://docs.expo.dev/versions/latest/sdk/image/)
- **Fonts**: `expo-font` ~58.0.12, in Expo Go — [docs.expo.dev font](https://docs.expo.dev/versions/latest/sdk/font/). Google Fonts packages exist: `@expo-google-fonts/fraunces` 0.4.3 (2026-12-11), `/inter` 0.4.3 (2026-12-09), `/figtree` 0.4.1 (2025-09-12), `/instrument-serif` 0.4.1 (2025-09-05), licence "MIT AND OFL-1.1" — [npm fraunces](https://www.npmjs.com/package/@expo-google-fonts/fraunces), [inter](https://www.npmjs.com/package/@expo-google-fonts/inter), [figtree](https://www.npmjs.com/package/@expo-google-fonts/figtree), [instrument-serif](https://www.npmjs.com/package/@expo-google-fonts/instrument-serif). Design-system skill: with static font files, set weight via `fontFamily` names, else "iOS synthesizes the weight or falls back to the system font" — [expo-design-system](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-design-system/SKILL.md)
- **Capture + share**: `react-native-view-shot` — Expo docs recommended 6.1.1, in Expo Go (npm latest 6.4.0, 2026-11-28) — [docs.expo.dev captureRef](https://docs.expo.dev/versions/latest/sdk/captureRef/); [npm](https://www.npmjs.com/package/react-native-view-shot). `expo-sharing` ~58.0.24, in Expo Go — [docs.expo.dev sharing](https://docs.expo.dev/versions/latest/sdk/sharing/). Expo tutorial uses view-shot + expo-media-library — [Expo tutorial screenshot](https://docs.expo.dev/tutorial/screenshot/)
- **Keyboard**: `react-native-keyboard-controller` — Expo recommends 1.22.7, in Expo Go (npm latest 1.25.0, 2026-12-03; 3,770 stars) — [docs.expo.dev](https://docs.expo.dev/versions/latest/sdk/keyboard-controller/); [GitHub](https://github.com/kirillzyusko/react-native-keyboard-controller). Skill: "A form's primary action must never sit under the keyboard … never `Keyboard.addListener` plus a timing animation" — [expo-native-ui](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-native-ui/SKILL.md)
- **Forms**: react-hook-form 7.93.0 (2026-12-05; v8 in beta), zod 4.6.7 (2026-10-12), @tanstack/react-form 1.33.6 (2026-11-26) — [npm react-hook-form](https://www.npmjs.com/package/react-hook-form), [zod](https://www.npmjs.com/package/zod), [@tanstack/react-form](https://www.npmjs.com/package/@tanstack/react-form)
- **Local storage**: `expo-sqlite` ~58.0.19 in Expo Go; SDK 58 removed libSQL support — [docs.expo.dev sqlite](https://docs.expo.dev/versions/latest/sdk/sqlite/); [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58). `react-native-mmkv` 4.3.2 (2026-06-22), v4.0.0 on 2025-10-20, repo now margelo/react-native-mmkv (8,534 stars) — [npm](https://www.npmjs.com/package/react-native-mmkv); [GitHub](https://github.com/margelo/react-native-mmkv). A 2026 stack write-up: "Expo SQLite + Drizzle, MMKV for small values" — [rnui.dev](https://www.rnui.dev/blog/react-native-stack-2026)
- **Notifications**: `expo-notifications` ~58.1.11; "Push notifications (remote notifications) … unavailable in Expo Go on Android from SDK 53. A development build is required"; SDK 58: foreground notifications now shown by default — [docs.expo.dev notifications](https://docs.expo.dev/versions/latest/sdk/notifications/); [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58)
- **Widgets & Live Activities**: `expo-widgets` (~58.0.33) — "A library to build Android and iOS home screen widgets and iOS Live Activities using Expo UI components … without writing native code"; "not available in the Expo Go app — use development builds"; widget code runs in an isolated runtime "with no React hooks, app state, or asynchronous work" and only Expo UI components; Live Activities via `createLiveActivity` with the `'widget'` directive; options `enablePushNotifications`, `frequentUpdates` — [docs.expo.dev widgets](https://docs.expo.dev/versions/latest/sdk/widgets/). SDK 58 added Android widgets and Live Activity improvements — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58)
- `software-mansion-labs/expo-live-activity`: "This library is deprecated. Consider other solutions like expo-widgets"; repo archived 1 Jun 2026 — [GitHub](https://github.com/software-mansion-labs/expo-live-activity); [releases](https://github.com/software-mansion-labs/expo-live-activity/releases). `@bacons/apple-targets` 5.0.0 (2026-07-17) remains the route for custom native Apple targets (Swift) — [npm](https://www.npmjs.com/package/@bacons/apple-targets); [expo-native-ui skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-native-ui/SKILL.md)
- **Background timers**: `expo-background-task` uses BGTaskScheduler/WorkManager; tasks run "at some point in the future if the system decides so"; Android minimum interval 15 minutes — [docs.expo.dev background-task](https://docs.expo.dev/versions/latest/sdk/background-task/)

### Inferences
- A rest timer must not depend on JS running in the background: store the end timestamp, schedule a local notification for the end (`expo-notifications`), and show it on the Lock Screen via a Live Activity (`expo-widgets`, dev build). `expo-background-task` is unsuitable for second-level timers.
- For the set/rep/weight logger: custom rows + `react-native-keyboard-controller` + numeric inputs; a form library is optional (local state is enough); zod is useful to validate saved data.
- Storage: expo-sqlite (with Drizzle if wanted) for workout history; MMKV only if needed (it brings Nitro → dev build).

### Gaps
- Whether `expo-widgets` Live Activities support a native self-updating countdown text (SwiftUI `Text(timerInterval:)`) was not confirmed in the docs read.
- MMKV v4 Expo Go status not confirmed from its docs (inference from Nitro dependency).

---

## Paywall and onboarding UI: RevenueCat Paywalls vs Superwall for Expo

### Takeaway
Both work with Expo but need a **development build**. RevenueCat (`react-native-purchases` + `react-native-purchases-ui` 12.2.0, 11 Dec 2026) is the subscription backend Expo itself recommends, with remotely configurable native Paywalls; Superwall (`expo-superwall` 1.9.2, 7 Dec 2026) is a paywall/experimentation product with an Expo-specific SDK. A beginner should start with RevenueCat alone.

### Cited Findings
- RevenueCat docs: "To use and test RevenueCat with Expo, you'll need to create an Expo development build"; install `react-native-purchases` (core) and `react-native-purchases-ui` ("UI components like Paywalls and Customer Center"); "Keep core and UI on the same resolved version" — [RevenueCat Expo docs](https://www.revenuecat.com/docs/getting-started/installation/expo)
- npm: react-native-purchases and -ui 12.2.0 (2026-12-11); majors 10.0.0 (2026-04-15), 11.0.0 (2026-10-28), 12.0.0 (2026-11-27); peer react-native >= 0.88.0 — [npm react-native-purchases](https://www.npmjs.com/package/react-native-purchases); [npm react-native-purchases-ui](https://www.npmjs.com/package/react-native-purchases-ui). GitHub 1,265 stars — [GitHub](https://github.com/RevenueCat/react-native-purchases)
- Expo blog (May 2026) opinionated stack: "RevenueCat for subscriptions, paywalls, and entitlements"; "The best paywalls are remotely configurable and offer experimentation features" — [expo.dev blog](https://expo.dev/blog/best-way-to-build-a-mobile-app-that-makes-money-in-2026)
- RevenueCat codelab: gating Expo Router routes with `<Stack.Protected>` driven by an entitlement — [RevenueCat codelab](https://revenuecat.github.io/codelabs/expo-router-subscription-gating.html)
- Superwall: `expo-superwall` 1.9.2 (2026-12-07), "Expo SDK 53+ Required"; hooks-based SDK (`SuperwallProvider`, `usePlacement`); paywalls shown via dashboard "Placements"/"Campaigns" — [npm expo-superwall](https://www.npmjs.com/package/expo-superwall); [Superwall Expo docs](https://superwall.com/docs/expo); [present first paywall](https://superwall.com/docs/expo/quickstart/present-first-paywall). GitHub 43 stars — [GitHub](https://github.com/superwall/expo-superwall). Superwall states its infrastructure layer is "free at any scale" and the optional paywall product "is billed only on paywall-attributed revenue" — [superwall.com/docs/expo.md](https://superwall.com/docs/expo.md)
- Comparison (vendor blog, 30 Oct 2026): pick RevenueCat "when you want one subscription backend for entitlements, webhooks, cross-store…"; options to run one stack or both — [turbostarter.dev](https://www.turbostarter.dev/blog/superwall-vs-revenuecat)

### Inferences
- RevenueCat's peer `react-native >= 0.88` matches SDK 58 (RN 0.88); on an older SDK, version pinning would be needed.
- Onboarding screens themselves are best built as normal Expo Router screens; the paywall can be the RevenueCat-hosted native paywall so prices/copy change without an app release.

### Gaps
- RevenueCat and Superwall pricing figures were not verified (out of scope; do not quote numbers).

---

## Web component marketplaces (21st.dev, shadcn/ui) in React Native: what transfers and what does not

### Takeaway
21st.dev and shadcn/ui components are **React DOM + Tailwind CSS** code; they do **not** run as React Native views. Real options: (1) Expo DOM components (`'use dom'`) run them unchanged inside a webview — fine for an isolated, non-critical block, wrong for core interactive screens; (2) React Native Reusables, the shadcn-equivalent for native, copied in via a shadcn-compatible CLI; (3) rewrite by hand (or by the agent) using the web component only as a visual reference.

### Cited Findings
- 21st.dev: "Components are React and TypeScript with Tailwind CSS, published in the shadcn registry format. They run anywhere React runs: Next.js, Vite, Remix, Astro." — [21st.dev](https://21st.dev/); install via `npx shadcn@latest add "https://21st.dev/r/author/component-name"` — [help.21st.dev](https://help.21st.dev/community/components)
- Why shadcn doesn't port: "Radix needs the DOM"; "Tailwind needs CSS … only works if something compiles it into a style object (NativeWind or Uniwind)"; "No cascade, no data attributes"; "No DOM portals"; pasting web shadcn code "will not compile. Copy from the React Native registry, not from ui.shadcn.com" — [allreactnative.com](https://allreactnative.com/shadcn-react-native/)
- "There is no official shadcn React Native port"; Reusables "follows the shadcn new-york style, uses the same component names and file layout, and its CLI calls the shadcn CLI under the hood" — [allreactnative.com](https://allreactnative.com/shadcn-react-native/)
- Expo DOM components: web code runs "verbatim in a webview on native"; good for web-only libraries; avoid when "native performance is critical — webviews add overhead"; props must be serializable; one default export per file; `_layout` files cannot be DOM components — [expo/skills expo-dom](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-dom/SKILL.md)
- Expo docs: DOM components use `@expo/dom-webview` by default (react-native-webview on SDK 55 and earlier); "You cannot pass functions as nested props"; native actions "are always asynchronous and accept only serializable arguments" — [docs.expo.dev DOM components](https://docs.expo.dev/guides/dom-components/)
- Expo Tailwind guide: "Tailwind does not support Android and iOS platforms … Alternatively, you can use DOM components to render your Tailwind web code in a WebView on native" — [docs.expo.dev Tailwind](https://docs.expo.dev/guides/tailwind/)
- Motion libraries used by 21st.dev components (Framer Motion/"Motion") are DOM-based; RN equivalent is Reanimated — inferred from the 21st description "React and Tailwind on shadcn/ui conventions" — [21st.dev](https://21st.dev/)

### Inferences
- What does not transfer: `div`/`span`, CSS (hover, `:focus`, gradients via CSS, `backdrop-filter`), Radix behaviour, Framer Motion animations, DOM portals, `data-state` variants, web icon packages. What transfers: layout ideas, spacing/typography scales, colour tokens, component structure, copy text — i.e. the design, not the code.
- Cost of `'use dom'`: separate JS context in a webview per component, async-only bridge, no native gestures/haptics inside, slower first render; acceptable for a static "about" block, not for the set logger, timers, or anything scrolled often.
- Cost of rewrite with Reusables: low for standard UI (buttons, cards, dialogs exist already); medium for animated hero-style components (must be re-done with Reanimated).

### Gaps
- No measured performance numbers for Expo DOM components were found.

---

## Where to find high-quality examples and templates (2026)

### Takeaway
Free and safe: the official `expo/examples` repo (MIT; ~70 single-concern `with-*` demos incl. `with-reanimated`, `with-skia`, `with-victory-native`, `with-widgets`, `with-shadcn`, `with-router-uniwind`), the Expo UI multiplatform demo, kit example apps (HeroUI Native example, Reusables templates), and a few MIT open-source Expo workout trackers. Paid: NativewindUI, HeroUI Native Pro, Tamagui Takeout, ExpoKit, Appetite UI.

### Cited Findings
- expo/examples: "~70 integration examples — directories named `with-<library>` … These are not full apps"; catalog includes `with-shadcn`, `with-tailwindcss`, `with-router-uniwind`, `with-moti`, `with-reanimated`, `with-skia`, `with-victory-native`, `with-widgets`, `with-custom-font`, `with-sqlite`, `with-satori`; scaffold with `npx --yes @expo/agent-cli@latest new my-app --example with-skia` — [expo/skills expo-examples](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-examples/SKILL.md); repo [github.com/expo/examples](https://github.com/expo/examples)
- Expo skills repo itself is MIT ("Official AI agent skills from the Expo team") — [github.com/expo/skills](https://github.com/expo/skills)
- Expo UI multiplatform demo — [react-native-tvos/ExpoUITV](https://github.com/react-native-tvos/ExpoUITV) (linked from [Expo UI docs](https://docs.expo.dev/versions/latest/sdk/ui/))
- HeroUI Native example app ("pre-configured … Uniwind configuration ready") — [heroui-inc/heroui-native-example](https://github.com/heroui-inc/heroui-native-example); HeroUI preview app on the App Store — [npm heroui-native README](https://www.npmjs.com/package/heroui-native)
- React Native Reusables preview app and docs with QR previews — [reactnativereusables.com](https://reactnativereusables.com/docs)
- Open-source Expo workout trackers: Ischys — "free, open-source workout tracker … for iPhone and Android, with Apple Watch and Wear OS companions … public under the MIT licence" (Expo + local SQLite) — [ischys.app](https://ischys.app/open-source-workout-tracker); skulpt — "local-first workout tracker for iOS, Android, and Apple Watch, built with React Native, Expo, and SQLite" (31 stars) — [GitHub topic workout-planner](https://github.com/topics/workout-planner); LiftLog (react-native + .NET, 623 stars) — [GitHub topic gym](https://github.com/topics/gym?l=typescript); Lifts — [github.com/Benflex1/lifts](https://github.com/Benflex1/lifts) (licence not checked)
- NativewindUI (Ronin Technologies): free components MIT, paid components/templates under a commercial licence; pricing page shows $99/quarter and a $299 lifetime plan — [nativewindui.com/pricing](https://nativewindui.com/pricing); [GitHub roninoss/nativewindui](https://github.com/roninoss/nativewindui)
- HeroUI Native Pro (paid; includes templates such as an AI Chat template) — [heroui.pro releases](https://heroui.pro/docs/native/releases)
- Tamagui Takeout (paid starter) mentioned — [useaxentix.com Tamagui articles](https://useaxentix.com/blog/tamagui/)
- Other paid kits writing comparison guides: ExpoKit, Appetite UI, Patine — [expokit.in](https://expokit.in/docs/best-react-native-ui-libraries), [appetiteui.com](https://www.appetiteui.com/blog/best-react-native-ui-kits), [patine.dev](https://patine.dev/docs/resources/comparison)

### Inferences
- Best learning path for an agent-assisted founder: scaffold from `expo/examples` for each integration, read Ischys/skulpt for real workout-logging data models, and use HeroUI/Reusables preview apps as a visual catalogue.

### Gaps
- Licences of LiftLog, Lifts and skulpt not verified; Tamagui Takeout and ExpoKit prices not verified.

---

## What do the official Expo agent skills recommend for UI?

### Takeaway
The official Expo skills (local copy, commit 6ec5639, 11 Dec 2026, MIT) push a "native first" stack: `@expo/ui` (SwiftUI/Compose) for sheets, pickers, sliders, toggles, menus and settings-style lists; Expo Router `NativeTabs` for tabs and `formSheet` for sheet screens; `expo-symbols` for icons; `expo-glass-effect` for Liquid Glass; Reanimated 4 + Gesture Handler + expo-haptics for motion; Lottie for celebrations; Skia only for heavy custom drawing; FlatList/FlashList for long lists; inline styles with a small token theme (they adapt to NativeWind/Tamagui/Unistyles if already present).

### Cited Findings (local copy of github.com/expo/skills, plugins/expo/skills/*)
- expo-ui: "`@expo/ui` renders real native UI from React: SwiftUI on iOS, Jetpack Compose on Android." Universal layer "requires SDK 56+ and works in Expo Go — no custom build needed" — [expo-ui SKILL.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-ui/SKILL.md)
- expo-ui: "Before using Reanimated, `@gorhom/bottom-sheet`, React Native's built-in Switch/Picker, or any community UI library … use `@expo/ui` instead" (BottomSheet, List+ListItem, Switch, Slider, datetimepicker, Menu, FieldGroup, Collapsible) — same source
- expo-ui: "`List` is NOT a virtualized scrolling list … use FlatList or FlashList" — same source (note: SDK 58 changelog says Expo UI `List` now virtualizes, so this line lags the SDK 58 release — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58))
- expo-ui drop-in replacements under `@expo/ui/community/<name>`: `@gorhom/bottom-sheet`, datetimepicker, masked-view, `@react-native-menu/menu`, pager-view, picker, segmented-control, slider — [drop-in-replacements.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-ui/references/drop-in-replacements.md)
- expo-native-ui library preferences: `expo-symbols` not `@expo/vector-icons`; `expo-image`; `expo-glass-effect`; `Color` from `expo-router` for semantic light/dark colours; `react-native-safe-area-context`; `expo-audio`/`expo-video` not `expo-av`; SDK 56+: import React Navigation via `expo-router/react-navigation`; `boxShadow` not legacy shadows; `borderCurve: 'continuous'`; `fontVariant: 'tabular-nums'` for counters; "CSS and Tailwind are not supported - use inline styles" (their default convention) — [expo-native-ui SKILL.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-native-ui/SKILL.md)
- expo-native-ui: "Always try Expo Go first before creating custom builds"; custom builds needed only for local Expo modules, Apple targets (widgets, app clips via `@bacons/apple-targets`), third-party native modules not in Expo Go, custom native config — same source
- visual effects: check both `isLiquidGlassAvailable()` and `isGlassEffectAPIAvailable()` — [visual-effects.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-native-ui/references/visual-effects.md)
- expo-router: form sheets via `presentation: "formSheet"`, `sheetAllowedDetents`, `sheetGrabberVisible`; transparent `contentStyle` gives liquid glass on iOS 26+; zoom transitions iOS 18+, SDK 55+ — [form-sheet.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-router/references/form-sheet.md)
- expo-design-system: one token theme (colors, 4-pt spacing, typography ramp mirroring Apple text styles, radius, shadows, motion); "Never introduce a second system beside an existing one"; named anti-patterns of AI-made apps: "The Web Modal", "Everything's a Card", "Emoji Iconography", "The Purple-Gradient Hero", "The Spinner Blink" — [expo-design-system SKILL.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-design-system/SKILL.md)
- expo-animation (with Emil Kowalski): "Reanimated, not core Animated"; decision table (see Motion section); "Tab switches never slide"; haptics rules; reduced motion; "Reanimated 4.1.1 and 4.5.1 reject raw 'cubic-bezier(...)' strings" — [expo-animation SKILL.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-animation/SKILL.md)
- expo-dom: see Web marketplaces section — [expo-dom SKILL.md](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-dom/SKILL.md)
- expo-examples: ~70 `with-*` demos (see Examples section) — [expo-examples](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-examples/SKILL.md)

### Inferences
- The skills' default (inline styles + native components) is the lowest-friction path for an agent; adding a Tailwind engine is a deliberate choice the skills will respect but not recommend.
- The local skill copy lags SDK 58 in two places (native tabs import path; Expo UI List virtualization). Agents should check docs.expo.dev `.md` pages for the installed SDK (`npx @expo/agent-cli docs:sync`, per Expo docs pages).

### Gaps
- None material.

---

## Final output: recommended stack (one choice per need + fallback) and beginner traps

### Takeaway
Recommended for an Expo SDK 58 iOS-first premium fitness app: **native chrome (Expo Router native tabs + form sheets + @expo/ui controls + expo-symbols + Liquid Glass) + a small own token theme with custom React Native views for branded screens + Reanimated 4 / Gesture Handler 3 / expo-haptics + @shopify/react-native-skia 2.x for rings and confetti + Lottie for level-ups + gifted-charts (or victory-native 42) for charts + FlashList + expo-sqlite + view-shot/expo-sharing + RevenueCat later.** Tailwind (Uniwind + React Native Reusables) is the fallback if the founder strongly prefers class-based styling.

### Cited Findings (each line's evidence is in the sections above)
| Need | Choice | Fallback | Status (Dec 2026) |
|---|---|---|---|
| Tabs | Expo Router native tabs `expo-router/native-tabs` | Expo Router JS tabs | stable since SDK 58 — [docs](https://docs.expo.dev/router/advanced/native-tabs/) |
| Screen sheets | `presentation: 'formSheet'` | `@expo/ui` BottomSheet | — [expo-router skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-router/references/form-sheet.md) |
| In-screen sheet | `@expo/ui` BottomSheet | `@lodev09/react-native-true-sheet` 4.2.1 | — [expo-ui skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-ui/SKILL.md) |
| Controls (switch, slider, picker, menu, date) | `@expo/ui` 58.x | RN core / community | in Expo Go — [docs](https://docs.expo.dev/versions/latest/sdk/ui/) |
| Icons | `expo-symbols` 58.0.5 | `@expo/vector-icons` 15.1.1 | — [docs](https://docs.expo.dev/versions/latest/sdk/symbols/) |
| Glass | `expo-glass-effect` 58.0.6 (iOS 26+) | `expo-blur` 58.0.6 | — [docs](https://docs.expo.dev/versions/latest/sdk/glass-effect/) |
| Styling/theme | own token theme (`src/theme/`) + `Color` semantic colours, light/dark | Uniwind 1.14.1 + React Native Reusables | — [design-system skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-design-system/SKILL.md) |
| Animation | Reanimated 4 (SDK 58: 4.7.1) + worklets | Reanimated CSS transitions only | — [docs](https://docs.expo.dev/versions/latest/sdk/reanimated/) |
| Gestures | Gesture Handler 3 (SDK 58: ~3.3.0) | — | — [docs](https://docs.expo.dev/versions/latest/sdk/gesture-handler/) |
| Rings, gradients, confetti | `@shopify/react-native-skia` 2.14.0 + `react-native-fast-confetti` 2.0.2 | react-native-svg 15.x + Reanimated | — [docs](https://docs.expo.dev/versions/latest/sdk/skia/) |
| Number roll-ups | `number-flow-react-native` 0.5.1 | own Reanimated digit wheel | young package — [npm](https://www.npmjs.com/package/number-flow-react-native) |
| Level-up moment | Lottie 7.5.2 + haptic success | Rive `@rive-app/react-native` 0.5.x | — [npm](https://www.npmjs.com/package/lottie-react-native) |
| Charts | react-native-gifted-charts 1.4.83 | victory-native 42.x (Skia 2.x) | — [npm](https://www.npmjs.com/package/react-native-gifted-charts) |
| Long lists | FlashList 2.3.x | Legend List 3.9.x | — [docs](https://docs.expo.dev/versions/latest/sdk/flash-list/) |
| Haptics | expo-haptics 58.0.8 | — | — [docs](https://docs.expo.dev/versions/latest/sdk/haptics/) |
| Images | expo-image 58.0.19 | — | — [docs](https://docs.expo.dev/versions/latest/sdk/image/) |
| Fonts | expo-font + `@expo-google-fonts/*` (Fraunces, Inter, Figtree, Instrument Serif exist) | bundled .ttf via config plugin | — [docs](https://docs.expo.dev/versions/latest/sdk/font/) |
| Share card | react-native-view-shot + expo-sharing | Skia snapshot | in Expo Go — [docs](https://docs.expo.dev/versions/latest/sdk/captureRef/) |
| Keyboard | react-native-keyboard-controller (SDK 58: 1.22.7) | KeyboardAvoidingView | — [docs](https://docs.expo.dev/versions/latest/sdk/keyboard-controller/) |
| Forms | local state + zod 4 | react-hook-form 7.93 | — [npm](https://www.npmjs.com/package/zod) |
| Storage | expo-sqlite 58.0.19 | MMKV 4.3.2 (dev build) | — [docs](https://docs.expo.dev/versions/latest/sdk/sqlite/) |
| Notifications / rest-timer end | expo-notifications (local) | — | — [docs](https://docs.expo.dev/versions/latest/sdk/notifications/) |
| Live Activity / widget | expo-widgets 58.0.33 (dev build) | `@bacons/apple-targets` (Swift) | — [docs](https://docs.expo.dev/versions/latest/sdk/widgets/) |
| Paywall (later) | RevenueCat 12.x Paywalls (dev build) | Superwall `expo-superwall` 1.9.2 | — [RevenueCat](https://www.revenuecat.com/docs/getting-started/installation/expo) |

Beginner traps (each backed above):
- **Install with `npx expo install`, not `npm install`**: npm "latest" is often ahead of what SDK 58 expects (Reanimated 4.8.1 vs 4.7.1; Gesture Handler 3.5.1 vs ~3.3.0; view-shot 6.4.0 vs 6.1.1; keyboard-controller 1.25.0 vs 1.22.7) — [expo-animation skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-animation/SKILL.md); Expo docs pages cited above.
- **Two Skia packages**: `@shopify/react-native-skia` 2.x (Expo Go) vs `react-native-skia` 3.x (Graphite, dev build). victory-native ≥43 peers the new `react-native-skia` (2.15.5–<3) while `react-native-fast-confetti` peers `@shopify/react-native-skia` 2.x — installing both names risks duplicate native code — [npm victory-native](https://www.npmjs.com/package/victory-native); [npm react-native-fast-confetti](https://www.npmjs.com/package/react-native-fast-confetti); [Skia v3 migration](https://wcandillon.github.io/react-native-skia/docs/getting-started/migration/)
- **NativeWind v5 is RC** (5.0.0-rc.2); NativeWind 4.2.7 = Tailwind v3. Don't mix NativeWind and Uniwind; don't add a Tailwind kit next to a hand-made theme ("Never introduce a second system") — [nativewind.dev/v5](https://www.nativewind.dev/v5); [design-system skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-design-system/SKILL.md)
- **`@gorhom/bottom-sheet`**: no release since 2026-05-09, README still says "Reanimated v1-3", warnings with Reanimated ≥4.6 — [GitHub issue #2785](https://github.com/gorhom/react-native-bottom-sheet/issues/2785)
- **Needs a development build (not Expo Go)**: expo-widgets/Live Activities, RevenueCat, Superwall (native SDK), Unistyles 3 / MMKV 4 (Nitro), Skia v3, push notifications on Android, Apple targets — [widgets docs](https://docs.expo.dev/versions/latest/sdk/widgets/); [RevenueCat docs](https://www.revenuecat.com/docs/getting-started/installation/expo); [Unistyles README](https://www.npmjs.com/package/react-native-unistyles); [notifications docs](https://docs.expo.dev/versions/latest/sdk/notifications/)
- **Unmaintained/deprecated**: `software-mansion-labs/expo-live-activity` (deprecated, archived Jun 2026 → use expo-widgets); `react-native-confetti-cannon` (last publish 2021); `moti` (last publish Jan 2025); `@gluestack-ui/themed` (last publish Apr 2025, superseded by v5 core); `react-native-animated-rolling-numbers` (Feb 2025); old `rive-react-native` (being replaced by `@rive-app/react-native`); `expo-av` (skill says use expo-audio/expo-video) — npm pages cited above; [expo-live-activity](https://github.com/software-mansion-labs/expo-live-activity)
- **Platform-specific crash**: importing `@expo/ui/swift-ui` in code that runs on Android crashes; keep in `.ios.tsx` files outside `app/` — [expo-ui skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-ui/SKILL.md)
- **Liquid Glass guard**: check `isGlassEffectAPIAvailable()`; never set GlassView opacity < 1 — [GlassEffect docs](https://docs.expo.dev/versions/latest/sdk/glass-effect/)
- **Web components pasted from 21st.dev/shadcn will not compile** in React Native — [allreactnative.com](https://allreactnative.com/shadcn-react-native/)
- **SDK 58 breaking changes for agents trained on older code**: import React Navigation via `expo-router/react-navigation` (SDK 56+); `<Host>` top-aligns on iOS; native tabs import path changed — [Expo changelog SDK 58](https://expo.dev/changelog/sdk-58); [expo-native-ui skill](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-native-ui/SKILL.md)
- **Background JS timers don't run**; schedule a local notification + Live Activity instead — [background-task docs](https://docs.expo.dev/versions/latest/sdk/background-task/)

### Inferences
- Why this stack: it maximises Expo Go compatibility for the first months (fast iteration with an AI agent), uses Apple-native chrome for the "real iOS" feel, keeps the brand where it matters (custom screens), and keeps the dependency count small. A development build becomes necessary when adding the Live Activity rest timer and the paywall — plan for EAS development builds at that point.
- This recommendation is a synthesis; the "Expo-native-first" choice follows the official Expo skills, while the Tailwind fallback follows community reviewers. Both are defensible; picking one and not mixing them matters more than which one.

### Gaps
- Not tested on device; compatibility claims rest on peer dependencies and docs.
- SDK 59 (on npm `next`) release date and changes not found; re-check versions when SDK 59 ships.

---

Treg spend for this research: 22 GitHub repo profiles × $0.00165 = $0.0363; 15 Perplexity fast searches × $0.001 = $0.0150; 2 page scrapes × $0.00025 = $0.0005. **Total ≈ $0.0518** (budget $0.15; no call above $0.01). Free sources: npm registry, docs.expo.dev, expo.dev changelog, local Expo skills copy.
