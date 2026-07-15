---
id: 04-pipewire-backend
status: done
priority: P1
owner: human
tags: [architecture, router-refactor, phase-4, high-risk]
created_at: 2026-07-11
owner_type: human
agent_id: null
closed_at: 2026-07-15
---

# Phase 4 — PipeWire backend: volume/mute/solo; simple pages migrate

**Read `tasks/issues/router-refactor/00-overview.md` AND `docs/DAEMON_AND_AUDIO.md` first. Requires `03-pages-scrolling` (Phase 3) complete. This is the highest-risk phase of the epic — go page-by-page, keep rollback trivial.**

## Context

The kernel is proven (exec backend, feedback, pickup, pages). Now the main event: audio streams become `backend.Target`s via a new `backend/pwbackend/`, and **non-crossfade** audio pages migrate from the dispatcher to the router. Crossfade channels, the crossfader manager, and the routing inspector stay on the dispatcher path until Phase 5.

What must be preserved behaviorally (locate and read all of these before writing code):
- **Stream matching & reconnect**: `cmd/smc-mixerd/binding_plan.go`, `stream_matcher.go`, `binding_metadata.go` — match rules (substring/regex/title), PID-based reconnect after stream death, same-tab preference via `media.name` (`BoundPID`/`BoundMediaName` semantics on `dispatcher.Channel`). Multi-tab behavior is documented in memory/git history (commit 7d3560b).
- **Pickup seeding**: `cmd/smc-mixerd/bindings.go:76-87` (seedActualVolume) — the actual volume must be seeded at bind time, or soft-pickup falsely syncs at 0. Reproduce this in the router flow: seed remote value BEFORE enabling pickup for a newly-resolved target.
- **Solo semantics**: `dispatcher/button_solo.go` — soloing a channel mutes other channels *of the same kind* (`SoloMuted`). This is a cross-assignment behavior, not a per-target param.
- **Volume polling**: `runVolumePoller` in `cmd/smc-mixerd/main.go` polls `pipewire.Client` (50 ms) → `disp.UpdateActualVolume`; `pollStreams`/`streams.Enricher` (2 s) → bindings + broadcast.
- **User-intent flags**: `UserBound`, `ManuallyUnbound`, `Pinned` on `dispatcher.Channel` — suppression rules for config auto-rebind.

## Objective

`backend/pwbackend/` exposes PipeWire streams as targets (volume Continuous/Readable, mute Toggle/Readable; enrichment metadata in `Ext`). Config-selected non-crossfade pages run through the router with full parity: matching, reconnect, pickup, mute/solo, LEDs, TUI. Ownership per page is config-controlled so rollback = config edit. Legacy `bind`/`unbind`/`mute`/`solo` IPC works for both worlds. The `advancedSpec` stubs are deleted.

## Design

**`backend/pwbackend/`** wrapping `pipewire.Client` + `streams.Enricher`:
- `Targets()` → one `TargetInfo` per resolvable target. Two flavors:
  - **Concrete stream targets** (`pipewire:node/<id>`) for the TUI's live-stream bind list.
  - **Rule targets** (`pipewire:rule/<device-key>`) — a config-defined match rule (moved from `DeviceConfig.Match/MatchRegex/MatchTitle`). The backend resolves a rule to a live stream internally and re-resolves on stream death (PID reconnect, same-tab preference). Assignments in config reference rule targets; TUI ad-hoc binds reference node targets. Resolution state (current node, bound PID, media name) lives inside the backend.
- Params: `volume {Continuous, Readable: true, Push: true}`, `mute {Toggle, Readable: true, Push: true}`. `Push` implemented via `Watcher`: internalize the 50 ms volume poll + 2 s enrichment poll and emit updates (router stops polling pipewire targets itself).
- `Ext` blob (namespaced `pipewire`): `{node_id, pid, kind, mpris_name, media_name, window_title, playback_status}` — whatever `streams.EnrichedStream` carries that the TUI shows today.
- MPRIS play/pause (dispatcher's `MPRISCaller`) becomes a `Trigger` param `playpause` on targets that have an MPRIS name.
- **Solo**: backend declares `Ext`-level group info (`kind`); the router implements a generic *exclusive-within-group* behavior: `Assignment.Params[solo] = "solo"` triggers router-level muting of same-group assignments via their `mute` params. Keep the algorithm in `router/solo.go`, driven by a `group` field on `TargetInfo` (add `Group string` to `TargetInfo` — generic enough: lamps could group by room).

**Migration mechanics (page-by-page)**:
- Config: a legacy `pages.<name>` entry gains `owner: router` (or is rewritten under `router.pages` with pipewire rule targets — prefer the rewrite; it's the end-state shape). A page is either dispatcher-owned or router-owned; the daemon applies dispatcher bindings only for dispatcher-owned pages.
- `bind`/`unbind` IPC (`kindBind`/`kindUnbind`): daemon inspects which world owns the strip's page — dispatcher path unchanged, or router path = "assign node target to page item". `kindMute`/`kindSolo` similarly forward to `kindToggle`-equivalent router calls.
- The main page (split fader/knob slots, `cmd/smc-mixer/strip_config.go`, `Pinned`) is the most entangled: migrate it LAST within this phase, or leave it dispatcher-owned until Phase 6 if parity is hard — call it out in the PR either way. Knob-as-gain (`KnobStreamID`) maps to an assignment `{knob: "volume"}` on a second target — the assignment model already supports it.
- **Delete** in this phase: `config.AdvancedConfig`, `config.ControlConfig`, `dispatcher/advanced.go`, the `advancedSpec` field + the short-circuits in `dispatcher/faders.go` (~line 31-37) and `dispatcher/knobs.go` (~line 14-20), `Advanced` handling in UI if trivially separable (else Phase 6).

## Implementation checklist

- [ ] `backend/pwbackend/backend.go` — Targets/Set/Get/Watch over `pipewire.Client`
- [ ] `backend/pwbackend/resolve.go` — rule targets: matching + PID reconnect + same-tab preference (port from `cmd/smc-mixerd/{binding_plan,stream_matcher,binding_metadata}.go`; move code, keep the dispatcher path importing the old location until page ownership flips — or extract shared helpers)
- [ ] `backend/pwbackend/enrich.go` — internalized Enricher loop → `Watch` emissions + `Ext` blobs
- [ ] `router/solo.go` — exclusive-within-group; `TargetInfo.Group`
- [ ] `config` — page ownership (`router.pages` with pipewire targets), validation, `config-example.yaml` updates
- [ ] `cmd/smc-mixerd/main.go` — construct pwbackend; dispatcher volume poller and `applyBindings` skip router-owned pages; wire `kindBind`/`kindMute`/`kindSolo` forwarding by ownership
- [ ] Delete advancedSpec/AdvancedConfig/ControlConfig stubs
- [ ] `CONTEXT.md` — add rule-target resolution + solo-group vocabulary
- [ ] Tests: rule resolution incl. PID reconnect + same-tab (port existing tests — grep for reconnect/rebind tests in `cmd/smc-mixerd` and `dispatcher`); solo groups; pickup seeding on resolve; ownership forwarding

## Constraints & risks

- **Pickup-seeding race**: reproduce `bindings.go:76-87` semantics — seed remote volume at assignment-resolve time, before pickup arms. Falsely-synced-at-zero is the classic regression; test it explicitly.
- **Double control**: a stream must never be controlled by both worlds. Enforce: a rule target used by a router page must not also be reachable by a dispatcher-owned page's device key (config validation error, not warning).
- **Reconnect parity**: the multi-tab/PID reconnect behavior took real debugging (commit 7d3560b) — port tests before porting code.
- **Poll consolidation**: don't run two 50 ms pollers against wpctl. When any router-owned pipewire page exists, pwbackend owns the poll; dispatcher's poller must skip nodes owned by router targets (simplest: dispatcher poller iterates only dispatcher-bound channels — verify that's already true).
- Crossfade channels and routing inspector: DO NOT TOUCH. `KnobSend`/crossfader config stays dispatcher-vocabulary until Phase 5.
- Rollback story: flipping a page back to dispatcher ownership in config must restore old behavior with no residue. Test it.

## Acceptance criteria

- [ ] `make build && make test` green; `gofmt -l .` clean
- [ ] A migrated page: bind (TUI + config rule), fader pickup with correct seeding, mute/solo incl. cross-channel solo-mute, LEDs, MPRIS playpause — all at parity with a dispatcher page
- [ ] Kill the bound app; reopen it → PID/same-tab reconnect works on the router page
- [ ] Config flip back to dispatcher ownership restores legacy behavior (A/B tested)
- [ ] Crossfade pages entirely unaffected; `make test-pipewire-integration` still green
- [ ] advancedSpec/AdvancedConfig code is gone; grep confirms

## Verification

1. Standing verification from the overview + `make test-pipewire-integration`.
2. Migrate ONE simple playback page first. Live-drive: bind Firefox/Spotify, sweep fader (pickup from current volume, not 0), mute/solo across two same-kind strips, kill+reopen app, switch pages back and forth.
3. A/B: same page dispatcher-owned vs router-owned, behavior indistinguishable (except TUI badge).
4. Soak: leave daemon running with mixed ownership for a day of normal use before migrating remaining pages.
