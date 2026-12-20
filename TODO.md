# TODO

Findings from the codebase review (2026-10-05), ordered by priority.

## P0 — Privacy and data-loss bugs

- [x] **Redact transcripts before condensing.** `pipeline/analysis.py` passes raw
  `read_full_transcript()` output (full JSONL, tool outputs, file contents) into
  `condense_transcript()`. `chunk_summary_user_prompt()` embeds chunks unredacted;
  `redact_text` only runs on the dry-run path. Fix: `redact_text(full_text, max_len=…)`
  once in `analysis.py` before condensing.
- [x] **Broaden secret patterns** in `redact/transcript.py`. Currently not redacted:
  `sk-ant-api03-…` (Anthropic), `ghp_…`/`github_pat_…` (GitHub), `AKIA…` (AWS),
  JSON-style `"api_key": "…"`. Add a test with one sample per pattern.
- [x] **Wire up or delete `redaction_level`** (`config.py`) — declared, never read.
- [x] **Stop overwriting the enriched profile.** `save_report`, `update_report_title` and
  `create_upload` call `_refresh_profile_cache()`, which rebuilds a heuristic-only profile
  and overwrites the LLM narrative/episodes saved by `assemble_profile`. Renaming a session
  wipes paid-for LLM output. Fix: remove refresh from write paths; keep lazy build in
  `get_profile()` only.
- [x] **Profile only reflects the latest batch.** `assemble_profile` takes episodes and
  episode dimensions from the current `PipelineContext` only; a second upload replaces
  earlier episodes. Persist episodes and aggregate across all uploads.
- [x] **Keep a reference to background upload tasks** (`api/routes/uploads.py`).
  Bare `asyncio.create_task()` can be garbage-collected mid-run. Use a module-level set +
  `task.add_done_callback(set.discard)`.

## P1 — Discovery and tests

- [x] **Read `cwd` from JSONL instead of decoding folder names.** Every record carries the
  real `cwd`. `discover_repos()` can read the first `cwd` from one session per folder,
  removing most of `decode_project_path` (only handles `C:`/`Z:`), path-fix and
  correction logic in `discover/scanner.py`.
- [x] If the fingerprint stays: Claude's encoding is `re.sub(r"[^A-Za-z0-9]", "-", path)`;
  current `_claude_encoded_key` misses `.` (e.g. `my.app`, `~/.config`).
- [x] **Fix 6 failing discovery tests on Linux/macOS** (`tests/test_paxel_pipeline.py`).
  They use `Path(r"Z:\…")`, which resolves under CWD on POSIX. Use `PureWindowsPath`,
  `skipif`, or delete with the item above.
- [x] **Add CI**: GitHub Actions matrix (windows/macos/ubuntu) running `uv run pytest` and
  `uv run ruff check open_paxel tests`.
- [x] `uv run ruff check --fix open_paxel tests` (27 errors, 23 auto-fixable).
- [x] Replace `datetime.utcnow()` (10 call sites, 151 test warnings) with `datetime.now(UTC)`.

## P2 — Performance and robustness

- [x] Per-report profile rebuild is O(batch × total sessions) — resolved by the P0 cache fix.
- [x] `git/reader.py:code_quality_label` globs `**/test_*.py` through `node_modules`/`.venv`.
  Use `git ls-files`.
- [ ] "`pyproject.toml` exists" counts as having a linter in `code_quality_label` — weak signal.
- [x] Upload size cap in `api/routes/uploads.py` (files read fully into memory).
- [x] Remove empty step 5 in `pipeline/orchestrator.py` (or give it real work).

## P3 — Repo hygiene

- [x] Delete root `package-lock.json` (empty stub).
- [x] Untrack `frontend/tsconfig.tsbuildinfo`; add to `.gitignore`.
- [x] Drop unused `anthropic` optional extra from `pyproject.toml`.
- [ ] Dedupe dev deps (`[project.optional-dependencies].dev` vs `[dependency-groups].dev`).
  Kept for now: README's `pip install -e ".[dev]"` needs the extra, uv uses the group.
  Drop the extra once README switches to `pip install -e . --group dev` (pip >= 25.1).
- [x] Reformat `redact/excerpts.py` (blank line after every line).

## P4 — Support other coding agents (plugins + parsers)

Researched 2026-10-05 from official docs and source. Formats are mostly internal and change
often; items marked *unverified* need a check on a real install before building.

### Shared groundwork (do first)

- [ ] **Parser per agent** behind `parser/auto.py`; add `source_agent` to `SessionFacts`.
  Other agents don't record lines added/removed. Get them from edit/patch tool arguments,
  or from git through the existing commit linking.
- [ ] **One hook entrypoint**: `open-paxel hook <agent>`. It reads the hook's stdin JSON and
  accepts `transcript_path`, `transcriptPath` or `session_id`. Then it picks the parser and
  runs `analyze --async`. Today's `--transcript-from-stdin` only handles Claude's payload.
- [ ] **Dedupe per-turn hooks** (Windsurf, Amp, Copilot `agentStop`, Kiro `Stop`): re-analyze a
  session only when its transcript has changed, keyed by session/thread id + mtime.
- [ ] **`open-paxel mcp`**: an MCP server with `get_profile` / `analyze_session` tools. Every
  agent below except Aider supports MCP (Aider unverified), so this is the only way to ask
  "show my profile" from inside all of them.
- [ ] **Per-agent discovery and bulk import**: `open-paxel upload --agent codex` etc. for
  existing history, using the storage paths below.

### Tier 1 — Claude-style hooks that give a transcript path

| Agent | Hook | Package as | Transcript to parse |
|-------|------|------------|---------------------|
| Codex CLI | `SessionEnd` (`transcript_path` may be null → fall back to `session_id`) | `.codex-plugin/plugin.json` + `hooks/hooks.json`; marketplace `.agents/plugins/marketplace.json` | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` — `session_meta` has cwd + git, `function_call`/`_output` pairs, `token_count` events |
| Gemini CLI | `SessionEnd` (`transcript_path`, `session_id`, `cwd`) | extension: `gemini-extension.json` + `hooks/hooks.json` + `commands/paxel.toml`; `gemini extensions install <repo>` | `~/.gemini/tmp/<hash>/chats/session-*.jsonl` (`.json` before Feb 2026); `toolCalls`, `tokens`, `model` per message |
| Copilot CLI | `agentStop` (`transcriptPath`); `sessionEnd` has no path | root `plugin.json`; `copilot plugin install`; or `~/.copilot/hooks/*.json` | `~/.copilot/session-state/<id>/events.jsonl` — `session.start.context.cwd`, `tool.execution_*` |
| Continue (`cn` CLI) | `SessionEnd` (Claude-compatible; *undocumented*, verified in source) | `.continue/settings.json`; also reads `~/.claude/settings.json`, so our Claude hook may already fire | `~/.continue/sessions/<id>.json` — `workspaceDirectory`, `toolCallStates`, `usage` |
| Cursor IDE | `sessionEnd` (camelCase events, common `transcript_path`); not for Cloud agents | `.cursor-plugin/plugin.json` or `~/.cursor/hooks.json` (`"version": 1`) | hook path, else `state.vscdb` `cursorDiskKV` (`composerData:*`, `bubbleId:*`) — SQLite, internal |

### Tier 2 — possible, but more work

- [ ] **OpenCode**: JS/TS plugin in `.opencode/plugins/` on `session.idle` (`sessionID` only).
  It would run `opencode export <id>` (output format *unverified*), or read
  `~/.local/share/opencode/opencode.db` (`session.directory`, `message`, `part` tables).
- [ ] **Windsurf / Devin Desktop**: `post_cascade_response_with_transcript` fires on every
  turn and gives `tool_info.transcript_path` (JSONL, kept for the last 100). Stored `.pb`
  history is encrypted, so the hook is the only way to get transcripts.
- [ ] **Cline**: SDK plugin hooks (`afterRun`, `session_shutdown`) cover the CLI/SDK only, not
  the VS Code extension. For the extension, import `~/.cline/data/tasks/<id>/`
  (`api_conversation_history.json`, `ui_messages.json` for timestamps).
- [ ] **Amp**: TS plugin on `agent.end` (fires per prompt). It writes `event.messages` to a temp
  file, then analyzes it. Local thread files stopped 2026-03-31; history is on the server.
- [ ] **Kiro**: `.kiro/hooks/<id>.json` with a `Stop` trigger. The transcript location is
  *unverified* (IDE and CLI layouts differ).
- [ ] **Copilot in VS Code**: only a `Stop` hook (Preview), and the transcript is "not a stable
  API". Import `workspaceStorage/<h>/GitHub.copilot-chat/transcripts/*.jsonl` (1.137+) and
  `chatSessions/*.json` (older).

### Skip for now

- **Aider**: no hooks or plugins. Support only importing `.aider.chat.history.md` (sessions start
  with `# aider chat started at`, user turns are `####`; no model or token data).
- **Roo Code**: repo archived 2026-05-15.
- **cursor-agent CLI**: no hooks (reported not firing `hooks.json`). Import only, from
  `~/.cursor/projects/<slug>/agent-transcripts/*.jsonl`, which has no timestamps or tool outputs.

### References

- Claude Code hooks/plugins: https://code.claude.com/docs/en/hooks, https://code.claude.com/docs/en/plugins-reference
- Codex: https://developers.openai.com/plugins/build/plugins, https://github.com/openai/codex/blob/main/codex-rs/protocol/src/protocol.rs
- Gemini CLI: https://geminicli.com/docs/hooks/reference/, https://geminicli.com/docs/extensions/reference/
- Cursor: https://cursor.com/docs/agent/hooks, https://cursor.com/docs/plugins
- Copilot: https://docs.github.com/en/copilot/reference/hooks-reference, https://code.visualstudio.com/docs/agents/reference/hooks-reference
- Windsurf: https://docs.devin.ai/desktop/cascade/hooks
- OpenCode: https://opencode.ai/docs/plugins/ · Amp: https://ampcode.com/docs/plugin-api · Kiro: https://kiro.dev/docs/hooks/types.md
- Cline: https://docs.cline.bot/sdk/plugins · Aider: https://aider.chat/docs/config/options.html
- Existing parsers to learn from: agentgrep (https://agentgrep.org/backends/), ccusage
  (https://github.com/ccusage/ccusage), deja-vu (https://github.com/vshulcz/deja-vu)

## Research — minimum session data for a stable profile

**Question:** what is the smallest slice of a session that gives the same profile as the
full transcript? Hypothesis: we need every user message, but can drop most of the
model's side.

**Why it matters:**
- Today the LLM gets the raw JSONL (`redact/transcript.py:read_full_transcript`), which is
  mostly tool outputs, file contents and JSON syntax.
- Above 12 × 120k chars the condenser samples chunks, so a 1M-token session drops roughly
  65% or more of its content, user messages included.
- Every other agent stores different fields, so knowing the minimum also tells us what
  each new parser must extract.
- Less input also means less cost, fewer chunks and less data leaving the machine.

**Where the signals come from today:**
- Heuristics use user messages, tool *counts* (Read/Grep/Write/Edit/Bash), plan-mode
  entries, agent runs, tool errors, test/lint commands, lines changed and timestamps. They
  never use assistant prose or tool outputs.
- The LLM dimensions (steering, execution, engineering, product_instinct, planning) are
  judged on user behavior. The model's side is context for what the user was reacting to.

### Experiment

- [ ] **Dataset.** 30+ Claude Code sessions: short, medium, and at least 5 over 200k tokens.
  Also 3+ users' full histories, for the profile-level checks.
- [ ] **Input levels** (each one adds to the one before):
  - **L0:** metadata only. Heuristics, no LLM.
  - **L1:** all user messages, verbatim, with timestamps.
  - **L2:** + tool calls as one line each: name, short args (file path, command), and an
    error/success flag. No outputs.
  - **L3:** + assistant text cut down. Variants: only the assistant message right before
    each user turn, or the first and last N chars of each assistant turn.
  - **L4:** + tool outputs cut to 1–2 lines (error messages kept in full).
  - **L5 (reference):** the full transcript with no chunk sampling. Use a long-context
    model, or set `condense_max_chunks` high enough to cover everything.
- [ ] **Noise floor.** Run L5 three times per session. Any level whose difference from L5
  stays inside that run-to-run variance counts as "the same profile".
- [ ] **Session-level metrics, per level vs L5:**
  - difference in each dimension score
  - archetype agreement
  - Jaccard overlap of decision patterns from `decision_classifier`
  - narrative agreement (LLM-judge)
  - input tokens, cost and latency
- [ ] **Profile-level metrics.**
  - Rebuild each test user's profile from every level.
  - Bootstrap over subsets of sessions to find how many sessions it takes before every
    dimension stays within ±5 points. That's the minimum number of sessions for a
    stable profile.
- [ ] **Specific checks:**
  - Can steering be judged without the assistant message the user was answering? (L1 vs L3)
  - Do engineering and execution need test output, or is "a test command ran and
    passed/failed" enough? (L2 vs L4)
  - Are thinking blocks, file-history snapshots and duplicated `toolUseResult` content
    ever useful?

### Deliverables

- [ ] Short results write-up: the chosen level, per-dimension differences, and cost savings.
- [ ] A `render_compact_transcript(facts)` function at the chosen level. It replaces raw JSONL
  as the LLM input in `read_full_transcript`. If most sessions then fit in a few chunks,
  chunk sampling and its data loss go away.
- [ ] A list of the minimum fields each parser must provide (feeds P4).
- [ ] A minimum session count before a profile is shown as stable (e.g. a "low confidence"
  badge below it).

## Merging many sessions into one profile

**How it works today** (`profile/aggregate.py:build_profile`):
- **Dimensions:** an unweighted mean of every session's scores. If any episodes were scored,
  the profile uses the mean of episode scores instead. Mixing the two silently switches the
  basis.
- **No filtering or weighting:** a 2-minute session or a non-analyzable one weighs the same
  as a 6-hour one.
- **Archetype:** the most common per-session label.
- **Signature moves / growth edge:** counts of identical strings. LLM wording varies, so
  identical strings are rare and the counts mean little.
- **Narrative:** the LLM sees `reports[:20]`, the 20 most recently *analyzed* sessions, not
  the most recent or most representative ones. The heuristic narrative uses `[:5]`.
- **Scorer versions:** scores from different models or prompts are averaged together.

**Bug found while checking:** per-session archetype, signature moves and growth edge come only
from `OpenAIScorer`, which runs only when `legacy_scorer=True` (off by default). With default
settings every session is labeled "Explorer", so the profile archetype is always "Explorer"
and moves/growth are empty. Session dimensions are heuristic-only, and LLM dimension
scores arrive only through episodes.

### Design decisions to make

- [ ] **Unit of aggregation.** Pick one: session or episode (work stream). Episodes are
  steadier because one task split across sessions counts once. Either way, use the same
  unit for dimensions, archetype and moves.
- [ ] **Which sessions count.** Exclude non-analyzable sessions and those below a minimum of
  substance (e.g. fewer than 3 user turns or under 5 active minutes). Subagent/sidechain
  transcripts roll into their parent session.
- [ ] **Weighting.** Weight by substance: user turns or active duration, capped so one
  marathon session can't dominate. Compare against an unweighted mean.
- [ ] **Recency.** All-time vs exponential decay (e.g. 90-day half-life). Probably show
  "current" (decayed) as the headline and keep all-time and a monthly trend line.
- [ ] **Robust statistics.** Weighted median or trimmed mean instead of a plain mean.
  Store a spread/confidence interval per dimension. Mark the profile "low confidence"
  below the minimum session count from the research section above.
- [ ] **Categorical fields.**
  - Archetype becomes a distribution (e.g. 60% Architect / 30% Explorer), not a single
    winner.
  - Map signature moves and growth edges to decision-catalog keys (`assets/decision_catalog.json`)
    before counting, so different wordings of the same pattern merge.
- [ ] **Context splits.** Per-project and per-agent breakdowns (`source_agent`, P4). Decide
  whether different agents need normalizing, since one agent may simply produce more tool
  calls or redirects than another.
- [ ] **Narrative input.** Pick representative sessions by weight, recency and project
  variety instead of `reports[:20]`. For large histories, summarize each episode, then
  merge the summaries.
- [ ] **Scorer versions.** Store `scorer_version` on every session and episode score. Only
  merge scores from the same version; rescore older ones, or keep them separate until
  they're rescored.
- [ ] **Incremental updates.** The profile should be a pure function of stored per-session and
  per-episode results, so adding a session never re-runs the LLM on old ones.
  `collect_episodes` already does this for episodes.
- [ ] **Same user across machines and agents.** Today one local DB means one user. Define an
  export/import of per-session results keyed by `(source_agent, session_id)`, so histories
  from several machines or agents merge without duplicates.

### Checks to add

- [ ] Order doesn't matter: shuffling the sessions gives the same profile.
- [ ] Re-uploading a session doesn't change the profile.
- [ ] One trivial session moves no dimension by more than ε.
- [ ] Adding the K-th session to a stable profile moves it by less than the noise floor.

## Richer builder characters

**Goal:** profiles that read like a recognizable, specific character instead of one generic
label, and that stay grounded in evidence.

**Today:**
- Six archetypes (`profile/insights.py`): Architect, Quality Guardian, Velocity Machine,
  Night Owl, Explorer, Delegator. Each has a one-line description.
- With default settings every profile is "Explorer" (see the merging section above).
- The archetypes mix kinds of things: "Night Owl" describes *when* someone works, while
  the others describe *how* they work.
- One winning label hides mixed styles, e.g. someone who plans carefully but ships fast.

### Ideas

- [ ] **Fix the default-archetype bug first.** Derive the archetype at profile level from
  episode scores, decisions and the LLM narrative, not from the per-session legacy scorer.
- [ ] **Trait axes instead of one label.** Score a few independent axes, each with a
  sentence of evidence:
  - steering: director ↔ delegator
  - planning: planner ↔ improviser
  - quality: guardian ↔ shipper
  - exploration: explorer ↔ executor
  - communication: terse ↔ detailed

  The character is a position on these axes: a primary and a secondary archetype, e.g.
  "Architect with a Velocity streak".
- [ ] **Bigger, defined archetype catalog.** 10–15 characters, each with explicit criteria
  (which axes and signals, with thresholds), a description, typical strengths and typical
  blind spots. Ground them in the 49-pattern decision catalog
  (`assets/decision_catalog.json`). Candidates: Debugger, Researcher, Prototyper,
  Refactorer, Product Thinker, Teacher.
- [ ] **Separate habits from style.** Move time-of-day, model choice, go-to phrase and
  prompt length into a "habits" strip, not the archetype.
- [ ] **Evidence for every claim.** Each trait and archetype links to the sessions and
  episodes behind it (redacted quotes or decision summaries) and shows a confidence level.
- [ ] **Character over time.** Show how the character shifts month by month ("became more
  of a planner since August"). This needs the dated aggregation from the merging section.
- [ ] **Context-dependent characters.** A per-project or per-agent view, since one person can
  be an Explorer in research repos and a Quality Guardian in production code.
- [ ] **Stable labels.** Only change the headline archetype when the new one wins clearly
  (hysteresis), so it doesn't flip with run-to-run LLM noise. Use the noise floor from the
  research section.
- [ ] **Tone.** Descriptive and growth-oriented, not judgmental. Each character gets a
  "what to try next" line, not just a verdict.
- [ ] **Shareable card.** A one-line summary plus the axes as an image or page section that
  users can share; the demo site can show it.

## Hosted web app, persistent database & leaderboard

**Goal:** let users sign in online, sync and store their builder profile across machines,
and optionally appear on a public leaderboard — without ever uploading raw transcripts.

### Persistent online database

- [ ] **Pick managed Postgres** (e.g. Supabase or Neon) so storage and auth live in one place.
- [ ] **Schema:** `users`, `profiles` (aggregated `BuilderProfile`, dimensions, archetype,
  `visibility`), and `session_summaries` keyed by `(user_id, source_agent, session_id)` —
  store derived scores and metrics only, never raw transcripts.
- [ ] **Sync path:** add `open-paxel push` (using a user token) and a hosted API endpoint to
  upsert a user's profile and session summaries without duplicates.
- [ ] **Privacy & deletion:** private by default, opt-in public profile link (`/u/<handle>`),
  and one-click delete-my-data.

### Web app with GitHub / Google login

- [ ] **OAuth sign-in:** GitHub and Google login via managed auth (Supabase Auth / Auth.js —
  avoid rolling custom auth).
- [ ] **Reuse the existing dashboard (`frontend/`):** point it at the hosted API with
  authenticated routes for Profile, Sessions, and Settings.
- [ ] **Account settings:** pick public handle, toggle profile/leaderboard visibility,
  generate/revoke a CLI sync token, and delete account.
- [ ] **Deployment:** host frontend and API (e.g. Vercel/Cloudflare Pages + Fly.io/Railway)
  with CI deploys from `main`.

### Leaderboard (opt-in)

- [ ] **Opt-in public leaderboard:** list only users who explicitly enable leaderboard
  visibility.
- [ ] **Rankings & filters:** sort by dimension (`steering`, `execution`, `engineering`,
  `product_instinct`, `planning`) or archetype, with time windows (30d / all-time).
- [ ] **Fairness guardrails:** enforce a minimum session count and `scorer_version` filter
  (from the research & merging sections above) so 1-session or mismatched-model profiles
  don't skew rankings; display session count and confidence alongside each row.
- [ ] **Profile links:** click any leaderboard row to view their public profile / shareable
  card.

## Also fixed during the refactor

- [x] `openai_api_key` in `config.toml` (written by `init-config`) was ignored: aliased fields
  need `populate_by_name`. Env vars now override `config.toml`, as the README says.
- [x] Circular import: importing `open_paxel.scorer` first failed. Removed unused package
  re-exports from `__init__.py` files.
- [x] One `SQLiteRepository` per CLI command (upload opened a new engine per session).
- [x] Replaced the hand-rolled TOML parser with stdlib `tomllib`; removed `dev.py`
  (same as `open-paxel dev`), unused reset aliases and wrappers.
