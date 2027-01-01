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

1. **Continuity Handoff:** Feed the exact last ~500 words of Chapter `N-1` (from `.vault/ROLLING_MEMORY.md` for the first chapter of the batch, and directly from the newly written `ch_XXXX.md` for subsequent chapters in the batch) into the drafting context for Chapter `N`.
2. **Formatting (BookBird):**
   - The first non-empty line of each file MUST be `# Chapter [N]: [Title]`.
   - Use `---` on its own line for any scene breaks.
   - Write **1,500–2,000 English words** of clean narrative prose (verify exact word count via `wc -w`).
3. **Voice & Craft:**
   - Crisp Chinese social physics (*mianzi*, seating/room hierarchy, tea pouring, stunned silence).
   - Calculating, blunt internal monologues for antagonists and bystanders.
   - Deadpan, economical dialogue for the protagonist—short, flat, mildly ironic; longer lines only when calmly dismantling a trap.
   - Clean English titles (`Elder`, `Miss`, `Young Master`, `Master`, `Director`, `Auntie`, `Old [Surname]`); zero romanized honorifics (`-san`, `-gege`, `-shifu`).
   - Zero Western therapy-speak, internet slang, Marvel quips, or video-game stat prompts.
   - If an intimate scene occurs, keep it evocative, unhurried, and unmistakable while strictly banning crude anatomical slang.

---

## Stage 3 — Auditor (Silent QA & Auto-Rewrite)

After drafting all 3 chapters, audit every chapter silently against `AGENTS.md`:

1. **Word Count Check:** Confirm each chapter is within **1,500–2,000 words** (excluding markdown header). Expand or tighten any chapter outside range.
2. **Iceberg Integrity Check:** Confirm zero premature reveals of Layer 1 (if unmotivated) or Layer 2 (strictly sealed until Ch. 101+).
3. **Prose & Anti-Western Scan:** Grep/scan for banned therapy-speak (`gaslight`, `trauma`, `toxic`, `boundaries`, `unpack`, `cringe`, `red flag`), romanized honorifics (`-san`, `-gege`, `-shifu`), video-game terms, and crude erotic slang (`dick`, `cock`, `cunt`, `pussy`, `tits`, `fuck`). Compare drafted dialogue and narration directly against the `BAD → GOOD` examples in `AGENTS.md` (`ANTI-NOIR & TRANSLATED-WEB-NOVEL VOICE`) and flag any clipped American noir fragments, Western mobster idioms, or overused literary tags (*"smiled thinly," "lowered his voice," "jaw ticked," "something flickered in his eyes"*).
4. **Anti-Clone Scan:** Confirm zero leaked names from existing web novels (`Jinling`, `Emgrand`, `Rejuvenation Pill`, `Tianxiang`, `Antique Street`, `Ye Chen`).
5. **Structure & Pacing Check:**
   - Confirm no >3 consecutive chapters without meaningful heroine presence.
   - Confirm sharp inflection-point endings on every chapter (no flat fade-outs).
   - Confirm smooth handoff between consecutive chapters.
6. **Styling & Gaze Check:** Flag overly sterile or unobserved heroine outfits across multi-chapter stretches (ensure legs, sheer stockings/pantyhose, high heels, and short or flared skirts/dresses appear frequently as natural urban wardrobe details where appropriate), while still catching repetitive phrasing.
7. **Auto-Rewrite:** If any chapter or scene fails any check—including any clipped noir fragments or Western thriller tags flagged against the `BAD → GOOD` examples in `AGENTS.md`—silently rewrite it in place and re-verify before moving to Stage 4 and committing.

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
