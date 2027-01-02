---
name: clean-prose
description: Rewrites existing chapter files into the plain translated-web-novel voice defined in AGENTS.md while preserving 100% of plot events, names, numbers, styling details, secrets, endings, and BookBird formatting.
---

# `/clean-prose` — Reusable Chapter Prose-Cleaning Workflow

Use this workflow whenever the user asks to clean, smooth, or rewrite the prose of one or more published chapters into the **TRANSLATED WEB-NOVEL VOICE** defined in `AGENTS.md`.

> **CRITICAL — SPOILER FIREWALL:**
> Never print, quote, summarize, or allude to `.vault/` contents (`WORLD_LEDGER.json`, `ARC_ROADMAP.md`, `ROLLING_MEMORY.md`), hidden secrets, or upcoming plans in chat. Keep all internal work silent and confirm only which chapter(s) were cleaned and pushed.

---

## Step 1 — Parse Target Scope

Accept any of the following target formats from the user:
* **Single chapter:** e.g. `7` → `chapters/ch_0007.md`
* **Explicit range:** e.g. `7-10` → `chapters/ch_0007.md` through `chapters/ch_0010.md`
* **Open-ended range to latest:** e.g. `7-latest` → `chapters/ch_0007.md` through the highest-numbered file in `chapters/`
* **Latest chapter only:** `latest` → the highest-numbered `chapters/ch_XXXX.md` file in `chapters/`

List `chapters/` to confirm the exact zero-padded filenames (`ch_XXXX.md`) and determine the highest-numbered chapter (`LATEST`).

---

## Step 2 — Load Voice & Story-Logic Target

Read `AGENTS.md`, focusing closely on **Section 5: TRANSLATED WEB-NOVEL VOICE & STORY-LOGIC CRAFT** and its **Gold-Standard Voice Anchor**:
* **Voice Target:** Smooth, plain, idiomatic English translation of a popular Chinese urban web novel (*上門龍婿* style)—complete conversational sentences, plain dialogue and reaction beats (*smiled faintly and said, nodded, frowned slightly, waved a hand, was stunned for a moment*), clear cause-and-effect transitions (*Hearing this..., Seeing his calm expression..., After a brief pause...*), explicit stakes and social hierarchy, and an unhurried, matter-of-fact protagonist voice. Smooth out Western thriller cadence, clipped fragments, clever one-liners/callbacks, micro-measured voice beats, AI cliché props/similes, and heel-click foley.
* **Story-Logic & Continuity Target:**
  - **Outfit Continuity & Footwear Variety:** Remove repeated full outfit recaps across continuous scenes or within the same scene; keep outfits introduced cleanly once per new scene (or layered in increments) and rotate pointed, round-toe, and almond-toe heels (including nude heels with skin-tone/nude sheer stockings where fitting) as casual, incidental details.
  - **Competence Boundaries:** Keep Shen Yan speaking in plain, traditional-medicine terms; shift modern industrial, clinical, lab-assay, or corporate/M&A jargon to the specialists around him (Gu Qinghuan, Bai Ningxue, R&D engineers, doctors, lawyers) whenever appropriate.
  - **Hierarchy, Face & Wealth Realism:** Keep Shen Yan calm and respectful with elders (framing restrictions as polite medical advice), ensure ultra-wealthy characters replace rather than mend damaged wardrobe items, and ensure junior moves against senior/patriarch figures have clear on-page grounding.
  - **Earned Logic & Herb Variety:** Keep capabilities, remedies, and props grounded in established clinic practice or scene context, and vary everyday TCM herbs instead of defaulting to mugwort.

---

## Step 3 — Rewrite Target Chapter(s) in Place

For each target `chapters/ch_XXXX.md` file in order:

1. Read the entire chapter carefully (plus the tail of the prior chapter when checking scene continuity).
2. Sweep both **voice** and **story-logic/continuity** into the exact plain translated-web-novel standard defined in `AGENTS.md` (matching the Gold-Standard Voice Anchor's rhythm and plainness).
3. **Strict Preservation Checklist (100% Fidelity):**
   - Preserve 100% of plot events, beats, reveals, and cause-and-effect sequence.
   - Preserve every character name, title, organization, venue, medicine/elixir name, and exact number (prices, quantities, dates, times, percentages, ages).
   - Preserve natural urban styling and wardrobe presence (skirts/dresses, sheer stockings/pantyhose, high heels) without recapping an already-established outfit across continuous scenes.
   - Preserve all secrets, iceberg gating, and exact chapter ending / inflection point.
   - Preserve `# Chapter N: Title` on the first non-empty line and `---` on its own line for every scene break.
   - Maintain target chapter length (**1,500–2,000 words**) and keep intimate scenes evocative while strictly banning crude anatomical slang.
4. Save the cleaned chapter back to `chapters/ch_XXXX.md`.

---

## Step 4 — Sync Rolling Memory Tail (If Latest Chapter Was Cleaned)

If the target scope included the highest-numbered (`LATEST`) chapter in `chapters/`:
1. Read `.vault/ROLLING_MEMORY.md`.
2. Replace **ONLY** the saved `Last 500 Words` section in `.vault/ROLLING_MEMORY.md` with the **exact final ~500 words** of the newly cleaned latest chapter.
3. Do NOT alter any arc summaries or other `.vault/` files unless explicitly requested.

---

## Step 5 — Commit & Push to `main`

1. Stage all modified files (`chapters/ch_XXXX.md`, plus `.vault/ROLLING_MEMORY.md` if updated). Do NOT create `chapters.json`.
2. Commit with a spoiler-free commit message (e.g., `Clean prose for Chapters X-Y`).
3. Push to `main` (if direct push to `main` is blocked, push to a branch, create and merge a PR into `main`, delete the branch, and pull `main`).
4. Reply with a concise, spoiler-free confirmation naming only the cleaned chapter(s).
