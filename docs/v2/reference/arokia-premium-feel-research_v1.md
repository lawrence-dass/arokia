# Arokia v2: making it look and feel premium (research v1)

Date: 9 Dec 2026. Status: these are proposals, not decisions. Anything Lawrence approves goes into decisions `_v5`.
Builds on: decisions `_v4`, the Tamil clickable mock, and the motion and vibration decisions from 9 Dec.

## Summary

For Arokia, "premium" comes down to three things. Visual polish comes after them.

1. **It sounds beautiful.** Users close their eyes, so audio carries most of the experience.
2. **Tamil reads beautifully.** That means good type, generous line spacing, no clipped letters, and large text that holds up.
3. **It's smooth on a ₹12–17k Android phone.** Most of the audience uses one, and jank on a budget phone undoes everything else.

Restraint is a premium signal too. The leaders get criticised for pushy upgrade prompts and sprawling catalogues. A quiet app with no nagging and no guilt feels more expensive than one full of features.

---

## 1. Premium on the phones people actually own

**What the data says**
- In Q2 2026, phones costing US$100–200 were the largest segment of India's market, at 46.8% share (IDC). A typical Arokia user is on a mid-budget Android, not an iPhone.
- Google's analysis found that every extra 6 MB of APK size costs about 1% of install conversion. The effect is stronger in emerging markets.
- Android's guidance is to aim for a cold start under 500 ms. Play Console flags cold starts over 5 s and warm starts over 2 s, and apps over Play's bad-behaviour thresholds can become less discoverable.

**Proposals**
- **Pick one reference phone.** Choose a 4 GB RAM Android in the ₹12–17k range and treat it as the target. Every release is judged on it, not on a simulator or a flagship.
- **Set budgets and check them in CI:**

  | Budget | Target on the reference phone |
  |---|---|
  | Cold start to the first Home frame | under 2 s (React Native won't hit 500 ms) |
  | Scrolling and session transitions | 60 fps with no dropped frames |
  | Download size | under 25 MB |
- **Keep the download small:**
  - The bundled `scripture.db` is already 4.5 MB, so never bundle audio. The one exception is the short chime.
  - Subset the fonts to the weights you actually use.
  - Ship as an Android App Bundle.
- **Lists and engine:** use FlashList v2 for every long list (Explore, Library, Bible chapters). Keep Hermes on; it's already Expo's default.
- **Avoid heavy blur, large shadows and full-screen gradients on Android.** They cost frames on budget GPUs, and the warm paper palette doesn't need them.
- **Upgrade Expo before starting v2.**
  - The repo is on SDK 54, but SDK 58 docs are already live.
  - Upgrading now avoids migrating partway through the build.
  - It also unlocks stable widgets (SDK 56+) and the final import path for native tabs (SDK 58).
  - The New Architecture is already on, so the biggest SDK 55 hurdle is already cleared.

## 2. Sound is the product

**What the data says**
- Design writing on mindful apps argues that sound design matters most in products that ask users to close their eyes.
- Apple Podcasts asks for about -16 LUFS integrated loudness (±1 LU), with true peaks no higher than -1 dBTP. Most spoken-word apps use the same targets.
- Hallow lets users pick ambient music, Gregorian chant or silence behind sessions, and they can turn the background off with "None". Users also praise having two voice options.
- ElevenLabs defaults to `mp3_44100_128`. 192 kbps MP3 needs the Creator tier, and 44.1 kHz PCM needs the Pro tier.

**Proposals**
- **Add a mastering step to the audio pipeline.** Run every generated part through a two-pass loudness normalisation, so Scripture, reflection, prayer and blessing all sit at the same level whichever voice is reading:
  ```bash
  # pass 1: measure
  ffmpeg -i part.wav -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null -
  # pass 2: apply using the measured_* values from pass 1, then encode for delivery
  ffmpeg -i part.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11:measured_I=..:measured_TP=..:measured_LRA=..:measured_thresh=..:offset=..:linear=true" \
         -ar 44100 -c:a libmp3lame -b:a 128k part.mp3
  ```
  - Use -1.5 dBTP rather than -1: MP3 encoding pushes peaks up slightly, so this keeps headroom.
  - Generate masters at the highest quality your ElevenLabs plan allows, then normalise and encode the delivery files.
- **Crossfade between parts** over 300–500 ms, so a session doesn't sound stitched together.
- **Add one original background track,** with "None" as an option.
  - Ground it in the sound of Tamil Christian worship, for example a soft tanpura drone with veena or flute. That gives Arokia a sound of its own rather than generic spa music.
  - Commission it or license it outright.
  - It needs to sit well below the voice, about 18 dB quieter.
- **Engineering catch: track-player plays one queue at a time.** There are two ways to get the background track, and I'd prototype the first.
  - **Option A:** a second looping player (for example `expo-audio`) under the track-player queue. Test it with the screen locked and when another app grabs the audio on Android, which is where it usually breaks.
  - **Option B:** pre-mix the background into every part. It's simpler, but every file then needs a "with background" and a "no background" version, which doubles storage and generation work.
- **End each silence with a soft chime.** This is already decided, since vibration is off by default.
- **Fill in the lock-screen player.** Set the title (today's plan day), the subtitle (Arokia) and palette-coloured artwork in the track-player metadata. People see it in every session, so it does a lot for the feel at almost no cost.
- **Never autoplay at the end of a session.** Calm's player famously has no "next" button. Arokia keeps previous and next within a session, but when the session ends nothing else starts; the "how do you feel now" screen comes next.

## 3. Tamil typography

**What the data says**
- Noto Sans Tamil is the default Tamil font on Android.
- Pairing guides recommend Noto Serif Tamil with Noto Sans Tamil for long reading, and Hind Madurai as a Tamil font designed for interfaces.
- React Native has a long-running bug where non-Latin scripts get clipped when the line height is too tight, even when line height is at or above the font size. Android's `includeFontPadding` exists so taller scripts don't get cut off.
- One of Apple's 2026 Inclusivity winners was praised for supporting Dynamic Type and Increased Contrast. Inclusive design and premium design overlap.

**Proposals**
- **Keep the mock's pairing:** Noto Serif Tamil for Scripture and prayer, and Noto Sans Tamil for the interface.
  - Because Noto Sans Tamil is Android's own font, the interface will look like the system. That's fine; the serif Scripture text is where Arokia's personality shows.
  - Optionally test Hind Madurai or Anek Tamil for headings only, if you want a more distinct brand voice.
- **Embed the fonts rather than relying on the system,** with two weights per family. Check the file sizes; Android advises cutting any font over a few hundred KB.
- **Use these line-height tokens:**
  - Tamil body text: 1.6–1.7× the font size.
  - Tamil Scripture text: 1.75×.
  - English text: 1.5×.
  - Never set a line height of 1.3× or less on Tamil.
- **Never set letter spacing on Tamil text.** Spacing pulls vowel signs away from their consonants.
- **Run a clipping test on every release.** Render a test string covering every vowel sign, on the reference phone, at system font scale 1.0 and 1.3. Check iOS too.
- **Font scaling:**
  - Scripture and prayer text follow the system font size with no limit.
  - Fixed controls (buttons, tabs, chips) cap with `maxFontSizeMultiplier={1.4}`.
  - The in-app large-text switch from onboarding sits on top of the system setting.
- **Typographic details:**
  - Use curly quotation marks (“ ”), not straight ones.
  - Typeset verse references consistently, for example "சங்கீதம் 46:1".
  - No fake bold.
  - No all-caps in English UI text.

## 4. Visual craft

**What the data says**
- A teardown of Headspace's design (reconstructed by its author, not official specs) describes:
  - one style of rounded illustration;
  - no pure black or pure white;
  - shadows tinted with the brand colour rather than grey;
  - a Home screen with one primary recommendation and a single-tap start;
  - content one or two taps away.
- Reviewers call Glorify's interface the most polished in the Christian app category. Its onboarding ends with a "plant a new seed" animation.
- A teardown of Haven credits its warm palettes, impressionistic religious artwork, and smooth transitions and loading states for its premium feel.

**Proposals**
- **The palette already avoids pure black and white** (paper `#fff9f4`, ink `#2b2230`). Keep any shadows tinted (warm plum at low opacity), never grey.
- **Protect Home from clutter.** Keep one primary action ("Begin" on today's plan day), with everything else secondary. Hold to that rule as features arrive.
- **Choose one illustration style** (warm line art in the palette) and use it everywhere, from empty states to plan covers. Avoid stock photos of people.
  - The lamp (kuthuvilakku) motif already works.
  - Ask the advisor before using kolam patterns. Some Tamil Christians treat kolam as cultural, others as tied to Hindu practice.
  - Don't show Jesus's face. It's sensitive across denominations, and inconsistent AI-generated faces look cheap.
- **Make the launch seamless.**
  - The splash screen uses the same paper colour and wordmark as Home.
  - Hide the splash only once Home's first frame has rendered from local data. No white flash.
  - At night, the app opens straight into dark mode.
- **App icon:** a single lamp shape on plum. Test it at 48 px and on light and dark home screens.
- **Liquid Glass tabs on iOS** (native tabs; alpha since SDK 54, with the final import path in SDK 58) are a nice touch for iPhone users. Adopt them after the SDK upgrade, as low priority, since most users are on Android.

## 5. Motion and touch (decided 9 Dec, summarised here)

- **Rules:** calm curves, about five signature moments, no motion on the help sheet, and a fallback for Reduce Motion. Vibration is off by default and can be turned on in Me.
- **Longer durations at thresholds.** The Headspace teardown describes longer durations than standard apps: around 500 ms for page changes, 800 ms for entering a meditation and 1000 ms for completion. Arokia keeps everyday UI quick (150–260 ms) but slows down at the threshold: entering a session fades in over about 600 ms, and completing a day lights the lamp over about 600 ms.
- **Arokia's reveal moment is the Path screen,** the counterpart to Glorify's seed animation.

## 6. Perceived speed and reliability

- **No spinner on the main path.** Home, the session and the Bible all render from SQLite and the local cache straight away, and sync runs quietly in the background.
- **Download tomorrow's session ahead of time** on Wi-Fi or while charging, so it plays instantly. Hallow offers offline downloads; Arokia should do this without being asked.
- **Optimistic updates:** adding a prayer, marking a day complete or saving a verse shows up straight away, and only reverts, with a calm message, if the write fails.
- **Skeleton screens only for network content,** such as sermons and the Explore catalogue.
- **Write errors in plain, calm Tamil.** No "Error:" prefix, no raw codes, and always say the next step.
- **Watch Play's core vitals (crashes and ANRs) as closely as any feature.** They affect how often Play shows Arokia to people.

## 7. Surfaces beyond the app (post-MVP)

- **iOS widgets:** `expo-widgets` became stable in SDK 56, with no Swift required. A home or lock-screen widget showing today's verse and plan day would keep Arokia present without a single notification. This needs the SDK upgrade.
- **Android widgets** appear in the next SDK's docs, so wait for that.
- **Live Activities** add little for Arokia; the lock-screen player already covers an active session.

## 8. Restraint as premium

- **Hallow's weak spots,** according to reviews: a constant push toward the paid tier and a catalogue that feels sprawling.
- **Headspace's paywall** keeps "Maybe later" clearly visible, and its copy invites rather than pressures, with no countdown timers.
- **Arokia's version:**
  - no streak guilt;
  - no red badges;
  - notifications only for reminders the user set themselves;
  - donation asks that are quiet and rare (see the business decisions);
  - privacy stated plainly ("nothing leaves your phone").

---

## Priorities

**MVP (cheap, high impact)**
1. Audio mastering pipeline (-16 LUFS, -1.5 dBTP), crossfades and the end-of-silence chime.
2. Lock-screen player metadata and artwork.
3. Tamil type tokens, the clipping test and font-scale rules.
4. Reference phone, performance budgets and size budget in CI.
5. Seamless splash-to-Home launch, and dark mode at night.
6. Downloading the next session ahead of time; no spinners on the main path.
7. The motion signature moments (already decided).

**Soon after**
- An original background track with a "None" option, using whichever of Option A or B passes the Android tests.
- The SDK upgrade, which unlocks widgets and native tabs.

**Later**
- A full custom illustration set.
- iOS widgets, then Android widgets.
- Liquid Glass tabs on iOS.
- A second background track.

## Open questions

1. Background track: which instrument and feel, and commission or license?
2. Kolam motif: needs a ruling from the advisor or PM.
3. Which phone is the reference device?
4. When to upgrade the SDK: before v2 work starts (recommended) or after MVP?

## Sources

- IDC, India smartphone shipments Q2 2026: https://www.idc.com/?p=118572
- Google Play, "Shrinking APKs, growing installs": https://medium.com/googleplaydev/shrinking-apks-growing-installs-5d3fcba23ce2
- Android developers, measuring performance: https://developer.android.com/studio/profile/measuring-performance
- Sentry, mobile vitals (Play Console start-up warnings): https://docs.sentry.io/product/insights/mobile/mobile-vitals/
- Google Play, Android vitals: https://support.google.com/googleplay/android-developer/answer/9844486
- Auphonic, loudness targets for mobile audio: https://auphonic.com/blog/2013/01/07/loudness-targets-mobile-audio-podcasts-radio-tv/
- ElevenLabs API docs (output formats): https://api.elevenlabs.io/docs
- Hallow help centre, background music: https://help.hallow.com/en/articles/3207898-how-do-i-turn-on-off-and-change-the-background-music
- Hallow App Store listing: https://apple.co/3aztBuP
- Learn of Christ reviews, Hallow and Glorify: https://learnofchrist.com/resources/hallow and https://learnofchrist.com/resources/glorify
- Screens Design teardowns of Hallow, Glorify and Haven: https://screensdesign.com/showcase/hallow-prayer-meditation, https://screensdesign.com/showcase/glorify-devotional-prayer and https://screensdesign.com/showcase/haven-bible-chat
- Blake Crosley, "Headspace: Designing for Calm": https://blakecrosley.com/guides/design/headspace
- InVision, "Calm, the anti-app": https://invisionapp.com/inside-design/calm-design-technique-ui
- Particle Design, mindful product design: https://medium.com/particle-matter/4-critical-elements-in-mindful-product-design-56dc47754092
- Tamil font pairings: https://madegooddesigns.com/?p=193047; FontTamil: https://fonttamil.com/blog/10-best-free-tamil-google-fonts.html
- React Native PR #46362 (non-Latin text truncation): https://github.com/facebook/react-native/pull/46362
- Android Developers, font padding: https://medium.com/androiddevelopers/fixing-font-padding-in-compose-text-768cd232425b
- Apple Design Awards 2026: https://www.apple.com/newsroom/2026/06/apple-reveals-winners-of-the-2026-apple-design-awards/
- Expo, widgets stable in SDK 56: https://expo.dev/blog/ios-widgets-and-live-activities-in-expo
- Expo SDK 54 changelog (glass effect): https://expo.dev/changelog/sdk-54; native tabs: https://docs.expo.dev/router/advanced/native-tabs/
- React Native performance guide 2026 (FlashList figures, third-party): https://reactnativerelay.com/article/ultimate-guide-react-native-performance-optimization-2026
