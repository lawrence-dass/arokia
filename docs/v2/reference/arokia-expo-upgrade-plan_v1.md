# Arokia: Expo upgrade plan, SDK 54 to 58 (v1)

Date: 10 Dec 2026.
Decision: upgrade before v2 work starts.
Repo state checked: `main` at 88b5c96 (7 Jul 2026), Expo 54, React Native 0.81.5, React 19.1.

## Target

- **SDK 58,** the current stable release (15 Oct 2026). It ships React Native 0.88 and is built for iOS 27.
- **Minimum Node.js is 22.13.**
- **Go one SDK at a time:** 54 → 55 → 56 → 57 → 58. Use the latest patch release of each SDK; early SDK 57 builds inherited a memory regression in Hermes V1 (the JavaScript engine) from SDK 56.
- **Branch:** `chore/expo-sdk-58`.
  - Make one commit per hop.
  - Open a PR into `main`. Never commit to `main` directly.
  - No AI attribution in commits.

## Blocking decision: the audio library

The session design (a queue of audio parts plus silence, background playback, lock-screen controls) depends on `react-native-track-player`.

- **The version the repo uses (v4.1.2) is frozen** and won't get further updates.
- **V5 is a rewrite under a new package, `@rntp/player`,** and it's commercially licensed:
  - free for personal and educational use only;
  - for-profit companies, non-profits and apps that earn revenue all need a paid licence.
- **Arokia is a mission-driven for-profit, so V5 means paying.**

| Option | Pros | Cons |
|---|---|---|
| **A. Move to `expo-audio` (recommended)** | Maintained by Expo and moves with each SDK; free. Supports background playback, lock-screen controls with metadata, native playlists, preloading and gapless playback. Multiple players are possible, which would allow the background music track. | Some rewriting of the player code. On Android, lock-screen controls must be switched on, or background audio stops after about 3 minutes. |
| B. Pay for RNTP v5 | The most complete audio feature set, and the closest fit to the current code. | A licence cost every year, and a rewrite anyway, since v5 isn't backwards-compatible. |
| C. Stay on RNTP v4 | No change. | Frozen with no fixes, on React Native 0.88. Too risky for the core feature. |

**The rewrite is contained.** Track player is used in only four files: `lib/audio.ts`, `lib/trackPlayerService.ts`, `app/_layout.tsx` (setup) and `app/spikes.tsx`. Keep the rest of the app talking to `lib/audio.ts`, so the library swap stays behind one interface.

**Spike before committing (about 1 day, on SDK 58).** Build a test session with:
- 5 audio parts and a 45-second silence segment;
- the end chime;
- lock-screen metadata and artwork;
- 10+ minutes of playback with the screen locked on the reference Android phone;
- interruption by a phone call;
- a second looping player underneath (the background track).

## Pre-flight fixes (on SDK 54, before the first hop)

1. **Pin `nativewind` to `4.2.7`.** `"latest"` currently resolves to v4, but unpinned is a time bomb. NativeWind v5 is still a release candidate, and its docs say it isn't meant for production. Stay on v4 through the upgrade and revisit once v5 is stable.
2. **Fix `expo-splash-screen` (`^0.21.1` is years old).** Let `npx expo install --fix` align the version, then move the splash settings from the legacy `splash` key to the `expo-splash-screen` config plugin, with a dark splash variant.
3. **Change `userInterfaceStyle` from `"light"` to `"automatic"`.** Dark mode at night depends on it.
4. **Use Node 22.13+** locally and in CI, and set `node` explicitly in every `eas.json` build profile.
5. **`@react-navigation/bottom-tabs` is imported directly in `app/(tabs)/_layout.tsx`.** Let `--fix` align its version with Expo Router at every hop, and don't pin it by hand.

## What to watch at each hop

Each hop follows the same steps:
1. `npx expo install expo@^5X.0.0 --fix`
2. `npx expo-doctor@latest`
3. A development build on the reference Android phone and an iPhone.
4. The smoke test below.

| Hop | Watch for |
|---|---|
| 54 → 55 | React Native 0.83. New Architecture is mandatory (already on). Expo Router API changes. |
| 55 → 56 | `expo-widgets` becomes stable, which isn't needed yet. Hermes V1 memory regression: use the latest patch. |
| 56 → 57 | React Native 0.86. Meant to be the easiest upgrade so far, with no intended breaking changes. |
| 57 → 58 | See the list below. |

**57 → 58 in detail:**
- React Native 0.88, with the Strict TypeScript API on by default.
- Deep imports from `react-native/Libraries/*` become type errors. I found none in the repo.
- `InteractionManager` is removed. I found none in the repo.
- **R8 code shrinking is on by default for Android release builds.** Test a release build specifically: Sentry, audio, SQLite and view-shot can break if their keep rules are missing.
- iOS 27 requires the UIKit scene life cycle.
- The native tabs import path changes, if we adopt native tabs.

**Libraries to check after the final hop:**
- **`react-native-markdown-display`** (used in `components/donation/GlassWallBudget.tsx`) is an old, unmaintained library. If it breaks on 0.88, replace it or render that screen without it.
- **`react-native-view-shot`** (the verse card) needs checking on the New Architecture.

## Smoke test (every hop)

- [ ] Cold start to Home, with no white flash.
- [ ] Bible reading works offline (SQLite).
- [ ] Audio session:
  - [ ] plays through, including silence;
  - [ ] keeps playing with the screen locked for over 10 minutes on Android;
  - [ ] lock-screen controls work.
- [ ] Verse card renders and the share sheet opens.
- [ ] Supabase read and write work, including when offline and then reconnected.
- [ ] A test error reaches Sentry.
- [ ] Android **release** build (R8) from the 57 → 58 hop onward.
- [ ] Startup time and frame rate on the reference phone, against the budgets in the premium research doc.

## Effort (rough estimate)

- **Hops plus testing:** 2–4 working days. Most of it is device testing, not code.
- **Audio spike:** 1 day.
- **Moving the audio code to `expo-audio`:** 2–3 days if the spike passes.

## Sources

- Expo SDK 58: https://expo.dev/sdk/58 and https://expo.dev/blog/how-to-upgrade-to-sdk-58
- Expo version table: https://docs.expo.dev/versions/v58.0.0
- SDK 57 notes (Hermes V1 regression): https://expo.dev/changelog/sdk-57
- SDK 58 breaking-change summary (third-party, in Japanese): https://www.issoh.co.jp/md/tech/12044
- RNTP v5 release and licence: https://newreleases.io/project/github/doublesymmetry/react-native-track-player/release/v5.0.0 and https://www.rntp.dev/docs/introduction
- expo-audio (SDK 58): https://docs.expo.dev/versions/v58.0.0/sdk/audio/
- RNTP compared with expo-audio (LogRocket): https://blog.logrocket.com/react-native-track-player-vs-expo-audio/
- NativeWind v5 status: https://www.nativewind.dev/v5/guides/migrate-from-v4 and https://newreleases.io/project/npm/nativewind/release/5.0.0-rc.2
