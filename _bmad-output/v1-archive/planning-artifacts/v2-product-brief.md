> **SUPERSEDED (31 Dec 2026).** Do not use this file for planning or implementation. The source of truth for Arokia v2 is `docs/v2/arokia-v2-brief_v1.md`; agent rules are in `AGENTS.md`.

# Arokia v2 — Product Brief (DRAFT)

Status: draft for Lawrence's review · 2026-12-04
Supersedes (once approved): the v1 PRD's home/navigation/content-model sections. Mission, theological guardrails, and the never-list from v1 still apply.

---

## 1. Why v2

v1 was organized around our internal concepts, not the user's needs:

- The home screen was Mind / Body / Soul tiles. Users don't think in those words.
- The tiles behaved inconsistently (Soul started a random meditation; Mind/Body opened a list).
- The tabs were named after the pillars (Word, Walk), which mean nothing to a new user.
- There was no choice of activity or length, and no "continue" or history.
- The content was too thin to make any layout feel full.

**v2 principle:** begin with what the person is going through, answer it with Scripture, and walk with them for days, not single sessions.

## 2. Product shape

Two ways in, one app:

1. **Personalized path (primary).** A short check-in shapes a multi-day plan (7 days at launch, 21 days later), with a daily session sized to the user's time.
2. **Organized library (secondary).** Pray · Meditate · Listen · Read, filterable by length and topic, for people who want to choose for themselves.

Both share the same tags, so a check-in about grief and a library search for grief surface the same family of content.

## 3. Check-in design

### 3.1 Psalms as the map of feelings

Feelings are placed on two axes, energy (low/high) and pleasantness (unpleasant/pleasant), the model How We Feel uses. Each quadrant maps to a family of Psalms:

| Quadrant | Example feelings | Psalm family | Examples |
|---|---|---|---|
| Low energy, unpleasant | sad, tired, hopeless, lonely | Lament | 13, 42, 88 |
| High energy, unpleasant | anxious, angry, afraid | Refuge | 46, 91, 56 |
| Low energy, pleasant | calm, content, peaceful | Trust | 23, 131, 62 |
| High energy, pleasant | joyful, grateful, excited | Praise & thanksgiving | 103, 100, 150 |

Every feeling a user taps gets a Scripture response. Uses the bundled Tamil OV Bible. The psalm lists need theological advisor review before launch.

### 3.2 Onboarding (once, ~30 seconds, every screen skippable)

1. **Language**
2. **"Is this for you, or someone you love?"**: switches prayers to intercession (praying on someone's behalf) when it's for someone else.
3. **"What season of life are you in?"** (multi-select): student · new job · newly married · expecting a baby · new parent · caring for a sick parent · working abroad, away from family · retired · waiting (for a job, marriage or a child).
4. **"What's on your heart?"** (multi-select, burdens and good news mixed):
   - Burdens: family tension · health · exams or work · grief or loss · anxiety · feeling low · loneliness · finances
   - Good news: passed an exam · got a job · a baby was born · someone recovered · a prayer was answered
   - "I just want to grow closer to God"
5. **"How do you like to pray?"**
   - Reading or listening (listening means an audio-first app for elders with poor eyesight)
   - Time per day: 2 / 5 / 10 / 20 minutes
   - When: morning / during the day / night
   - Prayer experience: new / pray regularly / returning after time away
   - Tradition (optional): Catholic / CSI-Protestant / Pentecostal / prefer not to say. Controls whether Rosary and Marian content ever appears.

**Result screen:** "7 days · Peace in the Home · 10 min · nights", with Start.

### 3.3 Daily check-in (two taps, Examen-based)

The Examen asks what drew you closer to God and what pulled you away. In everyday words:

1. **Feeling:** tap a word on the Psalm-coloured grid.
2. **"What's it about?"**: family · health · work/studies · faith · money · good news.
3. Optional, with typing allowed: **"What are you thankful for?"** and **"What is weighing on you?"** Stored privately, and they feed the journal.

The app answers with today's Psalm and adjusts the session (a gentler version when things are harder).

### 3.4 After a session (optional, one tap)

"How do you feel now?" Comparing before and after shows which content actually helps, and that improves recommendations.

### 3.5 End of a plan

"How are things compared to Day 1?" leads to the next plan, or to a thanksgiving plan if things improved.

## 4. Good news and the answered-prayer journal

- Good-news answers lead to a thanksgiving prayer, a shareable verse card (the v1 VerseCardView is reused), and an entry in the answered-prayer journal.
- The journal is private and stored on the phone, a record of God's faithfulness over time. It is not a streak.

## 5. Plans and sessions

**Every daily session follows one template:** opening verse → short reflection → guided prayer → silence → closing blessing. The user's chosen length scales each part. Sessions are assembled from reusable pieces, not recorded whole, which keeps content production realistic.

**Launch plans (six 7-day plans, about 42 sessions):**

1. Peace in the Home (family tension)
2. When the Body is Weak (health)
3. Courage Before the Exam
4. Comfort in Grief
5. Do Not Be Anxious (Matthew 6)
6. Drawing Near (general growth)

**Next release:** 21-day plans, for example "Walking with Jesus", using Ignatian imaginative prayer in Gospel scenes. The Christian form of visualization, deliberately not the New Age "visualization" framing.

**Missed days:** "Welcome back", then resume where they left off. No streaks and no guilt.

## 6. Library

Pray · Meditate · Listen · Read, then length (30s → 90 min), then topic (same tags as the check-in).

Cheap ways to fill long lengths: a silence timer with Scripture bookends (1–90 min); whole-Gospel audio (Mark ≈ 90 min) via the existing ElevenLabs pipeline; Psalms read slowly for sleep.

## 7. Safety and privacy (non-negotiable)

- **Crisis path:** "feeling low", or several "harder" check-ins in a row, shows a gentle card with Tele-MANAS (14416) and KIRAN helplines, plus "talk to your pastor". Always available from the SOS button.
- **Sensitive answers stay on the phone** (health, grief, mental state). Health and mental-state data counts as sensitive under India's DPDP Act. Only counts that can't identify anyone go to the server, and only with the user's consent.
- **Recommendations use simple rules, not AI.** Predictable, theologically checkable, and free to run.
- **App remains anonymous** (no accounts), as in v1.

## 8. Content model (sketch)

Every item carries tags:

- `feeling_quadrant` (lament / refuge / trust / praise)
- `topic[]` (family, health, exams, grief, anxiety, finances, growth, good_news, …)
- `life_stage[]`
- `kind` (prayer, meditation, scripture_audio, music, reading, silence)
- `duration_sec`, `media_type`
- `tradition_scope` (ecumenical / catholic / protestant / pentecostal)
- `audience` (self / intercession)
- `language`

Plans are `plan` → `plan_day[]` → session template → content blocks. The v1 rule that every scripture item carries a `verse_reference` (enforced as NOT NULL in the database) remains.

## 9. Deferred (future releases)

- Family prayer mode (shared screen or TV, songs with lyrics, turns for each family member)
- Recorded voice blessings for families who live apart (Gulf workers, diaspora)
- Long-form video
- Donations and the Glass-Wall Budget (v1 design kept, built later)

## 10. Open decisions for Lawrence

1. **Repo strategy:** new repo, or keep this repo (tag `v1-archive`, create a `v2` branch, reuse lib/audio, Supabase, CI/EAS, Bible bundle, ElevenLabs scripts). *Recommendation: keep the repo; reuse what's already proven.*
2. **Opening vow:** gate before the app opens, or a one-screen welcome? (Theological call.)
3. **First plan to build end-to-end as the template.**
4. **Psalm map and plan content:** who on the theological advisory reviews them, and when.

## 11. Next steps

1. Lawrence reviews and edits this brief.
2. UX: flows and wireframes for onboarding, daily check-in, home, plan day, and library (`/bmad-create-ux-design`). Build a clickable prototype and test it with about 5 real users (an elder, a working professional, a student).
3. Architecture delta: new content and plan schema, local storage for check-in data.
4. Epics and stories for v2.
