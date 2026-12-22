# Ribbit Reading App — TODO

## Urgent / P0
- [x] **Licensing: swap `ribbit-wordlists.js` → CEFR-J (2026-07-17, commit `1c57ff6`).** OUP/CUP
  attribution replaced with CEFR-J v1.5 (Tono, TUFS — CC BY 4.0, A1–B2) + Octanove v1.0
  (CC BY-SA 4.0, C1). Word counts: A2=1221, B1=2099, B2=2427, C1=921, non-overlapping. LIVE.

- [ ] **DEV: all stories are unlocked on purpose (2026-09-07).** While developing, Kyle asked to open
  every story. `destLocked()` and `subLevelAvailable()` in `ribbit-reading-app-v3.html` are hard-wired to
  return unlocked (search `DEV: all stories unlocked`). **Do not "fix" this as a bug** — it is intentional
  until the pathway system (below) replaces it. When you build the pathway system, remove these two
  overrides as part of that work.

- [ ] **image-pipeline: 6 in-flight reroll images are now UNWANTED — do not blindly ingest them (2026-09-07).**
  An automated QC pass flagged 10 p1-batch scenes and submitted rerolls for all 10 before Kyle reviewed them
  himself. Kyle overturned 6 of the 10 rejections (the originals were fine) and those 6 scenes were restored
  and shipped in commit `aebed88`. But their rerolls were already submitted and can't be recalled — when
  `collect-batch.js` next picks up jobs `p1`, `p2`, and `p4`, these specific keys are unwanted extras that
  would silently overwrite the now-shipped, Kyle-approved images if ingested: `l3.1s2_2`, `l3.1s2_3`,
  `l3.1s3_4`, `l3.1s5_3` (from job `p1`), `l3.2s3_4` (from job `p2`, alongside the still-wanted `l3.2s4_1`),
  and `l3.4s2_5` (from job `p4`). When those jobs land in `drop/_inbox/`, delete those 6 specific files
  before running `ingest.js` rather than let them sweep into `drop/<storyId>/` and overwrite the current
  source jpgs. (The other 4 rejected scenes from that same QC pass — `l3.2s4_1`, `l3.3s5_3`, `l3.5s5_1`,
  `l3.5s5_2` — are genuinely still wanted; ingest those normally.)

## ribbitpond.com consolidation (supervised, 2026-10-08)
The app is being served at **https://ribbitpond.com/read/** through the webstore (a Vercel rewrite of
this GitHub Pages site), and the webstore subscription unlocks it. This work is done in supervised
sessions with Kyle, phase by phase. **The routine doesn't build these items.** Details:
`ribbit-monetisation-handoff.md` → "S-series status".
- [x] Phase 2 (2026-10-08): routines and briefs updated; share links, share-card footers and pricing CTAs
  point to ribbitpond.com/read; meta/OG tags added (branch `chore/ribbitpond-links`, merge after the
  rewrite is live).
- [ ] Phase 3: webstore rewrite `/read/` → this Pages site (webstore repo).
- [x] Phase 4 (2026-10-08, branch `feat/webstore-subscription`): `isSubscribed()` makes one call to `/api/me` on load (in-memory cache, fails safe to free);
  a gentle "Log in / Subscribe" prompt (en + ja) shown only on locked content, linking to the webstore's
  `/login` and back to `/read/`.
- [ ] **NEXT · S5 · Server-side story split.** Today every story ships in `ribbit-stories.js`, so the gate is
  client-side only (DevTools can bypass it). Plan: keep Level 1 + Tokyo in the public bundle and serve Levels 2–6
  and the other destinations from a webstore endpoint that checks the session (same check as `/api/me`). Supervised.
- Note (Phase 4): the gates live in `openLibraryLevel`, `openDestination`, `startReadingDirect` and
  `startReadingFromModal` (`canStartStory`). Gamification is never gated. `rbt_dev_sub` no longer exists; to test as a
  subscriber, log in on ribbitpond.com with a subscribed account.
- [ ] Phase 6: "We've moved" banner on the old github.io address only, using `exportProgress` /
  `importProgress` on Profile.
- [x] **Pricing page (Kyle, 2026-10-08):** yen prices dropped. `ribbit-pricing.html` now shows the webstore
  subscription ($2.99/month or $28.99/year, 7-day trial) and links to ribbitpond.com/pricing. No separate app price.
- [x] **OOSH Attendance moved out (2026-10-08, PR #2 merged `427971c`; old address redirects).** New repo `ooshonline/oosh-attendance` (local folder
  `Projects/OOSH Attendance Tracker`, already committed), served at https://ooshonline.github.io/oosh-attendance/.
  Kyle creates the GitHub repo and turns on Pages; then branch `chore/move-oosh-attendance` (draft PR) swaps
  `oosh-attendance/` for a redirect. Phase 3 blocks `/read/oosh-attendance/` either way.
- [x] **Existing stories stay as they are (Kyle, 2026-10-08).** New copy and stories are American English; there's
  no conversion pass for the existing (mostly British-spelled) stories. Don't "fix" them.

## Consultant review — Phase 1 (2026-11-10)
Full action list: `docs/consultant-review-2026-11-10.md`. Phase 1 is committed on `master`
(`62ffe81`, `34a3453`, `e4b429d`) and browser-verified at 375/820/1280 px, light and night, but
**not yet deployed** (needs the cache-bust bump + push).
- [x] 1.1 Story covers use the first illustration everywhere a cover shows; no-art stories keep emoji.
- [x] 1.2 `images/thumbs/` (245 × 480px, ~37 KB). **Re-run `node image-pipeline/make-thumbs.js` after every
  image ingest** so new art gets a thumb (cards fall back to the full image if you forget).
- [x] 1.3 Reader art sits as a framed print on a blurred copy of itself (no more flat gradient bands).
- [x] 1.4 Portrait phones: long pages shrink the picture to a tappable banner. Also fixed: tapping a word
  on a long page no longer jumps the text back to the top.
- [ ] Next: Phase 2 (see the review doc's "Suggested order").

## Pending Kyle's decision (do NOT auto-ship)
- [x] **Redesigned icon set SHIPPED (2026-07-15, commit `c5f152e`).** All 41 registry icons inlined + live.
- [ ] **3 icons flagged for a Design tweak** (legible but weakest — optional polish): `status/streak-flame`
  (reads thin/leaf-like), `levels/stream` (flat green square, water too subtle), `levels/lily-pad`
  (faint at rail size). Get Design to punch these up, then re-inline + ship as a small follow-up.
- [ ] **Use `brand/mascot.svg` as the vector avatar?** The header/profile avatar is still the raster
  `ribbit-avatar.png`; the new vector `assets/icons/brand/mascot.svg` could replace it (separate from the
  41-icon registry). Low priority.
- [ ] **Port the unshipped App 2 features?** `audio-speed controls` (old commit `d52df2e`) and the
  `gamification visuals` — XP rank card, streak-at-risk/milestone pills, goal-ring done state (old commit
  `9e3fb55`) — were built + browser-verified in the retired App 2 folder but never deployed, so they are
  **not** in this tree. Both are in the App 2 archive (`_Archive/ribbit-consolidation-backup-*`). Decide
  whether to port + ship.

## Idea Backlog (pillar-sorted) — added 2026-07-24

Five ideas per pillar for the `ribbit-app-update` routine to draw from. Each is scoped to be
**buildable and browser-verifiable in one ~1-hour run**. Rules still apply: real data only, both
`UI_STRINGS.en` **and** `.ja`, extend existing state/CSS tokens, one change per session. Tick items
off here as they ship, and add the commit hash.

> **Pillar rotation updated 2026-08-21 — there are now SEVEN pillars.**
> `Functionality → UI → UX → Content → Gamification → Monetisation → Bug Fixes / Implementation Check`,
> then repeat.
> Monetisation's backlog is the M-series below. Two extra rules apply to that pillar only: **never gate
> gamification** and **never commit a secret** — both are spelled out in the Monetisation section. The
> routine takes **M-series items only**; the S-series in `ribbit-monetisation-handoff.md` requires Kyle
> present and must never run unattended. (2026-10-08: the S-series is approved and is being delivered
> as the ribbitpond.com consolidation; subscriber status comes from the webstore's `/api/me`. See the
> consolidation block at the top.)
> **Bug Fixes / Implementation Check** is the new seventh pillar (added 2026-08-21); its backlog is the
> B-series below. It is an audit-and-fix sweep, not a feature build — the B-series is a checklist of
> failure classes to hunt through. Reproduce a defect in the browser before fixing it, re-check the
> golden path for regressions after, and never dress a redesign up as a "fix."

### Functionality — ideas
- [x] **F1 · Spaced repetition for flashcards (Leitner) — DEPLOYED LIVE (2026-08-28, commit `2882587`).** `BOX_INTERVALS` (1d/3d/7d/21d), `state.cardBox` (word-level, `rbt_cardbox`), `isCardDue()`, `dueCardsCount()`, `promoteCard()`. `answerCard()` calls `promoteCard()`. `startStudyAll()` sorts due cards first. Home flashcard tile shows "N words due for review" / "N語の復習タイム" when N > 0.
- [x] **F2 · Library search — SHIPPED (2026-08-02, commit `37e58de`).** Search field at library root
  matches story `title`, `blurb`, and `genre` across all 300+ stories. Results render as standard
  story cards with level-coloured badge showing which level they're from. Query ≥2 chars activates
  results; clearing restores the level grid. Empty-state message when nothing matches. Both en + ja.
  LIVE (v=20260802).
- [x] **F3 · Continuous read-aloud — SHIPPED (2026-08-06, commit `4064b27`).** "Auto" pill toggle in
  reader audio strip. `speakPage()` helper auto-advances pages on utterance end when `state.autoPlay`
  is on; stops cleanly on last page. `prevPage()` now cancels TTS. `rbt_autoplay` persisted.
  En "Auto" / ja "自動". LIVE (v=20260807).
- [x] **F4 · Word highlighting synced to the voice — SHIPPED (2026-08-17, commit `f29204a`).** `makeWordTappable`
  adds `data-char="N"` to every word span; `_litWord(charIdx)` highlights matching span with `.word-lit`
  (rgba(186,218,85,.45) brand-green pill); `speakPage()` hooks `utter.onboundary` — fires in Chrome/Firefox,
  silent no-op on iOS Safari. Pairs with F3. LIVE (v=20260817).
- [x] **F5 · Progress backup / restore — SHIPPED (2026-07-27, commit `2fca1e8`).** Profile →
  "Save Progress" downloads all `rbt_*` localStorage keys as `ribbit-progress-YYYYMMDD.json`;
  "Restore Progress" reads the file back, validates it, confirms, applies, reloads. Both en+ja.
  LIVE (v=20260727).

**F1–F5 all shipped. Replenishment ideas (F6–F9):**
- [x] **F6 · World Journey destination culture sections — SHIPPED (2026-09-28, commit `1c876b8`).** The existing destination screen now shows 'DID YOU KNOW? / しってた？' (3 C5 facts, English + small JA gloss in ja mode) and 'CULTURE WORDS / 文化のことば' (6 words: 🔊 hear, ＋/✓ save/remove to Flash Cards with undo) above the story list. JA glosses for all 78 culture words added (`9698c97`). LIVE (build 20260928b).
- [x] **F7 · "Read Later" bookmark — SHIPPED (2026-09-17, commit `357c7f9`).** 🔖 button on story modal; `state.readLater[]` persisted `rbt_readlater`; "READ LATER / あとで読む" section at top of Library when non-empty. En + ja. LIVE.
- [x] **F8 · Daily story recommendation — SHIPPED (2026-09-08, commit `9fe4bcb`).** `dailyRecommendation()` + `renderDailyPick()` card on Home between goal ring and Quick Links. Day-seeded determinism; falls back to next level. "TODAY'S PICK" / "今日のおすすめ". LIVE.
- [x] **F9 · Sentence tap-to-replay — SHIPPED (2026-10-07, commit `d6212d8`).** Tap any non-vocab word → its sentence is re-read with a sentence + word highlight; vocab words keep their popup. LIVE (build 20261007). ~~Original spec:~~ In the reader, tapping a sentence (not just a word) re-reads that sentence aloud at reading speed. Helps pronunciation and self-correction. Wire to the existing `speakText()` call with the sentence string extracted from the tapped element's closest paragraph. No UI chrome needed — just a subtle ripple on tap and TTS. En + ja (Japanese voice uses same mechanism).
- [ ] **F10 · "Read Later" count badge.** Small number badge on the Library bottom-nav tab showing how many stories are bookmarked (hidden when 0). Keeps the Read Later list top-of-mind without requiring navigation. Pairs with F7.
- [x] **F11 · Reader tap-hint coach-mark — SHIPPED (2026-12-09, commit `b3ad4f8`).** Bubble above the reader text, dismissed by tapping it or any sentence; `state.seenSentenceHint` / `rbt_hint_sentence`. LIVE (build 20261209). ~~Original spec:~~ First time a learner opens the reader, show a one-off bubble over the text: "Tap a sentence to hear it again" / 「文をタップすると、もう一度きけるよ」. Dismiss on tap; persist a `rbt_hint_sentence` flag. Makes F9 discoverable for young readers.
- [x] **F12 · Flashcard example sentence — SHIPPED (2026-11-27, commit `7303985`).** Card back shows the story sentence (word bolded, 🔊); cards remember `src`; ≤100-char sentences only. LIVE (build 20261127). ~~Original spec:~~ On the flashcard back, show the sentence from the source story where the word appeared (reuse `sentenceAt()` on the story paragraph containing the word) with a 🔊 button. Context makes the word stick; data is already there.
- [ ] **F13 · Flashcard "due today" filter chip.** On the Flashcards screen, a chip that studies only the cards `isCardDue()` says are due (count from `dueCardsCount()`), so a learner can clear their review pile in one go. Real data only; hidden when 0 due.
- [ ] **F14 · Reader "replay last page" on the quiz.** In the quiz topbar, a small 🔊 that re-reads the story's last page (reuse `speakText()` on `story.paragraphs[last]`). Helps weaker readers who answer by ear. En + ja labels.

### UI — ideas
- [x] **U1 · Night theme — commit `0c7204a`, LOCAL ONLY (2026-08-31, pending Kyle verify + push).** Dark token block under `@media prefers-color-scheme:dark` + `[data-theme="dark"]`. Palette: #14231a bg, #1e3325 card, #dde8e1 text, #7a9e8a muted, #94c4b0 navy, #2d4a38 border. `applyTheme()` / `toggleTheme()` in script; `state.theme` → `rbt_theme`. Profile APPEARANCE / がめんのせってい section with 🌙/☀️ toggle. Icons use currentColor — auto-tint. JS clean, 18 identifiers.
- [x] **U2 · Reader comfort controls — SHIPPED (2026-08-18, commit `76192e6`).** Aa button in reader header toggles comfort bar with A−/A/A+ font stepper (×0.85/×1.0/×1.2 on `readerTypeScale()` output, `rbt_font_step`) and Easy Read toggle (line-height 1.6→2.2, letter-spacing +0.03em, word-spacing +0.12em, `rbt_easy_read`). Both en+ja. Line-focus tint skipped (complex, low ESL value vs. spacing gains). LIVE (v=20260818).
- [x] **U3 · Progress rings on cards — SHIPPED (2026-08-07, commits `01fff96`+`8b39e79`).** `progressRing(done,total,sz,stroke,track)` SVG donut helper. Level cards: 28px white ring in cover top-right; removes the old bar, sub-level text, and 10-dot row. Destination cards: 22px ring + X/Y fraction replaces plain text. 3 new CSS classes. LIVE (v=20260807d).
- [x] **U4 · Mascot empty states — SHIPPED (2026-08-03, commit `f32b623`).** Flashcards (no words
  saved), Profile recent-badges (0 earned), and World (0 stamps) now show the brand mascot + bilingual
  copy + "Start reading →" CTA. `mascot(px)` helper added. 5 new UI_STRINGS keys en+ja. LIVE (v=20260803).
- [x] **U5 · Reader page transition — SHIPPED (2026-07-27, commit `bfb8e8b`).** `.reader-page-text`
  now slides in from the right on Next and from the left on Prev (translateX ±22px + fade, .2s).
  `state.pageDir` transient flag; disabled under `prefers-reduced-motion`. LIVE.
- [x] **U6 · Badge-unlock animation fix — SHIPPED (2026-09-09, commit `4f246b0`).** After the Lottie animation plays, `showBadgeIcon()` replaces the green-disc last-frame with the actual badge SVG. `complete` event + 1500ms `setTimeout` fallback. `.ico` guard prevents double-write. LIVE.
- [x] **U7 · Story-card genre texture covers — SHIPPED (2026-09-29, commit `647b229`).** `genreCoverStyle(story,g1,g2)` layers a faint white-alpha CSS pattern per genre over the existing genre gradient (`COVER_TEXTURES`: grid=School, rings=Science/Music, dots=Animals/Art/Play/Daily Life, stripes=Adventure/Travel, lanes=Sport, gingham=Food, hatch=History/Culture, waves=Nature/Outdoors, glow=Family/Friendship/Community + fallback). `genreKey()` shared with `storyGradient()` (also guards genre-less stories). `--cover-dim` token dims covers in night theme. Library, search and Read Later cards. LIVE (v=20260929).
- [x] **U9 · Journey story covers get the same texture treatment — SHIPPED (2026-10-09, commit `803381c`).** `.jstory-cover` now uses `genreCoverStyle()` (old teal as fallback). `genreKey()` also falls back to a later known part of compound genres ("Place / History" → History), so 49/52 journey stories get a genre texture. Also fixed `.jstory-card` being hard-coded white (titles were invisible in night theme). LIVE (v=20261009).
- [ ] **U11 · Genre colours for journey-only genres.** "Festivals / Tradition", "Place / Urban Life" and "Place / Working Life" still fall back to plain teal. Add `Festivals`/`Place` to `GENRE_CARD_GRADIENTS` + `GENRE_TEXTURE` (reuse an existing colour family) if Kyle wants every cover distinct.
- [x] **U10 · Night-theme sweep of the other full-bleed celebrations — SHIPPED (2026-11-30, commit `90a200a`).** Sub-level, level-champion, placement and story-complete screens tokenised (`--celeb-glow-green/-gold`, `--celeb-fade`, `--splash-bg` + existing `--card`/`--border`/`--quiz-bg`). Light theme unchanged. LIVE (v=20261130).
- [x] **U12 · Level-champion "LEVEL COMPLETE" label contrast — SHIPPED (2026-12-15, commit `3d2e4d1`).** New `--lc-label-ink` token: #b86e00 in light (~4.9:1), #f9ad3b at night. LIVE (v=20261215). Original note: `.lc-celeb-label` is #f9ad3b on a near-white gradient in light theme (~2:1). Use a darker ink of the same orange family (e.g. #b86e00) in light; keep #f9ad3b at night.
- [x] **U13 · Placement option selected state — SHIPPED (2026-12-15, commit `3d2e4d1`).** At night the 2px green border already read clearly; the chosen option is now a `.place-option-chosen` class and its letter badge fills green (#151515 letter) in both themes. Still no right/wrong colour. LIVE (v=20261215). Original note: Chosen option uses `--primary-light` (rgba .2 at night); check it reads clearly against `--card` and strengthen the border if not.
- [ ] **U14 · Night-theme pass on the placement result card.** `.place-chip-on` uses level colours with #151515 text; check each level chip reads at night and in light (contrast ≥4.5:1), fix any that fail.
- [ ] **U15 · Quiz option letter badge contrast.** Check the A–D badges on quiz options (unanswered, correct, wrong) in both themes at 375; strengthen any below 3:1 against their option card.
- [x] **U8 · Animated XP counter on Profile — SHIPPED (2026-09-18, commit `ef6641a`).** Count-up from 0 → state.xp over 600ms (ease-out cubic) on Profile navigation. Pulse animation (xpLand / scale 1.15) on landing. Respects prefers-reduced-motion. `#xp-counter-val` id on the XP stat card; `runProfileAnims()` function called from render(). LIVE.

### UX — ideas
- [x] **X1 · First-run coach tour — SHIPPED (2026-08-04, commit `d96d000`).** 3-slide modal overlay
  shown once on first home visit: tap-a-word, audio pill, quests. `state.seenTour` / `rbt_tour`
  persists dismissal. Skip + backdrop also dismiss. Only shows on home screen. Both en + ja. LIVE.
- [x] **X2 · Full keyboard / Chromebook control — SHIPPED (2026-07-29, commit `1cb312a`).** Single
  `document.keydown` listener: ←/→ (and ↑/↓) for reader pages; 1–4 to select quiz answer, Enter/Space
  to advance; Space/Enter to flip flashcard, ←/→ to mark known/practiceMore when flipped; Esc closes
  word popup first then story modal. Input-focus guard prevents stealing keystrokes from text fields.
  All 8 test cases verified; golden path clean; zero console errors; LIVE (v=20260729).
- [x] **X3 · Undo instead of instant loss — SHIPPED (2026-08-10, commits `35a635c`+`380c745`).** `removeWordFromDeck()` buffers the deletion for 5s in `_deletedWord`. `_showUndoToast()` shows a pill toast with tappable Undo button; `undoWordDelete()` restores the word. 3 new UI_STRINGS keys en+ja. LIVE (v=20260810).
- [x] **X4 · "Words you tapped" recap — SHIPPED (2026-08-21, commit `281cc83`).** `_sessionTappedWords[]` tracks popup-opened words per session (cleared on story start). Celebration screen shows a card with word pills + "Save all to my deck (N)" button; pills turn green after saving; "All saved ✓" replaces the button when done. `saveAllTappedWords()` batches the save. 4 new UI_STRINGS keys en+ja. Verified en+ja, 375px, zero console errors. LIVE (v=20260821).
- [x] **X5 · Peek at the story during the quiz — SHIPPED (2026-09-01, commit `4ed2655`).** "📖 Look Again" / "📖 もう一度読む" button between the illustration and the question; tapping opens a `.spk-overlay` showing all story paragraphs as scrollable numbered page cards; × closes it and returns to the quiz; `state.showStoryPeek` (transient); auto-clears on question advance or exit. 4 new UI_STRINGS keys, 11 new CSS classes. LIVE (v=20260901).

**X1–X8 all shipped. Replenishment ideas (X9–X11):**
- [x] **X6 · "Read aloud" on the celebration screen.** ✅ Already shipped as part of X8 build — `renderTalkPrompt()` has had a `celeb-talk-say` speaker button calling `speakText(p.en, 0.85)` since the X8 session. Noted 2026-09-21.
- [x] **X7 · Smooth story-end transition. ✅ 2026-09-21 `5763906`.** `renderStoryComplete()` — full-bleed navy screen with 🌟 + "Story complete! / お話おわり！", 400ms scale-in animation, auto-advances to celebration after 900ms. `story-complete` added to FULLBLEED_SCREENS + navigate() preserve lists. 2 UI_STRINGS en+ja. LIVE (commit `5763906`).
- [x] **X8 · Vocabulary recap before the quiz.** ✅ 2026-09-10 `c76ca93` — 3s auto-dismiss + tap to skip; en+ja strings; keyboard Enter/Space support. Activates when story.vocab[] is defined. First story with vocab: l3.2s6 (The Night Sky, `2bf908e`).
- [x] **X9 · Progress celebrations at reading milestones. ✅ 2026-09-30 `727de34`.** `checkStoryMilestone()` in `finishStory()` (first completions only): toast + 15 XP at the 1st/10th/25th/50th/100th story, mentions the streak when >1 day. New `showToastWhenFree()` waits for the toast slot, so quest/XP toasts are no longer cut short (XP milestone toasts use it too). en+ja. LIVE (build 20260930).
  - _Original spec:_ Show a small toast when the learner completes their 1st, 10th, 25th, 50th, 100th story — bilingual, mentions their streak or level, adds +XP. Pairs well with the existing XP milestone toasts.
- [ ] **X16 · Show the sub-level's story count on the library path nodes.** e.g. a small "3/10" under each node from real `state.progress`, so learners see how far through each sub-level they are without opening it.
- [ ] **X17 · Remember the last library level/sub-level.** Re-opening the Library tab returns to where the learner was browsing (transient state already exists; persist under an `rbt_` key).
- [ ] **X10 · "Hint" button on hard quiz questions.** A single-use hint per question (costs 0 XP, just reveals a relevant line from the story). Only available on quiz questions marked as inference — reduces friction for learners who get stuck without giving away the answer.
- [x] **X12 · Toast queue for all celebration toasts — SHIPPED (2026-10-12, commit `dc661fe`).** `showToastWhenFree()` is now a real FIFO queue (`_toastQueue` + `_pumpToastQueue()`, 2.4s per toast, waits for any tap-feedback/undo toast to clear). Quest, all-quests, streak, vocab, login-bonus and stamp toasts all route through it; tap feedback still uses `showToast()` directly. LIVE (v=20261012).
- [x] **X14 · Toast queue: drop stale toasts on screen change into the reader/quiz. ✅ 2026-12-01 `2da9d39`.** Queued celebration toasts now pause (not drop) while on `reader`/`quiz` and play once the learner leaves; opening a story from anywhere else clears leftovers (`clearStaleToasts()`), reader → quiz keeps them. Tap-feedback `showToast()` is unaffected. LIVE (build 20261201). _Original spec:_ With every celebration queued, a long run (6 toasts ≈ 15s) can still be playing when the learner opens the next story. Consider clearing the queue (or pausing it) on entering `reader`/`quiz`, so toasts never sit over story text.
- [x] **X15 · One-off coach-mark for sentence tap-to-replay (F9). ✅ Already shipped as F11** (2026-12-09, `b3ad4f8`). Noted 2026-12-22. First time a learner opens the reader after F9, show a single small hint ("Tap any word to hear the sentence"), dismissed for good once seen. en+ja.
- [x] **X13 · Sub-level path shows padlocks while dev-unlock is on. ✅ 2026-12-22 `d5755df`.** Library path and home journey track now draw an empty ring on open, not-started sub-levels; the padlock appears only when `subLevelAvailable()` says locked, so it will work unchanged once the pathway system removes the DEV override. LIVE (build 20261222). _Original spec:_ Library › Level 4 path draws lock icons on sub-levels 2–10 even though they're tappable (`subLevelAvailable()` DEV override). Confusing for testers; resolve with the pathway system or make the lock icon honour the override.
- [x] **X11 · Swipe gestures in the reader. ✅ Already shipped** — `readerSwipeStart/End` on `.reader-text-area` (60px threshold, ignores vertical scrolls) predates this backlog entry (commit `2f877f5`). Noted 2026-09-30.
  - _Original spec:_ Left swipe → next page, right swipe → previous page (supplements the existing arrow buttons). Touch-only; desktop unaffected. Use the existing `prevPage()`/`nextPage()` functions — just wire a touch handler.

### Content — ideas
- [~] **C1 · Quiz question variety.** L3.2 done 2026-09-14 (`d28a63d`). L3.3 done 2026-09-18 (`abef784`). L3.4 done 2026-09-22 (`693a5ee`): 5 replacements across l3.4s1–l3.4s5 (4 inference, 1 vocab-in-context). L3.5 done 2026-10-01 (`19e160c`): 8 replacements across l3.5s1–l3.5s5 (6 inference, 1 vocab-in-context, 1 sequencing). L3.6 done 2026-10-13 (`53b6971`): 11 replacements across l3.6s1–l3.6s5 (7 inference, 2 vocab-in-context, 2 sequencing; correct-answer positions varied). L3.7 done 2026-11-24 (`a513557`): 12 replacements across l3.7s1–l3.7s5 (7 inference, 3 vocab-in-context, 1 sequencing, 1 main idea). L3.8 done 2026-11-27 (`863f2fe`): 14 replacements across l3.8s1–s5 (6 inference, 4 vocab-in-context, 1 sequencing, 1 main idea, 2 cause/effect). L3.9 done 2026-12-01 (`6a091ed`): 13 replacements across l3.9s1–s5 (8 inference, 3 vocab-in-context, 2 sequencing). L3.10 done 2026-12-02 (`11f6443`): 16 replacements across l3.10s1–s5 (10 inference, 4 vocab-in-context, 2 sequencing). **Level 3 complete.** L2.1 done 2026-12-03 (`056f114`): 10 replacements across l2.1s1–s5 (6 inference, 3 vocab-in-context, 1 sequencing; kept at A2). L2.2 done 2026-12-08 (`9db0ad1`): 11 replacements across l2.2s1–s5 (6 inference, 3 vocab-in-context, 2 sequencing; kept at A2). L2.3 done 2026-12-15 (`f794192`): 16 replacements across l2.3s1–s5 (7 inference, 5 vocab-in-context, 2 sequencing, 2 reordered; kept at A2). Continue — next: L2.4, then L4 etc.
- [x] **C2 · After-reading talk prompt — ALL 6 LEVELS SHIPPED (355 total prompts).** L1: 2026-07-24 commit `e15f2f9`. L2: 2026-07-29 commit `43cc844`. L3: 2026-08-05 commit `dad0610`. L4: 2026-08-11 commit `90200c2`. L5: 2026-08-21 commit `bd562b1`. L6: 2026-08-31 commit `1039e44` (50 stories, l6.1s1–l6.10s5, both en+ja, LIVE v=20260901). Complete: L1(75)+L2(80)+L3(50)+L4(50)+L5(50)+L6(50)=355.
- [~] **C3 · Non-fiction fact files.** l3.1s6 "The Life of Bees" 2026-09-08. l3.7s6 "The Tidal Pool" 2026-09-22 (`693a5ee`). More non-fiction needed at Levels 2–4 to close the genre gap — continue in future content subpillar runs.
- [x] **l4.1s6 tappable words — DONE 2026-10-01 (`19e160c`).** Added the missing `vocabulary` object (7 words) + 5 JA glosses.
- [x] **C6 · Missing `vocabulary` objects — SHIPPED (2026-10-02, commit `132a2ff`).** Full audit of STORIES: only l3.2s6, l3.3s6, l3.6s6, l3.7s6 had none. Added 34 entries (keyed to the inflected form in the text) + 22 JA glosses. LIVE (build 20261002b).
- [ ] **C4 · Decodable phonics set at Level 1.** Absolute beginners currently get sight-word exposure,
  not systematic decoding. Add short-vowel word-family stories (-at, -ig, -op, -en, -ug) so a child
  can actually sound them out.
- [x] **C5 · World Journey culture data — SHIPPED 2026-09-02 (commit `d178bbb`).** Added `facts` (3 items, en + ja) and `vocab` (6 words) to all 13 DESTINATIONS entries. Data feeds the F6 destination-detail screen whenever that ships.

### Monetisation — ideas (added 2026-08-04)

Full spec for each item: `ribbit-monetisation-handoff.md`. Strategy: `ribbit-monetisation-plan.md`.
**Two extra rules apply to this pillar only:** never gate gamification (XP, badges, streaks, quests,
star ratings, flashcards, placement test stay free at every level, forever), and never commit a secret.
**M-series only** is safe for an unattended routine — the S-series in the handoff spec needs Kyle present.

- [ ] **M1 · Eiken dual-labelling.** Add an `eiken` field to `LEVELS` (~line 730); render Eiken-first in
  the ja UI, CEFR-first in en. Three render sites: `lvl-cefr-badge` (~2114), `sublevel-header-meta`
  (~2184), `place-result-meta` (~2452). `cefr` field stays untouched — additive only. Wording must be
  「英検◯級の読解レベル相当」, never 「対策」. Levels 5–6 carry no grade claim. **Kyle to sign off on the
  proposed level→grade table in the handoff spec before building.**
- [x] **M2 · Entitlement stub + gate helpers — SHIPPED (2026-08-14, commit `fbb8ab5`).** `isSubscribed()` (dev flag `rbt_dev_sub='1'`), `canAccessLevel(id)` (L1 free; 2–6 need sub or allowance), `canAccessDestination(id)` (Tokyo free; others need sub or allowance), `weeklyFreeRemaining()` (3 − storyIds in current week), `recordFreeStoryUse(storyId)` (called in `finishStory()`, idempotent). `state.wkFree` persisted as `rbt_wkfree`; auto-resets at week boundary using `thisWeekKey()`. No gamification path calls a gate. No user-visible change. LIVE (v=20260814).
- [ ] **M3 · Upgrade screen.** *(2026-10-08: delivered by consolidation Phase 4 as the "Log in / Subscribe" prompt. Routine: skip.)* Shown *only* on tapping locked content. Never an interstitial, never
  mid-story, never on home, never timed. Lists what's included + both prices + an easy, honest dismiss.
  No countdown, no "limited offer", no guilt copy. Blocked on M2; best built after S2/S3 exist.
- [x] **M4 · Locked-state affordances — COMMITTED, pending browser verify + deploy (2026-08-25, commit `dbeb77e`).** `lib-free-pill` notice above level grid shows real `weeklyFreeRemaining()` count (blue pill) or exhausted state (red pill), hidden for subscribers. Level cards L2–L6: when quota=0 and not subscribed, card gets `.locked` class (opacity .75) + lock badge replaces ring badge + `lvl-locked-text` "Locked/ロック中" in body. Level 1 always accessible; all levels open while freeRem>0. 4 new UI_STRINGS keys en+ja. No behaviour change on tap (M3 adds upgrade screen). **Kyle: verify in browser then push (3 commits pending: `91135d7`, `e22d140`, `dbeb77e`).**
- [x] **M5 · Pricing page (Japanese-first) — SHIPPED (2026-09-04, commit `ba30faa`).** `ribbit-pricing.html`: standalone page, Japanese-primary; 6-level Eiken ladder, free-vs-paid compare table, ¥850/month + ¥6,800/year pricing cards, 6-item FAQ. CTA → live app. No fake data. Mobile-first, 375px clean. LIVE.
- [x] **M6 · Analytics instrumentation — SHIPPED (2026-09-15, commit `bead38c`).** `trackEvent(name,props)` wrapper around `window.va`; no-ops on GitHub Pages; activates on Vercel (S1). 4 events wired: placementCompleted, firstStoryCompleted, level1Completed, lockedContentTap. Upgrade/checkout events pending M3 + S-series. LIVE (build 20260915).
- [ ] **M7 · Onboarding email capture.** *(2026-10-08: no longer blocked on a separate S1; it would need a webstore endpoint, so it's still Kyle's call. Routine: skip.)* After the placement test result is shown (not before, not as a modal), display an optional email field: "Get a weekly reading report for your child (optional)". Sends to a Mailchimp/Resend list. No consent dark patterns; skip button prominent. No child email, parent only. Blocked on S1 (needs a serverless endpoint). Flag for Kyle.
- [x] **M8 · Parent report share card — SHIPPED (2026-09-24, commit `5bf9dbf`).** Canvas 360×480 card (frog, level badge, 4-stat grid: stories, streak, words, XP). `shareProgress()`: native share w/ image (mobile), text-only fallback, PNG download (desktop). 'SHARE PROGRESS / がんばりをシェア' section on Profile (44px green button). LIVE (build 20260924).
- [x] **M9 · Streak milestone share prompt — SHIPPED (2026-10-05, commit `4861063`, build 20261005).** 7/30-day milestones set `state.streakShare` (`rbt_sshare`) → optional Home card (Share / Not now), `generateShareCard('streak')` variant (big 🔥 + count). Hidden if the streak breaks. Original spec: When a learner hits a 7-day or 30-day streak milestone, show an optional prompt: "Share your streak!" — reuses `generateShareCard()` from M8 but draws a streak-focused variant (flame emoji, streak count prominent). Pure client-side; no new infrastructure. Good viral acquisition hook.
- [ ] **M10 · Level completion certificate.** When a learner completes all stories in a level, offer a downloadable canvas-rendered certificate: child's name input (optional), level name, date, Ribbit branding. `canvas.toDataURL()` → download. Pure client-side. Shareable trophy moment for parents.
- [ ] **M11 · Free-tier story counter on Home.** Small pill or text near the Home continue-card showing "X of 3 free stories used this week" for non-subscribed users — mild upsell awareness without interrupting the experience. Reuses `weeklyFreeRemaining()` from M2. 1–2 UI_STRINGS keys only.
- [x] **M12 · Badge-unlock share — SHIPPED (2026-11-24, commit `d1a5852`, build 20261124b).** Newly earned badge → optional Home card (Share / Not now); `generateShareCard('badge')` draws the badge art + name. `rbt_bshare` + `rbt_bsprompted` (seeded on first sync so old badges never prompt). Streak card wins if both are waiting.
- [ ] **M13 · Pricing-page link from Profile.** *(2026-10-08: on hold until Kyle decides the pricing page's prices; see the consolidation block.)* A quiet "Plans for families / ご家庭向けプラン" text link at the foot of Profile → `ribbit-pricing.html`. No banner, no badge, never on Home.
- [x] **M14 · Share any earned badge from Rewards — SHIPPED (2026-12-07, commit `cec0d51`, build 20261207).** (added 2026-11-24) The M12 card only offers the newest badge once. Add a small "Share" button inside an earned badge's tooltip on Rewards that calls `shareProgress('badge',{badge,img})`. No new strings beyond reusing `badgeShareBtn`.
- [ ] **M15 · Sub-level ceremony share.** (added 2026-11-24) The sub-level completion ceremony (`state.pendingSublevel`) gets an optional "Share" button that draws a `generateShareCard('sublevel')` variant (level colour, "Level 3 · Part 7 complete"). Real data only.
- [x] **B-muted · `var(--muted)` is undefined — FIXED 2026-11-25 (commit `f0e64f4`, DEPLOYED LIVE build 20261125).** The last 3 rules (`.daily-pick-label/-meta/-arrow`) now use `--text-muted`; `grep "var(--muted)"` = 0.
- [ ] **C7 · Review JA glosses for Levels 2–6.** **Level 2 DONE (2026-10-09, `bfda172`, 117 entries). Level 3 DONE (2026-10-13, `c5cfee7`, 135 rewritten + 10 added — 9 L3 keys like hive/nectar/estuary had no entry at all). Next: Level 4.** Level 1 had 97 wrong-sense machine translations (fixed 2026-10-06, `0592971`). Do one level per Content run, checking each gloss against the story's EN def. The table is keyed globally, so check every story that shares a key.
- [x] **B-recap-dark · Week-recap card ignores night theme — FIXED 2026-11-25 (commit `9435d03`, DEPLOYED LIVE build 20261125).** Tokenised: `--primary-light` tint over `--card`, `--border`, `--navy` title, `--text` pills, `--correct-text` for the primary pill + CTA. Verified light + night.
- [x] **B-quest-prune · Home crashed on Fridays — FIXED (2026-11-27, commit `ffa6b11`).** Quest-history pruning sorted date strings alphabetically and deleted today's entry. LIVE.
- [ ] **B-ja-premises · Wrong JA gloss.** (found 2026-11-27) `JA_TRANSLATIONS['premises']` = 敷地内, but l5.1s1 uses "premises" as the starting ideas of an argument (前提). Check other multi-sense words in the same file.
- [x] **B-recap-tap · Week-recap ✕ is a tiny tap target — FIXED 2026-12-08 (commit `01d6538`, DEPLOYED LIVE build 20261208).** Was 16×16px; now 44×44 via negative margins, card height unchanged.

### Gamification — ideas
- [ ] **G1 · Give XP a purpose.** XP accumulates and is never spent. Add a pond/avatar customisation
  shop — hats, lily pads, pond decorations — bought with XP, stored in `state.owned`/`state.equipped`,
  shown on the Home pond and the profile avatar. Cosmetic only, no real money, nothing gated behind it.
- [x] **G2 · Badge progress — SHIPPED (2026-07-25, commit `fefe1ce`).** `badgeProgress(b)` +
  thin progress bar + "X/Y" count on every locked badge with numeric criteria. Boolean-only
  badges (first-leap, skill-star, world-traveler) show no bar. Verified: 16 bars rendered
  (17 locked − 1 boolean = 16), all counts from live state. LIVE.
- [ ] **G3 · Personal bests in Profile.** Only the *current* streak is kept, so a 12-day run that
  breaks vanishes. Track `state.bestStreak` going forward and derive best week, most words saved in a
  week, and first-try perfect quizzes from `state.progress` timestamps.
- [x] **G4 · Weekly recap card — covered by G7 (2026-08-13).** See G7 above.
- [x] **G5 · Sub-level completion ceremony — SHIPPED (2026-07-30, commit `d4961d5`).** Full-screen
  ceremony fires between story celebration and library when the last story in a sub-level is finished
  for the first time: level icon, "Sub-level N Complete!", pond name, +50 XP bonus pill, and
  "Sub-level N+1 is now unlocked!" (if applicable). `state.celebratedSublevels` persisted as
  `rbt_celeb_sl` prevents re-trigger. Both en+ja, zero console errors, verified at 375px. LIVE.
- [x] **G6 · Personal bests in Profile — SHIPPED (2026-08-06, commit `74a6722`).** `state.bestStreak`
  persisted to `rbt_best_streak`; updated in `updateStreak()` on new highs. `bestWeekStories` derived
  on render from Mon-anchored week buckets of `state.progress`. Two new stat cards (🏆 Best Streak,
  📅 Best Week) added; desktop grid changed from 4→3 columns for a clean 2×3 layout. Both en + ja. LIVE.
- [x] **G7 · Weekly recap card — SHIPPED (2026-08-13, commits `747dcb7`+`81df533`).** Dismissible home
  card appears on first visit of a new week when learner had stories last week. Stories pill + streak
  pill (if streak > 0). `state.lastWeekRecap` / `rbt_wkrecap` tracks dismissal per week. Both en + ja.
  LIVE (v=20260813).
- [~] **G8 · "Level Champion" ceremony — COMMITTED, pending browser verify + deploy (2026-08-24, commit `91135d7`).** Gold-themed full-screen ceremony fires after the last sub-level ceremony: level icon + champion badge, +200 XP, next-level hint, confetti. `state.celebratedLevels[]` → `rbt_celeb_lv` prevents re-firing. **Kyle: verify in browser, then `git push origin master` after bumping `?v=20260824`.**
- [x] **G9 · Vocabulary milestone toasts — SHIPPED (2026-09-03, commit `35820e4`).** `VOCAB_MILESTONES=[10,25,50,100]` + `checkVocabMilestone(oldCount,newCount)` fires a toast + +20 XP when word count crosses a milestone in `addWordToDeck` or `saveAllTappedWords`. Both en + ja. LIVE (build 20260903).
- [x] **G10 · Daily reading goal picker — SHIPPED (2026-09-14, commits `ba6925a`).** Tapping the "あと N 話！" / "N more to go!" text below the home-dash goal ring opens a 3-button picker (1/2/3); active goal highlighted green. `toggleGoalPicker()` / `setGoal(n)` functions; `state.showGoalPicker` transient flag; `state.dailyGoal` + `rbt_goal` already existed. LIVE (build 20260914b).
- [ ] **G12 · Pathway system (upgraded progression) — replaces the current lock system.** Right now
  stories/destinations gate linearly via `subLevelAvailable()` (sub-level N needs N-1 done) and
  `destLocked()` (each World destination needs the previous one complete). Both are currently
  DEV-overridden to "always unlocked" (see the P0 note at the top of this file) — that override is
  temporary scaffolding, not the destination. Design and build a proper **pathway**: a visible,
  motivating progression map (branching or milestone-based rather than a strict single chain), with
  clear "you are here" / next-goal signposting, so learners see where they're going and why. This is a
  larger, multi-run effort — start with a design note (how paths branch, what unlocks what, how it maps
  onto levels + World Journey), get Kyle's sign-off on the model before building, then implement in
  slices. When it ships, delete the two `DEV: all stories unlocked` overrides and route gating through
  the pathway instead. Bigger than one run — scope carefully.
- [x] **G11 · "First try" perfect-quiz bonus — SHIPPED (2026-09-23, commit `145d1cb`).** Gold gradient chip "⭐ +10 XP First Try!" / "⭐ +10XP 一発正解！" on celebration screen when 100% on first completion. `state.firstTryPerfect[]` → `rbt_ftp`. Absent on replays. LIVE (build 20260923).
- [x] **G13 · Streak freeze — SHIPPED (2026-10-02, commit `dfbf4a3`).** A 🛡️ is earned each time the streak hits a multiple of 7 (max 2 held); a single missed day spends one instead of resetting the streak. `state.streakFreezes` → `rbt_sfreezes`. 🛡️ (+count) next to the header streak pill; earned/used toasts in en + ja. LIVE (build 20261002).
- [x] **G14 · Streak freeze on Profile — SHIPPED (2026-11-24, commit `fadb19d`, build 20261124).** Add a small "🛡️ Streak freezes: N — earn one every 7 days" line under the Day Streak stat card so learners understand where the header shield comes from. Real data only (`state.streakFreezes`).
- [x] **G15 · Stale streak display — SHIPPED (2026-12-03, commit `6b77f20`, build 20261203).** `expireStaleStreak()` on launch shows 0 once the streak is lost (freeze-covered two-day gaps left alone); the login bonus reads the corrected value.
- [ ] **G16 · Keep streak badges once earned.** `streak-keeper` / `two-week-streak` / `monthly-marathon` check the current `state.streak`, so they vanish when a streak breaks. Check `state.bestStreak` instead (and the matching `badgeProgress()` lines) so a child never loses a badge. Kyle's call whether that's wanted; small change.
- [ ] **G17 · "Streak lost" kind message.** When G15 zeroes a streak on launch, show one gentle toast ("Your streak reset — read a story to start a new one! Best: N days") instead of a silent drop to 0. Use `showToastWhenFree()`, en + ja, once per reset.

### Bug Fixes / Implementation Check — ideas (added 2026-08-21)
- [x] **B-tap · Words after an opening quote aren't tappable — FIXED (2026-10-06, commit `69468cf`, LIVE build 20261006c).** Edge `'`/`-` stripped before lookup; 21 more vocab keys reachable, 0 lost.
- [ ] **B-vocab-keys · 310 of 2,570 vocab keys can never be tapped (found 2026-10-06).** (a) 15 capitalised keys (`Brazilian`, `Midlands`, `Chuseok`…): lowercase the vocab lookup in `makeWordTappable`/`showWordPopup`. (b) ~10 accented words (`clichés`, `açaí`, `pétanque`, `papier-mâché`): the `[^a-zA-Z'-]` strip mangles them, so allow Latin-1 letters. (c) 61 inflection mismatches (key `hug`, text `hugs`): content fix, re-key to the text form and add the JA entry. (d) 202 multi-word keys (`wake up`, `board game`): needs phrase matching, so it is bigger, maybe its own F idea. (e) ~32 keys not in the text at all: content.

**Audit-and-fix sweep, not a feature build.** These are *classes of implementation defect* to hunt
through each Bug pillar run — not features to add. Sweep the live app against this list, pick the
highest-impact **real** defect, **reproduce it in the browser first**, fix it, re-check the golden path
for regressions, then ship. Tick a class off with the date + commit only when a concrete instance is
fixed; the classes themselves are recurring, so re-open them in later cycles as new instances appear.
Rules still apply: real data only, both `UI_STRINGS.en` **and** `.ja` for any copy touched, extend
existing state/CSS tokens, one change per session, verify-before-deploy.

- [ ] **B1 · Responsive image rendering.** Illustrations get cut off on the sides or top on some
  devices — the reader illustration, story-card covers, destination cards and the mascot don't scale
  cleanly to every viewport. Audit `object-fit` / `aspect-ratio` / `max-width` / container overflow on
  every image surface; test a tall-narrow phone, a short-wide phone (landscape), tablet (>=768) and
  375px. No image should crop its subject or overflow its frame.
  - *Audited 2026-09-16 at 375px — reader illustration (A Cat) fully visible, subject uncropped in split layout. CLEAN. Re-sweep in Cycle 10 for landscape and more image-heavy screens.*
- [ ] **B2 · Layout overflow & safe areas.** Hunt for anything that causes a horizontal scrollbar or
  bleeds off-screen at small widths — long story titles, long Japanese strings, wide pills/rows — plus
  content colliding with the notch / status bar at the top or the home-indicator and bottom nav at the
  bottom (`env(safe-area-inset-*)`). Nothing should be clipped, overlapped, or force sideways scroll.
  - *Audited 2026-09-16 — all 8 screens (home, library, flashcards, rewards, world, profile, reader) checked at 375px via scrollWidth test. ALL CLEAN. Re-sweep in Cycle 10 for any new screens.*
- [ ] **B3 · Broken assets & console errors.** Walk the golden path (landing -> home -> library ->
  reader -> quiz -> celebration) with the console open: no errors or warnings, no 404s (a missing
  illustration `.webp` should fall back gracefully, never render a broken-image icon), no failed network
  requests, and the served cache-bust `?v=` must match the live JS.
  - *Audited 2026-09-16 — full golden path + all secondary screens walked. Zero console errors, zero 404s, all assets 200 OK, v=20260915 matched served scripts. CLEAN. Re-sweep in Cycle 10.*
- [x] **B4 · Touch targets & interaction.** Audited 2026-09-08 — two defects found and fixed (commit `3c8a93d`, DEPLOYED LIVE build 20260908): `.reader-autoplay-btn` 28px→44px; `.quiz-look-btn` 38px→44px. All other reader/quiz/nav buttons passed at 375px and 1280px. Re-sweep in Cycle 9 for new surfaces.
- [x] **B5 · State & persistence integrity.** Audited 2026-08-27 — all 22 `rbt_*` keys have matching `save()` calls, week-boundary resets correct, TTS cancel on navigate correct, image 404 fallback acceptable. One minor edge case noted (pendingLevelChampion lost on reload during ceremony — transient by design, low probability). No concrete defect to fix; re-sweep in Cycle 8.
  - ~~Edge case: reload during levelChampion ceremony lost +200 XP permanently.~~ **FIXED 2026-09-25 (commit `72ec76a`, DEPLOYED LIVE build 20260925):** reproduced in browser (reload mid-ceremony → `celebratedLevels` empty, all sub-levels celebrated, nothing re-triggers). `pendingSublevel` + `pendingLevelChampion` now persist as `rbt_pend_sl` / `rbt_pend_lc` and resume on launch.
  - *Cycle 10 re-sweep 2026-09-25: B2 overflow clean at 375px on all 7 shell screens in both EN and JA; golden path clean at 820px, zero console errors.*
  - ~~B2: at ≥768px the quiz question + answers were pushed off-screen to the right by the 520px "Look Again" button (X5) sitting in the flex row.~~ **FIXED 2026-09-28 (commit `e0844d4`, DEPLOYED LIVE build 20260928b)** — 2-column grid, Look Again under the picture. Found during the F6 run; had been live since 2026-09-01.
  - ~~Night theme: quiz was pale text on white in dark mode (hard-coded light surfaces; theme 'auto' is the default).~~ **FIXED 2026-09-28 (commit `5745569`, DEPLOYED LIVE build 20260928b)** — new `--quiz-bg` / `--correct-text` / `--wrong-text` tokens. **Next Bug run: sweep other screens for the same class** (`grep -c "background:white"` = ~13 remaining sites; check each in dark mode).
  - ~~B1: reader split on portrait phones wrapped text to 2–3 words per line.~~ **FIXED 2026-09-28 (commit `967a5f5`, Kyle-approved, DEPLOYED LIVE build 20260928):** below 768px in portrait the illustration now sits in a full-width band (`min(34dvh,100vw)`) above the text. Verified at 375×812, 375×667 (short phone), 812×375 landscape (keeps split) and 820×1100 tablet (unchanged).

---

## Priority

### Deploy
- [x] **Repo consolidated (2026-07-15).** The two-folder split is gone — this repo (remote `Oosh-online`,
  branch `master`) is now the single source *and* the deploy target. Old `Ribbit Reading App 2/` retired
  and archived. Deploy = commit + `git push origin master` (no copy step). Both folders backed up to
  `_Archive/ribbit-consolidation-backup-*` first; data files verified byte-identical (nothing lost).
- [x] **`ribbit-deploy` skill rewritten (2026-07-10).** It had staged `ribbit-reading-app.html` (the retired v1 file) and never staged `ribbit-reading-app-v3.html`, so it would not have published v3. It now documents the two-repo split, the image warning, and post-push verification.
- [x] Deployed `28de541` on 2026-07-10 — placement test, quiz feedback fix, reader fixes, and the South Korea destination that had been stranded since `1ffa9b3`. Live bytes verified identical to the committed files.
- [ ] **Decide on the 700×700 image downscales.** `image-pipeline/` produced them on 2026-07-05 and this repo tracks them, but they have never shipped: the reader illustration needs ~1064 device px at 2× DPR, so 700px would look soft. Live still serves the 1024×1024 originals (3.01 MB vs 1.84 MB). Either re-export at ~1200px, or accept the softness for the 39% weight saving on school Wi-Fi.
- [ ] Consider giving this folder a git remote of its own, so development history is backed up rather than living only on Kyle's machine.

### Functionality
- [x] **Bug: celebration Lottie left a green disc over the stars** — fixed 2026-07-24 (commit
  `5549d79`). `story-completion-celebration.json` ends on an opaque green frame and the slot was
  never cleared, so a green circle covered the star rating, XP chip and part of the result text
  after *every* story. Was live. `playLottie`'s `onComplete` now empties the slot, matching
  `playPageTurn()`. Found during browser verification of the talk prompts.
- [x] **Bug: `#header-xp-star` Lottie renders oversized** — fixed 2026-07-21 (commit `b66f955`).
  Added `.lottie-slot` CSS (20×20px, overflow:hidden) and class to `#header-xp-star`.
- [x] **Above-level word highlighting in reader (2026-07-24, commit `a5dc7a2`).** `makeWordTappable()` now calls `getChallengeLevel(clean, currentLevelId())`. Words above the story's level get `.challenge-word` (dashed orange underline). LIVE.
- [x] Audio speed controls — 🐢/🐸/⚡ toggle in reader audio pill, cycles 0.6×/0.9×/1.2×, persisted (2026-07-14)
- [~] World Journey destination detail: vocabulary words SHIPPED 2026-09-28 via F6 (`1c876b8`). Culture quiz still not built.
- [ ] Genre / topic browse screens — Quick Links "Explore Library" goes to the main library; genre browse tiles that v1 had are not in v3

### UI
- [x] **Badge-unlock animation fix — SHIPPED (2026-09-09, commit `4f246b0`).** Added `showBadgeIcon()` called on Lottie's `complete` event + a 1500ms `setTimeout` fallback (handles throttled-tab browsers where the event never fires). `.ico` guard prevents double-write. The green-disc last-frame is now always replaced by the actual badge SVG. U6.
- [x] Journey track sub-level labels — nodes now show numbers 1–5 + title shows "X/10 done" progress count (2026-07-21, commit `b66f955`)
- [x] **Star ratings on completed story cards (2026-07-24, commit `f564d4f`).** `storyStarCount()` + `.story-stars` row of gold stars below title for completed stories. LIVE.
- [ ] Pond Map home screen — v1 had a winding lily-pad SVG path (10 nodes per sub-level, frog on current node); the v3 home dash has a 5-node preview track but not the full Pond Map
- [x] **Dev server config fixed (2026-07-22, commit `729aa3a`).** Both `.claude/launch.json` files now use `--directory` pointing to the live repo, so `preview_start` always serves from the correct folder regardless of CWD.

### UX
- [x] **Exit reader/quiz now returns to library/world context (2026-07-22, commit `729aa3a`).** exitReading() and exitQuiz() contextually navigate: worldSelectedId → world; libraryLevel → library sublevel; else → home. LIVE.
- [x] **Story modal: best stars + "Read Again" for completed stories (2026-07-24, commit `a1682a5`).** `.modal-stars` row + button switches to `t('readAgainBtn')` when `state.progress[s.id]` exists. LIVE.
- [ ] 300 of 1,529 story pages still need internal scrolling at 1024×768 (mostly Levels 5–6, 700+ char pages). Now safe — the text area scrolls and the footer stays put — but splitting the longest pages would remove the scroll entirely.

### Technical
- [ ] Story titles, quiz questions and option labels are interpolated into `innerHTML` unescaped. `escAttr()` covers the `onclick` attributes (verified against an injection payload), but a title containing `<b>` still renders as markup. Authored content only, so low risk — the audit's "HTML-escape all interpolated strings" item.

### Content
- [ ] Images for levels 4–6 stories are missing (only b1, b2, b3 folders exist) — stories show emoji placeholder (images must be generated externally)
- [ ] Level 2 sub-levels 3–9 have ~10 stories each instead of 5 (data-generation quirk from the original file — all are valid content, but inconsistent with every other level). Kyle to decide whether to trim to 5 per sub-level (would require clearing affected learner progress)

### Gamification
- [x] Streak visual treatment on home header pill — `streak-at-risk` amber pulse when streak active but no stories today; `streak-milestone` warm glow at 7+ days (2026-07-14)
- [x] Champion badges — were already implemented via `LEVELS.map()` in BADGES; icons, checks, and rendering all wired. TODO was stale.
- [x] **Streak milestone toast at 7/14/30 days (2026-07-23, commit `d95c8d8`, pending push).** `checkStreakMilestone(n)` fires a bilingual celebratory toast when `updateStreak()` increments to exactly 7, 14, or 30. No extra state needed — fires again if streak resets and rebuilds.
- [x] XP rank-up toast when tier is crossed — `checkRankUp()` fires in `awardXP()`, bilingual (2026-07-14)

### Content / licensing
- [x] **`ribbit-wordlists.js` licensing resolved (2026-07-17).** OUP/CUP attribution swapped to CEFR-J + Octanove — both openly licensed for commercial use. See P0 section above.
- [x] **Japanese gloss coverage for World Journey + L6 vocabulary resolved (2026-07-23, commit `4171f0d`).** Added 127 missing entries to `ribbit-ja-translations.js` — total now 1991 keys covering all 395 unique vocab words used in Journey and Level 6 stories (was ~68%, now 100%). Cultural terms, food vocabulary, C1 abstract words all covered.

## Done ✅

### Placement test — 2026-07-10
- [x] **"Find My Pond" adaptive level test**, opened from a Home quick-link (never forced on a child). Once taken, the tile becomes "Re-Test" and shows the current pond.
- [x] Items are **generated at runtime from the app's own stories** — no bank to author. L1–L2 are word→Japanese-meaning; L3–L6 are cloze drawn from 1,631 real story sentences. Verified: 12,000 generated items with 0 duplicate options, 0 answers leaked into the prompt, 0 sentence fragments.
- [x] Adaptive staircase in 2-item blocks (2/2 up, 0/2 down, 1/2 stop), max 8 items, starting one level *below* the age band so a child meets an easy item first. Result capped one level above the age band. Simulated every age × ability: always terminates within 8 items, never over-places by more than one level.
- [x] `state.placement` (`rbt_place`) is honoured by `currentLevelId()` only until the learner reads a story — real behaviour outranks the test. Manual level override on the result screen (teacher-friendly).
- [x] Researched embedding an official test first: **Oxford Online Placement Test** and the **Oxford Placement Test for Young Learners** (ages 7–12) are licensed products delivered on OUP's own platform; Cambridge's public APIs cover exam administration and the dictionary, not placement items. No embeddable option exists, hence the generated bank.

### UI/UX pass — 2026-07-10
- [x] **Quiz feedback loop rebuilt.** The combo overlay was centred and covered 3 of the 4 answer options (measured) for ~870ms of a 900ms auto-advance, so a child who answered wrong never saw the right answer or the question's `feedback` line. Overlay moved to the top; auto-advance replaced with a learner-tapped "Next Question / See Results" button.
- [x] Quiz keeps the story illustration on screen — "What is this?" was unanswerable without it — and lays out illustration-left / question-right at tablet width.
- [x] Audio on the quiz question and every answer option (speaker is a sibling `<button>`, never nested inside the option).
- [x] Pronunciation audio in the word popup (auto-speaks on open) and on both faces of the flashcard study card.
- [x] Word popup leads with the Japanese gloss at Levels 1–2 — the English definition of "cat" was several CEFR bands above the word.
- [x] **Reader height containment.** `.reader-text-area`'s `overflow-y:auto` never engaged (flex items default to `min-height:auto`), so long pages scrolled the whole document and pushed Previous/Next off-screen. Fixed with `height:100vh` + `min-height:0` down the flex chain.
- [x] `justify-content: safe center` in the reader — plain `center` put the first line of 38 pages above `scrollTop:0`, unreachable.
- [x] Reader type scales with level *and* page length (46px for a Pre-A1 sentence, 22px for an 817-char C1 paragraph). Swept all 1,529 pages: 0 document overflow, 0 footer offscreen, 0 clipped first lines.
- [x] Real mid-story resume — `readingPos` persisted per story, so the continue card shows true progress instead of a hardcoded 40%. (Closes the audit's "[High] Resume mid-story".)
- [x] Rewards nav dot now means "you earned a badge you haven't looked at" instead of being permanently on.
- [x] Daily login bonus no longer fires over the splash screen before the child has entered.
- [x] Splash copy fixed — claimed "13 languages · 10 countries"; there are 2 UI languages and 13 destinations. Counts now derive from `LEVELS`/`DESTINATIONS`.
- [x] Removed the "Log In" button that just called `enterFromLanding()` — there are no accounts.
- [x] Bottom nav restructured: Progress merged into Profile (they rendered nearly the same content); Flashcards — a core loop with no tab — took the freed slot. "View path →" now opens the sub-level track instead of the stats screen.
- [x] `prefers-reduced-motion` honoured (3 looping animations + confetti); `<html lang>` follows the UI language; sub-level nodes raised from 36px to the 44px minimum; duplicate reader page counter removed.

- [x] South Korea added as 13th World Journey destination with 4 complete stories (2026-07-09)
- [x] storyGradient() fixed to resolve compound genre strings like "Sport / Culture" (2026-07-09)
- [x] Back navigation from celebration → library restores correct level/sublevel (2026-07-08)
- [x] Chromebook deck-name input focus: bank tile onmousedown fix (2026-07-08)
- [x] Word popup now dismissed when navigating between reader pages (2026-07-08)
- [x] World destination empty state for future no-story destinations (2026-07-08)
- [x] Story card in-progress indicator — class-based glow-pulse + yellow "IN PROGRESS" badge (2026-07-07)
- [x] Celebration frog enlarged to 96px with continuous float animation after bounce-in (2026-07-07)
- [x] Non-functional story-icons (👁 🔊) removed from story cards (2026-07-07)
- [x] "Reading Notes" modal placeholder replaced with actionable tap-word hint in en + ja (2026-07-07)
- [x] Continue card navigation bug (startReadingDirect)
- [x] Landing logo missing (OOSH_Logo_Square.png added)
- [x] Landing lang toggle non-functional (onclick added)
- [x] Confetti on celebration screen
- [x] Story title in reader header
- [x] XP delta rule (replay grinding prevented)
- [x] Quest progress bars (storiesPct / levelsPct / fcPct wired up)
- [x] Star rating logic (audioEverPlayed reset per story, accuracy-primary tiers)
- [x] Touch targets bumped to 44px minimum (reader/quiz/flashcard/header controls)
- [x] Home World Journey count now matches the World tab (destComplete-based)
- [x] TTS lang/voice set (en-GB + English voice pick) so JP-locale devices read stories correctly
- [x] Reader illustration no longer silently advances pages on tap
- [x] Story cards (.story-card/.jstory-card) are real buttons, focus-visible outline added
- [x] Deck-name input: escAttr() helper, focus/caret preserved across tile-tap re-render
- [x] Home journey preview windows around the learner's actual current sub-level
- [x] Reader Previous / Save Deck buttons use a real disabled attribute
- [x] --navy:#1A3260 token replaces duplicated hardcoded hex
- [x] save() also fires on visibilitychange/pagehide, not just beforeunload
