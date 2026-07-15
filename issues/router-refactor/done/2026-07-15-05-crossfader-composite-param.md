---
id: 05-crossfader-composite-param
status: ready-for-agent
priority: P1
owner: codex
tags: [architecture, router-refactor, phase-5, high-risk]
created_at: 2026-07-11
owner_type: agent
agent_id: codex
closed_at: 2026-07-15
---

# Phase 5 — Crossfader as backend-owned composite parameter; routing inspector as backend view

**Read `tasks/issues/router-refactor/00-overview.md` AND `docs/DAEMON_AND_AUDIO.md` (the whole thing — this phase touches the most fragile subsystem in the repo) first. Requires `04-pipewire-backend` (Phase 4) complete.**

## Context

Everything audio except the crossfader now runs through the router. The crossfader is deliberately last: it is not a scalar param but a **composite** — a knob driving a backend-managed routing structure (null-sink + loopback module graph) with its own lifecycle (creation, startup cleanup, retargeting) and its own TUI view (the routing inspector). The design decision (overview): backends may own opaque composite parameters and contribute backend-specific views via opaque blobs; the kernel never learns what a "sink" is.

Code that moves (ownership move — behavior must stay byte-identical):
- `cmd/smc-mixerd/crossfaders.go` — `crossfaderManager`, `channelCrossfader`, `manageCrossfaders` loop
- `cmd/smc-mixerd/routing_snapshot.go` — routing tree construction
- `dispatcher/knobs.go` — `crossfadeGains` plateau math (knob 0 = only A, 127 = only B, 64 = both full)
- `pipewire/crossfader.go` + module machinery — stays in `pipewire/`, untouched; only its *caller* moves
- IPC: `kindRoutingRequest`/`kindRouting`/`kindRetarget` + `RouteStep`/`RouteBranch`/`RouteNode`/`RoutingSnapshot`/`retargetPayload` in `daemon/proto.go`
- TUI: `ui/routing_view.go`

Invariants that must not change (from `docs/DAEMON_AND_AUDIO.md` and `CLAUDE.md`):
- Module names `smc_<tag>_void`, `smc_<tag>_gain_a`, `smc_<tag>_gain_b`; stale-module cleanup via `CleanupCrossfaderTag` on startup.
- The WirePlumber create→move race handling and the `extras/wireplumber/51-smc-mixer.conf` drop-in interaction.
- Signal chain: `Stream → [fader vol] → NullSink → LoopA → GainSinkA → Loop2A → SinkA` (and B).
- Gate: `make test-pipewire-integration` (requires a live PipeWire session).

## Objective

Crossfade appears to the router as one Continuous param `crossfade` on a pwbackend target; the plateau math, module lifecycle, and retargeting live inside `backend/pwbackend/`; the routing inspector works exactly as today but is served through a generic `kindBackendView` IPC mechanism and rendered by a compiled-in pipewire view in the TUI. The audio-specific routing message kinds are gone from the protocol.

## Design

**Backend side** (`backend/pwbackend/crossfader.go`, `routing_view.go`):
- A rule target whose config declares crossfade (today: `KnobConfig{Type: send, BusA, BusB}`) exposes `crossfade {Continuous, Readable: true}` in addition to `volume`/`mute`. `Set(t, "crossfade", v)` maps v∈[0,1] through the ported `crossfadeGains` plateau math to the two gain-sink volumes (`pipewire.SetCrossfaderGains` path as today, keeping the latest-wins throttle worker semantics from `dispatcher.crossWorkers`).
- The `crossfaderManager` lifecycle (create modules when a crossfade target resolves, cleanup, reattach + SyncIfAble, Stop-LED interactions) moves into pwbackend, triggered by target resolution instead of `manageCrossfaders` polling in main.go. Preserve the reconciliation cadence (currently driven off the 2 s enrichment loop).
- `Viewer` implementation: `View(ctx, "routing", req)` returns the `RoutingSnapshot` JSON (types move to pwbackend, marshalled as opaque blob). `View(ctx, "retarget", {device_key, branch, sink_node_name})` performs retargeting (a command through the view channel is acceptable; alternatively model as `Set` on `crossfade.target_a/b` sub-params — pick whichever is cleaner in code, document the choice).
- `Ext` on crossfade targets carries `{cross_sink_a_name, cross_sink_b_name}` so generic strips can label the knob.

**Protocol** (`daemon/proto.go`, `daemon/server.go`, `daemon/client.go`):

```go
kindBackendViewReq  msgKind = "backend_view_req"  // client → daemon: {backend, view, data json.RawMessage}
kindBackendViewResp msgKind = "backend_view_resp" // daemon → client: {backend, view, data json.RawMessage}
```

- Daemon routes `backend_view_req` to `backends[name].(backend.Viewer).View(...)`.
- **Delete** `kindRoutingRequest`, `kindRouting`, `kindRetarget` and their payload types from `daemon/proto.go` (daemon+TUI ship together; no compat shim).

**TUI**: `ui/routing_view.go` becomes the pipewire backend view — same rendering, but its data arrives as the opaque blob from `backend_view_resp` decoded into pwbackend's types (import the types from `backend/pwbackend` — compiled-in backend views are the agreed design). Retarget keys send a `backend_view_req`.

**Opportunistic fix (in-scope, do it)**: `docs/DAEMON_AND_AUDIO.md` documents routing-churn when crossfader routing is keyed by streamID. Since the keying is being rewritten, anchor routing to device + void sink rather than stream node ID, per the doc's recommendation. If it turns out to be non-trivial (>~a day), split into a follow-up issue instead — do not destabilize the phase for it.

## Implementation checklist

- [ ] `backend/pwbackend/crossfader.go` — moved manager + plateau math + throttle workers; lifecycle on target resolution
- [ ] `backend/pwbackend/routing_view.go` — moved snapshot builder; `Viewer` impl (routing + retarget)
- [ ] `daemon/proto.go`/`server.go`/`client.go` — generic backend-view req/resp; delete routing/retarget kinds and types
- [ ] `ui/routing_view.go` — consume blob; retarget via view request
- [ ] Router/config — crossfade pages become router pages; knob param mapping `{knob: "crossfade"}`; delete dispatcher crossfader wiring (`disp.SetCrossfader`, `CrossfaderController` usage) once no dispatcher page uses crossfade
- [ ] `cmd/smc-mixerd/main.go` — remove `manageCrossfaders` wiring (absorbed into pwbackend)
- [ ] Tests: plateau math (port existing `crossfadeGains` tests), view round-trip over IPC, lifecycle unit tests with a fake pipewire client; `make test-pipewire-integration` green

## Constraints & risks

- **This is the subsystem the survival guide was written about.** Module names, cleanup, `sink.dont.move` behavior, and WP drop-in interaction byte-identical. Diff `pactl list modules short | grep smc_` before/after every manual test.
- The Stop-LED race fix and Reattach+SyncIfAble behavior (commit 8a73fdc, memory notes) must survive the move — find the relevant code paths and port their tests.
- Do not modify `pipewire/crossfader*.go` internals; only their call sites move.
- Retarget mid-playback must work as today (routing inspector → pick new sink → audio follows without stream restart).

## Acceptance criteria

- [ ] `make build && make test && make test-pipewire-integration` green; `gofmt -l .` clean
- [ ] Crossfade knob on a router page: plateau behavior identical (0 → only A, center → both full, 127 → only B); bar/TUI updates immediately
- [ ] Routing inspector opens, renders the full tree, retarget works, all over `kindBackendView`
- [ ] Daemon restart with active crossfader: stale `smc_*` modules cleaned, graph rebuilt, audio resumes
- [ ] `grep -rn 'kindRouting\|kindRetarget' --include='*.go'` returns nothing
- [ ] Module inventory (`pactl list modules short | grep smc_`) identical before/after for the same config

## Verification

1. Standing verification + integration test.
2. Live crossfade session: play audio through a crossfade channel, sweep knob across full range while listening (plateau audible), retarget branch B to another sink mid-playback, `systemctl --user restart smc-mixer` mid-session and confirm clean rebuild.
3. Follow the symptom→cause→fix table in `docs/DAEMON_AND_AUDIO.md` as a checklist of regressions to specifically NOT reproduce.
