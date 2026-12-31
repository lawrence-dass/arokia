> **SUPERSEDED (31 Dec 2026).** Do not use this file for planning or implementation. The source of truth for Arokia v2 is `docs/v2/arokia-v2-brief_v1.md`; agent rules are in `AGENTS.md`.

# Arokia v2 — Product & UX Workbook

Status: working document for brainstorming · 2026-12-09
Companion to: `v2-product-brief.md` (the shorter brief). This workbook is the long version: everything discussed, the v1 baseline, the proposed v2 flows and features, and the open questions to brainstorm before scoping the first iteration.

Visual mockups: https://claude.ai/artifact/TMGbfT4W5vvqQ1dskPd3mi (Round 1 = first look + 3 user flows, Round 2 = colours + onboarding, Round 3 = companion-style palettes). ChatGPT reference design: `_bmad-output/design-previews/arokia-companion-standalone.html`.

---

## Contents

1. Where we are (summary)
2. v1 baseline: what exists today
3. Why v1 fell short
4. v2 vision and principles
5. Research: how comparable apps understand their users
6. Ideas adopted for v2
7. Information architecture (tabs and screens)
8. User flows
9. Feature catalogue with first-iteration tiering
10. Content model and plans
11. Visual direction
12. Safety, privacy, theology
13. What we reuse from v1
14. Open decisions
15. Brainstorm prompts
16. Next steps

---

## 1. Where we are

- v1 was built to a good technical standard (Epics 1–5 largely done) but the **user experience and feature set don't fit what users come for**.
- v2 changes the core idea from "browse our pillars" to **"tell us what you're carrying, and we'll walk with you for a few days"**, with a well-organised library (Pray · Meditate · Listen · Read) beside it.
- Three rounds of mockups have been made. Lawrence preferred **Flow 1 (Selvi)** for onboarding, **Flow 3's Explore** for browsing, and the **ChatGPT companion design** for overall style and colour.
- Nothing is built for v2 yet. The pending choices are palette, plan-first vs session-first, the vow, repo strategy, and first-iteration scope.

---

## 2. v1 baseline: what exists today

### 2.1 Features and status

| Area | Feature | Status |
|---|---|---|
| Foundation | Expo SDK 54, Expo Router v6, NativeWind v4, Zustand, TypeScript | Done |
| Foundation | Supabase schema + migrations (anonymous, RLS on `review_status`) | Done |
| Foundation | Tamil OV Bible bundled in SQLite (offline) | Done |
| Foundation | Service layer, domain types, stores (audio, prefs, content) | Done |
| Foundation | CI (GitHub Actions), EAS build profiles incl. TestFlight, Sentry | Done |
| Foundation | Background audio with lockscreen controls (react-native-track-player) | Done, device-validated |
| Foundation | Tamil rendering + offline cache spikes | Passed on device; AAC + Razorpay spikes deferred |
| Foundation | ElevenLabs audio generation scripts (single + batch upload) | Done; Tamil voice quality poor with English voice |
| Onboarding | Opening vow, first-launch gate ("This app is not Jesus") | Done |
| Onboarding | Returning-user re-acknowledgment | Done |
| Onboarding | About page, privacy policy (legal draft) | Done; needs legal review |
| Onboarding | Theological concern form | Done; acknowledgment email deferred |
| The Word | `VerseText` component with mandatory `verse_reference` | Done |
| The Word | Jesus quotes browser (red letter) | Done; 50 Tamil quotes seeded |
| The Word | Scripture search | Done |
| The Walk | Triune home (Mind / Body / Soul tiles) | Done; to be replaced |
| The Walk | Meditation library by practice path and emotional state | Done |
| The Walk | Audio player: background, lockscreen, sleep timer, speed, Bible hand-off | Done |
| The Walk | Offline download: progressive cache, prefetch next 2, manual download | Done |
| The Walk | Background music + Tamil meditation content | Done (partial content) |
| The Walk | 21 meditation tracks seeding | Backlog |
| The Walk | Cold-start performance validation | Backlog |
| Sharing | Verse card (`VerseCardView`) + WhatsApp / system share | Done; native capture pending device rebuild |
| Sharing | Optional Sunday church attendance tracker | Done |
| Integrity | Razorpay donations, webhook, Glass-Wall budget, pay-it-forward | Backlog |
| Operator | Content review pipeline, theological correction flow, weekly ops | Backlog (pipeline is in the schema) |

### 2.2 v1 navigation

- Tabs: **Home** (Mind / Body / Soul), **Word** (scripture), **Walk** (meditations).
- Extra routes: vow, about, privacy, report-concern, search, verse detail, meditation detail, worship (Sunday tracker).

### 2.3 v1 rules that carry into v2 unchanged

- Strictly Christian, words of Jesus first, no syncretism, the app is a tool and not Jesus.
- Every scripture item shows its reference (`verse_reference` NOT NULL).
- Content passes a review pipeline (`draft → source_verified → advisor_reviewed → audio_generated → qa_passed → published`) before users see it.
- Anonymous: no accounts.
- Zero hardcoded UI strings; Tamil first, English fast-follow.

---

## 3. Why v1 fell short

1. **Organised around our concepts, not the user's needs.** Mind / Body / Soul and Word / Walk mean nothing to a new user.
2. **Inconsistent behaviour.** Soul started a random meditation; Mind and Body opened lists.
3. **No choice of activity or length.** Users can't say "I want to pray for 5 minutes" or "give me 60 minutes to listen".
4. **No sense of a journey.** No continue, no history, no multi-day plan, nothing to come back to tomorrow.
5. **No understanding of the user.** The app never asks what's going on in their life.
6. **Thin content.** Any layout feels empty with ~50 quotes and a handful of tracks.

---

## 4. v2 vision and principles

**One line:** Arokia meets you where you are, answers with Scripture, and walks with you for days.

**Principles**

1. **Situation first, activity second.** Start from what the person is going through; let them choose Pray / Meditate / Listen / Read whenever they want to drive.
2. **Every feeling gets a Scripture response.** The Psalms are the map.
3. **Good times too.** Ask about good news and gratitude, not only problems.
4. **Elders are the design target.** If a 62-year-old grandmother with weak eyesight can use it, everyone can. Audio-first option, large text, few steps.
5. **Gentle, never guilt.** No streaks, no badges for prayer, "welcome back" instead of "you missed 3 days".
6. **Private by design.** Sensitive answers stay on the phone.
7. **Rules, not AI,** for recommendations. Predictable and theologically checkable.
8. **Small commitment first.** One session today; the 7-day plan is an offer, not a requirement.

---

## 5. Research: how comparable apps understand their users

| App | What it does well | What we take |
|---|---|---|
| Hallow | Onboarding asks goals, prayer experience, tradition, time; then proposes a routine | Personalised start; tradition question |
| Headspace | Onboarding asks intent (stress, sleep, focus); short first session; reminders tied to a time of day | Intent question; tiny first session; time of day |
| Calm | Daily check-in, mood tracking over time, sleep content | Daily check-in; long-form sleep listening |
| How We Feel | Feelings on two axes (energy × pleasantness), four coloured quadrants | The feelings grid |
| Daylio | Two-tap mood + activity logging, no typing required | Low-effort check-in |
| Glorify / Abide | Scripture-based devotionals, plans by topic, sleep stories | Topic plans; Scripture sleep audio |

**Common pattern:** ask a few one-tap questions → show "made for you" → give a short first win → check in daily → adjust.

**Gap no one fills:** Tamil-first, Christian, elder-friendly, audio-first, privacy-first, with Scripture answering each feeling.

---

## 6. Ideas adopted for v2

1. **Psalms as the map of feelings.**

   | Quadrant | Example feelings | Psalm family | Examples |
   |---|---|---|---|
   | Low energy, unpleasant | sad, tired, hopeless, lonely | Lament | 13, 42, 88 |
   | High energy, unpleasant | anxious, angry, afraid | Refuge | 46, 91, 56 |
   | Low energy, pleasant | calm, content, peaceful | Trust | 23, 131, 62 |
   | High energy, pleasant | joyful, grateful, excited | Praise & thanksgiving | 103, 100, 150 |

2. **Daily check-in modelled on the Examen:** "What are you thankful for today?" and "What is weighing on you?"
3. **Good news, not only burdens:** passed an exam, got a job, baby born, someone recovered, prayer answered. Leads to thanksgiving, a verse card, and the answered-prayer journal.
4. **Life stage:** student, new job, newly married, expecting, new parent, caring for a sick parent, working abroad, retired, waiting.
5. **Praying for someone else:** "Is this for you or someone you love?" switches prayers to intercession.
6. **Experience, tradition, reading vs listening:** new / regular / returning; Catholic / CSI-Protestant / Pentecostal / prefer not to say; read / listen / either.
7. **Ignatian imaginative prayer** ("Walking with Jesus") instead of "visualization", which carries New Age associations.
8. **Session-first, plan as an offer** (from the ChatGPT design).
9. **Explore by activity → length → topic** (from Flow 3).
10. **Read aloud everything + larger text** switches from the first screen.

Ideas parked for later: family prayer mode, recorded voice blessings for families apart, silence timer with bells, whole-Gospel read-throughs, life of Jesus in order, scripture memorisation, morning walk audio, seasonal journeys (Lent, Holy Week, Christmas, Pongal thanksgiving, watchnight), scenic video with on-screen scripture.

---

## 7. Information architecture

### 7.1 Tabs

| Tab | Purpose |
|---|---|
| **Home** | Today: greeting, daily check-in, today's session or plan day, Pray/Meditate/Listen/Read shortcuts, continue |
| **Explore** | The library: activity → length → topic, collections, longer listening, search |
| **Me** | Journal, saved, history, downloads, preferences (language, text size, read aloud, dark mode, tradition), revisit my answers, Sunday tracker, about, privacy, report a concern |

The SOS / "Need help right now?" link is reachable from Home and from any session.

### 7.2 Screen list (first iteration candidates)

- Welcome (language, larger text, read aloud, gentle vow line, "Explore first")
- Onboarding: season of life · what's on your heart · who you're praying for · your way of praying · a place to begin
- Home
- Check-in sheet (feeling → topic → Psalm response)
- Session player (verse → reflection → prayer → silence → blessing; audio or read)
- After-session ("How do you feel now?")
- Plan overview (7 days) and plan day
- Explore (filters, collections, results)
- Content detail
- Good-news flow (thanksgiving → verse card → journal)
- SOS sheet
- Me and its sub-screens
- Verse detail / Bible hand-off (reused)

---

## 8. User flows

### 8.1 First launch (merged Selvi + ChatGPT flow)

Target: under one minute, every step skippable.

1. **Welcome**
   - Language: தமிழ் / English
   - Switches: Larger text · Read everything aloud
   - One gentle line: "Arokia helps you pray. It is not Jesus — it points to Him." with a link to the full vow (decision pending, see §14)
   - Note: "Your answers stay on this phone."
   - Buttons: **Begin** · *Explore first* (skips onboarding)
2. **Your life — season** (skippable, multi-select): student · new job · newly married · expecting · new parent · caring for a parent · working abroad · retired · waiting
3. **Your life — what's on your heart** (multi-select; burdens and good news together): family tension · health · exams/work · grief · anxiety · feeling low · loneliness · money · passed/got a job · new baby · someone recovered · prayer answered · just want to grow closer to God
4. **What you need — who for:** "Is this for you or someone you love?" If someone: husband / wife / child / parent / friend / other. "No names needed."
5. **Your way of praying:** listen / read / either · time per day 2 / 5 / 10 / 20 min · morning / day / night · tradition (optional)
6. **A place to begin:** today's session ("A prayer for your husband · 5 min · listen") with **Begin**, plus an offer: "Walk with this for 7 days? *When the Body is Weak*" with a 3-day preview and two alternatives.

Rules:
- If "feeling low" is chosen, the SOS card is shown gently on the begin screen.
- If several topics are chosen, the app picks the most urgent (grief > health > anxiety > family > exams > growth) and lets the user change it on Home.
- Prayer experience and topic details are asked later (Day 3 or in Me → Revisit my answers), not on first launch.

### 8.2 Daily return (Home)

1. Greeting by time of day ("Good morning."). No name asked.
2. **Check-in card: "How are you today?"** Heavy · Anxious · Peaceful · Thankful (four Psalm quadrants), and "Need help right now?"
   - If praying for someone: "How is he today?" Better · Same · Harder.
3. Tap a feeling → "What's it about?" (family · health · work/studies · faith · money · good news) → **today's Psalm** → today's session adjusted (gentler on hard days).
4. Hero card: today's session, or "Day 2 of 7 · When the Body is Weak" if in a plan.
5. Pray / Meditate / Listen / Read tiles open Explore pre-filtered.
6. Continue row: unfinished session or long listen.

### 8.3 Session

1. Opening verse (always with reference).
2. Short reflection.
3. Guided prayer (self or intercession version).
4. Silence (length scales with the chosen time).
5. Closing blessing.
6. "How do you feel now?" Better · Same · Harder (optional, one tap).
   - "Harder" twice in a row, or after "feeling low" → SOS card.
7. Offer: save · share verse card · continue plan tomorrow.

Modes: audio with lockscreen controls, or read with optional read-aloud. Sleep timer and speed reused from v1.

### 8.4 Good news

Home check-in "Thankful" or onboarding good news → "What happened?" (passed · job · baby · recovery · prayer answered · other) → thanksgiving prayer with a Psalm of praise (e.g. Ps 127:3 for a new baby) → share verse card (WhatsApp) → saved to the answered-prayer journal, linked to the earlier prayer if one exists.

### 8.5 Explore

1. Activity: All · Pray · Meditate · Listen · Read
2. Length: Any · 2 · 5 · 10 · 20 · 45+ min
3. Topic: For you (from check-in) · family · health · grief · anxiety · exams · sleep · thanksgiving · growth
4. Collections: "Chosen for you", "For sleep", "Words of Jesus", "Psalms for hard days"
5. Longer listening: 60–90 min (whole-Gospel audio, Psalms read slowly, silence with Scripture bookends)
6. Search (reused)

Catholic-only items (Rosary, Marian prayers) appear only if the user chose Catholic.

### 8.6 SOS / need help now

- Calm screen: a short verse (e.g. Ps 34:18), a 1-minute breathing prayer, and:
  - Tele-MANAS 14416 (call)
  - KIRAN helpline (call)
  - "Talk to your pastor or someone you trust"
- Never blocks; always closable. No data leaves the phone.

### 8.7 End of a plan

"How are things compared to Day 1?" → Better: thanksgiving plan offer + journal entry. Same/Harder: next plan suggestion, SOS if appropriate. Missed days → "Welcome back", resume where they left off.

### 8.8 Personas used for testing the flows

| Persona | Situation | Key needs |
|---|---|---|
| Selvi, 62 | Praying for her husband in hospital | Listen, large text, Tamil, intercession, mornings |
| Priya, 23 | Anxious night before exam results | Quick check-in, Refuge psalm, night session, SOS if worse |
| Anand, 34 | Working in Dubai, daughter just born in Chennai | Good news, thanksgiving, share to family, journal, Explore |

---

## 9. Feature catalogue with first-iteration tiering

Tiers: **MVP** = first iteration must have · **Next** = soon after launch · **Later** = future releases. These are proposals to brainstorm, not decisions.

### 9.1 Onboarding & identity

| Feature | Tier | Notes |
|---|---|---|
| Welcome: language, larger text, read aloud | MVP | |
| Gentle vow line (or vow gate) | MVP | Decision pending |
| "Explore first" skip | MVP | |
| What's on your heart (burdens + good news) | MVP | |
| Who are you praying for (intercession) | MVP | |
| Your way of praying (listen/read, time, time of day) | MVP | |
| Tradition question | MVP | Needed to gate Catholic content |
| Season of life | Next | Ask on Day 3 |
| Prayer experience | Next | Ask later |
| Revisit my answers | MVP | In Me |

### 9.2 Home & check-in

| Feature | Tier | Notes |
|---|---|---|
| Time-of-day greeting | MVP | |
| Daily check-in (4 feelings) → Psalm response | MVP | |
| "What's it about?" second tap | MVP | |
| Intercession check-in ("How is he today?") | MVP | |
| Today's session / plan day hero | MVP | |
| Pray / Meditate / Listen / Read shortcuts | MVP | |
| Continue row | MVP | |
| Expanded feelings grid (16+ words) | Next | Start with 4 |
| Examen free-text (thankful / weighing) | Next | |
| Gentle reminders at chosen time | Next | Local notifications |

### 9.3 Sessions & plans

| Feature | Tier | Notes |
|---|---|---|
| Session template player (5 parts, scales by length) | MVP | |
| Audio and read modes, read-aloud | MVP | |
| After-session "How do you feel now?" | MVP | |
| 7-day plans | MVP | Start with 2–3, grow to 6 |
| Plan preview + alternatives | MVP | |
| Missed-day "welcome back" | MVP | |
| End-of-plan review | Next | |
| 21-day plans (Walking with Jesus) | Later | |

### 9.4 Explore

| Feature | Tier | Notes |
|---|---|---|
| Activity → length → topic filters | MVP | |
| Collections | MVP | 3–4 at launch |
| Longer listening (60–90 min) | Next | Needs content |
| Silence timer with Scripture bookends | Next | Cheap long-form |
| Search | MVP | Reused |
| Tradition-gated content | MVP | |

### 9.5 Me

| Feature | Tier | Notes |
|---|---|---|
| Preferences (language, text size, read aloud, dark mode) | MVP | |
| Answered-prayer journal | MVP | On device |
| Saved items | MVP | |
| History | Next | |
| Downloads management | Next | v1 cache reused |
| Sunday tracker | Next | Reused from v1 |
| About, privacy, report a concern | MVP | Reused |

### 9.6 Sharing & community

| Feature | Tier | Notes |
|---|---|---|
| Verse card share (WhatsApp) | MVP | Reused |
| Good-news thanksgiving card | MVP | |
| Family prayer mode | Later | |
| Recorded voice blessings | Later | |

### 9.7 Safety

| Feature | Tier | Notes |
|---|---|---|
| SOS sheet with helplines | MVP | Non-negotiable |
| Auto-surface SOS on risk signals | MVP | Simple rules |

### 9.8 Content & media

| Feature | Tier | Notes |
|---|---|---|
| Tamil + English | MVP | Decision pending; KJV is public domain |
| Words of Jesus (red letter) | MVP | Reused |
| Bible hand-off | MVP | Reused |
| Short reels / verse video | Later | |
| Long-form video | Later | Most expensive |
| Hindi | Later | |

### 9.9 Integrity & operations

| Feature | Tier | Notes |
|---|---|---|
| Content review pipeline | MVP | Schema exists; ops via Supabase admin |
| Donations, Glass-Wall budget | Later | v1 design kept |
| Anonymous, consented analytics counts | Next | |

---

## 10. Content model and plans

### 10.1 Tags on every item

- `feeling_quadrant`: lament / refuge / trust / praise
- `topic[]`: family, health, exams, grief, anxiety, loneliness, finances, growth, good_news, sleep
- `life_stage[]`
- `kind`: prayer, meditation, scripture_audio, music, reading, silence
- `duration_sec`, `media_type` (audio / text / video)
- `tradition_scope`: ecumenical / catholic / protestant / pentecostal
- `audience`: self / intercession
- `language`
- `verse_reference` (NOT NULL, unchanged)

### 10.2 Plan structure

`plan` → `plan_day[]` → session template → content blocks (verse, reflection, prayer, silence, blessing). Sessions are assembled from reusable blocks, not recorded whole, which keeps production realistic.

### 10.3 Launch plans (six 7-day plans, ~42 sessions)

1. Peace in the Home (family tension)
2. When the Body is Weak (health)
3. Courage Before the Exam
4. Comfort in Grief
5. Do Not Be Anxious (Matthew 6)
6. Drawing Near (general growth)

Plus a thanksgiving plan for good news (candidate).

### 10.4 Recommendation rules (examples)

- Heart = family tension → Peace in the Home
- Heart = health + for someone → When the Body is Weak (intercession version)
- Check-in = Anxious → Refuge psalm, gentler session
- Check-in = Thankful → Praise psalm, thanksgiving prayer
- Two "Harder" answers in a row → SOS card

### 10.5 Content production estimate (MVP)

- 2–3 plans × 7 days × 5 blocks, in Tamil (and English if both launch)
- 4 Psalm responses per quadrant to start (16)
- Thanksgiving prayers for 5 good-news types
- Voice: ElevenLabs Tamil voices (Samarth / Nila) or a real recorded voice

---

## 11. Visual direction

- **Style:** the ChatGPT companion design — warm paper backgrounds, serif headings, rounded cards, soft hero card, generous spacing, light and dark modes.
- **Palette candidates (Round 3):** Apricot & Plum, Ivory & Blue, Rose & Berry (ChatGPT, refined); Honey & Indigo (recommended), Jasmine & Teal, Sandal & Olive (new).
- **Avoid:** saffron / marigold (Hindu worship association in Tamil Nadu).
- **Accessibility:** 4.5:1 text contrast minimum, 44 px touch targets, larger-text mode, read-aloud.
- **Fonts:** serif for Scripture and headings, sans for body, Noto Sans Tamil for Tamil.
- **Feeling colours:** Lament blue-grey, Refuge coral, Trust green-teal, Praise gold.

---

## 12. Safety, privacy, theology

- **Crisis path** always available; auto-shown on risk signals; Tele-MANAS 14416, KIRAN, pastor.
- **Sensitive data on the phone only** (health, grief, mental state) — DPDP Act. Server gets anonymous counts only with consent.
- **No accounts.**
- **No streaks or guilt mechanics.**
- **Theology:** Psalm map, plans and prayers reviewed by the advisor before publishing; Catholic-only content gated by tradition; "Walking with Jesus" framed as Ignatian prayer, never "visualization".
- **The app is not Jesus:** the vow's meaning stays, the form is open (§14).

---

## 13. What we reuse from v1

| Reuse | From |
|---|---|
| Audio engine, lockscreen, sleep timer, speed, offline cache | `lib/audio.ts`, Epic 4 |
| Tamil OV Bible SQLite bundle, `VerseText`, verse detail, search | Epics 1 & 3 |
| Jesus quotes (red letter) content | Story 3.4 |
| Verse card + share | Epic 5 |
| Sunday tracker | Story 5.3 |
| Supabase schema, RLS, review pipeline | Story 1.2 |
| CI, EAS, Sentry | Story 1.5 |
| ElevenLabs scripts | Story 1.8 |
| i18n setup | Story 1.1 |
| Vow, about, privacy, concern form | Epic 2 (re-styled) |

Replaced: Triune home, Word/Walk tabs, practice-path library, v1 colour tokens.

---

## 14. Open decisions

| # | Decision | Recommendation |
|---|---|---|
| 1 | Palette | Honey & Indigo (runner-up Apricot & Plum) |
| 2 | Session-first or plan-first on Home | Session-first, plan offered after |
| 3 | Vow: gate or gentle welcome line | Gentle line + link (theological call) |
| 4 | Repo: new or this one | Keep this repo, tag `v1-archive`, `v2` branch |
| 5 | Primary persona | Selvi (elder, listener) |
| 6 | Launch languages | Tamil + English |
| 7 | First plan built end-to-end | Peace in the Home or When the Body is Weak |
| 8 | Theological reviewer and turnaround | Lawrence to name |
| 9 | Catholic content: gated or excluded | Gated to Catholic users |
| 10 | Helplines named on SOS | Tele-MANAS + KIRAN + pastor |
| 11 | Voice: ElevenLabs or recorded | ElevenLabs for prototype; test a real voice |
| 12 | How many plans at MVP | 2–3, grow to 6 |

---

## 15. Brainstorm prompts

Use these to sharpen the first iteration.

**Scope**
- If we could ship only five screens, which five?
- What is the smallest version that makes Selvi come back tomorrow?
- Which MVP items in §9 could move to Next without hurting the first week?

**Onboarding**
- Is five questions too many for an elder? Which could be inferred instead of asked?
- Should "Explore first" be equal to "Begin" or quieter?
- Where does the vow sit so it's honoured without feeling like a gate?

**Check-in**
- Four feelings or eight? Are "Heavy / Anxious / Peaceful / Thankful" the right Tamil words?
- Should the check-in appear every day, or only when the user opens the app after a gap?
- How do we handle someone who is praying for another person *and* struggling themselves?

**Plans**
- 7 days fixed, or 3 / 7 / 21 options?
- What happens on Day 8? Auto-suggest, or rest?
- Do plans follow the time of day (morning prayer, night prayer)?

**Content**
- Which content can we produce well in the first month?
- Real voice or AI voice for elders' trust?
- Do we need music, or is silence plus voice enough?

**Engagement without guilt**
- What brings people back if not streaks? Reminders, good-news sharing, plan continuity, the journal?
- Should family members be able to see each other's prayers (later)?

**Measurement**
- What tells us v2 is working: Day-7 return, plans completed, "better" after-session answers?
- What can we measure without breaking privacy?

---

## 16. Next steps

1. Lawrence brainstorms on this workbook and marks MVP / Next / Later for each feature.
2. Lock the open decisions in §14.
3. Build a clickable prototype of the first-launch flow, Home, a session and Explore in the chosen palette.
4. Test with 3–5 people (an elder, a working professional, a student) without helping them.
5. Update `v2-product-brief.md`; it replaces the v1 PRD as the source of truth.
6. Architecture delta (plans schema, tags, on-device check-in storage) and v2 epics.
7. Housekeeping: commit the Expo SDK 54 dependency fixes on `chore/deps-sdk54-align`, and the v2 planning docs.
