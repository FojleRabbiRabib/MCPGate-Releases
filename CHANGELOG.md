# Changelog

All notable changes to MCPGate are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.14.0] — 2026-11-29

### Added

- New `get_tasks` batch read fetches several tasks in one call (at most 50 refs, each accepting a UUID, plain seq digits, or `#seq`) and returns them in ref order with the refs that matched nothing listed as missing, so one bad ref never aborts the batch. The default summary projection carries a per-task counts block (description size, subtask totals, blocked_by and blocks counts) instead of the text; `detail=full` inlines descriptions, subtasks and blocks. A response over the output limit is retained behind a `get_result` handle with the inline rows slimmed to summaries, and without retention the call fails with a typed error instead of truncating mid-JSON. Catalogued built-ins go from 110 to 111.
- `create_task`, `get_task`, `update_task`, `list_tasks` and `get_tasks` accept a `detail` parameter (`summary` or `full`). The summary omits description text, subtask arrays and blocker lists and reports their sizes in a counts block instead (`blocks` is present only where it is computed: `get_task` and `get_tasks`; an explicit 0 means it blocks nothing), so a task update no longer re-sends the whole record to the model. A `detail=full` list page over the output limit fails with a typed error naming the alternatives instead of emitting an unbounded payload.
- `update_task` accepts `append_description`, which appends to the current description after a single newline without re-sending the existing text. The join separator and the size cap are evaluated inside the write's SQL statement, so the append cannot lose a race with a concurrent writer. It is mutually exclusive with `description`.
- Task fields now carry hard caps, enforced in the database layer for every writer (MCP tools and the dashboard alike): descriptions are capped at 64 KiB measured in UTF-8 bytes, tags at 32 entries of 64 characters each (trimmed, deduplicated, empty entries rejected rather than silently dropped), blocked_by at 100 entries, and a task at 200 subtasks (rejected before anything is written). Validation is validate-when-touched: rows written before the caps stay readable and are only re-checked when a field is written again. Errors are typed and name the offending size.
- A task update that names no operation is now rejected instead of rewriting the row: a call that changes no field (a `detail`-only request included) fails with "at least one field to change is required" on both the tool and the dashboard API, and `updated_at` does not move. An update whose values equal the stored ones succeeds without a write, so `updated_at` and any concurrent editor's guard stay put.
- A blocker added to a task must now be an existing task in the same workspace; an unknown or foreign id is rejected as invalid input (HTTP 400 on the dashboard API). Blockers already stored on a row are not re-checked, so a legacy dangling id never blocks an unrelated edit. `add_blocks` and `remove_blocks` write the other tasks' edges in separate transactions from the main update: a rejection only the main update can see (a cycle through `add_blocked_by`) leaves those edges written, so issue dependency edits as their own call when all-or-nothing matters.
- The dashboard PATCH `/api/tasks/{id}` accepts an `updated_at` optimistic-concurrency guard (UnixMilli). When it no longer matches the stored last-modified time the server answers `409` with a JSON error and writes nothing, so a stale editor can no longer silently overwrite a concurrent change such as an MCP append; the MCP tool surface stays unguarded. The task dialog sends the stamp it opened with, advances it only from the server's response to its own subtask operations (subtask endpoints now return the parent's `task_updated_at`), sends only the fields the operator changed, shows a byte counter for the description, and on a 409 stays open with the edits kept and offers to reload the latest state or overwrite.
- Two new read-only git inspection tools close the `git check-ignore` and `git config` gaps. `git_ignore` runs `git check-ignore -v` over caller pathnames in the workspace: each result line names the matching rule and its source, a negation `!pattern` match is annotated as NOT ignored (git exits 0 for those), and no ignored target is a result, not an error. `git_config` runs `git config --local --no-includes --get-regexp`: only the repository's own config is read — the global/system config and any `include.*` target are unreachable — and writes have no code path. Output redacts URL credentials and `http.*extraheader` values, including after keys whose subsection contains spaces; a truncated capture drops its clipped final line instead of rendering a redactable prefix. Catalogued built-ins go from 108 to 110; both tools are registered by default and accept per-tool timeout and memory overrides.
- `mcpgate doctor --bind <host:port>` selects the address the bind-address check tests; it defaults to `MCPGATE_BIND` or `127.0.0.1:8080`, like `serve --bind`.
- Prometheus counters for background `execute_command` runs: `mcpgate_background_executions_started_total{tool}` counts executions accepted with a handle, and `mcpgate_background_executions_terminated_total{tool,status}` counts each one once by its terminal status (`completed`, `failed`, `canceled`, `timed_out`). Started minus terminated is the number still queued or running.
- `get_result` on a finished background command now says when its output is not the complete output instead of looking complete: a `truncation` object with `reason` `output_not_retained` (nothing could be kept), `retained_prefix_only` (only the inline prefix of a truncated run was kept) or `capture_limit` (the retained capture was cut at the retention budget), plus a matching note in the text.
- `get_result` with `wait_ms` now sets `wait_limited=true` and adds a note when the wait was skipped because too many other calls were already waiting, instead of returning an immediate poll that looked like a full wait.
- `list_memories` and `search_memories` now return a `store_hint` when the workspace `.mcpgate/memory` store does not exist, so an unlinked store is no longer indistinguishable from an empty one. The hint names only `.mcpgate/memory`, appears for a missing store only (not an existing empty one), and the tools still create nothing.
- Audit rows now carry the W3C trace id of the request: a `tools/call` whose `_meta.traceparent` is valid gets its 32-hex trace id in a new nullable `trace_id` column (migration `015`), shown on the dashboard audit detail and returned as `trace_id` by the audit API. It is recorded for built-in tools and for bridge and boost upstream calls. Only the trace id is stored, not `tracestate` or `baggage`; a missing or malformed `traceparent` is ignored without failing the call, and older rows and backups restore with an empty trace id.
- New global-only setting `boost.forwardTraceContextToRemote` (default `false`) controlling whether W3C trace context is forwarded to remote upstreams; see Changed.
- MCPGate now reads the standard `traceparent` HTTP header on `/mcp/{routeKey}` as a fallback when a `tools/call` carries no valid `_meta.traceparent`, so a caller that propagates trace context only over HTTP still gets its trace id in the audit row. `_meta` wins when both are present, and a missing or malformed header is ignored. A trace id taken from the header identifies the request locally only: it is never forwarded to stdio or remote upstreams, including on nested `batch_execute` operations. The legacy `/sse` transport does not read the header.
- Log lines written during a tool call now carry the request's trace id as `trace_id`, matching the audit row: audit write failures and destructive-action confirmation warnings. Only the 32-hex trace id is logged, never the parent id, `tracestate` or `baggage`.
- `get_result` audit rows for a background command now record `truncation_reason` when the output was not fully kept and `wait_limited` when a requested wait was skipped, so the audit trail shows a read that lost output.
- New global-only setting `limits.killGraceMs` (default 250, allowed 50 to 10000) sets the fixed wait after a stopped command (timeout, cancellation, memory limit) receives SIGTERM before the rest of its process group is force-killed. It is not an upper bound on exit time: the wait always runs in full, so the call and its slot are held that long even when the command exits at once, and a large value lengthens every timeout, cancellation and shutdown. A workspace config cannot change it, a call already running keeps the value it started with, and an out-of-range value is rejected at load.
- `mcpgate://session/overview`, `mcpgate://memory/catalog` and `validate_memories` now report an absent `.mcpgate/memory` store, as `list_memories` already does. The overview keeps `memory.enabled` true, because repository instructions and rules are still served, and adds `memory.store_absent` plus instructions that no longer point at `MEMORY.md` or topic memories; the catalog and the tool carry the same `store_hint`. A missing store is no longer presented as validated or advertised as available, nothing is created, and only `.mcpgate/memory` is named. The overview now reports `memory.enabled` false, with no memory instructions or URIs, when the session has no memory service (the memory category is not registered, or initialization failed), instead of advertising resources that are not served. A failed store check is reported as `memory.store_error`. A store created through the memory tools is seen at once; one linked in from outside while a session is open reports `store_error` until the next reload or new session.
- The dashboard Servers page now paginates the list (10, 25, 50 or 100 rows per page, 25 by default) once there are more than 10 servers, and stays on a valid page when servers are deleted.
- The dashboard home page now shows the server's health checks and its admission control. The checks card lists every check with its status, response time and message. The admission card shows active, queued and limit for each work class, how full the shared queue is (with the same warning at 90 percent of its capacity as the server's own check), whether new work is being accepted, draining or rejected for resource pressure, and the cumulative rejection counters. A failing server's report, which `/health` answers with HTTP 503, is still shown, and both cards refresh with the server's periodic status updates instead of freezing at the state the page opened with. The figures carry no session, workspace or tool identity.

### Documentation

- The example configs and README now document `limits.maxBackgroundTimeout` (ceiling and default for `execute_command` with `background=true`, built-in 30 minutes, never unlimited, tighten-only in a workspace) and `limits.backgroundTerminalTTL` (how long a finished background command stays pollable through `get_result`, built-in 15 minutes).

### Changed

- Task tool defaults changed: `update_task`, `create_task` (unless it supplies subtasks), `list_tasks` rows and `get_tasks` now return the summary projection with a counts block instead of the full record, and list text rows end with a subtask tally. Pass `detail=full` to restore the previous output; `get_task` stays full. `update_task` also rejects a call with no field to change, and task refs follow one grammar everywhere (plain digits or `#digits`, never signed or zero). The dashboard's `PATCH /api/tasks/{id}` returns the full task record as before.
- Task tool responses are more compact. The text channel of `create_task`, `get_task` and `update_task` is now the compact JSON of the same object the structured content carries (previously an indented dump of the full database record, a second shape that could disagree with the structured one); `export_tasks` JSON output is compact instead of indented. Task progress is now derived by one rule everywhere — an explicit value wins, otherwise subtask completion is derived, and a task marked done always reads 100 percent, including after a subtask is ticked on a done task, which previously overwrote 100 with the subtask ratio. The blocked_by cycle check runs inside the write's serialization section for every mutating path (add_blocked_by, add_blocks, the dashboard replace), so two racing mutually-blocking updates can no longer both pass the check, and a failed no-op update no longer bumps `updated_at`.
- The dashboard's task and subtask write endpoints (`POST`/`PATCH /api/tasks`, subtask create/patch) now read at most 1 MiB of request body and answer `413` beyond it, and their validation errors are returned as `{"error": ...}` JSON with the right status (400 for invalid input and cap overruns, 409 for the conflict guard, 422 for a dependency cycle) instead of plain text, so the SPA can render the actual message instead of the bare status line. `apiFetch` falls back to the raw body text for non-JSON error bodies, which surfaces proxy-level rejections too.
- Updated the MCP Go SDK from v1.7.0 to v1.8.0. A stateful Streamable endpoint now answers a `2026-07-28` request with a JSON-RPC `-32022` unsupported-protocol-version error that lists the supported legacy versions, instead of a plain-text 400, so a client can renegotiate. A cancelled SDK client call now returns immediately and sends `notifications/cancelled` in the background. The SDK now bounds JSON nesting at 1000 levels and, by default, buffers at most 16 MiB per stdio frame or SSE event.
- Remote (`streamable_http` and `sse`) configured upstreams no longer receive the client's W3C trace context by default: MCPGate removes `traceparent`, `tracestate` and `baggage` from `_meta` before writing to them, because a remote service is outside the operator's trust boundary and baggage can carry arbitrary caller data. Stdio upstreams keep receiving all three, including on nested `batch_execute` operations, which now carry the originating request's trace context. Set the new global-only `boost.forwardTraceContextToRemote` to `true` in `~/.mcpgate/config.json` to forward them; remote upstreams then receive only a valid `traceparent` (and a `tracestate`/`baggage` within the W3C size limits of 512 characters and 8192 bytes), never malformed or oversize values. No workspace config can change the flag, and it applies to sessions started after a reload. Other `_meta` keys such as `progressToken` are kept.
- Removed the fast-path check for the `enableoriginverification` `MCPGODEBUG` setting, which v1.8.0 no longer defines. MCPGate does not enable SDK cross-origin protection.
- The dashboard audit detail dialog is narrower, keeps its header visible, and scrolls as one body instead of nesting a scroller inside each code block. The Audits filter bar's Apply and Clear buttons now match the height of the inputs, and Clear sits to the left of Apply so showing it no longer moves Apply. The dialog's scrolling body is a labelled, keyboard-focusable region, and the shared pagination bar now announces the page text as a status and marks itself busy while loading, instead of putting `aria-current` on a paragraph.
- The agent server now marks `server/discover`, `tools/list`, `prompts/list`, `resources/list`, `resources/templates/list` and `resources/read` results with `cacheScope: "private"` and `ttlMs: 0` (previously the SDK default `public`), so a shared cache or gateway no longer treats results that depend on the caller's workspace, route and tool policy as shareable. Clients still re-fetch each time, as before. Bridge and boost set no cache hints of their own and are unchanged.

### Fixed

- The `data-paths` and `admin-socket-path` doctor checks no longer pass a data directory startup cannot use: they now require the search bit as well as write permission on directories (creating files inside a directory needs both), report database/WAL/SHM and log files that exist but are not regular files, and report `stat` failures other than "does not exist" instead of passing silently.
- `mcpgate doctor` and `mcpgate config validate` no longer report a configuration healthy that `serve` refuses to start. A named server whose workspace or activeWorktree is a symlink (or sits behind a symlinked directory), is not a directory, or lies in a denied location is rejected at startup; doctor only checked that the path existed, and validate only parsed the file. Both now run the same publication checks as startup: the new `server-publication` doctor check and `config validate` name the server, the configured path, where it really resolves, and the fix. The startup error lists the same detail, and the admin API error now carries a `reason=` code (`not_canonical`, `not_directory`, `denied`, `identity_changed`) instead of the bare "unauthorized or invalid", still without any filesystem path.
- `mcpgate doctor` and `mcpgate config validate` now cover the other failures that stop `serve` or silently disable part of it and used to pass both commands. Eight new doctor checks: `startup-policies` (an unparsable or incomplete `spawnRateLimit`, an invalid admission policy, a negative execution-memory host limit: all fatal at startup, while `config.Load` accepted some of them; `serve` now runs the same function, so the two cannot drift), `workspace-overlays` (the `.mcpgate/config.json` a session really loads, from the active worktree when it is healthy, failing to load), `upstream-definitions` (an enabled stdio upstream whose command is not found, or whose credential is missing from the secret store), `key-material` (malformed `MCPGATE_API_KEY`, unreadable key file, unreadable, symlinked, wrongly sized, or foreign-owned memory recovery key, and a corrupt or empty key file that startup would silently regenerate), `data-paths` (data, logs, temp, backups, and database directories startup cannot create or write, a read-only database, WAL/SHM, or log file left behind by a root run), `admin-socket-path` (world-writable data directory, symlinked socket, or a path over the unix socket limit, all of which stop the admin listener), `runtime-user` (running as root), and `bind-address` (invalid or already-used listen address; a running server on the admin socket is reported as such, not as a failure). Only `bind-address` is not purely read-only: it opens and closes a listener. `config validate` now also runs every check that blocks startup (named-server publication, runtime policies, key material, data paths, admin-socket path, database integrity and migration checksums) and exits non-zero on those; failures that only degrade a server or feature (a removed worktree, a missing upstream binary) are printed as warnings instead, and checks that depend on how `serve` is launched (bind address, running as root) are not run.
- `POST /manage/login` now reads at most 16 KiB of the form body and answers 413 beyond that, instead of letting form parsing buffer up to its 10 MiB default for an unauthenticated client.
- The dashboard Refresh buttons on Tasks, Audits, Sessions and Servers now show a spinner while loading (Servers also disables the button), and relative times such as "5s ago" no longer go negative when a timestamp is slightly ahead of the browser clock. Server table rows now use the server id as their React key.
- Starting a background `execute_command` no longer drops finished handles early. Each start used to evict up to two finished entries even with capacity to spare, so with the per-session cap of four a `get_result` poll could report a finished command expired well inside its retention window. Entries are now evicted only when the process or session limit is actually reached.
- A timed-out or cancelled `execute_command` whose main process exits promptly on SIGTERM no longer leaves behind descendants that ignore SIGTERM: once the main process is gone and the grace period has passed, whatever remains of its process group is force-terminated. A command that finishes on its own is still never swept.
- On Linux a graceful stop now signals each process once. Group members used to receive SIGTERM twice, once individually and once as part of the group, which makes many servers skip their graceful shutdown.
- `find_files` now stops walking when the call is cancelled or times out, and `max_results` is capped at 1000 (the default stays 100) instead of accepting any value.
- `search_files` now skips `.cache`, `.next` and `.nuxt` as its description already promised, so matches inside build caches no longer appear or use up the capture budget.
- A `find_files` cursor is now tied to the query that produced it. Reusing it with a different pattern, path, `exclude_patterns` or `show_ignored` is rejected with a clear error instead of resuming at the wrong position and silently skipping matches. Changing `max_results` between pages is still allowed. Cursors issued by earlier releases do not carry the query check and are rejected too, so a listing in progress during the upgrade must be restarted without a cursor.
- A `list_directory` cursor is now tied to the directory and `show_ignored` setting that produced it, and a `git_blame` cursor to its directory, file and commit. Reusing one with a different path or `show_ignored` (`list_directory`), or a different `path`, `file` or `commit` (`git_blame`), is rejected with a clear error instead of resuming at an unrelated position. Changing `max_entries` or `limit` between pages is still allowed. Cursors issued by earlier releases do not carry the query check and are rejected too, so a listing in progress during the upgrade must be restarted without a cursor.
- A `search_files` cursor is now tied to the query that produced it, and a `list_tasks` cursor to its filters. Reusing one with a different pattern, path, `regex` or `show_ignored` (`search_files`), or a different `status`, `priority` or `tag` (`list_tasks`), is rejected with a clear error instead of resuming at an unrelated position. Changing `limit` or `detail` between pages is still allowed. Cursors issued by earlier releases do not carry the query check and are rejected too, so a listing in progress during the upgrade must be restarted without a cursor.
- `mcpgate doctor` now reports a checksum mismatch before a database that is newer than the binary when both apply, with the restore-from-backup hint, because upgrading cannot repair a mismatch. The unknown migrations are still named in the detail.
- The 404 returned for an unknown `Mcp-Session-Id` is now valid JSON; the client-supplied id used to be pasted between raw quotes, which broke the body for any id containing a quote or backslash.

---

## [1.13.0] — 2026-11-16

### Added

- **Dashboard upstream management:** a new **Upstreams** page and `/api/upstreams` admin API create, edit, enable/disable, delete, and test trusted `boost.upstreams` definitions (stdio, `streamable_http`, `sse`). Mutations are off by default and require the global-only `dashboard.allowUpstreamEdit` flag, which no workspace config or API call can change. Each change is validated as a whole, persisted atomically, and applied through the normal reload (a rejected reload restores the previous file). Deleting an upstream a named server references is rejected, at most 8 upstreams may be enabled at once, remote auth is exposed as `hasAuth` only, and every attempt, including ones refused while editing is off, is audit-logged with the operation, upstream name, and a fixed reason code.
- Global-only `tools.enabledDefaults` opt-out re-enables individual tools from MCPGate's built-in default-disabled baseline without turning off the rest of their category or altering `tools.disabledTools` precedence.
- `mcpgate doctor` gains the `tool-defaults` check (how many of the 38 default-disabled built-in tools are active-off and which names are lifted) and the `batch-policy` check (the effective batch limits).
- Name-keyed config warnings (`tools.enabledTools`, `tools.enabledDefaults`, `tools.disabledTools`, `tools.rateLimit`, `tools.confirm`) now surface unknown `enabledDefaults` entries, non-baseline entries with no effect, `enabledDefaults` / `disabledTools` conflicts where explicit disables win, entries targeting an unlifted baseline built-in, and a workspace `enabledDefaults` list that is ignored because the global flag is off.
- `limits.maxBatchDuration` (global) and a tighten-only workspace override bound the wall-clock time of a single `batch_execute` call. Zero, the default, means unlimited. Operations skipped or cut short carry a `termination_reason` (`time_budget` or `cancellation`), and `mcpgate_batch_termination_total{reason}` counts batches rejected for exceeding the operation cap or stopped early.
- Workspace configuration may introduce or lower `limits.maxBatchOperations`; it can never raise or remove an inherited cap.
- The dashboard Memory page has a server picker that loads the root a named server serves (its active worktree while in use, otherwise its workspace); entering an absolute path manually still works.
- Audit durations are shown in a human-friendly format.

### Changed

- **Breaking:** 38 rarely-used built-in tools are now disabled by default — Android/ADB (`adb_devices`, `adb_install`, `adb_logcat`, `adb_pull`, `adb_push`, `adb_screenshot`, `adb_shell`), package/build executors (`bundle_install`, `cargo_run`, `composer_install`, `go_get`, `go_mod_tidy`, `gradle_build`, `list_python_packages`, `mvn_build`, `npm_install`, `npm_outdated`, `npm_uninstall`, `pip_install`, `python_exec`), image/archive tools (`archive`, `convert_image`, `crop_image`, `image_info`, `image_optimize`, `image_thumbnail`, `resize_image`, `unarchive`), remote/history-mutating git verbs (`git_cherry_pick`, `git_fetch`, `git_pull`, `git_push`, `git_remote`, `git_revert`, `git_stash`, `git_tag`, `git_worktree`), and `web_search`. Re-enable individual typed tools in global config via `tools.enabledDefaults` rather than adding raw binaries to `permissions.additionalAllowedCommands`. Upstream (bridge/boost) tools with the same name are unaffected and no longer trigger a name-conflict error against a default-disabled built-in.
- **Breaking:** workspace `tools.disabledTools` now unions with (adds to) the global list instead of replacing it, so a repository-local config can add disables but can never erase an operator's global disable.
- **Breaking:** workspace tool selection can no longer loosen global deny lists or a global category cap. `tools.disabled` unions with the global list; `tools.enabledTools` is intersected with a non-empty global allowlist (a disjoint result invalidates the workspace config instead of widening it); a workspace may choose any `tools.mode` (`auto`, `all` or `manual`), but a global `manual` mode is a ceiling — a workspace `all` or `auto` keeps the global category list and a workspace `manual` list is intersected with it; any other mode value invalidates the workspace config and the last-known-good policy stays active. A workspace `tools.enabledDefaults` list lifts default-off built-ins only when the global config sets the new `tools.allowWorkspaceEnabledDefaults` flag (default `false`); an explicit `disabledTools` entry still wins. Global and workspace `enabledTools` are now trimmed, deduplicated, and sorted, and a non-empty `enabledTools` list containing only blank names is rejected instead of silently becoming unrestricted. A global reload that would make an active workspace's tool policy invalid is rejected as a whole, like other incompatible workspace policy. `tools.forceProjectTypes` remains a workspace override.
- Dashboard server Validate now reports an invalid workspace config as `workspace_config_invalid` with the policy message (workspace paths masked) instead of the generic `connectivity_probe_failed`.
- `limits.maxBatchOperations` now defaults to unlimited (`0`) instead of 15, and negative values are rejected at load time. Safety continues to rely on tool timeouts, output limits, admission control, and memory protections; set a positive value to enforce a fixed cap.
- `batch_execute` audit rows for early-terminated batches record `skipped` and the termination reason, and are written even after the batch's own time budget has expired.

### Fixed

- Session lifecycle: idle expiry uses a monotonic timer, bridge sessions fall back to their last activity, standalone GET streams count as activity, a reservation honors the stricter of the live and caller limits, and negative `limits.maxSessions` is rejected at load.
- Configuration reload is atomic: a replacement is validated before any live state changes, boost tools route through the live dispatcher, and the agent reload no longer risks a recursive lock deadlock.
- Streamable HTTP: oversize request bodies get `413` instead of being truncated, sessionless non-initialize requests are rejected before any session or subprocess is reserved, buffered responses and subprocess stderr are bounded, and upstream list errors fail closed.
- Background command execution: deadlines, retention, and status reporting are reliable, live `get_result` polls render their status text, and a caller's own still-running call is named in `queue_timeout` rejections.
- Tools: `move_file` requires `overwrite=true` before replacing an existing destination, `delete_memory` asks for the same confirmation as the other deletion tools, `find_files` no longer leaks an extra entry with `has_more=false`, `search_files` guards its argument vector and excludes archive temp files, and batch results disambiguate nested operations and report confirmation-capacity errors.
- Memory: recovery is serialized across processes, uncreated instruction paths resolve, the recovery quarantine is pruned by count and age, orphaned temp files are cleaned, and Claude front matter is preserved.
- Dashboard: SSE reconnect resumes after a terminal close, task dialogs keep their form across subtask edits, polling treats URL changes as loading transitions, and several progress-input and button-spinner edge cases are fixed.

### Security

- Argument blocklist now catches clustered and attached GNU short options, and systemd unit paths are escaped.
- Path validation folds case when matching denied sub-directories and prefixes.
- `X-Forwarded-For` is walked right to left behind trusted proxies, and public dashboard mode fails closed on invalid peer configuration.
- OAuth tokens are no longer persisted in plaintext, the backup directory is protected, refresh-token family revocation is enforced, and JWKS failures are negatively cached.
- The admin socket is bound without a process-wide umask, discovery files are validated, and login attempts are rate-limited.
- Release-asset downloads validate the URL host and scheme, and upstream redirects are pinned to the previous hop.
- Go is bumped to 1.26.11 with patched dependencies.

---

## [1.12.0] — 2026-09-09

### Added

- **Background command execution:** `execute_command` accepts `background=true` to start an already-validated command detached from the requesting connection and return an opaque handle immediately — a completion path for commands that outlast a proxy response window or clients without progress-token support. `get_result` resolves background handles for live lifecycle status (queued or running, with elapsed time and bytes captured so far), pages the retained output through the same handle once terminal, and stops a runaway execution with `cancel=true`; timeouts, memory budgets, allow-lists, and output limits stay enforced server-side for the full lifecycle, and graceful shutdown drains live entries instead of orphaning children.
- **Progress heartbeats for long tool calls:** tools that can outlast a proxy's response window (command execution, git fetch/pull/push, package managers, image tools, `web_fetch`, test coverage, and more) emit `notifications/progress` heartbeats every 2–5 seconds when the client supplies a progress token, and `batch_execute` reports exactly-once per-child completion counts plus a batch-wide heartbeat on a single monotonic progress scale.
- **Comprehensive `mcpgate doctor` diagnostics:** the five hardcoded checks are replaced by a 20-check, severity-graded registry across binary, security, database, config, and runtime — including SQLite integrity and migration-state comparison, unknown config keys (whose typos the loader silently ignores), stale tool-name entries, workspace-root availability, CLI-vs-server version skew, crash-log panic scanning, and free-space probing — with a stable `--json` report, `--strict` failure exits, `--only` subset selection, and per-check fix hints.
- **Optional per-server active worktree:** a named server can prefer a git worktree root over its workspace; the root resolves per connection, so a worktree removed mid-flight strands no live session while new connections fall back to the workspace automatically, surfaced as a Fallback badge beside the Invalid badge on the servers page.
- **Degraded server publication:** a removed workspace root or an unresolvable remote secret now marks one named server invalid (with a sanitized reason) instead of failing startup, reload, or dashboard mutations for every healthy server; publication re-checks the environment, so a restored root heals automatically.
- **Stale tool-config warnings:** `tools.enabledTools`, `tools.disabledTools`, `tools.rateLimit`, and `tools.confirm` entries matching no built-in tool now produce a deterministic warning at startup and reload — a renamed tool previously disarmed its per-tool policy silently — and the dashboard Settings page renders reload warnings as a persistent alert.
- **Expanded git tool family (20 tools):** new `git_apply` (patch to index or worktree with per-path write validation), `git_fetch` (with remote host-allowlist enforcement), `git_tag` (list/create/delete), `git_revert` and `git_cherry_pick` (with abort/skip operations and structured conflict reporting), `git_worktree` (list/add/remove/prune), and `git_blame` (line-porcelain annotation with keyset paging).
- **Git workflow enhancements:** `git_diff` gains `staged=true` to review the pending commit, `git_checkout` gains `mode=unstage`, `git_merge` gains `op=abort`, a fast-forward policy, and structured conflict lists, `git_commit` gains `amend=true` (refused while behind upstream), `git_status` reports ahead/behind counts, and `git_branch` create accepts a `start_point`.

### Fixed

- Long tool calls no longer fail behind Cloudflare with a 524 gateway timeout after roughly 100 seconds of origin silence on the Streamable HTTP path: progress events now stream to the wire incrementally while a tool runs instead of buffering until the handler returns.
- Task tools now resolve three reference shapes — full UUID, plain sequence number, and `#seq` — across every id-taking field, dependency edges are validated against cycles before writes, and `list_tasks` rows carry a UUID prefix so discovery and follow-up calls round-trip; a one-time migration removes dangling dependency references left by older versions.
- `git_merge` conflict reporting no longer misrepresents a refused merge start (leftover unmerged paths from another operation) or a failed abort as a fresh conflict of the requested branch.

---

## [1.11.0] — 2026-08-31

### Added

- **Active-execution live view:** real-time monitoring of in-flight built-in tool executions and proxied upstream forwards via `GET /executions`, live SSE broadcasts over `/api/events`, and an Active Executions strip on the dashboard audit page with visible overflow badges and pause-on-background tabs.
- **Progressive, token-efficient tool output:** bounded default output pages with typed continuation cursors across `list_tasks` (25 tasks), `search_files` (50 matches), `find_files` (continuation cursor), `list_directory` (200 entries), `git_log` (25 commits), `get_project_structure` (500 entries), `read_files` (`detail=manifest`), `git_diff` (`detail=manifest` plus per-file paging), and `git_show` (`detail=summary`).
- **Retained-result handles & `get_result` tool:** oversized batch outputs, command captures, and task exports are retained behind scope-bound expiring handles and retrieved in exact byte windows without lossy LLM summarization.
- **Targeted memory editing (`edit_memory`):** byte-precise splice engine for updating Claude-compatible project memories with optimistic concurrency, occurrence selection, and YAML frontmatter preservation.
- **Configurable dedicated-tool subcommand policy (`tools.denySubcommands`):** deny specific subcommands of dedicated command tools (starting with `laravel_artisan`) without disabling the parent tool; workspace overlays merge as a union.
- **Read-only additional directory paths (`permissions.additionalReadOnlyPaths`):** grant read-only access to dependency trees (e.g. Go module cache) while blocking all write and mutating operations.
- **Configurable git remote-URL host allowlist (`tools.allowGitRemoteHosts`):** confine git remote targets to trusted hostnames or IPv6 literals; workspace overlays merge as an intersection.
- **Keyset audit log pagination & server-side statistics:** bidirectional cursor pagination (`first`/`prev`/`next`/`last`), configurable page sizes (25/50/100/250), URL synchronization, and server-side KPI metrics via `GET /audit/stats`.
- **Exactly-once upstream tool-call auditing:** proxied bridge and boost tool invocations write terminal audit rows with normalized outcomes (`success`, `error`, `denied`, `rate_limited`, `cancelled`).

### Changed

- **Breaking:** the `read_multiple_files` tool is renamed to `read_files`. Operators must update `?tools=` allowlists and config entries referencing the old name. Input and output schemas remain unchanged.
- List, search, diff, log, and directory tools now default to bounded pages to optimize token consumption and model response speed.
- Dashboard Audits page replaces "Load more" with keyset pagination and server-side statistics cards.

### Fixed

- Tool schemas normalize reflection-inferred nullable type unions into strict-client-compatible `anyOf` branches with single-string types.
- `batch_execute` operations input schema is declared as a nullable free-form object (`{"anyOf":[{"type":"null"},{"type":"object"}],"additionalProperties":true}`).
- `POST /authorize` key-entry submissions are exempt from the dashboard CSRF check to prevent 403 errors during localhost OAuth flows while keeping CSRF enforced for session-backed logins; OAuth round-trip parameters are preserved on key correction.
- Write-side path validation is strictly applied to `execute_command` CWD, image destinations, `adb_pull`/`adb_screenshot` targets, and mutating git operations.

### Security

- Git tool arguments are validated against option injection (`--output=`, `--receive-pack=`, `--upload-pack=`) and invalid ref formats across all git tools before subprocess execution.
- Git remote URLs enforce safe transport protocols (`https`, `http`, `git`, `ssh`, scp-like `host:path`), blocking local `file://` references and remote helpers.

---

## [1.10.0] — 2026-08-24

### Added

- **Named MCP servers with clean per-server endpoints:** connect directly to `/mcp/{routeKey}` where mode, workspace, and upstreams resolve server-side. Bare `/mcp` returns a deterministic 404.
- **Cross-server session isolation:** MCP sessions are pinned to their route key; sessions cannot attach across different server endpoints.
- **Remote Streamable HTTP and SSE upstream transports:** connect to remote MCP upstreams alongside local stdio upstreams, with endpoint-level timeout, secret-reference authentication, and egress protection.
- **Dashboard Named Servers management:** full web UI (`/manage/servers`) and admin API for viewing, adding, editing, validating, toggling, and gracefully draining named servers.
- **Pluggable crash logging and panic protection:** structured crash reporting with thread-safe file, buffer, and silent logging sinks, automatic LogDir scoping, and credential sanitization.

### Changed

- Client topology override query parameters (`?workspace=`, `?mode=`, `?command=`, `?args=`, `?cwd=`, `?env=`, `?tools=`) on `/mcp/{routeKey}` are rejected with `400 Bad Request`.
- Go toolchain baseline updated to **1.25.14** for official release binaries.
- `web_fetch` adds DOM-aware primary content extraction, discussion preservation, Markdown formatting, charset decoding, and conditional caching.
- Web dashboard enforces strict type checking and improved select dropdown behavior in modal dialogs.

### Fixed

- Browser OAuth authorization form submissions now complete seamlessly with third-party providers via meta refresh navigation, preventing multi-hop redirect CSP blocking.
- Server edit dialog in the web dashboard safely handles servers with empty upstream lists without runtime errors.
- Stateful agent connections safely reuse correlated sessions across fresh client initializations without accumulating duplicate active sessions.
- Request cancellation and duplicate JSON-RPC request-ID cleanup release lifecycle resources deterministically.

### Security

- OAuth `/authorize` form redirect CSP dynamically admits registered client callback origins without wildcarding.
- Recovered panic logs redact bearer tokens, authorization headers, and credential assignments.
- `web_fetch` enforces public-only HTTP(S) destinations, blocking access to private, loopback, link-local, multicast, and special-use IP ranges.

---

## [1.9.0] — 2026-08-20

### Added

- **Configured multi-upstream bridge and boost:** run multiple named stdio MCP servers from trusted global configuration and expose one merged MCP surface to clients.
- **Upstream health and resilience controls:** configure required/optional upstreams, startup/request timeouts, health checks, environment inheritance, and conflict handling.
- **Host-wide subprocess memory ceiling:** `limits.executionMemory.maxHost` can cap finite subprocess reservations across the MCPGate process.

### Changed

- Bridge now exposes configured upstreams only; boost exposes the same upstreams plus MCPGate's built-in agent tools.
- Bridge/boost process topology now comes from global configuration. Client `command` and `args` query parameters are no longer accepted.
- Tool admission better preserves responsiveness when builds, tests, installs, and other heavy work run concurrently.

### Fixed

- Compatible fresh Streamable bridge/boost connections from the same logical client session can reuse the existing stateful runtime instead of starting duplicate persistent upstream processes.
- Standalone Streamable server-message delivery no longer loses a queued message when receivers overlap, disconnect, or are superseded.
- Canceled requests release queued work more promptly instead of remaining blocked behind unrelated operations.

### Security

- Workspace configuration can only tighten configured upstream policy and cannot introduce new executable topology.
- Upstream environment inheritance is explicitly allow-listed, and upstream diagnostics are sanitized before entering application logs.
- Logical-session correlation is not an authorization mechanism; raw correlation and MCP session identifiers are excluded from ordinary lifecycle telemetry.

---


## [1.8.0] — 2026-08-15

### Added

- **Resource-aware admission control:** bounded fair queues coordinate expensive session setup and tool work across agent, bridge, boost, stateless, and batch paths with cancellation, overload guidance, and low-cardinality resource-pressure telemetry.
- **Typed subprocess memory policies:** operators can configure process-tree, session, workspace-aggregate, category, and tool memory ceilings with platform-aware enforcement and fail-closed `hard-required` behavior.
- **Claude-compatible project memory ownership:** `.mcpgate/memory/` is now MCPGate's dedicated project-memory store, with revision-safe MCP/admin/dashboard workflows, optional sharing with Claude Code through a symlink, and no generic filesystem write bypass.
- **Boost-aware batch execution:** `batch_execute` can invoke the merged boost tool surface, including upstream-owned tools, while preserving ordered results, structured errors, cancellation, limits, and bounded aggregate output.
- **Active workspace configuration hot reload:** stateful sessions retain and watch validated workspace overlays while active; valid edits publish to matching reloadable sessions, invalid edits keep the last-known-good policy, and authenticated diagnostics expose generation/remediation details.

### Changed

- Confirmation now uses SDK-standard MCP form elicitation based on negotiated capability. The proprietary fallback and `tools.confirmOnUnavailable` setting are removed; authentication, ACLs, path/command restrictions, and tool validation remain authoritative.
- Explicit command additions now apply consistently to agent execution and bridge/boost spawning while preserving separate least-privilege built-in command bases and executable-identity safeguards.
- Stateful agent/bridge/boost discovery and downgrade behavior now follows the SDK capability model with explicit machine-readable negotiation guidance.
- Release publication is offline-gated: CI prepares verified drafts, while `make sign-release` verifies assets/checksums, creates and verifies every ed25519 signature, and publishes only after exact signed parity is confirmed.
- Release and CI builds now use **Go 1.25.13**.

### Fixed

- Boost upstream startup, transport, timeout, process-exit, and malformed-protocol failures no longer take down MCPGate-owned tools; upstream-owned calls fail with stable degraded-state errors until a new healthy session is opened.
- Task/subtask migration and restore handling preserves released migration integrity and safely normalizes server-owned UUID identities across upgrades.
- Dashboard health diagnostics correctly handle the health endpoint media type.
- Reloadable Agent and Boost sessions can no longer remain on a stale policy generation when initialization overlaps a global or workspace reload.
- Rejected global reloads return a non-success operator response with actionable authenticated diagnostics instead of reporting a false successful reload.

### Security

- Agent command defaults are reduced to bounded read-oriented utilities; runtimes, package managers, compilers, shells, Git, and other higher-consequence commands require explicit opt-in.
- Confirmation authorizations are random, expiring, single-use, and bound to the exact invocation, authenticated scope, and policy generation; replay, mutation, wrong-scope reuse, expiry, and stale-policy retries fail closed.
- Runtime security identity is namespaced by authoritative auth/trust domain and canonical workspace identity, preventing alias or raw-ID collisions across sessions, throttling, confirmation, and stateless quotas.
- Resource-aware admission, process-tree memory enforcement, bounded subprocess I/O, and fail-safe workspace publication reduce denial-of-service and mixed-policy exposure.
- Go **1.25.13** resolves the reachable standard-library vulnerabilities detected by `govulncheck` against Go 1.25.12.

---


## [1.7.0] — 2026-08-05

### Changed

- Release pages now use curated version notes from this changelog for clear,
  user-focused summaries.
- Published archives now contain only the platform binary and proprietary
  license, with a consolidated `checksums.txt` file for verification.
- Release publication now verifies the complete archive and checksum set before
  making a release available.

### Security

- Installers and self-update continue to require a valid offline ed25519
  signature for every archive; unsigned or mismatched assets are refused.
- Release binaries are built with Go 1.25.12, incorporating the standard-library
  security fixes verified by `govulncheck`.

---

## [1.6.0] — 2026-06-23

### Added

- **Configurable destructive-confirmation policy:** the MCP elicitation prompt
  on destructive tools (`delete_file`, `laravel_artisan`) is now configurable
  per tool via `tools.confirm` (`auto` / `always` / `never`), with
  `tools.confirmOnUnavailable` (`fail-open` / `fail-closed`) for clients that
  can't elicit. A workspace config may only *tighten* a confirmation; loosening
  is global-only unless `tools.allowWorkspaceConfirmOverrides` is set.
- **First-run config seeding + hot-reloadable CORS:** `~/.mcpgate/config.json`
  is seeded on first start; `cors.origins` is settable from the global config
  and reloads live (SIGHUP / file change / dashboard "Reload Config" button).
- **`show_ignored`** option on `find_files`, `search_files`,
  `get_project_structure`, and `list_directory` to reveal `.gitignored` entries
  on demand.
- **`laravel_test`** tool, Pest/PHPUnit auto-detection from `composer.json`,
  and expanded `laravel_phpunit` flags.
- **Configurable temp-spill retention** (`temp.retentionMs`) with a startup
  purge and background janitor for `~/.mcpgate/tmp/`.

### Changed

- `list_directory` now hides noise/security dirs and `.gitignored` entries by
  default.
- `laravel_routes` filters via `route:list --json` in-process (Laravel's
  `route:list` has no `--filter`).

### Fixed

- Streamable HTTP agent sessions reconnect cleanly when a client replays a stale
  `Mcp-Session-Id` on `initialize` (e.g. the MCP Inspector "Reconnect" button) —
  the id is adopted for a new session instead of returning 404.
- Parent task progress now syncs on every subtask add / remove / status change.
- Streamable agent sessions cancel immediately on shutdown and kill.
- `search_files` no longer leaks `.gitignored` matches in its text output.
- Per-project `~/.mcpgate/tmp/` spill files are readable back via a scoped
  path-validator carve-out.

### Security

- `POST /authorize` now enforces a CSRF check before issuing an authorization
  code.
- Removed a dead path-validator bypass so default-denied paths are enforced
  unconditionally.

---

## [1.5.0] — 2026-06-06

### Security

- **OAuth token hashing at rest:** Access and refresh tokens are now stored as
  SHA-256 hashes. An attacker with read access to `mcpgate.db` can no longer
  obtain live tokens. Existing tokens are invalidated on first upgrade; clients
  must re-authenticate.

- **ECDSA / ES256 JWT support:** The external OAuth verifier now handles EC
  public keys (ES256/ES384/ES512). IdPs that default to ES256 — Auth0, Okta,
  Google, Keycloak — previously rejected every bearer token with `kid not found`.

- **patch_subtask cross-workspace isolation:** The `remove`, `status`, `update`,
  and `move` operations now verify that the target subtask belongs to the
  declared parent task before mutating. Previously a caller could combine a
  valid `task_id` with a `subtask_id` from a different workspace.

- **HTTP client timeouts for web_search / web_fetch / OAuth verifier:** A
  dedicated `http.Client` with dial, TLS, and response-header deadlines
  prevents a stalled TCP connection from pinning a goroutine indefinitely.

- **Windows deny-list fix (`os.UserHomeDir`):** `os.Getenv("HOME")` returns
  empty on Windows. The security deny-list entries (`.ssh`, `.aws`, `.mcpgate`,
  etc.) now resolve correctly via `os.UserHomeDir`. Windows-specific paths
  (`System32`, `ProgramFiles`, `AppData`) are also added to the default list.

### Fixed

- Migration 009 (`blocked_by` cascade trigger) was on disk but missing from
  the migration order — deleting a task no longer leaves ghost blockers.
- `cmd.WaitDelay` set to 5 s in subprocess spawner — a hung subprocess no
  longer blocks `cmd.Wait` indefinitely.
- Tool `commandTimeout` config is now propagated to all subprocess-based tools
  (was hardcoded 5 min).
- `mcpgate init` now writes `tools.mode` / `tools.enabled` (was writing
  non-existent fields with no effect).
- LoopbackOnly middleware returns `403` instead of `404` for misconfigured
  reverse-proxy deployments.
- Dashboard update-status cache cleared on `POST /api/reload`.
- Tool rate limiter (`tools.rateLimit` config) is now actually enforced at
  dispatch time.
- Unsaved subtask draft no longer fires a `DELETE` API request on discard.
- Enter key in subtask input no longer submits the parent task form.

### Added

- **Native Windows Service:** `mcpgate service install/uninstall/start/stop/
  restart/status` now integrates with the Windows SCM directly — Automatic
  start type, restart-on-failure. No NSSM or WinSW required.
- **Windows subprocess graceful shutdown:** Bridge/boost subprocesses receive
  `CTRL_BREAK_EVENT` with a 3 s window before hard kill.
- **FreeBSD support:** `freebsd/amd64` added to release build matrix.
- **Consolidated `checksums.txt`:** Single `sha256sum`-format file replaces
  per-archive `.sha256` files.
- **Brave Search and Tavily web_search providers:** Configure via
  `MCPGATE_BRAVE_API_KEY` / `MCPGATE_TAVILY_API_KEY` env vars, config file,
  or `--brave-api-key` / `--tavily-api-key` CLI flags. Falls back to
  DuckDuckGo when no key is set.
- **20 new MCP tools:** `list_allowed_commands`, `session_info`, `check_format`,
  `sort_imports`, `crop_image`, `image_optimize`, `image_thumbnail`, `adb_pull`,
  `adb_push`, `adb_screenshot`, `laravel_env_check`, `laravel_routes`,
  `laravel_tinker_eval`, `npm_outdated`, `npm_uninstall`, `go_mod_tidy`,
  `dependency_audit`, `list_scripts`, `bulk_update_tasks`, `export_tasks`.
- **7 new git tools:** `git_branch`, `git_checkout`, `git_merge`, `git_pull`,
  `git_push`, `git_remote`, `git_stash`.
- **6 new filesystem tools:** `file_stat`, `list_directory`,
  `read_multiple_files`, `file_diff`, `archive`, `unarchive`.
  `edit_file` gains `replace_all` mode; `search_files` gains `regex` flag.
- **`.env.example`:** Documents all `MCPGATE_*` environment variables.
- **Windows PowerShell installer** (`install.ps1`) added to this repository.

---

## [1.4.0] — 2026-06-04

### Added

- **Inter-task dependency graph:** Tasks now support `blocked_by` and `blocks`
  relationships. The dashboard exposes a blocked-by picker with a done-block
  guard — a task with open blockers cannot be marked done until all blocking
  tasks are resolved.

- **First-class subtask table:** Subtasks are migrated from a JSON column to a
  dedicated table with inline create, update, reorder, and delete operations
  via `patch_subtask`. Each subtask carries its own status, position, and
  timestamps.

### Fixed

- **Workspace isolation in MCP task tools:** All task tools now enforce strict
  workspace scoping — a session cannot read or mutate tasks belonging to a
  different workspace even when the task ID is guessed.

- **Subtask draft commit ordering (UI):** Subtask drafts created in the
  dashboard are now staged locally and committed to the API in order, preventing
  race conditions that previously caused out-of-order subtask positions.

- **GoReleaser tag-push deduplication:** The release workflow no longer fails
  when the tag already exists on the MCPGate-Releases mirror, making re-runs
  of a release job safe.

- **Go toolchain pinned to 1.25.11:** The module and all CI workflows pin the
  Go toolchain version explicitly to prevent surprise build differences across
  environments.

### Changed

- **Docs synced:** README, REVIEW, and migration baseline updated to reflect
  the subtask table schema, dependency graph, and current feature set.

---

## [1.3.0] — 2026-05-30

### Added

- **React + Vite SPA dashboard:** The static HTML dashboard is replaced by a
  full React + TypeScript + shadcn/ui application served at `/manage`. Provides
  kanban task board, session table, filterable audit log, settings panel, and
  live SSE-driven updates with dark/light theme.

- **Tailwind HTML templates for OAuth pages:** The OAuth consent and error
  pages are now rendered from Tailwind-styled Go templates, matching the
  dashboard visual language. `ExternalBaseURL` config field controls the
  public-facing base URL used in OAuth redirects and asset paths.

- **Hot-reload propagation:** Live config reload (`SIGHUP` / `POST /api/reload`)
  now propagates to the transport handler, agent tool dispatcher, security
  validators, and read-before-write tracker without restarting the process.

- **Read-before-write guard:** The agent enforces a configurable
  `requireReadBeforeWrite` policy — any tool that writes a file must have
  first read that file in the same session, preventing blind overwrites.

- **Per-tool enable/disable and command timeout:** Individual tools can be
  switched on or off via `tools.enabled` / `tools.disabled` config keys.
  `tools.commandTimeout` sets the maximum wall-clock time for subprocess-based
  tools (format, lint, test, npm, go).

- **Workspace overlay config:** Per-workspace `~/.mcpgate/<workspace>/.mcpgate.json`
  overrides merge on top of the global config, allowing per-project tool
  selection and policy without touching the global config.

- **Root-user confirmation guard:** Starting `mcpgate` as root now requires an
  explicit `--allow-root` flag or interactive confirmation, with the warning
  surfaced in the dashboard overview panel.

- **Admin API envelope responses and audit-clear endpoint:** All admin API
  responses are now wrapped in a consistent JSON envelope. A new
  `DELETE /api/audit` endpoint clears the audit log.

- **Expanded test coverage:** New tests for logger, metrics, rate-limiter,
  service layer, and graceful shutdown. Health check now verifies privilege
  level with injectable `UIDFn` / `MemFn` helpers.

### Fixed

- **Session LastActivity for stream-agent sessions:** `LastActivity` is now
  updated on every tool invocation in stream-agent (Streamable HTTP) sessions,
  not only on SSE ping ticks.

- **CI lint exclusions for `web/node_modules`:** golangci-lint v2 config
  updated to exclude the frontend dependency tree from Go analysis, fixing
  false-positive lint failures in CI.

---

## [1.2.0] — 2026-05-25

### Added

- **OAuth client name capture:** The `client_name` parameter in the OAuth
  authorization request is now stored and displayed in the dashboard audit
  detail modal, giving operators visibility into which MCP client initiated
  a session.

- **Audit detail modal:** The dashboard audit log row now expands to a modal
  with full request context, tool arguments, and result metadata.

- **Session workspace and Last Active columns:** The sessions table now shows
  the workspace path and a human-readable last-active timestamp for every
  active session type (SSE, Streamable HTTP, stream-agent).

- **Poll-driven update-available banner:** The dashboard polls for a new
  release in the background and surfaces a dismissible banner with a
  release-notes link when one is available.

### Fixed

- **`mcpgate update --restart` restarts the systemd service:** Previously the
  flag was parsed but the restart step was silently skipped; the service is
  now restarted via `systemctl --user restart mcpgate` after a successful
  update.

### Changed

- **MCPGate rebrand:** All remaining product-noun references (`mcpbridge`,
  `mcpgate-agent`, internal package comments) are normalised to `MCPGate`.

---

## [1.1.1] — 2026-05-25

### Fixed

- **Updater accepts PKIX-wrapped public key:** The self-update signature
  verifier now accepts both raw and PKIX-wrapped ed25519 public keys,
  resolving a failure when the signing key was re-generated in PKIX format.

- **Archive names preserve the leading `v`:** GoReleaser archive name template
  corrected so that `mcpgate_v1.1.1_linux_amd64.tar.gz` matches the URL
  pattern expected by `install.sh` and `mcpgate update`.

- **Changelog entries strip commit hash:** The GoReleaser changelog template
  no longer includes the short commit hash prefix in release notes, keeping
  entries clean and human-readable.

---

## [1.1.0] — 2026-05-25

### Added

- **Workspace-aware filesystem sandboxing:** The filesystem and git tools now
  enforce a strict workspace boundary. Paths outside the declared workspace
  root are rejected at the tool dispatcher level, preventing traversal to
  arbitrary host paths.

- **Dynamic version injection:** `EffectiveConfig.Version` is now populated
  from the `ldflags`-injected build version at link time, so
  `mcpgate version`, the admin API, and the dashboard all report the correct
  release tag rather than `dev`.

- **GoReleaser git changelog engine:** Releases now use GoReleaser's built-in
  git-log changelog renderer, producing per-release notes derived from
  conventional commits automatically on tag push.

- **Release mirrored to source repo:** The CI release workflow pushes the
  matching tag to the private source repository after GoReleaser publishes
  assets to MCPGate-Releases, keeping both repos in sync.

### Fixed

- **Tool input schema alignment:** Several tools had mismatches between their
  declared JSON Schema and the actual handler behaviour (wrong field names,
  missing optionals, incorrect types). All schemas are now validated against
  their handlers.

- **Dashboard `style-src 'self'` CSP:** Inline `style` attributes removed from
  dashboard HTML; all styles moved to external classes to satisfy the strict
  `style-src 'self'` Content Security Policy header.

- **Operator config polish:** Rate-limit defaults, website URL field, and
  GoReleaser asset naming cleaned up based on first-release operator feedback.

---

## [1.0.0] — 2026-05-24

### Added

- MCP bridge mode: proxy any stdio MCP server over HTTP SSE and Streamable HTTP.
- Agent mode: rich built-in tool suite (filesystem, git, project, testing,
  formatting, web search, tasks, images, Android, Laravel, ML, and more).
- Dashboard: web UI for session management, audit log, task tracking, and
  key rotation.
- OAuth 2.0 server with PKCE; external IdP support via JWKS / token
  introspection.
- Prometheus metrics, OpenTelemetry-compatible structured logging.
- Graceful shutdown, config hot-reload (SIGHUP), background update checks.
- Admin Unix-socket API for CLI management (`mcpgate admin`).
- `mcpgate init`, `mcpgate key`, `mcpgate backup`, `mcpgate update`,
  `mcpgate doctor` subcommands.
