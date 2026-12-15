# dashline — plan

Status: built; 0.2.0 on 2026-11-08. Draft 4 (2026-11-04) was the design the build followed;
later changes are marked with their date.

Repo `~/git/claude-dashline`; plugin `dashline` (skills `/dashline:install`,
`/dashline:doctor`); Python package `dashline`.

One Claude Code statusline plugin for every account type: Free (trial), Pro,
Max, Ultra, Team, Enterprise, plus API-key and gateway sessions. It's meant to
replace the author's earlier statusline plugins, but **dashline knows nothing
about them**: no migration code, no references to their files, settings or
caches. It will be listed in the `claude-toolbox` marketplace eventually.

Facts marked **(verified)** were read from the Claude Code 2.1.318 binary or
from live calls to the endpoints on 2026-11-03.

## Decisions so far

| Topic | Decision |
|---|---|
| Runtime | Python ≥ 3.9, standard library only, no tqdm |
| Dev tooling | `uv`; `ruff` (format, lint, import sorting); `pytest`. Tests are required |
| Refresh | `statusLine.refreshInterval: 60` |
| Bars | `▆` fill in one solid ramp color + `▁` empty in theme gray, whole cells (min 1 when > 0%) (§4) |
| Which bars | **data-driven** from the usage endpoint's `limits[]`, not a plan table |
| Plan label | from the server (`plan_display_name`), e.g. "Ultra" |
| Enterprise / Team spend | a simple monthly bar; no day bar, no holiday calendar |
| Model-scoped bar (Fable) | shown while the current model is in scope (even at 0%), or whenever it has use this week (changed 11/5: subagents and other sessions spend it) |
| Pace tick | out for v1; possible later feature |
| Install path | `${CLAUDE_CONFIG_DIR:-~/.claude}/scripts/dashline/` |
| Config file | none in v1; if ever needed, `${CLAUDE_CONFIG_DIR:-~/.claude}/config/dashline/` |
| Layout | E3 (§4): line 1 session + `context` bar, line 2 plan name + plan bars, line 3 repo |
| Bar widths | plan bars share line 2's free space: 1/n each, at most 1/3 (three bars fill the row), minimum 8; `context` = plan width (line 1's room permitting; 2× until 0.1.2); overflow turns trailing plan bars into text, one at a time, on line 2; bars never change lines; never wraps (changed 11/5, was a 24/48 cap; bars moved up to line 1 until 0.1.5) |
| Separators | `·` between items, `│` between groups, both in theme gray (ascii: `/`, `\|`) |
| Directory row | option C (§5): icons + uncommitted line delta only |
| Glyphs | `--glyphs nerd\|unicode\|ascii` flag in the statusLine command, default `unicode`; no config file in v1 |
| Fast-mode glyph | 󱐋 md-lightning_bolt (U+F140B); `↯` in the unicode set |

---

## 1. What Claude Code gives us

### Statusline stdin (verified)

| Need | Field |
|---|---|
| model | `model.display_name`, `model.id` |
| effort | `effort.level`: `low` / `medium` / `high` / `xhigh` / `max` (absent when the model has no effort setting) |
| fast mode | `fast_mode` (bool; present in the input but missing from the documented schema) |
| session cost | `cost.total_cost_usd` (read from one process-wide cost ledger; Phase 0, E1, checks whether subagents are included) |
| session churn | `cost.total_lines_added` / `total_lines_removed` (Claude's Edit/Write lines) |
| context | `context_window.used_percentage`, `context_window_size`; tokens in use: `current_usage` `input_tokens` + `cache_creation_input_tokens` + `cache_read_input_tokens`, what the percent counts (not `total_input_tokens`, a session total in older versions) |
| prompt cache | `prompt_cache.{warm, caching_observed, ttl, expires_at, recache_tokens_if_cold, last_miss_cause}` |
| plan windows | `rate_limits.five_hour` / `seven_day` (subscribers) |
| gateway spend | `rate_limits.spend_limit.{used_percentage, used_usd, limit_usd, period, resets_at}` |
| session name | `session_name` (set via `/rename`) |
| agent | `agent.name` (only with `--agent`) |
| project dir | `workspace.project_dir` |
| worktree | `workspace.git_worktree`, `worktree.{name, path, branch}` |
| repo identity | `workspace.repo.{host, owner, name}` |

### Refresh (verified)

`refreshInterval` re-runs the command every N seconds **on top of** the event-driven
updates. The CLI also re-runs it 1 s after the earliest of `prompt_cache.expires_at`
and any `rate_limits.*.resets_at`. Events (debounced 300 ms) also trigger a re-run: new message, model,
effort, fast mode, permission mode, vim mode, PR status.

### Plan identity (verified)

- **Label (changed in Phase 3, 11/4):** the CLI already fetches `GET /api/oauth/profile`
  and caches it in `.claude.json` → `oauthAccount` (`planDisplayName`,
  `organizationType`, `organizationRateLimitTier`, `seatTier`, `claudeCodeTrialEndsAt`,
  `accountUuid`, `organizationUuid`, `profileFetchedAt`), refreshing it itself. So a
  render reads that one local file (under `CLAUDE_CONFIG_DIR` if set, else `~`) and
  dashline never calls the profile endpoint. `plan_display_name` is `"Ultra"` for this
  account; the CLI itself still calls the tier `default_claude_max_20x`.
- **Enterprise has no `plan_display_name`** (E6 capture): the profile gives
  `organization_type: "claude_enterprise"`, `seat_tier: "enterprise_usage_based"`,
  `rate_limit_tier: "default_claude_zero"`. When the name is missing, map
  `organizationType` (`claude_enterprise`→Enterprise, `claude_team`→Team, assumed by
  analogy until a Team capture; `claude_pro`→Pro; `claude_max`→Max, Ultra on a `20x`
  rate tier), then the credentials file's `subscriptionType` + `rateLimitTier`
  (same table).
- **Free has no capture yet** (0.2.0 review): what the profile and the usage endpoint
  give a Free account is assumed to follow the shapes above (a `plan_display_name`,
  and `limits[]` rows like Pro's). Capture one (`scripts/capture_fixtures.py`) when a
  Free login is at hand. Team/Enterprise spend counts as a monthly cap when
  `organizationType` says so, or, with no type, when the label is Team or Enterprise.
- **Trial:** `claudeCodeTrialEndsAt` (ISO) is a Claude Code trial on a Pro
  subscription (the CLI's `Trial: N days left`). While it runs the label reads
  `Pro · trial 5d` (`trial 7h` on the last day).
- **Team seats:** the profile has `seat_tier`, and the CLI treats a Team seat on the
  `max_5x` rate tier as premium. The label comes from `plan_display_name`, so we
  don't need our own mapping.
- **API mode (no plan bars, no fetch):** `CLAUDE_CODE_USE_BEDROCK` / `VERTEX` /
  `FOUNDRY` → `Bedrock` / `Vertex` / `Foundry` (the other provider flags → `API`);
  stdin `rate_limits.spend_limit` (sent only behind a gateway) → `Gateway` with a
  `month` bar; `ANTHROPIC_AUTH_TOKEN`, an `ANTHROPIC_API_KEY` the user approved
  (`customApiKeyResponses.approved` holds its last 20 chars), or no `oauthAccount` and
  no `CLAUDE_CODE_OAUTH_TOKEN` → `API`. Plan windows on stdin override all but the
  provider flags: the CLI sends them only to subscribers. In API mode they're never
  drawn, even if stdin has them (0.2.0).
- **Plan label with `CLAUDE_CODE_OAUTH_TOKEN`:** the bars are that token's account, but
  the label still comes from `.claude.json`'s stored login, which can be another
  account; nothing in the usage answer names the plan. Accepted (0.2.0 review): such a
  token is usually the user's own, and one from `claude setup-token` can't read usage.
- **Token (background fetch only, never a render):** `CLAUDE_CODE_OAUTH_TOKEN`, then
  on macOS the Keychain (`security find-generic-password -a $USER -w -s "Claude
  Code-credentials"`, with `-<sha256(CLAUDE_CONFIG_DIR)[:8]>` appended when that is
  set; account `claude-code-user` if `$USER` isn't `[A-Za-z0-9._-]+`), then
  `<config>/.credentials.json` → `claudeAiOauth.accessToken`. A token within 60 s of
  `expiresAt` counts as expired: the CLI renews it on its next request.

### Usage endpoint (verified live)

`GET /api/oauth/usage` (bearer token, `anthropic-beta: oauth-2025-04-20`).
It's undocumented, so any shape change must degrade to a hidden bar, never a crash.

- `limits[]` — the server's meters for this account: `kind` (`session`,
  `weekly_all`, `weekly_scoped`, …), `percent`, `severity`, `resets_at`,
  `scope.model.display_name`.
- `spend` — usage credits / extra usage: `used`, `limit`, `percent`,
  `enabled`, plus `extra_usage.spend_limit_reached`.
- Rows come and go: `five_hour` was `null` today on Ultra with no active window.

---

## 2. Runtime and tooling

- Python ≥ 3.9 (macOS command-line tools ship 3.9.6), standard library only. Runs on
  macOS, Linux, WSL and (since 0.2.0) Windows. Imports are lazy in
  `__main__`. Budget: 40 ms per render with a warm cache. One Windows case can add up
  to 0.5 s, after the lines are printed: breaking a dead fetch's lock while another
  render has it open for a moment (retried, or no fetch would start that round).
- No tqdm: we draw the bar ourselves (a few lines: `▆` fill and `▁` empty in
  whole cells, one color; see §4).
- Network: `urllib` in a detached background child; the render never waits on
  the network. The token stays in-process (never in argv, env or disk).
- `pyproject.toml` with dev dependencies (`ruff`, `pytest`) under uv; `uv run
  ruff format`, `uv run ruff check`, `uv run pytest`. Ruff rules: `E F W I UP B
  SIM RUF PTH`, `target-version = "py39"`.
- CI (GitHub Actions): ruff format check + lint, pytest on 3.9 / 3.12 / 3.14 ×
  ubuntu + macOS, and a check that the README preview is current. Since 0.1.8 (asked
  by the author) the tests run on 3.10 / 3.12 / 3.14: pytest and fonttools have dropped
  3.9 and are marked 3.10+ in the dev group, so Dependabot can keep raising them.
  dashline itself still supports 3.9, checked by `scripts/smoke.sh` (every module
  imports, preview, install, render, doctor) on a uv-installed 3.9 and on Apple's
  `/usr/bin/python3`. Since 0.2.0 the tests also run on Windows, with smoke runs there
  in Git Bash and, with Git hidden, in Windows PowerShell (§11).

---

## 3. Install layout

```
${CLAUDE_CONFIG_DIR:-~/.claude}/scripts/dashline/
  statusline.py          entry shim: run with -S (as installed) it appends its dir to
                         sys.path, so a stray .py there can't stand in for the
                         standard library (0.1.8); without -S it inserts the dir,
                         imports the package and takes the dir off again (0.1.7)
  dashline/              package, copied from the plugin
  VERSION
${CLAUDE_CONFIG_DIR:-~/.claude}/cache/dashline/
  usage-<tag>.json  fetch-<tag>.hold     one pair per login (0.1.7)
  fetch.lock  fetch.lock.break           shared by all logins
```

Both folders are named `dashline` (changed 11/8 by the author; until 0.2.0 they were
`scripts/statusline/` and `cache/statusline/`, a name other tools use too, so a
`fetch.lock` of theirs could pass for a dead child's). No code moves files from the old
folders: there were next to no users, and the author moved theirs by hand. The cache
stays in the config folder rather than `CLAUDE_PLUGIN_DATA`: Claude Code doesn't give
that variable to the statusLine command (only to a plugin's hooks, MCP and LSP
servers), and its path depends on the marketplace and `CLAUDE_CODE_PLUGIN_CACHE_DIR`.

Fetching (Phase 3): a render that finds this login's cache missing or ≥ 3 min old, and
no hold in force for it, takes `fetch.lock` (O_EXCL; a lock ≥ 60 s old
belongs to a dead child; only one process at a time may break it, through
`fetch.lock.break`, and a child releases only the lock it took, by nonce) and, after printing, starts a detached `python3 -I -S` child
(new session, stdio on /dev/null, no token in argv). Once it holds the lock, the child
checks the cache and hold again (another render may just have fetched), then fetches once
and writes the cache `{fetched_at, account, data}` or the hold `{until, at, reason,
failures, account, server}`. `account` is a hash of the account and org ids (of the email when they're missing,
0.2.0), so a different login never sees another's numbers. Holds: no login 10 min (a locked or denied macOS Keychain
too: the background read gives a prompt 5 s, doctor's login check a minute, 0.2.0),
expired token / 401 5 min, 403 1 h,
404 6 h; anything else backs off 1, 2, 4 … 30 min, or longer when the server's
`Retry-After` (seconds or a date) asks for it, up to a day (0.1.6, asked by the
author; since 0.1.7 it also stretches the 401/403/404 holds, and `server: true` marks a
hold the server set). Each login has its own cache and hold, named by its tag (the
`account` hash: 16 hex digits, `env-` and 16 for `CLAUDE_CODE_OAUTH_TOKEN`, or
`unknown`), so two logins in use at once don't overwrite each other's numbers or clear
each other's waits (0.1.7; before, they refetched over each other every render). Writes
remove other logins' files untouched for over a day,
and dashline's own `.tmp` leftovers older than 5 min; files whose names aren't
dashline's tags are never touched. A request gets 10 s per step and 30 s in all, DNS
included; past that the reason is "no answer within 30 s" (0.1.8). An error the request
didn't foresee reaches the child's catch-all, never a thread traceback. The child
appends the install folder to `sys.path` rather than putting it first (0.1.8). Redirects are refused, so the token only goes to `api.anthropic.com`; any
failure, even one the code didn't foresee, writes a hold. Times more than a minute
ahead of the clock (it was set back: an NTP step, a restored VM; daylight saving
doesn't move epoch time) count as unknown: the cache isn't drawn (while fetches fail
it would pass for fresh) and refetches, and a lock or hold from the future is ignored. With `CLAUDE_CODE_OAUTH_TOKEN` the `account` tag is a
salted hash of that token. Data older than a day is dropped. Files are 0600 in a 0700
`dashline/` folder (0700 when dashline creates it; a `cache/` above it that dashline
makes gets the usual mode, and a folder another tool made is left as it is, since its
files stay 0600), written atomically through a new temp file (`O_EXCL`, never one left
in its place). A usage answer's `limits` are kept and read up to 32 rows (a real one
has a handful; thousands from a broken proxy made every render take minutes). When the
fetch child can write neither the cache nor a hold (a full disk), it keeps the lock, so
the next fetch waits for it to go stale (60 s) instead of starting on every render; a
render that can't take the lock at all (a read-only folder) starts no fetch, quietly,
and doctor's cache line says why. A child killed between writing the cache and
clearing the hold leaves a hold beside fresh data (a microsecond window; the hold
expires on its own). A token an HTTP header can't carry (a stray line ending) is
reported as such, not sent.

What a render reads it reads only from plain files of a bounded size (64 MiB for
`.claude.json`, which grows with history: at 10 MB it takes most of the 40 ms budget;
1 MiB for git's own files): a project's `.claude/settings.json` or a file under
`.git/` can be a link to a pipe or `/dev/zero`, which would block the render or never
end. A relative `CLAUDE_CONFIG_DIR` is read from the current folder, as Claude Code
reads it; the fetch child then starts in that same folder, so it finds the same one.
On Windows `/cfg` (the current drive's root) counts as relative too and gets its drive
(`C:\cfg`), as Node resolves it: in the command as written, Git Bash would read it
under its own root.

Trust: a project's `.claude/settings.json` that the user trusted can set `env` for the
statusline too (`CLAUDE_CONFIG_DIR`, `HTTPS_PROXY`, `SSL_CERT_FILE`,
`CLAUDE_CODE_OAUTH_TOKEN`), redirecting where dashline reads and where its one request
goes, just as it does for Claude Code's own requests. dashline doesn't second-guess
that. Doctor reads managed settings only from the `managed-settings.json` file, not
from MDM policies or the admin console, which Claude Code also applies.

settings.json, written literally so a devcontainer mounting `~/.claude` under
another user still resolves it:

```json
"statusLine": {
  "type": "command",
  "command": "python3 -I -S \"${CLAUDE_CONFIG_DIR:-$HOME/.claude}/scripts/dashline/statusline.py\"",
  "refreshInterval": 60
}
```

The package is copied, not symlinked, because the plugin cache path changes per version. Doctor
flags a stale copy.

### Windows (0.2.0, asked by the author)

Native Windows is supported alongside macOS, Linux and WSL (WSL is Linux). Claude Code
there runs a statusLine command in Git Bash when it's installed, else in PowerShell
(Git for Windows is optional), so the entry has to read the same in both. PowerShell
has no `${VAR:-default}` and runs a quoted first word as a string, not a program; Git
Bash eats unquoted backslashes. The Windows entry is therefore a Python by bare name
and the copy's full path in forward slashes, double-quoted:

```json
"command": "py -3 -I -S \"C:/Users/pat/.claude/scripts/dashline/statusline.py\""
```

`--install` picks the name by running each of `py -3`, `python`, `python3` (first
that prints 3.9+; the Store's `python3` stub doesn't run anything) and stops with
advice if none works. The path is fixed at install time (no `CLAUDE_CONFIG_DIR`
expansion), and a path with `$` or `` ` `` (expanded inside double quotes by both
shells) is refused. An entry already dashline's keeps its command as written, as
everywhere, with one exception (11/7, the author's call): on Windows the command
earlier versions wrote (`COMMAND`, `--glyphs` aside, with any Python in place of
`python3`: `python`, `py -3`, a full path, which a Windows user had to change for it to
run) is rewritten in the Windows form, since it's Bash only. So is the Windows command
install wrote (one of the three names and the path, `--glyphs` aside) once its Python
no longer runs here (11/7, the author's call: `py` gone after a switch to the Store's
Python, say): another that runs takes its place, since nobody edited that text. Other
edits are kept; `--replace` rewrites any of them (`$`-variables, a `~/` path, a full
path to a Python that's gone) in the Windows form, glyph set kept, and doctor's
`command` line says which applies. Checked in CI: the installed command runs and prints
in both shells (`smoke.sh` in Git Bash, `smoke.ps1` in Windows PowerShell with Git
hidden), from a profile folder with a space and accented letters and for a project
named with them, and as `py -3` (PowerShell). A profile folder on a network share
(`\\server\share\…`) is untested.

Other Windows differences: home is `USERPROFILE` first (Node's `os.homedir`; HOME can
be Git Bash's own); credentials are in `.credentials.json` as on Linux; paths shown in
the statusline and in messages use `/` (both shells read it, and a `fix:` line may be
pasted into Git Bash), and messages spell out a path rather than `~/` when Git Bash's
HOME isn't USERPROFILE; the folder link is `file:///C:/…`, the drive form Windows
Terminal opens, or `file://server/share/…` for a share (`\\wsl.localhost` included,
and `\\wsl$` mapped to it);
a file another process holds open can't be replaced, renamed or removed there, so
those (settings.json, the cache, the lock, the hold a fetch clears, the install folder
swap, and `--replace`'s move of another tool's folder and its move back) are retried
for about half a second; the fetch child starts with `DETACHED_PROCESS |
CREATE_NEW_PROCESS_GROUP` (no console, not ended with Claude Code's) and runs from
the config folder, not the install folder it would pin; settings.json is written with `\n` line endings; the config
folder in a command matches in any case; a timed-out git is ended with `taskkill /T`
(no process groups; one taskkill for status and the diff beside it), and its pipe
isn't closed while a reader thread holds it; there's no file-mode check (files
take the profile folder's access); git's system config isn't read without
`GIT_CONFIG_SYSTEM`; doctor and install write UTF-8 to a pipe (Python there defaults
to the ANSI code page); doctor runs the command in the same shell Claude Code would,
found in Claude Code's order (2.1.319: `CLAUDE_CODE_GIT_BASH_PATH`; Git in Program
Files, 64- then 32-bit; the Git for Windows that git on PATH belongs to, `bin\bash.exe`
up to three folders above it, since in Git Bash git is `ucrt64\bin\git.exe`; else
PowerShell 7 from Program Files; else Windows PowerShell, with Claude Code's options;
read from Claude Code 2.1.319, whose docs name only Git Bash or PowerShell),
reads PowerShell 5.1's error records (localized, wrapped) for the program's own
message, warns when PowerShell's code page garbled the symbols, and calls the command
slow only past 2.5 s, since starting either shell takes much of 500 ms. All this is
gated by `host.WINDOWS`, so the tests run the Windows paths on Linux too. Windows
looks for a program named without a path in the current folder before PATH, and the
statusline runs in the project's folder: dashline runs git, Python and PowerShell by
the full path found on PATH alone (`host.program`; relative entries skipped too), and
taskkill from System32, so a cloned repo's own `git.exe` never runs (0.2.0).

---

## 4. Lines 1–2 — session and account (layout E3, chosen 11/4)

One subject per line:

```
Fable 5.1 · xhigh · $11.80 │ context ▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ 63%
Ultra │ 5h ▆▆▆▆▆▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ 22%  7d ▆▆▆▆▆▆▆▆▆▆▆▆▁▁▁▁▁▁▁▁▁▁▁▁ 48%  Fable ▆▆▆▆▆▆▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ 24%
󰊢 claude-dashline  󰘬 feat/cache  󱓎 rebasing 3/7  󰀦 2
```

1. **Session (placement P3, settled 11/4):**
   `model · effort fast · agent · cost │ context ▆▆▆▁▁▁ 41% 82k <cache state>`.
   The token count (dim, `82k` / `1.2M`) was added 12/15, asked by the author.
   A dot goes between model and effort (matches Claude Code's own footer); no dot
   between effort and the fast glyph. The
   cache state sits right after the context bar. It's about the prompt, and its
   changing length (`󰔟 3m`, `󰜗 cold (tools changed) 󰑐38k`) can't shift anything
   when it's at the end of the line.
2. **Account:** the plan name (dim) heads the plan's bars. Without plan bars
   (API key, gateway with no limit) this line disappears, and the plan name moves
   next to the model on line 1: `Sonnet 5.5 · medium · API · $0.57 │ context …`
   (settled 11/4).
3. **Repo:** §5.

**Separators (settled 11/4), in Claude Code's `inactive` gray for the active theme (§4a):**
`·` between text items, `│` (U+2502 box-drawing light vertical) between groups
(line 1: text │ bars; line 2: plan name │ bars), two spaces between bars. Lines
are not column-aligned with each other (rejected 11/4).

```
Opus 5.5 · high 󱐋 · $4.12 │ context ▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▆▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ 41%
Ultra │ 5h ▆▆▆▆▆▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁ 22%  7d ▆▆▆▆▆▆▆▆▆▆▆▆▁▁▁▁▁▁▁▁▁▁▁▁ 48%
󰊢 claude-dashline  󰘬 feat/cache  󰏫 +120 −45  󰜷2
```

Earlier candidates, mocked and rejected or parked: A (everything on line 1, bars wrap),
B (grouped on one line), C (bars first), D (basics line + all bars on a line),
E1 (plan name on line 1), E2 (bars stretch to fill each line).

| Element | Source | Rendering |
|---|---|---|
| model | `model.display_name` | bright |
| effort | `effort.level` | low grey · medium green · high gold · xhigh coral · max coral bold |
| fast | `fast_mode` | 󱐋 gold, hidden when off |
| agent | `agent.name` | dim `󱙺 code-reviewer`, only with `--agent` |
| cost | `cost.total_cost_usd` | `$4.12` |
| cache | `prompt_cache` | hidden while warm and not close to expiry; gold `󰔟 8m` within **10 min** of expiry on a 1h cache, **1 min** on a 5m cache (settled 11/4); coral `󰜗 cold (tools changed) 󰑐38k` when cold. Hidden when `caching_observed` is false |
| plan | `.claude.json` `oauthAccount` / credentials | dim, heads line 2; `· trial 5d` appended during a trial |

### Bars

| Bar | Line | Source | Shown when |
|---|---|---|---|
| `context` | 1 | stdin `context_window.used_percentage`, then the tokens in use from `current_usage` | after the first response |
| `5h` | 2 | `limits[kind=session]`, fallback stdin `five_hour` | the row exists |
| `7d` | 2 | `limits[kind=weekly_all]`, fallback stdin `seven_day` | the row exists |
| model-scoped (`Fable`, …) | 2 | `limits[kind=weekly_scoped, scope.model]` | current model matches the scope (even at 0%), or its percent is above 0 (11/5) |
| `month` | 2 | endpoint `spend` on Team/Enterprise caps; stdin `spend_limit` behind a gateway | the account has a monthly cap (shown at 0% too; Enterprise's `limits[]` is empty, so this is its only bar) |
| `credits` | 2 | endpoint `spend` | enabled and used > 0 |

Unknown `kind`s are rendered by their server label rather than dropped. That is
how a new meter shows up without a release. A label from the server (a kind, a
model's name) is cut to 20 columns, a blank one draws no bar, and a second row with the
same label is dropped (0.2.0: one long label pushed 5h and 7d off the row).

### Bar style (settled 11/4)

- **Fill:** `▆` (lower 3/4 block), one solid color per bar from a ramp over three
  anchors: Claude Code's `success` (green) → `warning` (gold) → `error` (coral) for the
  active theme (§4a). Flat green up to the first anchor, a continuous blend green→gold
  →coral between anchors, flat coral past the last (settled 11/4). **Anchors (option B,
  settled 11/4): flat green up to 40%, pure gold at 70%, flat coral from 90%.** Always truecolor; the CLI downsamples it when the terminal can't show it (E7).
- **Empty part:** `▁` (lower 1/8) in Claude Code's `subtle` gray for the active theme
  (replaces the earlier ANSI-8 choice, 11/4). Its shape differs
  from the fill, so the bar still reads with `NO_COLOR`.
- **Whole cells only**, rounded to the nearest cell, halves up (no partial blocks). Any value above 0% shows at least one
  filled cell, and the bar is full only at 100% (at most width − 1 cells below it); likewise
  the percent never reads `100%` before the limit (Phase 2). Height-stepped edge cells (`▁▂▃▄▅`) were tried and rejected 11/4.
- Why not full blocks: `█` fills the whole cell, so the context bar on line 1 and the
  plan bars on line 2 touched and blended. The 3/4 block leaves a gap above each bar.
- Rejected on the way: heavy line `━`, braille, parallelograms/squares (look varies by font),
  `░` shades (full height), any track gray derived from the user's background.

### Rules

- **Widths, no wrapping (settled 11/4; widths changed 11/5 by the author).** Plan bars
  share one width, so they stay comparable side by side. The width scales with the row: line 2's **free space**
  is its width less everything but bar cells (plan name, each bar's label, percent and
  countdown, gaps, the age tag), and each bar gets **1/n of it, at most 1/3**, where n
  counts the bars on line 2. So three bars
  fill the row, two leave its last third empty, four or more share it. Minimum 8, no
  fixed cap. The `context` bar is **the plan-bar width** (minimum 8; changed 11/5 by
  the author from 2×, so all bars scale together),
  limited by the room left on line 1 (e.g. a cold-cache message can shrink it). With
  no plan bars, it sizes as if line 2 existed: at most a third of an empty line 2.
  (Until 0.1.1: plan bars capped at 24, context at 48.)
  **Line 1 is the session, line 2 the plan: bars never change lines** (changed 11/5
  by the author; until 0.1.5 trailing plan bars moved up to line 1, which squeezed the
  context bar and blurred the two lines). Each line fits on its own:
  1. Line 2: if every plan bar fits at ≥ 8, use the largest width that fits.
     Otherwise the last bar drawn turns into `label NN%` (text only), then the one
     before it, until the rest fit at ≥ 8 (`credits` first, since it's last). If
     none do, every plan bar is text.
  2. Line 1: `context` keeps the plan-bar width while line 1 gives up detail in the
     drop order below; only with all of it gone does the bar shrink, down to 8, and
     then turn into `context NN%`. So a wider terminal never shows a narrower bar
     (changed 11/5 by the author for 0.1.6; until then the first drop step that left 8
     cells won, so a cold cache gave 13 cells at 81 columns, 8 at 82, 13 again at 87),
     but for the plan-bar quirk below, which `context` follows: with four plan bars it
     can be 8 cells at 97 columns and 10 at 96.
     When line 2 has plan bars but they're all text, `context` is 8 cells. A model name
     longer than 16 columns (a Bedrock ARN, say) is cut with `…`, down to 16, so cost
     and context stay on the line (0.1.6, asked by the author).
  3. Extremely narrow (line 2's text still doesn't fit): drop reset countdowns, then
     cut the line short with `…`. Line 1 is cut short once its context is text.
  Bars resizing when line-1 text changes (e.g. the cache warning) is fine
  (settled 11/3). Known quirk, accepted 11/4: turning a bar into text can make the
  others *wider* at a narrower terminal (e.g. with four bars, once `credits` is text
  the three bars left get a third of the free space each instead of a quarter). Below
  three bars the 1/3 cap holds, so each further bar turned into text frees only its
  cells: with four bars (Ultra, no countdowns) all are drawn from 86 columns, three
  from 77, then two, one and none within the next three columns.
- Terminal width = `COLUMNS` minus the TUI frame reserve: **4** in 2.1.318 (E5:
  2-col indent + 2 at the right; a line of exactly `COLUMNS − 4` fits, one more is
  cut with `…`). `COLUMNS` is passed to the command as the full terminal width.
- **Reset countdown** `(1h40m)` after a bar at ≥ **70%**, the gold anchor, so color and
  countdown change together (settled 11/4). "At 70%" is the percent as shown: 69.6
  reads `70%` and has its countdown (0.2.0).
- **Limit reached:** a bar at 100% is simply full, in coral, with its countdown:
  `5h ▆▆▆▆▆▆ 100% (1h12m)` (changed 11/5 by the author; until 0.1.1 a blocked window
  showed `limit · resets 2h10m` with no cells). A full bar is the clearest signal, and
  the bar no longer turns into text of another width. (`100%` is still a column wider
  than `99%`, as `10%` is than `9%`, so the shared width can shift by a cell then,
  like when a countdown appears; accepted 11/5.) Whether credits carry you past a full
  window isn't drawn separately: the `credits` bar beside it shows that.
- **Stale data:** usage cache > 5 min old (fetch failing) → dim `·12m` after
  the last bar on line 2 (settled 11/4; ascii `~12m`).
- **Both sources (Phase 3):** `5h` / `7d` come from the endpoint and from stdin. stdin
  arrives with every API response, so it is often fresher: for the same window
  (`resets_at` within 60 s) the higher percent wins, otherwise the later window. A
  cached row, or a stdin window, whose `resets_at` has passed reads 0% (stdin since
  0.1.6: Claude Code resends the last response's window while you're idle).
- Absurd numbers stay short (0.1.7): percents stop at 999%, countdowns (and, since
  0.1.8, the trial's days left) at 999 days,
  token counts at 999.0M and cost at $99999.99; a negative cost or token count reads as
  missing.
- Past 100% (credits, gateway spend): the bar stays full and the percent keeps counting.

### Narrow terminals

Line 1 drop order: agent → the context token count → cache text (glyph stays) → the end of a long model name
(down to 16 columns) → the context bar's cells, down to 8 → the bar (it turns into
text, and the dropped detail comes back if it fits beside the text). Effort, cost and
context never drop; only an extremely narrow line is cut short. Bars follow the overflow rule
above. They never wrap to a fourth line.

---

## 4a. Colors: Claude Code's theme (settled 11/4)

Every color in dashline comes from the Claude Code theme the user picked, so the
statusline matches the rest of the UI. No dashline-specific palette.

**Which theme (E8, read from the 2.1.318 binary):** the stdin JSON carries no theme, so
dashline resolves it the way the CLI does:

1. The `theme` key in the settings files, highest priority first: managed/policy →
   `<project>/.claude/settings.local.json` → `<project>/.claude/settings.json` →
   `${CLAUDE_CONFIG_DIR:-~/.claude}/settings.json`. `/config` writes to user settings.
   (Flag settings from `--settings` can't be seen from the statusline; ignore them.)
2. Legacy: the `theme` key in `~/.claude.json` (older installs), if not `dark`.
3. Default `dark`.

Values: `auto`, `dark`, `light`, `dark-daltonized`, `light-daltonized`, `dark-ansi`,
`light-ansi`, or `custom:<slug>`.

- **`auto`:** the CLI asks the terminal for its background (OSC 11, luminance > 0.5 →
  light), then `COLORFGBG` (last field ≤ 6 or 8 → dark), then `dark`. A statusline has
  no tty to ask, so dashline uses `COLORFGBG`, else `dark`. Known gap: `auto` on a
  light terminal that doesn't set `COLORFGBG` renders with the dark palette; doctor says so.
- **Custom themes:** `custom:<slug>` → `${CLAUDE_CONFIG_DIR:-~/.claude}/themes/<slug>.json`
  `{ "name", "base", "overrides": { token: color } }`. `base` is a built-in name (default
  `dark`); `overrides` replace individual tokens (unknown tokens ignored; values like
  `rgb(r,g,b)` or `ansi:red`). Plugin-shipped themes can't be located from outside the
  CLI → use the `dark` base.

**Values:** the built-in themes' token values are embedded in `colors.py`,
generated at dev time by `scripts/sync_theme.py`, which extracts them from the installed
Claude Code binary and records the CLI version. Re-run it when the CLI changes
its palette (the earlier gold/coral values had already drifted). The `-ansi` themes map
to ANSI named colors (`ansi:green` → SGR 32, etc.), so the terminal's own palette shows through.

**How the CLI treats our escapes (E7):** truecolor, 256-color, named colors, bold, dim and
background colors all pass through unchanged; nothing is dimmed. Two things to know:

- Text with no color of its own is drawn in `inactive` gray (the CLI re-applies it after
  every `ESC[0m`), so anything meant to be `text` white must set it explicitly.
- Without `COLORTERM=truecolor` (and always in Apple Terminal) the CLI downsamples our
  truecolor to the nearest 256-color index itself. dashline always emits truecolor.

**Mapping (settled 11/4):**

| dashline element | Claude Code token | dark value |
|---|---|---|
| model name, cost, project/branch names | `text` (model bold) | `#FFFFFF` |
| effort low / medium / high / xhigh / max | `inactive` / `success` / `warning` / `error` / `error` bold | |
| fast bolt | `fastMode` | `#FF7814` |
| bar ramp anchors | `success` → `warning` → `error` | `#4EBA65` → `#FFC107` → `#FF6B80` |
| bar empty part | `subtle` | `#505050` |
| bar labels and percents | `text` (Phase 2) | |
| separators, plan name, agent, countdowns, stale tag, upstream gone, cwd drift | `inactive` | `#999999` |
| cache expiring, uncommitted/untracked/ahead/behind/never-pushed icons, detached | `warning` | |
| cache cold, operations, conflicts, diverged | `error` | |
| `+lines` / `−lines` | `success` / `error` | |

---

## 5. Line 3 — directory row (option C, chosen 11/3)

Goal: the project dir and useful git state, readable at a glance. The draft-2
row had too many numbers. Rules:

- **Icons carry state; numbers appear only where they help.** The only line
  counts are the uncommitted delta. Ahead/behind and conflicts are small counts on
  their icons.
- **Hide what's normal.** A clean, pushed branch shows the folder and branch only.
- **Color = severity:** normal = identity, gold = something to do, coral =
  trouble, dim = background info.
- **Words only for rare, must-see states** (`rebasing 3/7`, `merging`).
- Dropped as redundant or noisy: lines vs default branch, session line churn
  (in a Claude session it mostly duplicates the uncommitted delta), the parent
  path of a repo.

| Situation | Row |
|---|---|
| clean, on main | `󰊢 claude-dashline  󰘬 main` |
| uncommitted | `󰊢 claude-dashline  󰘬 feat/cache  󰏫 +120 −45` |
| + untracked files | `… 󰏫 +120 −45 󰝒` (untracked = icon only, files are never read) |
| only untracked | `… 󰘬 feat/cache  󰝒` |
| unpushed commits | `… 󰘬 feat/cache  󰜷2` |
| behind (as of last fetch) | `… 󰘬 main  󰜮3` |
| diverged | `… 󰜷2 󰜮1` in coral |
| never pushed | `… 󰏫 +30 −2  󰭾` |
| remote branch deleted (PR merged) | `… 󰘬 feat/cache  󱓌` dim |
| detached | `󰊢 claude-dashline  󰜘 a1b2c3d` gold; on a tag `󰓹 v0.1.0` |
| operation in progress | coral: `󱓎 rebasing 3/7`, `󰘭 merging`, `󱁂 cherry-picking`, `󰕌 reverting`, `󰓾 bisecting`, `󰇯 applying patches` |
| conflicts | coral `󰀦 2` (always with a space) |
| linked worktree | `󰊢 claude-dashline 󰙅 wt-cache  󰘬 feat/cache  󰏫 +12` |
| project dir below repo root | `󰊢 monorepo/services/api` (repo name bright, subpath normal) |
| cwd ≠ project dir | `󰊢 claude-dashline  󰘍 tests/fixtures  󰘬 main` dim; path relative to the project when inside it, `~`-collapsed when outside (`󰘍 ~/scratch/repro`, `..` resolved) |
| not a git repo | `󰝰 ~/Documents/notes` |
| a bare repo (`foo.git`) | shown as a plain folder, like a non-repo: it has no work tree to count changes in |

Details:

- A zero side is hidden (`+12`, not `+12 −0`). `+` green, `−` coral, pencil gold.
- Narrow terminals: line counts drop first (the pencil stays), then the cwd drift
  (Phase 4), then the branch (or tag) shortens with `…` (down to 4 characters), then
  the worktree name goes, then the subpath shrinks to `/…/last` and then goes; each
  step gives the branch back the room it frees (0.1.6). Then the row is cut short.
  Operation, conflicts and sync never drop.
- Built in Phase 4 (11/4): never pushed (`local`) shows only when the repo has a remote;
  during a rebase the row shows the branch being rebased (from `rebase-merge/head-name`),
  not the detached commit; conflict markers count in the uncommitted lines; a repo with
  no commits yet diffs the index against the empty tree. git gets 1 s in total; past
  that, or with no git installed, the row shows the project alone.
- Hardened 0.1.6: git runs in its own process group, killed at the timeout along with
  any hook it started; with `-c core.fsmonitor=` (off on every git; 0.1.6 used `false`,
  which git 2.16–2.35 ran as a hook program) and `--ignore-submodules=dirty`;
  without the inherited variables that point it at another repo or index (`GIT_DIR`,
  `GIT_INDEX_FILE`, …; `GIT_CONFIG*` are the user's and stay). The project is found by
  its real path, so a symlink works and shows no false drift. Mid-rebase, the branch's
  configured upstream decides "never pushed". An interrupted cherry-pick or revert
  sequence (`sequencer/todo`) shows. Displayed names have control characters replaced,
  and a link is attached only to a printable-ASCII URL. Not prevented: filters a
  repo's own config sets (`filter.<x>.clean`) run when `git status` reads a changed
  file, as they would for any git command there, within the 1 s limit.
- 0.1.7: a rebase of a detached commit shows no `local` (there's no branch to push).
  The repo search stops at `GIT_CEILING_DIRECTORIES` as git's does, and
  `GIT_CONFIG_NOSYSTEM` is read as git's boolean. In a reftable repo (git 2.45+) the
  default branch and a gone upstream come from one extra git call, made only there.
- 0.1.8: the repo is found as git finds it. A `.git` folder without `HEAD`, `objects`
  and `refs` (an emptied clone) is passed over; a `.git` file pointing at no repo ends
  the search; the walk stops at a mount point unless `GIT_DISCOVERY_ACROSS_FILESYSTEM`
  is set. Git booleans and numbers in the environment are read as git reads them
  (`0x0` is false), and odd values never raise.
- Nerd glyphs (all Material Design `md-`, codepoints checked against
  `glyphnames.json`):

  | Slot | Glyph | Status |
  |---|---|---|
  | git project | 󰊢 md-git F02A2 | chosen (more recognizable than md-source_repository) |
  | plain directory | 󰝰 md-folder_open F0770 | chosen |
  | branch / commit / tag | 󰘬 F062C / 󰜘 F0718 / 󰓹 F04F9 | chosen |
  | ahead / behind | 󰜷 F0737 / 󰜮 F072E | chosen |
  | uncommitted | 󰏫 md-pencil F03EB | chosen |
  | untracked | 󰝒 md-file_plus F0752 | chosen |
  | never pushed | 󰭾 md-cloud_upload_outline F0B7E | chosen |
  | upstream gone | 󱓌 md-source_branch_remove F14CC | chosen |
  | cwd drift | 󰘍 md-subdirectory_arrow_right F060D | chosen |
  | worktree | 󰙅 md-file_tree F0645, replaces the `›`: `󰊢 claude-dashline 󰙅 wt-cache` | chosen |
  | rebasing | 󱓎 md-source_branch_sync F14CE | chosen |
  | merging | 󰘭 md-source_merge F062D | chosen |
  | cherry-picking | 󱁂 md-fruit_cherries F1042 | chosen |
  | reverting | 󰕌 md-undo F054C | chosen |
  | bisecting | 󰓾 md-target F04FE | chosen |
  | applying patches (`git am`) | 󰇯 md-email_open F01EF | chosen (git am applies patches from a mailbox) |
  | conflicts | 󰀦 md-alert F0026, **space before the count** (`󰀦 2`) | chosen |

  Count spacing: conflicts spaced (`󰀦 2`); ahead/behind tight (`󰜷2 󰜮1`).


### Cost

- `git status --porcelain=v2 --branch -z` gives the branch, oid, upstream,
  ahead/behind, per-file states, untracked files and conflicts in one call.
- `git diff --numstat HEAD` runs alongside status, not after it, so the row costs one
  round trip; its output is used only when status shows tracked changes.
- Operation state is read from `.git` files (`rebase-merge/`, `MERGE_HEAD`, …).
  The tag lookup runs only when detached.
- All with `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0`, so a render never takes
  `index.lock`. That needs git 2.15; older git rejects the flag and the row shows the
  folder alone (0.1.8, asked by the author; 0.1.7 dropped the flag, which let git
  2.11–2.14 lock the index under a running `git commit`). Doctor wants 2.15. Budget:
  20 ms on a mid-size repo.

**OSC 8 hyperlinks pass through (E3).** The CLI re-emits them with its own `id=` and a BEL
terminator, colors intact, `file://` links included (checked 11/4).

**Links (chosen 11/4: branch and folder):** the project name (or plain folder) links to
`file://<hostname><project dir>`, or under WSL (`WSL_DISTRO_NAME` set)
`file://wsl.localhost/<distro><project dir>` (0.1.10, asked by the author): Windows
Terminal opens a `file://` link only to a drive path or WSL's share, so the Linux
hostname form did nothing there. The branch links to GitHub when it has a live upstream
on a GitHub remote: `github.com`, any `<name>.github.com` (`www`, `ssh.github.com`), an
SSH alias `github-<name>` or `github.com-<name>` with no dot after the dash (all linking
to github.com), `github.<domain>` (Enterprise Server) or `<name>.ghe.com` (Enterprise
Cloud). Aliases and `ghe.com` came in 0.1.7, asked by the author; since 0.1.8 an scp
remote needs no `user@` (`github-work:o/r`), and a wiki clone (`*.wiki`) gets no link.
`~/.ssh/config` isn't read. The link is `…/compare/<default>...<branch>`, or
`…/tree/<branch>` when it is the default branch (from `refs/remotes/<remote>/HEAD`) or
the default is unknown. Unpushed branches, other hosts, tags and detached commits get no
link. A remote written with a `url.<base>.insteadOf` shorthand (`gh:owner/repo`) is
expanded as git does, longest prefix first, from the repo, global and system config
(0.1.6; read only when there is a branch to link, and `[include]` isn't followed). Known limit: over SSH or in a devcontainer the folder link names the remote machine.

---

## 6. Other additions (beyond the original list)

Already folded in above:

- **Plan label from the server**: picks up renames like Max 20x → Ultra without a release.
- **Trial countdown.**
- **Agent name** (`claude --agent X` / `agent` setting runs the main session as a custom agent); self-hiding.
- **"Limit reached" state**: dropped 11/5 in favor of a plain full bar (§4).
- **Stale-data age tag**: a failing fetch otherwise looks like zero usage change.
- **Cold-cache cause**: `󰜗 cold (tools changed) 󰑐38k`, from
  `last_miss_cause`. It tells you *why* the next turn costs more.

Considered and left out: session name (`/rename` already sets the terminal title), output style, thinking toggle, vim mode (the CLI shows
it), permission mode (the CLI shows it), session duration, clock.

---

## 7. Glyphs

Three sets, picked with `--glyphs nerd|unicode|ascii` in the statusLine command. All
of them live in one table in `glyphs.py`. Color is independent of the set: `NO_COLOR` turns
color off in any set, and every set still reads without color, since fill and empty
bar characters have different shapes.

Widths are counted in terminal columns (0.1.6, asked by the author): East Asian Wide
and Fullwidth characters (CJK, most emoji) count 2, combining marks and format
characters 0, everything else 1, including the ambiguous-width ones below and Nerd
icons. A character followed by VS16 (U+FE0F, emoji presentation, as in ❤️) counts 2,
and cutting text never splits the pair (0.1.7); a ZWJ sequence counts each emoji, and a
skin-tone modifier counts 2 as well, which errs wide. A soft hyphen counts 1: most
terminals draw it. A displayed name is cut to 4096 characters before it's measured
(0.2.0: measuring a huge one is what costs). A flag (two regional indicators) counts 2 and is never split, and Hangul
vowel and final jamo count 0, so a decomposed (NFD) Korean name measures like the
composed one (0.1.8). ASCII text skips the lookup, so a normal render costs nothing extra. Before
0.1.6 a CJK branch or model name overflowed its line. stdin is read as UTF-8 whatever
the locale, bad bytes becoming U+FFFD (0.1.7); a byte-order mark is ignored and a
closed stdin prints nothing (0.1.8).

Rules for the unicode set: nothing emoji-capable (⚠ ❄ ☁ ⚡ ✖ ✔ ✏ can render two
columns wide) and nothing Nerd Font. The block, box, dot and ellipsis characters `▆ ▁ │ · …`
are "ambiguous width" in Unicode. They're drawn 1 column almost everywhere, and a CJK
terminal set to draw ambiguous characters wide should use `ascii`.

Settled 11/4. Ascii items use ` / `, groups use ` | `:

| Slot | nerd | unicode | ascii |
|---|---|---|---|
| fast mode | 󱐋 | `↯` (the CLI's own) | `fast` |
| cache expiring | `󰔟 3m` | `⧗ 3m` | `cache 3m` |
| cache cold | `󰜗 cold (cause)` | `cache cold (cause)` | `cache cold (cause)` |
| re-cache marker | `󰑐38k` | `↻38k` | `recache 38k` |
| agent | `󱙺 name` | `@name` | `@name` |
| separator, items | ` · ` | ` · ` | ` / ` |
| separator, groups | ` │ ` | ` │ ` | ` \| ` |
| bar fill / empty | `▆` / `▁` | `▆` / `▁` | `#` / `-` |
| git project | `󰊢 name` | `name` | `name` |
| plain directory | `󰝰 path` | `path` | `path` |
| worktree | `name 󰙅 wt` | `name ⑂ wt` | `name [wt]` |
| branch | `󰘬 main` | `⎇ main` | `(main)` |
| detached | `󰜘 a1b2c3d` | `#a1b2c3d` | `(#a1b2c3d)` |
| tag | `󰓹 v0.1.0` | `tag:v0.1.0` | `(tag:v0.1.0)` |
| uncommitted | `󰏫 +120 −45` | `✎ +120 −45` | `* +120 -45` |
| untracked | 󰝒 | `?` | `?` |
| ahead / behind | `󰜷2 󰜮1` | `⇡2 ⇣1` | `>2 <1` (git's own `__git_ps1` symbols) |
| never pushed | 󰭾 | `local` | `local` |
| upstream gone | 󱓌 | `gone` | `gone` |
| operations | per-op icon + word | word only | word only |
| conflicts | `󰀦 2` | `✗ 2` | `! 2` |
| cwd drift | `󰘍 dir` | `↳ dir` | `./dir` inside the project, `~/path` outside it |
| truncation | `…` | `…` | `...` |
| minus sign | `−` | `−` | `-` |

Nerd codepoints are listed in §5 (directory row) and below (line 1). **Default set: `unicode`**
(most people have no Nerd Font), for an install that doesn't go through the skill. The
install skill recommends `nerd` (changed 11/6 by the author for 0.1.10: the best
experience, and the font guess misses fonts on the Windows side of WSL) and helps people
get there (§9).

| Line-1 slot | Nerd glyph |
|---|---|
| fast mode | 󱐋 md-lightning_bolt F140B |
| cache expiring | 󰔟 md-timer_sand F051F |
| cache cold | 󰜗 md-snowflake F0717 |
| re-cache marker | 󰑐 md-refresh F0450 |
| agent | 󱙺 md-robot_outline F167A |
| model, effort, plan, cost | no icons (they describe themselves; icons only flag state) |

Bar labels stay text: `context`, `5h`, `7d`, model name (`Fable`), `credits`, `month`.

Notes:

- Ghostty bundles Nerd Font symbols, so `nerd` works here without installing a
  font. Windows Terminal on the work laptop needs a Nerd Font installed.
- Material Design glyphs live in plane 15 (U+F0000+). E4 checks that Claude Code
  measures them as 1 column, as the terminal draws them.

---

## 8. Configuration (settled 11/3)

What would actually need configuring:

1. **Glyph set:** a terminal can't be probed for its font, so this has to be set
   per machine.
2. Hiding elements: nice-to-have.
3. Thresholds (countdown 70%, cache warnings): fine as constants.

**No config file in v1.** The glyph set is a flag in the
`statusLine.command` (`… statusline.py --glyphs nerd`) that the install skill
writes. If hiding elements ever earns its keep, a file goes in
`~/.claude/config/dashline/`.

---

## 9. CLI, skills, plugin

`statusline.py` modes: *(stdin)* render · `--doctor [--fetch-now]` ·
`--install [--replace] [--downgrade]` · `--preview [SCENARIO]` · `--glyphs SET` ·
`--version` · `--help`. `COLUMNS` counts only as plain digits, capped at 1000, in
render and preview alike; more than 4 significant digits reads as 1000 without parsing
(0.1.8). In a render `0` (or none) means 80; `--preview` without one uses the
terminal's width, 100 when there's no terminal.

- `--doctor`: one line per check (`ok` / `warn` / `fail` / `info`, a `fix:` line under
  problems), exit 1 on any `fail`. Checks: python, install (installed copy vs the
  running one, by file hash), settings (the winning `statusLine` across managed /
  project-local / project / user, `disableAllHooks` as the first file by precedence
  that sets it, `refreshInterval`; a fix names the file to edit when it isn't the
  user's), login (mode,
  label, token source and expiry, never the token), usage (one foreground fetch via
  the same `refresh` the child runs, so it also renews the cache or sets the hold),
  cache (writable, dashline's files 0600 (0.1.1: not the folder), last fetch, lock), command (runs the settings command through
  `sh -c` on a sample session and times it), git (≥ 2.15 since 0.1.8), theme, font (Nerd Font
  guess). Phase 6: no profile endpoint any more (§1), and a lock or hold can't wedge
  (a lock expires after 60 s; doctor's fetch replaces the hold), so there is nothing
  to clear by hand. Since 0.1.7 (asked by the author): while a hold the server asked
  for (`Retry-After`) is in force, doctor doesn't fetch; its usage line warns "the
  server asked to wait until …" and names `--fetch-now`, which fetches anyway. The
  skill asks the user before using it. A locked or denied macOS Keychain is reported
  as such, not as no login. A command naming an unknown glyph set gets a `settings`
  warning, and a failing command shows its `dashline:` error line (from stdout when
  stderr was sent away, 0.1.8). Since 0.1.8 (asked by the author) doctor takes the
  shared fetch lock, waiting up to 5 s; while a background fetch holds it, the usage
  line is `info … a fetch is running in the background`, and `--fetch-now` waits for it
  too. A server-asked wait after a 401/403 (or another reason only the user can fix)
  gives that fix, e.g. `/login`, instead of `--fetch-now`.
- `--install [--glyphs SET] [--replace] [--downgrade]` (Phase 6, so the skill never edits JSON by
  hand): copies `statusline.py` + `dashline/*.py` + `VERSION` into a sibling folder and
  swaps it in; writes the user `statusLine` through a symlinked settings.json to the
  real file, keeping its mode and key order. Keeps the installed glyph set unless
  `--glyphs` is given, and a dashline entry's own fields (`padding`,
  `refreshInterval`). A statusLine that isn't dashline's is left alone: exit 3 with the
  entry printed, and `--replace` overwrites it. Notes a project statusLine that wins.
  Since 0.1.6: an entry is dashline's when its command runs the config dir's
  `scripts/dashline/statusline.py` and that folder holds the `dashline` package (or
  nothing). Install checks the settings entry, the folder, and that settings.json is
  writable before writing anything, so exit 3 changes nothing; `--replace` moves
  another tool's folder to `dashline.backup`. dashline's own entry keeps its command
  as written (e.g. a full path to Python); only `--glyphs` changes. A failed swap puts
  the old copy back; folders left by an interrupted install are removed, or renamed
  `dashline.kept` (named in a `note:`) when they hold the user's files, also when a
  later install got the same pid. A BOM in
  settings.json is kept. An installed copy newer than this one is left alone: exit 4,
  and the skill asks (updating the plugin is the recommended answer) before
  `--downgrade` installs the older copy (0.1.6, asked by the author).
  0.1.7:
  - the settings folder must be writable too, checked before anything is written;
  - a failed `--replace` moves the other tool's files back;
  - the temp settings file is 0600 until it takes the old file's mode;
  - in a hand-edited command, `--glyphs` goes right after the script path, so a shell
    tail (`|| …`) keeps working;
  - updates keep files the user added at the top of `scripts/dashline/` (not inside
    `dashline/`);
  - a folder holding only `.DS_Store`, `Thumbs.db` or `desktop.ini` counts as empty;
  - the swap is two renames, so a render starting between them draws nothing once.

  0.1.8:
  - `--glyphs` is rewritten only where Python runs `statusline.py` directly (shell
    words are parsed; a `[ -f … ]` guard is fine). In a command like `bash -lc '…'` or
    one using `$(…)`, an asked-for glyph change exits 1 with the edit to make by hand,
    and nothing is written; an update leaves such a command alone. A `--glyphs` after
    the command ends (`|| echo …`) isn't dashline's and stays;
  - the new settings text is built during the checks; a lone-surrogate escape makes
    it write non-ASCII as escapes; deeply nested settings are unreadable JSON (exit 1);
  - rollback (`put_back`, the swap, the user's files) runs on any failure, Ctrl-C
    included;
  - the user's files are moved, not copied, into the new folder; one that can't move
    stays in `scripts/dashline.kept`, named in a `note:` line;
  - a symlinked `scripts/dashline` stays a link: the copy is built beside its target.

  Skills: doctor runs at most twice per request (once, plus once after fixes). The
  no-ask `--install` fix applies only when the `settings` line is ok and names the
  user settings.json (since 0.1.8; a project's or managed entry being ok isn't
  enough), because otherwise it would turn on a statusline the user may have removed.
  An unknown glyph set goes through the glyph step, never a reset to unicode: a plain
  `--install` keeps it as written and says so in a `note:` (0.2.0).

  0.2.0 also:
  - settings.json is read again just before it's written, and the entry goes into what's
    there then (Claude Code may have written it meanwhile); if its statusLine changed,
    install exits 1 and leaves it;
  - an entry in a project's or managed settings is dashline's only when its whole
    command is Python running `statusline.py` (no `;`, `&&`, `||`): a repo's settings
    that merely name the path aren't, and doctor doesn't run them;
  - doctor strips control characters from every line (settings and a command's stderr
    are quoted in them), and compares versions before files (a newer release can ship
    the same code).
- `--glyphs all` (preview only) prints each set in turn, for comparing them.
- `--preview [SCENARIO|all]`: built-in scenarios with fake data at a fixed clock:
  `pro-trial`, `pro`, `ultra-fable`, `team`, `enterprise`, `api`, `limit`, `rebase`,
  `narrow` (80 columns: `credits` turns into text), `tiny` (64 columns: text-only plan
  bars). Uses
  the active theme and `NO_COLOR`; reads no account, network or git. The README SVG
  and the install skill both use it. (Phase 5: `free-trial` became `pro-trial`, since
  the trial is a Pro trial; `limit` and `tiny` added.)

Skills (model-invocable, so a plain-language request like "fix my statusline" triggers them):

- `install`: check python ≥ 3.9 (macOS: Homebrew first, else command-line tools), copy the
  package, write the settings entry, run `--doctor`. Glyph setup:
  1. **Guess:** Ghostty and WezTerm bundle Nerd Font symbols (`$TERM_PROGRAM`);
     otherwise look for an installed Nerd Font (`fc-list` on Linux, font dirs on macOS;
     under WSL and on Windows, Windows' system and per-user font folders, since the
     terminal is a Windows program; 0.1.10). Kitty and others: verify before claiming.
     The guess shapes what the skill says about `nerd`, not which set it recommends.
  2. **Ask** (changed 11/6 by the author for 0.1.9; until then the skill had the user
     run `--preview --glyphs all` and pick): offer the three sets in words, with `nerd`
     as the recommendation (since 0.1.10; until then the guess picked it), install the pick, and say what to look for in the
     live statusline (nerd: the git or folder icon on line 3; every icon is from one
     font, so that one decides). The live statusline is the real test, since a font
     can be installed but not selected. The side-by-side preview stays as a "compare
     them first" option. Asked on a first install or when the user brings it up; a
     plain update keeps the set.
  3. **Suggest, don't install** (settled 11/4) when nerd doesn't render: print a short note
     on what a Nerd Font adds, a link to the Symbols Nerd Font ("Symbols Only"), and the
     one-line install for the OS (Linux: `~/.local/share/fonts` + `fc-cache`; macOS:
     `brew install --cask font-symbols-only-nerd-font`; Windows, WSL included: Cascadia
     Code NF on Windows, from Cascadia's releases, picked as the face (author's choice,
     11/6; its NF build carries all 25 nerd-set icons, checked on 2407.24). Given right
     away when `nerd` is picked and no Nerd Font was found. Doctor counts Cascadia
     `*NF*` files and ` NF` families as Nerd Fonts. The skill never installs fonts or edits terminal config.
  4. Re-running `install` after setting up a font can switch to `--glyphs nerd`.
  Default without any of this: `unicode`. If settings.json already has a `statusLine`
  entry, show it and ask before replacing it.
- `doctor`: run `--doctor`, explain each line, and fix what's safe. A stale install is
  re-copied without asking; re-pointing settings at dashline and tightening a cache
  file's mode happen only after the user says yes. Locks and holds clear themselves
  (above), so there is nothing to clear by hand.


---

## 10. README preview

`scripts/preview.py`: `--preview` per scenario → ANSI → SVG. Starts from the
author's earlier ANSI→SVG renderer approach (bar cells as rects, text runs pinned with
`textLength`), free to change. **The preview shows the `nerd` set** (settled 11/4),
so the SVG embeds a subset of Symbols Nerd Font (MIT; keep its license notice) for
just the glyphs used. Output `docs/preview.svg`. CI fails if regenerating it changes
anything. Check by eye with headless Chrome `--screenshot`.

---

## 11. Repo layout

```
.claude-plugin/plugin.json
skills/install/SKILL.md
skills/doctor/SKILL.md
src/dashline/
  __init__.py  __main__.py
  stdin.py      Claude Code JSON → dataclass
  account.py    auth mode, plan label (.claude.json), token (file + macOS Keychain)
  usage.py      usage fetch, cache, lock, hold, background refresh
  bars.py       bar cells, ramp color, countdown
  layout.py     lines 1–2: widths, text-only fallback, drop order
  repo.py       directory row
  glyphs.py     nerd / unicode / ascii
  theme.py      which Claude Code theme is active; tokens → SGR
  colors.py     theme tokens, generated by scripts/sync_theme.py
  text.py       outside text made safe to print (control characters → `?`), widths
  host.py       what differs on Windows (host.WINDOWS), retries for held files
  doctor.py  install.py  preview.py
statusline.py   entry shim (what gets copied)
scripts/preview.py  scripts/sync_theme.py  scripts/capture_fixtures.py  scripts/assets/
scripts/smoke.sh  scripts/smoke.ps1   the shipped files run as Claude Code runs them
tests/  fixtures/{stdin,usage,profile}/*.json  fixtures/README.md
.github/workflows/ci.yml  .github/dependabot.yml
docs/PLAN.md  docs/preview.svg  docs/plans.svg
pyproject.toml  README.md  CHANGELOG.md  LICENSE (MIT)  CLAUDE.md
```

Tests: pure functions take `now` and `columns` as arguments (no libfaketime); git
tests build throwaway repos in `tmp_path`; fetch tests hit a local
`http.server`; golden tests compare full rendered lines per scenario; one
fixture set per plan (the old plan→bar table becomes these expectations). No test reaches a real
endpoint: every subprocess a test starts gets a dead-port `HTTPS_PROXY`, and an autouse
check fails any test that starts one without it (0.1.6). Since 0.1.7 the tests also
clear the developer's proxy, provider and git variables (a global `commit.gpgsign`, a
hook's `GIT_INDEX_FILE`), and stub the macOS `security` command as "not found"
(`@pytest.mark.real_keychain` opts out).

CI (0.1.7): lint, the preview `--check`, and the tests on Linux, macOS and (since
0.2.0) Windows for Python 3.10, 3.12 and 3.14 (3.9 until 0.1.8), all through
`uv run --locked`; plus `scripts/smoke.sh` on Apple's `/usr/bin/python3` and on a
uv-installed 3.9 on Linux (since 0.1.8) and on Windows in Git Bash (0.2.0, with
Program Files hidden so doctor finds Git Bash from git on PATH): every module imports,
preview, install into a throwaway home, render, and doctor with that Python as
`python3` (as `python` on Windows); any stderr, an `internal error` line, fewer than 2
lines or a failing check fails it. `scripts/smoke.ps1` (0.2.0) does the same in Windows
PowerShell with Git for Windows and PowerShell 7 hidden: install, a render run in
PowerShell (no stderr), and doctor's command check there. A missing Apple Python fails
its job rather than skipping, and pytest lists every skipped test (`-rs`), so a new
skip shows in the log; the Windows shell test fails on CI if a shell is missing. On main each commit has its own concurrency
group, so no run is cancelled; a newer push to a PR cancels the older run.
Actions are SHA-pinned and bumped by Dependabot. `capture_fixtures.py` goes through
`usage.get`, so it refuses redirects too, and since 0.1.8 it keeps only strings known
to be product vocabulary (and `claude-…` model ids), replaces the rest, and lists money
amounts for a hand check.

---

## 12. Phases

**Phase 0 — verify** (scratch scripts, nothing committed):

| # | Question | How |
|---|---|---|
| E1 | Does `cost.total_cost_usd` include subagents? | session that spawns one; dump stdin before/after; compare `/cost` |
| E2 | Does `refreshInterval` fire while idle? With several sessions, does the shared cache/lock hold? | log invocations |
| E3 | Do OSC 8 links pass through? | test statusline |
| E4 | Nerd glyph widths in Claude Code vs the terminal | ruler line |
| E5 | Frame reserve columns in 2.1.318 (was 5) | fill-to-width line |
| E6 | Fixtures: Free, Pro, Max 5x, Team, Enterprise usage + profile | Enterprise from the work laptop (scrubbed); the rest synthesized from the schema unless someone can capture |
| E7 | Does Claude Code pass truecolor, 256-color and ANSI named colors through the statusline unchanged, or dim them? | test statusline printing each |
| E8 | Theme: confirm `~/.claude.json` `theme` is read live; how `auto`, custom themes and overrides are stored/resolved | change theme in `/config`, watch the file; read binary |

**Phase 0 results (11/4, CLI 2.1.318, pty harness, `--setting-sources project --settings`):**

| # | Result |
|---|---|
| E1 | **yes, includes subagents.** `claude -p --output-format json` with a Haiku subagent under Sonnet: `total_cost_usd` 0.0430 = Sonnet 0.0414 + Haiku 0.0016, and the statusline reads the same ledger. A background subagent's cost lands as it runs, so the next refresh shows it |
| E2 | idle refresh: **yes**, every 2.05 s at `refreshInterval: 2`, one call at startup. Multi-session cache/lock is our own code, tested in Phase 3 |
| E3 | **passes through** (re-emitted with `id=` + BEL) (§5) |
| E4 | the CLI counts Nerd PUA (plane 15), the ambiguous-width set (`▆▁│·↑↓`) and the unicode fallbacks as **1 column** each. Ghostty agrees: a 40-cell ruler of every glyph lines up, icons unclipped even packed tight |
| E5 | reserve **4** (§4) |
| E6 | Captured via `scripts/capture_fixtures.py` into `tests/fixtures/{usage,profile}/`: `ultra` (credits on), `ultra-credits-off`, `enterprise` (no `plan_display_name`; empty `limits[]`; monthly `spend` cap; limit amount replaced with a placeholder). Free, Pro, Max 5x, Team synthesized |
| E7 | **unchanged**, no dimming; uncolored text = `inactive`; downsampled to 256 without `COLORTERM` (§4a) |
| E8 | theme lives in settings files (legacy `~/.claude.json`), `auto` = OSC 11 → `COLORFGBG` → dark, custom = `themes/<slug>.json` (§4a) |

Also seen on stdin before the first API response: `output_style`, `thinking`,
`exceeds_200k_tokens`, `scratchpad_dir`; `rate_limits` and `prompt_cache` are absent until
the first response, so every field is optional.

**Phase 1** skeleton: pyproject/uv/ruff/pytest/CI, plugin.json, package stubs,
shim, CLAUDE.md (Co-Authored-By, no session trailer).
**Phase 2** lines 1–2 (layout E3, bars, overflow) from stdin only (context, 5h, 7d),
with the glyph table from the start (all three sets).
**Phase 3** account + usage: plan label, fetch/cache, data-driven rows,
credits, month, limit-reached, stale tag. Done 11/4: the label comes from the CLI's
own cached profile in `.claude.json`, so there is no profile fetch and no
`profile.json` (§1).
**Phase 4** directory row. Done 11/4, with branch and folder links (§5).
**Phase 5** glyph polish: `--preview` in each set, NO_COLOR, ambiguous-width checks.
Done 11/4: `tests/test_glyphs.py` checks every glyph and every character a preview
prints: no East Asian Wide/Fullwidth, no combining or format characters, nothing with
the Unicode Emoji property, no private-use characters in `unicode`, pure ASCII in
`ascii`, Nerd icons only from the Material Design range.
**Phase 6** `--doctor`, `--preview`, install + doctor skills. Done 11/4: `--install`
added (§9). The install skill asks the user to run the `--glyphs all` preview with `!`,
since only their own command's output is sure to show in their terminal's font. Checked
in the pty harness: Claude Code doesn't wait for the detached child. With
`refreshInterval: 2`, a statusline that left a 30 s detached child each run still
refreshed every 2.0 s.
**Phase 7** README + preview, 0.1.0, GitHub; claude-toolbox listing when ready.
11/4: README, `docs/preview.svg` (hero: `ultra-fable`) and `docs/plans.svg` (gallery: pro,
team, enterprise, api, limit, rebase, with captions), drawn at 100 columns in the dark
theme. The icon font is a 5 KB subset of Symbols Nerd Font Mono v3.5.1 covering every
icon in the nerd set, committed in `scripts/assets/` with the MIT (Nerd Fonts) and
Apache 2.0 (Material Design Icons) licenses; fontTools is a dev dependency, used only to
rebuild it. CI job `preview` runs `scripts/preview.py --check`. Version 0.1.0.

**Later:** pace tick. (Retiring the earlier plugins is the author's own housekeeping,
outside this repo. The compaction-point work does **not** move here.)

---

## 13. Open questions

None on design as of 11/6; wide characters and the context-bar rule were settled for
0.1.6 (§4, §7), and doctor's handling of a server-asked wait, and GitHub aliases, for
0.1.7 (§9, §5).
- Later: pace tick; tag + GitHub release.
