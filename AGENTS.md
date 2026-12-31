# AGENTS.md

Binding guidance for every AI agent working in this repository (Codex, Claude Code, OpenCode, and
sessions started by BMad Loop). These instructions override default behaviour. When something here
conflicts with a request, surface the conflict instead of silently breaking a rule.

> This is the canonical rules file. `CLAUDE.md` imports it and adds only Claude-specific notes.
> Change rules here, not there.

---

## 0. Arokia v2 (current work)

- **Source of truth:** `docs/v2/arokia-v2-brief_v1.md`. Read it before planning or changing any
  feature.
- It overrides all v1 material: `_bmad-output/` (CURRENT.md, the v1 PRD, epics, sprint files and
  story files under `_bmad-output/implementation-artifacts/`), `_bmad-output/planning-artifacts/v2-*.md`
  drafts written before the brief, and any v1 rule that contradicts it. Do not continue v1 stories.
  Do not rebuild anything listed in the brief's section 7 (replaced decisions).
- **Status labels:** build LOCKED items; ask Lawrence before building anything that depends on a
  PROPOSED item; never decide an OPEN item.
- **Precedence when documents disagree:** Lawrence's latest message > the brief >
  `docs/v2/reference/` > anything from v1.
- **Screens:** `docs/v2/screens/` (English 01–33 in flow order, `tamil/`, `options/`).
  `docs/v2/mock-source/` is HTML behind the clickable mock. Use it for wording, screen states and
  spacing only. Never port it: this is a React Native app.
- **Reference docs:** `docs/v2/reference/` (Expo upgrade plan, premium-feel research, voice test
  script). Tooling: `docs/tooling/bmad-loop-setup-guide_v1.md`.

---

## 1. Product rules (never relax)

- **Scripture is verbatim** from the bundled SQLite database (Tamil: Biblica Open Indian Tamil
  Contemporary Version, CC BY-SA 4.0, attribution in About; English: Berean Standard Bible if
  confirmed). Never write, paraphrase, translate or "fix" a Bible verse — including in tests,
  fixtures and placeholders. Content stores structured references only (book, chapter,
  verse_start, verse_end); text always comes from SQLite. CI fails if a reference doesn't resolve.
- **Gentle, never guilt:** no streaks, counts, badges or "you missed" wording anywhere.
- **Private by design:** feelings never leave the phone. Prayers, names, typed text, topics and
  opening Help now (SOS) never appear in logs, Sentry or analytics.
- **Help now (SOS)** ships in every build that real people use.
- **All UI text goes through i18n**, in Tamil and English. No string literals in JSX. Copy in the
  mock is a draft: flag any new or changed Tamil text for human review.
- **Colours, type, spacing and motion come from tokens.** The palette is still OPEN.
- **Rules, not AI,** for recommendations.

## 2. Theological guardrails (highest authority)

- Strictly Christian. No syncretism: no Hindu, Buddhist, New Age or generic "spiritual" framing,
  vocabulary or practice (this includes saffron/marigold visual cues).
- The app is not Jesus; it points to Him. Never position the app or a feature as a stand-in for
  Christ, prayer or the church.
- No Sabbath/Sunday binding. Do not amplify false teachers or unverified theological claims.
- Never change vow copy, prayer text, reflections or blessings on your own. Theology questions go
  to Lawrence.

---

## 3. Git and safety rules

- **Never commit to `main`.** Work on a branch and open a PR. Small, single-purpose PRs that each
  leave the app working.
- **No AI attribution** in commits, PR titles or bodies, or code ("Co-Authored-By", "Generated
  with…", tool names). All commits are authored by Lawrence.
- **Never, without Lawrence's explicit yes:** merge a PR, push a tag, apply a database migration
  (agents may write migration files), publish a build, or delete v1 code.
- Never print or commit secrets or `.env*` contents.
- `npx tsc --noEmit` must pass before any commit (a pre-commit hook enforces this).
- Destructive commands are blocked by policy: no `git push --force`, `git reset --hard`,
  `rm -rf`, `curl` or `wget`.

## 4. How to work

- **Read before you write.** Read a file before editing it; check `package.json` before adding a
  dependency; read the migration before touching the database.
- **Check current official documentation** for Expo, React Native and library APIs. Don't rely on
  memory for versions.
- **Say plainly what you tested and what you couldn't.** A passing type check is not proof that
  audio works on a locked Android phone. Device checks are Lawrence's step; never claim them.
- **Don't add** features, dependencies or abstractions the current change doesn't need.
- **Ask when blocked, not when guessing is cheap.** Product, theology, money and irreversible
  actions are Lawrence's decisions.

## 5. Build process (BMad Method v6.12 + BMad Loop)

- Planning skills live in `_bmad/` (v6.12). Planning artifacts go to
  `_bmad-output/planning-artifacts/`; the v2 board and story files go to
  `_bmad-output/implementation-artifacts/`.
- Stories are run by **BMad Loop** (sprint mode). While a Loop run is live, Loop is the only writer
  of `sprint-status.yaml`; never hand-edit it mid-run.
- Stories marked OPERATOR pause as "awaiting operator" for a device check or a yes from Lawrence.
  Never mark them done yourself.
- Log split-off work, pre-existing issues and open questions in `deferred-work.md` instead of
  fixing them inline.

---

## 6. Architecture notes (current code; v1 parts are being replaced)

- **Layout:** repo root = Expo app root. `app/` (Expo Router routes), `components/<feature>/`
  (each exports through its `index.ts` barrel), `lib/` (services), `store/` (Zustand), `constants/`
  (tokens), `locales/` (`ta.json`, `en.json`), `types/`, `supabase/` (migrations), `scripts/`
  (content and audio pipeline), `docs/`.
- **Commands (repo root):** `npx expo start`, `npx tsc --noEmit`, `npm run lint`, `npm run format`.
  A test runner is added in Release 0.
- **Routing:** `app/_layout.tsx` imports `@/lib/i18n` as its very first line.
- **Styling:** NativeWind v4 `className`; no `StyleSheet.create()`. The v1 colour tokens in
  `constants/colors.ts` are being replaced by v2 tokens.
- **Service layer:** components never call the Supabase client or the audio library directly —
  only through `lib/`.
- **Path alias:** always import via `@/`; no relative `../../` imports.
- **Backend:** Supabase. No accounts in the MVP (optional accounts may come later). Credentials
  come from `.env.local`, which is never committed.
- **Content pipeline:** `review_status` on content gates what app clients can read; only
  `published` items are visible.
