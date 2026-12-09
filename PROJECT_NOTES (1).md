# Rewire: project notes

The single place to catch up on Rewire: what it is, where everything lives, every decision made so far, and what's next.
**If you're Claude in a new conversation, read this whole file first, then read `source/rewire.html`.**

_Last updated: December 9, 2026 · current version 10_

---

## 1. What Rewire is

A daily neuroplasticity ("use it or lose it") brain-training web app built by **Kellan Ismail**, a premedical neuroscience student at Michigan State University (applying to medical school in **May 2028**). It supports his application's adaptation theme.

- Eight cartoon mini-games, each built on a published research task, with adaptive difficulty and a daily three-game circuit aimed at the player's weakest skill.
- Puzzle Lab (its own Puzzles tab): medical crosswords (5×5 Mini, 11×11 Daily, 13×13 Challenge), Term Lab (medical word building), Synonym Sprint (timed synonyms, Everyday and Medical modes), Case of the Week (clinical neurology cases). Kellan plans 6 puzzles total; #5 and #6 are still to come.
- Optional anonymous accounts with cloud sync (Supabase), five required sign-up questions, and a Privacy Policy (in the app and as `privacy.html`).
- Progress tracking, medical-training ranks, badges, weekly challenges, Mastery levels, daily cited brain facts, References, About page, settings and accessibility, background music, installable offline app.

## 2. Where everything lives

| What | Where |
|---|---|
| Live app on Claude | https://claude.ai/artifact/SW48eRg3gryAx2becwgMFc (always the newest version; Claude can read the full code back from this link) |
| Public site | https://kellanismail.github.io/rewire/ |
| GitHub repository | https://github.com/kellanismail/rewire |
| Master source code | `source/rewire.html` (one file: HTML + CSS + JavaScript) |
| Site files (generated) | repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` |
| Build script | `source/build-site.js` (also writes `privacy.html`) |
| Account database | `source/supabase/schema.sql` + setup guide `source/supabase/SETUP-ACCOUNTS.md` |
| Privacy Policy URL (for the App Store) | https://kellanismail.github.io/rewire/privacy.html |
| Crossword tools | `source/crossword-tools/` |

## 3. How to update the app

1. Edit `source/rewire.html` (this is also what gets published to the Claude link).
2. Run `node source/build-site.js` from the repository root. It writes `index.html`, `manifest.webmanifest`, `sw.js` and `privacy.html` at the root (adds the doctype, mobile viewport, icons, manifest link and service-worker registration that Claude's viewer normally supplies).
3. Commit with a clear message, e.g. `Version 8: ...`.
4. Bump `const APP_VERSION` in `rewire.html` for each release (shown on the About page; also names the offline cache).

Kellan has been uploading files by hand on github.com (Add file → Upload files). Only `index.html` (plus `sw.js` and `privacy.html` when the version changes) usually need re-uploading; icons and manifest rarely change.

## 4. Kellan's working preferences (important)

- **Never build a new version until Kellan explicitly says so** ("go", "let's do it", "next iteration"). He sends notes first; Claude keeps a running list and confirms it, without generating.
- He likes: explanations in plain language, a short summary of what changed, honest testing notes, and flagged items to review.
- Design style he chose: **playful cartoon** (thick outlines, hard offset shadows, bright colors, mascot "Neuri", a purple neuron).
- Sound and music start **muted/off**; preferences are remembered.

## 5. Decisions already made (don't relitigate)

**Content and integrity**
- Science claims stay honest: practice improves the trained tasks; far transfer is limited (2014 consensus statement). The app never promises to raise IQ and says it's not diagnostic.
- Citations use **AMA style**, listed on the References tab with a "✓ Checked against source" or "Not yet checked" status. Only 2 are checked (Northwestern Medicine article; Gómez-Pinilla 2008). The rest were written from memory and need verification against originals.
- Daily facts are paraphrased (not copied) from two sources, interleaved in one rotation (20 facts): Northwestern Medicine HealthBeat, "11 Fun Facts About Your Brain," compiled by Kapil Sachdeva, MD, updated June 2024 (NM_BRAIN); and Johns Hopkins Medicine, "The Power of Positive Thinking" (JHM_POSITIVE; no author/date shown, text pasted by Kellan because the site blocks automated readers). Both count as "brain facts." Pop-up and Facts tab show each fact's own source + link. Facts tab shows the last 7 calendar days. JH facts use "linked to"/"less likely" wording (observational research, not causation). Note: a few of those facts are popular simplifications (60% fat, brain "fully formed" at 25, spinal cord stops growing at 4); quoted accurately and credited, but peer-reviewed replacements would be stronger.
- Copyright: summarize sources in your own words; never reuse figures/tables as images.

**App text**
- No mention of Claude anywhere in the app or the built site files (Kellan's decision; he'll answer honestly if asked). These source notes and build-script comments may mention Claude.
- About page has a Privacy & disclaimer summary (no personal info; accounts optional; Google Fonts / hosts may log IPs; not medical advice; Reduce motion) plus a link to the full Privacy Policy (`#privacy` view, between `<!--PRIVACY:START-->` / `<!--PRIVACY:END-->` markers; the build copies it into `privacy.html`). Update the effective date when it changes.

**About page**
- Uses the lightly polished version of Kellan's "Why I built Rewire" text, signed "Kellan Ismail."
- **No** "how Rewire was made" / AI-assistance section (Kellan's explicit decision).
- **No** phone, home town, GPA, test scores, awards, or photo. **No** contact email yet.
- Placeholders ready (hidden until filled): `ABOUT_VIDEO` (YouTube link, Unlisted is fine, or a video file path) and `CONTACT_EMAIL` (Kellan will create a dedicated address). Both are constants near the About code in `rewire.html`.
- About-me content comes from his résumé: MSU neuroscience; research assistant, Bhattacharya Lab (MSU IQ), single-cell/spatial transcriptomics with Python + ML; former medical assistant (internal medicine & pediatrics practice); McLaren Greater Lansing volunteer; Motown Mercy director of partnerships; Learn to Be tutor; National Kidney Foundation volunteer; martial arts, golf, weightlifting, SCUBA, travel.

**Goal: iPhone App Store release** (iPhone only; Kellan has a Mac; Capacitor wrapper later; free for now, open to monetization later). App Store needs: in-app account deletion (done), privacy policy URL (done), privacy "nutrition labels", enough native value to avoid minimum-functionality rejection, 13+ accounts (COPPA).

**Accounts (built in v9)**
- **Anonymous codes**: four words + two digits, e.g. `MAPLE-OTTER-RIVER-CLOUD-42`, from a 1,444-word list of friendly words (`CODE_WORDS`), drawn with `crypto.getRandomValues`. No name, email or phone. Lost code = unrecoverable (said plainly in the app and policy).
- The app sends `key = SHA-256("rewire:" + code)`; the server stores SHA-256(key) again. Table `rewire_accounts` has row level security with no policies; the public key can only call five SECURITY DEFINER functions: `rewire_create_account`, `rewire_get_account`, `rewire_save_progress` (revision check), `rewire_update_profile`, `rewire_delete_account`. Tested on PostgreSQL 16.
- Sync is local-first: saves push ~2.5 s later; the app pulls on open and when it comes back to the foreground. If both the account and the device changed, the player chooses "Use my account's progress" or "Keep this device's progress". Settings, the daily-fact log and sample data never sync. Sample data is off while signed in.
- Settings → Account: create, sign in with a code, sync now, show my code, edit answers, sign out (keep or clear this device), **Delete my account and data** (two taps, optional erase of this device). Home shows a dismissible "Keep your progress safe" card.
- Config: `SUPABASE_URL` and `SUPABASE_ANON_KEY` constants near the top of the accounts code. **Empty until Kellan creates the Supabase project** (see `supabase/SETUP-ACCOUNTS.md`); until then the app says accounts aren't available and works exactly as before. The Claude preview can't reach outside services, so accounts only work on the GitHub site / iPhone app.

**Sign-up questions (required to make an account; not skippable; editable in Settings)**
1. Age range: Under 13 · 13–17 · 18–24 · 25–34 · 35–44 · 45–54 · 55–64 · 65 or older (no "prefer not to say"). Under 13 → neutral message, no account, play locally; remembered on the device.
2. Which best describes you? High school student · College student · Graduate student · Healthcare worker · Educator · Working professional · Retired · Other · Prefer not to say.
3. Are you on a medical path? Premedical student · Medical student · Resident or physician · None of these · Prefer not to say.
4. Main goals (pick one or two), branching on Q3. Medical path: MCAT · Premed or med school coursework · Medical vocabulary · Board exams (USMLE/COMLEX) · Stay sharp during long days or shifts · Neuroscience for clinical work. Everyone else: Keep my mind sharp · Improve focus · Improve memory · Learn about the brain · Help with school · Just for fun.
5. How did you hear about Rewire? App Store search · Friend or family · School or class · Social media · Healthcare professional · Event or poster · Other · Prefer not to say.
- Stored codes are listed in `SETUP-ACCOUNTS.md`. The server re-checks every answer.
- **Brain fog question: on hold** (legal concerns). Keep in mind for later.

**Research and AI (NOT YET)**
- **Survey: don't build until Kellan has a faculty mentor and IRB approval.** The Privacy Policy promises: answers aren't used for research; any study gets IRB review, is optional, and asks for separate in-app consent.
- **AI assistant: planned, do not build yet.** Scope: Rewire topics + premed coursework help. Model/provider decided later. Don't name a provider anywhere until it's implemented; once it is, the consent screen and Privacy Policy must name it (Apple's third-party AI disclosure rule).

**Puzzles / input**
- Typing puzzles use plain tiles + a built-in on-screen keyboard on touch devices (fixed to the bottom of the screen; `keyboardHTML()` / `bindKeyboard()`), and the physical keyboard on computers (global keydown -> `current.key`). No text boxes in puzzles: avoids iPhone zoom, autocorrect and Paste/AutoFill bubbles.
- Synonym Sprint: 90-second round (Gentle pace adds 50%), hand-picked accepted answers (`SYN_EVERYDAY`, `SYN_MEDICAL`), forgiving matching (case, spaces, hyphens, plurals, one-letter typos), hints cost points, Skip. Stars: Everyday 4/7/10 correct, Medical 3/5/8.

**Color themes**
- Classic, Ocean (Intern), Sunset (Resident), Forest (Fellow), Gold (Attending). Each recolors background + pattern, panels, accent, Neuri (`--mascot`) and the brain map; the four skill colors never change. Theme CSS is generated per theme for light and dark and also applies to `[data-accent]` preview cards.

**Games**
- Switchyard was replaced by Creature Keeper (too easy).
- Crossword variety rules (v9, in `gen.js`): no near-duplicates in one puzzle (plurals, -ING, EKG/ECG, ORS/ERS…, one answer inside another), at most 2 abbreviations per puzzle, reuse limits per tier (3-letter words ≤ 4 times, others ≤ 3, Mini ≤ 1–2), theme answers (7+ letters) never repeat anywhere, and clues never contain their own answer.
- The quick crossword is **5×5**, not 7×7: a 7×7 grid needs mostly 7-letter answers, which the hand-written word list can't fill.
- Shape Shifter Sort uses Okabe-Ito colors (color-blind safe); Potion Shop has a color-blind mode in Settings.

## 6. Next-version list (waiting for Kellan's go)

_(empty: version 10 shipped the Neuron Trail fix and modes, Potion Shop shuffle, chess facts, Pi Path and Opening Book)_

Undecided (Kellan: "keep these notes in mind, I'm not too sure yet"): Night Shift / Control Tower improvements: a guided practice round, an optional memory-helper strip (fewer points), misses that explain themselves, plainer instructions, a holding-pattern visual for Tower, a spatial "which bed" n-back ward for Night Shift.

Maybe later: "Fun facts about me" on the About page (Kellan will send them).

Before the App Store / IRB launch (when Kellan says): "recycle" all facts and content: re-verify every reference and swap popular-press facts for peer-reviewed ones.

## 7. Waiting on Kellan

- Video for the About page; dedicated contact email.
- Verification of the "Not yet checked" references (Kellan said he'd also add his own references to `MY_REFERENCES`).
- Brain Food section sources (so far only Gómez-Pinilla 2008, Nat Rev Neurosci).
- **Create the Supabase project** and paste the URL + publishable key (steps in `supabase/SETUP-ACCOUNTS.md`). Accounts stay off until then.
- **Contact email**: now also needed for the Privacy Policy and App Store listing (`CONTACT_EMAIL`).
- A faculty mentor + IRB (unlocks the survey and any research use of data).
- Fix on his résumé: ACT shows "34/46" (should be 34/36); "LinkedInURL" is placeholder text.

## 8. Ideas discussed for later (not scheduled)

Brain Atlas (tap brain regions, unlock as you play), Myth or Fact quiz, fixed-difficulty check-in assessments every 4 weeks (fair way to measure improvement, since adaptive levels shift), first-time tutorial + placement test, "What's new" changelog page, backup/restore, more crossword themes, peer-reviewed daily facts.

## 9. Version history

| Version | Highlights |
|---|---|
| 1 | Prototype: 4 games, daily rotation, adaptive difficulty, fading brain map |
| 2 | Cartoon redesign, sound, 6 themed games, points/combos/stars |
| 3 | Progress screen: charts, practice calendar, records, CSV export |
| 4 | Shape Shifter Sort, Neuron Trail, Puzzle Lab (crossword, Term Lab) |
| 5 | Did you know? pop-up, Facts tab, Creature Keeper, 11×11 crossword bank, game "juice" |
| 6 | Ranks, badges, weekly challenges, Mastery levels 11-15, References tab, 5×5 and 13×13 crosswords, Advanced Term Lab, cited NM facts |
| 7 | Background music, About page, Case of the Week, Settings & accessibility, installable offline app |
| 7.1 | Puzzles tab; bigger tab bar (bottom bar on phones) |
| 9 | Optional anonymous accounts (Supabase, code-based, cloud sync, conflict choice, delete account), five required sign-up questions, Privacy Policy (in app + privacy.html), crossword bank rebuilt for variety (Mini 20, Daily 14, Challenge 11; 901 answers; 381 new medical answers) |
| 10 | Neuron Trail redrawn as one drawing (lines always meet the neurons, smoother on phones) with Easy (growing trail, half points, practice only) and Hard modes; Potion Shop deals a shuffled deck (exact honest/lying mix, max 2 honest labels in a row, no word or ink 3 times running); chess added to About; 4 chess facts from Williams et al. 2025 (every 6th fact); Pi Path (puzzle #5, plus a daily row on Today); Opening Book chess trainer (puzzle #6, 24 openings) |
| 8 | Louder music + limiter; Johns Hopkins facts; Facts tab shows 7 days; Privacy & disclaimer; no Claude mentions in app; crossword rebuilt as tiles with a built-in phone keyboard (fixes zoom, Paste/AutoFill pop-ups and the overwrite bug); full-app color themes with preview cards; Synonym Sprint |

## 10. How the code is organized (`rewire.html`)

One file. Roughly in order:
- `<style>`: design tokens at the top (`:root`, with dark-mode overrides in two blocks), then components. Colors always come from tokens; both light and dark themes are designed.
- HTML: header (mascot, stats, Sound/Music/Settings buttons), `.mainnav` tab bar, then one `<section>` per view: `home`, `puzzles`, `progress`, `facts`, `refs`, `about`, `settings`, `play` (games and puzzles run here).
- Script (one IIFE): `Sound` (effects), `GAMES` (each game: params, rules, `run(ctx)`, science card), n-back engines, shapes, state/storage (`localStorage` key `rewire.v2`), ranks/badges/weekly challenges, home rendering, game runner + `makeJuice()` (points, combos, sparkles), `finish()`, Puzzle Lab (crossword banks `XW_BANKS` + `XW_CLUES`, Term Lab, Case of the Week `CASES`), progress charts, references (`REFERENCES`, `MY_REFERENCES`), daily facts (`FACTS`), `Music`, settings, About, accounts (config, `CODE_WORDS`, sign-up `QUESTIONS`, sync, pop-up "sheets" in `#acctModal`), routing (hash-based: `#puzzles`, `#progress`, `#facts`, `#refs`, `#about`, `#settings`, `#privacy`). Account info lives in its own localStorage key, `rewire.account`.
- Pi Path: `PI_DIGITS` (1,000 digits, the 3 counts as digit 1; computed with Machin's formula and Gauss-Legendre and cross-checked), `piState()` in `state.puzzles.pi` = `{ known, introduced, passedWeek, history, milestones, piday }`. `piRollover()` adds 3 digits when `passedWeek` (week of a perfect run) is before the current week. Milestones 10, 25, 50, 75, 100, then every 25; 3 stars each (doubled on March 14), counted in `puzzleStars()` via `piStars()`.
- Opening Book: `OPENINGS` (24 lines as `[uci, SAN, reason]`, checked for legality with python-chess; each ends on the player's own move once the idea is set up), `runChess(ctx, index, 'learn'|'practice')`, history in `state.puzzles.chess`. Pieces are our own SVG drawings (`PIECE_ART`). Only the book move is accepted; castling moves the rook; no engine.
- Game modes: a game with `modes:[{id,name,tag,note}]` gets a mode picker instead of "Let's go!"; the choice reaches `run(ctx)` as `ctx.mode`, `makeJuice(0.5)` halves points in Easy, and the history entry stores `mode`.
- Adding a daily fact: add `{ text, ref }` to `FACTS` (ref = an id in `REFERENCES`).
- Adding a reference: add to `MY_REFERENCES` (same shape as `REFERENCES`; `group: 'Your references'`).

## 11. Crossword tools (`source/crossword-tools/`)

Hand-written word lists (no outside dictionary): `medical.js` + `medical2.js` (about 760 medical words with clues), `general.js` (about 2,800 everyday 3-6 letter words), `general7.js` (7-letter words, experiments only), `clues.js` + `clues2.js` + `clues3.js` (clues for everyday words; `addclues.py` appends a JSON object of new clues to `clues3.js`).

- `gen.js`: builds symmetric American-style grids and fills them, applying the variety rules above. Settings via environment variables:
  - Mini 5×5: `N=5 LONGMIN=99 LONGLO=0 LONGHI=0 SEVENMAX=0 MAXROW=2 MINB=0 MAXB=4 CAP=1 CAP3=2 OUT=mini.jsonl node gen.js 24 <seed>`
  - Daily 11×11: `N=11 MINB=28 MAXB=36 CAP=3 CAP3=4 OUT=daily.jsonl node gen.js 7 <seed>`
  - Challenge 13×13: `N=13 LONGMIN=8 LONGLO=2 LONGHI=5 SEVENMAX=6 MAXRUN=13 MAXROW=7 MINB=38 MAXB=50 CAP=3 CAP3=4 OUT=chal.jsonl node gen.js 5 <seed>`
  - `PRIOR=a.jsonl,b.jsonl` counts existing puzzles toward reuse limits; `BANFILE=themes.txt` / `BAN=W1,W2` bans theme answers; `PART=k/n` gives parallel runs separate shares of the long words so they never collide. 11×11 and 13×13 are slow (minutes per puzzle); run several seeds in parallel.
- `select3.js <count> <out.json> <cap> <cap3> <bans|-> <pool.jsonl...>`: picks puzzles within the reuse limits (most medical answers first) and lists answers that still need clues.
- `export3.js mini9.json daily9.json challenge9.json`: checks every answer has a clue (and flags clues containing their answer), then writes `XW_BANKS`/`XW_CLUES` straight into `../rewire.html`.
- Current banks: `mini9.json` (20), `daily9.json` (14), `challenge9.json` (11).

## 12. How testing has been done

Each release was tested headlessly with Playwright (Chromium): every view loads without console errors; games start, take input and finish; crosswords validated structurally and solved via Reveal; light/dark themes; phone (390 px and 340 px), tablet and desktop widths with no sideways scrolling; GitHub build served locally, including offline mode via the service worker. Audio can't be heard in testing; Kellan checks music by ear.

v10 added: Neuron Trail line/neuron alignment measured on screen (0 px gap) at iPhone 13 size; Easy mode verified to grow by one neuron per round; 30,000 Potion Shop decks checked against the shuffle rules (0 violations); Pi Path wrong-digit stop, perfect run, simulated weekly reset (+3), new-digit highlight, peek and 10-digit milestone; Opening Book learn mode, practice with a wrong move and hint, a White line and a Black line with castling; every game and puzzle opened with no page errors.

v9 added: the account SQL run against a local PostgreSQL 16 as the public role (create, save, stale-save conflict, profile validation incl. wrong goal branch / under 13 / extra fields / 3 goals, direct table access denied, delete); a 40-check end-to-end account test with Playwright against a mock server that mirrors the SQL (sign-up flow and branching, code never stored, push/pull, adopt from another device, conflict choice, sign in on a second device with lowercase/spaces, offline, two-tap delete, deleted-elsewhere notice, under-13 path, no-config state); Daily and Challenge crosswords solved in the built site; phone screenshots of every account screen in light and dark.
