# CLAUDE.md

Instructions for Claude when working in this repository.

## Build policy (iOS and Android builds)

Set by Angus on Dec 23, 2026. Expo has been on the **Free plan** since Dec 21, 2026 (EAS Starter cancelled).

1. **Build on Angus's own Mac first:** `eas build --local --platform ios --profile production`, or archive in Xcode. Local builds are free and don't count toward any limit.
2. **Then Xcode Cloud:** 25 compute hours a month are included with the Apple Developer Program.
3. **Expo cloud builds (`eas build` without `--local`) only from the free monthly allowance:** 15 iOS + 15 Android builds a month, reset on the 1st of every calendar month. Every build counts, including failed and simulator builds, so don't start a cloud build just to test something; test locally first.
4. **Never upgrade the Expo plan, buy build credit or turn on paid add-ons without Angus's OK.**

Before starting an Expo cloud build, check how many free builds are left this month (the daily Chief of Staff briefing reports it, or count builds since the 1st with `eas build:list`). If 3 or fewer iOS builds are left, ask Angus first.

## Xcode Cloud (iOS builds)

This app is set up to build on Xcode Cloud (25 compute hours a month are included with the Apple Developer Program). The native `ios/` folder is not committed; `ios/ci_scripts/ci_post_clone.sh` (the only committed file under `ios/`) runs `expo prebuild` on Xcode Cloud, sets the build number, and runs `pod install`.

**One-time setup (Angus, on the Mac, about 20 minutes):**
1. `git pull`, then in the app folder: `npm ci && npx expo prebuild --platform ios`.
2. Open `ios/*.xcworkspace` in Xcode. Menu: Integrate > Create Workflow (or Product > Xcode Cloud > Create Workflow). Pick this app, then the GitHub repo (grant access to `qerberos-code` the first time).
3. Workflow: Start condition = manual (or "branch changes on main"); Action = Archive, iOS, Deployment preparation = App Store Connect; Post-action = TestFlight (internal testing).
4. Environment variables: add any secret build settings the app reads at build time (`EXPO_PUBLIC_*` values that are not in `eas.json`).
5. Start the first build in App Store Connect > Xcode Cloud. If it fails, the log shows which step; the usual causes are a missing environment variable or a signing capability (Push Notifications, App Groups, Siri) that must be ticked once in the Apple developer portal.

Build numbers from Xcode Cloud start at the offset in `ci_post_clone.sh` plus Xcode Cloud's counter, so they are always higher than the builds already uploaded from Expo.
