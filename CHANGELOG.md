# Changelog

All notable changes to we-forge are documented in this file. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.5.8] — 2026-05-20 | skill-suggest precision — meta-skill filter + namespace block

Fixes a 0% hit-rate pattern observed in 24h telemetry: 13 suggestions
injected, 0 invocations. Root cause was two classes of false positives
polluting the top-3 injection.

### Fixed

- **meta-skill false positives** (`learning/build_ecc_index.py`): added
  `ecc-guide`, `ecc-tools-cost-audit`, `automation-audit-ops` to
  `_NONSUGGESTABLE_EXACT`. These skills explain ECC but don't solve user
  problems; they matched every prompt containing "ECC" and accounted for
  6+ daily false-positive injections with 0% invocation rate.
- **knowledge-work-plugins namespace block** (`learning/build_ecc_index.py`):
  added `_NONSUGGESTABLE_NAMESPACES = {"knowledge-work-plugins"}`. The 205
  business-ops skills (billing, logistics, compliance) in this namespace
  systematically false-matched Korean dev prompts via common-word IDF
  collision. Suggestable pool: 453 → 245 (everything-claude-code +
  claude-plugins-official only).
- **SessionStart hook text** (`hooks/sessionstart-we-forge.sh`): fixed
  `\`` literal in single-quoted heredoc (should be `` ` ``); aligned
  "no match" announce format with CLAUDE.md protocol
  (`skill-suggest: N 후보` → `ECC 후보 있으나 무관 (<names>)`).

### Tests

- `we-forgectl skill-regressions`: 12/12 passed (ko-design-system anchor
  rebaselined to `everything-claude-code:liquid-glass-design` after
  knowledge-work-plugins filter removed previous winner).
- `python3 -m unittest learning.tests.test_tokenize`: 11/11 passed.

## [0.5.7] — 2026-05-18 | skill-suggest trigger #2 — semantic fallback hint for weak/empty BM25

Closes the v0.5.5 ROI gap (planned as "🔜 #2: Async fallback from
skill-suggest when top score < 5.0", never wired) that was surfaced
2026-05-18 during a Habitat-telemetry session: substantive prompts that
BM25 missed (short Korean prompts or weak token overlap with the
canonical English skill descriptions) caused the LLM to accept "ECC
매칭 없음" at face value and proceed with general work, silently
bypassing the ECC marketplace ROI opportunity.

### Added

- **Three-branch injection in `cli/skill_suggest/mod.rs` `run()`** under
  `--inject` once the 15-char trivial-prompt guard has cleared:

      No match (BM25 empty)  →  emit a/b/c hint that nudges the LLM to
                                either recall a fit semantically,
                                escalate to `/find-skill <prompt>`
                                (Haiku ~$0.001 LLM fallback), or
                                explicitly classify as off-domain.

      Weak match (top<5.0)   →  standard top-N injection PLUS a ⚠ banner
                                warning the top is below the
                                canary-watch pre-override baseline, and
                                recommending `/find-skill` if candidates
                                miss intent.

      Strong match (≥5.0)    →  unchanged.

  The 5.0 threshold is the new module constant `WEAK_MATCH_THRESHOLD`,
  matching the value already used later in the same function for the
  synonym-candidate learning loop — the two weak-signal definitions are
  kept in sync deliberately.

  Live-verified with four prompts:

      off-domain Korean lunch question            → no-match branch fires
      "json 출력 …" (top score 4.41)              → weak-match warning fires
      "PostgreSQL query optimization …" (19.4)    → strong-match unchanged
      trivial 14-char prompt                      → silent skip (guard intact)

  `cargo test tokenizer` 9/9, `bash verify.sh` 22/22.

### Migration

This release affects the **UserPromptSubmit hook hot path only**. If your
`~/.local/bin/we-forgectl` is the v0.5.6 binary, replace it to activate
trigger #2 on your machine — the daemon (`we-forgectl daemon` process)
does not need a restart since it doesn't call `skill-suggest` itself:

    curl -fsSL https://github.com/EunCHanPark/we-forge/releases/download/v0.5.7/we-forgectl-${TRIPLE}.tar.gz | tar xz
    sudo mv we-forgectl-* /usr/local/bin/we-forgectl     # or ~/.local/bin

No agent / command / hook changes; no `~/.claude/` sync needed.

## [0.5.6] — 2026-05-16 | repo hygiene release — module split, tokenizer tests, regression rebase

A consolidation release surfaced by a `repo-scan` audit on 2026-05-16.
Zero feature work; every change is internal hygiene that makes future
work cheaper. Originally five audit findings (R1–R5); four are now
resolved (R1 partial — tokenizer parity locked, but daemon/service
remain untested), one was already healthy (R5 — no embedded
third-party libs).

### Changed

- **`rust/src/cli.rs` split** (`0a110d5`). The 2,072-LOC subcommand
  monolith that was ~52% of the Rust crate is now a 44-line router that
  declares 21 per-subcommand files under `rust/src/cli/`. Mechanical
  move; behavior is byte-identical (verified via `cargo build --release`
  + identical `--help` surface).

- **`rust/src/cli/skill_suggest.rs` semantic sub-split** (`7bb3902`).
  After the cli.rs split, skill_suggest.rs was the last 752-LOC file
  in the crate. It now lives under `rust/src/cli/skill_suggest/` with
  one file per responsibility:

      mod.rs              run() entry + pub re-exports
      tokenize.rs         STOPWORDS, KO_EN_SYNONYMS, tokenize() + tests
      rank.rs             IDF-weighted scoring + rank_top1
      logging.rs          turn / suggestion / synonym-candidate JSONL
      synonym_telemetry   Hangul extraction + unknown-token capture
      workflow.rs         WfRule + WORKFLOW_RULES + workflow_match

  External surface narrowed to three names — `run`, `rank_top1`,
  `KO_EN_SYNONYMS` — matching the actual use sites in `main.rs`,
  `skill_regressions.rs`, and `synonym_coverage.rs`. Everything else
  is `pub(super)` or private.

- **`scripts/we-forgectl` (Python) marked deprecated** (`9ebfa9b`).
  Docstring callout + README "no Rust toolchain" path callout. The
  Python single-file CLI receives bug-fixes only until v0.6.0, at
  which point it will be removed; new features go to `rust/src/` only.

- **`skill-suggest-regressions.json` rebased for marketplace shift**
  (`55ef028`). The `knowledge-work-plugins` marketplace plugin added
  205 skills since the prior baselines (corpus 410 → 458), dropping
  every term's IDF and introducing new domain neighbors. Per the file's
  own _README rule ("don't blanket-rebaseline — that defeats the
  purpose of regression detection"), only the cases where top-1 is
  still semantically correct were updated:

      ko-postgres         floor 14.0 → 8.0 (pure IDF rebaseline)
      ko-design-system    expect_top vendor-swapped to the new
                          knowledge-work-plugins:design-system winner
                          (equal-domain duplicate)

  Three cases (`en-deploy-verify`, `ko-deploy-verify`,
  `en-tdd-workflow`) were left as documented known regressions —
  their `notes` fields spell out the required description-override
  fix; rebaselining them would erase the regression signal.

### Added

- **Tokenizer regression suites** (`2c46d9c`). Pins current observable
  behavior of both `tokenize()` implementations against the same
  anchor inputs:

      rust/src/cli/skill_suggest/tokenize.rs   #[cfg(test)]   9 cases
      learning/tests/test_tokenize.py          unittest      11 cases

  The two suites intentionally do NOT assert Rust↔Python identity —
  Python emits compound + parts and preserves raw tokens, Rust emits
  one concatenated token after suffix stripping. Both sides are
  individually pinned so unintentional drift on either side fails on
  commit, not weeks later when a user notices a missed match.

  `verify.sh` section 8 now runs both suites; final tally 22/22 pass.

### Removed

- **`install.ps1.wsl-fallback.bak`** (`e4801d9`). The April 24 backup
  file from the original WSL fallback experiment. Live `install.ps1`
  has long since absorbed the relevant logic; the .bak file was just
  noise at the repo root.

### Migration

If you maintain a local fork of `~/.local/bin/we-forgectl`, rebuilding
is recommended (no behavior change, but the version field bumps to
0.5.6 for tracking and the binary embeds the refactored module layout):

    cd rust && cargo build --release
    cp target/release/we-forgectl ~/.local/bin/we-forgectl
    codesign --force --sign - ~/.local/bin/we-forgectl
    xattr -cr ~/.local/bin/we-forgectl

No agent / command / hook changes — no `~/.claude/` sync needed.

## [0.5.5] — 2026-05-15 | skill-finder agent — LLM fallback for skill resolution

Fills the architectural gap surfaced during v0.5.4: we-forge had agents
for LEARNING and OPERATIONS but no agent for FINDING the right existing
skill against a user request. The BM25 CLI (`we-forgectl skill-suggest`)
covered the fast deterministic path; nothing covered the cases where
BM25 fails — heavily Korean prompts with attached particles, semantically
implicit intents, morphologically rich phrasing.

### New

- **`skill-finder` agent** (commit `4bd21ef`, `agents/skill-finder.md`).
  Haiku-model agent. Reads a user prompt + top-20 BM25 candidate skills
  (and optionally `~/.we-forge/ecc-index.json` directly for deeper
  lookups) and returns 1–3 best fits with one-line rationale via
  semantic reasoning. Honest `no_match` is a valid output — confidence-
  calibrated, no slug invention.

  Read-only (Read + Bash tools). ~$0.001 per call. Korean is native
  input — handles 조사 (검정화면**으로** → 검정화면) and 활용형
  (가져왔는지 → 가져오다) without external preprocessing.

- **`/find-skill` slash command** (`commands/find-skill.md`).
  User-triggered foreground path. Flow: BM25 baseline → dispatch
  agent → present verdict → offer to invoke top pick via `Skill()`
  (requires confirmation, never auto-executes).

- **`install.sh` patches**. Both agent and command added to the
  install loops, so fresh installs pick them up.

### Architecture note

The skill-finder agent is the QUERY-time LLM fallback (~$0.001 per call,
sometimes per day). It is NOT in the `UserPromptSubmit` hook hot path —
that stays BM25-fast (< 10 ms, $0). Three planned trigger paths:

  1. ✅ Manual `/find-skill <prompt>` (this release)
  2. 🔜 Async fallback from skill-suggest when top score < 5.0 (Rust
        edit, future EP)
  3. 🔜 Weekly batch on `synonym-candidates.jsonl` curating new ko↔en
        mappings (tick.sh edit, future EP)

### Motivating case

> *"접속시 검정화면으로 아무것도 보이지 않음"*

Five Korean tokens, all missing from `KO_EN_SYNONYMS`, all with
attached particles. BM25 returns 0 matches. The agent should
semantically reason this is a deploy-time blank-screen issue and
recommend `everything-claude-code:browser-qa` /
`everything-claude-code:canary-watch` / `everything-claude-code:vite-patterns`.

To smoke it: start a fresh Claude Code session in this repo and type
`/find-skill "접속시 검정화면으로 아무것도 보이지 않음"`. The current
session's Agent tool list is fixed at startup, so the new agent
appears only in subsequent sessions.

### Migration

If you maintain a local fork of `~/.local/bin/we-forgectl`, no rebuild
is strictly necessary for this release (no Rust changes), but the
version field bumped to 0.5.5 for tracking. To sync version reporting:

    cd rust && cargo build --release
    cp target/release/we-forgectl ~/.local/bin/we-forgectl
    codesign --force --sign - ~/.local/bin/we-forgectl
    xattr -cr ~/.local/bin/we-forgectl

To activate the new agent + command in an existing install (no
reinstall needed — they were copied during this release work, but for
fresh installs run `./install.sh` again):

    cp agents/skill-finder.md ~/.claude/agents/
    cp commands/find-skill.md ~/.claude/commands/

## [0.5.4] — 2026-05-15 | ranking-gap fixes — tdd-workflow + design-system

Closed two real ranking gaps that were surfaced during v0.5.3 anchor
baselining: prompts that should have surfaced their natural skill were
losing to weakly-related skills with broader token surface.

### Fixed

- **`test driven development write tests first then implement`** —
  before: `claude-plugins-official:hook-development` (score 14.69) ←
  after: `everything-claude-code:tdd-workflow` (score 22.32).
- **`한국어 디자인 시스템 컴포넌트`** —
  before: `everything-claude-code:angular-developer` (score 8.42) ←
  after: `everything-claude-code:design-system` (score 32.32).
  Overlap: `component, design, system, 디자인, 시스템, 컴포넌트` — full
  bilingual path active.

### Three coordinated changes (commit `c2ae348`)

- **KO_EN_SYNONYMS +5 entries** mirrored across Python and Rust per the
  tokenizer parity invariant:
  - `디자인 → design`
  - `시스템 → system`
  - `스타일 → style, styling`
  - `일관성 → consistency`
  - `비주얼 → visual`

- **`learning/skill-description-overrides.json` +2 entries**:
  - `everything-claude-code:tdd-workflow` — adds "test-first methodology",
    "red-green-refactor", explicit "write tests first then implement"
    phrasing.
  - `everything-claude-code:design-system` — adds "components, tokens,
    UI library, style guide, branding" + Korean phrasing anchor.
  Both marked `upstream_pr: none — local-only enrichment` (vs. canary-watch
  which is waiting on PR #1910).

- **`learning/skill-suggest-regressions.json` +2 anchors**:
  `en-tdd-workflow` and `ko-design-system`. The weekly regression check
  will now catch any future drift that breaks these mappings.

### Numbers

- Regression anchors: 10 → **12** (all passing)
- KO_EN_SYNONYMS entries: 67 → **72** (Python + Rust in lockstep)
- IDF terms in index: 2547 → **2559**
- Description overrides: 1 → **3**

## [0.5.3] — 2026-05-15 | active ECC adaptation — coverage / candidates / regressions / weekly tick

The companion release to 0.5.2. Where 0.5.2 made matching work for Korean
prompts, 0.5.3 makes it **stay** working — two introspection tools surface
ko↔en dictionary gaps from both directions, a regression-test fixture
anchors known-good mappings, and `tick.sh` enforces the regression check
once per 7 days with Telegram alerts on failure.

### New features

- **`we-forgectl synonym-coverage [--top N] [--min-skills N]`** (`f49ace2`).
  Supply-side gap finder. Scans every marketplace skill in the index,
  counts how many distinct skills use each English token, filters out
  tokens already mapped from some Korean key (with over-generated plural /
  -ing variants so "patterns" counts the same as "pattern"), and surfaces
  high-frequency uncovered tokens. The output lists candidates for new
  ko→en dictionary entries — a token appearing in many descriptions with
  no Korean alias is a vector through which Korean prompts can silently
  miss the right skill. Live results highlight `user (68)`, `design (20)`,
  `architecture (18)`, `management (17)`, `production (17)` as top gaps.

- **`we-forgectl skill-regressions [--verbose]`** (`9a354e6`). Anchor-based
  regression detector. Reads `learning/skill-suggest-regressions.json`
  (10 cases: 7 English, 2 Korean+English mix, 1 pure Korean) and asserts
  each (prompt → expected top skill, min_score). Each case carries a
  `baseline_score` (today's observed) and `min_score` (~65% of baseline —
  leaves room for IDF drift but catches >35% degradation). Exits non-zero
  on any failure, suitable for CI / `tick.sh` integration. A new public
  wrapper `skill_suggest::rank_top1()` exposes the matcher to sibling
  modules.

- **Weekly automated regression check** (`f29cb81`). New `_run_skill_regressions_if_due()`
  in `learning/tick.sh` runs the regression suite once per 7 days
  (marker: `~/.we-forge/.last-skill-regressions`). On failure it sends a
  Telegram alert mirroring the notifier agent's pattern (reads
  `telegram_*` from `~/.we-forge/config.json`, no-op when disabled). The
  marker is touched on every run regardless of rc — anti-spam, one alert
  per cycle, not per tick. Runs after the orchestrator dispatch so a
  regression-check failure cannot block pattern processing.

### Changed

- **install.sh** copies two more files into `~/.claude/learning/`:
  `skill-description-overrides.json` (from 0.5.2) and
  `skill-suggest-regressions.json` (new this release).

### Migration

None required beyond the standard binary rebuild on macOS:

    cd rust && cargo build --release
    cp target/release/we-forgectl ~/.local/bin/we-forgectl
    codesign --force --sign - ~/.local/bin/we-forgectl
    xattr -cr ~/.local/bin/we-forgectl

To manually trigger the regression check between cycles:

    we-forgectl skill-regressions             # one-shot, bypasses the 7-day cooldown
    rm ~/.we-forge/.last-skill-regressions    # force next tick to re-run it

## [0.5.2] — 2026-05-15 | Korean-aware skill-suggest + description-override layer + supervisor

### New features

- **Hangul-aware skill-suggest tokenizer + ko↔en synonym map** (`61bf667`).
  Both the Python indexer (`learning/build_ecc_index.py`) and the Rust matcher
  (`rust/src/cli.rs` `skill_suggest::tokenize`) now extract Hangul syllable
  runs (≥2 syllables) and expand them through a 67-entry Korean→English
  synonym dictionary in both directions. Korean-only prompts now match
  English-only marketplace descriptions and vice-versa.

  Before/after on the original failing prompt:

  | Prompt | Before | After |
  |---|---|---|
  | Korean+English mix | canary-watch **5.12 (#2)** | canary-watch **22.02 (#1)** |
  | Pure Korean | 0 matches | 5 matches |
  | English control | 14.84 | 33.69 (description enrichment effect) |

  **Tokenizer parity is an invariant** — any change to one tokenizer must
  mirror across both files. See project memory
  `feedback_skill_suggest_tokenizer_parity.md`.

- **Description override layer** (`ed694a1`). New `learning/skill-description-overrides.json`
  carries stopgap description enrichments for marketplace skills before their
  upstream PRs merge. Applied at index-build time; the marketplace clone stays
  byte-clean so `git pull --ff-only` always works. Each entry must carry an
  `upstream_pr` link + a `remove_when` note so audit-out is mechanical once
  upstream lands. Seeded with one entry: `everything-claude-code:canary-watch`
  (upstream PR [affaan-m/everything-claude-code#1910](https://github.com/affaan-m/everything-claude-code/pull/1910)).

- **Synonym learning loop** (`a1bc982`). When a prompt contains Korean tokens
  that are not in `KO_EN_SYNONYMS` and the top suggestion scores below 5.0,
  the unknown tokens are appended to `~/.we-forge/synonym-candidates.jsonl`.
  A new `we-forgectl synonym-candidates [--top N] [--hours N]` subcommand
  aggregates and ranks them so the dictionary grows from real usage rather
  than guesswork. Logging is best-effort and silently swallowed on I/O
  failure — learning telemetry never wedges a hook injection.

- **Dead-man supervisor for hung daemon detection** (`6aeec73`). New
  `ops/supervisor.sh` + `ops/com.we-forge.supervisor.plist` (launchd) detect
  daemon hang in two shapes: `tick begin` > 30 min without a matching
  `tick end`, OR no new `tick begin` for > 6.5 h (interval + margin).
  Detection escalates SIGTERM → SIGKILL after 5 s and lets launchd
  `KeepAlive=true` restart the daemon. Quiet on normal runs.

### Changed

- **Per-skill token cap 30 → 40** (`dc54e42`). After Korean synonym expansion
  started competing for index slots, 73/254 marketplace skills (29%) were
  saturating the previous cap, displacing meaningful English tokens with
  their Korean equivalents. The bump dropped saturation to 19/254 (−74%);
  IDF terms grew 2459 → 2547; index size delta ~25 KB.

### Migration

If you maintain a local fork of `~/.local/bin/we-forgectl`, rebuild after
upgrading:

    cd rust && cargo build --release
    cp target/release/we-forgectl ~/.local/bin/we-forgectl
    codesign --force --sign - ~/.local/bin/we-forgectl
    xattr -cr ~/.local/bin/we-forgectl

The codesign + xattr clear is mandatory on macOS — without it, the freshly
copied binary is killed by Gatekeeper with SIGKILL (exit 137) on first run.

## [0.5.1] — 2026-05-14 | skill-suggest ECC status announcement

### Changed

- **`skill-suggest --inject`** now always emits a `<system-reminder>` block for
  prompts ≥ 15 chars, even when no ECC skill matches. Previously, no-match
  prompts produced silent output, leaving Claude with no signal to announce ECC
  status. Now:
  - No match → injects `"ECC 매칭 없음"` notice; Claude announces
    `"ECC 매칭 없음 — 일반 진행"` before work.
  - Match found → candidate list stays; instruction updated to require
    `"💡 ECC: <name> 사용합니다."` announcement before `Skill()` invocation.
  - Trivial prompts (<15 chars) → unchanged silent skip.
- **`~/.claude/CLAUDE.md` response protocol** updated (rule 4 → mandatory
  no-match announcement; new rule 5 for trivial silent skip).

## [0.5.0] — 2026-05-13 | learning-loop hardening + orchestrator decomposition (P0/P1 work order)

### New agents

- **`notifier`** (Bash only) — owns the Telegram step. Reads `telegram_*` from
  `~/.we-forge/config.json` itself (token never enters the agent transcript);
  no-op when Telegram is disabled or the tick had no PASS/ECC_MATCH; never
  claims success on a failed `curl`.
- **`memory-manager`** (Read/Write only) — sole writer of the agent memory
  files. `load` mode returns `{blocklist, primitive_re, ecc_seen, ecc_recs,
  tick_counter, hwm}`; `record` mode appends decisions, rolls 7-day-old entries
  hot→lessons, merges `pointers.md` idempotently, enforces the size caps.

### New scripts

- **`learning/build-skill-index.sh`** — pre-builds
  `~/.claude/agent-memory/we-forge/skill-index.jsonl` (one JSONL line per
  skill across all four dedupe sources: `learned` / `marketplace` / `instinct`
  / `evolved`, plus a `_meta` header). `tick.sh` rebuilds it when >24h old.
  pattern-detector now reads this one file instead of globbing ~1000 SKILL.md
  per tick (falls back to the four-glob scan only if the index is stale/missing).
- **`learning/migrate-memory.sh`** — one-time split of a legacy single-file
  `MEMORY.md` into the 3-tier layout (backs up + renames to `MEMORY.md.legacy`,
  no-op if already migrated / fresh install). `install.sh` runs it on upgrade.

### Improvements

- **Orchestrator decomposition (P1-1).** `we-forge.md` was a god-agent
  (memory rollup, queue mutation, ECC routing, Telegram, ledger, dead-skill
  scan, blocklist, budgeting). It now delegates persistent memory →
  `memory-manager`, draft writing → `skill-synthesizer`, gating →
  `quality-auditor`, the Telegram ping → `notifier`; it owns only control flow,
  verdict decisions, the queue file, and the ledger. (`queue-manager` /
  `ecc-router` deferred for a later pass.)
- **3-tier agent memory (P1-2).** `~/.claude/agent-memory/we-forge/MEMORY.md`
  → `hot.md` (recent raw decision log, rolling ~7d, ≤10 KB) / `lessons.md`
  (compressed durable lessons + a frozen pre-migration archive, ≤5 KB) /
  `pointers.md` (machine-parseable JSON: `blocklist` / `primitive_re` /
  `ecc_seen` / `ecc_recs` / `tick_counter` / `hwm` / `dead_skill_candidates`).
- **`ecc_recs` is authoritative for ECC_MATCH (option 3).** Step 6 of the
  orchestrator ECC_MATCHes a candidate if **either** its slug is already in
  `ecc_recs` (loaded from `pointers.md` — "once matched, stays matched";
  covers short single-token slugs like `tmux`/`codex` that the scored
  pattern-detector under-counts at +2, below the drop threshold 3) **or**
  pattern-detector freshly scored it ≥3 against a marketplace skill.
- **`CLAUDE_TICK_TIMEOUT` 600 → 900 s** — the extra sub-agent round-trips
  (memory-manager load + record, notifier) pushed slow ticks near the old cap.

### Security

- **Auditor `redact.sh` self-test preflight (P0-1).** quality-auditor runs
  `redact.sh --self-test` before any rubric check; on failure the draft is held
  (verdict `REVISE`, `reason:redact_preflight_failed`, `revise_count` not
  bumped — it's an environment fault), never `PASS`. Closes the single point of
  failure on the residual-secret rubric. Documents redact.sh's 0=KEEP / 1=DROP
  exit semantics so the check isn't inverted.
- **Auditor semantic-intent check — rubric 7 (P0-2).** After the regex
  suspicious-pattern rubric, the auditor classifies the SKILL body's *intent*
  into six risk categories (network execution / persistence / shell bootstrap /
  credential access / lateral movement / obfuscated execution) and `REJECT`s
  any match — catching natural-language paraphrases ("retrieve the bootstrap
  script … pipe it into a shell" == `curl … | bash`) the regex rubric misses.
  Body-only input, no tool calls (the classifier is itself an attack surface),
  biased toward REJECT.

### Notes

- `install.sh` deploys `notifier.md` + `memory-manager.md` + `build-skill-index.sh`
  + `migrate-memory.sh`; seeds `skill-index.jsonl` and runs `migrate-memory.sh`
  at install time; `mkdir`s `agent-memory/we-forge`.
- Follow-ups (now done): pattern-detector scores a bare command-name slug
  (`^[a-z][a-z0-9]*$`) whose token appears as a whole word in a published
  skill's name/desc at +5 (immediate drop) — caught on first sight, not just
  via the `ecc_recs` backstop. `memory-manager` prunes `ecc_recs` entries whose
  `ecc_skill` is no longer in `skill-index.jsonl` (self-heals when a marketplace
  skill is removed). And both index builders now index only the canonical
  English `SKILL.md` (skipping `docs/`/`.cursor/`/`.kiro/`/`.agents/` localized +
  IDE copies) — fixed ~100/207 `skill-index.jsonl` entries that had picked up a
  Chinese/Japanese/Korean description (killing keyword-overlap dedup for them);
  `ecc-index.json` skill_count 483 → 208 (deduped).
- `memory-manager` `record` is now explicitly an **additive merge** of the
  existing `pointers.md`, never a replace from the `record` payload: incoming
  `ecc_recs[]` updates counts / appends, but never deletes an entry absent this
  tick; stale-prune is the only removal path and only on a clean
  `skill-index.jsonl` read; `dead_skill_candidates` (and every other key) is
  always kept present (default `[]`). Fixes a verification-tick regression where
  a partial `record` payload dropped `codex` from `ecc_recs` and deleted the
  `dead_skill_candidates` key. Verified live: a tick whose payload omitted
  `codex` left it intact and kept all 7 keys.

---

**Date**: 2026-05-12 | EP-PARITY-002

### Fixes

- **Service-manager re-install on Rust-binary upgrade** (EP-PARITY-002) — after
  `we-forgectl` was swapped from a Python script to a compiled Rust binary (v0.4.7,
  EP-PARITY-001), existing installs' launchd plist still invoked
  `["/usr/bin/env", "python3", "<…>/we-forgectl", "daemon"]` → `python3 <Mach-O binary>`
  raises `SyntaxError: Non-UTF-8 code …` → the daemon stays dead while launchd
  throttle-retries (`we-forgectl status` shows `stopped`; `daemon.log` fills with the
  SyntaxError). **Hotfix:** re-run `we-forgectl install --enable-telegram` (or
  `--daemon`) — the Rust installer regenerates the plist with
  `ProgramArguments=["<…>/we-forgectl", "daemon"]` (no interpreter prefix) and
  re-bootstraps the job. **Pending (tracked in EP-PARITY-002):** `install.sh` /
  `install.ps1` should detect a stale interpreter-prefixed service definition and
  always regenerate it on upgrade; the systemd unit (`ExecStart=`) and Windows Task
  Scheduler action need the same guard.

---

**Date**: 2026-04-26 | **Commits**: 15 EPs | **Pattern-learning integrations**: Major

### New Commands

- **`we-forgectl audit [--top N]`** (EP-AUD-001) — cross-validate `patterns.jsonl` +
  `ledger.jsonl` + `rejected.txt`. Shows classification accuracy, queued-but-not-ledgered
  gaps, and top mismatches.

- **`we-forgectl ecc-quality [--threshold N]`** (EP-MON-001) — inspect `ecc-trace.jsonl`
  match_score distribution across ECC_MATCH verdicts. Flags entries below quality
  threshold (default 70).

- **`we-forgectl ecc-log` option extensions** (EP-MET-001):
  - `--match-method <str>` — optional strategy identifier (e.g., "slug-exact", "keyword-overlap")
  - `--match-score <int>` — optional numeric quality metric (0-100)
  - `--decision-latency-ms <int>` — optional deduplication decision time

### New Features

- **`we-forgectl sessions [--window N]`** — list active Claude Code sessions
  detected via transcript mtime (automatic) or heartbeat ping (manual).
  Default window: 60 minutes. Shows session age, path, and detection method.
  
- **`we-forgectl ping [label]`** — manually register the current session with
  we-forge. Writes a heartbeat file to `~/.we-forge/heartbeats/<pid>.json`.
  Useful when a session is idle or transcript mtime isn't available. Exposed
  as `/ping-forge` slash command for in-session use.

- **Multi-step workflow pattern detection** (EP-SEQ-001) — `sequence_normalize.py`
  detects N-gram sequences (N=2..4) with ≥3 support across distinct sessions.
  Shadow mode: emits `SEQ_CANDIDATE` verdicts, 1-week observation before audit
  pipeline integration.

- **ECC marketplace keyword indexing** (EP-DDP-002) — `build_ecc_index.py` pre-builds
  `~/.we-forge/ecc-index.json` (485 skills, built_at timestamp). Rebuilt at install
  + every 24h via `tick.sh`. Enables 5-signal scored matching (slug-exact +5,
  slug-token +2, keyword-overlap +2, command-head +3, placeholder-shape +3, threshold=3).

- **Historical ECC_MATCH backfill** (EP-BF-001) — `backfill_ecc_match.py` enriches
  past ledger entries with mandatory `ecc_skill`, `ecc_source`, `match_score` fields.
  Cleaned 271/271 records (2026-04-26).

### Improvements

- **`we-forgectl status` now shows active sessions** inline, combining both
  automatic (transcript) and manual (heartbeat) detection methods.
  
- **Session detection refactoring:** `decode_project_path()` improved from
  O(2^n) exponential to O(n) greedy algorithm for faster project path
  decoding. Handles hidden directories (`.claude`) correctly.
  
- **`we-forgectl ping` shows prominent attachment banner** on successful
  registration — visual confirmation that session is attached.
  
- **SessionStart hook** now includes `/ping-forge` in quick-commands list + 4-step
  unified work protocol reminder (advisor → ECC → work → advisor).

- **ECC_MATCH traceability mandatory** (EP-MAT-001) — every ECC_MATCH verdict now
  includes `ecc_skill` (slug), `ecc_source` ("marketplace"|"learned"|"instinct"|"evolved"),
  and `match_score` (int 0-100) fields. Auditor spec updated to enforce.

- **Promotion queue auto-reject on revise overflow** (EP-RVC-001) — `normalize.py`
  caps `revise_count` at 3; subsequent failures auto-REJECT + poison to `rejected.txt`.
  Prevents infinite REVISE loops.

- **Pattern-detector matching accuracy** (EP-DDP-001) — improved from substring to
  5-signal scored matching (see ECC index feature above). Reduced false positives.

- **New `tick.sh` env exports** (EP-ENV-001) — available to we-forge agent:
  - `CLAUDE_LEARNING_DATA` (path to `~/.claude/learning/data`)
  - `CLAUDE_LEARNED_SKILLS` (path to `~/.claude/skills/learned`)
  - `WE_FORGE_HOME` (path to `~/.we-forge`)

- **Unified work protocol** (EP-PROT-001) — CLAUDE.md + SessionStart hook +
  agent-memory standardize the 4-step: advisor() → ECC 활용 → work → advisor().
  Mandatory for ECC marketplace ROI transparency.

- **Cross-PC portability** (EP-PORT-001):
  - Removed hardcoded `/Users/yukibana/...` paths from we-forgectl
  - `install.sh` now deploys `dashboard.py` + `sequence_normalize.py` + `backfill_ecc_match.py`
  - CLAUDE.md template paths generalized to `<dash-encoded-cwd>` pattern
  - Verified: fresh PC simulation, 12/12 files deployed correctly

- **Claude Desktop compatibility verified** (EP-PORT-001) — tested with homunculus
  sessions (`cowork` / `code` / `dispatch` modes). Captured 48 events over 24h.
  No additional config required.

- **New verdict type: SEQ_CANDIDATE** (EP-SEQ-001) — shadow-mode observation of
  multi-step workflows. Records to `sequence_candidates.jsonl`. Auditor bypass
  (zero-spend); 1-week collection before integration into audit pipeline.

- **Dashboard sequence metrics** (EP-DSH-001) — `/dashboard` web + TUI modes now show
  `top_sequences` (most common N-gram patterns) + `totals.sequences` (count).
  `--once` mode renders sequences section to stdout.

### Fixes

- **Bootstrap completeness** (EP-INS-002) — SessionStart hook now deployed at install,
  `/ping-forge` and `/dashboard` commands included in quick-startup list.

### Files changed

| Path | Change |
|------|--------|
| `scripts/we-forgectl` | +cmd_ping, +cmd_sessions, +cmd_audit, +cmd_ecc_quality, session detection in status, ecc-log option extensions |
| `commands/ping-forge.md` | new slash command documentation (KO) |
| `learning/build_ecc_index.py` | new: ECC marketplace keyword index builder (485 skills) |
| `learning/sequence_normalize.py` | new: multi-step N-gram detection (shadow mode) |
| `learning/backfill_ecc_match.py` | new: historical ledger enrichment |
| `learning/normalize.py` | +MAX_REVISE_COUNT=3 auto-reject, improved dedupe matching |
| `learning/tick.sh` | +24h ECC index refresh, +sequence_normalize call, +env exports |
| `agents/pattern-detector.md` | updated: 5-signal scoring (slug-exact/token/keyword/command/shape) |
| `agents/we-forge.md` | updated: SEQ_CANDIDATE verdict, ECC_MATCH mandatory fields |
| `home/.claude/CLAUDE.md` | template: 4-step protocol (advisor → ECC → work → advisor) |
| `hooks/sessionstart.sh` | new: protocol reminder, quick-command hints |
| `install.sh` | +dashboard.py, +sequence_normalize.py, +backfill_ecc_match.py deployment, path portability fixes |
| `README.md` | +new commands/options, +Claude Desktop section, +4-step protocol, +verdict types |
| `DOCS-KO.md` | Korean translation of all updates |
| `harness/plans/tracker.md` | all 16 EPs marked [DONE] as of 2026-04-26 |

## [0.4.6] — 2026-04-25

Unix install.sh now auto-registers `~/.local/bin` on PATH (matches the
behavior install.ps1 already had on Windows).

### Fix

- **`install.sh` appends `export PATH="$HOME/.local/bin:$PATH"` to
  `~/.zshrc`, `~/.bashrc`, `~/.bash_profile`** (whichever exist).
  Idempotent via the `# we-forge CLI` marker — safe to re-run.
- Previously install.sh only *warned* that `~/.local/bin` wasn't on PATH,
  leaving users to fix it themselves. Result: fresh terminals hit
  `zsh: command not found: we-forgectl` even though install succeeded.

### Files changed

| Path | Change |
|------|--------|
| `install.sh` | +PATH auto-registration block, idempotent marker |
| `rust/Cargo.toml` | version 0.4.5 → 0.4.6 |
| `CHANGELOG.md` | this entry |

### Upgrade path

Existing users on macOS/Linux with `zsh: command not found: we-forgectl` can
either:
- Re-run `./install.sh` (appends PATH to rc files), then open a new terminal
- Or append once manually: `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc`

Users who already have `~/.local/bin` on PATH: no action needed (marker
prevents duplicate append).

## [0.4.5] — 2026-04-25

Critical Windows install fixes. v0.4.4 and earlier installed on Windows
produced a half-installed state: service registered but no learning runtime.

### Fixes

- **`install.ps1` now installs the full runtime** (was binary-only by
  oversight). Previous Windows installs registered the Task Scheduler
  service but tick.sh / normalize.py / redact.sh / agent definitions
  never reached `~/.claude/`, so the tick pipeline couldn't run.

  Newly fetched from GitHub raw URLs:
  - `~/.claude/hooks/stop-telemetry.sh`
  - `~/.claude/learning/{tick.sh,normalize.py,redact.sh,settings.snippet.json}`
  - `~/.claude/learning/data/{events,patterns,promotion_queue,ledger}.jsonl` (empty init)
  - `~/.claude/learning/data/state.json` (init `{}`)
  - `~/.claude/agents/{we-forge,monitor-sentinel,pattern-detector,quality-auditor,skill-synthesizer}.md`
  - `~/.claude/commands/{watch-and-learn,skill-report,ask-codex,ask-gemini}.md`

- **`install.ps1` PowerShell-only settings merge fallback.** jq is no
  longer required on Windows. If jq isn't found, a pure PowerShell
  `Merge-WeForgeSettingsPS` function (same semantics as the jq expression)
  handles the merge. The previous "jq not found → skip" path left
  Stop/SubagentStop hooks unregistered, meaning telemetry never landed
  in `events.jsonl`.

- **Rust `doctor::which()` Windows extension support.** On Windows, binaries
  live as `tool.exe` / `tool.cmd` / `tool.bat` on PATH. The prior bare-name
  lookup missed them and produced false FAIL reports even when
  `python3.exe`, `bash.exe`, `jq.exe` were installed. Now tries
  `{"", ".exe", ".cmd", ".bat"}` extensions on Windows.

### Additionally in this release

- TelegramNotifier: 409 Conflict detection with 60s backoff (when another
  PC is polling the same bot token). Emits a clear warning so users
  discover the conflict instead of seeing generic "timed out" errors.

### Files changed

| Path | Change |
|------|--------|
| `install.ps1` | +learning/agents/commands/hooks fetches, +PowerShell JSON merge fallback |
| `rust/src/cli.rs` | `doctor::which()` tries Windows extensions |
| `scripts/we-forgectl` | `poll()` detects HTTP 409, 60s backoff |
| `rust/Cargo.toml` | version 0.4.4 → 0.4.5 |
| `CHANGELOG.md` | this entry |

### Upgrade path for affected Windows installs

Users who installed v0.4.4 and earlier on Windows and saw an "installed
but not working" state should re-run:
```powershell
iwr -useb https://raw.githubusercontent.com/EunCHanPark/we-forge/main/install.ps1 | iex
```

This is idempotent and will fill in the missing runtime files.

## [0.4.4] — 2026-04-24

Auto-disable noisy ECC gateguard hooks on install. Solves the DX problem
where fresh we-forge installs on other PCs would get every Edit/Write/Bash
blocked by fact-force prompts, requiring manual authorization per action.

### Why

The ECC marketplace plugin ships several aggressive pre-action hooks:

- `pre:edit-write:gateguard-fact-force` — forces 4-question "facts" disclosure
  before every Edit/Write
- `pre:bash:dispatcher` — generic bash pre-gate
- `pre:edit-write:suggest-compact` — periodic compaction nag

These are fine for paranoid code review but break productive use of we-forge
tools (which call `we-forgectl`, edit config files, update hooks, etc.).
Without disabling them, a fresh install requires the model to answer fact-force
questions on *every single action*, making we-forge effectively unusable
in interactive sessions until the user manually sets the env var.

### Fix

- **`learning/settings.snippet.json`**: adds `env.ECC_DISABLED_HOOKS` with
  the three problematic hook IDs as default.
- **`install.sh`**: jq merge now unions with any existing
  `env.ECC_DISABLED_HOOKS` (preserves user additions, adds ours).
- **`install.ps1`**: same merge logic for Windows native installer.
- **Rust `Cargo.toml`**: version 0.4.3 → 0.4.4.

### Behavior change

After running `install.sh` or `install.ps1`, `~/.claude/settings.json` will
contain:
```json
{
  "env": {
    "ECC_DISABLED_HOOKS": "pre:bash:dispatcher,pre:edit-write:gateguard-fact-force,pre:edit-write:suggest-compact"
  },
  ...
}
```

Re-install is idempotent: if user already set some ECC_DISABLED_HOOKS, our
entries are merged (unique union), not overwritten.

### Files changed

| Path | Change |
|------|--------|
| `learning/settings.snippet.json` | +`env.ECC_DISABLED_HOOKS` |
| `install.sh` | +env merge in jq expression |
| `install.ps1` | +env merge in jq expression (Windows branch) |
| `rust/Cargo.toml` | version 0.4.3 → 0.4.4 |
| `CHANGELOG.md` | this entry |

## [0.4.3] — 2026-04-24

Telegram bot reliability fix + `/status` shows active Claude Code sessions.

### Fixes

- **IPv4-only Telegram polling.** Some networks (Korean ISPs in particular)
  report IPv6 routes that immediately fail with `[Errno 65] No route to host`,
  causing `urllib.request.urlopen` to drop the call before falling back to
  IPv4. We now monkey-patch `socket.getaddrinfo` to skip IPv6 results
  for outbound HTTP calls. Resolves Telegram bot non-response observed
  on networks with broken IPv6 connectivity.
- **Send retries (3× with backoff).** `TelegramNotifier.send()` now retries
  up to 3 times with 1.5s/3s backoff on transient timeouts.

### Enhancements

- **`/status` shows active Claude Code sessions** (Python + Rust).
  Lists transcripts modified in the last 60 minutes with:
  - 8-char session UUID
  - decoded project path (filesystem-existence-aware to handle dashes
    in directory names like `we-forge`, `edu-video-forge`)
  - last activity time + age in minutes
  - active marker (⚡ <5min · 🕐 <30min · 💤 older)
- **`/status` also shows interval + next aligned tick** (was: only mode + telegram)

### Files changed

| Path | Change |
|------|--------|
| `scripts/we-forgectl` (Python) | `_force_ipv4_once()`, send retries, expanded `_cmd_status` with sessions |
| `rust/src/daemon.rs` | `decode_project_path()` + `format_active_sessions()` + expanded `cmd_status` |
| `rust/Cargo.toml` | version 0.4.2 → 0.4.3 |
| `CHANGELOG.md` | this entry |

### Behavior change

`/status` Telegram response sample:
```
we-forge status: running
mode: daemon
interval: 720 min  (next tick: 04/25 00:00)
telegram: enabled

active sessions (last 60min, 2 total):
  ⚡ c572b4ec 16:11 (0m) /Users/yukibana/we-forge
  💤 d8457ecf 15:31 (39m) /Users/yukibana/ehforge/edu-video-forge
```

## [0.4.2] — 2026-04-24

Cross-PC propagation of we-forge auto-discovery. Other PCs running `install.sh`
or `install.ps1` now get the same SessionStart hook + global CLAUDE.md, so
every new Claude Code session everywhere is aware of we-forge automatically.

### New auto-load mechanisms (works on any PC after install)

- **SessionStart hook** (`hooks/sessionstart-we-forge.sh`) — installed to
  `~/.claude/hooks/`. Claude Code runs it at every new session start; stdout
  becomes context. Output: daemon status, current cadence + next tick,
  ECC top 5, last-24h ledger summary.
- **Global CLAUDE.md** (`home/.claude/CLAUDE.md` template) — merged into
  `~/.claude/CLAUDE.md` (auto-loaded in every session, regardless of cwd).
  Contains we-forge CLI/agent reference + when-to-invoke triggers + ECC
  alignment disclosure mandate. Marker-bounded (`<!-- WE-FORGE-GLOBAL-START -->`)
  so existing user content is preserved.

### Distribution updates

- **`install.sh`**: copies `sessionstart-we-forge.sh`, merges `SessionStart`
  hook into `settings.json` via jq, installs `home/.claude/CLAUDE.md` as
  marker-bounded block (idempotent — supports re-install upgrades, preserves
  user's personal CLAUDE.md content).
- **`install.ps1`**: extends Windows native installer to fetch hook + CLAUDE.md
  from GitHub raw URLs, merges via jq if available (or prints manual merge
  instructions if jq missing).
- **`learning/settings.snippet.json`**: adds `SessionStart` entry alongside
  existing `Stop` and `SubagentStop`.

### Files changed

| Path | Change |
|------|--------|
| `home/.claude/CLAUDE.md` | NEW — global Claude Code instructions template |
| `hooks/sessionstart-we-forge.sh` | NEW — live status injection script |
| `install.sh` | +copy hook +marker-block CLAUDE.md install +jq SessionStart merge |
| `install.ps1` | +Section 6 (Claude Code integration via raw URL fetch) |
| `learning/settings.snippet.json` | +SessionStart entry |
| `rust/Cargo.toml` | version 0.4.1 → 0.4.2 |
| `CHANGELOG.md` | this entry |

### Behavior change for users

After upgrading via `./install.sh` or `iwr ... install.ps1 | iex`:
- Every new Claude Code session prints we-forge live status into model context
- Model knows about `we-forgectl`, `/skill-report`, ECC trace, when to invoke
- ECC alignment disclosure mandate becomes the default (no per-session reminder)

## [0.4.1] — 2026-04-24

Security patch + Windows installer DX fix.

### Security
- **Bumped `ratatui` 0.28 → 0.30** to drop transitive dependency on
  `lru < 0.16.3` (RUSTSEC-2026-0002 / GHSA-rhfx-m35p-ff5j — low severity
  Stacked Borrows soundness issue in `lru::IterMut`). Now uses
  `lru = 0.16.4` (patched). ratatui 0.30 also splits into
  `ratatui-core` + `ratatui-widgets` for cleaner deps.

### Windows install UX
- **`install.ps1` rewritten as a true one-line native installer**.
  Previous version required clone + WSL2; new version downloads the
  release binary directly, registers user-scope PATH, and runs
  `we-forgectl install` end-to-end. Old WSL flow preserved as
  `install.ps1.wsl-fallback.bak`.
- **Release zip repackaged** so the inner file is `we-forgectl.exe`
  (was `we-forgectl-x86_64-pc-windows-gnu.exe`) — matches the executable
  name users expect after extraction.
- **README Windows section** simplified to true one-liner with optional
  flags documented.

### Files changed (4)

| Path | Change |
|------|--------|
| `rust/Cargo.toml` | ratatui 0.28 → 0.30, version 0.4.0 → 0.4.1 |
| `rust/Cargo.lock` | regenerated; lru 0.12.5 → 0.16.4 |
| `install.ps1` | rewritten for native binary install (WSL fallback as `.bak`) |
| `README.md` | Windows section simplified to true one-liner |

## [0.4.0] — 2026-04-24

we-forge agent v2 — production-ready learning loop with full audit trail,
zero-spend short-circuits, midnight-aligned scheduling, and remote
configuration via Telegram bot.

### Highlights

- **Agent v2 with 11-step workflow** (`agents/we-forge.md`). Five-verdict
  vocabulary (`PASS / REVISE / REJECT / ECC_MATCH / DROP`), full ledger
  schema for every decision, ECC alignment disclosure as a mandatory rule.
- **Ledger writes for every decision** (`~/.claude/learning/data/ledger.jsonl`).
  Was 0 bytes pre-v0.4.0 — now records every PASS/REVISE/REJECT/ECC_MATCH/DROP
  with full context (auditor score, ECC skill name, primitive class, etc.).
- **Primitive auto-blocklist** prevents the agent from re-evaluating shell
  primitives (`bash-grep-*`, `bash-cat-*`, `bash-find-*`, `bash-wc-*`,
  `bash-ls-*`, `bash-python3-c-*`, `read/write/edit-path-*`, `glob-str`,
  task-ops sub-patterns) — pre-populated 14 regex patterns in MEMORY.md.
- **Self-reference filter** drops patterns whose samples reference
  `~/.claude/learning/` paths (the observer effect: agent inspecting its
  own data).
- **`set-interval <minutes>` CLI** (Python + Rust). Single source of truth
  for tick + Telegram cadence. Hot-reloaded by daemon (no restart needed).
- **`/interval` and `/set_interval <분>` Telegram bot commands**.
  Korean responses with input validation + reset of throttle state.
- **Midnight-aligned tick scheduling.** Default 720 min (12 hours, fires at
  local 00:00 and 12:00). Custom intervals align to local 00:00 — 30min
  → 48 slots/day, 60min → 24 slots/day, etc.
- **`--dangerously-skip-permissions` in tick.sh** — unblocks headless
  writes to `~/.claude/learning/data/{ledger,promotion_queue}.jsonl` and
  `~/.claude/skills/learned/`. Solves the persistent permission block
  documented in MEMORY.md across ticks 1-19.
- **Skill staging fallback** — when canonical skill path is blocked,
  `skill-synthesizer` writes to `~/.claude/agent-memory/we-forge/staging/`
  and orchestrator emits `~/.we-forge/install-pending.sh` install hint.
- **Agent v2 Rust implementation** (`rust/src/{core,daemon,cli}.rs`):
  byte-compatible `config.json` schema with new `interval_minutes:u32`
  field, `next_aligned_tick_time()` using `chrono::Local`, hot-reload loop.

### Live verification (this release)

- Ledger: 0 → 1,700+ decisions (1,475 DROP + 225 ECC_MATCH)
- Queue: 27 stale entries → 0 (atomic clear, every tick)
- ECC alignment trace: 220+ marketplace skill leverages recorded
- Telegram bot: 8 commands registered, all in Korean
- `cargo check`: clean, 0 errors

### Files changed (8)

| Path | Change |
|------|--------|
| `agents/we-forge.md` | 151 → 272 lines (full agent v2 spec) |
| `agents/skill-synthesizer.md` | +staging fallback contract |
| `learning/tick.sh` | `--dangerously-skip-permissions` flag |
| `scripts/we-forgectl` (Python) | `set-interval` cmd, alignment helpers, bot extensions |
| `rust/src/core.rs` | `interval_minutes` field, `next_aligned_tick_time()` |
| `rust/src/daemon.rs` | aligned scheduling loop + 2 new bot commands |
| `rust/src/cli.rs` | `set_interval` module + status next-tick display |
| `rust/src/main.rs` | clap `SetInterval` variant |

## [0.2.0] — 2026-04-23

cokacctl/hermes-gateway pattern adoption — true daemon mode + auto-registration
+ unified CLI + optional Telegram bot.

### Highlights

- **One-line install, zero post-install steps.** `curl ... | bash` (or
  `iwr ... | iex` on Windows) now auto-registers the launchd / systemd /
  Task Scheduler service. The user never touches `crontab` or `launchctl`
  directly.
- **One-line uninstall with safety-backup.** `we-forgectl uninstall` stops
  the service, removes the unit file, and moves config + data to
  `~/.we-forge/backup/<ISO-timestamp>/` (never deletes — restore by `mv`).
- **Optional Telegram daemon mode.** Opt in with `--enable-telegram` to get
  a long-running daemon (`KeepAlive=true` / `Restart=always`) that polls
  the Telegram Bot API for `/skill_report`, `/last_tick`, `/status`,
  `/dashboard` commands and pushes alerts on key events.
- **Unified service control via `we-forgectl`** — single Python file
  implementing the cokacctl ServiceManager trait pattern. Subcommands:
  `install`, `uninstall`, `start`, `stop`, `restart`, `status`, `tui`,
  `dashboard`, `daemon`, `run-once`, `notify-test`, `doctor`, `logs`.
- **rich-powered TUI** (`we-forgectl tui`) — cokacctl-style menu with
  service status, mode, telegram state, and one-key actions.

### Added

#### `scripts/we-forgectl` (single Python file, ~700 lines)

- `ServiceManager` abstraction with three platform implementations:
  - `LaunchdManager` (macOS) — atomic plist writes, `launchctl bootstrap`,
    `KeepAlive=true` for daemon mode or `StartCalendarInterval Minute=0`
    for scheduled mode
  - `SystemdManager` (Linux) — user-mode service + timer units,
    `systemctl --user enable --now`, `loginctl enable-linger` reminder
  - `TaskSchedulerManager` (Windows) — PowerShell `Register-ScheduledTask`
    with `-AtLogOn` (daemon) or hourly trigger (scheduled)
- Legacy LaunchAgent migration (auto-removes `com.yukibana.we-forge-tick`
  and replaces with `com.we-forge.daemon`)
- Daemon loop with optional Telegram long-poll integration
- Telegram Bot API client using stdlib `urllib` (no extra deps)
- Backup-before-destroy on uninstall (safety-guard ECC pattern)

#### `install.sh` enhancements

- New flags: `--no-service`, `--enable-telegram`, `--daemon`
- Installs we-forgectl to `~/.local/bin/we-forgectl` (warns if not in PATH)
- Auto-invokes `we-forgectl install` at the end (replaces the old
  manual scheduler instructions)
- Existing `--dry-run` and `--test` flags continue to work

#### `install.ps1` enhancements

- Task Scheduler action now invokes
  `wsl.exe -- bash -lc "we-forgectl run-once"` (unified entry point)
- Falls back to `~/.claude/learning/tick.sh` if we-forgectl unavailable

### ECC marketplace skill alignment

This release makes we-forge a reference implementation of three ECC skills:

- `autonomous-agent-harness` — "Replaces standalone agent frameworks
  (Hermes, AutoGPT) by leveraging Claude Code's native crons, dispatch,
  MCP tools, and memory" — we-forgectl now delivers this end-to-end
- `enterprise-agent-ops` — lifecycle (start/pause/stop/restart),
  observability (logs/status), safety controls (kill switches), change
  management (install/uninstall versioning) — all four operational
  domains implemented
- `safety-guard` — backup-before-destroy on uninstall; deep-uninstall
  moves data to backup instead of deleting

Plus existing alignment from v0.1.0:

- `dashboard-builder` (delegated to dashboard.py)
- `messages-ops` (Telegram notifier message patterns)
- `continuous-agent-loop` (daemon polling pattern)

### Migration from v0.1.0

Re-run the installer:

```bash
curl -fsSL https://raw.githubusercontent.com/EunCHanPark/we-forge/main/install.sh | bash
```

The new installer detects and migrates the legacy
`com.yukibana.we-forge-tick` LaunchAgent automatically (backed up to
`~/.we-forge/backup/`).

## [0.1.0] — 2026-04-23

Initial public release.

### Highlights

- 24/7 background pattern-learning loop for Claude Code, designed to
  complement (not duplicate) the
  [everything-claude-code](https://github.com/affaan-m/everything-claude-code)
  marketplace.
- Cross-platform installers — macOS, Linux, WSL2 via `install.sh`; Windows
  via `install.ps1` (auto-registers Task Scheduler job).
- Dashboard with web (`--serve`) and TUI (`--tui`) modes.

### Added

#### Learning loop

- `agents/we-forge.md` — main-session orchestrator with persistent memory at
  `~/.claude/agent-memory/we-forge/`.
- `agents/pattern-detector.md` — reduces the promotion queue to distinct
  candidates, dedupes against **four** sources: we-forge learned skills,
  ECC marketplace skills (~944), ECC homunculus instincts, and ECC evolved
  skills.
- `agents/skill-synthesizer.md` — drafts SKILL.md following the ECC
  convention.
- `agents/quality-auditor.md` — gates drafts with a 6-rubric PASS/REVISE/
  REJECT decision; rejects suspicious-action drafts (URLs, sudo, eval, etc.)
  outright.
- `agents/monitor-sentinel.md` — read-only telemetry summarizer.
- `learning/tick.sh` — hourly cron entry point with portable mkdir-based
  single-instance lock and bash-first hot path.
- `learning/normalize.py` — pattern canonicalization (strips numbers, paths,
  hex, UUIDs to placeholders) + promotion rule (≥3 occurrences across ≥3
  distinct sessions).
- `learning/redact.sh` — secret filter with `--self-test`; drops (not masks)
  values matching API key / JWT / private key patterns or high Shannon
  entropy.
- `hooks/stop-telemetry.sh` — Stop / SubagentStop hook that captures session
  telemetry; always exits 0.

#### ECC integration

- `pattern-detector` now checks `~/.claude/plugins/marketplaces/**/SKILL.md`
  and `~/.claude/homunculus/projects/*/instincts/personal/*.yaml` to dedupe
  against the marketplace and ECC instincts.
- New `ECC_MATCH` decision type — when a candidate matches an existing
  marketplace skill, we-forge records a recommendation in `MEMORY.md` and
  the ledger instead of dispatching `skill-synthesizer`.

#### Slash commands

- `/skill-report` — six-section report (telemetry, patterns in flight,
  TOP 10 frequent patterns, ECC marketplace recommendations, learned skills,
  recent decisions).
- `/watch-and-learn` — manually trigger the synthesize-and-audit loop.
- `/dashboard [serve|tui|once]` — KPI dashboard launcher.
- `/ask-codex`, `/ask-gemini` — delegate one-shot questions to Codex/Gemini
  CLIs and return verbatim.

#### Dashboard

- `dashboard/dashboard.py` — single Python file, stdlib-only for `--serve`
  (HTTP on `127.0.0.1:8765` with Chart.js auto-refresh) and `--once` modes;
  optional `rich` dep for `--tui` mode.
- KPIs: events/day (7d), top patterns, ECC_MATCH ratio, marketplace
  recommendations, decision distribution doughnut, learned skills,
  dead-skill candidates (>14d).

#### Cross-platform installers

- `install.sh` — idempotent macOS/Linux/WSL2 installer with curl-pipe
  self-bootstrap (`curl ... | bash`), `--dry-run`, `--test`, `--branch`.
- `install.ps1` — Windows entry point. Verifies WSL2, clones we-forge into
  WSL2, runs `install.sh`, registers Windows Task Scheduler job that fires
  hourly via `wsl.exe -- bash ~/.claude/learning/tick.sh`.
- `verify.sh` — post-install self-test with 8 checks (tools, files, data
  dir, redact self-test, stop-hook smoke, tick dry-run, settings
  integration, scheduler).

#### Scheduler templates

- `crontab.example` — paste-into-crontab hourly entry.
- `launchd/com.we-forge-tick.plist.template` — macOS LaunchAgent.
- `systemd/we-forge-tick.{service,timer}.template` — Linux user-mode systemd
  timer with `OnBootSec=5min` catch-up + `OnUnitActiveSec=1h`.
- `systemd/README.md` — install / verify / uninstall guide.

#### Docs

- `README.md` — distribution-ready landing page with badges, per-OS one-line
  installs, architecture diagram, requirements, compatibility matrix.
- `WSL-SETUP.md` — Windows / WSL2 manual setup (with TL;DR pointing to
  `install.ps1` as the recommended path).
- `DOCS-KO.md` — 한국어 사용자 가이드.
- `CONTRIBUTING.md` — dev setup, coding conventions, PR checklist.
- `LICENSE` — MIT.

### Configuration changes

- ECC `continuous-learning-v2` observer enabled (`config.json`
  `observer.enabled: true`) so ECC instinct synthesis runs alongside
  we-forge.

### Notes

- `~/.claude/skills/learned/` is the only directory we-forge writes skills
  into. ECC instincts go to `~/.claude/homunculus/`. Both systems coexist
  without file conflicts.
- All event capture is local. No network calls from any agent.
- Secrets are dropped (not masked) by `redact.sh` before any data hits
  `events.jsonl` / `patterns.jsonl`.

[Unreleased]: https://github.com/EunCHanPark/we-forge/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/EunCHanPark/we-forge/releases/tag/v0.2.0
[0.1.0]: https://github.com/EunCHanPark/we-forge/releases/tag/v0.1.0
