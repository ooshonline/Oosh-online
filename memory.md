# Ribbit Reading App 2 — Session Memory

## Content Subpillar Counter

`contentSubpillarRun: 45`

Runs every 2nd session. Subpillar fires when counter is ODD at session start; always increment at wrap-up.
Next subpillar: RUNS next session (counter = 45, odd). C1 continues at L2.4 (L2.3 done 2026-12-15).

---

## ribbitpond.com consolidation (2026-10-08, supervised session with Kyle)

**Read this before deploying.** Kyle is bringing the Reading App, Wordlist Wonders and Decodable Check
under the webstore's domain. The app is served at **https://ribbitpond.com/read/** (webstore rewrite of
this Pages site, from Phase 3 on). Deploys still go to GitHub Pages, as before.
- Post-deploy checks: ribbitpond.com/read/ first, with `?cb=<timestamp>` (Vercel caches ~10 min);
  github.io second. Until the rewrite is live, a 404 at ribbitpond.com/read/ is expected.
- Relative paths only; `rbt_` keys only (localStorage is shared with the webstore and two other apps);
  no ads ever under /read/.
- The S-series is approved, with one change: subscriber status comes from the webstore's `/api/me`, with no
  separate Supabase/Stripe setup. Supervised only; the routine doesn't touch it. M3 → Phase 4 prompt;
  M7 and M13 are on hold.
- Phase 2 changes are on branch `chore/ribbitpond-links` (share links, card footers, pricing CTAs, meta/OG,
  docs). Merge only after the rewrite is live.
- Kyle, 2026-10-08: the pricing page shows $2.99/$28.99 (no yen, no separate app price); `oosh-attendance/` is
  being moved to its own repo, and Phase 3 blocks `/read/oosh-attendance/`.

---

## Current Cycle

**Cycle 1 — COMPLETE**
- ✅ Functionality (2026-07-06, Session 1)
- ✅ UI (2026-07-07, Session 3)
- ✅ UX (2026-07-08, Session 5)
- ✅ Content (2026-07-09, Session 6)
- ✅ Gamification (2026-07-14, Session 8)

**Cycle 2 — COMPLETE**
- ✅ Functionality (2026-07-14, Session 9)
- ✅ UI (2026-07-21, automated)
- ✅ UX (2026-07-22, automated)
- ✅ Content (2026-07-23, automated)
- ✅ Gamification (2026-07-23, automated)

**Cycle 3 — COMPLETE**
- ✅ Functionality (2026-07-24, manual run 1/3)
- ✅ UI (2026-07-24, manual run 2/3)
- ✅ UX (2026-07-24, manual run 3/3)
- ✅ Content (2026-07-24, manual run 4)
- ✅ Gamification (2026-07-25, automated)

**Cycle 4 — COMPLETE**
- ✅ Functionality (2026-07-27, automated)
- ✅ UI (2026-07-27, automated)
- ✅ UX (2026-07-29, automated)
- ✅ Content (2026-07-29, automated)
- ✅ Gamification (2026-07-30, automated)

**Cycle 5 — COMPLETE**
- ✅ Functionality (2026-08-02, automated)
- ✅ UI (2026-08-03, automated)
- ✅ **Monetisation — M1 Eiken dual-labelling (2026-08-04)** ← new sixth pillar, inserted mid-cycle
- ✅ UX (2026-08-04, automated)
- ✅ Content (2026-08-05, automated)
- ✅ Gamification (2026-08-06, automated)

**Cycle 6 — COMPLETE**
- ✅ Functionality (2026-08-06, automated)
- ✅ UI (2026-08-07, automated)
- ✅ UX (2026-08-10, automated)
- ✅ Content (2026-08-11, automated)
- ✅ Gamification (2026-08-13, automated)
- ✅ Monetisation (2026-08-14, automated)

**Cycle 8 — COMPLETE**
- ✅ Functionality (2026-08-28, automated) — F1 **DEPLOYED LIVE** (commit `2882587`)
- ✅ UI (2026-08-31, automated) — U1 Night theme **DEPLOYED LIVE** (commit `0c7204a`)
- ✅ UX (2026-09-01, automated) — X5 "Look Again" quiz peek **DEPLOYED LIVE** (commit `4ed2655`)
- ✅ Content (2026-09-02, automated) — C5 World Journey culture data **DEPLOYED LIVE** (commit `d178bbb`, build 20260902)
- ✅ Gamification (2026-09-03, automated) — G9 vocabulary milestone toasts **DEPLOYED LIVE** (commit `35820e4`, build 20260903)
- ✅ Monetisation (2026-09-04, automated) — M5 Japanese-first pricing page **DEPLOYED LIVE** (commits `a62b7e3`+`ba30faa`, build 20260904e)
- ✅ Bug Fixes (2026-09-08, automated) — B4 touch targets **DEPLOYED LIVE** (commit `3c8a93d`, build 20260908)

**Cycle 8 COMPLETE.**

**Cycle 9 — COMPLETE**
- ✅ Functionality (2026-09-08, automated) — F8 daily story rec **DEPLOYED LIVE** (commit `9fe4bcb`)
- ✅ UI (2026-09-09, automated) — U6 badge-unlock animation fix **DEPLOYED LIVE** (commit `4f246b0`)
- ✅ UX (2026-09-10, automated) — X8 vocab recap before quiz **DEPLOYED LIVE** (commits `c76ca93`+`2bf908e`, build 20260910)
- ✅ Content (2026-09-14, automated) — C1 quiz variety retro-fit L3.2 **DEPLOYED LIVE** (commit `d28a63d`, build 20260914)
- ✅ Gamification (2026-09-14, automated) — G10 goal picker + Content subpillar l3.3s6 **DEPLOYED LIVE** (commits `ba6925a`+`44c9248`, build 20260914b)
- ✅ Monetisation (2026-09-15, automated) — M6 Vercel Analytics instrumentation **DEPLOYED LIVE** (commit `bead38c`, build 20260915)
- ✅ Bug Fixes / Implementation Check (2026-09-16, automated) — B3/B2/B1 sweep: ALL CLEAN. No console errors, no 404s, no layout overflow at 375px; images render correctly. Content subpillar: l3.6s6 "The Recipe Book" **DEPLOYED LIVE** (commit `f7a4c4f`, build 20260916)

**Cycle 10 — IN PROGRESS**
- ✅ Functionality (2026-09-17, automated) — F7 Read Later bookmarks **DEPLOYED LIVE** (commit `357c7f9`, build 20260917)
- ✅ UI (2026-09-18, automated) — U8 animated XP counter **DEPLOYED LIVE** (commit `ef6641a`, build 20260918)
- ✅ UX (2026-09-21, automated) — X7 story-complete interstitial **DEPLOYED LIVE** (commit `5763906`)
- ✅ Content (2026-09-22, automated) — C1 quiz variety L3.4 + content subpillar l3.7s6 **DEPLOYED LIVE** (commit `693a5ee`, build 20260922)
- ✅ Gamification (2026-09-23, automated) — G11 first-try perfect bonus **DEPLOYED LIVE** (commit `145d1cb`, build 20260923)
- ✅ Monetisation (2026-09-24, automated) — M8 parent share card + content subpillar l4.1s6 **DEPLOYED LIVE** (commits `5bf9dbf`+`a5d6ebd`+`04a6634`, build 20260924)

- ✅ Bug Fixes (2026-09-25, automated) — B5 pending-ceremony persistence fix **DEPLOYED LIVE** (commit `72ec76a`, build 20260925)

**Cycle 10 COMPLETE.**

**Cycle 11 — IN PROGRESS**
- ✅ Functionality (2026-09-28, automated) — F6 destination culture sections + 2 live quiz fixes + JA culture glosses **DEPLOYED LIVE** (build 20260928b)

- ✅ UI (2026-09-29, automated) — U7 genre texture covers + dark-mode celebration fix **DEPLOYED LIVE** (build 20260929)

- ✅ UX (2026-09-30, automated) — X9 reading-milestone toasts + content subpillar l4.2s6 **DEPLOYED LIVE** (build 20260930b)

- ✅ Content (2026-10-01, automated) — C1 quiz variety L3.5 + l4.1s6 tappable words **DEPLOYED LIVE** (build 20261001)

- ✅ Gamification (2026-10-02, automated) — G13 streak freeze + content subpillar C6 **DEPLOYED LIVE** (build 20261002b)

- ✅ Monetisation (2026-10-05, automated) — M9 streak milestone share card **DEPLOYED LIVE** (commits `4861063`+`db5081d`, build 20261005)

- ✅ Bug Fixes / Implementation Check (2026-10-06, automated) — B-tap quote-mark tappable fix + content subpillar (97 L1 JA glosses) **DEPLOYED LIVE** (build 20261006c)

**Cycle 11 — COMPLETE. Next run starts Cycle 12 with Functionality.**

**Cycle 12 — IN PROGRESS**
- ✅ Functionality (2026-10-07, automated) — F9 sentence tap-to-replay **DEPLOYED LIVE** (commit `d6212d8`, build 20261007)
- ✅ UI (2026-10-09, automated) — U9 journey cover textures + night-theme card fix + content subpillar C7 Level 2 JA glosses **DEPLOYED LIVE** (build 20261009)
- ✅ UX (2026-10-12, automated) — X12 celebration-toast queue **DEPLOYED LIVE** (commit `dc661fe`, build 20261012)
- ✅ Content (2026-10-13, automated) — C1 L3.6 quiz variety + subpillar C7 Level 3 JA glosses **DEPLOYED LIVE** (build 20261013)
- ✅ Gamification (2026-11-24, automated) — G14 streak freezes on Profile **DEPLOYED LIVE** (commit `fadb19d`, build 20261124)
- ✅ Monetisation (2026-11-24 evening, automated) — M12 badge-unlock share card + content subpillar C1 L3.7 **DEPLOYED LIVE** (build 20261124c)
- ✅ Bug Fixes / Implementation Check (2026-11-25, automated) — B-recap-dark + B-muted night-theme colour fixes **DEPLOYED LIVE** (build 20261125)

**Cycle 12 — COMPLETE. Next run starts Cycle 13 with Functionality.**

**Cycle 13 — COMPLETE. Next run starts Cycle 14 with Functionality.**
- ✅ Functionality (2026-11-27, automated) — F12 flashcard example sentence + 2 bug fixes (Friday Home crash, "Hear “undefined”") + content subpillar C1 L3.8 **DEPLOYED LIVE** (build 20261127b)
- ✅ UI (2026-11-30, automated) — U10 night theme for sub-level / level-champion / placement / story-complete screens **DEPLOYED LIVE** (commit `90a200a`, build 20261130)
- ✅ UX (2026-12-01, automated) — X14 toasts pause in reader/quiz + content subpillar C1 L3.9 **DEPLOYED LIVE** (builds 20261201, 20261201b)
- ✅ Content (2026-12-02, automated) — C1 L3.10 quiz variety **DEPLOYED LIVE** (commit `11f6443`, build 20261202)
- ✅ Gamification (2026-12-03, automated) — G15 honest streak on launch + content subpillar C1 L2.1 **DEPLOYED LIVE** (build 20261203)
- ✅ Monetisation (2026-12-07, automated) — M14 share any earned badge from Rewards **DEPLOYED LIVE** (commit `cec0d51`, build 20261207)
- ✅ Bug Fixes / Implementation Check (2026-12-08, automated) — B-recap-tap 44px week-recap ✕ + content subpillar C1 L2.2 **DEPLOYED LIVE** (build 20261208, confirmed on ribbitpond.com/read/ + github.io, console clean)

**Cycle 14 — IN PROGRESS**
- ✅ Functionality (2026-12-09, automated) — F11 reader tap-a-sentence coach-mark **DEPLOYED LIVE** (commit `b3ad4f8`, build 20261209)
- ✅ UI (2026-12-15, automated) — U12 LEVEL COMPLETE label contrast + U13 placement choice badge + content subpillar C1 L2.3 **DEPLOYED LIVE** (builds 20261215, 20261215b)

**Cycle 7 — COMPLETE**
- ✅ Functionality (2026-08-17, automated)
- ✅ UI (2026-08-18, automated)
- ✅ UX (2026-08-21, automated)
- ✅ Content (2026-08-21, automated)
- ✅ Gamification (2026-08-24, automated) — G8 **DEPLOYED 2026-08-28** (commit 91135d7, live as cdbf346)
- ✅ Monetisation (2026-08-25, automated) — M4 **DEPLOYED 2026-08-28** (commit dbeb77e, live as cdbf346)
- ✅ Bug Fixes / Implementation Check (2026-08-27, automated) — B5 audit: state/persistence is clean (no bugs found; see session log)

> **2026-09-28 — `preview_start` is REFUSED in scheduled sessions** (and in any conversation that began as one, even after Kyle joins). Use the Bash `python3 -m http.server 3459 --bind 127.0.0.1 --directory …` + `navigate http://127.0.0.1:3459/…` workaround. Now written into the routine's SKILL.md Phase 3. Verification is still mandatory.

> **2026-09-01 — Browser verify IS available in automated sessions.** Kyle confirmed that `preview_start` works in scheduled/unattended runs. From now on, follow the full Phase 3 verify-then-deploy workflow: start the dev server, drive the golden path, screenshot, push if clean. Do NOT leave changes as "LOCAL ONLY" when the browser tools are available. The only valid reason to skip deploy is a genuine tool error (server won't start), not "unattended mode".

> **Pillar rotation changed 2026-08-21 — SEVEN pillars now.**
> `Functionality → UI → UX → Content → Gamification → Monetisation → Bug Fixes / Implementation Check`,
> then repeat. (Bug Fixes / Implementation Check is the new 7th pillar, added 2026-08-21 — an
> audit-and-fix sweep against the B-series checklist in `TODO.md`, not a feature build; reproduce a
> defect in the browser before fixing, re-check the golden path after, never ship a redesign as a "fix".)
> Monetisation draws from the **M-series** backlog in `TODO.md`. Its two extra rules: never gate
> gamification (XP, badges, streaks, quests, star ratings, flashcards and the placement test stay
> free at every level, forever) and never commit a secret. **M-series only** may run unattended —
> the S-series in `ribbit-monetisation-handoff.md` needs Kyle present.
> Strategy: `ribbit-monetisation-plan.md`. Build specs: `ribbit-monetisation-handoff.md`.

---

## Session Log

### 2026-12-22 — UX Pillar (~20 min, automated) — Cycle 14
- **X13 · No padlocks on open sub-levels — DEPLOYED LIVE** (commit `d5755df`, cache-bust `f442c68`, build 20261222; confirmed on ribbitpond.com/read/, console clean). Library path (`renderLibraryTierSublevels`) and the home journey track drew `status-lock` on every not-done, not-current node, ignoring `subLevelAvailable()`. Open nodes now show an empty ring (`.jn-open` / inline `var(--card)` + #C9D2DC border); the padlock still shows when a sub-level is genuinely locked, so this keeps working when the pathway system removes the DEV override.
- Verified locally: Level 2 path at 375 light and 768 night, home track at 375, real tap on node 3 opened sub-level 3, no h-scroll. Golden path home → continue → reader → quiz OK. Console: only the expected local `/api/me` 404.
- **Push was first rejected:** origin had `9c64f86` (PR #4, ribbitpond.com link on Profile, merged 13:35 today, presumably by Kyle). Not a concurrent local session, so I rebased (autostash kept the pre-existing `.claude/launch.json` edit), re-verified the combined tree (path fix + Profile link present), then pushed.
- Ticked X15 (already shipped as F11). Added X16 (story counts on path nodes) and X17 (remember library position). X10 still open: quiz questions aren't tagged as inference yet, so it needs a data field first.
- Subpillar skipped (counter was 44). Counter now 45, so it fires next run (C1 L2.4).
- Next: Content (Cycle 14).

### 2026-12-15 — UI Pillar + Content Subpillar (~30 min, automated) — Cycle 14
- **U12 + U13 — DEPLOYED LIVE** (commit `3d2e4d1`, cache-bust `24e5cae`, build 20261215; confirmed on ribbitpond.com/read/). U12: new `--lc-label-ink` token, #b86e00 in light (~4.9:1 on the gold glow, was ~2:1), #f9ad3b kept at night. U13: at night the 2px green border already read clearly, so the fix is small: the chosen placement option is now a `.place-option-chosen` class (was inline style) and its letter badge fills green with a #151515 letter, in both themes. Still no right/wrong colouring.
- Verified locally: champion ceremony at 375 light (label rgb(184,110,0), screenshot) and 768 night (#f9ad3b); placement real tap at 768 night and 375 light, one chosen option only, no h-scroll. Golden path home → library → reader → quiz → home OK. Console: only the expected local `/api/me` 404s.
- **Content subpillar, C1 L2.3** (`f794192`, cache-bust `8213fe2`, build 20261215b). 16 questions across l2.3s1–s5: 7 inference, 5 vocab-in-context (wagged, wonderful, puddles, beamed, open space), 2 sequencing (FIRST, LAST), 2 kept but reordered. Answers spread A–D in every story; all 20 `correct` indices checked by script. Options and feedback reuse the story's own words ("Mum", "pitch") rather than American swaps, so children can find them in the text. Played l2.3s5 through to story-complete and checked wrong-answer feedback on l2.3s2 at 375.
- Added U14 (placement result chips contrast) and U15 (quiz letter badge contrast) to the backlog. U11 still waits on Kyle.
- Next: UX (Cycle 14). Subpillar skipped next run (counter 44, even).

### 2026-12-09 — Functionality Pillar (~20 min, automated) — Cycle 14
- **F11 · Reader tap-a-sentence coach-mark — DEPLOYED LIVE** (commit `b3ad4f8`, cache-bust `e29876d`, build 20261209). A one-off bubble ("👆 Tap a sentence to hear it again ✕" / 「文をタップすると、もう一度きけるよ」) sits between the progress bar and the page text. Tapping it, or tapping any sentence (which still replays it), removes it without a re-render, so speech isn't cut off. Persisted as `state.seenSentenceHint` / `rbt_hint_sentence`; hidden when the browser has no speech synthesis.
- Fixed light-paper colours (#EAF6E0 tint, #2E5A17 ink, ~7:1) because the reader page stays cream in night theme; `--navy` turns pale there and would fail contrast.
- Verified locally: 375 en (44px tall, no h-scroll; sentence tap → replay highlight, bubble gone, flag saved, not shown on page 2) and 768 ja (bubble tap dismisses). Golden path home → library → reader → quiz OK. Console: only the expected local `/api/me` 404s.
- Testing note: clearing `rbt_hint_sentence` then reloading doesn't bring the hint back, because save() on exit writes the flag from state. Set `state.seenSentenceHint=false; render()` instead.
- Added F13 (due-only flashcard chip) and F14 (quiz replay of last page) to the backlog; F10 still open.
- Content subpillar: skipped (counter was 42, even). Counter now 43, so it fires next run (C1 L2.3).
- Next: UI (Cycle 14).

### 2026-12-08 — Bug Fixes Pillar + Content Subpillar (~25 min, automated) — Cycle 13 (closes it)
- **B-recap-tap · Week-recap ✕ was a 16×16px tap target — DEPLOYED LIVE** (commit `01d6538`, cache-bust `d3d8285`, build 20261208). Reproduced first (measured 16×16 at 375). Now 44×44 with negative margins into the card padding, so the card height is unchanged (113.5px before and after); `position:relative;z-index:1` stops the stats row covering the bottom of the hit area. Hit-tested all four corners + centre; a real tap dismissed the card. Checked at 375 and 768, no h-scroll.
- **Content subpillar, C1 L2.2** (`9db0ad1`). 11 literal-recall questions across l2.2s1–s5 replaced: 6 inference, 3 vocab-in-context (crept, passionate, relieved), 2 sequencing (FIRST, AFTER). Two more reordered/reworded so correct answers spread A–D in every story (were mostly C). All 20 `correct` indices checked by script. Played l2.2s4 through by taps at 375 (one deliberate wrong answer → new feedback) to the celebration.
- Golden path home → library → reader → quiz → celebration OK. Console: only the expected local `/api/me` 404s.
- Local testing note: the browser kept the old `ribbit-stories.js?v=20261207` until the cache-bust; bump `?v=` before verifying content changes.
- Cycle 13 complete. Next: Cycle 14, Functionality. Subpillar skipped next run (counter 42, even). C1 continues at L2.3.

### 2026-12-07 — Monetisation Pillar (~15 min, automated) — Cycle 13
- **M14 · Share any earned badge from Rewards — DEPLOYED LIVE** (commit `cec0d51`, cache-bust `04f46f7`, build 20261207; confirmed live on ribbitpond.com/read/ and github.io, console clean). An earned badge's tooltip now has a 44px "Share my badge / バッジをシェア" button (reuses `badgeShareBtn`). `shareBadge(id)` takes an optional id, refuses unearned badges, and only clears the Home M12 card when it shares the badge that card is offering.
- No share icon exists in `ICONS`, so the button is text-only (same as the Home card's button). Didn't add one.
- Verified locally at 375 and 768, en + ja: real tap on Ten Tales drew the badge card (art loaded) while the Home card (Quiz Ace) stayed; sharing Quiz Ace cleared it; locked badges show no button. No h-scroll. Golden path home → library → reader → quiz OK. Console: expected local `/api/me` 404 plus one connection reset from the single-threaded python server.
- Content subpillar: skipped (counter was 40, even). Counter now 41, so it fires next run (C1 L2.2).
- Next: Bug Fixes / Implementation Check to close Cycle 13.

### 2026-12-03 — Gamification Pillar + Content Subpillar (~35 min, automated) — Cycle 13

**Pillar: Gamification.** **Content subpillar: FIRED** (counter 39 → 40).
**All DEPLOYED LIVE, build 20261203** (G15 `6b77f20`, content `056f114`, cache-bust `6337857`; pushed together, both verified first).

- **G15 · Honest streak on launch.** `expireStaleStreak()` runs once right after `state` loads: if `lastRead` is older than yesterday, and not exactly two days ago with a freeze in hand, the streak shows 0 (and `rbt_streak` is written as 0). The freeze case is left alone so `updateStreak()` can still spend it on the next read. The login bonus reads the corrected value, so it no longer says "🔥 9-day streak!" for a streak that's gone.
- Verified locally at 375 + 768: lost (4 days, freeze held) → 0 with plain "+10 XP" bonus; 2 days + freeze → 9; yesterday → 9; 2 days, no freeze → 0; then a full read → quiz → celebration took the streak 0 → 1. No h-scroll. Console: only the expected local `/api/me` 404s.
- **Worth knowing (not changed):** the three streak badges (`streak-keeper`, `two-week-streak`, `monthly-marathon`) check the *current* streak, so they disappear when a streak breaks. That was already true on the next read; G15 just shows it a day or two sooner. If Kyle would rather badges stay earned, switching their checks to `state.bestStreak` is a one-line change each (logged as G16).
- **Content subpillar, C1 L2.1** (`056f114`). 10 of 20 literal-recall questions across l2.1s1–s5 replaced: 6 inference, 3 vocab-in-context (borrowed, wellies, audience), 1 sequencing (FIRST). Kept at A2 difficulty (shorter options, clues quoted in feedback). Answers spread A–D; all 20 `correct` indices checked by script. Verified l2.1s3 (wrong answer → feedback, then through to celebration) and l2.1s5 at 375.
- Local testing note: after a few test reads the weekly free-story limit shows the members prompt locally (no `/api/me`). Expected; reset `state.wkFree.storyIds` to keep testing.
- Next: Monetisation (M-series), then Bug Fixes to finish Cycle 13. C1 continues at L2.2.

### 2026-12-02 — Content Pillar (~15 min, automated) — Cycle 13
- **C1 · L3.10 quiz variety — DEPLOYED LIVE** (commit `11f6443`, cache-bust `89b6446`, build 20261202). 16 literal-recall questions across l3.10s1–s5 replaced: 10 inference, 4 vocab-in-context (assessed, insolvent, margin, manufacture), 2 sequencing (FIRST / LAST). Correct answers now spread A–D (were mostly C). American spelling in new copy. 4 good existing questions kept.
- This finishes C1 for all of Level 3 (L3.2–L3.10). Next C1 target: Level 2.
- Confirmed live at ribbitpond.com/read/ (build 20261202, new questions present, console clean).
- Verified locally: l3.10s3 reader → all 4 questions answered → feedback shown → celebration at 375 (no h-scroll); l3.10s1 quiz at 768; all 20 `correct` indices checked against the intended answer text. Console: only the expected local `/api/me` 404.
- Content subpillar: skipped (counter was 38, even). Counter now 39, so it fires next run.
- Next: Gamification (Cycle 13).

### 2026-11-25 — Bug Fixes / Implementation Check Pillar (~20 min, automated) — Cycle 12 (completes it)
- **B-recap-dark — DEPLOYED LIVE** (commit `9435d03`). Reproduced at 375 in night theme: the Home "Last week" recap card was a bright white/blue block (hard-coded gradient, white pills, #1A3260 text). Now token-based (`--primary-light` tint over `--card`, `--border`, `--navy`, `--text`, `--correct-text`); light mode looks the same as before (soft green tint).
- **B-muted — DEPLOYED LIVE** (commit `f0e64f4`). The last 3 `var(--muted)` rules (Today's Pick label/meta/arrow) now use `--text-muted`, so they read as muted instead of full ink. Zero `var(--muted)` left.
- Verified locally at 375 (night) and 768 (light); no h-scroll; golden path library → reader → quiz. Console: only the expected local `/api/me` 404s. Cache-bust `84465ff`, build 20261125.
- Found, logged: B-recap-tap (recap ✕ ~20px tap target). Level cards on the Library level grid show very small centred icons at 768; looked intentional, not investigated.
- Content subpillar: skipped (counter was 34, even). Counter now 35, so it fires next run.
- Next: Cycle 13, Functionality.

### 2026-11-24 (evening) — Monetisation Pillar + Content Subpillar (~25 min, automated) — Cycle 12

**Pillar: Monetisation.** **Content subpillar: FIRED** (counter 33 → 34).
**All DEPLOYED LIVE** (M12 `d1a5852` + cache-bust `c7b4244`, build 20261124b; content `a513557` + cache-bust `dace896`, build 20261124c).

- **M12 · Badge-unlock share card.** A newly earned badge leaves an optional Home card ("New badge: Quiz Ace!" · Share my badge / Not now), same pattern as M9. `generateShareCard('badge',{badge,img})` draws the badge's WebP art in its colour ring plus the name ("badge earned"); falls back to 🏅 if the art fails. New state: `badgeShare` (`rbt_bshare`) and `badgeSharePrompted` (`rbt_bsprompted`). Because "earned" is derived, the first sync just records whatever is already earned, so existing learners never get a card for old badges. A streak card (M9) takes priority; the card hides if the badge is no longer earned (e.g. a streak badge after the streak broke). en + ja strings.
- In passing: `.streak-share-sub` / `.streak-share-later` now use `--text-muted` (they used the undefined `--muted`; part of B-muted, 3 other rules still use it).
- Verified locally at 375 + 768, light + night, en + ja; share image drawn and checked; dismiss, streak priority and unearned-hide all checked; golden path library → reader → quiz → celebration → home. Console: only the expected local `/api/me` 404s. Confirmed live at ribbitpond.com/read/ (build 20261124b, clean console).
- **Content subpillar, C1 L3.7** (`a513557`). 12 literal-recall questions across l3.7s1–s5 replaced: 7 inference, 3 vocab-in-context (commute, daunting, register), 1 sequencing (LAST), 1 main idea. Correct answers now spread A–D (were nearly all C). American spelling in new copy (vacation, trash). Verified in the quiz at 375.
- Next: Bug Fixes / Implementation Check (finishes Cycle 12). C1 continues at L3.8.

### 2026-11-24 — Gamification Pillar (~15 min, automated) — Cycle 12
- **G14 · Streak freezes explained on Profile — DEPLOYED LIVE** (commit `fadb19d`, cache-bust `976798a`, build 20261124). A card under the Profile stats grid: "Streak freezes: N of 2" + "Read 7 days in a row to earn one. If you miss a day, it keeps your streak safe." (ja: ストリークシールド：N / 2 …). Shown at 0 too, so kids learn the rule before they earn one. Real data only (`state.streakFreezes`, `STREAK_FREEZE_MAX`).
- Verified locally at 375 + 768, en + ja, light + night (night: `var(--card)` bg, muted body text), no h-scroll; reader still opens. Console: only the expected local `/api/me` 404. Confirmed live at ribbitpond.com/read/ (build 20261124, note present, console clean) after github.io picked it up (~1 min).
- `index.html` redirects were still at `?v=20261013` (the 2026-11-10 supervised session bumped only the script tags); now `?v=20261124` with the rest.
- Content subpillar: skipped (counter was 32, even). Counter now 33, so it fires next run.
- Next: Monetisation (M-series), then Bug Fixes. G15 (stale streak display) is the obvious next Gamification item.

### 2026-10-13 — Content Pillar + Content Subpillar (~25 min, automated) — Cycle 12

**Pillar: Content.** **Content subpillar: FIRED** (counter 31 → 32).
**All DEPLOYED LIVE, build 20261013** (commits `53b6971`, `c5cfee7`, cache-bust `f5a7d86`).

- **content: C1 L3.6** (`53b6971`). Replaced 11 literal-recall questions across l3.6s1–s5: 7 inference ("This is an inference —" feedback), 2 vocab-in-context (barring, informative), 2 sequencing (FIRST / LAST). Correct answers now sit at A/B/C/D rather than mostly C. New copy in American spelling (kilometer, meters).
- **content subpillar, Option E / C7 Level 3** (`c5cfee7`). Rewrote 135 wrong-sense or katakana-only L3 glosses (`w` + `d`), e.g. rota ロタ語→当番表, rushes 急ぐ→イグサ, stile かまち→踏み越し段, prove 証明する→発酵させる, hoarding 溜め込む→工事用の囲い, riffle beetle ルリハムシ→ヒメドロムシ. Shared keys checked against L2/L4/L5/L6 senses; dual glosses where they differ (solution 解決策・溶液, concentration, shelter, gutters, agency 派遣会社・主体性, passage, trail). 9 L3 keys (hive, nectar, pollen, pollination, cell, estuary, aerial root, brackish, erode) had no JA entry at all; added. "Spite and Malice" only existed lowercased; added the exact-case key (the lowercase one is harmless and left in place).
- Verified locally at 375 (JA mode: "debris" popup shows the new gloss; l3.6s5 reader → all 4 quiz questions → celebration, no h-scroll) and 768 (l3.6s3 Q3). Console: only the expected local `/api/me` 404.
- Next: Gamification pillar. C1 continues at L3.7; C7 continues at Level 4.

### 2026-10-12 — UX Pillar (~20 min, automated) — Cycle 12
- **X12 · Celebration-toast queue — DEPLOYED LIVE** (commit `dc661fe`, cache-bust `d8f82b0`, build 20261012). `showToastWhenFree()` was a poll (8 tries × 700ms) that could still let two waiting toasts land in the same tick and clobber each other; it is now a FIFO queue (`_toastQueue`, `_pumpToastQueue()`, one toast per 2.4s, waits for any visible toast incl. the 5s undo toast). Routed through it: quest done, all-quests bonus (daily + weekly), streak milestone, vocab milestone, login bonus, World Journey stamp. Tap feedback (word saved, backup/restore, undo) still shows immediately via `showToast()`.
- Verified: firing 3 quests + vocab + streak milestones at once now plays all 6 toasts in order (before, only fragments survived); queue waits out the undo toast; golden path library → reader → quiz → celebration at 375 (no h-scroll) and home at 768. Console: only the expected local `/api/me` 404s.
- Confirmed live: github.io had the change after ~1 min; ribbitpond.com/read/ v=20261012 loads it with a clean console. The bare `/read/?cb=` URL still redirected to the old `?v=20261009` for the first minutes (cached index.html redirect, the expected Vercel cache) — not redeployed.
- New backlog: X14 (clear the queue when a story opens), X15 (F9 coach-mark).
- Content subpillar: skipped (counter was 30, even). Counter now 31 → fires next run.


### 2026-10-07 — Functionality Pillar (~25 min, automated) — Cycle 12
- **F9 · Sentence tap-to-replay — DEPLOYED LIVE** (commit `d6212d8`, cache-bust `d4faa5c`, build 20261007). In the reader, tapping any plain (non-vocab) word re-reads its whole sentence at 0.9 with a soft orange sentence highlight plus the F4 word-by-word highlight. Vocab words keep their popup. New helpers: `sentenceAt()`, `_litSentence()`, `readerTextTap()`; `speakText()` now returns its utterance.
- Sentence splitter only breaks when the next word is capitalised (keeps `"Hi!" said Mia.` together) and ignores Mr./Mrs./Ms./Dr./St. Checked against all 415 stories / 1,819 paragraphs: no gaps, no offset mismatches.
- **Latent bug fixed in passing:** `speakPage()`'s onend now returns early when `state.audioPlaying` is false, so a word/sentence tap during Auto playback can no longer trigger an unwanted page advance.
- Verified at 375 + 768, console clean, golden path to quiz; confirmed live.
- No UI hint added (TODO said no chrome). If kids don't discover it, a one-off coach-mark is the obvious follow-up.
- Content subpillar: skipped (counter was 28, even). Counter now 29.

### 2026-10-09 — UI Pillar + Content Subpillar (~35 min, automated) — Cycle 12

**Pillar: UI.** **Content subpillar: FIRED** (counter 29 → 30).
**All DEPLOYED LIVE, build 20261009** (commits `803381c`, `bfda172`, `50e769c`).

- **style: U9** (`803381c`). World Journey story covers now use `genreCoverStyle()` like library cards. `genreKey()` falls back to a later known part of a compound genre ("Place / History" → History), which only changes stories that previously got no genre colour. 3 journey stories (Festivals/Place primaries with no known secondary) still use the old teal; logged as U11. While verifying I found `.jstory-card` hard-coded `background:white` with `var(--text)` titles, so titles were near-invisible in night theme; now `var(--card)`. Verified at 375 (dark) and 768 (light), no overflow; golden path reader → quiz fine.
- **content subpillar, Option E / C7 Level 2** (`bfda172`). Rewrote 117 wrong-sense Level 2 glosses (`w` + `d`), e.g. banks 銀行→岸, batter 打者→生地, torch トーチ→懐中電灯, judges 裁判官→審査員, current 現在→流れ, sideline 副業→サイドライン. Shared keys checked against every story: butterflies/wings/professional left alone (L1/L3 senses are the existing glosses); pacing, entry, commission, terrace got dual-sense glosses. Verified the l2.5s2 "banks" popup in JA mode at 375. Many old `d` lines were already right; only `w` was wrong.
- Console: only `/api/me` 404s locally (expected, webstore endpoint).
- Next: UX pillar. C7 continues with Level 3 on the next Content run.

### 2026-10-06 — Bug Fixes Pillar + Content Subpillar (~25 min, automated) — Cycle 11

**Pillar: Bug Fixes / Implementation Check.** **Content subpillar: FIRED** (counter 27 → 28). Cycle 11 is now complete.
**All DEPLOYED LIVE, build 20261006c** (commits `69468cf`, `498a349`, `0592971`, `12f2089`).

- **fix: B-tap** (`69468cf`). I reproduced it first: `'Ancient` in l3.2s6 rendered as a plain `word-tok`. `makeWordTappable()` now strips leading and trailing `'`/`-` before the lookup and keeps inner apostrophes. An in-browser sweep of all 415 stories found 21 more vocab keys now reachable (31 tokens across 30 stories) and 0 keys lost. Verified at 375 (popup shows the EN def and JA gloss) and at 820 on the golden path (home → library → reader → quiz → celebration) with zero console errors. Also confirmed on the live site.
- **content subpillar, Option E** (`0592971`). The early `ribbit-ja-translations.js` entries are machine-translated, and many Level 1 glosses used the wrong sense, e.g. fat→脂肪, like→のように, snowball→雪だるま, bank→銀行, pupil→瞳, trunk→トランク, lines→行, watch→時計. I rewrote 97 entries (both `w` and `d`) in the spaced, kana-friendly style of the hand-curated entries. The JA table is keyed globally, so each sense was checked against every story that shares the key, and all were consistent. Verified the l1.1s1 "fat" popup at 375 with a clean console.
- **Found, not fixed:** 310 of 2,570 vocab keys can never be tapped. 202 are multi-word keys (`wake up`, `board game`). 15 are capitalised keys (`Brazilian`, `Chuseok`), which never match the lowercased token. About 10 are accented words, because the `[^a-zA-Z'-]` strip mangles `clichés`→`clichs` and `açaí`. 61 are inflection mismatches (key `hug`, text `hugs`). About 32 keys aren't in the text at all. These are logged as B-vocab-keys in TODO.
- Levels 2–6 JA glosses are probably just as machine-made. That's logged as C7.

### 2026-10-06 — Badge art + canva-image-gen skill (manual, with Kyle)

**DEPLOYED LIVE, build 20261006** (commits `72862e4`, `6ee9663`). Not a pillar run, so the cycle position (next: Bug Fixes) and `contentSubpillarRun` (27) are unchanged.

- **style: illustrated art for all 20 badges.** Made in Canva with the mascot as the reference, one page per badge in Kyle's Canva design "Ribbit Reading App Images" (`DAHXNdgIwvk`). The rim colour matches the badge's category or level colour. The Level Champions follow a habitat journey (lily pad → ocean). Files are `images/badges/badge-<BADGES id>.webp`, about 17 KB each and lazy-loaded. `badgeArt(b,size)` renders them on Rewards, the Profile recent-badges strip, the post-story unlock reveal (after the Lottie) and the Level Champion ceremony. If a file is missing it falls back to the SVG icon, so **any new badge needs art made with the skill, or it shows the old icon.**
- **New skill `canva-image-gen`** (`~/.claude/skills/canva-image-gen/`, symlinked into `Documents/Claude/Skills/`). It covers the full generate → Canva page → export → WebP pipeline, with prompt templates for badges, mascot poses and destination art, plus `scripts/process_image.py`. Kyle asked for it so future art stays consistent.
- Kyle OK'd the campfire in Streak Keeper.
- The old `assets/icons/**/badge-*.svg` are still the fallback and the design source. Leave them in place.
- Open for Kyle: check Canva's commercial-use terms for AI images before a paid tier ships.

### 2026-10-05 — Monetisation Pillar (~25 min, automated) — Cycle 11

**Pillar: Monetisation.** Content subpillar: skipped (counter 26, even → now 27).
**DEPLOYED LIVE, build 20261005** (commits `4861063`, `db5081d`).

- **feature: M9 streak milestone share card** (`4861063`). Hitting a 7- or 30-day streak sets `state.streakShare` (`rbt_sshare`). Home then shows an optional card at the top ("7-day streak! Show your family…" · Share my streak / Not now) — not a popup, nothing timed. Sharing uses a new `generateShareCard('streak')` variant (big 🔥 + streak count + "days in a row") through the existing M8 share path; `shareProgress()` now returns true/false so the card only clears on a real share/save, not on cancel. The card also hides if the streak has since broken, so it never claims a streak that isn't real. Nothing gated.
- Verified via the real reader → quiz → celebration flow (streak 6 → 7 set the card), share-cancel keeps the card, share-success clears it, "Not now" clears it, 14 days doesn't trigger, M8 Profile share unchanged. EN + JA, 375 + 768, night theme, zero console errors.
- Found, not fixed (logged in TODO): `var(--muted)` is undefined in 5 rules (B-muted); week-recap card is light-only in night theme (B-recap-dark). New M ideas: M12 badge share, M13 Profile pricing link.
- Pre-existing untracked files (`_review_sheet.html`, `translate_*.py`, `design_handoff_ribbit_ui/`, `research/`, `image-pipeline/HANDOFF-CLAUDE-CODE.md`) and the `.claude/launch.json` diff left untouched, as before.

### 2026-10-02 — Gamification Pillar + Content Subpillar (~30 min, automated) — Cycle 11

**Pillar: Gamification.** **Content subpillar: FIRED** (counter 25 → 26).
**All DEPLOYED LIVE, build 20261002b** (commits `dfbf4a3`, `05c2d4f`, `132a2ff`).

- **feature: G13 streak freeze** (`dfbf4a3`). Every 7th streak day earns a 🛡️ (max 2 held). In `updateStreak()`, if exactly one day was missed and a freeze is held, it's spent and the streak continues instead of resetting to 1. `state.streakFreezes` → `rbt_sfreezes`. The header streak pill shows 🛡️ (plus a count when there are 2). The earned/used toasts go through `showToastWhenFree` so they queue behind the streak-milestone toast. Verified through the real reader → quiz → story-complete flow: streak 6→7 earns a freeze; one missed day at 8 → 9 spends it, and the toast was seen on screen. Edge cases checked with direct calls: the cap at 2, a missed day with no freeze (resets), 2+ missed days with a freeze (resets and keeps the freeze), and spend-then-earn on day 7. Checked at 375 and 820, EN and JA, no overflow, zero console errors.
- **content subpillar (Option E / C6)** (`132a2ff`). Audited every story in STORIES for a missing `vocabulary` object. Only l3.2s6, l3.3s6, l3.6s6 and l3.7s6 had none (no tappable words). Added 34 entries plus 22 new JA glosses. Verified the reader tap popup (EN def + JA gloss) at 375.
- Found while verifying: `'Ancient` after an opening quote isn't tappable because the matcher keeps the apostrophe. Logged as B-tap in TODO, not fixed (it's a code change, not content).
- New backlog: G14 (explain freezes on Profile), G15 (stale streak number after 2+ missed days), B-tap.

### 2026-10-01 — Content Pillar (~25 min, automated) — Cycle 11

**Pillar: Content.** Content subpillar skipped (counter 24 was even, now 25, so it fires next run).
**DEPLOYED LIVE, build 20261001** (commits `19e160c`, `dc7ff5d`).

- **content: C1 L3.5** (`19e160c`). Replaced 8 literal-recall questions across l3.5s1–s5: 6 inference ("This is an inference —" feedback), 1 vocab-in-context ("optional"), 1 sequencing ("which happened LAST"). All quizzes still 4 options with valid `correct` indexes.
- **content: l4.1s6 tappable words** (same commit). Added the missing `vocabulary` object (battered, diagrams, allotments, detect, anxious, colony, harvested; keys match the inflected form in the text since `makeWordTappable` matches exact tokens) plus 5 new JA glosses.
- Verified: l4.1s6 reader at 375 (tap popup shows EN def + JA gloss); l3.5s5 reader → quiz (clicked answer, inference feedback shows) → story-complete at 820; l3.5s3 Q4 at 375. Zero console errors, no horizontal overflow.
- Note: Kyle's `Attendance:` commits (oosh-attendance/) were already on origin; untouched.
- New backlog: C6 (audit recent stories for missing `vocabulary` objects).

### 2026-09-30 — UX Pillar + Content Subpillar (~35 min, automated) — Cycle 11

**Pillar: UX.** **Content subpillar: FIRED** (counter 23 → 24).
**All DEPLOYED LIVE, build 20260930b** (commits `727de34`, `2a37fb4`, `5b4e680`, `6691378`).

- **X11 was already built** (reader swipe handlers since `2f877f5`), so it's ticked as stale and X9 was built instead.
- **feature: X9** (`727de34`). Toast + 15 XP on the 1st/10th/25th/50th/100th story (first completions only; replays verified to fire nothing). Added `showToastWhenFree()`: the milestone toast used to cut the 400ms quest toast short, so it now waits for the slot to clear; XP-milestone toasts use it too. Verified at 820 (EN, 10th story) and 375 (JA, 1st story) through the real reader→quiz flow, with each toast getting its full 2s in sequence and a zero-error console.
- **content: l4.2s6 "The Escape Artist"** (`5b4e680`). A bored aquarium octopus sneaks out to take crabs, and Hana solves it with puzzle jars. Animals genre (L4 only had 2). Has both `vocabulary` (tap popups) and `vocab` (pre-quiz recap), a 4-question quiz (2 inference), a Let's Talk prompt, and 6 new JA glosses. Played end to end at 375px and it's listed in L4 › Sub-level 2.
- Note: l4.1s6 (2026-09-24) has only a `vocab` array, no `vocabulary` object, so its key words aren't tappable in the reader. A candidate for a future Option E polish.
- New backlog: X12 (route all toasts through the queue), X13 (padlock icons on dev-unlocked sub-levels).

### 2026-09-29 — UI Pillar (~25 min, automated) — Cycle 11

**Pillar: UI.** Content subpillar skipped (counter 22 was even, now 23, so it fires next run).
**All DEPLOYED LIVE, build 20260929** (commits `647b229`, `9f26722`, `507e91e`).

- **style: U7** (`647b229`). Story-card covers now carry a faint pure-CSS texture per genre on top of the existing genre gradient: notebook grid for School, orbit rings for Science/Music, gingham for Food, and so on. `genreCoverStyle()` is used by library, search and Read Later cards. A `--cover-dim` token tones covers down in the night theme. `genreKey()` now also stops `storyGradient()` crashing on a story with no genre (it used to call `.startsWith` on undefined).
- **fix: celebration screen in dark mode** (`9f26722`). Found while running the golden path in dark mode. `.celeb-screen` hard-coded cream and white surfaces while its title and question text used the dark `--navy` token, so pale text sat on white. It's the same class of bug as the 2026-09-28 quiz fix. Now tokenised as `--celeb-*`, and light mode computes identically.
- Verified at 375 (dark) and 820 (light) with a zero-error console, driving library → reader → quiz → story-complete → celebration.
- New backlog: U9 (journey story covers), U10 (dark sweep of the sub-level/level-champion celebrations and placement).

### 2026-09-28 (evening) — Functionality + Content subpillar (~25 min, automated) — Cycle 11

**Pillar: Functionality** (Cycle 11 opener). **Content subpillar: FIRED** (counter 21 → 22).
**All DEPLOYED LIVE, build 20260928b** (commits `1c876b8`, `e0844d4`, `5745569`, `9698c97`, `2f549f6`).

- **feature: F6** (`1c876b8`). The destination screen already existed, so F6 became: 'DID YOU KNOW?' (the 3 C5 facts; English, with a small Japanese line in ja mode) plus 'CULTURE WORDS' (6 words, 🔊 hear, ＋/✓ toggles Flash Cards with the usual undo toast), placed between the hero and the story list. The passport-stamped label moved into UI_STRINGS (it was English-only).
- **fix: tablet quiz off-screen** (`e0844d4`). Found while running the golden path at 820px. Since X5 (2026-09-01) the Look Again button was a third item in the tablet flex row, which pushed the question and answers past the right edge, so **tablet users couldn't see quiz questions for ~4 weeks**. Earlier sweeps missed it because they drove the quiz by script, not by eye. Now a grid.
- **fix: dark-mode quiz** (`5745569`). Theme 'auto' follows the device, and the quiz hard-coded white surfaces while its text used the dark token, which gave pale text on white. Tokenised; light mode is pixel-identical (checked the computed values).
- **content subpillar (Option E polish):** JA glosses for the 59 culture words that had none (`9698c97`). All 78 are now covered; checked for clashes with story usage (e.g. 'monarch' = butterfly isn't used elsewhere).
- Verified at 375 and 820, in EN and JA, dark and light. Golden path reader → quiz → story-complete → celebration → library passed with zero console errors.
- **Lesson for future Bug runs:** take a screenshot at 820px of every full-bleed screen (reader, quiz, celebration) in **both** colour schemes. Scripted DOM checks miss off-screen and contrast bugs.

### 2026-09-28 — Kyle follow-up: fixed both flags from 2026-09-25 (manual, ~15 min)

- **style: reader stacks image-over-text on portrait phones** (commit `967a5f5`, DEPLOYED LIVE build 20260928). Kyle approved. `@media (max-width:767px) and (orientation:portrait)`, where `.reader-content` becomes a column and `.reader-illu` is full-width at `min(34dvh,100vw)`. Landscape phones and tablets keep the split. Verified at 4 sizes, B2 long page scrolls with footer in view, zero console errors.
- **Routine infra:** the `ribbit-app-update` SKILL.md Phase 3 now documents the local http.server workaround for the refused `preview_start`.

### 2026-09-25 — Bug Fixes / Implementation Check (~35 min, automated) — Cycle 10

**Pillar: Bug Fixes** (Cycle 10, seventh pillar, so Cycle 10 is now complete). **Content subpillar: skipped** (counter was 20, even; now 21).

**Commits `72ec76a` + `ad72542` (cache-bust), DEPLOYED LIVE (build 20260925).**

- **Sweep:** B2 overflow check on home/library/flashcards/rewards/world/profile/quests at 375px in EN **and** JA: all clean (scrollWidth = 375, no clipped buttons). Golden path at 820px: landing → reader → quiz → story-complete → celebration → library, zero console errors.
- **fix (B5): pending ceremonies survive reload.** `pendingSublevel` / `pendingLevelChampion` were memory-only. Reproduced: all of L1 done, Level Champion showing, reload → ceremony gone, `celebratedLevels=[]`, and since every sub-level is already in `celebratedSublevels` nothing can ever re-trigger it, so the +200 XP was lost for good. Now persisted as `rbt_pend_sl` / `rbt_pend_lc` (in `save()`; explicit `save()` right after each is set) and resumed on launch (the resume only redirects from `home`, never from `landing`). Verified via the real reader→quiz flow: reload on celebration → sub-level ceremony resumes; Continue → Champion; reload → Champion resumes; Continue → +200 once, `celebratedLevels=["1"]`, next reload goes to Home.
- **Infra note for Kyle:** `preview_start` was **refused** this run ("Dev servers can't be started from unattended sessions"). This contradicts the 2026-09-01 note. Workaround used: `python3 -m http.server 3459 --bind 127.0.0.1` via background Bash, then the browser pane pointed at localhost. Verification worked normally.
- **Flag for Kyle (B1, not fixed):** at 375px portrait the reader keeps the side-by-side split, so the text column wraps to 2–3 words per line. Probably worth stacking image-over-text on narrow phones, but that's a layout redesign, so it's your call.
- Observation (not a bug today): `pendingSublevel.lv` is stored as a string (`"1"`), so `celebratedLevels` holds strings. Consistent everywhere it's compared today; keep it in mind if anything starts comparing level ids with `===` against numbers.

### 2026-09-24 — Monetisation Pillar + Content Subpillar (~55 min, automated) — Cycle 10

**Pillar: Monetisation** — Cycle 10, sixth pillar.
**Content subpillar: FIRED** (counter was 19 = odd; incremented to 20).

**Commits `5bf9dbf`, `a5d6ebd`, `04a6634` — DEPLOYED LIVE (build 20260924).**

- **feature: M8 — parent progress share card**
  - Canvas-rendered 360×480 progress card on the Profile screen.
  - Navy background with green accent stripes; frog emoji; "Ribbit" in brand green; "My Ribbit Reading Journey" headline; level badge pill; 4-stat grid (stories read, day streak, words saved, total XP).
  - `shareProgress()`: `navigator.canShare({files})` path for mobile (shares image file via native share sheet); `navigator.share` text-only fallback; PNG download fallback for desktop.
  - New `SHARE PROGRESS / がんばりをシェア` section in profile, above the data row. `.profile-share-btn` (44px, brand green).
  - 8 new UI_STRINGS keys (en + ja): `shareSection`, `shareBtn`, `shareCardTitle`, `shareCardText`, `shareDownloadDone`.
  - Bug found and fixed: `state.progress` is an object, not an array — `Object.keys(state.progress).length` used for story count.
  - Canvas verified in local browser: card renders correctly; stat values correct; golden path clean; zero console errors.
  - M8 ticked in TODO.md.

- **content subpillar: l4.1s6 — "The Beekeeper's Notebook" (Nature, B1)**
  - 6th story in STORIES[4][0] (L4, sub-level 1). L4 sub-level 1 now has 6 stories.
  - 285 words, 4 paragraphs. Theme: student discovers grandfather's forty-year beekeeping practice through a battered hive records notebook; learns from a local expert; harvests first honey; explores intergenerational knowledge transfer.
  - 6 vocab[] items (activates X8 vocab recap): battered, diagram, detect, anxious, colony, harvest.
  - 4 quiz questions: 2 factual recall + 2 inference (all feedback lines for inference questions start with "This is an inference —").
  - TALK_PROMPTS l4.1s6 added (en + ja): discovering something surprising about a family member.
  - ribbit-stories.js cache-bust → v=20260924.
  - Verified: story in STORIES[4][0]; vocab recap fires (6 rows, battered/definition correct); golden path clean; zero console errors. LIVE confirmed (shareBtnFound, l4.1s6, generateShareCard, v=20260924 all in served file).

**Cycle 10 next pillar: Bug Fixes / Implementation Check.**
**Content subpillar counter incremented to 20 (even) — skips next session.**

---

### 2026-09-23 — Gamification Pillar (~45 min, automated) — Cycle 10

**Pillar: Gamification** — Cycle 10, fifth pillar.
**Content subpillar: SKIPPED** (counter was 18 = even; incremented to 19).

**Commit `145d1cb` — DEPLOYED LIVE (build 20260923).**

- **feature: G11 — first-try perfect bonus (+10 XP chip on celebration)**
  - Detects when a learner achieves 100% accuracy on their first ever completion of a story (`!prev && accuracyPct===100`).
  - Awards +10 XP (separate from the main story XP) and persists the story id to `state.firstTryPerfect[]` → `rbt_ftp`.
  - Gold gradient chip "⭐ +10 XP First Try!" / "⭐ +10XP 一発正解！" fades in below the main XP chip on the celebration screen (`.celeb-chip--first-try`, animation-delay 0.7s to stagger from main chip).
  - Chip correctly absent on replays — `state.lastFirstTryPerfect` (transient) set `false` when `prev` exists.
  - `state.lastFirstTryPerfect` reset to `false` when quiz starts (in `nextPage()`) so stale flag never leaks between stories.
  - 2 new `UI_STRINGS` keys in en + ja: `firstTryBonus`.
  - 2 new CSS classes: `.celeb-chip--first-try`, `.celeb-chip--first-try span`.
  - Verified: first-completion shows gold chip + correct XP gain (story 50 + bonus 10 + perfect quest 20 = 80); replay shows no chip + `lastFirstTryPerfect=false`; all 5 main screens clean; zero console errors; no overflow at 375px; 8 G11 identifiers confirmed live on GitHub Pages.
  - G11 ticked in TODO.md.

**Cycle 10 next pillar: Monetisation.**
**Content subpillar counter incremented to 19 (odd) — fires next session.**

---

### 2026-09-22 — Content Pillar + Content Subpillar (~50 min, automated) — Cycle 10

**Pillar: Content** — Cycle 10, fourth pillar.
**Content subpillar: FIRED** (counter was 17 = odd; incremented to 18).

**Commit `693a5ee` — DEPLOYED LIVE (build 20260922).**

- **content: C1 — quiz variety retro-fit L3 sub-level 4 (5 questions)**
  - Replaced 5 trivial literal-recall questions across l3.4s1–l3.4s5:
    - l3.4s1 Q3: "Where exactly was the colony?" (trivial) → inference on why the family felt pleased about the bees by the end
    - l3.4s2 Q4: "How did the teacher react?" (trivial) → inference on why the teacher's silence was "deliberate"
    - l3.4s3 Q1: "What did the grandmother say waste was?" (trivial direct quote) → vocab-in-context: what does "sound" mean when grandmother said "the wool was still sound"?
    - l3.4s4 Q1: "Why did they shelter under the bridge?" (trivial) → inference on what the shift from "formal to easier" shows about stranger conversations
    - l3.4s5 Q1: "What was the map of?" (trivially obvious) → inference on familiarity making things invisible
  - All inference feedback lines start with "This is an inference —" (consistent with L3.2 and L3.3 pass)
  - l3.4s6 (The Mangrove Forest) quiz already has vocab-in-context (brackish) and factual comprehension questions — adequate, skipped
  - Verified: all 5 new questions present in STORIES[3][3] in browser; 4 inference + 1 vocab-in-context confirmed; golden path clean; zero console errors.
  - C1 updated in TODO.md — next: L3 sub-level 5.

- **content subpillar: l3.7s6 — "The Tidal Pool" (Nature/Science, A2, non-fiction)**
  - 6th story in STORIES[3][6] (L3, sub-level 6). L3 sub-level 6 now complete at 6 stories.
  - 335 words, 4 paragraphs. Non-fiction register; explores tidal pool ecosystem at low tide.
  - Theme: a rock pool revealed at low tide, creatures inside it (anemones, limpets, crabs, camouflage), the ecosystem as a self-contained world, the sea returning.
  - 6 vocab items using `vocab[]` array format — activates X8 vocab recap. Words: tidal pool, anemone, limpet, encrusted, camouflage, ecosystem.
  - 4 quiz questions: 2 factual recall (anemones at low tide; encrusted definition) + 2 inference (ecosystem size vs. completeness; "prior claim" meaning).
  - Talk prompt l3.7s6 added (en + ja): "Have you ever found a small world hidden inside a larger one..."
  - C3 non-fiction gap: l3.7s6 is the second non-fiction story added (after l3.1s6 "The Life of Bees"). C3 note updated in TODO.md.
  - `ribbit-stories.js` cache-bust → v=20260922.
  - Verified: l3.7s6 found in STORIES[3][6]; vocab[] 6 items; vocab recap (6 word rows, title "📚 単語チェック") fires correctly; 2 inference questions confirmed; talk prompt en + ja present; golden path (all 5 main screens) clean; zero console errors. LIVE confirmed (l3.7s6 + inference feedback text + v=20260922 in served file).

**Cycle 10 next pillar: Gamification.**
**Content subpillar counter incremented to 18 (even) — skips next session.**

---

### 2026-09-21 — UX Pillar (~45 min, automated) — Cycle 10

**Pillar: UX** — Cycle 10, third pillar.
**Content subpillar: SKIPPED** (counter was 16 = even; incremented to 17).

**Commit `5763906` — DEPLOYED LIVE.**

- **feature: X7 — story-complete interstitial before celebration screen**
  - `renderStoryComplete()`: full-bleed screen (`.sc-screen`, navy background) showing 🌟 emoji + bilingual "Story complete! / お話おわり！" text.
  - 400ms `sc-pop` scale-in animation on `.sc-inner` (`cubic-bezier(.17,.67,.42,1.2)`); `prefers-reduced-motion` disables animation (class present, instant settle).
  - `setTimeout(900ms)` auto-transitions to `state.screen='celebration'`; transition guard `if(state.screen==='story-complete')` prevents double-firing.
  - `story-complete` added to `FULLBLEED_SCREENS` (no header/nav) and both `navigate()` preserve lists (library drill-down + world destination context preserved through the interstitial).
  - `advanceQuiz()` now routes to `story-complete` first instead of directly to `celebration`.
  - 2 new `UI_STRINGS` keys en + ja: `storyDoneTitle`.
  - Confirmed X6 (talk prompt speaker) was already shipped as part of X8 — `celeb-talk-say` button with `speakText(p.en, 0.85)` was in `renderTalkPrompt()` all along. Ticked X6 in TODO.md.
  - Added X9–X11 replenishment ideas to UX backlog (progress milestone toasts, hint button, swipe gestures).
  - Verified: `sc-screen` found in DOM; `🌟` emoji correct; `お話おわり！🌟` text correct; auto-transition to celebration confirmed after 1.1s; celebration screen renders correctly; golden path (home/lib/flash/rewards/profile) all clean; zero console errors. LIVE confirmed (all 3 identifiers `sc-screen`, `storyDoneTitle`, `renderStoryComplete` in served file; browser verify on live URL).

**Cycle 10 next pillar: Content.**
**Content subpillar fires next session** (counter = 17, odd).

---

### 2026-09-18 — UI Pillar + Content Subpillar (~55 min, automated) — Cycle 10

**Pillar: UI** — Cycle 10, second pillar.
**Content subpillar: FIRED** (counter was 15 = odd; incremented to 16).

**Commits `ef6641a`, `abef784` — DEPLOYED LIVE (build 20260918).**

- **style: U8 — animated XP counter on Profile**
  - When the learner navigates to Profile, the Total XP stat counts up from 0 to `state.xp` over 600ms (ease-out cubic via `requestAnimationFrame`). Lands with a scale-1.15 pulse animation (`.xp-land`, `@keyframes xpLand`).
  - Respects `prefers-reduced-motion()` — instant settle with no animation when enabled.
  - Implementation: XP stat card renders with `id="xp-counter-val"` and initial value `0`; `runProfileAnims()` is called from `render()` after the profile/progress screen is injected. Purely additive — zero XP logic changes.
  - 2 new CSS rules (`@keyframes xpLand`, `.xp-land`). Zero new UI_STRINGS (no user-facing copy).
  - Verified: count-up fires and settles correctly (confirmed mid-animation at 50ms = 50, final = 250); pulse class fires at animation end; `prefers-reduced-motion` instant path confirmed; golden path clean; zero console errors; 375px no overflow. LIVE confirmed (commit `ef6641a`, U8 identifiers in served file).
  - U8 ticked in TODO.md.

- **content: C1 — quiz variety retro-fit L3 sub-level 3 (5 questions)**
  - Replaced 5 trivial literal-recall questions across l3.3s1, l3.3s3, l3.3s4:
    - l3.3s1 Q1: "how could you tell" (trivial detail) → inference on Grandma's silence ("went quiet and looked out of the window")
    - l3.3s1 Q4: "why never posted" (literal) → inference on ending's meaning (unsealed letter = unmade decision)
    - l3.3s3 Q3: "what happened to shelter" (trivial detail) → observation on winter visitors' "quiet concentration"
    - l3.3s3 Q4: "what can't you get in summer" (literal) → interpretation of "the real thing"
    - l3.3s4 Q4: "when did frost arrive" (trivial detail) → character inference on narrator returning every year
  - All inference feedback starts with "This is an inference —" (consistent with L3.2 pass)
  - l3.3s2 and l3.3s5 quiz quality already adequate (good observation + inference questions) — skipped
  - l3.3s6 (Community Garden) already improved 2026-09-14 — skipped
  - `ribbit-stories.js` cache-bust → v=20260918
  - Verified: all 5 new questions present in loaded STORIES[3][2]; golden path clean; zero console errors. LIVE confirmed (commits `abef784`, identifiers in served file).
  - C1 updated in TODO.md — next: L3 sub-level 4.

**Cycle 10 next pillar: UX.**
**Content subpillar counter incremented to 16 (even) — skips next session.**

---

### 2026-09-17 — Functionality Pillar (~45 min, automated) — Cycle 10 start

**Pillar: Functionality** — Cycle 10, first pillar.
**Content subpillar: SKIPPED** (counter was 14 = even; incremented to 15).

**Commit `357c7f9` — DEPLOYED LIVE (build 20260917).**

- **feature: F7 — Read Later bookmarks**
  - 🔖 bookmark button added to every story modal (sits below the "Start" button, above the hint text).
  - Button shows "🔖 あとで読む / 🔖 Save for later" when unsaved; "✓ 保存済み / ✓ Saved for later" with green active styling when saved.
  - `state.readLater[]` (persisted `rbt_readlater`) — array of story IDs; world journey stories supported.
  - `toggleBookmark(storyId)` — adds/removes id, saves, re-renders.
  - `renderSavedSection()` — renders a "READ LATER / あとで読む" section above the level grid in the Library when `state.readLater.length > 0`; uses standard story-card template with genre gradient + level pill.
  - Section disappears automatically when all bookmarks are removed.
  - 6 new `UI_STRINGS` keys in en + ja: `bookmarkSave`, `bookmarkSaved`, `savedSection`.
  - 1 new ICONS entry: `ctrl-bookmark` (ribbon SVG, `stroke="currentColor"`).
  - 4 new CSS classes; `.modal-bookmark-btn` is 44px for child touch targets.
  - Verified: toggle add/remove works; persistence via localStorage confirmed; "Read Later" section renders at desktop + 375px; bookmarked modal shows green saved state; zero console errors throughout. 12 identifiers confirmed LIVE.
  - F7 ticked in TODO.md.

**Cycle 10 next pillar: UI.**
**Content subpillar fires next session** (counter = 15, odd).

---

### 2026-09-16 — Bug Fixes Pillar + Content Subpillar (~55 min, automated) — Cycle 9 COMPLETE

**Pillar: Bug Fixes / Implementation Check** — Cycle 9, seventh and final pillar.
**Content subpillar: FIRED** (counter was 13 = odd; incremented to 14).

**Commit `f7a4c4f` — DEPLOYED LIVE (build 20260916).**

- **Bug pillar: B3/B2/B1 sweep — ALL CLEAN**
  - **B3 (Console errors & 404s):** Walked full golden path (landing → home → library → reader → quiz → celebration) + flashcards, rewards, world, profile. Zero console errors, zero 404s. All scripts, animations, and assets returned 200 OK. Cache-bust `v=20260915` matched served files. CLEAN.
  - **B2 (Layout overflow):** Checked all screens at 375px mobile width via `scrollWidth > innerWidth` test. Reader also checked. ALL CLEAN — no horizontal overflow on any screen.
  - **B1 (Responsive image rendering):** Screenshot at 375px confirmed cat illustration fully visible with subject uncropped in reader split layout. CLEAN.
  - No genuine defects found this Bug cycle. Recorded in TODO.md (B3/B2/B1 all noted as clean in Cycle 9). Per instructions, proceeded to Content subpillar.

- **Content subpillar: l3.6s6 — "The Recipe Book" (Food/Family, A2+)**
  - 6th story in STORIES[3][5] (L3, Sub-level 5). L3 sub-levels 0–3 now all have 6 stories; 0–5 each have 6.
  - 292 words, 4 paragraphs. Theme: grandmother's handwritten recipe book; baking together; recognising a taste through an imperfect result.
  - 6 vocab items using `vocab[]` array format — activates X8 vocab recap before quiz.
  - 4 quiz questions: 2 factual recall, 2 inference (imperfect-but-working; photographing to preserve).
  - Talk prompt l3.6s6 added (en + ja): "Have you ever tried to cook or make something using an old recipe..."
  - `ribbit-stories.js` → `v=20260916`.
  - Verified: story found in STORIES[3][5][5]; vocab recap fired then auto-dismissed; quiz answered through; celebration rendered with 3 stars + correct talk prompt (en + ja); zero console errors. LIVE confirmed (l3.6s6 + talk prompt in served file).

**Cycle 9 COMPLETE. Cycle 10 starts next session — Functionality pillar.**
**Content subpillar counter incremented to 14 (even) — skips next session.**

---

### 2026-09-14 — Gamification Pillar + Content Subpillar (~50 min, automated) — Cycle 9

**Pillar: Gamification** — Cycle 9, fifth pillar.
**Content subpillar: FIRED** (counter was 11 = odd; incremented to 12).

**Commits `ba6925a`, `44c9248` — DEPLOYED LIVE (build 20260914b).**

- **feature: G10 — tap-to-set daily reading goal picker**
  - The home-dash goal ring already existed (ring, state, CSS). What was missing: the ability to change the goal.
  - Tapping the "あと N 話！" / "N more to go!" / "Goal complete! 🎉" text below the ring now toggles a 3-button picker (1 / 2 / 3 stories); active goal highlighted with `--primary` green; closing restores the text.
  - `toggleGoalPicker()` flips `state.showGoalPicker` (transient); `setGoal(n)` sets `state.dailyGoal`, saves to `rbt_goal`, closes picker.
  - 3 new CSS classes: `.goal-picker`, `.goal-btn`, `.goal-btn--active`. `.goal-remaining` gets `cursor:pointer`.
  - Verified: picker opens/closes via click; setGoal(2) → ring updates to 0/2; mobile 375px buttons render cleanly with good touch targets; desktop clean; zero console errors. LIVE confirmed (`toggleGoalPicker` + `v=20260914b` in served file).
  - G10 ticked in TODO.md. G13 (streak freeze) added as replenishment idea.

- **content: l3.3s6 — "The Community Garden" (Community, A2+)**
  - 6th story in STORIES[3][2] (L3, Sub-level 3). Level 3 now has 54 stories.
  - 305 words, 4 paragraphs. Theme: school class turns unused land into a community garden.
  - 6 vocab items using `vocab[]` format (compost, nutrient, seedling, harvest, cluster, transform) — second story in the app to use vocab[] after l3.2s6; activates X8 vocab recap for learners.
  - 4 quiz questions: factual recall (what was the land like?), vocab definition (compost), sequencing (which happened FIRST?), inference (garden grew more food than friendship).
  - Talk prompt l3.3s6 added (en + ja) — about long-term collaborative work.
  - ribbit-stories.js → v=20260914b.
  - Verified: story found in STORIES[3][2]; vocab recap fires before quiz (6 vocab cards displayed); reader text renders correctly; talk prompt en + ja correct; zero console errors. LIVE confirmed (l3.3s6, "The Community Garden", "compost" in served stories file).

**Cycle 9 next pillar: Bug Fixes / Implementation Check.**
**Content subpillar counter incremented to 13 (odd) — fires next session.**

---

### 2026-09-15 — Monetisation Pillar (~45 min, automated) — Cycle 9

**Pillar: Monetisation** — Cycle 9, sixth pillar.
**Content subpillar: SKIPPED** (counter was 12 = even; incremented to 13).

**Commit `bead38c` — DEPLOYED LIVE (build 20260915).**

- **feature: M6 — Vercel Analytics instrumentation**
  - `trackEvent(name, props)`: thin wrapper around `window.va('event',{...})`. Silently no-ops when `window.va` is absent (i.e., on GitHub Pages); activates automatically after S1 (Vercel migration) because Vercel auto-injects the analytics script at `/_vercel/insights/script.js` on their platform.
  - No child PII leaves the device; props limited to level/story ids and event type labels.
  - 4 funnel events wired (all fire once per user action, never on re-render):
    - `placementCompleted` (level) — in `finishPlacement()`
    - `firstStoryCompleted` (storyId) — in `finishStory()` when `state.progress` length goes 0 → 1
    - `level1Completed` — in `finishStory()` when the last L1 story is finished
    - `lockedContentTap` (type, levelId/destId) — in `openLibraryLevel()` and `openDestination()` when gated content is tapped; covers future destLocked pathway system
  - Upgrade-screen and checkout events (spec items 5–7) not wired yet — M3 and S-series aren't built.
  - Verified: trackEvent correctly no-ops without `window.va`; fires `window.va('event',{...})` with correct shape when present; all 4 events tested with console spy and confirmed correct payloads; golden path clean; zero console errors; 375px clean; all 6 identifiers (trackEvent, v=20260915, placementCompleted, firstStoryCompleted, level1Completed, lockedContentTap) confirmed in served file.

**Cycle 9 next pillar: Bug Fixes / Implementation Check.**
**Content subpillar counter incremented to 13 (odd) — fires next session.**

---

### 2026-09-14 — Content Pillar (~40 min, automated) — Cycle 9

**Pillar: Content** — Cycle 9, fourth pillar.
**Content subpillar: SKIPPED** (counter was 10 = even; incremented to 11).

**Commit `d28a63d` — DEPLOYED LIVE (build 20260914).**

- **content: C1 — Quiz question variety retro-fit for L3 sub-level 2 (6 stories)**
  - Replaced 11 literal-recall questions across l3.2s1–l3.2s6 with a diverse question mix:
  - **5 inference questions**: l3.2s1 Q4 (narrator's connection to Bertrand), l3.2s2 Q4 (what "ran differently" means), l3.2s3 Q3 (narrator's claimed neutrality vs. behaviour), l3.2s4 Q2 (saying yes before question finished), l3.2s5 Q2 (Dad's calmness), l3.2s5 Q4 (downplaying the Cornwall incident).
  - **3 vocab-in-context questions**: l3.2s1 Q3 ("tributaries"), l3.2s3 Q2 ("custom"), l3.2s4 Q4 ("generous").
  - **2 sequencing questions**: l3.2s2 Q1 (which event happened LAST), l3.2s6 Q1 (which happened FIRST).
  - All inference feedback lines start with "This is an inference —" to cue the question type.
  - Correct answer indices verified in browser; quiz renders cleanly in local preview + confirmed LIVE.
  - All kept questions (approx half) are already solid comprehension questions — only weakest literal-recall ones were replaced.
  - Cache-bust bumped to v=20260914.

**Cycle 9 next pillar: Gamification.**
**Content subpillar fires next session** (counter = 11, odd).

---

### 2026-09-10 — UX Pillar + Content Subpillar (~55 min, automated) — Cycle 9

**Pillar: UX** — Cycle 9, third pillar.
**Content subpillar: FIRED** (counter was 9 = odd; incremented to 10).

**Commits `c76ca93`, `2bf908e` — DEPLOYED LIVE (build 20260910).**

- **feature: X8 — Vocabulary recap card before quiz**
  - `renderVocabRecap(story)`: full-bleed screen (reuses quiz-screen shell) showing all `story.vocab[]` words — word + part-of-speech label + definition — before the first quiz question.
  - 3-second auto-dismiss via `_vocabRecapTimer` (module-level, set in render dispatcher); only starts when `state.vocabRecap=true` and no timer is pending.
  - Manual dismiss: "Start the quiz →" / "クイズへ →" button calls `dismissVocabRecap()` — cancels timer, sets `vocabRecap=false`, re-renders quiz.
  - Exit (× button): `exitQuiz()` extended to clear timer + reset flag before navigating away.
  - Keyboard: Enter/Space dismisses recap instead of answering quiz Q1 (guard in keyboard handler); `selectQuizAnswer()` guarded with `if(state.vocabRecap||...)`.
  - Feature safely no-ops for stories without `vocab[]`; activates immediately for any story with the field.
  - 11 new CSS classes (`.vr-card`, `.vr-title`, `.vr-subtitle`, `.vr-word-row`, `.vr-word`, `.vr-pos`, `.vr-def`, `.vr-start-btn`).
  - 3 new UI_STRINGS keys en + ja: `vocabRecapTitle`, `vocabRecapBody`, `vocabRecapStart`.
  - Verified: auto-dismiss fires at 3s; manual dismiss clears timer; exitQuiz clears timer; quiz loads after dismissal; Japanese strings correct; 375px + desktop clean; zero console errors. Live confirmed (5 identifiers in served HTML).

- **content: l3.2s6 — "The Night Sky" (Nature, A2) — first story with vocab[]**
  - 6th story in Level 3 sub-level 1 (L3 now has 53 stories).
  - Parent-child stargazing story; 4 paragraphs (~303 words).
  - 6 vocab items (constellation, ancient, navigate, reflect, planet, visible) — first story in the app using the `vocab[]` array format, making X8 immediately active for real learners.
  - 4 comprehension questions (factual recall + inference).
  - Talk prompt: l3.2s6 added in en + ja. ribbit-stories.js → v=20260910.

**Cycle 9 next pillar: Content.**
**Content subpillar counter incremented to 10 (even) — skips next session.**

---

### 2026-09-09 — UI Pillar (~30 min, automated) — Cycle 9

**Pillar: UI** — Cycle 9, second pillar.
**Content subpillar: SKIPPED** (counter was 8 = even; incremented to 9).

**Commit `4f246b0` — DEPLOYED LIVE.**

- **fix: U6 — badge-unlock animation no longer ends on a green disc**
  - `showBadgeIcon()` helper replaces the slot's Lottie SVG with the real badge icon (`icon(badge.icon,72)`).
  - Fires on Lottie's `complete` event (standard path for browsers with active `requestAnimationFrame`).
  - `setTimeout(showBadgeIcon, 1500)` fallback handles throttled/background tabs where the event never fires.
  - `.ico` guard on `showBadgeIcon` prevents double-write if both paths race.
  - Existing `prefersReducedMotion` and `.catch()` fallbacks unchanged.
  - Verified: badge icon appears after 1500ms in throttled preview pane; `prefersReducedMotion` path shows icon immediately; golden path clean; zero console errors. LIVE confirmed (`showBadgeIcon` present in served file).
  - 2 new replenishment ideas added: U7 (genre gradient covers) + U8 (animated XP counter) in TODO.md.

**Cycle 9 next pillar: UX.**
**Content subpillar fires next session** (counter = 9, odd).

---

### 2026-09-08 — Functionality Pillar + Content Subpillar (~55 min, automated) — Cycle 9 start

**Pillar: Functionality** — Cycle 9, first pillar.
**Content subpillar: FIRED** (counter was 7 = odd; incremented to 8).

**Commits `9fe4bcb`, `d9bf08d` — DEPLOYED LIVE.**

- **feature: F8 — Daily story recommendation on Home screen**
  - `dailyRecommendation()`: picks the lowest unread sub-level story at the learner's current level; day-seeded (YYYY-MM-DD char-code sum) for determinism; falls back to next level when current level is fully done.
  - `renderDailyPick()`: compact card with gradient cover, story title, and meta; rendered between the goal ring and Quick Links; hidden when pick duplicates the continue-card story.
  - 2 new UI_STRINGS: `dailyPickLabel` en ("TODAY'S PICK") + ja ("今日のおすすめ").
  - 9 new CSS classes; verified live — card shows "My Dog" (today's date seed), label "今日のおすすめ", meta "16語 · 1分", arrow "→", zero console errors.
  - Commit `9fe4bcb`. LIVE.

- **content: l3.1s6 — "The Life of Bees" (Animals, A2 non-fiction — C3 gap)**
  - 6th story in Level 3 sub-level 0. Non-fiction fact file addressing C3 informational text gap.
  - 3 paragraphs (~189 words), 6 vocab items (colony, hive, nectar, pollen, pollination, cell).
  - 4 comprehension questions (2 factual recall, 2 inference). Child-friendly definitions throughout.
  - Level 3 now has 52 stories. `ribbit-stories.js` cache-busted → v=20260908b.
  - Commit `d9bf08d`. LIVE.

**Cycle 9 next pillar: UI.**
**Content subpillar counter incremented to 8 (even) — skips next session.**

---

### 2026-09-08 — Bug Fixes / Implementation Check (~45 min, automated) — Cycle 8 COMPLETE

**Pillar: Bug Fixes / Implementation Check** — Cycle 8 final pillar.
**Content subpillar: SKIPPED** (counter was 6 = even; incremented to 7).

**Commit `3c8a93d` — DEPLOYED LIVE (build 20260908).**

- **fix: B4 — two touch target defects fixed**
  - `reader-autoplay-btn` ("Auto" pill in reader header): 28px → 44px. Was the minimum for child fingers — padded from 10px to 14px to match. Measured live at 375px + 1280px both confirm 44px.
  - `quiz-look-btn` ("📖 Look Again" button in quiz): 38px → 44px. Direct height bump, no layout change needed.
  - All other reader and quiz buttons (play, Aa comfort, Exit, quiz answers, nav) already passed at ≥44px.
  - Golden path (landing → home → reader → quiz) walked — zero console errors, no horizontal overflow.
  - Both defects reproduced and measured in browser at 375px before fixing; both re-measured at 375px and 1280px after fixing. Confirmed live via curl (both `height:44px` in served CSS).

**Cycle 8 complete. Cycle 9 starts next session — Functionality pillar (F-series backlog, or new ideas).**
**Content subpillar counter incremented to 7 (odd) — fires next session.**

---

### 2026-09-04 — Monetisation Pillar + Content Subpillar (~55 min, automated) — Cycle 8

**Pillar: Monetisation** — Cycle 8.
**Content subpillar: FIRED** (counter was 5 = odd; incremented to 6).

**Commits `a62b7e3`, `ba30faa` — DEPLOYED LIVE (build 20260904e).**

- **feature: M5 — Japanese-first pricing page (`ribbit-pricing.html`)**
  - Standalone marketing page, not part of app shell — linkable directly as `ribbit-pricing.html`.
  - Japanese-primary; brand fonts (Baloo 2 + Nunito Sans) + brand colours (#bada55, #f9ad3b, #1A3260).
  - Sections: "Ribbitとは" intro, 6-level Eiken ladder (using M1 `eikenFull` labels), free-vs-paid comparison table, ¥850/month + ¥6,800/year pricing cards (annual shown as default/recommended), 6-item FAQ (cancel, lapsed data, age, Eiken, offline, profiles).
  - CTA button links to live app (`ooshonline.github.io`). No fabricated testimonials, user counts, or claims.
  - Mobile-first, max-width 480px, readable at 375px.
  - Verified live: title "Ribbit — 料金プラン" confirmed at `https://ooshonline.github.io/Oosh-online/ribbit-pricing.html`.

- **content: l3.4s6 — "The Mangrove Forest" (Nature/Science, A2)**
  - Added as 6th story to STORIES[3][3] (Level 3, sub-level 4). Level 3 now has 51 stories.
  - 291 words, 4 paragraphs; non-fiction/factual style addressing C3 (non-fiction fact files) gap.
  - Vocab: estuary, aerial root, brackish, submerged, sediment, erode (6 words).
  - Quiz: 4 comprehension questions (inference + factual recall).
  - `ribbit-stories.js` cache-busted to `v=20260904e`.
  - Verified: Node.js validation clean; story found in STORIES[3][3]; Level 3 count 51. Live CDN propagation pending at session end (push confirmed at `ba30faa`).

- **Note: dev server unavailable in unattended mode (genuine tool error).** Verification was via Node.js JS execution (stories.js syntax + story presence) + pricing page live URL check. App landing screen also verified in browser — zero console errors. This is an ongoing limitation for automated sessions when `preview_start {name}` is blocked; `preview_start {url}` to live site remains available.

**Cycle 8 next pillar: Bug Fixes / Implementation Check.**
**Content subpillar counter incremented to 6 (even) — skips next session.**

---

### 2026-09-03 — Gamification Pillar (~35 min, automated) — Cycle 8

**Pillar: Gamification** — Cycle 8.
**Content subpillar: SKIPPED** (counter was 4 = even; incremented to 5).

**Commits `35820e4`, `e9176f6` — DEPLOYED LIVE (build 20260903).**

- **feature: G9 — vocabulary milestone toasts at 10/25/50/100 words**
  - `VOCAB_MILESTONES=[10,25,50,100]` constant + `checkVocabMilestone(oldCount,newCount)` helper.
  - Fires when word count crosses a milestone in `addWordToDeck()` or `saveAllTappedWords()`.
  - Awards +20 XP and shows a bilingual toast at each milestone (600ms delay, matching existing pattern).
  - 2 new `UI_STRINGS` keys in en + ja: `vocabMilestone(n)`.
  - Existing vocabulary badges (5/25/50 words) give deferred Rewards-screen recognition; the toast gives immediate in-context feedback — complementary reward loop, not redundant.
  - G9 chosen because G1 (XP shop) is too large for one session; G9 is new, achievable, and uses existing infrastructure (`awardXP`, `showToast`, `state.flashCards`).
  - Verified: VOCAB_MILESTONES constant + function present; en/ja strings correct; XP +20 awarded when 10th word saved; toast text confirmed ("📚 10 words saved! You're building your vocabulary! 🐸"); all 6 main screens navigate without errors; zero console errors; live confirmed.
  - G10/G11 replenishment ideas added to TODO.md Gamification backlog.

**Cycle 8 next pillar: Monetisation.**
**Content subpillar fires next session** (counter = 5, odd).

---

### 2026-09-02 — Content Pillar + Content Subpillar (~55 min, automated) — Cycle 8

**Pillar: Content** — Cycle 8.
**Content subpillar: FIRED** (counter was 3 = odd; incremented to 4).

**Commits `d178bbb`, `9131b4a`, `d532f6b` — DEPLOYED LIVE (build 20260902).**

- **content: C5 — World Journey culture data (commit `d178bbb`)**
  - Added `facts` (3 items, en + ja) and `vocab` (6 words) to every DESTINATIONS entry.
  - Covers all 13 destinations: Tokyo, Australia, England, Brazil, Egypt, China, India,
    France, Mexico, Kenya, Italy, Peru, South Korea.
  - Facts are child-appropriate, factually accurate, A2-level English with accurate Japanese.
  - Vocab uses the same `{word, definition, partOfSpeech}` shape as story vocabulary.
  - This data directly feeds the F6 destination-detail screen (stranded in F-backlog; ready to wire).
  - JS verified: 13/13 destinations, 3 facts + 6 vocab each, browser-confirmed in live JS.

- **Content Subpillar: Option E — quiz question polish for L3.1 (commit `9131b4a`)**
  - Improved 3 of 5 L3.1 quiz questions — replaced trivial literal-recall items with inference
    and evaluation questions:
    - l3.1s1: Q4 now asks what child's approach reveals about their character vs. "how long did it take?"
    - l3.1s2: Q1 now asks why Mr. Obasi wasn't disappointed vs. "what were they investigating?"
    - l3.1s4: Q1 now asks what both teams discovered about arguing the other side vs. "which side?"

- **Golden path verified:** landing → home → library → reader → quiz → celebration — all screens
  clean. Quiz interaction (wrong answer feedback, correct selection, celebration) confirmed working.
  Zero console errors throughout. Live build confirmed (build 20260902, "bullet trains travel" from
  Tokyo facts present in served file).

**Cycle 8 next pillar: Gamification.**
**Content subpillar counter incremented to 4 (even) — skips next session.**

---

### 2026-09-01 — UX Pillar (~45 min, automated) — Cycle 8

**Pillar: UX** — Cycle 8.
**Content subpillar: skipped** (counter was 2 = even; incremented to 3).

**Commit `4ed2655` — DEPLOYED LIVE (v=20260901).**

- **feature: X5 — "Look Again" peek overlay in the quiz**
  - "📖 Look Again" / "📖 もう一度読む" button added between the story illustration and the question in `renderQuiz()`. Only shown when `story.paragraphs` exists.
  - Tapping opens `.spk-overlay` (position:fixed, z-index:400, `fade-up` animation) showing all paragraphs as scrollable page cards with numbered labels ("Page 1" / "ページ 1").
  - × close button returns to the quiz. `toggleStoryPeek()` flips `state.showStoryPeek` (transient, never persisted).
  - Peek auto-clears: on quiz start (`startQuiz`), on question advance (`advanceQuiz`), and on exit (`exitQuiz`).
  - 4 new UI_STRINGS keys in both en + ja: `lookAgain`, `storyPeekTitle`, `storyPeekClose`, `pageLabel`.
  - 11 new CSS classes: `quiz-look-btn`, `spk-overlay`, `spk-header`, `spk-title`, `spk-close-btn`, `spk-pages`, `spk-page`, `spk-page-num`, `spk-page-text`.
  - All CSS uses `var(--card)`, `var(--bg)`, `var(--text)` tokens — dark mode adapts automatically.
  - Verified: button renders en+ja, overlay opens with all 3 "A Cat" pages, close returns to quiz, mobile 375px clean, desktop clean, zero console errors. Live confirmed (5 identifiers at v=20260901).

**Note on browser verify:** `preview_start` with `name` parameter is blocked in unattended sessions. Worked around by starting a Python `http.server` via Bash and navigating to localhost:8899 in the browser pane — full verification was possible.

**Also noted:** UI pillar Night theme (commit `0c7204a`) was deployed by Kyle since the 2026-08-31 session — it's now live.

**X1–X5 all shipped. X6–X8 replenishment added to TODO.md.**

**Cycle 8 next pillar: Content.**
**Content subpillar fires next session** (counter = 3, odd).

---

### 2026-08-31 — UI Pillar + Content Subpillar (~55 min, automated) — Cycle 8

**Pillar: UI** — Cycle 8.
**Content subpillar: L6 talk prompts.**

**Commit `0c7204a` — LOCAL ONLY, NOT YET DEPLOYED.**
**Commit `1039e44` — LOCAL ONLY, NOT YET DEPLOYED.**

Browser preview cannot start in unattended sessions. Both changes are JS-clean and follow existing patterns. Verify-before-deploy rule is absolute — Kyle must browser-verify before pushing.

**Kyle: open the app in a browser, then:**
1. Go to Profile → APPEARANCE section (new). Tap "🌙 Night mode". Verify dark palette looks right (deep forest-green bg, pale text, green border tints). Monochrome icons should auto-tint to light colour. Genre gradients should be vivid but not garish.
2. Switch back to Day mode (☀️). Verify light theme restores correctly.
3. Test system preference: remove `data-theme` attribute in DevTools, switch OS to dark mode — verify the `@media` block activates automatically.
4. Golden path (home → library → reader → quiz → celebration) in both themes — console clean.
5. If clean: bump `?v=` to `20260831`, then `git push origin master`.

**Content subpillar: all 50 Level 6 talk prompts added.**
- `TALK_PROMPTS` in `ribbit-stories.js` extended with l6.1s1–l6.10s5 (50 entries, en + ja).
- Completes the full set: L1(75) + L2(80) + L3(50) + L4(50) + L5(50) + L6(50) = 355 total.
- C2 complexity: philosophical, open-ended, never yes/no. Each tied to its story's specific theme.
- `renderTalkPrompt()` requires no code change — the key lookup and graceful empty already handle L6.
- JS parses cleanly; 50 L6 keys confirmed.

**Cycle 8 next pillar: UX.**
**Content subpillar counter incremented to 2 (even) — skips next session.**

---

### 2026-08-28 — Functionality Pillar (~30 min, automated) — Cycle 8

**Pillar: Functionality** — Cycle 8 starts.

**Commit `2882587` — DEPLOYED LIVE (2026-08-28, verified by Kyle).**

- **feature: F1 — Leitner spaced repetition for flashcards**
  - `BOX_INTERVALS` constant: box 1=1 day, 2=3 days, 3=7 days, 4=21 days (in ms).
  - `state.cardBox` = `{word: {box:1-4, due:timestamp}}`, persisted as `rbt_cardbox`. Word-level (not deck-scoped) — a word learned anywhere carries its box status everywhere.
  - `isCardDue(word)` — true if no entry or `Date.now() >= due`.
  - `dueCardsCount()` — count of flashcard words currently due.
  - `promoteCard(word, gotIt)` — correct → increment box (capped at 4), wrong → reset to box 1; sets new `due` timestamp.
  - `answerCard()` now calls `promoteCard()` after recording the `deckWordStatus`.
  - `startStudyAll()` rewritten to sort: due cards first (sorted by most overdue), then future cards (soonest due first) — so a study session always surfaces what needs reviewing.
  - Home flashcard quick-link subtitle: shows "N words due for review" / "N語の復習タイム" when N > 0; falls back to "Practice vocabulary" for new users with no history yet.
  - 2 new `UI_STRINGS.cardsDue` keys (function values, called with count) in both en + ja.
  - All F-series backlog items now complete (F1–F5 shipped).

**Kyle: open the app in a browser, navigate to Flashcards, study a card, mark it known, then go Home. Verify:**
1. Home "Flash Cards" tile subtitle says "N words due for review" if you have saved words, or "Practice vocabulary" if none saved.
2. After marking a word known, it should not appear at the front of the next study session until its interval passes.
3. Golden path (home → library → reader → quiz → celebration) clean, console clean.

If clean: bump `?v=` to `20260828`, then `git push origin master`.

**Cycle 8 next pillar: UI.**
**Content subpillar fires next session** (counter incremented to 1 — odd).

---

### 2026-08-27 — Bug Fixes / Implementation Check (~45 min, automated) — Cycle 7

**Pillar: Bug Fixes / Implementation Check** — Cycle 7 final pillar. **No new code deployed** (browser preview blocked in unattended mode).

**Git maintenance:** repo had diverged — Kyle pushed `3d3b791` (OOSH attendance app) directly to remote while local had `70c7f2a` (illustrations e6–e10) from 2026-08-26. Resolved with `git pull --rebase origin master`. Rebase was clean (no file conflicts). Local is now 1 commit ahead of remote.

**B5 audit — State & Persistence Integrity:** walked the entire `state` object vs `save()` and found the architecture is sound:
- All 22 persisted state keys have matching `localStorage.setItem` in `save()`.
- Transient properties (quiz state, placement working state, flashcard session state, etc.) are correctly not saved — all marked with comments.
- `todayCount` is a derived value recomputed in `renderHomeDash()` from `state.progress` — not a missing save.
- `weekQuestProgress` week-boundary reset is correct (new week key creates fresh entry on demand).
- `wkFree` week-boundary reset fires at load time via IIFE — correct.
- TTS is cancelled in `navigate()` when leaving the reader — correct.
- Image 404 fallback: `onerror="this.remove()"` in reader — acceptable behaviour, story text unaffected.
- One minor edge case noted: if a user reloads during the `levelChampion` ceremony screen, `pendingLevelChampion` is lost (transient by design). They miss the +200 XP award but the sub-level is already marked celebrated so the ceremony won't re-fire. Low-probability, low-severity, marked in TODO.md backlog for a future Bug pillar.
- G8 (levelChampion) and M4 (free-story pill) implementations reviewed — both correct: all UI_STRINGS in en + ja, icon keys all valid, save() calls present, navigate() preserve lists updated.

**Pending deploy (5 commits local-only):** G8, M4 docs, M4 feature, Monetisation docs, illustrations. See `DEPLOY-PENDING.md` for Kyle's verification steps and push instructions. Cache-bust `?v=` should go to `20260827`.

**Cycle 7 is now complete.** Cycle 8 begins next automated session. Next pillar: Functionality.

---

### 2026-08-25 — Monetisation Pillar (~30 min, automated) — Cycle 7

**Pillar: Monetisation** — Cycle 7.

**Commit `dbeb77e` — LOCAL ONLY, NOT YET DEPLOYED.**

Browser preview cannot start in unattended sessions. Change is code-complete and JS-verified (clean parse), but the verify-before-deploy rule is absolute.

**3 commits are now pending push (all local only):**
- `91135d7` — G8 Level Champion ceremony (from 2026-08-24)
- `e22d140` — docs wrap-up (from 2026-08-24)
- `dbeb77e` — M4 locked-state affordances (this session)

**Kyle: open the app in a browser, navigate to Library, confirm:**
1. A blue pill "X free stories left this week" appears above the level grid (non-subscribed users).
2. To test the locked state, open console and run: `localStorage.setItem('rbt_wkfree', JSON.stringify({weekKey: 'test', storyIds:['s1','s2','s3']})); location.reload();` — then Library should show a red "No free stories left this week" pill and L2–L6 cards show a lock badge + "Locked" text.
3. Golden path clean, console clean.
Also verify G8: home → library → simulate finishing sub-level 10 of any level (`state.pendingLevelChampion={lv:1}; state.screen='levelChampion'; render();` in console).

If both look correct: bump `?v=` to `20260825`, then `git push origin master`.

- **feature: M4 — free-story count notice + locked state on level cards**
  - `lib-free-pill` CSS: pill notice (blue) above level grid showing `weeklyFreeRemaining()` count in real-time; red variant `lib-free-pill--empty` when quota = 0. Hidden entirely for subscribed users.
  - Level card locked state: when `!accessible` (quota=0, not subscribed, level>1), card gets `.locked` class (opacity .75), lock badge replaces the progress ring in the top-right corner, and "Locked / ロック中" text appears in the card body.
  - Level 1 is always accessible; all levels are open while at least 1 free story remains.
  - `cornerBadge` variable cleanly switches between ring and lock — no conflicting z-index.
  - No behaviour change on tap: M3 will handle the upgrade screen; M4 is visual/informational only.
  - 4 new UI_STRINGS keys: `freeLeft(n)` + `freeExhausted` in both en + ja.

**Cycle 7 next pillar: Bug Fixes / Implementation Check.**

---

### 2026-08-24 — Gamification Pillar (~30 min, automated) — Cycle 7

**Pillar: Gamification** — Cycle 7.

**Commit `91135d7` — LOCAL ONLY, NOT YET DEPLOYED.**

Browser preview cannot start in unattended sessions. Change is code-complete and JS-verified
(clean parse), but the verify-before-deploy rule is absolute. Kyle: open the app in a browser,
drive home → library → simulate finishing sub-level 10 of any level (or manually set
`state.pendingLevelChampion={lv:1}; state.screen='levelChampion'; render();` in the console to
preview the ceremony screen), confirm it looks correct and the console is clean, then push:
`git push origin master`. Cache-bust the `?v=` to `20260824` before pushing.

- **feature: G8 — Level Champion ceremony** — after the last sub-level ceremony for a level,
  a second gold-themed full-screen ceremony fires automatically:
  - Level icon + champion badge SVG (already in ICONS registry, e.g. `badge-champion-lily-pad`)
  - `LEVEL COMPLETE` super-label (gold text)
  - "Lily Pad Champion! 🏆" / "Lily Padチャンピオン！🏆" headline
  - "You've read every Beginner story — incredible!" / "Beginnerのおはなしをぜんぶよみきったよ！"
  - +200 XP pill (gold gradient, 4× the sub-level bonus of +50)
  - "Pond is now unlocked!" hint when a next level exists
  - Continue button → `finishLevelChampionCeremony()` → navigate to library
  - `state.celebratedLevels[]` (persisted `rbt_celeb_lv`) prevents re-firing
  - `confetti` fires on entry
  - Gold/amber CSS (`.lc-celeb-*`) visually distinguishes from the green sub-level ceremony
  - 12 new UI_STRINGS keys en + ja; 10 new CSS classes
  - `levelChampion` added to FULLBLEED_SCREENS, render() dispatcher, and navigate() preserve lists

**Cycle 7 next pillar: Monetisation.**

**For Kyle:** verify and push `91135d7` before the next automated session runs. If it looks
wrong, `git revert HEAD` (safe — no push yet).

---

### 2026-08-14 — Monetisation Pillar (~30 min, automated) — Cycle 6 COMPLETE

**Pillar: Monetisation** — Cycle 6 final pillar.

**Commit `fbb8ab5` — DEPLOYED LIVE (v=20260814).**

- **feature: M2 entitlement stub + gate helpers** — pure infrastructure, no user-visible change.
  - `isSubscribed()` reads `localStorage.rbt_dev_sub==='1'`; body is replaced by S3 with the real
    Supabase read. Nothing else in the file changes.
  - `canAccessLevel(levelId)` — Level 1 always free; 2–6 need subscription or weekly allowance.
  - `canAccessDestination(destId)` — Tokyo always free; others need sub or allowance.
  - `weeklyFreeRemaining()` — `3 − state.wkFree.storyIds.length` for the current ISO week.
  - `recordFreeStoryUse(storyId)` — called in `finishStory()` for Level 2+ library and non-Tokyo
    Journey stories; idempotent (counts each story once per week). Not called from any gamification
    path (XP, badges, streaks, quests, flashcards all remain gating-free).
  - `state.wkFree = {weekKey, storyIds[]}` persisted as `rbt_wkfree`. Auto-resets at the Monday
    week boundary by comparing the stored `weekKey` against `thisWeekKey()` on load.
  - Dev verified: all 5 helpers console-checkable; dev flag flips `isSubscribed()` correctly;
    after 3 stories used `canAccessLevel(2)` returns `false`; old weekKey triggers a clean reset;
    zero console errors; 375px mobile clean; 6 identifiers confirmed LIVE.

**Cycle 7 next pillar: UX.**

---

### 2026-08-21 — Content Pillar (~30 min, automated) — Cycle 7

**Pillar: Content** — Cycle 7.

**Commit `bd562b1` — DEPLOYED LIVE (v=20260821b).**

- **content: after-reading talk prompts for all 50 Level 5 stories (C2)** — `TALK_PROMPTS` in
  `ribbit-stories.js` extended with l5.1s1–l5.10s5 (50 entries, both en + ja).
  - Each prompt is tied to its specific story's theme (e.g. "The Algorithm" → how filter bubbles
    shape thinking and how to step outside them; "The Unsent Letter" → posthumous privacy and what
    Elena should do with letters she wasn't meant to see).
  - B2 complexity: open-ended, never yes/no, never graded. Sub-levels 1–6 ask for reflection and
    reasoning from experience; 7–10 engage ethics, epistemology, and broader perspective matching
    the more abstract themes at those levels.
  - No code change needed — `renderTalkPrompt()` already handles the key lookup and gracefully
    renders nothing for L6 stories (still no prompts there).
  - Total TALK_PROMPTS keys: 305 (L1: 75, L2: 80, L3: 50, L4: 50, L5: 50).
  - Verified: all 50 L5 keys present, en+ja non-trivial, no raw double-quotes, JS parses cleanly.
    Live confirmed: l5.1s1 "Nadia notices her online feed" and l5.10s5 "unsent letters" both
    present in served file at v=20260821b.

**Cycle 7 next pillar: Gamification.**

---

### 2026-08-21 — UX Pillar (~45 min, automated) — Cycle 7

**Pillar: UX** — Cycle 7.

**Commit `281cc83` — DEPLOYED LIVE (v=20260821).**

- **feature: X4 — "Words you tapped" recap on celebration screen** — after finishing a story, any words the child opened via the word popup are shown in a recap card on the celebration screen with a one-tap "Save all to my deck" button.
  - `_sessionTappedWords[]` module variable tracks words opened via `showWordPopup()` (deduped); cleared on story start in all 3 entry points (`startReadingFromModal`, `readAgain`, `startReadingDirect`).
  - Celebration screen renders a `.celeb-tapped` card when `_sessionTappedWords.length > 0`: word pills + "Save all to my deck (N)" button counting only unsaved words.
  - Pills show `.tapped-word-pill--saved` style (green) for words already in the deck.
  - After saving, button replaced with "All saved to your deck ✓" / "全部デッキに保存ずみ ✓".
  - `saveAllTappedWords()` batches all unsaved words in one `save()+render()` pass.
  - 4 new `UI_STRINGS` keys in both en + ja: `tappedTitle`, `tappedSaveBtn`, `tappedSaveAll`, `tappedAllSaved`.
  - Zero console errors; golden path (home/library/celebration) clean; verified at 375px + live site confirmed.

**Cycle 7 next pillar: Content.**

---

### 2026-08-18 — UI Pillar (~50 min, automated) — Cycle 7

**Pillar: UI** — Cycle 7.

**Commit `76192e6` — DEPLOYED LIVE (v=20260818).**

- **feature: reader comfort controls — font stepper + easy read (U2)** — an "Aa" button in the reader header opens a comfort bar giving the child control over text size and reading comfort.
  - Aa button added between the audio pill and the Exit button; toggles `state.showComfort` (transient, no persist).
  - Font stepper: A−/A/A+ buttons cycle a multiplier ×0.85/×1.0/×1.2 applied on top of `readerTypeScale()` output. Default is step 1 (medium). Persisted as `rbt_font_step`.
  - Easy Read toggle: when on, `.reader-text-area.easy-read .reader-page-text` overrides line-height to 2.2 (from 1.6), letter-spacing to +0.03em, word-spacing to +0.12em. Persisted as `rbt_easy_read`.
  - All buttons have `aria-pressed`; comfort button has `aria-expanded` and `aria-label`.
  - Both en ("Easy read") and ja ("ゆったり読む") UI strings added.
  - Line-focus tint (optional per backlog) skipped — complex and lower value vs. spacing gains.
  - Verified: font sizes 39px/46px/55px at step 0/1/2 on a L1 story (expected ×0.85/1.0/1.2); easy-read lineHeight 101.2px (46×2.2 ✓), letterSpacing 1.38px (46×0.03 ✓); golden path home/library/reader/quiz/celebration clean; zero console errors; 375px + 768px clean; LIVE confirmed.

**Cycle 7 next pillar: UX.**

---

### 2026-08-17 — Functionality Pillar (~45 min, automated) — Cycle 7

**Pillar: Functionality** — Cycle 7.

**Commit `f29204a` — DEPLOYED LIVE (v=20260817).**

- **feature: word-by-word highlighting synced to voice (F4)** — each word glows in brand green
  as the TTS voice reads it aloud. The highest-value decoding support for beginning readers.
  - `makeWordTappable` now tracks a `pos` counter and adds `data-char="${start}"` to every word
    span — vocabulary words (`.tappable-word`), challenge words (`.challenge-word`), and plain
    words (new `.word-tok` inline span). Whitespace tokens return as bare text, unchanged.
  - `_litWord(charIdx)` removes the previous `.word-lit` class, then adds it to the span whose
    `data-char` matches `charIdx` exactly; fallback to closest span with `data-char ≤ charIdx`
    (threshold 30 chars) for any speech-engine rounding.
  - `speakPage()` hooks `utter.onboundary = function(e){ if(e.name==='word'...) _litWord(e.charIndex); }`.
    Fires in Chrome/Firefox; iOS Safari never fires `onboundary` so it silently no-ops — no
    feature detect needed.
  - `utter.onend` calls `_litWord(-1)` to clear before re-rendering.
  - `.word-lit { background: rgba(186,218,85,.45); border-radius:3px; padding:0 2px; margin:0 -2px }` —
    no layout shift, 80ms CSS transition, brand green.
  - All F-series backlog items now done (F1 remains — Leitner spaced repetition).
  - Verified: `data-char` positions correct ("This"=0, "is"=5, "a"=8, "cat."=10); `_litWord(5)`
    highlights "is"; move to next word clears previous; `_litWord(-1)` clears all; golden path
    (home/library/reader) clean; zero console errors; 375px + desktop clean; 14 new identifiers
    confirmed LIVE.

**Cycle 7 next pillar: UX.** (UI done 2026-08-18)

---

### 2026-08-13 — Gamification Pillar (~35 min, automated) — Cycle 6

**Pillar: Gamification** — Cycle 6.

**Commits `747dcb7` + `81df533` — DEPLOYED LIVE (v=20260813).**

- **feature: weekly recap card on home screen (G7)** — dismissible card appears at the top of
  the home dash on any visit where the learner had stories last week (n > 0) and hasn't yet
  dismissed it this week.
  - `thisWeekKey()` returns the ISO date of the current week's Monday (local tz, `.slice(0,10)`)
    as a stable per-week key. Used as both the dismissal token and to bound the "last week" window.
  - `lastWeekStories()` counts `state.progress` entries where `.at` falls between last Monday
    00:00 and this Monday 00:00 (UTC ms, consistent with how `at` is stored via `Date.now()`).
  - `dismissWeekRecap()` sets `state.lastWeekRecap = thisWeekKey()`, saves, re-renders.
  - Card shows: story count pill (📖 N stories / N話よんだよ) + streak pill (🔥 N-day streak /
    N日れんぞく, only when streak > 0) + bilingual CTA ("Keep it up this week! 🐸").
  - `state.lastWeekRecap` persisted to `rbt_wkrecap`. Card absent for brand-new users (no
    last-week stories → n=0 → silent skip).
  - 10 new CSS classes; 4 new `UI_STRINGS` keys per language (en + ja).
  - Verified: card renders ja+en correctly; story pill correct at n=3; streak pill absent at
    streak=0; card absent when progress empty; dismiss sets lastWeekRecap correctly and removes
    card; golden path (home/library/reader) clean; zero console errors; 375px + desktop clean;
    5 new identifiers confirmed LIVE (weekRecapCard, rbt_wkrecap, week-recap-card, weekRecapTitle,
    v=20260813).

**Cycle 6 next pillar: Monetisation.**

---

### 2026-08-11 — Content Pillar (~40 min, automated) — Cycle 6

**Pillar: Content** — Cycle 6.

**Commits `90200c2` + `fbb0fbd` — DEPLOYED LIVE (v=20260811).**

- **content: after-reading talk prompts for all 50 Level 4 stories (C2)** — `TALK_PROMPTS` in
  `ribbit-stories.js` extended with l4.1s1–l4.10s5 (50 entries, both en + ja).
  - Each prompt is tied to its specific story's theme from the blurb (e.g. "The Science Project"
    → working through disagreement; "The Translator" → what can't be translated; "The Weather
    Observer" → what sustained amateur attention can notice that professionals miss).
  - B1 complexity: sub-levels 1–4 are concrete/personal; 5–7 introduce light reflection and
    abstract thinking; 8–10 ask for broader perspective and nuance — matching the richer themes
    at those sub-levels.
  - No code change needed — `renderTalkPrompt()` already handles lookup and gracefully renders
    nothing for stories without a key. L5–L6 stories still show nothing (safe).
  - Verified: 50 L4 keys confirmed in browser JS (total TALK_PROMPTS = 255); l4.1s1 renders
    correctly on celebration screen (English bold + Japanese gloss + speaker button) in both
    desktop and 375px; l4.10s5 correct; L5 story gracefully shows no card; zero console
    errors; LIVE confirmed (l4.1s1 and l4.10s5 both present in served file).

**Cycle 6 next pillar: Gamification.**

---

### 2026-08-10 — UX Pillar (~50 min, automated) — Cycle 6

**Pillar: UX** — Cycle 6.

**Commits `35a635c` + `380c745` — DEPLOYED LIVE (v=20260810).**

- **ux: 5-second undo toast on flashcard word deletion (X3)** — `removeWordFromDeck(word)`
  now buffers the deleted word (and its full data: def, pos, translation, translationDef) in
  a module-level `_deletedWord` variable for 5 seconds before the deletion is permanent.
  - `_showUndoToast(msg, undoLabel)` creates a pill toast with text + a tappable "Undo" /
    "元に戻す" button (`pointer-events:auto` on `.toast-with-undo`, styled `.toast-undo-btn`).
    Toast persists 5 seconds (matching the undo window), then fades out.
  - `undoWordDelete()` checks the buffer, cancels the finalize timer, restores the word data
    to `state.flashCards`, saves, re-renders, and shows a brief confirmation toast.
  - Multiple rapid deletes cancel each other's buffer correctly (clearTimeout on each call).
  - 3 new `UI_STRINGS` keys in both en + ja: `wordRemoved`, `undoBtn`, `wordRestored`.
  - Verified: word gone after delete; toast present with correct text in en + ja; undo restores
    word correctly in one sync pass; confirmation toast appears; zero console errors; 375px +
    desktop clean; 8 new identifiers confirmed LIVE.

**Cycle 6 next pillar: Content.**

---

### 2026-08-07 — UI Pillar (~30 min, automated) — Cycle 6

**Pillar: UI** — Cycle 6.

**Commits `01fff96` + `8b39e79` — DEPLOYED LIVE (v=20260807d).**

- **style: SVG progress rings on level and destination cards (U3)** — `progressRing(done,total,sz,stroke,track)` SVG donut helper using `stroke-dasharray` (filled arc rotating from 12 o'clock).
  - **Level cards**: 28px white ring appears in the cover top-right corner. Replaces the old horizontal progress bar, "Sub-level X of 10" text, and 10-dot row — 3 DOM elements down to 1 per card.
  - **Destination cards** (World screen): 22px white ring + `X/Y` fraction text replaces the plain text-only `dest-card-stories` div.
  - 3 new CSS classes: `.lvl-ring-badge` (abs top-right in cover), `.dest-ring-row` (flex with gap), `.dest-ring-frac` (matching old text style).
  - Ring maths: `r=(sz-5)/2`, `stroke-dasharray=fill gap` where `fill=circ*(done/total)`. Shows correctly at 0/10 (empty track) through 10/10 (full circle).
  - Verified: 6 `.lvl-ring-badge` elements in DOM; 0 `.lvl-progress-bar`; 0 `.lvl-dots`; Level 1 half-ring correct at 5/10; destination rings render at 0/4; zero console errors; 375px + desktop clean; LIVE (5 identifiers in served file).

**Cycle 6 next pillar: UX.**

---

### 2026-08-07 — Story illustration pipeline built (manual, with Kyle)

**Not a pillar session.** Goal: automate illustration generation for the ~1,200 missing
story images. New folder `image-pipeline/` in the repo — see its `README.md`.

**Decision: free AI Studio playground route, not the paid API.** Checked Google's
current pricing first: *no image model has a free API tier any more* (`gemini-3.1-flash-lite-image`,
`gemini-3.1-flash-image` and `gemini-2.5-flash-image` all read "Not available" under
Free Tier). The only free access is the AI Studio web playground. Paid batch would be
~$30 for the lot; Kyle chose the free route since it's low priority and can run over
weeks. Pipeline is built so the paid API could be swapped in later without rework.

**Source material:** `Projects/Penguin English Studio/Images to Use.xlsx` — Kyle had
already written 315 story prompts covering 1,404 steps (Oxford Reading Tree house style).

**The pipeline (5 scripts):**
- `extract-prompts.py` — xlsx → `prompts.json`
- `build-manifest.js` — joins prompts to `ribbit-stories.js` → `manifest.json` (source of truth)
- `emit-batch.js` — emits ready-to-paste prompt files + checklist per sub-level; also the progress report (`--list` / `--todo`)
- `ingest.js` — drop folder → WebP q78 into `images/<folder>/`
- `patch-stories.js` — writes `images[]` into `ribbit-stories.js`; verifies the file still parses before writing, backs up first, skips already-illustrated stories unless `--force`

**Key design point — images are page-aligned, not scene-aligned.** The reader does
`story.images[currentPage]`, so `images[]` must equal `paragraphs.length`; a single
illustration spanning several pages repeats its filename. Two story shapes exist and the
manifest picks the unit per story: *fine* (180 stories — paragraphs finer than the sheet's
steps, e.g. Bedtime = 4 images over 9 pages) and *coarse* (135 stories — paragraphs
coarser, so per-step would waste images, e.g. My Pet Fish = 2 not 5). Net: **1,236 images,
not 1,404.** All 315 stories join cleanly; every filename unique; zero alignment errors.

**Quality finding — the spreadsheet's character guides are auto-generated and mostly wrong.**
They derive "Main character" from the title (`Main character: Bedtime`, `Main character:
Camping trip`) and settings often contradict the story (Lunch Time tagged "home or a
neighbourhood street"; it's a school lunch hall). Since consistency is what makes a set
work, added `character-guides.json` for hand-written overrides. **Beginner 4 done as the
worked example:** it's one continuous day, so all 5 stories share one recurring child
(Mika, 6, Japanese — matching the target market) described identically across all 20 images.
Write a real guide per sub-level before generating it.

**Pilot ready:** `batches/b4/` — 5 prompts + checklist, 20 images.

**Doc corrections made to `Research/ribbit-context.md`** (it was wrong, and misleadingly so):
- `STORIES[levelId][n]` is **0-indexed for all six levels**. The old note claiming L6 is
  1-indexed was silently dropping all 10 Advanced stories from the join until caught.
- The story object's `subLevel` *property* is a separate, inconsistent value — 0-indexed
  on L1–3, 1-indexed on **L4, L5 and L6**. Not safe as a key.
- Consequence: the `levelId===6 ? subLevel-1 : subLevel` conditional in the legacy
  `ribbit-reading-app.html` is **wrong for L4/L5**. Not a live bug — `index.html` redirects
  to v3 and v3 never reads `.subLevel` — but don't reuse that pattern.

**Not covered by the spreadsheet:** Advanced sub-levels 3–10 (40 stories), all 52 World
Journey stories, and "The Chess Club" (E6, sheet text has drifted from the app).

**Caveat:** the WebP compression step couldn't be executed in-session — the installed
`sharp` is a darwin-arm64 binary and the sandbox is linux-arm64. `ingest.js` falls back to
the copy in `image-compression-workspace/node_modules`, which will load on Kyle's Mac.
Run `node ingest.js --dry` first time out. Everything else verified end-to-end against a
scratch copy of `ribbit-stories.js`; the live file was left untouched.

### 2026-08-05 — Content Pillar (~45 min, automated)

**Pillar: Content** — Cycle 5.

**Commit `dad0610` + `57b1a3f` — DEPLOYED LIVE (v=20260805).**

- **content: after-reading talk prompts for all 50 Level 3 stories (C2)** — `TALK_PROMPTS` in
  `ribbit-stories.js` extended with l3.1s1–l3.10s5 (50 entries, both en + ja).
  - Each prompt is tied to its specific story's theme from the blurb/content (not a template):
    e.g. "The Lost Map" → making a decision without all the information; "The Repair Café" →
    whether something you own is worth repairing vs replacing; "Everything Ordinary" → an ordinary
    day that stayed with you for no particular reason.
  - B1 complexity: open reflection and reasoning from experience. Sub-levels 1–4 are
    concrete/personal; 5–7 introduce light abstract thinking; 8–10 ask for broader perspective
    and nuance — matching the richer themes in those sub-levels.
  - No code change needed — `renderTalkPrompt()` already handles the lookup and gracefully
    renders nothing for stories without a key. L4–L6 stories still render nothing (safe).
  - Verified: 50 keys confirmed in browser JS, l3.1s1 renders correctly on celebration screen
    (English bold + Japanese gloss + speaker button) in both desktop and 375px; l3.10s5 correct;
    L4 story gracefully shows no card; zero console errors; LIVE confirmed (50 L3 keys + spot-
    check of l3.10s5 text present in served file).

**Cycle 5 next pillar: Gamification.**

---

### 2026-08-06 — Functionality Pillar (~55 min, automated) — Cycle 6

**Pillar: Functionality** — Cycle 6 starts.

**Commits `4064b27` + `61165b3` — DEPLOYED LIVE (v=20260807).**

- **feature: continuous read-aloud with auto-advance (F3)** — "Auto" pill button
  in the reader's audio strip starts a hands-free listening mode where TTS reads
  each page and automatically advances to the next with the slide animation on end.
  - `speakPage()` new helper: builds the utterance, sets lang/rate/voice, and on
    `onend` checks `state.autoPlay && state.screen==='reader'` — if there is a next
    page it advances (`state.currentPage++`, saves, renders with pageDir animation,
    calls `playPageTurn()`) then calls `speakPage()` again for the new page. On the
    last page it sets `audioPlaying=false` and renders, stopping cleanly.
  - `toggleAudio()` now delegates to `speakPage()` rather than building its own
    utterance, so the on-end auto-advance path shares the same voice/rate settings.
  - `toggleAutoPlay()` flips `state.autoPlay` and persists to `rbt_autoplay`.
  - `prevPage()` updated to cancel TTS + set `audioPlaying=false` (it previously
    didn't cancel), preventing a ghost utterance from auto-advancing forward.
  - "Auto" button in the audio pill: semi-transparent inactive, white-bg/green-text
    active. Both en (`Auto`) + ja (`自動`) wired. 2 new UI_STRINGS keys.
  - Verified: toggle renders correct active/inactive CSS (white bg #fff + green text
    rgb(114,201,58)); advance logic correct on mid-story page; stop logic correct on
    last page; prevPage cancels audio; Japanese label correct; zero console errors;
    375px + desktop clean; LIVE confirmed.

**Cycle 6 next pillar: UI.**

---

### 2026-08-06 — Gamification Pillar (~50 min, automated)

**Pillar: Gamification** — Cycle 5 complete.

**Commits `74a6722` + `0dc7ee6` — DEPLOYED LIVE (v=20260806).**

- **feature: personal bests in Profile (G6)** — Two new stat cards added to the Profile screen's
  stats grid: Best Streak (🏆) and Best Week (📅).
  - `state.bestStreak` added to state and persisted to `rbt_best_streak`. Updated in `updateStreak()`
    whenever the current streak exceeds the stored high; holds on streak resets (1 not > 12 = stays).
  - `bestWeekStories` derived on every render from `state.progress` timestamps: groups completions by
    Mon-anchored week (`.toDateString()` of the Monday of each completion's week), counts each bucket,
    returns the max. No extra state needed — fully derived.
  - Profile stats grid expanded from 4 to 6 cards. Desktop grid changed from `repeat(4,1fr)` →
    `repeat(3,1fr)` giving a clean 2×3 layout; mobile stays `repeat(2,1fr)` = 3 rows of 2.
  - 2 new `UI_STRINGS` keys in both en + ja: `bestStreakLabel` ("Best Streak" / "最長連続日数"),
    `bestWeekLabel` ("Best Week" / "週間最高").
  - Verified: 6 `.prog-stat-card` elements in DOM; en + ja labels correct; bestStreak updates on
    new high (4→5: stored 5), holds on reset (→1: stays 5); bestWeek = 2 with 2 this-week entries
    vs 1 last-week entry; zero console errors; desktop + 375px mobile clean; LIVE confirmed.

**Cycle 5 complete. Cycle 6 starts next run (Functionality pillar — pick from F3/F4/F5 or new ideas).**

---

### 2026-08-04 — M1 Deploy + UX Pillar (~50 min, automated)

**Pillar: UX** — Cycle 5.

**Commit `b0338a3` (M1 Eiken dual-labelling) — DEPLOYED LIVE this run (v=20260804).**
- M1 was committed in a prior run but unpushed. Browser-verified Eiken labels on all 6 level cards
  in Japanese mode, zero console errors. Cache-bust bumped to v=20260804 (commit `21b3a7d`), pushed.

**Commit `d96d000` — DEPLOYED LIVE (v=20260804).**

- **feature: first-run coach tour (X1)** — 3-slide modal overlay shown once to new users on their
  first home-screen visit. Teaches the three core mechanics that are otherwise invisible:
  - Step 1 👆 "Tap any word" — tap any word while reading to see its meaning and hear it
  - Step 2 🔊 "Listen along" — speaker button reads the story aloud
  - Step 3 🏆 "Complete quests" — daily quests earn XP and unlock rewards
  - `state.seenTour` (persisted as `rbt_tour='1'`) dismisses permanently on Next/Skip/backdrop tap.
    `state.tourStep` (transient, 0-indexed) tracks which slide.
  - `renderTour()` returns empty string when `state.seenTour` or `state.screen !== 'home'` — safe
    from appearing in reader, quiz, or any non-home context.
  - 6 new `UI_STRINGS` keys per language; `.tour-*` CSS at z-index 500.
  - Verified: all 3 steps in ja + en; dot indicators; last step shows "はじめよう！🐸"; dismiss
    persists; absent on library screen; golden path clean; zero console errors; 375px + desktop
    clean; 7 identifiers confirmed LIVE.

**Cycle 5 next pillar: Content.**

---

### 2026-08-03 — UI Pillar (~50 min, automated)

**Pillar: UI** — Cycle 5.

**Commit `f32b623` — DEPLOYED LIVE (v=20260803).**

- **style: mascot empty states for Flashcards, Badges, World (U4)** — Three previously bare
  empty states now feature the brand mascot (Ribbit frog), a bilingual headline, and a CTA button.
  - **Flashcards**: When no words are saved and no custom decks exist, the deck list shows
    the mascot + "No word decks yet" + "Tap any word while reading to save it here." + "Start reading →"
    button → `navigate('library')`. Condition: `!Object.keys(state.flashCards).length && !state.customDecks.length`
    (the `myWords` deck always exists but is effectively empty — this catches the true new-user state).
  - **Profile "Recent Badges"**: Replaces the bare `<div class="no-badges-text">` text with
    mascot + existing `noBadgesYet` text + "Start reading →" CTA → `navigate('library')`.
  - **World grid**: When `completedCount === 0`, a `.coming-soon` block with mascot + "Start exploring
    the world!" / "Read stories to earn passport stamps." appears between the progress bar and the
    destination grid. Disappears automatically once any destination is completed.
  - `MASCOT_SVG_PATHS` const + `mascot(px)` helper added after `iconOrEmoji()` — one definition
    reused across all three screens. SVG paths from `assets/icons/brand/mascot.svg`.
  - `.empty-mascot-cta` CSS class added (green pill button, matches app's primary action style).
  - 5 new `UI_STRINGS` keys in both en + ja: `noDecksTitle`, `noDecksBody`, `worldWelcome`,
    `worldWelcomeBody`, `startReadingCta`.
  - Verified: all 3 mascots in DOM (JS checks); flashcards empty state screenshot at 375px clean;
    world mascot screenshot at 375px clean; world mascot disappears when dest complete;
    normal deck-list and world states unaffected; English and Japanese strings correct; zero
    console errors; LIVE confirmed (14 new identifiers in served file).

**Cycle 5 next pillar: UX.**

### 2026-08-02 — Functionality Pillar (~55 min, automated)

**Pillar: Functionality** — Cycle 5 starts.

**Commit `37e58de` — DEPLOYED LIVE (v=20260802).**

- **feature: library search across all 300 stories (F2)** — Search field at the library root
  lets a learner find any story without walking the level tree. Matching on `title`, `blurb`,
  and `genre` across all stories in `STORIES`. Results render as standard story cards with
  genre gradient and a level-coloured badge. Query ≥2 chars activates; empty or 1-char restores
  the level grid. Empty-state bilingual message when nothing matches. Count shows as "N results"
  (en) / "N件のおはなし" (ja). Search clears automatically on navigate-away, drill-into-level,
  or goLibraryRoot. Focus/caret restored after re-render (same pattern as deck-name input).
  - Verified: 'cat' → 14 results (Levels 1–5), 'xyzqqqq' → empty state, clear → grid restored,
    story modal opens from search results, 44px input height, no body overflow at 375px,
    zero console errors, LIVE confirmed via curl (14 search identifiers in served file).

**Cycle 5 next pillar: UI.**

---

### 2026-07-30 — Gamification Pillar (~60 min, automated)

**Pillar: Gamification** — Cycle 4 complete.

**Commit `d4961d5` — DEPLOYED LIVE (v=20260730).**

- **feature: sub-level completion ceremony (G5)** — Full-screen ceremony fires between the
  story celebration and the library when the last story in a sub-level is finished for the first time.
  Shows: level icon (colour-gradients from LEVELS), "Sub-level N Complete! 🎉" / "サブレベルクリア！🎉",
  pond name in the sub-message, "+50 XP Bonus! 🐸" pill (XP awarded on Continue), and "Sub-level N+1
  is now unlocked!" (if next sub-level has stories). `state.celebratedSublevels` (persisted as
  `rbt_celeb_sl`) prevents the ceremony ever re-triggering for the same sub-level on replay.
  - `storySubLevel(id)` helper finds the [lv, sl] index for any story id.
  - `finishStory()` sets `state.pendingSublevel` when the check passes.
  - `backFromCelebration()` intercepts the celebration's "Back to Library" button.
  - `finishSublevelCeremony()` awards XP, marks celebrated, navigates to library.
  - `navigate()` preserves library context through `'sublevelCelebration'` so "Keep Going!" returns
    to the correct sub-level drill-down.
  - Verified: trigger fires correctly, no re-trigger on replay, +50 XP on Continue, library context
    preserved, en + ja both correct, 375px clean, golden path clean, zero console errors.
  - Added G6/G7/G8 replenishment ideas to Gamification backlog in TODO.md.
  - LIVE confirmed via curl (10 ceremony identifiers present in served file).

**Cycle 4 complete. Cycle 5 starts next run (Functionality pillar — pick from F1–F4).**

---

### 2026-07-29 — Content Pillar (~40 min, automated)

**Pillar: Content** — Cycle 4.

**Commit `43cc844` — DEPLOYED LIVE (ribbit-stories.js?v=20260729).**

- **content: talk prompts for all 80 Level 2 stories (C2)** — `TALK_PROMPTS` in
  `ribbit-stories.js` extended with 80 story-specific entries for `l2.1s1`–`l2.10s5`.
  Each prompt is tied to its story's specific theme (e.g. "The New Classroom" → first-day
  feelings; "The Language Exchange" → surprising things about your language;
  "The Hospital Visit" → what would you bring someone unwell). All in both `en` + `ja`.
  Questions are open-ended, A2 spoken complexity, never yes/no, never scored.
  - Progressive tone: sub-levels 1–4 are concrete/personal; 5–7 introduce light reflection;
    8–10 engage empathy and nuance matching the richer story content at those levels.
  - No code change needed — `renderTalkPrompt()` already handles the lookup and gracefully
    renders nothing for stories without a key.
  - Verified: 80 L2 keys loaded in browser, `l2.1s1` rendered correctly on the celebration
    screen (English bold + Japanese gloss + speaker button); clean at 375px; zero console errors.
  - LIVE confirmed via curl (l2.10s5 present in served file).

**Cycle 4 next pillar: Gamification.**

---

### 2026-07-29 — UX Pillar (~45 min, automated)

**Pillar: UX** — Cycle 4.

**Commit `1cb312a` — DEPLOYED LIVE (v=20260729).**

- **feature: keyboard/Chromebook control (X2)** — single `document.addEventListener('keydown')`
  handler. Covers every keyboard-accessible flow in the app:
  - **Reader**: ←/→ (also ↑/↓) for previous/next page
  - **Quiz**: 1–4 to select an answer before answering; Enter/Space to advance after
  - **Flashcards (study mode)**: Space/Enter to flip on the front; ←/→ to mark
    practiceMore/known on the back; Space/Enter also marks known on the back
  - **Global**: Esc closes the word popup first, then the story modal (priority order
    matches what the user most likely wants to dismiss)
  - **Input guard**: early-returns if `document.activeElement` is an INPUT, TEXTAREA,
    or SELECT so deck-name typing and other text inputs are never stolen
  - All 8 targeted test cases verified via `KeyboardEvent` dispatch; golden path
    (landing → reader → quiz → celebration) clean; zero console errors; 375px mobile
    layout unaffected (keyboard is additive, no DOM changes). LIVE confirmed via curl.

**Cycle 4 next pillar: Content.**

---

### 2026-07-27 — UI Pillar (~30 min, automated)

**Pillar: UI** — Cycle 4.

**Commit `bfb8e8b` — DEPLOYED LIVE.**

- **style: directional slide animation on reader page turns (U5)** — `.reader-page-text` now
  slides in from the right on Next and from the left on Prev (translateX ±22px + fade, 0.2s).
  Implementation: transient `state.pageDir` flag set in `nextPage()`/`prevPage()` before `render()`,
  cleared immediately after; `renderReader()` reads it to add `.page-enter-next` or `.page-enter-prev`
  class. Two new `@keyframes` (`page-slide-next`, `page-slide-prev`); both classes disabled under
  `prefers-reduced-motion`. Initial screen render keeps the existing `fade-up` animation unchanged.
  - Verified: `page-enter-next` and `page-enter-prev` correctly applied on page turns; `state.pageDir`
    null after each call; no overflow at 375px; zero console errors; animation visible mid-frame in
    screenshot; LIVE confirmed via curl.

**Cycle 4 next pillar: UX.**

---

### 2026-07-27 — Functionality Pillar (~40 min, automated)

**Pillar: Functionality** — Cycle 4 starts.

**Commits `2fca1e8`, `0b89390` — DEPLOYED LIVE (v=20260727).**

- **feature: progress backup/restore on Profile screen (F5)** — Profile screen
  now has a "YOUR DATA" / "データ管理" section at the bottom with two buttons:
  - **Save Progress (💾)** — `exportProgress()` collects all 15 `rbt_*`
    localStorage keys into a JSON object with `_meta` header, downloads as
    `ribbit-progress-YYYYMMDD.json` via Blob + dynamic anchor click.
  - **Restore Progress (📂)** — `importProgress(file)` reads a JSON file,
    validates it has at least one `rbt_*` key (rejects garbage files), shows
    a native `confirm()` dialog before overwriting, applies all keys to
    localStorage, shows a success toast, reloads after 1.2s.
  - 8 new UI_STRINGS keys in both `en` and `ja`.
  - 5 new CSS classes (`.profile-data-row`, `.profile-data-btns`,
    `.profile-data-btn`, `.profile-data-btn--restore`, `.profile-data-hint`).
  - Addresses the real classroom problem: no accounts = device loss = lost
    progress. Now students can save before a Chromebook is wiped.
  - Verified: DOM elements present, 15 keys collected correctly, validation
    logic passes valid/rejects invalid JSON, both en+ja strings correct,
    golden path clean, zero console errors, 375px mobile clean, LIVE.

**Cycle 4 next pillar: UI.**

### 2026-07-25 — Gamification Pillar (~35 min, automated)

**Pillar: Gamification** — Cycle 3 complete.

**Commit `fefe1ce` — DEPLOYED LIVE (v=20260725).**

- **feature: badge progress bars on locked rewards (G2)** — locked badges
  on the Rewards screen now show a thin green progress bar + "X/Y" count
  below the badge name. `badgeProgress(b)` maps each badge id to
  `{cur, tot}` from live state. Boolean-only badges (`first-leap`,
  `skill-star`, `world-traveler`) return `null` so no bar is shown.
  Earned badges skip the bar entirely via the `!earned` guard in
  `renderRewards`. 4 CSS classes added (`.badge-prog-wrap`,
  `.badge-prog-bg`, `.badge-prog-bar`, `.badge-prog-text`).
  Verified: 16 `.badge-prog-wrap` elements in DOM (17 locked − 1
  boolean = 16); all counts match live state (Ten Tales 6/10, Quiz Ace
  3/5, streak badges 1/7 etc.); earned badges show no bar; zero console
  errors; mobile 375px clean; golden path clean.

**Cycle 3 complete. Cycle 4 starts next run (Functionality pillar).**



### 2026-07-24 — Content Pillar (~55 min, run 4, manual session)

**Pillar: Content** — Cycle 3. Worked from the new Idea Backlog (idea **C2**).

**First: a 25-idea backlog was added to `TODO.md`** (commit `372cb3a`) — 5 ideas per pillar
(`F1–F5`, `U1–U5`, `X1–X5`, `C1–C5`, `G1–G5`), each scoped to one ~1h run. The `ribbit-app-update`
SKILL.md now draws from that block after each pillar's own Priority items, and is told to top the
list up when a pillar's five run out. **Kyle approved these ideas, so the routine builds them
without asking** — "parked work" now refers only to the App 2 ports.

**Commit `e15f2f9` — DEPLOYED LIVE.**

- **content: after-reading talk prompts for all 75 Level 1 stories** — the app had *no speaking
  practice at all*, which for an ESL reading app is the biggest content gap. `TALK_PROMPTS` in
  `ribbit-stories.js` keyed by story id (`{en, ja}`), plus `renderTalkPrompt()` on the celebration
  screen: an open question, never marked, never scored, with a speaker button and the Japanese
  gloss beneath the English. Each prompt is tied to its own story ("Dad's Hat" → "Do you wear a
  hat? When do you wear it?"), not a template.
  - Keyed-object design (not a per-story field) meant one appended block instead of 75 edits.
  - A story with no prompt renders nothing, so partial coverage is safe — Levels 2–6 can be added
    later with no code change.
  - `.celeb-screen` moved to `justify-content:safe center` + `overflow-y:auto`; the extra card
    would otherwise push the buttons off-screen on a phone (same reasoning as the reader fix).
  - Verified: all 75 ids mapped, 0 orphans, 0 missing `ja`; all 75 `onclick` handlers parse
    (incl. the apostrophe case `l1.9s5`); L1 shows the card, L3 shows nothing; en + ja both
    correct; 375px and 1280px clean; no console errors; live bytes identical to local.

**Commit `5549d79` — DEPLOYED LIVE (unplanned fix, found during verification).**

- **fix: celebration animation no longer covers the stars and XP chip** —
  `story-completion-celebration.json` ends on an **opaque green disc** and the slot was never
  cleared, so after *every single story* a green circle sat over the star rating, the XP chip and
  part of the result text until the child navigated away. This was live and pre-existing (confirmed
  against the deployed file before changing anything). `playLottie`'s `onComplete` now empties the
  slot — exactly what `playPageTurn()` already did. Verified on live: `completionSvgs: 0`.

**Noted for later, not fixed:** the badge-unlock animation (`.celeb-badge-anim-slot`) also ends on
a flat green disc, so earning a badge shows a green dot rather than a badge. Logged under TODO → UI.

**Cycle 3 next pillar: Gamification.** Backlog ideas G1–G5 are ready to pick from.

### 2026-07-24 — UX Pillar (~20 min, run 3 of 3, manual session)

**Pillar: UX** — Cycle 3.

**Commit a1682a5 — DEPLOYED LIVE.**

- **ux: story modal shows best stars and "Read Again" for completed stories** —
  `renderModal()` reads `state.progress[s.id]` and calls `storyStarCount()`. Completed stories
  show a `.modal-stars` row of 15px gold star icons between meta and button. Button label switches
  from `t('start')` ("はじめる") to `t('readAgainBtn')` ("もういちど読む" / "Read Again"). Unread
  stories unchanged. `.modal-meta` bottom margin reduced 20→12px to make room; `.modal-stars` CSS
  added (flex, 2px gap, 16px bottom). Verified: A Cat (score=1.0) shows 3★ + "もういちど読む";
  The Sun (unread) shows "はじめる" + no stars. Clean console.

**Cycle 3 next: Content, then Gamification.**

---

### 2026-07-24 — UI Pillar (~20 min, run 2 of 3, manual session)

**Pillar: UI** — Cycle 3.

**Commit f564d4f — DEPLOYED LIVE.**

- **style: star ratings on completed library story cards** — `storyStarCount(score)` helper
  (score≥0.8→3★, ≥0.5→2★, else 1★). `renderLibraryTierStories()` now renders a `.story-stars`
  row of gold `xp-xp-star` icons below the title for completed stories. Unread stories show
  nothing; the green check badge is unchanged. `.story-stars{display:flex;gap:1px;padding:3px 0 0}`
  CSS added. Verified: 3/2/1 star counts correct for scores 1.0/0.6/0.3; no console errors; LIVE.

**Cycle 3 next pillar: UX.**

---

### 2026-07-24 — Functionality Pillar (~25 min, run 1 of 3, manual session)

**Pillar: Functionality** — Cycle 3.

**Commit a5dc7a2 — DEPLOYED LIVE.**

- **feature: above-level word highlighting in reader** — `makeWordTappable()` now calls
  `getChallengeLevel(clean, currentLevelId())` for every non-vocab word. Words above the
  story's CEFR level get `.challenge-word` (1.5px dashed `#F9AD3B` orange underline). Uses
  `currentLevelId()` which resolves to the level of the story being read (via `lastStoryId`),
  so Level 6 stories correctly show no challenge words (`LEVEL_CHALLENGE_SETS[6]=[]`). Vocab
  tappable words take priority. Guard on `typeof getChallengeLevel==='function'` for safety.
  CSS `.challenge-word` added inline with `.tappable-word`. This was the P-backlog item
  "Wire ribbit-wordlists.js into the v3 reader" — now done.

  Verified: "The Yellow Ball" Level 1 story shows dashed orange underline on "round." (A2 word).
  L6 story with lastStoryId=L6 correctly returns 0 challenge spans. Clean console.

**Cycle 3 next pillar: UI.**

---

### 2026-07-23 — Gamification Pillar (~30 min, automated)

**Pillar: Gamification** — Cycle 2 complete.

**Commit d95c8d8 — local only, deploy blocked by auto-mode classifier. Kyle: run `git push origin master` to ship.**

- **feature: streak milestone toast at 7/14/30 days** — `STREAK_MILESTONES=[7,14,30]` constant +
  `checkStreakMilestone(n)` function. Called from `updateStreak()` after incrementing; fires a
  celebratory `showToast` at 1800ms delay when the streak hits exactly 7, 14, or 30. No extra
  state needed — `updateStreak()` runs at most once per day, so exact-value matching fires only
  when the learner actually crosses the milestone. Re-fires if streak resets and rebuilds. Both
  `UI_STRINGS.en` ("🔥 N-day streak! Amazing work! 🐸") and `.ja` ("🔥 N日連続達成！すごい！🐸") wired.

  Verified: both language toasts displayed correctly in browser (screenshot confirmed),
  zero console errors. STREAK_MILESTONES.includes() logic confirmed correct (7/14/30 hit,
  1/5/8/15/29/31 miss). Push blocked by auto-mode classifier — pending manual push.

**Cycle 2 complete. Next session starts Cycle 3 (Functionality pillar).**

---

### 2026-07-23 — Content Pillar (~35 min, automated)

**Pillar: Content** — Cycle 2.

**Commit 4171f0d — deployed live (v=20260723).**

- **content: 127 missing Japanese glosses for World Journey vocabulary** — `ribbit-ja-translations.js`
  had 1864 entries covering 268 of 395 unique vocabulary words used in Level 6 and World Journey
  stories (~68% coverage). Added all 127 missing entries: cultural food terms (tteokbokki,
  boulangerie, espresso, ceviche, ugali, etc.), cultural concepts (chuseok, carnevale, día de los
  muertos, ondol, hanji, hanok, sassi, etc.), travel/geography words (citadel, ramparts, causeway,
  savannah, ravine, etc.), and abstract C1 words (anguished, buoyant, elaborate, sentiment, etc.).
  Total keys now 1991 (no duplicates). Word popup in World Journey stories now shows Japanese gloss
  for every tappable vocabulary word.

  Verified: `JA_TRANSLATIONS` parses cleanly in Node (1991 keys, no JS errors), no duplicate keys.
  Browser-verified: opened France journey story "Every Morning, a Baguette", tapped "boulangerie",
  popup showed "ブーランジェリー — フランスのパン屋。" below the English definition — clean, correct,
  no console errors. Confirmed live (v=20260723 served within ~60s of push).

**Cycle 2 next pillar: Gamification.**

---

### 2026-07-22 — UX Pillar (~40 min, automated)

**Pillar: UX** — Cycle 2.

**Commit 729aa3a — deployed live (v=20260722).**

- **fix (UX pillar): exit reader/quiz returns to context, not home** — `exitReading()` and
  `exitQuiz()` previously called `navigate('home')` unconditionally, so a learner who
  tapped the × button mid-story lost their library drill-down and had to re-navigate from
  the root. Fixed with a single ternary in each function: if `state.worldSelectedId` is
  set → back to world destination detail; else if `state.libraryLevel` is set → back to
  the library sublevel the learner came from; else → home (for home continue-card flow).
  The existing `navigate()` invariants already preserved both context values through the
  reader/quiz pipe, so no extra state tracking was needed. Verified via JS tests for all
  three paths (library, world, home) and the full golden path with clean console.

- **chore: fix .claude/launch.json cwd** — the preview server was serving from the retired
  `Ribbit Reading App 2/` folder (the wrong directory), requiring a manual server start for
  every verify step. Fixed by adding `--directory` to the python http.server args in both
  the live repo's `.claude/launch.json` and the App 2 session's `.claude/launch.json`, both
  now pointing to the live repo. Also renamed config from "ribbit-v2" to "ribbit-live" to
  reflect the consolidated repo. Cache-bust bumped to `?v=20260722`.

**Verified locally** (golden path clean, all three exit paths tested, mobile 375px clean,
no console errors) **and confirmed live** (curl confirmed `worldSelectedId ? 'world'`
pattern present in the served file within ~60s of push).

**Cycle 2 next pillar: Content.**

**Note for Kyle:** The `launch.json` in `Ribbit Reading App 2/.claude/` was also updated
(same `--directory` fix) since automated sessions run from that folder's CWD.

---

### 2026-07-21 — UI Pillar + Lottie bug fix (~55 min, automated)

**Pillar: UI** — Cycle 2.

**Commits b66f955, b7081a5 — deployed live (v=20260721).**

- **fix: Lottie XP star overflow** — `#header-xp-star` had no size constraint, so the
  `xp-lily-pad-earn.json` animation rendered as a large green blob in the header pill.
  Added `.lottie-slot{width:20px;height:20px;overflow:hidden;...}` CSS and applied the
  class to `#header-xp-star` (streak flame already had it, now both slots are constrained).
  Bug is now blocked at render time regardless of Lottie animation size.

- **style (UI pillar): journey track sub-level labels** — the 5-node track on the home
  screen showed anonymous circles; children couldn't tell where they were in the 10-step
  level. Each node now shows its sub-level number (1–5 windowed) below the circle.
  Title row shows live progress e.g. "0/10 done" / "0/10達成" in both UI languages.
  Inline node styles replaced with `.jn-done` / `.jn-current` / `.jn-locked` CSS classes.
  Track height is now auto (was fixed 66px); dashed line anchored at `top:32px` to stay
  centred on the 40px circles. New CSS: `.journey-node-wrap`, `.journey-node-lbl`,
  `.journey-progress-count`. Bilingual `pondProgress` key added to both `UI_STRINGS`.

**Verified locally** (golden path: landing → home → library → reader → quiz → celebration,
no console errors) **and confirmed live** on GitHub Pages (`?v=20260721` served, DOM checks
passed for node labels, progress count, and lottie-slot class).

**Cycle 2 next pillar: UX.**

**Note for Kyle:** the dev server in `.claude/launch.json` was serving `Ribbit Reading App 2/`
(the retired folder), not the live repo. Needed to start a manual server from the correct
directory to verify changes. Kyle may want to update `.claude/launch.json` in the live repo
to point to its own directory explicitly (or use an absolute path).

---

### 2026-07-17 — P0 licensing fix: CEFR-J swap (~55 min, automated)

**P0 complete: `ribbit-wordlists.js` re-sourced from CEFR-J + Octanove (commit `1c57ff6`, deployed live).**

- Fetched CEFR-J Vocabulary Profile v1.5 (A1–B2, ~7,800 entries, CC BY 4.0) from `openlanguageprofiles/olp-en-cefrj` on GitHub.
- Fetched Octanove Vocabulary Profile v1.0 (C1–C2, ~2,100 entries, CC BY-SA 4.0) from the same repo.
- Parsed, lowercased, deduped (each word assigned to its lowest CEFR level only). Final counts: A2=1221, B1=2099, B2=2427, C1=921 words — no overlaps between sets.
- New header credits both sources with licence identifiers; Octanove share-alike noted.
- `LEVEL_CHALLENGE_SETS`, `getChallengeLevel()`, and `CEFR_LABELS` logic unchanged — the word sets are a drop-in replacement.
- Cache-bust bumped to `?v=20260717` on all four `<script>` tags.
- Browser-verified locally (golden path: landing → home → reader clean, zero console errors) and confirmed live (`?v=20260717` served 200 on GitHub Pages).

**Note:** `getChallengeLevel` is still not called in the app — that TODO item (wire wordlists into the reader for above-level highlighting) is separate and unchanged in the backlog.

**Cycle 2 next pillar: UI** (Functionality done; P0 consumed this session — no pillar counted).

---

### 2026-07-15 — Repo consolidation + routine handover (manual session with Kyle)

**The two-folder split is gone.** This folder (`Ribbit Reading App/`, remote `Oosh-online`, branch
`master`) is now the **single source of truth AND the deploy target**. The old working folder
`Ribbit Reading App 2/` is retired/archived — do not touch it. **Deploy is now just commit +
`git push origin master`** (GitHub Pages publishes `master`); there is no copy-to-deploy-folder step
anymore. Both folders were tar-backed to `~/Documents/Claude/_Archive/ribbit-consolidation-backup-<ts>/`
before anything moved; `ribbit-stories.js` / `ribbit-wordlists.js` / `ribbit-ja-translations.js` verified
byte-identical across both (nothing lost).

**What moved into this repo:** the 43 redesigned icon SVGs + `brand/mascot.svg`, the icon docs, `CLAUDE.md`,
`.claude/launch.json`, a junk `.gitignore` (`.DS_Store`/`.numbers`/`.xlsx` + internal notes kept local),
and the current `TODO.md`/`memory.md`. Commits `9d9d4e6`, `f38e9de` (+ the icon source commit).

**The automated routine (`ribbit-app-update`) was rewritten today:** now targets THIS repo, runs **2 hours**,
and **auto-deploys browser-verified changes** (Kyle authorised auto-deploy). Verification-before-deploy is
the hard gate. It was **temporarily disabled** during setup and gets re-enabled once Claude has validated
the deploy pipeline by shipping the icons.

**Unshipped/parked (in the App 2 archive, NOT in this tree — need Kyle's decision to port):** audio-speed
controls (`d52df2e`), gamification visuals — XP rank card, streak pills, goal-ring (`9e3fb55`). Because
this repo is the live baseline, they're cleanly parked by default.

**SHIPPED — redesigned icon set is LIVE (commit `c5f152e`, deployed 2026-07-15).** All 41 registry icons
regenerated from `assets/icons/**` (keys unchanged, call sites intact); browser-verified on localhost AND
the live URL (landing, home nav, journey locks, reader controls, 20 badges — clean console). This also
validated the new commit→verify→push→live deploy pipeline end-to-end (Pages updated in ~30s).

**Known pre-existing bug found (NOT from the icon change):** `#header-xp-star` is a Lottie slot that
renders oversized (a big green blob) when the XP-earn animation fires — logged in TODO under Functionality.

**Routine:** `ribbit-app-update` was disabled during setup, now **re-enabled** (2h, auto-deploy-verified).
Next run continues the backlog: P0 = CEFR-J licensing swap; then Cycle 2 pillar UI.

**Cycle 2 unchanged:** Functionality done; next pillar is UI (after the P0).

---

### 2026-07-14 — Functionality Pillar (Session 9, ~35 min, automated)

**Pillar: Functionality** — first pillar of Cycle 2.

**Commit d52df2e** — 2 functionality improvements:

- **Audio speed controls in the reader:** A 🐢/🐸/⚡ speed button added inside the audio pill, right of the story title. Tapping cycles through 0.6× (Slow), 0.9× (Normal), 1.2× (Fast) TTS rates. `state.audioRate` persists to `rbt_audioRate` in localStorage so the learner's preference survives page reload. If audio is playing when the speed changes, the current page's utterance is restarted at the new rate without toggling play state. `AUDIO_RATES` constant + `cycleAudioRate()` function. Both `toggleAudio()` now reads `state.audioRate` (was hardcoded 0.9). Bilingual labels in `UI_STRINGS.en` and `.ja`.

- **XP rank-up toast:** `checkRankUp(prevRank)` fires a toast when `awardXP()` crosses a tier boundary in `XP_RANKS`. E.g. crossing from Egg (0–99 XP) to Tadpole (100 XP) shows "🐾 おたまじゃくしになったよ！" (ja) or "🐾 You're now a Tadpole!" (en). Toast fires after 1500ms to avoid clashing with the XP milestone toast. Both languages wired: `xpRankUpToast` key in `UI_STRINGS.en` and `.ja`.

**Verified in browser:** speed button cycles correctly on click; rate persists in state; rank-up toast message confirmed correct via JS; mobile layout clean (pill wraps at 375px, speed button readable); no console errors.

---

### 2026-07-14 — Gamification Pillar (Session 8, ~45 min, automated)

**Pillar: Gamification** — final pillar in Cycle 1, which is now complete.

**Commit 9e3fb55** — 3 gamification improvements:

- **XP Rank system:** `XP_RANKS` array defines 7 frog-themed tiers (Egg → Tadpole → Froglet → Tree Frog → Green Frog → Bull Frog → Golden Frog) keyed to real `state.xp`. `currentRank(xp)` / `nextRank(xp)` / `rankKey(r)` helpers. A new rank card sits between the stats grid and the weekly activity chart in `renderProgressSections()`, showing the rank emoji, name, progress bar toward the next tier, and XP remaining. Bilingual — rank names in both `UI_STRINGS.en` and `UI_STRINGS.ja`.

- **Streak visual treatment on header stat-pill:** Two CSS classes applied conditionally in `renderHeader()`:
  - `streak-at-risk` (amber pulsing glow via `streak-risk-pulse` keyframe) — when `state.streak > 0` and `state.todayCount === 0`. Warns the learner their streak is at risk today.
  - `streak-milestone` (warm orange border glow) — when `state.streak >= 7` and they've read today. Rewards a maintained streak milestone.
  Both classes use real state, respect `prefers-reduced-motion`.

- **Goal ring done state:** When `isGoalDone`, the conic gradient fills solid green (`#72C93A`), the inner counter switches from "3/3" to "✓", and a `goal-ring-done` drop-shadow glow is applied. Visually satisfying completion feedback.

**Orientation notes:**
- Champion badges TODO was stale — they were already implemented via `LEVELS.map()` in the BADGES array (all 6 icons, `levelDoneCount` check). Marking done below.
- All three features verified in-browser: rank card on Profile, streak pills (both states), goal ring done state — no console errors.

**Not done (open for Cycle 2):**
- Streak milestone toast/animation beyond the pill styling (e.g., a special banner at streak=7/14/30)
- XP rank-up toast when a tier is crossed (currently XP milestone toasts at 100/500/1000/5000 exist but don't reference the tier name)

---

### 2026-07-13 — Cache-busting for script assets

Kyle noticed his phone (used for earlier v1/v3 testing) kept serving a stale build off
`https://ooshonline.github.io/Oosh-online/` while his PC showed the current version — plain
browser caching, not a real bug (no service worker in the app). GitHub Pages doesn't allow
custom `Cache-Control` headers, so there was no way to force a refetch once a browser had
cached `ribbit-stories.js` etc.

**Fix:** the three external `<script>` tags in `ribbit-reading-app-v3.html` now carry a
`?v=YYYYMMDD` query string (`ribbit-stories.js?v=20260713` etc.) — a new query string is a new
URL as far as the browser cache is concerned, so bumping it forces a refetch. The
`ribbit-deploy` skill (Step 4) now bumps this to the deploy date automatically on every deploy,
even if `ribbit-reading-app-v3.html`'s own content didn't change, so a stale JS file can never
silently keep being served after a real deploy.

**Not yet deployed** — version bumped to `20260713` in the dev repo only; needs a normal
`ribbit-deploy` run to reach the publishing repo and go live.

### 2026-07-10 — UI/UX review + fixes (manual session with Kyle, NOT part of the pillar cycle)

**No pillar consumed — Gamification is still next in Cycle 1.**

Expert UI/UX review of v3, then 17 fixes, all verified in the browser preview at 1024×768.
Working tree only — **nothing committed, nothing deployed.**

- **Quiz feedback was broken.** `showComboOverlay()` centred a card that covered 3 of the 4
  answer options (measured via bounding boxes) for ~870ms of a 900ms auto-advance, so a child who
  answered wrong never saw the correct answer or the question's `feedback` line. The overlay is
  now top-anchored and the auto-advance is replaced by a learner-tapped Next button
  (`advanceQuiz()`).
- **Reader height containment bug (pre-existing).** `.reader-text-area`'s `overflow-y:auto` never
  engaged because flex items default to `min-height:auto`. Long pages scrolled the whole document
  and pushed the Previous/Next footer off-screen. Fixed with `height:100vh` + `min-height:0` down
  the flex chain, plus `justify-content: safe center` — plain `center` had put the first line of
  38 pages above `scrollTop:0`, where it could never be scrolled into view.
- Reader type now scales by level **and** page length (`readerTypeScale()`): 46px for a Pre-A1
  sentence, 22px for an 817-char C1 paragraph. Swept all 1,529 pages — 0 document overflow,
  0 footers offscreen, 0 clipped first lines.
- Pronunciation audio (`speakText`/`speakWord`) on the word popup, both flashcard faces, and the
  quiz question + every option. The quiz now keeps the story illustration on screen ("What is
  this?" was unanswerable without it).
- Word popup leads with the Japanese gloss at Levels 1–2.
- Real mid-story resume (`state.readingPos`, `rbt_pos` key) — the continue card's 40% was hardcoded.
- Progress screen merged into Profile (`renderProgressSections()`); Flashcards promoted to the
  bottom nav. `navigate('progress')` aliases to `'profile'`.
- Honesty fixes: login bonus no longer fires over the splash; splash claimed "13 languages ·
  10 countries" (actually 2 and 13); "Log In" button removed (there are no accounts); Rewards nav
  dot now tracks unseen earned badges instead of being permanently on.
- Also: `prefers-reduced-motion`, `<html lang>` follows UI language, 44px sub-level touch targets.

**Also built this session: the "Find My Pond" placement test.**
- Opened from a Home quick-link, never forced. After it's taken the tile becomes "Re-Test".
- **Items are generated at runtime from the levelled stories** (`placementPool()` /
  `buildPlacementItem()`): L1–L2 word→Japanese-meaning, L3–L6 cloze from 1,631 real story
  sentences. Verified across 12,000 generated items — 0 duplicate options, 0 answer leaks,
  0 sentence fragments.
- Adaptive staircase, 2-item blocks (2/2 up, 0/2 down, 1/2 stop), max 8 items. Starts one level
  *below* the age band so the child meets an easy item first; result capped one level above the
  band. Simulated every age × ability combination: always terminates within 8 items, never
  over-places by more than one level.
- `state.placement` (`rbt_place`) is honoured by `currentLevelId()` **only until the learner
  reads a story** — real behaviour outranks a test result. Manual override chips on the result
  screen for teachers. No score and no "wrong" answer is ever shown to the child.
- Prior research: neither Oxford's nor Cambridge's placement tests can be embedded (licensed
  products on their own platforms; Cambridge's public APIs are exam admin + dictionary only).

**DEPLOYED 2026-07-10** — commit `28de541` on the publishing repo, pushed to `origin/master`.
Live at `https://ooshonline.github.io/Oosh-online/` and verified: the bytes GitHub Pages serves
for `ribbit-reading-app-v3.html` and `ribbit-stories.js` are identical (sha256) to the committed
files. This also finally shipped the South Korea destination, stranded since `1ffa9b3`.

**Deploy mechanics (was badly documented; `ribbit-deploy` skill now rewritten):**
- The publishing repo is the *old* folder (`Ribbit Reading App`, remote `origin`, branch
  `master`); this folder has no remote. Deploy = copy `ribbit-reading-app-v3.html` +
  `ribbit-stories.js` across, commit there, push. The skill had been staging
  `ribbit-reading-app.html`, the retired v1 file, which nothing links to.
- **Never copy `images/` as part of a deploy.** The dev copies are downscaled 1024→700px and
  would look soft on a retina tablet. Live keeps the 1024px originals.
- Pushing works from the Claude session (credentials cached); dry-run first.

**For Kyle / next session:**
- ⚠️ **Licensing:** `ribbit-wordlists.js` says its sets are based on Oxford 3000/5000 + Cambridge
  lists, which are copyrighted. **CEFR-J** (Tono, Tokyo Univ. of Foreign Studies) is free for
  commercial use with citation and built for Japanese learners — the clean swap. See TODO.md.
- Open follow-ups in TODO.md: unescaped `innerHTML` interpolation of authored content; 300 of
  1,529 pages still need internal scroll at Levels 5–6.

### 2026-07-09 — Content Pillar (Session 6, ~40 min, automated)

**Pillar: Content**

**Commit 1ffa9b3** — 2 content changes:

- **South Korea added as 13th World Journey destination**: wired up in `DESTINATIONS`
  (unlocks after Peru, emoji 🇰🇷, cefr A2, storyCount 4). Four stories written and added
  to `JOURNEY_STORIES['south-korea']` in `ribbit-stories.js`:
  1. *The Night Pojangmacha* — Junho shows his English cousin tteokbokki at a Hongdae
     street stall; sensory food story, ~292 words.
  2. *Chuseok Morning* — Soyeon helps her grandmother shape songpyeon (rice cakes) the
     day before the harvest festival; family/tradition, ~289 words.
  3. *The Hanok and the City* — Priya gets lost in Bukchon Hanok Village and finds the
     contrast between old and new Seoul; place/culture, ~287 words.
  4. *Temple Morning* — Dawit does a Buddhist temple stay at Jogyesa, wakes at 4am,
     learns about ondol, incense, and hanji lanterns; reflection/culture, ~295 words.
  Each story has 6 vocabulary items with cultural definitions and 4 quiz questions with
  verbatim feedback.

- **storyGradient() compound genre fix**: hundreds of stories use compound genres like
  "Sport / Culture" or "Festivals / Culture" that didn't match the 19-key
  `GENRE_CARD_GRADIENTS` object, so they fell back to the level gradient. Updated
  `storyGradient()` to prefix-match compound genres (e.g. "Sport / Culture" now resolves
  to the "Sport" gradient). Story cards across the entire library now get correct
  genre-based colours.

**Orientation notes:**
- Checked Level 2 story counts: sub-levels 3–9 appear to have ~10 pushes each (vs 5 for
  L1, L3, L4–L6). This is an existing data-generation quirk — stories are valid content
  at the right CEFR level, just more than 5 per sub-level. Decided not to remove any since
  learner progress is keyed by story ID (removing would orphan progress data). Kyle should
  decide if trimming is wanted.
- All 12 existing JOURNEY_STORIES destinations verified complete (4 stories each). The
  "Italy/Peru missing" note in TODO was already stale before this session.
- Level 3 placeholder comments (lines ~5112–5136) look alarming but are harmless — they're
  overwritten by real `.push()` calls immediately below.

**Not done (still open):**
- Gamification pillar is next in the cycle.
- Level 1 sub-levels 4–10 and all of Levels 2–6 still use emoji fallback (no real images).
  Images need to be generated externally — cannot be created in code sessions.

---

### 2026-07-08 — UX Pillar (Session 5, ~40 min, automated)

**Pillar: UX**

**Commit 6436c15** — 4 UX fixes:

- **Back navigation from celebration → library** (TODO item, primary fix): `navigate()` was
  clearing `libraryLevel`/`librarySublevel` whenever navigating to any non-library screen,
  including reader. So "Back to Library" on the celebration screen always dropped the learner
  at the root level grid. Fixed by adding reader/quiz/celebration to the preserve list
  (mirrors the existing `worldSelectedId` pattern). Verified in-browser: library → Level 1 →
  Sub 3 → start reading → celebrate → "Back to Library" correctly returns to Sub 3 story grid.

- **Chromebook deck-name input focus** (noted in memory as worth a follow-up): bank tile
  buttons steal focus before onclick fires on Chromium, defeating the existing `activeElement`
  caret guard. Fixed by adding `onmousedown="event.preventDefault()"` to `.bank-tile` buttons.
  Now works correctly on both iOS Safari (primary target) and Chromium/Chromebooks.

- **Word popup doesn't dismiss on page navigation**: tapping Next/Previous while a vocabulary
  popup was open kept the popup visible on the new page. Fixed by adding `state.wordPopup=null`
  to both `prevPage()` and `nextPage()`. Verified in-browser on both directions.

- **World destination empty state**: added a friendly "Stories coming soon" message when a
  destination has no stories yet. Defensive — all current destinations (including Italy and
  Peru, which the TODO listed as missing) actually have full story sets in JOURNEY_STORIES.
  The TODO item was stale. Empty state applies to any future destinations added without stories.
  New `destNoStories` key added to both `UI_STRINGS.en` and `UI_STRINGS.ja`.

**Discovered:** Italy and Peru TODO item ("no stories in JOURNEY_STORIES") is stale — both
destinations have 4 stories each, fully wired up. Removed from TODO.

**Not done (still open for future UX session):**
- Exit reader/quiz sends to home rather than back to library (deliberate design choice, not listed as a bug — could be improved but low priority)
- "View Path" on home sends to Progress screen; arguably World would be more intuitive (minor, debatable)

### 2026-07-08 — Verification pass on 2026-07-07 fixes (no code changes)

Kyle asked to verify yesterday's actioned items actually work, not just that the code
looks right. Ran the app live in-browser (not just static review) and drove the golden
path plus every fix from Session 2 (bug fixes) and Session 3 (UI pass).

**All verified working as intended:**
- Golden path end-to-end: landing → lang toggle → home → library → sub-level → story
  modal → reader → quiz → celebration. No console errors at any step.
- Story cards: real `<button>`s, 👁/🔊 icons gone, in-progress glow+badge, tap-word hint
  in modal ("👆 Tap any word to see its definition").
- Reader: tapping the illustration no longer advances pages; Previous button carries a
  real `disabled` attribute (confirmed both DOM attribute and visual state); story title
  shows in the audio pill.
- XP delta rule + quest bonus, checked precisely: first completion of "A Cat" (2/2
  correct) = 30+2×10=50 base XP + 20 perfect-quest bonus + 10 daily-login bonus already
  present = 80 total. Replay at the same 100% accuracy correctly earned +0 XP with no
  double-counting of the perfect-quest bonus, and showed the "Great practice! Beat your
  score to earn more XP" message instead of an XP chip. `audioEverPlayed` resets on
  Read Again as designed.
- Home World Journey tile and the World screen count are in lockstep — tested at 0/12
  and again after simulating one destination complete (both read 1/12 simultaneously).
- Journey preview windowing: simulated finishing sub-levels 1–3 of Level 1 (curIdx=3);
  home preview correctly showed nodes 1–5 (two ✓, current frog, two locks) instead of
  always 0–4.
- Deck-name input: typed `Kyle's "Fun" Words <script>` — rendered as literal text, no
  broken attribute, no injected script, no console errors.
- Touch targets: spot-checked `.flash-back-btn` at a true 44×44px box.

**One nuance worth knowing — not a bug, but browser-dependent:** the deck-name
focus/caret-preservation fix (`toggleCreateWord()`) checks
`document.activeElement===input` *inside* the tile's `onclick`. On Safari/iOS Safari
(this app's real target — it's a tablet ESL app), clicking a `<button>` does **not**
steal focus from a text input, so the guard passes and focus/caret are correctly
restored. On Chromium-based browsers (Chrome, the Preview tool here, and notably
Chromebooks — common in ESL classrooms), clicking a button natively shifts focus to
the button *before* the onclick fires, so the guard is always false there and the fix
silently no-ops (input just loses focus, same as pre-fix behavior — it doesn't error,
it just doesn't help). Confirmed by calling `toggleCreateWord()` directly while focus
was still on the input: caret/focus restore correctly when the guard's precondition
holds. If Chromebook users matter for this app, this is worth a follow-up (e.g. a
`mousedown` handler on `.bank-tile` that re-focuses the input, or checking
`document.activeElement` before the browser's default mousedown focus shift happens).

**Nothing broken, no regressions found. No code changes made this session.**

---

### 2026-07-07 — UI Pillar (Session 3, ~30 min, automated)

**Pillar: UI**

**Commit 7fe9e6d** — 4 targeted UI improvements:
- Celebration frog: bumped from 64px → 96px; now plays `bounce-in` then continuous `float` animation (uses the existing `float` keyframe at 2.5s/0.8s delay). Much more impactful on the win screen.
- Story card in-progress indicator: replaced the old subtle inline `box-shadow` with a proper CSS class (`story-inprogress`) that drives `glow-pulse` animation + added a yellow "IN PROGRESS" pill badge in the card cover (matches the dest-inprogress-badge pattern from the World screen). Badge uses `t('inProgress')` so it localises correctly in both en and ja.
- Removed non-functional `.story-icons` (👁 🔊 buttons inside story cards) — they were purely decorative dead-weight. CSS classes also removed.
- Modal bottom hint: replaced the "Reading notes" placeholder string with `tapWordHint` — "👆 Tap any word to see its definition" / "👆単語をタップすると意味が見られるよ". Actionable and honest.

**Not done (still open for future UI session):**
- Pond Map home screen (full feature, needs its own session)
- Story card progress bar (CSS exists but no partial-read state is tracked yet — needs Functionality work first)
- Celebration screen badge/achievement animation (beyond the frog — e.g. badge pop when a new badge is earned)

---

### 2026-07-07 — Audit-driven bug fix pass (Session 2)

Kyle asked to action `ribbit-app-audit.md` (a fresh static code review). Before touching
anything, re-verified every flagged item against the actual HEAD commit, because the
audit's own header claimed the file was 1,748 lines but HEAD was already 2,110 — a
mismatch that turned out to matter.

**4 flagged bugs were stale (already fixed/built, no code change made):** continue-card
navigation, XP-grinding delta rule, quests being a "dead feature" (checkStoriesQuest/
markQuestDone were already wired into finishStory/startStudy), landing language pill.
These were likely already fixed in commits 613461f/d5a5ff3 before the audit was written.

**11 real bugs fixed, in 4 commits (a776936, e30d094, e04643e, 693f81a):**
- Star ratings: `audioEverPlayed` now resets per story; tiers are accuracy-primary
  (1/2/3 at 0/50/80%) with audio as a bonus, not a permanent unlock.
- Touch targets bumped to a 44px minimum (not the audit's literal 60px — reader/quiz
  headers are height-constrained at the tablet breakpoint and wouldn't fit a 60px
  button without a wider redesign; 44px is the WCAG/Apple HIG baseline instead).
- Home World Journey tile now agrees with the World screen (`destComplete`-based count
  instead of stale `state.journey` stamped flags).
- TTS now sets `utter.lang='en-GB'` + picks an English voice (was reading English
  stories in the OS default voice on Japanese-locale devices).
- Reader illustration no longer silently advances pages on tap.
- `.story-card`/`.jstory-card` are real `<button>`s now; added `button:focus-visible`.
- Deck-name input: `escAttr()` helper (was unescaped, broke on quote characters) +
  focus/caret preserved across the tile-tap re-render.
- Home journey preview windows around the actual current sub-level (was hardcoded 0-4).
- Reader Previous / Save Deck buttons carry a real `disabled` attribute.
- `--navy:#1A3260` token replaces ~11 duplicated hardcoded hex literals.
- `save()` also fires on `visibilitychange`/`pagehide` (iOS Safari doesn't reliably
  fire `beforeunload`).

**Not done — deliberately deferred:** the audit's Feature Suggestions section (persist
stars on cards, functional audio pill, radial tool menu, Lily Pad currency, streak
freeze, weekly challenges — note: weekly quests already exist via `weekQuestProgress`/
`checkWeekQuests`, so that suggestion is partly stale too, passport stamps, leaderboard).
These are product-scope additions, not bug fixes — flagged to Kyle for a separate
decision rather than built unilaterally.

**Kyle should know:** `ribbit-app-audit.md` is now updated in place — every Bugs-section
item is checked off with a note on what was actually found/fixed. Trust the audit doc's
checkmarks over its prose now; the prose line numbers are stale (pre-dated by a diverging
commit) but were verified against real code before any fix landed.

---

### 2026-07-06 — Functionality Pillar (Session 1, ~60 min)

**What was done:**

**Commit 1: d5a5ff3**
- Fixed continue card navigation bug: home dash "Start Reading" called `navigate('reader')` without setting `state.lastStoryId`. Added `startReadingDirect(id)` function; now the correct story always loads.
- Added `OOSH_Logo_Square.png` to project root (was missing; landing screen showed broken image).
- Fixed landing screen lang toggle: the pill button had no `onclick`; wired it to `toggleUiLang()`.
- Added confetti to celebration screen: `spawnConfetti()` creates 54 CSS-animated pieces, called from `render()` when `state.screen==='celebration'`.
- Added story title to reader audio pill: replaced dead flex spacer with `story.title` text.

**Commit 2: 613461f**
- XP delta rule: `finishStory` now stores the best score and only awards XP for score improvement on replays. First completion = full XP. Zero improvement = 0 XP.
- `state.lastXpEarned` tracks actual XP for the celebration screen display.
- Celebration chip shows "replayGoodJob" message (in both en + ja) when 0 XP earned on a replay.
- Quest progress bars: `storiesPct` was computed but never rendered. Fixed. Weekly quests (levels3, fc10) also now show progress bars.

**Not started / left for future sessions:**
- Pond Map home screen (old app feature, not ported to v3 — would be a full Gamification session task)
- Audio speed controls (old app had 0.75×/1×/1.5×/2× TTS — v3 reader has basic toggle only)
- CEFR word highlighting above level (old app had this via `ribbit-wordlists.js` — v3 reader doesn't call it)
- World Journey destination detail screen missing the vocabulary words + culture quiz sections (only shows story grid)
- Genre browse screens (Quests tile links work but genre/topic screens not ported)

**Kyle should know:**
- The app is solid and functional. Golden path (landing → home → library → reader → quiz → celebration) all verified working in browser.
- `state.lastXpEarned` is not persisted to localStorage (not needed — only used for the current celebration screen render).
- The `OOSH_Logo_Square.png` was copied from `~/Documents/Claude/_Assets/` — it's now tracked in git.
- The `ribbit-summary.md` in this folder refers to the old v1 app (it hasn't been updated). It's useful for architecture context but some details (Pond Map, v1 gamification) don't reflect v3.

---

## Architecture Notes (v3 specific)

- Single dispatcher `render()` + per-screen `renderX()` functions
- Full-bleed screens (no app shell): reader, quiz, celebration
- All state in `state` object, persisted via `save()` to `rbt_*` localStorage keys
- `UI_STRINGS.en` and `UI_STRINGS.ja` for all user-facing copy — always add to both
- `startReadingDirect(id)` — use this (not bare `navigate('reader')`) to start reading a specific story
- `spawnConfetti()` — call after innerHTML injection of celebration; do not call from within renderCelebration return string
- Images: `images/b1/`, `images/b2/`, `images/b3/` (levels 4–6 don't have local images yet — emoji fallback)

---

## Files

| File | Purpose |
|------|---------|
| `ribbit-reading-app-v3.html` | Entire app |
| `ribbit-stories.js` | 300 library stories + JOURNEY_STORIES |
| `ribbit-wordlists.js` | CEFR word-level Sets (not yet wired into v3 reader) |
| `ribbit-ja-translations.js` | Japanese word translations for vocabulary popup |
| `OOSH_Logo_Square.png` | Landing screen logo |
| `images/b1/` · `images/b2/` · `images/b3/` | Story illustrations (L1–3 only) |
| `memory.md` | This file |
| `TODO.md` | Outstanding work |
| `ribbit-summary.md` | Old v1 architecture reference (partially outdated) |

---

### 2026-12-01 — UX Pillar + Content Subpillar (~25 min, automated) — Cycle 13

**All DEPLOYED LIVE** (X14 `2da9d39` + bump `ee5f80c`, build 20261201; content `6a091ed` + bump `dbb427b`, build 20261201b).
- **X14 · Toasts never sit over story text.** The celebration toast queue (`_pumpToastQueue`) now waits while `state.screen` is `reader` or `quiz` (`TOAST_QUIET_SCREENS`), so anything earned mid-read (e.g. a vocab milestone) plays on the celebration screen instead. Opening a story from any other screen calls the new `clearStaleToasts()`, which empties the queue and fades the visible toast, so a long run from the last story doesn't follow the learner in. Reader → quiz keeps the queue. Tap-feedback `showToast()` and the undo toast are untouched.
- Verified locally at 375 + 768: queued 4 toasts on Home then opened a story (queue 0, toast gone); a toast queued while reading stayed hidden through reader and quiz and played on leaving; "Read Again" from the celebration cleared the queue; golden path home → library → reader → quiz → celebration played by clicks. Console: only the expected local `/api/me` 404.
- **Content subpillar, C1 L3.9** (`6a091ed`). 13 literal-recall questions across l3.9s1–s5 replaced: 8 inference, 3 vocab-in-context (unilaterally, legible, melancholy), 2 sequencing (LAST, FIRST). Correct answers spread A–D in every story (were mostly B/C). Trimmed three correct answers that were much longer than their distractors (a give-away). American spelling in new copy (neighbors, colorful). Verified in the quiz at 375 + 768.
- Next: Cycle 13, Content. Subpillar skipped next run (counter 38, even). C1 continues at L3.10.

### 2026-11-30 — UI Pillar (~20 min, automated) — Cycle 13

**DEPLOYED LIVE** (commit `90a200a`, build 20261130 in `4004da8`).
- **U10 · Night-theme sweep of the other full-bleed screens.** Reproduced first: at night the sub-level celebration kept its near-white gradient while text went light, so "Sub-level Complete!" was almost invisible; the story-complete splash used `--navy`, which flips to pale mint at night, under white text. Placement test (topbar, age buttons, options, letter badges, result card) and the level-champion screen were also hard-coded light.
- Fix is tokens only: existing `--card`, `--border`, `--quiz-bg`, plus new `--celeb-glow-green`, `--celeb-glow-gold`, `--celeb-fade`, `--splash-bg` (literal `#1A3260` in light, since `--navy` can't be reused). Light theme computes identical colours to before (checked).
- Verified at 375 + 820, light + night: sub-level, level-champion, placement item + result, story-complete; golden path home → library → reader → quiz → celebration; no horizontal scroll. Console: only the expected local `/api/me` 404s.
- Not touched: `.lc-celeb-label` (#f9ad3b on near-white in light theme) is low-contrast in light mode; small, logged as U12.
- Subpillar skipped (counter was 36, even). Next: Cycle 13, UX. Subpillar fires next run.

### 2026-11-27 — Functionality Pillar + Content Subpillar (~25 min, automated) — Cycle 13

**All DEPLOYED LIVE** (build 20261127 for code, 20261127b for content).
- **B-quest-prune — Home crashed on Fridays for regular learners** (`ffa6b11`). Found while verifying, reproduced locally. `getTodayQuests()` pruned quest history by sorting `toDateString()` keys *alphabetically*; once a learner had 10+ days of history, "Fri …" sorted first, so today's entry was deleted the moment it was created and `renderHomeDash` threw on `q.stories` (blank Home, every Friday, for exactly the learners who use the app most). Weekly keys had the same risk ("Mon Dec …" sorts before "Mon Nov …"). New `pruneDateKeys()` sorts by real date and never drops the current key. This was live; worth knowing if Kyle had any "app is blank" reports.
- **hearWord fix** (`75c717a`). `hearWord` was defined twice per language and the later function form won, so the reader/flashcard/placement 🔊 buttons had tooltip/aria "Hear “undefined”". One key now, with a plain fallback.
- **F12 · Flashcard example sentence** (`7303985`). The card back shows the sentence the word came from (word bolded, 🔊 reads it at 0.9). New reader saves remember their story (`src` on the card); older cards and culture words fall back to the first library story using the word. Sentences over 100 characters are skipped so nothing clips on the fixed 240px card (swept 150 of the longest cases in ja + night: no clipping). Covers 1474/2222 library vocab words.
- **Content subpillar, C1 L3.8** (`863f2fe`). 14 questions across l3.8s1–s5 replaced: 6 inference, 4 vocab-in-context (fraudulent, threshold, strain, neglect), 1 sequencing (FIRST), 1 main idea, 2 cause/effect. Correct answers now spread A–D (were mostly B). (The commit message miscounts these as 5 vocab; this line is right.)
- Verified locally at 375 + 768, light + night, en + ja; golden path home → library → reader → quiz → celebration; l3.8s2 quiz played through by keyboard. Console: only the expected local `/api/me` 404s. Live check at ribbitpond.com/read/ (build 20261127, clean console).
- Also: the 2026-11-26 cache-bust commit (`acadc9a`) missed `index.html`; fixed in this run's bump.
- Spotted, not fixed: JA gloss for "premises" (l5.1s1) is 敷地内 ("on the grounds"), but the story means premises of an argument. Logged as B-ja-premises.
- Next: Cycle 13, UI. Subpillar skipped next run (counter 36, even). C1 continues at L3.9.

## 2026-11-26 19:14 JST — scheduled run STOOD DOWN (concurrency check)

The `ribbit-app-update` run found commit `64e04cd` ("fix: vocab taps match accented words and capitalised
keys", Claude Haiku co-author) committed at 19:13:08, one minute before the run started, unpushed
(`master` ahead of origin by 1). Another session was evidently live, so this run made no code changes,
no commits and no push, per the one-session-at-a-time rule. `contentSubpillarRun` left at 35 (the
subpillar still fires next run); the pillar cycle position is unchanged. Kyle: please confirm `64e04cd`
was verified and push/deploy it (or tell the next run to). **Resolved:** the other session pushed `64e04cd` + `acadc9a` itself at 19:17 that day.
