# Arokia v2 — Release 0 epics and stories

Status: approved by Lawrence · 31 Dec 2026
Source of truth: `docs/v2/arokia-v2-brief_v1.md`. Agent rules: `AGENTS.md`.
Run by: BMad Loop (sprint mode). Claude Code = dev, Codex = review, review always on, gate per epic, one branch + one PR per epic.
v1 board, stories and plans are archived in `_bmad-output/v1-archive/` (read-only history; never resume them).

## Conventions for every story

- **Verify (Loop `[verify]`):** `npx tsc --noEmit` and `npm run lint` from the start; `npm test` and `npm run verify:rules` are added by Story 1.1 and 1.2 and apply to every story after them.
- **OPERATOR** = the story pauses as "awaiting operator". Lawrence does the step on a real phone (or gives a yes), then `bmad-loop confirm <story-key>`. The agent must never mark these done itself.
- **BLOCKED** = depends on a PROPOSED/OPEN decision. Stays `backlog` until Lawrence decides.
- No story may write, paraphrase or translate a Bible verse, including in tests and fixtures. Tests use references and read text from the bundled DB, or use clearly non-Scripture placeholder strings.
- No migration is ever applied by an agent. Agents write migration files only.
- No AI attribution in commits.
- Devices: reference Android phone = TBD (Lawrence). iOS = simulator until the Apple Developer account exists.

---

## Epic 1: Guardrails and test harness

Makes Loop's verify step meaningful. Must land before anything else runs unattended.

### Story 1.1: Test runner scaffold
- **Goal:** a real `npm test`.
- **AC**
  1. `jest-expo` and `@testing-library/react-native` installed at versions matching the current Expo SDK (checked against Expo docs, not memory).
  2. `npm test` runs and exits 0 with at least one passing smoke test for a pure function in `lib/` and one component render test.
  3. `npm test` runs in CI (`.github/workflows/`) on every PR.
  4. No app behaviour changes.
- **Operator:** none.

### Story 1.2: Rule checks (`npm run verify:rules`)
- **Goal:** turn the brief's non-negotiables into failing checks.
- **AC** — one script per rule, each with a test that proves it fails on a bad example and passes on a good one:
  1. **No hardcoded UI strings:** JSX text and `accessibilityLabel`/`placeholder` literals outside `locales/` fail (ESLint rule or script).
  2. **No streak/guilt wording:** a deny-list (streak, "you missed", "days in a row", badge…) in `locales/*.json` fails. English list + Tamil list; Tamil list marked "needs human review".
  3. **No raw colour values:** hex/rgb literals outside the tokens file fail.
  4. **Privacy:** calls to `logEvent`, `console.*`, `Sentry.*` must not receive fields named or typed as feeling, topic, prayer, name, note, or SOS. Fails on a fixture.
  5. **Tamil change flag:** any diff to `locales/ta.json` values (not new keys) prints a "Tamil copy changed — needs human review" warning listing the keys; CI posts it to the PR.
  6. `npm run verify:rules` runs all of the above and runs in CI.
  7. `npm run verify:rules` passes on the current code: existing v1 violations are listed in a checked-in allowlist (file + rule) that may only shrink; new code may not add entries.
- **Operator:** review the deny-lists.

(The former Story 1.3, retiring the v1 board and review hooks, was done by hand during Loop setup.)

---

## Epic 2: Platform upgrade (SDK 54 → 58)

One story per hop. Each story = its own commit; the epic PR holds all five. Each hop checks the official Expo upgrade notes for that SDK first.

### Story 2.1: Pre-flight fixes on SDK 54
- **AC**
  1. `nativewind` pinned to an exact v4 version (current latest v4 per its docs; not "latest").
  2. Splash settings moved from the legacy `splash` key to the `expo-splash-screen` config plugin, with a dark variant.
  3. `userInterfaceStyle` = `"automatic"`.
  4. Node 22.13+ set in `.nvmrc`, CI and every `eas.json` build profile.
  5. `npx expo-doctor` passes.
- **Operator:** dev build on the phone: cold start, no white flash, in light and dark.

Common AC for Stories 2.2–2.5:
- A. Read that SDK's official upgrade notes first; `npx expo install expo@^<SDK>.0.0 --fix` applied; `@react-navigation/bottom-tabs` left to `--fix`, never pinned by hand.
- B. `npx expo-doctor` passes; tsc, lint, tests and rule checks pass.
- C. Operator: smoke test from `docs/v2/reference/arokia-expo-upgrade-plan_v1.md` on the reference Android phone and the iOS simulator.

### Story 2.2: Upgrade to Expo SDK 55
- **AC:** common A–C; React Native 0.83 and Expo Router API changes addressed.
- **Operator:** smoke test (C).

### Story 2.3: Upgrade to Expo SDK 56
- **AC:** common A–C; latest SDK 56 patch used (Hermes V1 memory regression).
- **Operator:** smoke test (C).

### Story 2.4: Upgrade to Expo SDK 57
- **AC:** common A–C; latest SDK 57 patch used.
- **Operator:** smoke test (C).

### Story 2.5: Upgrade to Expo SDK 58
- **AC:** common A–C; React Native 0.88 strict TypeScript API passes; no deep `react-native/Libraries/*` imports; iOS UIKit scene life cycle; Android **release** build with R8, keep rules added where Sentry, SQLite and view-shot need them.
- **Operator:** smoke test (C), plus installing and smoke-testing the Android release build.

---

## Epic 3: Session audio

### Story 3.1: Audio spike (expo-audio)
- **Goal:** prove or disprove expo-audio for the session design.
- **AC**
  1. A dev-only spike screen plays: 5 parts, a 45-second silence segment, the end chime; lock-screen metadata and artwork; a second looping player underneath.
  2. Android lock-screen controls enabled (required for background playback past ~3 minutes).
  3. Spike result recorded in `docs/v2/spikes/audio-spike.md` with the checklist below, filled in by the operator.
- **Operator:** on the reference Android phone: 10+ minutes with the screen locked, lock-screen controls, a phone-call interruption and resume. Pass/fail decides 3.2.

### Story 3.2: Audio engine behind one interface — BLOCKED (move to expo-audio is PROPOSED; needs 3.1 pass + your yes)
- **AC**
  1. `lib/audio.ts` is the only module importing an audio library; `store/audioStore.ts` no longer calls the player directly.
  2. Session queue logic (parts, silence, chime, previous/next part, speed 0.8/1/1.25, sleep timer, no autoplay after the end) covered by unit tests against a fake player.
  3. `react-native-track-player`, `lib/trackPlayerService.ts` and its patch removed.
- **Operator:** repeat the 3.1 device checklist.

---

## Epic 4: Scripture database

### Story 4.1: Tamil OCV Bible database
- **AC**
  1. `scripts/build-bible-db.ts` builds `assets/db/scripture.db` from the Biblica OCV Tamil source files in `data/` (USFM or the published format).
  2. Schema: `translation_id`, book, chapter, verse, text; index for lookups; search index only if it fits the size budget (report the file size).
  3. Build fails if any book's verse count differs from the source.
  4. OCV attribution (CC BY-SA 4.0) shown in About via i18n keys.
  5. The v1 Tamil text is no longer bundled.
- **Operator:** download the OCV source files into `data/` (agents can't fetch them). Confirm Psalm 23 opens offline and Tamil renders without clipping.

### Story 4.2: English BSB — BLOCKED (BSB is PROPOSED)
- **AC:** same builder adds BSB with its own `translation_id`; verse counts checked.
- **Operator:** place the BSB source files in `data/`.

### Story 4.3: Verse ranges and structured references
- **AC**
  1. `getPassage(translationId, book, chapter, verseStart, verseEnd)` returns verses in order; tests cover single verse, range, chapter end, missing verse (returns an error, never invented text).
  2. A `ScriptureRef` type (book, chapter, verse_start, verse_end) and a resolver.
  3. `scripts/check-refs.ts` fails CI if any reference in content or fixtures doesn't resolve in every bundled translation.

---

## Epic 5: Content model and audio pipeline

### Story 5.1: Content model migration — OPERATOR yes + BLOCKED for publisher fields (PROPOSED)
- **AC**
  1. Additive migration file: `publishers`, `plans`, `plan_days`, `sessions`, `session_blocks` (verse, passage, reflection, prayer, silence, blessing), structured references, `reviewed_by`, `reviewed_at`; Tamil and English twins share one content key.
  2. RLS: app clients read published rows only.
  3. `scripture_text` stays (removed in a later story once nothing reads it).
  4. Types and `lib/content.ts` updated; tested against fixtures.
- **Operator:** your yes, then you apply the migration.

### Story 5.2: Audio files table and generation pipeline — OPERATOR yes
- **AC**
  1. Migration file for `audio_files` keyed by content key + language + translation + voice + model + text hash; `audio_source` ('tts' | 'recorded'); `voice_id` nullable.
  2. Script generates one file per session part through the ElevenLabs API (never from the app), then two-pass loudness normalisation to -16 LUFS integrated and -1.5 dBTP; the script measures and fails outside ±1 LU.
  3. Same text + settings produces the same key (tested).
- **Operator:** your yes and migration apply; run generation with your keys; listen to the output.

---

## Epic 6: Design foundation

### Story 6.1: Tokens, light and dark
- **AC**
  1. One tokens file with the brief's Apricot & Plum values (light and dark), mirrored in `tailwind.config.js`; changing a colour means editing one file.
  2. Contrast test: every text/background pair in the tokens passes 4.5:1.
  3. Theme follows the system setting.

### Story 6.2: Tamil type
- **AC**
  1. Noto Serif Tamil and Noto Sans Tamil embedded, two weights each; size of each font file reported.
  2. Type scale: body 16–18 (never below 14), Tamil line height 1.6–1.75, no letter spacing on Tamil (rule check added).
  3. A dev-only clipping test screen renders every Tamil vowel sign.
- **Operator:** clipping test on the reference phone and iOS simulator at system font scale 1.0 and 1.3.

### Story 6.3: Motion and vibration helpers
- **AC**
  1. Motion tokens: 150 ms select, 260 ms step, 600 ms lamp/session entry; all respect Reduce Motion.
  2. One vibration helper; off by default; every call goes through it (rule check).

### Story 6.4: Remove v1 screens — BLOCKED (needs your yes to delete v1 code, and the donations decision)
- **AC**
  1. v1 routes, components, tokens and the spike screen removed; a minimal Home / Library / Me shell with Help now reachable.
  2. tsc, lint, tests, rule checks pass.
- **Operator:** app opens to the shell on the phone.

---

## Order Loop will follow

1.1 → 1.2 → 2.1 → 2.2 → 2.3 → 2.4 → 2.5 → 3.1 → (3.2) → 4.1 → (4.2) → 4.3 → 5.1 → 5.2 → 6.1 → 6.2 → 6.3 → (6.4)
Bracketed stories wait for a decision.

## Open for Lawrence

1. Reference Android phone model.
2. Spend ceiling for Claude and Codex (sets `session_budget_mode = "enforce"`).
3. BSB, expo-audio, publisher fields, donations, deleting v1 code (as marked above).
