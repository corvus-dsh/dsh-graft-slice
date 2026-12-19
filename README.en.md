# dsh-graft-slice — session slicing and handoff

Graft handles BeiAn's session slicing and handoff: it turns the part of a session that must survive into handoff material that a later session can read and continue from.

Main functions:

- Session-log slicing and generation records
- Handoff content construction and history readback
- Current task position and constraint consolidation
- Tape data organization
- Slice transactions and interruption recovery

Graft owns the handoff process only. It does not own the task graph and does not schedule tasks.

## Install

All four packages live under the `@corvus-dsh/*` scope; the current channel is **beta**. Bare names such as `dsh-memory` and `dsh-observer` are registered by third parties, so always use the scoped name.

```bash
# Route A: npm registry (published artifacts, reproducible versions)
dsh plugin add @corvus-dsh/dsh-graft-slice@beta

# The other three packages of the same ecosystem
dsh plugin add @corvus-dsh/dsh-paradise@beta
dsh plugin add @corvus-dsh/dsh-memory@beta
dsh plugin add @corvus-dsh/dsh-observer@beta
```

Or install the current repository state directly from GitHub:

```bash
dsh plugin add github:corvus-dsh/dsh-graft-slice
```

`dsh-paradise` is the kernel the other three build on: install it first.

Verify:

```bash
dsh plugin list
```

All four rows should be `active`. If one is `null` or reports an error, check that package's startup error in the host log; the most common cause is an old Node version.

Uninstall:

```bash
dsh plugin remove dsh-observer
dsh plugin remove dsh-graft-slice
dsh plugin remove dsh-memory
dsh plugin remove dsh-paradise
```

Requirements:

| Item | Version |
|---|---|
| Node | ≥ 22.5.0 (`node:sqlite`) |
| DSH | ≥ 0.2.1-rc.5 |
| External dependencies | None. Node built-ins only |

## Tools

| Tool | Purpose |
|---|---|
| `graft_prepare` | First half of a two-stage slice: read-only review summary plus content hash |
| `graft_commit` | Second half: verifies preparedId, digest and that the source has not moved, then writes and retires the source |
| `graft_slice_and_inject` | Slice and inject in one step, without the review stage |
| `graft_resume_session` | Undo a migration so the source is usable again |
| `graft_read_result` | Read a tool result or assistant message from the source log by seq |
| `graft_search_history` | Search the source log and return readable seq numbers |
| `graft_constraint` | Declare, reject, promote or demote a standing workspace constraint |
| `graft_update_goal` | Propose a goal change; the task graph remains the authority |
| `graft_debug_status` | Read-only diagnostics: watermark, locks, memory store, slice TODO |

Slicing happens at the source's last `turn/end` and produces a zero-inheritance, cold-resumable handoff session. It does not fork and does not inject standalone `tool/result` events. Migration uses a write-ahead transaction journal (`.txn/`); a restart recovers idempotently and `sourceUsable ∨ targetUsable` holds at every moment.

## Configuration

Configuration lives under `config` in `cordis.patch.yml`; common keys (see the type definitions in source):

| Key | Meaning |
|---|---|
| `dataDir` | Plugin data directory |
| `recentTurns` | Recent turns kept verbatim in a handoff |
| `adaptiveDepth` | Adjust review depth to task complexity |
| `autoGraft` | Slice automatically at the watermark |
| `autoGraftAtRatio` | Context ratio for automatic slicing |
| `workspaceRedline` | Workspace red line (default on) |
| `handoverEditable` | Allow hand-written handoff content in `graft_prepare` |

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md): architecture and technical-debt record.
- [ARCHITECTURE-INVARIANTS.md](ARCHITECTURE-INVARIANTS.md): non-negotiable invariants.
- [COMPAT-0.2.2-rc.1.md](COMPAT-0.2.2-rc.1.md): host compatibility notes.
- [docs/CONTENT-TAXONOMY.md](docs/CONTENT-TAXONOMY.md): content taxonomy.
- [docs/维护手册.md](docs/维护手册.md): maintenance manual (Chinese).
- [docs/新进程启动清单.md](docs/新进程启动清单.md): new-process checklist (Chinese).
- [docs/替换真机旧版-交接说明.md](docs/替换真机旧版-交接说明.md): replacing an older real install (Chinese).
- [RELEASE_NOTES.md](RELEASE_NOTES.md): released-version records.
- [docs/history/](docs/history/): archived phase reports, kept for reference only.

## Status and limits

- The default-branch version is whatever `package.json` / `manifest.json` say.
- This plugin is not a task scheduler and owns no task graph; task state belongs to `dsh-memory`.
- A migrated source may not be sliced again by default (`allowReslice: true` overrides), otherwise one source produces divergent targets.
- An open turn can keep growing after the review; `graft_commit` detects that and reports that the committed tape is newer than the reviewed one.
- Handoff is a physical migration, not lossy compression: the source log is never rewritten, and old content stays reachable by seq pointer.

## Development

```bash
node scripts/build.mjs
node --test test/*.test.mjs
node scripts/check-docs.mjs
```

`index.js` is a build artifact produced by `scripts/build.mjs`. When a capability changes, update this document and the technical docs with it.

## License

MIT
