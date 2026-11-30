# Entry Gate — Mechanical Enforcement

Deterministic counterpart of the SKILL.md "Entry Gate" section.
Prompt text is probabilistic (the agent may skip it); this hook is
deterministic (the tool call cannot proceed). Same philosophy as
`delivery-gate`: check machine-verifiable facts, never trust self-reports.

## R0 Read-only Recon

Read project instructions, repository/worktree state, active workflow records,
relevant code, and test entry points before committing scope or proof. Shell
and read tools remain allowed; file-write tools remain blocked until the gate
passes, except for the existing artifact self-exemption below. R0 itself is
read-only: an ungated shell is not permission to write files during recon.

After R0 and the Resume Gate, fresh or conflicting work writes the four-section
artifact before gated implementation edits. Resumed work reconciles its existing
gate with current evidence. Section 4 records:

```text
proof_mode + baseline/reproduction/unmet acceptance + exact verification commands
```

Choose intent-appropriate proof rather than requiring a failing unit test for
every task. For `delivery_target: patch`, keep all work read-only and return
the four sections and proposed patch in the response; no artifact is written
because no gated edit is attempted. These are policy semantics; the mechanical
checker continues to validate only the contract below.

## Contract

- Artifact: `<project>/.omc/entry-gate-<sessionID>.md` (sessionID in the
  filename kills stale-pass: yesterday's file never opens today's gate).
- Well-formed = 4 headers (`理解和假设` / `最小方案` / `范围纪律` /
  `验证计划` as `##` lines) + ≥1 list item (`-`/`*`/`1.`) under §2
  (the file-scope list) + ≥150 chars total.
- Blocked tool calls: file-write tools only (`Edit`/`Write` class — never
  match shell tools, or every test run would trip the gate).
- Self-exemption (no deadlock): writes targeting `.omc/entry-gate-*.md`
  itself always pass — the artifact IS the compliance action, so creating it
  cannot require it. Content is validated on subsequent edits to other files.
  The checker reads the write target from `--target`, stdin `tool_input`
  path fields (`file_path`/`filePath`/`path`/`TargetFile`/…), or Codex
  `apply_patch` (`*** Update File:`) text.
- No size exemption: micro-change writes the same 4 headers, one line each
  (≈30 seconds). The hook cannot judge task size before the first write,
  and a "micro, trust me" bypass would be gameable on day one.

One checker script serves all tools below — it speaks the industry-standard
hook protocol (JSON on stdin, exit 2 + stderr reason = block) and tolerates
missing fields (falls back to session `default` + process cwd):

```bash
mkdir -p ~/.claude/scripts
ln -sfh "$PWD/scripts/entry-gate-check.py" ~/.claude/scripts/entry-gate-check.py
```

`sync.sh` uses the same symlink deployment, so the canonical copy follows the
repository working tree in real time — after a `git pull` there is no need to
re-copy anything. The `ln -sfh` above is only for a manual first install
without sync; re-running it is safe and re-points an existing deployment.

All snippets below reference that canonical copy (cross-tool `~/.claude`
paths are already the norm on a shared machine — e.g. Trae hooks calling
`danger-guard.sh` from `~/.claude/hooks/`).
If you place it elsewhere, adjust the command paths.

Micro form (passes the checker):

```md
## 1. 理解和假设
把文档中的错别字 X 改成 Y；已读 AGENTS.md，R0 已定位该处；delivery_target 为 working_tree。

## 2. 最小方案
- 只改这一处，不碰周边。
- path/to/file.md

## 3. 范围纪律
只改该行；顺带问题只记录。

## 4. 验证计划
proof_mode：typo-search；改前基线命令 `rg -n -F 'X' path/to/file.md` 应命中目标行；改后同命令应无匹配（exit 1），`rg -n -F 'Y' path/to/file.md` 应命中更正内容，`git diff --check` 应通过。
```

(`NEW:` = yet-to-create files, skipped from existence checks.)

## Scope validation (first gated edit per session)

After the artifact passes, the checker validates the §2 file list once per
session (cached in `.omc/.scope-ok-<sessionID>`, re-runs when the artifact
is edited):

- Exists on disk → ok. `NEW:`-marked → ok. Outside project → block.
- Missing + project has `.codegraph/` index → `codegraph query` by symbol
  stem: hit → ok; miss → block (typo or missing `NEW:`).
- Missing + no index → block with the `NEW:` hint (forces explicitness,
  catches typos with zero dependencies).
- Broken codegraph CLI → warn + fail open (env issue must never deadlock).

## Trail check (Stop-hook mode, S8 teeth)

`--check-trail` reuses the checker for end-of-work enforcement:

```bash
python3 entry-gate-check.py --check-trail --project-dir <dir> \
  --transcript <transcript.jsonl>   # or stdin hook JSON with transcript_path
```

Small work (< 8 Edit/Write calls, `--min-edits` tunable) passes without a
trail. Complex work requires `<project>/decisions.tsv` (show-me-your-work
default, `--trail` to override): must exist, be non-empty, and be touched
today — else exit 2 blocks the stop. ("Today", not "this session": Stop hooks
cannot reliably know session start; same known limitation as delivery-gate.)
Anti-spin: at most `--max-blocks` blocks per episode (default 3), then it
gives up loudly (stderr + `trail-giveup` log row) and lets the stop through —
a gate that spins the agent forever is worse than a missing trail. Claude example (`Stop` event, keep any
existing Stop hooks):

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-check.py --check-trail",
                  "timeout": 15000 }]
    }]
  }
}
```

Same pattern maps 1:1 to Codex/Cursor/Trae/Qoder `Stop` (stdin
`transcript_path` is read automatically; `--project-dir` optional).
NOT auto-installed — Stop-hook wiring stays a deliberate manual step like
the write gate.

### Review check (Stop-hook mode, S6 teeth)

`--check-review` reuses the checker for S6 arrival enforcement — S6 无工件≈无门，
so every S6 must declare itself on disk:

```bash
python3 entry-gate-check.py --check-review --project-dir <dir> \
  --transcript <transcript.jsonl>   # or stdin hook JSON with transcript_path
```

Contracts (both live under `<project>/.omc/`, per-session filenames):

- `.omc/verify-<session>.md` (S5): one `##` heading containing `验证证据`,
  ≥1 list item (`-`/`*`/`1.`) naming a command and its exit code,
  包含 S4 收尾 `ai-slop-cleaner` (模式 B: deletion-first 瘦身) 执行记录, ≥80 chars total.
- `.omc/review-<session>.md` (S6): one `##` heading containing `评审结论`,
  a verdict token (`MERGE_READY` / `NEEDS_FIXES` / `ESCALATE`), a `reviewer:` line
  (**must name an independent reviewer — `self`/`main`/`author` is REJECTED**),
  a `round: N` line (N ≥ 1), 包含 `google-code-review`/`xiyu-code-review`/`code-review`/`flow:review`
  审查记录, ≥80 chars total.

**Zero-trust S6 audit (铁律 — 零信任审查链)**:

The checker actively blocks three self-attestation bypass paths:

1. **Review write denial**: The `PreToolUse` hook intercepts any write targeting
   `.omc/review-*.md` by the main agent (exit 2 + `[DENY 权限拦截]`). Only `--record-review`
   or an independent subagent may write this file.

2. **Self-reviewer rejection**: `reviewer: self` or `reviewer: main` are structurally
   rejected by `validate_review()`. A reviewer must be an identifiable external entity.

3. **Diff-hash provenance**: The review artifact's `diff_hash: <sha256>` is
   mandatory; `cmd_guard_pr` computes the current repository diff hash and blocks
   on any mismatch (indicating the code was modified after the review).

The **only sanctioned review write path** is:
```bash
python3 entry-gate-check.py --record-review \
  --project-dir <dir> --session-id <id> \
  --reviewer <independent-reviewer-name> \
  --verdict MERGE_READY \
  --evidence-bundle .omc/delivery.json \
  --notes "审查结论..."
```
This stamps `diff_hash` automatically and validates the full Delivery evidence
v1 bundle (native reviewer receipt, hashed reports, ordering) before writing the
artifact — see [Delivery evidence v1](#delivery-evidence-v1-2026-11-07-hardening).

Firing rule: count transcript toolUse blocks for real source edits
(`.omc/` artifact writes excluded; unreadable transcripts fall back to the
raw `Edit|Write` count, conservative). Zero source edits, or an entry gate
pinning `delivery_target` to `patch` (read-only route, no S6), passes without
artifacts. Otherwise a missing/malformed artifact exits 2 and blocks the stop.
Anti-spin mirrors the trail check: at most `--max-blocks` blocks per episode
(default 3), then loud give-up (`review-giveup` log row) and let the stop through.

S5/S6 artifact example:

```md
## S5 验证证据
- ai-slop-cleaner: deletion-first 瘦身完成，删除 3 个冗余 wrapper
- pytest tests/ → exit 0（5 passed）
- git diff --stat 确认变更范围符合范围纪律

## S6 评审结论
verdict: MERGE_READY
reviewer: gemini-pro-subagent-<conversationId>
round: 1
diff_hash: <auto-stamped by --record-review>
flow:review 三透镜独立审查通过：行为正确/结构健康/交付就绪
```

Claude example (`Stop` event, alongside the trail hook):

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-check.py --check-review",
                  "timeout": 15000 }]
    }]
  }
}
```

## Guard Commit (Pre-Commit, 分支精准绑定)

The old `ls .omc/entry-gate-*.md` glob check allowed any historical session artifact
to satisfy the gate — including files from previous branches or sessions.

The new `--guard-commit` mode binds strictly to the current git branch:

```bash
python3 entry-gate-check.py --guard-commit --project-dir <dir>
```

- Derives the current branch via `git branch --show-current`
- Requires `.omc/entry-gate-<branch-safe>.md` (branch slashes → underscores)
- Falls back to session-bound artifact if branch-named file absent but session is known
- If neither exists: exit 1 with clear "current branch has no dedicated gate artifact" message

**Install in `scripts/pre-commit.sh`** by replacing the old `ls .omc/entry-gate-*.md` line:
```bash
python3 ~/.claude/scripts/entry-gate-check.py --guard-commit --project-dir "${REPO_ROOT}"
```

## Guard PR & Pre-Push (S6→S7 Active Enforcement, PR/Push 物理门禁)

Stop hook 是在会话结束时拦截，但 Agent 经常在 S4/S5 跑通后，直接顺手执行 `git push` 或调用 `gitee-pr-helper.sh create` 提交 PR（造成"PR 已开但 S6 未审"的既成事实）。
为此，我们在提交 PR 与代码推送的入口点设立物理拦截：

```bash
# 1. PR 创建门禁（供 gitee-pr-helper / gh pr create / agent-finish-task 脚本调用）
python3 entry-gate-check.py --guard-pr --project-dir <dir> --branch <branch>

# 2. Git pre-push 门禁（供 .git/hooks/pre-push 调用）
python3 entry-gate-check.py --guard-push
```

### 拦截判定契约：
- **目标分支识别**：本地 `refs/heads/` 主干/保护分支（`main` / `master` / `dev` / `release/*` / `*-init`，单层前缀精确比较）或删除远端分支操作不阻断；其余任务开发分支（`agent/*`、`feat/*`、`fix/*` 等）**强制受检**，目标 ref 改名不构成豁免。
- **工件存在与合法性**：
  - 必须存在 `.omc/review-*.md` 且通过结构校验（包含 `## 评审结论`、`reviewer:`（非 self）、`round: N`，以及 `google-code-review` / `xiyu-code-review` / `code-review` / `flow:review` 审查记录）。
  - **verdict 必须为 `MERGE_READY`**！若为 `NEEDS_FIXES` 或 `ESCALATE`，直接 exit 1 阻断。
  - 必须存在合格的 `.omc/verify-*.md`（S5 证据，含 S4 `ai-slop-cleaner` 瘦身记录与命令 exit 0）。
  - **diff_hash 凭据完整性**：`diff_hash` 必填，且必须与被交付提交的 repo diff 匹配；代码改动后审查证据自动失效。
  - **独立审查溯源**：按 Delivery evidence v1 执行——`--record-review` 校验证据包与 Codex 原生回执（`~/.codex/sessions`），Markdown 声明与 transcript 关键词不再作为审查证据。
- **阻断行为**：exit 1，向 stderr 打印醒目的多行红字指引，命令直接失败。
- **无环境变量逃生阀**：`UNIFIED_DEV_FLOW_SKIP_REVIEW=1` / `UNIFIED_DEV_FLOW_FORCE=1` 在交付路径被明确拒绝（fail-closed，exit 1）；交付必须携带完整 evidence bundle。

### 自动化装配：
运行 `./sync.sh` 即可全自动完成：
- 部署 `~/.claude/scripts/` 中的门禁脚本；
- 为 Claude Code / Codex / Antigravity 自动注入 PreToolUse 和 Stop `--check-review`；
- 为受管 Git 项目（如 xiyu 等）安装 `.git/hooks/pre-push`。

## 1. Claude Code (one-time)

`~/.claude/settings.json` — add `PreToolUse` alongside existing hooks
(never delete the `Stop` gate):

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-check.py",
                  "timeout": 10000 }]
    }]
  }
}
```

## 2. Codex CLI (one-time)

`~/.codex/hooks.json` (new file; check with `/hooks` in the CLI afterwards):

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write|apply_patch",
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-check.py",
                  "timeout": 10 }]
    }]
  }
}
```

Caveat: hook input carries `session_id` + `cwd`, so the contract holds fully.
Third-party reports note intermittent `apply_patch` hook coverage — the
`Edit|Write` aliases in the matcher are the mitigation; `Bash` stays
unmatched on purpose (see Contract).

## 3. Cursor (one-time)

`~/.cursor/hooks.json` (new file; Cursor auto-reloads it):

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-check.py",
                  "timeout": 10 }]
    }]
  }
}
```

Cursor natively maps Claude hook names and honors exit-2 blocking.

## 4. Gemini CLI (one-time)

Merge into `~/.gemini/settings.json` (keep existing `mcpServers` etc.):

```json
{
  "hooks": {
    "BeforeTool": [{
      "matcher": "write_file|replace",
      "hooks": [{ "name": "entry-gate",
                  "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-check.py",
                  "timeout": 10000 }]
    }],
    "SessionStart": [{
      "matcher": "startup",
      "hooks": [{ "name": "entry-gate-reset",
                  "type": "command",
                  "command": "rm -f \"$GEMINI_PROJECT_DIR\"/.omc/entry-gate-*.md \"$GEMINI_PROJECT_DIR\"/.omc/.scope-ok-*" }]
    }]
  }
}
```

Caveat: `BeforeTool` input carries no session id, so the artifact falls back
to session `default` per project. The `SessionStart` cleanup above bounds
staleness to the current session — do not skip it.

## 5. Trae CN (one-time)

`~/.trae-cn/hooks.json` — append a group, keep existing groups (e.g. the
`matcher: *` danger-guard stays untouched):

```json
{
  "version": 1,
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-check.py",
                  "timeout": 10 }]
    }]
  }
}
```

Caveat (both verified live 2026-09-07 — either one alone fails silent):
1. Turn the group ON in Settings > Hooks. Hand-added groups default to OFF;
   the file being correct is not enough.
2. Set run-mode to 本地自动运行 (run outside sandbox), otherwise the checker
   cannot see the project directory.
Use absolute paths (`/Users/user/...`, not `~/...`) — Trae does not expand
`~` the way Claude/Codex do (proven live: `~` commands fail open, absolute
paths fire; pre-existing `danger-guard.sh` already uses absolute paths).
Restart Trae fully (Cmd+Q, not just closing windows) after editing hooks.json.

## 6. Antigravity (one-time, matcher to verify)

Antigravity's PreToolUse requires the verdict as JSON on **stdout**
(`{"decision": "deny"|"allow"}`) — a bare exit-2 fails OPEN there. Use the
adapter (it also maps `workspacePaths[0]` → project dir and
`conversationId` → session id, since Antigravity sends neither `cwd` nor
`session_id`):

```bash
ln -sfh "$PWD/scripts/entry-gate-antigravity.py" ~/.claude/scripts/entry-gate-antigravity.py
```

`~/.gemini/config/hooks.json` (new file):

```json
{
  "entry-gate": {
    "PreToolUse": [{
      "matcher": "write_to_file",
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-antigravity.py",
                  "timeout": 10 }]
    }]
  }
}
```

Tool name `write_to_file` confirmed live via canary probe (08:44 capture:
`{"name":"write_to_file",...,"TargetFile":"/tmp/entry-gate-live-test.txt"}`).
Do NOT add `run_command` to the matcher — shell tools stay ungated by design.

## 7. Kimi Code (one-time, Beta)

Append to the hooks section of the Kimi config (`[[hooks]]` array syntax):

```toml
[[hooks]]
event = "PreToolUse"
matcher = "WriteFile|Edit"
command = "python3 ~/.claude/scripts/entry-gate-check.py"
timeout = 10
```

Caveat: hooks are a Beta feature and exact file-write tool names are taken
from docs examples — verify on first use, same as Antigravity.

## 8. Qoder (one-time)

Merge into `~/.qoder/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/entry-gate-check.py" }]
    }]
  }
}
```

No spaces inside the matcher (regex is literal). Timeout is fixed 30s.
Qoder passes `session_id` + `cwd`, so the contract holds fully.

## 9. OpenCode (one-time)

```bash
mkdir -p ~/.config/opencode/plugins ~/.config/opencode/scripts
cp plugins/entry-gate.ts ~/.config/opencode/plugins/
cp scripts/entry-gate-check.py ~/.config/opencode/scripts/
```

Plugin dir placement is enough (OpenCode loads
`~/.config/opencode/plugins/` automatically). Requires `python3` on PATH;
the plugin looks in `~/.claude/scripts/` first, then
`~/.config/opencode/scripts/` — override with `ENTRY_GATE_CHECKER` env.

## Verify an install (scratch dir, never the repo)

```bash
D=$(mktemp -d)
# 1. no artifact -> blocked (want exit 2 + reason on stderr)
echo '{"session_id":"demo","cwd":"'"$D"'"}' | python3 ~/.claude/scripts/entry-gate-check.py; echo "exit=$?"
# 2. write artifact (micro form above, session demo) into $D/.omc/, re-run -> exit 0
```

Then do one live pass in the real tool: start a session, attempt any file
edit, confirm the block message tells the agent to write the artifact.

## SessionStart memory brief (file-based, zero new systems)

`scripts/session-brief.py --project-dir <dir>` assembles existing memory
into a compact brief on stdout (all SessionStart-class events surface stdout
as context): ck `CONTEXT.md` excerpt (matched by path in `projects.json`),
wiki index + log tail, ledger breakpoint, trail freshness, 7-day block stats.
Missing stores print 无 and are skipped; always exits 0 (briefing never blocks).
`CK_HOME` / `ENTRY_GATE_BLOCKLOG` override paths (tests rely on this).

Claude example (`SessionStart`, keep existing groups):

```json
{
  "hooks": {
    "SessionStart": [{
      "matcher": "startup",
      "hooks": [{ "type": "command",
                  "command": "python3 ~/.claude/scripts/session-brief.py --project-dir \"$CLAUDE_PROJECT_DIR\"",
                  "timeout": 10000 }]
    }]
  }
}
```

Same shape maps to Codex/Cursor/Gemini/Trae/Qoder `SessionStart` (their
project-dir variable in place of `$CLAUDE_PROJECT_DIR`). NOT auto-installed —
same manual-step rule as the write gate. It consumes the memory skills you
already run (`ck`, `wiki`, ledger, `decisions.tsv`); it creates no new store.

## Stop-hook trail wiring (per tool, `--check-trail` mode)

Small work (< 8 edits) passes without a trail; complex work without a fresh
`decisions.tsv` blocks the stop (max 3 blocks, then loud give-up).

- **Antigravity** — full support. `~/.gemini/config/hooks.json`, no matcher
  (Stop ignores it). The shim translates exit codes (0→`stop`, 2→`continue`,
  other→`stop` + warn) and maps `transcriptPath`→`--transcript` explicitly
  (Antigravity uses camelCase; the checker reads snake_case):
  ```json
  {
    "entry-gate-stop": {
      "Stop": [{
        "hooks": [{ "type": "command",
                    "command": "python3 ~/.claude/scripts/entry-gate-antigravity.py --stop",
                    "timeout": 30 }]
      }]
    }
  }
  ```
- **OpenCode** — warn-only (no blocking session event exists; only
  `tool.execute.before` can throw). The plugin counts edit/write per session
  and on `session.idle` fires a macOS notification + log (>= 8 edits, once
  per session). The human — not the hook — is the enforcement layer here;
  update `plugins/entry-gate.ts` (already included) and re-copy it.
- **ZCode** — no hook API found (`cli/config.json` = `{plugins, mcp}` only,
  `v2/setting.json` has no hook keys; surveyed 2026-09-07). Prompt-level
  Entry Gate + S5/S6 only. (Side find: its MCP list already contains
  `everme` memory + `sequential-thinking` — see memory rollout notes.)

## Block log & weekly report (value proof)

Every block appends one JSONL row (`ts/kind/session/project/reason`) to
`~/.claude/homunculus/entry-gate-blocks.jsonl` (`ENTRY_GATE_BLOCKLOG` or
`--block-log` overrides; logging never blocks the gate). Kinds: `missing` /
`malformed` / `scope` / `trail`.

```bash
python3 scripts/entry-gate-report.py [--log PATH] [--days 7]
```

Use the output to decide which gates earn their keep: a kind with zero
blocks for weeks is ceremony, not enforcement — cut it.

## Honest limitations

- Checks existence + structure, not truthfulness. Garbage artifacts are caught
  downstream by S5 evidence and S6 review (defense in depth).
- Shell-heredoc/redirect file writes bypass Edit/Write interception on every
  tool above. Same class of gap as delivery-gate's documented limits; S5/S6
  cover it. (Deliberately NOT matching shell tools: gating `Bash` would trip
  on every test run and paralyze the session.)
- Tools without a public hook API (ZCode, PI): prompt-level Entry Gate
  only — probabilistic, honestly labeled, S5/S6 still apply.
- Grok and Cursor `Stop` hooks call the same `--check-review`. Grok edits are
  counted from assistant `tool_calls` named `search_replace` or `write`, not
  from tool names that merely appear in the system prompt. A session-end Stop
  whose `reason` is not `end_turn` does not block.
- Test suite: `scripts/test_entry_gate_check.py` (stdlib only, no pytest).
  Run it after any change to the checker: `python3 scripts/test_entry_gate_check.py`.
# test

## Delivery evidence v1 (2026-11-07 hardening)

PR/push checks no longer accept Markdown declarations as proof of S4–S6.
`--record-review` requires `--evidence-bundle .omc/delivery.json`; no caller-supplied
`--risk-verdict PASS`, reviewer name, keyword in a transcript, or skip environment
variable can replace the bundle. Legacy artifacts without a fingerprint or bundle
are invalid; they must be re-reviewed, not upgraded by adding keywords.

The bundle is JSON with `version: 1`, exact committed `head`, `diff_hash` (the
same merge-base diff computed by `compute_diff_hash`), `reports`, and
`attestations`. Every report/log/source reference is `{path, sha256}` relative to
the project root, resolving inside it; source references also include a valid
1-based `line`. Evidence changes invalidate the gate. Do not commit these local
process records as product code.

Required report keys:

- `ai-slop-cleaner`: `skill`, `head`, `diff_hash`, `verdict: PASS`, `mode: B`,
  `finished_at` (Unix seconds), and `checks` for duplication, dead_code,
  abstraction, boundaries, tests.
- `verification`: common identity fields, `verdict: PASS`, `started_at`,
  `finished_at`, and a nonempty `checks` array. Each check has `argv`, integer
  `exit_code: 0`, and a nonempty hashed `log`. Placeholder commands are rejected.
- `google-code-review`: common identity fields, `verdict: MERGE_READY`, and
  `checks` for design, functionality, complexity, tests, naming, comments, style,
  documentation, description.
- For NexusArchive, `production-risk-review`: common identity fields,
  `verdict: PASS`; `checks` for null, collections, concurrency, database, redis,
  mq, api, json, time, io, frontend, legacy_data, tests; `sections` for
  understanding, dependencies, fault_analysis, classification,
  business_regression, extremes, hidden_bugs, evidence, verdict,
  deployment_rollback; at least three `fault_chains` with distinct `trigger`,
  multi-step `chain` and evidence. No unresolved P0/P1/CRITICAL/HIGH finding
  (`findings[].status` must be resolved for these severities).

Each check/section/chain is `{status: PASS|NA, reason, evidence: [...]}`.
Both PASS and NA require concrete evidence and rationale; FAIL or missing cells
block. This structure checks completeness, not the truth of semantic judgments.
An independent reviewer must assess applicability, evidence and conclusions.

For each independent review, `attestations[skill]` contains `transcript_path`,
`event_id`, and `reviewer`. Native session roots are always resolved via the OS
account home (`pwd.getpwuid`), never caller `HOME`. Supported native adapters:

- **Codex** (`~/.codex/sessions` JSONL): a registered collaboration subagent's
  plaintext `agent_message` with native `collaboration` provenance (`reviewer`
  in `/root/<task_name>` form, `event_id` matching `payload.id`).
- **Antigravity** (three brain roots: `~/.gemini/antigravity/brain`,
  `~/.gemini/antigravity-cli/brain`, and
  `~/Library/Application Support/Antigravity CLI Isolated/home/.gemini/antigravity-cli/brain`):
  - `reviewer`: `subagent:<conversationId>` (the subagent's own
    `<brain_root>/<conversationId>/.system_generated/logs/transcript.jsonl` must exist).
  - `transcript_path`: the **parent (main) session's** `transcript.jsonl` that
    invoked `invoke_subagent` and received that `conversationId` — never the
    subagent's own `transcript.jsonl`.
  - `event_id`: the integer `step_index` of the parent session's `SYSTEM_MESSAGE`
    (`source: "SYSTEM"`, `type: "SYSTEM_MESSAGE"`, containing
    `sender=<conversationId>` and the exact `REVIEW_RECEIPT` line).

User messages, command strings containing skill names, arbitrary transcript
files, missing transcripts, and encrypted-only output are not accepted. Other
runtimes fail closed until a native adapter exists; do not manufacture a Codex
or Antigravity transcript for them.

The independent reviewer emits exactly one line in its result:

```text
REVIEW_RECEIPT {"skill":"google-code-review","head":"<sha>","diff_hash":"<sha256>","report_sha256":"<report digest>","cleanup_sha256":"<cleanup report digest>","verification_sha256":"<verification report digest>","verdict":"MERGE_READY"}
```

The subsequent production review emits the same fields with
`skill: production-risk-review`, `verdict: PASS`, plus `code_review_sha256`.
The gate reads those exact native result events and compares every value with
files on disk. It enforces cleanup → verification → code review → production
review ordering using report times and runtime message order/time. Reports and
attestations must describe the pushed object, not merely the checked-out branch.
Every pushed task ref is checked; the first successful ref cannot waive later
refs. Missing checker/dependency or unresolved baseline blocks delivery. The
push-ref exemption applies only to local `refs/heads/` branches, strips exactly
one leading prefix and compares the exact branch name (protected/anchor
branches with their own policy); a branch literally named `refs/heads/main`
and non-branch refs (`refs/tags/*`) are not exempt, and renaming the target ref
(pushing a task branch to a remote ref named `main`/`dev`/`release/*`/`*-init`)
does not bypass S6.

The agent may assemble evidence files, but cannot turn its own text into an
independent result event through `--record-review`. Native session storage and
the installed gate are the local runner trust boundary: this is workflow
protection, not an OS sandbox against a user/process that can rewrite hooks,
HOME, session storage or Git configuration. For protection against that actor,
require a separately controlled reviewer/CI attestation on the forge. No local
hash alone supplies that authority. Stop-hook anti-spin behavior is advisory;
it cannot authorize PR/push or substitute for the delivery evidence check.

Regression commands:

```bash
python3 scripts/test_review_evidence.py
python3 scripts/test_entry_gate_check.py
```

Recording a negative code-review result is a separate operation from authorizing
delivery. `--record-review --verdict NEEDS_FIXES|ESCALATE --evidence-bundle ...`
checks the native reviewer, exact scope, report and the input digests that reviewer
saw, and stores the failure. It does not require a later production audit or PASS
verification that has not happened. PR/push still rejects that negative verdict;
this preserves S6 → S4 repair and escalation without issuing an approval.

### Preserve existing hook chains

The sync installer only creates a missing pre-push hook, atomically and without
replacement. Existing hooks, symlinks, mode bits and Husky trampolines remain
unchanged. A preserved project is explicitly reported as not automatically taken
over: its own policy must wire the review gate. Preservation is not proof that
an unknown project's private policy already uses this evidence contract. Do not
replace a Husky `_/pre-push` shim: it delegates to the project hook and preserves
all existing rejection checks. Regression: `python3 scripts/test_hook_installation.py`.
