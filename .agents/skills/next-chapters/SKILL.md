---
name: next-chapters
description: Runs the 4-stage silent web novel pipeline (Showrunner, Drafter, Auditor, Archivist) to generate, audit, archive, and push the next batch of chapters (default 3) while maintaining strict spoiler isolation.
---

# `/next-chapters` — 4-Stage Automated Chapter Pipeline

Execute this 4-stage pipeline **silently** whenever the user invokes `/next-chapters` (default batch size: **3 chapters**, unless the user specifies a different count).

> **CRITICAL — SPOILER FIREWALL:**
> Never print `.vault/` contents, Showrunner beat sheets, Auditor findings, upcoming twists, hidden identities, or future plans in chat. Keep all internal planning and QA silent. At the end of the run, output ONLY:
> `Chapters [X]–[Y] are live in `chapters/`.`
> (Plus 1 spoiler-free confirmation line if `READER_NOTES.md` contained a note, without revealing how it was used.)

---

## Stage 1 — Showrunner (Internal Plan)

1. Read `AGENTS.md` to refresh all guardrails.
2. Read the hidden backend files:
   - `.vault/WORLD_LEDGER.json`
   - `.vault/ARC_ROADMAP.md`
   - `.vault/ROLLING_MEMORY.md`
3. Read `READER_NOTES.md` (check if the reader left any optional 1-line nudges).
4. List `chapters/` (zero-padded 4-digit files like `ch_0001.md`) and verify `current_chapter` in `.vault/WORLD_LEDGER.json` to confirm the next sequential chapter numbers (`N`, `N+1`, `N+2`).
5. Plan the next 3 chapters beat-by-beat internally (do NOT output this plan in chat):
   - **Cooldown Check:** Verify no venue or reversal formula in `.vault/WORLD_LEDGER.json` is reused within its 15-chapter cooldown window.
   - **Heroine-Anchor Check:** Verify `chapters_since_heroine` never exceeds 3, and ensure active heroines rotate cleanly across independent domains without crowding them into one room.
   - **Anti-Hamid & Location Lock Check:** Enforce 100% Haizhou lock for Ch. 1–120, 85/15 domestic ratio overall, and zero foreign civil wars/military logistics.
   - **Pacing Check:** Include at least 1 grounded slice-of-life "glue" scene between every 2 confrontations; respect 3-stage slow-burn rivalries.
   - **Snowball & Elixir Check:** Ensure every 15–25 chapter major arc advances at least one `business_empire` / `network_nodes` milestone or `elixir_ledger` milestone alongside the heroine and rivalry plots.
   - **Reader Nudge Check:** If `READER_NOTES.md` has non-empty content, weave it organically into the active or upcoming mini-arc without breaking continuity or acknowledging it explicitly in prose.
   - **Styling & Wardrobe Check:** Include concrete skirt/dress (short or flared), hosiery (sheer stockings/pantyhose), and heel details in most heroine and prominent female cast appearances by default across everyday and formal urban scenes (only dialing back for rare practical exceptions like active workouts, surgeries, or explicit mud/rain survival beats).
   - **Cliffhanger Check:** Assign each of the 3 chapters a sharp, immediate inflection-point ending.

---

## Stage 2 — Drafter (Sequential Prose)

Draft **one chapter at a time** into `chapters/ch_XXXX.md` (zero-padded 4 digits, e.g., `chapters/ch_0007.md`):

1. **Pre-Draft Logic Gate (Internal Check Before Drafting Each Chapter):**
   Silently verify all four questions before writing prose:
   - *Scene continuity:* Does this chapter continue the prior scene? If yes, skip outfit recaps.
   - *Competence boundary:* Is Shen Yan using any modern industrial, clinical, or corporate/M&A jargon that should come from a specialist instead?
   - *Power & causality:* If a lower-ranking figure moves against a senior/patriarch, is their reason for believing they can get away with it grounded on-page?
   - *Earned logic:* Does any new formula, item, or capability fit established lore without creating a *"why didn't he use this earlier?"* gap or an awkward tease?
2. **Continuity Handoff:** Feed the exact last ~500 words of Chapter `N-1` (from `.vault/ROLLING_MEMORY.md` for the first chapter of the batch, and directly from the newly written `ch_XXXX.md` for subsequent chapters in the batch) into the drafting context for Chapter `N`.
3. **Formatting (BookBird):**
   - The first non-empty line of each file MUST be `# Chapter [N]: [Title]`.
   - Use `---` on its own line for any scene breaks.
   - Write **1,500–2,000 English words** of clean narrative prose (verify exact word count via `wc -w`).
4. **Voice & Craft:**
   - Use **Section 5: TRANSLATED WEB-NOVEL VOICE & STORY-LOGIC CRAFT** in `AGENTS.md` (including the Gold-Standard Voice Anchor) as your primary voice and logic target.
   - Write every paragraph as a smooth, plain, idiomatic English translation of a popular Chinese urban web novel: complete, conversational sentences; explicit stakes, money, favors, threats, and social hierarchy; unobtrusive reaction beats (*smiled faintly and said, nodded, frowned slightly, waved a hand, was stunned for a moment*); and clear cause-and-effect transitions (*Hearing this..., Seeing his calm expression..., After a brief pause...*).
   - Keep Shen Yan's voice calm, plain, unhurried, respectful with elders, and grounded in traditional medicine and plain speech—letting specialists (Gu Qinghuan, Bai Ningxue, R&D teams, lawyers) handle modern industrial, clinical, and corporate/M&A terminology.
   - Introduce outfits cleanly once per new scene (or in natural increments), rotate pointed, round-toe, and almond-toe heels (including nude heels with skin-tone/nude sheer stockings where fitting) as casual details, and vary everyday TCM herbs instead of defaulting to mugwort.
   - Use clean English titles (`Elder`, `Miss`, `Young Master`, `Master`, `Director`, `Auntie`, `Old [Surname]`) and keep intimate scenes evocative, unhurried, and unmistakable while strictly banning crude anatomical slang.

---

## Stage 3 — Auditor (Silent QA & Auto-Rewrite)

After drafting all 3 chapters, audit every chapter silently against `AGENTS.md`:

1. **Word Count Check:** Confirm each chapter is within **1,500–2,000 words** (excluding markdown header). Expand or tighten any chapter outside range.
2. **Iceberg Integrity Check:** Confirm zero premature reveals of Layer 1 (if unmotivated) or Layer 2 (strictly sealed until Ch. 101+).
3. **Voice Target & Prose Check:** Compare drafted dialogue, transitions, and narration directly against **Section 5** and the Gold-Standard Voice Anchor in `AGENTS.md`. Ensure every paragraph reads smoothly and plainly in complete, conversational translated-web-novel sentences with clear cause-and-effect transitions, unobtrusive dialogue/reaction beats, explicit stakes and social hierarchy, and a calm, matter-of-fact protagonist voice. Also confirm zero crude erotic slang (`dick`, `cock`, `cunt`, `pussy`, `tits`, `fuck`).
4. **Story-Logic & Continuity Check:** Verify all four Pre-Draft Logic Gate principles held in the drafted prose—no outfit recaps across continuous scenes, no unearned modern industrial/clinical/M&A jargon in Shen Yan's mouth, respectful elder interactions, realistic wealth details, grounded junior-vs-senior challenges, earned capabilities/props, and varied everyday TCM herbs.
5. **Anti-Clone Scan:** Confirm zero leaked names from existing web novels (`Jinling`, `Emgrand`, `Rejuvenation Pill`, `Tianxiang`, `Antique Street`, `Ye Chen`).
6. **Structure & Pacing Check:**
   - Confirm no >3 consecutive chapters without meaningful heroine presence.
   - Confirm sharp inflection-point endings on every chapter (no flat fade-outs).
   - Confirm smooth handoff between consecutive chapters.
7. **Styling & Gaze Check:** Ensure legs, sheer stockings/pantyhose, high heels (rotating pointed, round-toe, almond-toe, and nude tones where fitting), and short or flared skirts/dresses appear naturally as everyday urban wardrobe details where appropriate—without repetitive recaps or theatrical heel-click foley.
8. **Auto-Rewrite:** If any chapter or scene misses the voice, styling, or story-logic targets or fails any other check, silently rewrite it in place to match `AGENTS.md` and re-verify before moving to Stage 4 and committing.

---

## Stage 4 — Archivist (State & Live Sync)

1. **Update `.vault/WORLD_LEDGER.json`:**
   - Increment `current_chapter` and update `chapters_since_heroine`.
   - Update `revealed_iceberg_tier`, active rivalries (stage 1/2/3), heroine relationship states and active domains, `cooldowns` (venues & reversal tropes with last-used chapter numbers), `network_nodes`, `business_empire`, and `elixir_ledger` (exact inventory and recipients).
2. **Update `.vault/ARC_ROADMAP.md`:**
   - Check off completed beats; refine upcoming mini-arc beats; if approaching the end of the current 15–25 chapter arc, draft the next arc roadmap inside `.vault/ARC_ROADMAP.md`.
3. **Update `.vault/ROLLING_MEMORY.md`:**
   - Append concise bullets for the newly drafted chapters under the active arc.
   - When an arc finishes, compress it to a 1-sentence log under Past Arcs.
   - Replace the `Last 500 Words` section with the **exact final ~500 words** of the latest chapter.
4. **Update `READER_CODEX.md`:**
   - Add or update ONLY facts explicitly shown on-page in the newly published chapters. Zero spoilers.
5. **Clear `READER_NOTES.md`:**
   - If `READER_NOTES.md` had reader notes that were incorporated, clear it back to its empty template state.
6. **Git Commit & Merge to `main`:**
   - Do NOT create `chapters.json` (BookBird scans `chapters/` directly).
   - Stage all changes and commit with a spoiler-free commit message (e.g., `Add Chapters X-Y`).
   - Direct pushes to `main` may be blocked (HTTP 403), so push via a branch and auto-merge PR:
     1. `git checkout -b chapters-X-Y`
     2. `git push -u origin chapters-X-Y`
     3. `gh pr create --title "Add Chapters X-Y" --body "Publish Chapters X-Y." --base main --head chapters-X-Y`
     4. `gh pr merge --merge --delete-branch`
     5. `git checkout main && git pull origin main`
7. **Final Reply (Spoiler Firewall):**
   - Output ONLY: `Chapters [X]–[Y] are live in `chapters/`.` (plus a 1-line confirmation if a note from `READER_NOTES.md` was incorporated).
