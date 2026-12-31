# Arokia v2: product brief for engineering (v1)

31 Dec 2026. This is the source of truth for v2. It replaces the v1 PRD, `_bmad-output/CURRENT.md` and all earlier v2 decision logs.

**How to read status**
- **LOCKED**: agreed by Lawrence. Build to it.
- **PROPOSED**: recommended, not yet confirmed. Ask before building anything that depends on it.
- **OPEN**: undecided. Do not choose on his behalf.

---

## 1. What Arokia is

A Tamil-first Christian prayer app (Tamil and English). It starts from what a person is carrying, answers with Scripture, and walks with them for days.

- **Hypothesis:** Tamil Christians will start a situation-first guided prayer and come back day after day.
- **North-star number:** share of people who start a 7-day plan and reach Day 7.
- **Design target:** Selvi, 62, weak eyesight, prefers listening, praying for her husband in hospital. Also Priya, 23 (exam worry, prays at night) and Anand, 34 (works in Dubai).
- **Typical device:** a budget Android phone, about 4 GB RAM.

**Principles (LOCKED)**
1. Situation first, activity second.
2. Gentle, never guilt: no streaks, counts, badges or "you missed".
3. Private by design: feelings never leave the phone. Prayers and names stay there too while there are no accounts (see section 2).
4. Rules, not AI, for recommendations.
5. Scripture is always verbatim from a published translation. Never paraphrased, never generated.
6. The app is not Jesus; it points to Him.
7. Quality and experience before quantity.

---

## 2. Scope

**PROPOSED: this trimmed MVP list was presented but not explicitly approved.** It moves Meditate, the good-news flow, accounts and Personalize further out of the launch. Confirm before relying on it.

**MVP**
1. Onboarding, ending in the first prayer
2. Session player: listen or read; 2 and 5 min (10 min only if it passes the elder test)
3. Three 7-day plans, plus single sessions for other topics
4. Home: today's card, check-in, My prayers, Psalm a day
5. Local reminders
6. Library (Pray, Listen, Read) and a text-only Bible reader
7. Me: preferences, saved, privacy, about
8. Help now (SOS)
9. Opt-in analytics
10. Tamil and English

**After launch, in order**

| Update | Adds |
|---|---|
| 1 | Promises (section 6), good-news flow, share card |
| 2 | Meditate, once 5 meditations pass QA |
| 3 | Optional accounts and sync, Personalize further |
| Later | Sermons (YouTube API and embedded player only, no scraping), creator publishing, supporter membership, community, widgets, second voice, Classic Bible wording |

**Release slices (PROPOSED).** Each works end to end on a real phone.

| Release | Audience | Contents |
|---|---|---|
| 0 Foundation | Team | SDK upgrade, audio spike, Bible database, content model, audio pipeline, design tokens |
| 1 First prayer | 5 testers | Onboarding, player, Home, Days 1–3 of *When the Body is Weak*, Tamil only, SOS |
| 2 Come back tomorrow | Closed beta | All plans, plan screen, Day 7 and 8, Psalm a day, reminders, check-in, My prayers, English, analytics |
| 3 Launch | Both stores | Library, Bible reader, full Me |

SOS ships in every release that real people use.

---

## 3. User flow (LOCKED)

Screen pictures are in `screens/`. Numbers below match the file names.

### Onboarding (once): screens 01–08
Welcome → On your heart → For whom (only if the topic needs it) → Feeling → Listen or read → When → How long → Your path.

- 5 questions, 6 when "For whom" applies. Every question has a progress count, Back, Skip and read-aloud.
- Welcome holds language, larger text, read aloud, the tagline "A quiet place with Jesus", the gentle vow line and the privacy line.
- "Look around first" skips to Home, which invites her to say what's on her heart.
- One main topic, with "add another". 6 topics visible, the rest unfold under "More topics".
- **Visible:** Health and pain, Stress and worry, Family, Marriage, Thankful, Feeling low.
- **More:** Work and studies, Protection, Guidance, Forgiveness, Grief, Loneliness, Money, Grow closer to God, I just want to pray.
- Feeling has four tiles mapped to Psalm families: heavy (lament), afraid (refuge), at peace (trust), thankful (praise). It picks the opening Psalm.

| Topic | Plan offered |
|---|---|
| Health and pain | When the Body is Weak |
| Stress and worry, Work and studies | Do Not Be Anxious |
| Thankful | None; a praise session |
| Everything else | Its own single session, then Drawing Near as the 7-day option |

### First prayer: screens 09–14
Session → How do you feel now? → 7-day plan offer → Reminder → Home.
The OS notification permission appears only after she taps "Yes, remind me".

### Second completed prayer: screens 24–25
How do you feel now? → Loved one's name (only if praying for someone) → Full vow → Home. Tied to the second *completed* prayer, not to the calendar day.

### Daily use: screens 15–23
Reminder or app open → Home → session → How do you feel now? → Home.

**Home states**

| State | Main card |
|---|---|
| Plan day ready | "Day N of 7", title, lamps, Begin |
| Prayer done today | "Today's prayer is done", lamp lit, tomorrow's title, small "Pray again" |
| Left midway | "Continue", resumes at the same part; clears at 3 a.m. |
| Away 2+ days | "Welcome back"; prayer card first, check-in below it |
| No plan | A session for her main prayer |
| No prayers yet | "What's on your heart?" |
| Plan paused | "You've paused this plan", Continue |
| Day 8 | "What next?": another 7 days, day by day, or rest |

**Rules**
- The day changes at 3 a.m. local time.
- One plan at a time, one new day per calendar day. Missed days are never skipped or counted.
- Starting another plan ends the current one, after she confirms.
- Check-in stands out only after a gap of `CHECKIN_GAP_DAYS = 2` (team-side setting). Otherwise it's one quiet line.
- Opening Psalm: today's check-in → last "How do you feel now?" within 24 h → plan day default.
- After a gap, if she prays for someone, also ask how they are today.
- Adding a prayer while on a plan gives a single session at once; the plan is unchanged.
- Marking a prayer answered offers a praise session, then files it under Answered with the date.
- Day 7: "Compared with Day 1, how are things now?" replaces "How do you feel now?" that day.
- Psalm a day is always on Home. Start with about 30 Psalms.
- The tab is named Library. Pray, Listen and Read tiles on Home open it at that section.

### Session

| Length | Parts |
|---|---|
| 2 min | Verse → prayer → blessing |
| 5 min | Verse → reflection → prayer → 1 min silence → blessing |
| 10 min | Verse → whole passage → reflection → prayer → 3 min silence → blessing |

Listen mode: play/pause, previous/next part, speed 0.8/1/1.25, sleep timer, lock screen, background. Read mode: one part per screen, with audio per part. Silence ends with a soft chime. Nothing autoplays after a session.

### Help now (SOS): screen 17
- Reachable from Home, the session and Me. Never blocks; always closable.
- India: Tele-MANAS 14416 (also 1-800-891-4416), 112, message someone you trust, 1-minute breathing prayer.
- Outside India: "Call your local emergency number" and the trusted-person message; hide Tele-MANAS.
- Shows itself gently, at most once a day, after "Feeling low", "harder" twice in a row, or "harder" on Day 7.
- Opening it is never logged in analytics.
- Test-call the numbers before each release.

### Reminders
Local only (`expo-notifications`). At most one a day. Pause after 7 ignored. Lock-screen text is neutral ("Your prayer for today is ready"); showing the plan name is opt-in.

---

## 4. Design

- **LOCKED:** calm and warm; no saffron or marigold; vibration off by default.
- **PROPOSED:** one primary action on Home; no image of Jesus's face.
- **OPEN: palette.** Apricot & Plum was chosen as the starting point, and white-background alternatives are now being compared (`screens/options/`). Build with tokens so colours can change in one file.
- **OPEN: Home layout.** Cream version, or one of the white options A–G.
- **To fix:** the lamp icon looks like a "streak" flame; redraw it as a small oil lamp.

**Current tokens (Apricot & Plum)**

| Token | Light | Dark |
|---|---|---|
| paper | `#fff9f4` | `#211b23` |
| brand | `#67436c` | `#d7b1de` |
| accent (icons only) | `#b66b49` | `#e8ac88` |
| accent text | `#a36041` | `#e8ac88` |
| hero | `#f5dfcf` | `#4c3440` |
| wash | `#f4e5d9` | `#3c2c34` |
| ink | `#2b2230` | `#f3ece9` |
| muted text | `#5f5462` | `#c9bcc4` |

- **Type:** Noto Serif Tamil for Scripture, headings and prayer; Noto Sans Tamil for the interface. Body 16–18, never below 14. Tamil line height 1.6–1.75, never 1.3 or less. No letter spacing on Tamil.
- **Accessibility:** contrast 4.5:1 or better, 48 px touch targets, system font scaling, screen reader labels in both languages.
- **Motion:** 150 ms select, 260 ms step, 600 ms lamp and session entry; respect Reduce Motion; none on the help sheet.
- **Vibration:** off by default, switch in Me, every call through one helper.

---

## 5. Engineering

### Codebase
Same repo (`lawrence-dass/arokia`), new app layer. PROPOSED.

1. Tag the current `main` as `v1-archive` first.
2. Work in small PRs. Never commit to `main` directly. No AI attribution in commits.
3. OPEN: confirm v1 is not live in either store. If it is, keep v2 on its own branch until it's ready.

| Keep | Rewrite | Remove |
|---|---|---|
| CI, EAS, Sentry, Supabase and migrations, i18n, SQLite service, ElevenLabs scripts, verse card and share, prefs store pattern | Content model, `lib/audio.ts` | v1 screens (Triune home, Word and Walk tabs), v1 colour tokens, `scripture_text`, `app/spikes.tsx` |

### Release 0 order
1. **Expo SDK 54 → 58,** one version at a time. LOCKED. See `reference/arokia-expo-upgrade-plan_v1.md`.
2. **Audio spike.** PROPOSED: move from `react-native-track-player` v4 (frozen) to `expo-audio` if it passes: 5 parts plus silence, 10+ minutes with the screen locked on Android, a phone call interruption.
3. **Bible database.** The bundled `scripture.db` holds only the Tamil New Testament. No Psalms, no English. v2 needs both full Bibles.
4. **Content model** (below).
5. **Audio pipeline:** per-part files, two-pass loudness to -16 LUFS and -1.5 dBTP.
6. **Design tokens and Tamil type.**

### Scripture
- Tamil: Biblica Open Indian Tamil Contemporary Version, CC BY-SA 4.0, attribution required in About. LOCKED.
- English: Berean Standard Bible, public domain. PROPOSED.
- Every verse row has a `translation_id`. `getVerse` needs a range query.
- Content stores structured references only (`book, chapter, verse_start, verse_end`); text comes from SQLite. CI fails if a reference doesn't resolve.
- OPEN: check the source and licence of v1's bundled Tamil text.

### Content model
`plan → plan_day → session → blocks` (verse, passage, reflection, prayer, silence, blessing). Tamil and English twins share one key. Progress is stored by plan and day, so changing language keeps her place.

```sql
create table publishers (
  id   uuid primary key default gen_random_uuid(),
  name text not null              -- first row: 'Arokia'
);
-- content_items (v2)
--   publisher_id uuid not null references publishers(id)
--   reviewed_by  text
--   reviewed_at  timestamptz
-- audio_files (v2), keyed by content key + language + translation + voice + model + text hash
--   audio_source text not null default 'tts' check (audio_source in ('tts','recorded'))
--   voice_id     text            -- null for a human recording
```

The publisher fields exist so approved outside creators can publish later. PROPOSED. Build nothing else for that now.

### On the device
Prayers (topic, for whom, status, dates), names, feelings, plan progress and saved items. "Delete everything on this phone" lives in Me. Local-first, so accounts can be added later without a migration.

### Analytics
Store dashboards, Sentry (scrubbed), and opt-in PostHog with a fixed event list. Consent asked once, on the second visit. Never send topics, feelings, names, typed text or SOS opens.

### Performance budgets (PROPOSED, on the reference phone)
Cold start to Home under 2 s, 60 fps, download under 25 MB. Home never shows a spinner. No audio bundled except the chime.

---

## 6. Content

- A PM reviews all writing and listens to all audio. Theology checklist: no promised outcomes, no "more faith" blame, verses in context, prayers addressed to God.
- Arokia's own words are in simple standard Tamil and plain English, written as parallel originals.
- Launch plans (PROPOSED): *When the Body is Weak*, *Do Not Be Anxious*, *Drawing Near*.
- Voices: Muthu and Harini on ElevenLabs are the working picks. One voice per language for the MVP. Generate through the API, never from the app.
- **Promises** replace "affirmations": one first-person line tied to a verse. They appear in Read, Listen, after a session and as a share card. After launch. OPEN: whether one also shows on Home.
- **All Tamil and English copy in the mock is a draft awaiting PM review.**

---

## 7. Replaced decisions: do not build these

| Old | Now |
|---|---|
| Mind / Body / Soul home, Word and Walk tabs | Home, Library, Me |
| Story 5-3 (Sunday tracker) as the next task | Later |
| Explore tab with activity, length and topic filters | Library with curated shelves |
| Vow as a first-launch gate | Gentle line on Welcome, full vow after the second completed prayer |
| Loved one's name and full vow after the first prayer | After the second |
| Check-in every day | Only prominent after a 2-day gap |
| Check-in above the card on Welcome back | Below it |
| Next plan as the Day 8 default | She chooses; the Psalm is always there |
| Tamil O.V. and KJV | OCV and BSB |
| KIRAN helpline | Tele-MANAS |
| "No accounts" as a permanent rule | None in the MVP, optional later |

---

## 8. Waiting on Lawrence

1. Approve the MVP list (section 2)
2. Palette and Home layout
3. English Bible: BSB
4. The three launch plans
5. Whether v1 is live in a store
6. Reference Android phone

Items 1, 3, 4 and 6 don't block the SDK upgrade or the audio spike. Item 5 decides the branch, so ask it first.
