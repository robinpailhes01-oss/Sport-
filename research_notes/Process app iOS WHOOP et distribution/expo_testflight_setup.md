# Expo iOS app: from empty folder to TestFlight on the founder's iPhone (state 12 December 2026)

Scope: a non-developer founder with a paid Apple Developer Program membership, an AI coding agent working in a cloud Linux session, no Mac. App = workout creation/tracking with game-like goals, accounts, later a subscription, later a WHOOP connection.
Method: official pages fetched on 2026-12-12 (Expo docs as `.md`, each with its `modificationDate`; Apple Developer pages; npm registry), plus the local copy of the official Expo skills repository (commit 6ec5639, dated 2026-12-11). Raw downloads are in `/tmp/claude-0/s/841276127160/scratchpad/data2/build/`. Note: Expo's docs now call the services "Expo Build / Expo Submit / Expo Update / Expo Workflows" (formerly "EAS ..."); the command-line tool is still `eas` (`eas-cli`).

## Ordered process: empty folder → build installed on the founder's iPhone via TestFlight (who does what)

### Takeaway
Everything can be done without a Mac: the agent builds in Expo's cloud (macOS build servers) and uploads with `eas submit`. The founder must do the Apple-account steps himself in a browser (agreements, app record, API-key access, and the Apple ID + two-factor login during `eas credentials`), then install via the TestFlight app on his iPhone. The agent cannot do Apple logins/2FA or Apple's legal and business screens.

### Cited Findings
Ordered steps (F = founder in browser/phone; A = agent in terminal):

| # | Who | Step | Source |
|---|---|---|---|
| 1 | F | Apple Developer Program already paid. In App Store Connect > Business, the **Account Holder** signs the latest agreement; "You can't add an app to your account until the Account Holder signs the latest agreement in the Business section." | [Apple – Add a new app](https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app/) |
| 2 | F | Since the company is in the EU: provide DSA trader status (required for EU distribution since 2025-02-17; for updates since 2024-10-16). Also answer the new age-rating questions. | [Apple – Upcoming requirements](https://developer.apple.com/news/upcoming-requirements/) |
| 3 | F | Create a free Expo account (expo.dev). Free plan: 15 iOS builds/month. | [expo.dev/pricing.md](https://expo.dev/pricing.md) |
| 4 | A | `npx create-expo-app@latest` (docs) — or, per the official skills, `npx --yes @expo/agent-cli@latest new <dir>`; folder layout per `expo-project-structure` (routes only in `src/app`). New projects include `AGENTS.md`, and `.claude/settings.json` when Claude Code is installed. | [Expo – Create a project (mod. 2026-11-26)](https://docs.expo.dev/get-started/create-a-project/); skills `expo-overview`, `expo-project-structure` |
| 5 | A | Set `ios.bundleIdentifier` in app config (e.g. `com.yourcompany.yourapp`); a fresh create-expo-app often has none. | [Expo – Submit to App Store (mod. 2026-11-30)](https://docs.expo.dev/submit/ios/); skill `eas-simulator` prerequisites |
| 6 | A (+F) | `eas login` — in a headless cloud session, use an `EXPO_TOKEN` access token that the founder creates (expo.dev → Account → Access Tokens) instead of browser login; then `eas init` (links the project, writes `extra.eas.projectId`) and `eas build:configure` (creates `eas.json`). | skills `eas-app-stores`, `eas-simulator`; [Expo – Submit iOS (CI section)](https://docs.expo.dev/submit/ios/) |
| 7 | A | In `eas.json`: `"cli": {"appVersionSource": "remote"}`, `"production": {"autoIncrement": true}`, a `development` profile with `"developmentClient": true, "distribution": "internal"`, and `submit.production.ios.ascAppId`. | [Expo – App versions](https://docs.expo.dev/build-reference/app-versions/); skill `eas-app-stores` |
| 8 | F | Create the app record in App Store Connect (Apps → + → New App: platform, name, primary language, bundle ID, SKU, user access). Roles: Account Holder, App Manager or Admin. Note the app's **Apple ID** = `ascAppId` (App Information). | [Apple – Add a new app](https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app/); [Expo – Submit iOS](https://docs.expo.dev/submit/ios/) |
| 9 | F | (Needed for non-interactive/CI use) The Account Holder requests App Store Connect API access once (Users and Access → Integrations → Request Access). Apple says requests are "reviewed and approved on a case-by-case basis". | [Apple – ASC API](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-api/) |
| 10 | F at the agent's terminal | Run `eas credentials -p ios` interactively → log in with Apple ID + 2FA → "Build Credentials: All" (Expo generates and stores the distribution certificate and provisioning profile) → "App Store Connect: Manage your API Key" → "Set up your project to use an API Key for Expo Submit" (EAS creates a **team** key). On an individual Apple account, only the Account Holder can generate signing credentials. The skills forbid the agent from typing Apple passwords/2FA: the account owner completes this privately. | [Expo – Production build tutorial](https://docs.expo.dev/tutorial/eas/ios-production-build/); [Expo – Submit iOS](https://docs.expo.dev/submit/ios/); [Expo – Apple roles (mod. 2026-12-01)](https://docs.expo.dev/app-signing/apple-developer-program-roles-and-permissions/); skill `eas-app-stores` |
| 11 | A | `eas build --platform ios --profile production`. The first build asks "iOS app only uses standard/exempt encryption?"; answering Y adds `ios.infoPlist.ITSAppUsesNonExemptEncryption: false`. Once credentials and the API key exist, the agent can run with `--non-interactive`. | [Expo – Production build tutorial](https://docs.expo.dev/tutorial/eas/ios-production-build/); [Expo – Apple roles](https://docs.expo.dev/app-signing/apple-developer-program-roles-and-permissions/) |
| 12 | A | `eas submit --platform ios --profile production --id <BUILD_ID>` (the skills insist on an explicit, verified build ID), or `eas build -p ios --auto-submit`. Optional: `--groups "<internal group>" --what-to-test "..."`. | skill `eas-app-stores`; [Expo – TestFlight](https://docs.expo.dev/submit/testflight/) |
| 13 | — | Apple processing: "usually 5 to 10 minutes, though there is no guaranteed time" (Expo TestFlight page) / "usually 10-15 minutes" (Expo Submit page); Apple emails when done. | [Expo – TestFlight](https://docs.expo.dev/submit/testflight/); [Expo – Submit iOS](https://docs.expo.dev/submit/ios/) |
| 14 | F | App Store Connect → TestFlight → + Internal Testing → create group → add himself (an App Store Connect user) as tester. Optionally tick "Enable automatic distribution". | [Apple – Add internal testers](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/) |
| 15 | F (iPhone) | Install the free TestFlight app, tap the invitation email ("View in TestFlight"), accept, Install. Internal testing needs no Beta App Review. | [Apple – TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/); [Expo – Production build tutorial](https://docs.expo.dev/tutorial/eas/ios-production-build/) |

Shortcut: `npx testflight` "creates your credentials, runs a production build on Expo Build, and submits it for internal testing via TestFlight" — [Expo – TestFlight](https://docs.expo.dev/submit/testflight/). The skills pin `npx testflight@1.0.4` and say to use it only when the combined flow is requested and the package origin is verified (skill `eas-app-stores`).

### Inferences
- The founder's single hands-on session with the agent is step 10, done once (estimated at about 15 minutes; this duration is my estimate, not a sourced figure). Once Expo stores the certificate, the profile and a team ASC API key, the agent can build and submit non-interactively from Linux. Profiles and certificates expire after a year and must then be renewed.
- A practical order for the founder: steps 1–2 and 8 in one browser sitting, then step 10 with the agent. The agent then does 11–13 alone, and the founder finishes with steps 14–15 on the phone.

### Gaps
- Exact current wording/screens of the App Store Connect "New App" dialog fields (SKU etc.) beyond the Apple help page: not re-verified screen by screen.
- No official statement found on whether the `eas credentials` Apple login works from a cloud terminal relayed to the founder (2FA code typed by the founder). The skills only say the owner must do it "privately".

## Current Expo SDK, new project shape, Expo Go vs development builds

### Takeaway
The current stable release is Expo SDK 58 (expo 58.1.3, React Native 0.88.2, React 19.3.0, Expo Router 58.1). SDK 59 is a pre-release (npm `next` tag since 9 Dec 2026). New projects use TypeScript, Expo Router and the New Architecture, which is mandatory since SDK 55. Expo Go is a playground. A development build ("your own Expo Go") becomes required once native modules such as in-app purchases (RevenueCat) or HealthKit are used.

### Cited Findings
- npm dist-tags on 2026-12-12: `latest` = 58.1.3, `next` = 59.0.1, `sdk-57` = 57.0.34 — [npm dist-tags](https://registry.npmjs.org/-/package/expo/dist-tags). Publish dates: 58.0.0 on 2026-09-29; 59.0.0 on 2026-12-09; 59.0.1 on 2026-12-12 — [npm registry](https://registry.npmjs.org/expo).
- SDK 58.1.3 bundles react-native 0.88.2, react 19.3.0, expo-router ~58.1.0, react-native-reanimated 4.7.1, expo-dev-client ~58.0.23, expo-updates ~58.0.23 — [unpkg bundledNativeModules.json](https://unpkg.com/expo@58.1.3/bundledNativeModules.json). SDK 59.0.1 bundles RN 0.89.0 — [unpkg](https://unpkg.com/expo@59.0.1/bundledNativeModules.json).
- eas-cli latest on npm = 28.3.0 (2026-12-12) — [npm](https://registry.npmjs.org/eas-cli/latest).
- "SDK 55 and later run entirely on the New Architecture ... cannot be disabled" — [Expo – New Architecture (mod. 2026-11-17)](https://docs.expo.dev/guides/new-architecture/).
- Create: `npx create-expo-app@latest`; `--example` to start from an example; Linux supported; a new project includes AGENTS.md; Claude Code plugin: `claude plugin install expo@claude-plugins-official` — [Expo – Create a project (mod. 2026-11-26)](https://docs.expo.dev/get-started/create-a-project/).
- "A development build is essentially your own version of Expo Go where you are free to use any native libraries" and "is recommended when you want to create your own app and release to app stores". Building with Expo Build lets you "create iOS builds from any operating system"; building locally for an iPhone needs macOS (Linux can only build Android) — [Expo – Development builds intro (mod. 2026-11-02)](https://docs.expo.dev/develop/development-builds/introduction/).
- "In-app purchase libraries require configuring custom native code. Native code is not configurable when using Expo Go. Instead, create a development build" — [Expo – In-app purchases (mod. 2026-09-25)](https://docs.expo.dev/guides/in-app-purchases/).
- Expo Go from the App Store supports only the latest SDK — [Expo – Expo Go version mismatch](https://docs.expo.dev/troubleshooting/expo-go-version-mismatch/).
- HealthKit: no first-party Expo module found in the Expo docs index ([llms.txt](https://docs.expo.dev/llms.txt)). The README of the community library `@kingstinct/react-native-healthkit` says: "Usage with Expo is possible - just keep in mind it will not work in Expo Go and you'll need to roll your own Dev Client" — [unpkg README v11.1.1](https://unpkg.com/@kingstinct/react-native-healthkit@11.1.1/README.md) (non-Expo source, found via a Treg search).
- Skill `expo-dev-client` lists when a dev client is needed: local Expo modules, Apple targets (widgets), third-party native modules not in Expo Go, config plugins, remote push, universal links. It adds: "Development clients are the recommended setup for any real or production app."

### Inferences
- Start on SDK 58 (stable) and wait until SDK 59 leaves the `next` tag. Since accounts and a subscription are planned, go straight to a development build rather than Expo Go.

### Gaps
- The official Expo changelog announcements of SDK 58/59 were not read. Versions come from the npm registry, which is authoritative for published packages.

## Expo Build for iOS from Linux: credentials, account-holder-only steps, signing, duration, prices

### Takeaway
iOS builds run on Expo's macOS cloud workers and are launched from Linux. Expo manages signing fully after one interactive `eas credentials` session by the Apple Account Holder (Apple ID + 2FA). A team App Store Connect API key then lets builds and submissions run without an Apple login. The Free plan gives 15 iOS builds/month on a low-priority queue (90+ minute waits possible at peak) with a 45-minute timeout. Starter costs $19/month with $45 of build credit (an iOS build costs $2 on a medium worker, $4 on a large one).

### Cited Findings
- Apple ID login: EAS CLI asks "Do you want to log in to your Apple account?". The login is optional when credentials are already stored, and `--non-interactive` uses the stored credentials. With no credentials stored, it fails with "Credentials are not set up. Run this command again in interactive mode." — [Expo – Apple roles (mod. 2026-12-01)](https://docs.expo.dev/app-signing/apple-developer-program-roles-and-permissions/).
- "On individual Apple Developer accounts, only the Account Holder role can generate app signing credentials" — same page.
- Credentials needed: distribution certificate, ad hoc profile (device installs), distribution profile (App Store), push key (if push) — same page. Limits: max 3 distribution certificates per account, max 2 APNs keys, profiles expire after 12 months (no effect on live apps) — [Expo – App credentials (mod. 2026-11-13)](https://docs.expo.dev/app-signing/app-credentials/).
- Team ASC API key: only the Account Holder or an Admin can create one; "When EAS CLI generates a key for you, it creates a team key". Individual keys work only for Submit/Metadata and cannot manage certificates, profiles or devices — [Expo – Submit iOS (mod. 2026-11-30)](https://docs.expo.dev/submit/ios/). Apple: the Account Holder must first request API access; keys "can only be downloaded once" — [Apple – ASC API](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-api/).
- App-specific password alternative: `EXPO_APPLE_APP_SPECIFIC_PASSWORD` + `appleId` in eas.json — [Expo – Submit iOS](https://docs.expo.dev/submit/ios/).
- Since 2026-04-28, uploads must be built with Xcode 26 / iOS 26 SDK — [Apple – Upcoming requirements](https://developer.apple.com/news/upcoming-requirements/). Expo's macOS images include e.g. `macos-tahoe-26.6-xcode-27.2`. Expo warns: "Apps built on Xcode 27 images, including `latest`, launch on iOS 27 only if they use the UIKit scene life cycle" (on SDK 57: `ios.enableSceneSupport`) — [Expo – Build infrastructure (mod. 2026-11-09)](https://docs.expo.dev/build-reference/infrastructure/).
- iOS workers: Mac mini hosts, fresh macOS VM per build; medium = 5 performance cores, 20 GiB RAM; large = 10 cores, 40 GiB — same page.
- Prices (fetched 2026-12-12), from [expo.dev/pricing.md](https://expo.dev/pricing.md):
  - Free, $0: "15 Android and 15 iOS builds"; low-priority queue ("At peak times, you may experience wait times of 90+ minutes"); "45-minute build timeout"; 60 min of CI/CD Workflows; updates to 1K MAUs; max 1 concurrent macOS job.
  - Starter, $19/month: $45 build credit; high priority; 2-hour timeout; large workers; 3K MAUs; Expo Simulators.
  - Production, $199/month: $225 credit; 50K MAUs.
  - Flat rate per build: iOS medium $2, iOS large $4.
  - The plans page adds "For $19 per month, you get $45 of build credit", and Free accounts "cannot incur overage charges" — [Expo – Plans (mod. 2026-11-02)](https://docs.expo.dev/billing/plans/).
- Max 50 pending builds per platform; a build is canceled beyond the plan's max duration — [Expo – Build limitations](https://docs.expo.dev/build-reference/limitations/).
- Build duration is not stated on any official Expo page found. Non-official sources say "iOS builds typically take 10-25 minutes" ([applaunchclub blog](https://www.applaunchclub.co/blog/eas-build-guide-for-expo-apps)) and "10-20 minutes" ([talkthinkdo](https://talkthinkdo.com/services/mobile-app-cicd/)); unconfirmed.
- Skills: before uploading, check `.easignore`, which overrides `.gitignore`, so a gitignored secret can still be uploaded. A build failure "does not authorize revoking keys, resetting signing ... accepting legal agreements, or changing a plan" — skill `eas-app-stores`.

### Inferences
- On the Free plan, the founder's main cost is waiting time on the low-priority queue, not money. Starter ($19) is worth it during active development: about 22 medium iOS builds from the $45 credit at $2 each, plus Expo Simulators.

### Gaps
- Official typical build time: not found.
- No official statement on whether Apple ID login from EAS CLI handles the latest 2FA flows without issue in 2026. The only related statement is "EAS CLI can only accept an Apple account's email and password" (federated accounts are unsupported).

## Expo Submit to TestFlight: steps, required config, processing time, common failures

### Takeaway
`eas submit -p ios` uploads a store-signed (`distribution: store`) build to App Store Connect. The required config is:
- a bundle identifier;
- an `ascAppId` (for non-interactive runs);
- remote, auto-incremented build numbers;
- the encryption declaration;
- a privacy manifest where needed;
- a usage-description string for every permission.

Most first-time failures are either account-side (agreement, missing app record, missing API key) or binary-side (duplicate build number, icon alpha channel, missing compliance).

### Cited Findings
- Required: paid Apple Developer account; `ios.bundleIdentifier`; `submit.production.ios.ascAppId` (needed in non-interactive mode) — [Expo – Submit iOS](https://docs.expo.dev/submit/ios/).
- "TestFlight only accepts builds with `"distribution": "store"`", the default for the production profile — [Expo – TestFlight](https://docs.expo.dev/submit/testflight/).
- Versioning: you set `version` (CFBundleShortVersionString) yourself. `ios.buildNumber` (CFBundleVersion) is auto-incremented with `cli.appVersionSource: "remote"` + `autoIncrement: true`, recommended since EAS CLI 12 — [Expo – App versions](https://docs.expo.dev/build-reference/app-versions/).
- Export compliance: Apple asks encryption questions for each version unless the Info.plist key is set — [Apple – Export compliance](https://developer.apple.com/help/app-store-connect/manage-app-information/overview-of-export-compliance/). Expo: the first-build prompt adds `ios.infoPlist.ITSAppUsesNonExemptEncryption: false` — [Expo tutorial](https://docs.expo.dev/tutorial/eas/ios-production-build/). The skill gives an alternative: `expo.ios.config.usesNonExemptEncryption: false` — skill `eas-app-stores` (`ios-app-store.md`).
- Privacy manifest: `expo.ios.privacyManifests` (`NSPrivacyAccessedAPITypes` + reasons). Apple emails "within a few minutes of submitting" if reasons are missing — [Expo – Privacy manifests (mod. 2026-12-02)](https://docs.expo.dev/guides/apple-privacy/). Required since 2024-05-01 — [Apple – Upcoming requirements](https://developer.apple.com/news/upcoming-requirements/).
- Usage strings go in `ios.infoPlist` (e.g. `NSCameraUsageDescription`); "If you don't configure or explain the native permissions properly it may result in your app getting rejected" — [Expo – Permissions (mod. 2026-11-13)](https://docs.expo.dev/guides/permissions/).
- Processing: 5–10 min ([Expo – TestFlight](https://docs.expo.dev/submit/testflight/)), 10–15 min ([Expo – Submit iOS](https://docs.expo.dev/submit/ios/)), 5–30 min (skill `eas-app-stores`).
- Failures and fixes (skill `eas-app-stores`, `testflight.md` / `ios-app-store.md`, unless noted):

| Symptom | Fix |
|---|---|
| "Required agreement missing or expired" | The Account Holder must accept it |
| "No suitable application records found" | Create the app record with a matching bundle ID |
| "The bundle version must be higher" | Compare the archive's CFBundleVersion with the remote counter |
| "Missing compliance information" | Set the encryption flag |
| "Invalid large app icon / alpha channel" | Remove alpha from the default icon PNG and rebuild |
| "Upload accepted but no installable build" | Check processing/compliance and group assignment |
| "App Store Connect API Keys cannot be set up in --non-interactive mode." | Assign an API key to the app or bring your own credentials — [Expo – Submit iOS](https://docs.expo.dev/submit/ios/) |

- Status commands (the skill authors verified them with EAS CLI 23.2.0): `eas submit:list`, `submit:view`, `submit:status`, `submit:retry` — skill `eas-app-stores`.

### Inferences
- Put the encryption flag in app config from day one, so the first `eas build --non-interactive` doesn't stop on the prompt.

### Gaps
- Apple's exact list of upload-time validation errors for 2026 (ITMS codes) not fetched.

## TestFlight rules today (internal vs external, expiry, test information, beta review time)

### Takeaway
Internal testing covers up to 100 App Store Connect users, needs no review and is available right after processing. External testing reaches up to 10,000 testers by email or public link. It requires a Beta App Description, a feedback email and a Beta App Review of the first build of each version. Builds expire after 90 days. For App Review overall, Apple reviews 50% of submissions in under 24 h and 90% in under 48 h; it doesn't publish a separate beta-review figure.

### Cited Findings
- Internal testing: up to 100 App Store Connect users. External: up to 10,000. The first build added to an external group goes to App Review. "You can test a build for up to 90 days" — [Apple – TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/).
- Internal: the AH, Admin, App Manager, Developer and Marketing roles can manage it; there is an "Enable automatic distribution" option; testers accept via the TestFlight app — [Apple – Add internal testers](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/).
- External testing rules — [Apple – Invite external testers](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/):
  - an internal group must exist first;
  - up to six builds per 24 h for TestFlight App Review;
  - one build per version in review at a time;
  - public link with an optional tester limit of 1–10,000 and device/OS criteria.
- Test Information: Beta App Description (required) and Feedback Email; the AH, Admin and App Manager roles can enter them — [Apple – Provide test information](https://developer.apple.com/help/app-store-connect/test-a-beta-version/provide-test-information/). Expo adds: if the app has a login, enable "Sign-in Information" with a test account — [Expo – TestFlight](https://docs.expo.dev/submit/testflight/).
- Expo's table: 30 devices per tester; builds expire 90 days from upload; internal builds reach testers "Immediately after processing" — [Expo – TestFlight](https://docs.expo.dev/submit/testflight/).
- "Internal distribution is not internal testing": internal distribution is an ad hoc build installed from a URL, internal testing goes through TestFlight — same page.
- TestFlight builds must not be distributed in exchange for compensation; significant updates should go to TestFlight review — [App Review Guidelines 2.2 (last updated 2026-10-16)](https://developer.apple.com/app-store/review/guidelines/).
- "App Review ... typically reviewing at least 50% of submissions in less than 24 hours and 90% in less than 48 hours"; more than 40% of unresolved issues relate to guideline 2.1 App Completeness — [Apple – App Review](https://developer.apple.com/distribute/app-review/).

### Inferences
- For the founder testing alone, internal testing is enough: no review and no Test Information needed.

### Gaps
- Specific typical duration for TestFlight *Beta* App Review: not found on an official page.

## Testing on a real iPhone during development without a Mac

### Takeaway
The route to a real iPhone without a Mac:
1. Register the iPhone with `eas device:create` (a URL/QR code opened on the phone).
2. Build the `development` profile (`developmentClient: true`, `distribution: internal`) in the cloud.
3. Install it from the build page link and enable iOS Developer Mode.
4. Load the JavaScript from the agent's dev server through a tunnel.

An alternative is a development build distributed through TestFlight. Without a Mac there is no local iOS Simulator (Expo Simulators, paid, replaces it) and no Xcode debugging.

### Cited Findings
- `eas device:create` "gives us a URL or QR code to share for device registration". The ad hoc profile lists the allowed UDIDs, so a new device needs a new build or `eas build:resign` — [Expo – Internal distribution tutorial](https://docs.expo.dev/tutorial/eas/internal-distribution-builds/); [Expo – Internal distribution (mod. 2026-11-30)](https://docs.expo.dev/build/internal-distribution/).
- Ad hoc limit: 100 iPhones per year. On new or renewed memberships, a device may take "up to 24–72 hours" to register at Apple — same pages.
- Internal build URLs are public by default (a 32-character UUID); you can require Expo sign-in in project settings — [Expo – Internal distribution](https://docs.expo.dev/build/internal-distribution/).
- iOS 16+ requires Developer Mode for internal distribution builds. It is enabled directly on the device: an alert appears on first launch, then Settings — [Expo – iOS Developer Mode](https://docs.expo.dev/guides/ios-developer-mode/).
- The dev client connects to Metro by scanning the QR code. Tunneling: `npm i -g @expo/ngrok` then `npx expo start --tunnel`, which is "accessible from any device with internet access" — [Expo – Use development builds](https://docs.expo.dev/develop/development-builds/use-development-builds/); [Expo CLI – Tunneling](https://docs.expo.dev/more/expo-cli/).
- Alternative: `eas build -p ios --profile development --submit` sends the dev client to TestFlight — skill `expo-dev-client`.
- Without a Mac: no local iOS Simulator and no local iPhone builds on Linux — [Expo – Development builds intro](https://docs.expo.dev/develop/development-builds/introduction/). Expo Simulators is a remote iOS simulator for Linux and cloud agents: "paid EAS plans only", sessions up to 115 min, Starter includes 60 min/month until 2027 — skill `eas-simulator`; [expo.dev/pricing.md](https://expo.dev/pricing.md).
- The splash screen must be tested in a preview/production build, not in Expo Go or a dev build — [Expo – Splash screen and app icon](https://docs.expo.dev/develop/user-interface/splash-screen-and-app-icon/).
- IAP sandbox testing needs Sandbox Apple Accounts on devices running a development-signed app with Developer Mode on — [Apple – Testing in sandbox](https://developer.apple.com/help/app-store-connect/test-in-app-purchases/overview-of-testing-in-sandbox/).

### Inferences
- From a cloud Linux session, the phone and Metro are not on the same Wi-Fi, so `--tunnel` (ngrok) is likely necessary. The cloud proxy may block ngrok, so test it early. The simplest fallback for a non-developer: preview/production builds plus EAS Update to a preview channel, viewed on the phone.

### Gaps
- No official statement on whether Expo's tunnel works through a corporate/agent HTTPS proxy.

## Day-one quality checklist (with reasons)

### Takeaway
Set these up from day one:
- the `src/` structure;
- TypeScript + `expo lint`;
- EAS environment variables, knowing that only `EXPO_PUBLIC_*` values reach the app (never put secrets there);
- Supabase Auth with session persistence and in-app account deletion;
- Sign in with Apple if any social login is offered;
- a privacy policy and permission strings;
- Sentry and PostHog (EU host);
- EAS Update with a runtime-version policy;
- Maestro flows;
- a 1024×1024 icon without transparency;
- French-first localization with `expo-localization`;
- remote versioning.

### Cited Findings
- Structure: `src/app` holds routes only; `components/`, `screens/`, `utils/` with colocated tests; `@/*` alias — skill `expo-project-structure`.
- Lint: `npx expo lint` creates `eslint.config.js` (flat config from SDK 53) — [Expo – ESLint](https://docs.expo.dev/guides/using-eslint/).
- Env vars: three visibility levels (plain text / sensitive / secret); "Secret" values are not readable outside Expo servers. Example: `eas env:set --name EXPO_PUBLIC_API_URL ... --visibility plaintext` — [Expo – Environment variables (mod. 2026-11-02)](https://docs.expo.dev/eas/environment-variables/). Only `EXPO_PUBLIC_`-prefixed vars are inlined in the client bundle — skill `expo-web-to-native` (false-friends). SDK 55+ require an EAS environment when publishing updates — skill `eas-update`.
- Supabase — [Expo – Using Supabase (mod. 2026-11-02)](https://docs.expo.dev/guides/using-supabase/):
  - the guide installs `@supabase/supabase-js` + `expo-sqlite`, and `import 'expo-sqlite/localStorage/install'` provides session storage;
  - it writes `EXPO_PUBLIC_SUPABASE_URL` / `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY`;
  - "Never put the database password or a secret key in your app. A secret key bypasses row level security";
  - without a policy, a select returns an empty array.
  - Conflict: the skill's false-friends table recommends tokens in `expo-secure-store` instead, so two official sources differ.
- Guideline 4.8 (Guidelines last updated 2026-10-16): if a third-party/social login sets up the primary account, the app must also offer an equivalent login. That login must limit data to name and email, allow a private email, and do no ad tracking without consent. It is not required if "Your app exclusively uses your company's own account setup and sign-in systems" — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Sign in with Apple with Supabase — [Supabase – Login with Apple](https://supabase.com/docs/guides/auth/social-login/auth-apple):
  - flow: `expo-apple-authentication` → `supabase.auth.signInWithIdToken({provider:'apple'})`;
  - register the bundle ID under Client IDs (plus `host.exp.Exponent` for Expo Go);
  - no Services ID or secret needed for native-only apps;
  - the full name is sent only on the first sign-in.
  - In app config, set `ios.usesAppleSignIn: true`; Expo Build enables the capability — [Expo – AppleAuthentication](https://docs.expo.dev/versions/latest/sdk/apple-authentication/).
- 5.1.1(v): "If your app supports account creation, you must also offer account deletion within the app". Deactivation alone is insufficient. With Sign in with Apple, revoke tokens via the REST API. With subscriptions, tell users billing continues through Apple — [Apple – Account deletion](https://developer.apple.com/support/offering-account-deletion-in-your-app/). 5.1.1(i): a privacy-policy link in App Store Connect metadata and in the app — [Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Health data: 5.1.3 forbids using HealthKit/fitness data for advertising or marketing, or sharing it with third parties except as allowed — [Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Subscriptions: 3.1.1 makes IAP mandatory to unlock features or subscriptions; 3.1.2 requires a subscription period of at least 7 days and ongoing value — [Guidelines](https://developer.apple.com/app-store/review/guidelines/). "To sell your apps ... or offer In-App Purchases, the Account Holder must sign the Paid Apps Agreement" and provide tax/banking info; "You won't be able to create a new app or In-App Purchase until you've agreed to the most recent version" — [Apple – Agreements](https://developer.apple.com/help/app-store-connect/manage-agreements/sign-and-update-agreements/).
- RevenueCat in Expo — [RevenueCat – Expo installation](https://www.revenuecat.com/docs/getting-started/installation/expo) (no date on page):
  - install: `npx expo install expo-dev-client`, then `npx expo install react-native-purchases react-native-purchases-ui`;
  - in Expo Go, the SDK "switches to Browser Mode" and paywalls render a placeholder;
  - "to fully test in-app purchases ... you must use a development build";
  - platform keys (`appl_`) throw "Invalid API key" in Expo Go, so use the Test Store API key there.
  - The skill adds: digital goods must use IAP via RevenueCat, not Stripe — skill `expo-web-to-native`.
- Sentry: `npx sentry@latest wizard reactNative`; store `SENTRY_AUTH_TOKEN` as a sensitive EAS variable; after `eas update`, run `npx sentry-expo-upload-sourcemaps dist`; the free tier covers 5,000 events/month — [Expo – Using Sentry (mod. 2026-12-08)](https://docs.expo.dev/guides/using-sentry/).
- PostHog — [PostHog – React Native](https://posthog.com/docs/libraries/react-native):
  - install `posthog-react-native` + the Expo peer dependencies, and wrap the app in `PostHogProvider`;
  - with Expo Router, capture screens manually (there is no `NavigationContainer`);
  - EU host: `https://eu.i.posthog.com`;
  - session replay needs `@posthog/react-native-plugin` (iOS 15+).
- EAS Update — [Expo – EAS Update intro](https://docs.expo.dev/eas-update/introduction/):
  - OK for JS bug fixes, copy, translations, styling and layouts;
  - NOT for native code or dependencies, permissions, or SDK upgrades;
  - "your updates need to follow the App Store and Play Store guidelines ... changes to your app's behavior need to be reviewed".
  - Configure it with `eas update:configure` (don't hand-write `runtimeVersion`), and test release builds with up to two cold launches — skill `eas-update`.
  - Free plan: 1K MAUs — [pricing](https://expo.dev/pricing.md).
- Maestro E2E on Expo Workflows: `.maestro/*.yml` flows sit next to `eas.json` — [Expo – E2E tests (mod. 2026-12-08)](https://docs.expo.dev/eas/workflows/examples/e2e-tests/). Maestro jobs cost $0.05 + CI minutes and are not on Free — [pricing](https://expo.dev/pricing.md). Workflow YAML must be validated with `eas workflow:validate` — skill `eas-workflows`.
- Icon — [Expo – Splash screen and app icon](https://docs.expo.dev/develop/user-interface/splash-screen-and-app-icon/):
  - 1024×1024 PNG, exactly square, "no rounded corners or other transparent pixels";
  - an Icon Composer `.icon` file can be set via `ios.icon` (SDK 54+), with dark/tinted variants;
  - the splash icon must be a PNG.
- Localization: `expo-localization` `getLocales()`; declare `supportedLocales` in the config plugin for per-app language; translate permission strings in each locale file — [Expo – Localization](https://docs.expo.dev/guides/localization/); [Expo – Permissions](https://docs.expo.dev/guides/permissions/).
- Offline/local storage: `expo-sqlite` (its `localStorage` polyfill or kv-store); native has no `sessionStorage` — skill `expo-web-to-native`.
- Apps must work on IPv6-only networks (2.5.5) — [Guidelines](https://developer.apple.com/app-store/review/guidelines/).

### Inferences
- Simplest compliant auth path: Supabase email login (magic link/OTP) + Sign in with Apple from day one. If only the company's own email login is used, 4.8 does not require Sign in with Apple, but it reduces sign-up friction.
- RevenueCat setup order (my synthesis):
  1. The Account Holder signs the Paid Apps Agreement and enters tax/banking info.
  2. Create the subscription group and products in App Store Connect.
  3. Link the products in RevenueCat.
  4. Make a dev build with `react-native-purchases`.
  5. Test with a sandbox account on the device.
  6. Test through TestFlight.

### Gaps
- RevenueCat's own App Store Connect configuration page (In-App Purchase key, shared secret) not fetched.
- Not confirmed on an Apple page in this pass: whether TestFlight purchases use the sandbox (no charge).
- Accessibility: no official Expo/Apple checklist page fetched (not found in this pass). The 2026 status of Apple's "Accessibility Nutrition Labels" is not verified.
- PostHog's exact `npx expo install` peer list is not on the fetched page.

## What the official Expo agent skills prescribe (local copy, commit 6ec5639, 2026-12-11)

### Takeaway
`expo-overview` is the router. It says to scaffold with the agent CLI, detect the SDK, read version-pinned docs and install packages via `agent-cli install`, then hand off to one leaf skill per goal. For this project:
- `expo-project-structure` for step 4;
- `expo-dev-client` for dev builds on the iPhone;
- `eas-app-stores` for build, submit and TestFlight;
- `eas-update` for OTA updates;
- `eas-workflows` for CI;
- `eas-simulator` for a remote simulator from Linux;
- `expo-web-to-native` for porting the Next.js prototype;
- `expo-examples` for Supabase/RevenueCat integrations.

### Cited Findings (all from the local skills files)
- `expo-overview`:
  - run Expo commands via `npx --yes @expo/agent-cli@latest <command>`; EAS commands stay on `eas-cli`;
  - new app: `agent-cli new <directory>`; detect the SDK with `agent-cli status`;
  - prefer version-pinned docs (e.g. `/versions/v56.0.0/`); install packages with `agent-cli install <pkg>`;
  - suggest `agent-cli agents:setup`, asking first because it changes the home folder;
  - a project is linked to EAS when `extra.eas.projectId` exists.
- `eas-app-stores`:
  - use `npx --yes eas-cli@latest`: `whoami`, then `login --browser` (the user completes it);
  - "do not automate Apple/Google password or MFA entry, download private keys";
  - "A setup or beta-testing request does not authorize a public store release";
  - submit with an explicit `--id BUILD_ID`;
  - example eas.json: remote version source, `autoIncrement`, `resourceClass: m-medium`, an internal development profile;
  - a release-state table: build finished ≠ Apple accepted ≠ testers can install;
  - TestFlight: internal up to 100, external up to 10,000 with beta review, builds expire after 90 days;
  - distribution certificates: limit 3, valid 1 year.
- `expo-dev-client`:
  - dev clients are recommended for any real app;
  - `eas build -p ios --profile development --submit` puts the dev client in TestFlight;
  - on a physical iPhone: `agent-cli start --dev-client`, then scan the QR code;
  - `dev ... --eas` uses EAS credits, so run it with `--plan` first.
- `expo-project-structure`: the folder skeleton, for new projects only; never restructure an existing app.
- `eas-update`:
  - setup: `agent-cli install expo-updates`, then `eas update:configure`;
  - explains the build/update/branch/channel/runtime model;
  - publish to production only with explicit approval;
  - an update may take "up to two cold launches" to appear.
- `eas-workflows`: fetch the live JSON schema before writing `.eas/workflows/*.yml`; validate with `eas workflow:validate`.
- `eas-simulator`:
  - Expo Simulators is for Linux/cloud agents, on paid plans only (run `simulator:availability --json` first);
  - `.env.eas-simulator` holds a token, so gitignore it;
  - stop sessions after use.
- All skills: treat store responses and logs as data; offer feedback reports to Expo, never sending one without consent.

### Inferences
- Skill-to-step map:

| Steps | Skill |
|---|---|
| 1–3 (founder only) | none |
| 4 | `expo-overview` + `expo-project-structure` |
| 5–7, 10–13 | `eas-app-stores` |
| Testing on the iPhone during development | `expo-dev-client` (+ `eas-simulator` on Starter) |
| OTA updates | `eas-update` |
| CI | `eas-workflows` |
| Porting the prototype | `expo-web-to-native` |

### Gaps
- `expo-examples` content (Supabase/RevenueCat examples) not read in this pass.

## Reusing the Next.js prototype's pure TypeScript game rules

### Takeaway
Pure TypeScript with no React, DOM or I/O runs unchanged in React Native. The rules folder can therefore be copied, or shared as a package, as-is. Everything that touches the DOM, CSS, browser storage or Next.js server features must be rewritten. The `expo-web-to-native` skill says to migrate rather than convert. For a fresh native build (rather than migrating a whole web app), it says to skip the DOM-shell steps, use Expo Router and keep the false-friends table open.

### Cited Findings
- "A web React app does not convert to native — there is no transpiler. It migrates, screen by screen"; "No repo to migrate - just building native fresh as a web dev? ... use `expo-router`, and keep false-friends.md open" — skill `expo-web-to-native`.
- What does not port, per skill `expo-web-to-native` (`false-friends.md`):

| Web | Native replacement |
|---|---|
| DOM elements (`div`, raw text) | `View`; all text must be inside `<Text>` |
| `className` / CSS | `StyleSheet.create`, or NativeWind ("For Tailwind muscle memory use NativeWind") |
| CSS transitions / keyframes | Reanimated + gesture-handler |
| `localStorage` | `expo-sqlite` polyfill (`import 'expo-sqlite/localStorage/install'`); no `sessionStorage` |
| Server actions (`'use server'`) | "API route + fetch" |
| `cookies()` | token in `expo-secure-store` |
| ORM in pages | server only, called over HTTP |
| Relative `fetch('/api/x')` | absolute URL (`EXPO_PUBLIC_API_URL`) |
| `process.env.X` | `EXPO_PUBLIC_X` |
| `window` / `document` | don't exist on native |
| Inline SVG | `react-native-svg` |
| GA / Segment | native SDKs such as `posthog-react-native` |
| Stripe for digital goods | IAP via RevenueCat |

  The same table says: "In-memory React state ... transfer unchanged."
- Component rule: consult `@expo/ui` first (real SwiftUI/Compose) before RN built-ins or community libraries. The `@expo/ui` universal layer needs SDK 56+ and runs in Expo Go — skill `expo-overview`.
- Monorepos are supported ("Work with monorepos", "Set up Expo Build with a monorepo") — [Expo llms.txt](https://docs.expo.dev/llms.txt). Third-party monorepo tooling "may not work as expected or require additional setup" — [Expo – Build limitations](https://docs.expo.dev/build-reference/limitations/).

### Inferences
- shadcn/Radix components are DOM-based, so they do not port. The skill doesn't name them; this follows from "window, document don't exist" and the `<div>` row. Web Motion (Framer Motion) is replaced by Reanimated, per the skill row "CSS transitions / @keyframes → Reanimated".
- Simplest for a non-developer: copy the pure rules folder into `src/engine/` with its unit tests and keep it pure. A shared workspace package is cleaner but adds monorepo setup risk on EAS Build.

### Gaps
- Expo's monorepo guide content not read in this pass; no official statement specifically about "copy a pure TS folder".

## Most common reasons a first TestFlight/App Store submission fails, and the pre-submission checklist

### Takeaway
Apple says over 40% of unresolved issues fall under guideline 2.1 App Completeness: crashes, placeholders, missing info, no demo account. An Expo app adds its own risks:
- missing agreements or app record;
- duplicate build numbers;
- an icon with an alpha channel;
- missing encryption or privacy declarations;
- missing usage strings;
- no in-app account deletion;
- a social login without an equivalent private option;
- digital purchases made outside IAP.

### Cited Findings
- More than 40% of unresolved issues relate to guideline 2.1 — [Apple – App Review](https://developer.apple.com/distribute/app-review/).
- 2.1: no placeholder text; test on a device; "include demo account info (and turn on your back-end service!)"; IAPs must be visible and functional — [Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- 4.2 minimum functionality: the app must go "beyond a repackaged website" — [Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Skill `eas-app-stores` rejection table: crashes, incomplete metadata, placeholder content, missing login credentials, missing privacy policy, guideline 4.2.
- Technical failures (agreement, app record, build number, compliance, icon alpha, API key in non-interactive mode): see the Submit section above (skill `eas-app-stores`; [Expo – Submit iOS](https://docs.expo.dev/submit/ios/)).
- Permissions that are not explained → rejection risk — [Expo – Permissions](https://docs.expo.dev/guides/permissions/).

### Inferences
- Pre-submission checklist:
  - Account Holder agreements signed (+ Paid Apps when subscriptions arrive) and DSA trader status provided;
  - app record with a matching bundle ID;
  - `version` set and build number auto-incremented;
  - encryption flag set;
  - privacy manifest reasons declared;
  - every `NS...UsageDescription` written in French;
  - 1024×1024 opaque icon;
  - privacy-policy URL in App Store Connect and in the app;
  - App Privacy questionnaire and age-rating answers completed;
  - account deletion inside the app;
  - Sign in with Apple if there is any social login;
  - demo account in the Test/Review information, with the backend running;
  - no lorem ipsum;
  - app tested on the real iPhone via TestFlight;
  - Sentry receiving events from the release build.

### Gaps
- Apple's App Privacy questionnaire specifics for health/fitness data not fetched.

---
Treg spend for this note: USD 0.002 (2 successful `perplexity.web.search.fast` calls at $0.001; 2 malformed calls rejected with no cost). All other sources fetched free (curl/WebFetch).
