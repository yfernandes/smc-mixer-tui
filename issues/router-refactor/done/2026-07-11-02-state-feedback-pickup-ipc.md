---
id: 02-state-feedback-pickup-ipc
status: done
priority: P1
owner: codex
tags: [architecture, router-refactor, phase-2]
created_at: 2026-07-11
owner_type: agent
agent_id: codex
closed_at: 2026-07-11
---

# Phase 2 — State, feedback, pickup, generic IPC strips

**Read `tasks/issues/router-refactor/00-overview.md` first. Requires `01-kernel-exec-backend` (Phase 1) complete.**

## Context

Phase 1 proved the surface→router→backend vertical but router strips are second-class: no LED feedback, no pickup, invisible in the TUI. This phase makes router-assigned strips first-class citizens without touching the audio path. It also introduces the generic IPC message family that will eventually replace the `[8]`-shaped legacy snapshot — running **beside** it, not replacing it.

Relevant existing machinery to port from (port = copy/adapt, never import `dispatcher` from `router`):
- Pickup/sync: `dispatcher/channel.go` — `moveFader`, `moveSoftPickup`, and the `Synced`/`SyncMode`/`pickupTol`/`pickupSide`/`prevFaderPos` state on `dispatcher.Channel`; `PickupThreshold` const in `dispatcher/types.go`.
- LED semantics: `dispatcher.LEDWriter` doc comment in `dispatcher/types.go` — **pitch-bend writes to fader channels move the motorized faders**; only deliberate position changes may write them. The router feedback loop must be equally conservative.
- IPC: `daemon/proto.go` envelope (`{kind, data}`, newline-delimited JSON), `daemon/server.go` broadcast pattern, `daemon/client.go` read loop, `ui/model.go` message handling.

## Objective

Router strips have: soft-pickup for Absolute controls against readable params, button-LED feedback for Toggle params, live state in the TUI (rendered distinctly from audio strips), and a generic IPC representation (`kindStrips` + `kindSet`/`kindToggle`) coexisting with the legacy `kindSnapshot`.

## Design

**Router state & pickup** (`router/pickup.go`, `router/state.go`):
- Per-**assignment** state (not per physical strip — this matters once scrolling exists in Phase 3): `assignState{lastValue Value, synced bool, syncMode, pickupSide, prevPos, fromRemote Value, remoteKnown bool}`.
- Port the soft-pickup algorithm from `dispatcher/channel.go` keyed on `ParamSpec.Readable`:
  - `Readable: true` → pickup applies: fader must cross the remote value (within tolerance) before `Set` calls flow. Seed the remote value via `backend.Get` when the assignment becomes active (bind/page-show). **Seeding before enabling pickup is mandatory** — see the Phase 4 trap note; same principle here.
  - `Readable: false` (fire-and-forget) → skip pickup entirely; fader is authoritative from the first event.
- Polling: for `Readable && !Push` params on *visible* assignments, poll `Get` at a modest interval (2s default, per-backend override later). For `Push` backends, consume `Watcher.Watch`.
- Toggle params: Momentary button press → read cached state → `Set(!state)` → optimistic LED update, corrected by next poll/push.

**Feedback loop** (`router/feedback.go`):
- On state change of a visible assignment: `FeedbackWriter.SetLED(strip, role, on)` for Toggles.
- `SetPosition` (motor fader) ONLY when the remote value changed from the backend side AND the fader is not currently synced/being-moved — mirror the restraint documented on `dispatcher.LEDWriter`. When in doubt, don't write fader positions this phase.

**Generic IPC** (`daemon/proto.go`, `daemon/server.go`, `daemon/client.go`):

```go
// daemon → client, broadcast alongside legacy kindSnapshot:
kindStrips msgKind = "strips"
type stripWire struct {
    Strip    int                  `json:"strip"`    // physical strip under current window; -1 if unassigned/hidden
    Label    string               `json:"label"`
    Backend  string               `json:"backend"`
    TargetID string               `json:"target_id"`
    Params   map[string]paramWire `json:"params"`   // param id → state
    Ext      json.RawMessage      `json:"ext,omitempty"` // opaque backend blob (plumbed now, used in Phase 5)
}
type paramWire struct {
    Kind     uint8   `json:"kind"`
    Value    float64 `json:"value"`
    Bool     bool    `json:"bool"`
    Readable bool    `json:"readable"`
    Synced   bool    `json:"synced"` // pickup state for the bound control
}

// client → daemon:
kindSet    msgKind = "set"    // {target, param, value}
kindToggle msgKind = "toggle" // {target, param}
```

- `daemon.Server` gets a second broadcast (`BroadcastStrips([]stripWire)`) driven by a router state-change callback (same pattern as the existing `BroadcastSnapshot`). `initialPayload` gains an optional `Strips []stripWire` field (additive, `omitempty` — old field shapes untouched).
- TUI (`ui/model.go` + new `ui/generic_strip.go`): handle `kindStrips`; render router strips visually distinct (different color/badge, show backend name). Merge rule is dumb: the legacy `[8]` array renders slots the router doesn't claim; a router strip with matching index overrides that slot's rendering. Keyboard mute-toggle etc. on a router strip sends `kindToggle`.

## Implementation checklist

- [ ] `router/state.go` — assignState, state store, change notification callback
- [ ] `router/pickup.go` — ported soft-pickup, seeded from `Get`; unit tests covering: below→cross→sync, fast sweep overshoot, fire-and-forget bypass, re-seed on activation
- [ ] `router/feedback.go` — LED writes for Toggles; conservative position writes (or none)
- [ ] `router/poll.go` — visible-assignment polling + `Watcher` consumption
- [ ] `backend/shellexec` — implement `Get` via optional `read-command` (parse first float from stdout); params with read-command become `Readable: true`
- [ ] `daemon/proto.go` — `kindStrips`/`kindSet`/`kindToggle`, `stripWire`/`paramWire`, additive `initialPayload.Strips`
- [ ] `daemon/server.go` — `BroadcastStrips`; handle `kindSet`/`kindToggle` by calling into the router (server holds a router handle; mirror how it holds `disp` today)
- [ ] `daemon/client.go` — decode new kinds, expose to UI
- [ ] `ui/generic_strip.go` + `ui/model.go`/`ui/view.go` — render router strips; route key commands for router strips to `kindSet`/`kindToggle`
- [ ] Tests: proto round-trip for new kinds; ui model handles `stripsMsg`; router toggle flow with a fake backend

## Constraints & risks

- **Two snapshot sources ticking into one TUI** — keep the merge rule dumb (index-based override). Do not attempt to unify the models; unification is Phase 6's deletion.
- **LED contention**: dispatcher and router both write LEDs through the same `midi.Writer`. Safe because a strip belongs to one world (coexistence rule) — assert/log if the router is asked to write a strip the dispatcher owns.
- Do not modify `channelWire`/`snapshotWire` or any legacy payload shape.
- Motor-fader writes: when unsure, don't. A wrong pitch-bend write desyncs the physical fader and confuses pickup.
- The audio path must remain byte-identical in behavior.

## Acceptance criteria

- [ ] `make build && make test` green; `gofmt -l .` clean; old configs load unchanged
- [ ] A shellexec target with a `read-command`: fader must pick up (cross remote value) before controlling; TUI shows synced/unsynced
- [ ] A shellexec target without `read-command`: fader controls immediately (fire-and-forget)
- [ ] Toggle param bound to mute button: press toggles, LED follows, TUI reflects state
- [ ] Router strips visible in TUI, visually distinct; audio strips render exactly as before
- [ ] TUI restart mid-session: `initial` payload includes router strips; no stale rendering

## Verification

1. Standing verification from the overview.
2. Fake-backend script pair: write-command appends to a state file, read-command cats it. Exercise pickup: move fader away, restart daemon (state persists in file), confirm fader must cross the stored value before writes resume.
3. Kill and restart the TUI while a router strip is active — state renders immediately from `initial`.
4. Regression sweep on audio: bind/unbind, mute/solo LEDs, crossfader knob, fader pickup after rebind.
