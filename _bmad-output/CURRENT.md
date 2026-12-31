> **SUPERSEDED (31 Dec 2026).** Do not use this file for planning or implementation. The source of truth for Arokia v2 is `docs/v2/arokia-v2-brief_v1.md`; agent rules are in `AGENTS.md`.

# Handover - 2026-07-08 00:35 | Codex

## Mode
Device launch troubleshooting / dependency repair (uncommitted)

## Active Story
Story 1.7 - Tamil Rendering, AAC Format, Offline Cache & Razorpay Device Spikes remains
`in-progress`.

## Resume Point
Lawrence reported the iPhone dev-client app was stuck on the Expo/app splash icon after
reinstalling `arokia` with `SENTRY_DISABLE_AUTO_UPLOAD=true npx expo run:ios --device`.

Root cause found locally: Expo SDK 54 dependency mismatches, especially
`expo-splash-screen@0.21.1` (expected `~31.0.13`) and `@sentry/react-native@8.13.0`
(expected `~7.2.0`). Also missing native peer `expo-font`.

## Uncommitted Files
- `app.json` - adds `expo-font` plugin
- `package.json` - aligns Expo SDK 54 package versions, adds `expo-font`
- `package-lock.json` - npm lockfile after dependency alignment
- `_bmad-output/CURRENT.md` and this handoff
- Existing untracked review report still present:
  `_bmad-output/reviews/5-3-optional-sunday-church-attendance-tracker-2026-07-07-152247.md`

## What Happened
- Ran `expo-doctor`; initial result: 15/18 checks passed.
- Fixed Expo SDK 54 native/package mismatches:
  - `expo-splash-screen` -> `~31.0.13`
  - `@sentry/react-native` -> `~7.2.0`
  - `expo` -> `~54.0.35`
  - `expo-localization` -> `~17.0.9`
  - `expo-router` -> `~6.0.24`
  - `@react-navigation/bottom-tabs` -> `^7.4.0`
  - added `expo-font`
- Briefly tried disabling New Architecture because Expo Doctor flags RNTP metadata, but reverted it:
  `react-native-reanimated` requires New Architecture in this Expo 54 app.
- Confirmed direct device targeting works with UDID `00008110-001519E60CD0201E`; there is no picker
  when the UDID is passed.
- Reran the build outside the sandbox so CocoaPods could write `~/.cocoapods/repos/Spec_Lock`.
- Native build succeeded and installed `arokia.app` on the iPhone.
- Confirmed Metro is running at `http://localhost:8081/status`.

## Verification
- `PATH=/Users/lawrence/.nvm/versions/node/v22.22.3/bin:$PATH npx expo-doctor` - previously
  passed only while RNTP was excluded; after reverting the New Architecture opt-out, Expo Doctor may
  again report RNTP React Native Directory metadata, but the app builds.
- `npx tsc --noEmit` - passed
- `npm run lint` - passed with existing warnings only:
  - `.expo/types/router.d.ts` unused eslint-disable warning
  - `lib/i18n.ts` import/no-named-as-default-member warning

## Next Action
Open `arokia` on the iPhone. If it still sticks on the splash icon, inspect the Metro/iOS runtime
log next; native build and install are now complete.

For a repeat install, use:

```bash
cd /Users/lawrence/Documents/projects/arokia
PATH=/Users/lawrence/.nvm/versions/node/v22.22.3/bin:$PATH SENTRY_DISABLE_AUTO_UPLOAD=true npx expo run:ios --device
```

Or target the known iPhone directly:

```bash
PATH=/Users/lawrence/.nvm/versions/node/v22.22.3/bin:$PATH SENTRY_DISABLE_AUTO_UPLOAD=true npx expo run:ios --device 00008110-001519E60CD0201E
```

## References
- `app.json`
- `package.json`
- `ios/Podfile.properties.json` (ignored local native build file)
- `_bmad-output/implementation-artifacts/1-7-tamil-rendering-aac-format-offline-cache-and-razorpay-device-spikes.md`
