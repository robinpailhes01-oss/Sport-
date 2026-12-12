# Expo iOS app: from empty folder to TestFlight (state December 2026)

(Work in progress — notes being written incrementally. Sources: local copy of official Expo skills repo, commit 6ec5639 dated 2026-12-11, plus official web pages fetched 2026-12-12.)

## Official Expo agent skills (local copy, commit 6ec5639, 2026-12-11)

### Takeaway
The skills prescribe: scaffold with `npx --yes @expo/agent-cli@latest new <dir>`, lay out folders per `expo-project-structure` (src/app routes only), use development builds (expo-dev-client) for any real app, build/submit with `npx --yes eas-cli@latest` (build → verify build ID → submit with explicit `--id`), `appVersionSource: "remote"` + `autoIncrement`, and let the Apple account holder do all credential/agreement steps privately (the agent must never type Apple passwords or 2FA codes).

(details to follow)

## Interim raw findings (to be integrated)
- Latest stable Expo SDK = 58 (npm `expo` dist-tag latest 58.1.3, published 2026-12-12; 58.0.0 published 2026-09-29); bundles react-native 0.88.2, React 19.3.0, expo-router ~58.1.0. SDK 59 is on the `next` tag (59.0.0 published 2026-12-09, 59.0.1 2026-12-12; bundles RN 0.89.0) = pre-release. — https://registry.npmjs.org/-/package/expo/dist-tags ; https://unpkg.com/expo@58.1.3/bundledNativeModules.json
- eas-cli latest = 28.3.0 (npm, 2026-12-12).
- SDK 55+ run only on New Architecture, cannot be disabled — https://docs.expo.dev/guides/new-architecture/ (mod. 2026-11-17)
- Expo renamed services in docs: "Expo Build / Expo Submit / Expo Update / Expo Workflows" (formerly EAS ...); CLI is still `eas`.
- Starter plan $19/month incl. $45 build credit; Free plan = limited low-priority builds, limits reset monthly, no overage — https://docs.expo.dev/billing/plans/ (mod. 2026-11-02)
- eas submit works on macOS/Linux/Windows; build appears in TestFlight after processing "usually 10-15 minutes" — https://docs.expo.dev/submit/ios/ (mod. 2026-11-30)
- Team ASC API key: only Account Holder or Admin can create; EAS CLI generates a team key for you via `eas credentials -p ios` → "App Store Connect: Manage your API Key". Non-interactive submit without key fails: "App Store Connect API Keys cannot be set up in --non-interactive mode." — same page
- Individual Apple Developer account: only Account Holder can generate signing credentials — https://docs.expo.dev/app-signing/apple-developer-program-roles-and-permissions/ (mod. 2026-12-01)
- Internal distribution: `"distribution": "internal"` → ad hoc profile with UDID allow-list; `eas device:create` (URL/QR) then new build or `eas build:resign`; 100 devices/year per type; new memberships: device may take 24-72h at Apple — https://docs.expo.dev/build/internal-distribution/ (mod. 2026-11-30)
- Credentials: max 3 distribution certs, 2 APN keys, profiles expire 12 months — https://docs.expo.dev/app-signing/app-credentials/ (mod. 2026-11-13)
- Apple TestFlight overview (fetched 2026-12-12): test info = beta app description + what to test + feedback email; builds testable 90 days; internal testers up to 100 ASC users; external up to 10,000; first build added to an external group goes to App Review, later builds may not need full review; testers install the free TestFlight app — https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/
- Internal testers: role Account Holder/Admin/App Manager/Developer/Marketing; "Enable automatic distribution"; internal testers can test builds for 90 days — https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/
- External: must first create an internal group; up to six builds/24h for TestFlight App Review; public link with tester limit 1–10,000; only one build per version in review at a time — https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/
- Test Information: Beta App Description (required), Feedback Email; required for external testing; roles AH/Admin/App Manager — https://developer.apple.com/help/app-store-connect/test-a-beta-version/provide-test-information/
- Add new app record: roles AH/App Manager/Admin; "You can't add an app to your account until the Account Holder signs the latest agreement in the Business section." — https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app/
- ASC API: Account Holder must first "Request Access" (Users and Access > Integrations); team key = AH or Admin; key downloadable once — https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-api/
- App Review Guidelines last updated 2026-10-16: 4.8 = if third-party/social login used for primary account, must also offer an equivalent login service limiting data to name+email, allowing private email, no ad tracking without consent (Sign in with Apple not named explicitly; exemption when app uses exclusively its own account system); 5.1.1(v) account deletion in-app mandatory if account creation; 5.1.1(i) privacy policy link in ASC and in app; 2.1 demo account; 3.1.1 IAP for unlocking features/subscriptions; 3.1.2 subscription ≥7 days; 5.1.3 health data rules; 4.2 min functionality — https://developer.apple.com/app-store/review/guidelines/
- Account deletion guidance (must delete whole account, not just deactivate; SIWA token revocation via REST API; warn about subscriptions billing continuing via Apple) — https://developer.apple.com/support/offering-account-deletion-in-your-app/
- Upcoming requirements: since 2026-04-28 uploads must be built with Xcode 26 / iOS 26 SDK; since 2026-09-09 apps must target iOS 13+; age-rating new questions (deadline 2026-01-31); DSA trader status required for EU distribution (since 2025-02-17); approved reasons for required-reason APIs (since 2024-05-01) — https://developer.apple.com/news/upcoming-requirements/
- Export compliance: answer encryption questions; if no documentation needed, set Info.plist key so questions aren't asked every upload — https://developer.apple.com/help/app-store-connect/manage-app-information/overview-of-export-compliance/ ; Expo: first `eas build` prompt "iOS app only uses standard/exempt encryption?" adds `ios.infoPlist.ITSAppUsesNonExemptEncryption: false` — https://docs.expo.dev/tutorial/eas/ios-production-build/
- Privacy manifests: `expo.ios.privacyManifests` in app config; Apple emails within minutes of submission if reasons missing — https://docs.expo.dev/guides/apple-privacy/ (mod. 2026-12-02)
- Versions: `cli.appVersionSource: "remote"` recommended since EAS CLI 12; `autoIncrement: true` on production profile; user-facing `version` set by you — https://docs.expo.dev/build-reference/app-versions/
