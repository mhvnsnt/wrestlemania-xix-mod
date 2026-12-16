# HANDOFF — wrestlemania-xix-mod

**Last updated: 2026-11-22 (America/New_York).**
**Repo:** `mhvnsnt/wrestlemania-xix-mod` (PUBLIC), default branch `main`.
**Purpose of this file:** any agent that picks up work here reads this FIRST, then the linked docs. It states what we've done, where we're at, and what we're working toward — so the owner can say "go to this repo, pick up the work" and you just know. Update this file in the same PR whenever the state changes (add, don't delete).

## 1. What this repo is

The WrestleMania XIX modding project — a clean workspace for research, tooling, and user-created mods for WrestleMania XIX (GameCube, GW9E78). The original game files are intentionally NOT included: add your own local game dump/files when ready, and keep them out of public commits unless you have the rights and permission to distribute them.

At 24.5 MB it holds the mod workspace: `teardown/`, `mods/`, `tools/`, `assets/`, `testbed/`, `tests/`, `docs/`. The full teardown mirror (2026-10-15) is in here, and the WMXIX work feeds Western Heart's wrestling side — the game-reverse-engineering workbench is where the cross-game teardown work lives.

## 2. Where we're at

### DONE
- **Complete teardown mirror (2026-10-15):** the full WrestleMania XIX teardown mirror is in the repo (README documents it). The game is torn down; the mirror is the record.
- **AGENTS.md + anti-clobber laws (2026-10-17, PR #17):** `AGENTS.md` with the owner's anti-clobber laws, plus the working-method statement (2026-10-27, commit `3680970`).
- **Last push 2026-11-20** (repo metadata; no new content commits after Oct 27 — the push reflects repo-level activity).

### IN PROGRESS
- **Three open PRs:** PR #20 — "Docs: pre-made parts first rule" (2026-11-20, `docs/premade-parts-first`); PR #19 — "Docs: sourcing rule" (2026-11-19, `docs/sourcing-rule`); PR #18 — "Teardown mirror: WMXIX YOBJ/YANM/DOL decoder work from game-reverse-engineering branches" (`mirror/teardown-wmxix-20261019`, open since Oct 19). Next step: a merge call on #18, #19, #20 — #18 is the real work (decoder mirror), #19/#20 are docs rules.
- **Mod tooling in the workspace:** `tools/`, `testbed/`, `tests/` exist; what the next mod or decoder step is is not recorded in the repo state read 2026-11-22.

### BLOCKED
- **Nothing recorded as blocked in the repo state read 2026-11-22.** No blocked item is named in this repo. The open PRs are awaiting a merge decision, not unblocked work.
- **Standing boundary, not a block:** original game files are never committed here. Mods are built from the user's own local dump, kept out of public commits.

## 3. What we're working toward

**The goal:** WrestleMania XIX fully decoded and moddable — YOBJ/YANM/DOL decoders working, mods built on the real files, feeding Western Heart's wrestling systems.

**The bar (owner):** PULL-100% — the real files, pulled from the real source, wired in; REAL-SOURCE-ONLY — no hand-tooled lookalikes; NO-DEFERRAL — get the full game, all files, whatever decryption/decompiling it takes. ARCHIVE-ORG-FIRST for any acquisition. Done means decoders that actually decode and mods that actually run — proven, not described.

**In order:** (1) merge or close PRs #18, #19, #20; (2) finish the YOBJ/YANM/DOL decoder work; (3) next mod per the owner's call.

## 4. Standing rules that apply here

- **Branch → PR → merge, always.** Never push to main directly. Add-only, zero-conflict PRs, no force pushes.
- **Checkpoint-and-save law:** CHECKPOINT.md first, update after every step; the repo is the save; resume, never restart.
- **No-temp-storage law:** nothing in /tmp or any wipeable location, ever. Everything goes straight into the repo or a durable folder the second it exists.
- **Never-delete-game-files / store-verify-clear:** game files (ISOs, ROMs, full-game archives, teardown source) are NEVER auto-deleted. They leave local disk only after verified 100% on GitHub OR TeraBox, with retrievability proven and the deletion logged. Never kill in-progress downloads/uploads.
- **Original game files stay OUT of this public repo.** Mods are built from the owner's own local dump. Nothing gets committed here unless there are rights and permission to distribute it.
- **Archive-org-first law:** for ANY game acquisition, archive.org is checked FIRST — live, with the item's actual files inspected. A stale note is NOT a check.
- **Real-source-only:** every part comes from the actual source code and files, wired up fully. No hand-tooled lookalikes, no fake panels.
- **Anti-clobber law (owner 2026-10-17):** do not clobber other lanes' work. Add, don't overwrite.
- **No-gaps / solve-it law:** a gap or block is never the end of the work — route-switch until it's done or every reasonable route is exhausted with exact errors recorded.
- **Licence-not-a-gate:** licence status never gates pulling in material that helps; licence/source is still logged honestly next to the item.

## 5. Key files and paths

| What | Where |
|---|---|
| Modding overview (start here) | `README.md` |
| Teardown mirror | `teardown/` |
| Mods | `mods/` |
| Tooling / decoders | `tools/` |
| Assets | `assets/` |
| Testbed + tests | `testbed/`, `tests/` |
| Docs | `docs/` |
| Agent notes / working method | `AGENTS.md`, `WORKING-METHOD.md` |
| Open PRs | #18 (YOBJ/YANM/DOL decoder mirror), #19 (sourcing rule), #20 (pre-made parts first rule) |
| Main teardown workbench | `mhvnsnt/game-reverse-engineering` |

There are no releases in this repo. Original game files are intentionally absent.

## 6. Open decisions needing the owner

- **Merge PRs #18, #19, #20?** #18 is the YOBJ/YANM/DOL decoder mirror from the game-reverse-engineering branches — the real work. #19/#20 are docs rules. Merging #18 lands the decoder work; leaving it open leaves the mirror out of main. His call — lanes do not decide merges.
- **What's the next mod / decoder step after #18?** Not recorded in the repo; his call, not a lane's guess.
- **No other owner decision is recorded as open in this repo's state.**

## 7. How to pick up

1. Read this HANDOFF.md first, then `README.md`, `AGENTS.md`, and `WORKING-METHOD.md`.
2. Check the three open PRs (#18, #19, #20) — leave them alone unless told to merge.
3. Never commit original game files here. Work from a local dump; keep game files out of public commits.
4. Check what other agents are already doing before starting anything (never start a duplicate session; anti-clobber: add, don't overwrite).
5. Resume from the stated next step — never restart, never re-derive finished work.
6. Land work branch → PR → merge, add-only. Update this HANDOFF.md in the same PR when the state changes. Prove decoder/mod work by running it, not by describing it.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->
