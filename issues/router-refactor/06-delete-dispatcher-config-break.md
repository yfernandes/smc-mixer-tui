---
id: 06-delete-dispatcher-config-break
status: ready-for-agent
priority: P1
owner: claude
tags: [architecture, router-refactor, phase-6]
created_at: 2026-07-11
---

# Phase 6 — Delete the dispatcher; kill `[8]`; config break

**Read `tasks/issues/router-refactor/00-overview.md` first. Requires `05-crossfader-composite-param` (Phase 5) complete — i.e. every page (including main and crossfade) runs through the router and the dispatcher path is dead code in practice.**

## Context

The strangler is complete: everything live runs through surface→router→backend. This phase is one deletion PR plus the single agreed config break. The `[8]` was never converted to slices anywhere in legacy code — it dies here with the code that carries it (per ADR 0001).

Precondition check before starting: run the daemon from master with your real config and confirm NO page is dispatcher-owned. If the main page (split fader/knob slots, pinning) was deferred in Phase 4, it must be migrated first — that work belongs to this issue if it wasn't done earlier (port `Pinned` as a router concept: an assignment pinned across pages; `cmd/smc-mixer/strip_config.go` semantics into router page config).

## Objective

`dispatcher/` and all legacy IPC/binding/UI code deleted; `grep -rn '\[8\]' --include='*.go'` empty outside `surface/smc46` (descriptor data) and its tests; config schema unified under `backends.*` + `router.*` with a MIGRATION.md; docs updated.

## Deletion list (verify each is unreferenced before deleting; extend as discovered)

- `dispatcher/` — entire package (pickup was ported in Phase 2; solo in Phase 4; crossfade math in Phase 5)
- `daemon/proto.go` — `kindSnapshot`, `channelWire`, `snapshotWire`, `toWire`/`fromWire`, `bindPayload`, `kindBind`/`kindUnbind`/`kindMute`/`kindSolo` (replaced by generic set/toggle/assign flows), `initialPayload` legacy fields (`Labels [8]string` etc.)
- `daemon/server.go` / `daemon/client.go` — legacy snapshot broadcast/consume paths
- `cmd/smc-mixerd/` — `bindings.go`, `binding_plan.go`, `binding_metadata.go`, `knob_bindings.go`, `crossfaders.go`, `routing_snapshot.go` (whatever remains after the Phase 4/5 moves), `routeMIDI` arbitration for dispatcher pages
- `cmd/smc-mixer/strip_config.go`
- `ui/model.go` etc. — `channels [8]dispatcher.Channel`, `labels [8]string`, `stripCfgs`, `ChannelAdvanced [8]bool`, legacy strip rendering paths (generic strips from Phase 2 are the only renderer now)
- `audio/` — move `NodeKind` into `backend/pwbackend` if it's now the only consumer; delete the package if so

## Config break

Old shape → new shape (personal tool; hand-migration documented, no shim):

| Old | New |
|---|---|
| `devices.<key>` (Match/Type/Knob/SyncMode) | `backends.pipewire.targets.<key>` (rule targets; knob `send` → `crossfade: {a: <alias>, b: <alias>}`) |
| `outputs` aliases | `backends.pipewire.outputs` (unchanged shape, new location) |
| `pages` (Button/Faders/Knobs/Channels maps) | `router.pages[]` (assignments with per-role param maps) |
| `defaults` (per-type knob, sync_mode, pickup_tolerance) | `router.defaults` (per-param-kind defaults) |
| `exec` / `router.assignments` (Phase 1 flat overlay) | folded into `router.pages` |

- [ ] Ship `MIGRATION.md` with the table above, a full worked example (old config-example.yaml → new), and a note that the daemon refuses old-shape configs with a pointer to MIGRATION.md (detect `devices:`/`pages:` top-level keys and error clearly — do not silently ignore).
- [ ] Rewrite `config-example.yaml` in the new shape only.
- [ ] Migrate the user's live `$XDG_CONFIG_HOME/smc-mixer/config.yaml` is the USER's job — do not touch it; the clear startup error is the UX.

## Implementation checklist

- [ ] (If deferred) migrate main page + pinning to router
- [ ] Deletion list above, in one PR; after each package deletion run `go build ./...` to catch stragglers
- [ ] Config: new schema, old-shape detection error, MIGRATION.md, config-example.yaml
- [ ] `cmd/smc-mixerd/main.go` reaches the end-state shape: construct surface (smc46 adapter now owns the device detect/reconnect loop, absorbing `runMIDIDeviceLoop`/`waitForMIDIDevice`), backends map, router, server; `routeMIDI`/`runVolumePoller`/`pollStreams` gone (absorbed in earlier phases — delete residue)
- [ ] Update `CLAUDE.md` (architecture section: data flow, key packages table) and `docs/DAEMON_AND_AUDIO.md` (process model references to dispatcher)
- [ ] `docs/adr/0001-…` gets a "completed" note; write `docs/adr/0002-config-schema-v2.md` if decisions were made beyond MIGRATION.md
- [ ] Final grep audits (below)

## Acceptance criteria

- [ ] `make build && make test && make test-pipewire-integration` green; `gofmt -l .` clean
- [ ] `grep -rn '\[8\]' --include='*.go' .` — hits only in `surface/smc46` (+ its tests)
- [ ] `grep -rn 'dispatcher' --include='*.go' .` — no hits
- [ ] `grep -rn 'kindSnapshot\|channelWire\|bindPayload' --include='*.go' .` — no hits
- [ ] Old-shape config produces a clear startup error naming MIGRATION.md
- [ ] Full end-to-end smoke with the migrated real config: audio pages (bind, pickup, mute/solo, MPRIS), crossfade page (knob, inspector, retarget), exec page (scroll, fire-and-forget + readable), page switching, TUI restart, daemon restart, `pgrep -c smc-mixerd` = 1

## Verification

1. Standing verification + integration test.
2. Migrate the real config per MIGRATION.md as a user would; run the full smoke above for a day of normal use before closing.
3. Deliberately feed the pre-migration config: confirm the error message is actionable.
