---
id: 05-crossfader-composite-param
status: open
priority: P1
owner: human
tags: [architecture, router-refactor, phase-5, high-risk]
created_at: 2026-07-11
owner_type: human
agent_id: null
closed_at: null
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

## Reopened — live acceptance failures (2026-07-15)

The ownership refactor and automated tests are substantially implemented, but this issue is **not done**. Repeated live testing exposed failures across the PipeWire/WirePlumber lifecycle that were not covered by the original unit/integration seams:

- **Only headphones initially had audio.** The intended graph and both gain nodes existed, but the audible Zen stream bypassed `smc_firefox_void` and remained connected directly to the default Bluetooth sink. A different idle Zen stream was inside the graph, so the routing inspector looked healthy while the audible tab was uncontrolled.
- **Gain state was initially misleading.** Gain A/B could show internal 100% while the live gain nodes were missing or had different volumes. The routing view also used the enriched/blacklisted stream list, which hid `smc_*` nodes from live inspection.
- **Browser multi-stream selection was sticky.** Resolution remained attached to an old/idle tab merely because its node still existed. A simultaneously active matching Zen stream could bypass the graph. Matching application streams need device-owned graph membership rather than single ephemeral-stream ownership.
- **WirePlumber target metadata was written with the wrong identity.** `target.object` was temporarily set from PipeWire `object.id` (for example `122`) rather than `object.serial` (for example `1854155`). WirePlumber later cleared/restored the target to `-1`, moving Zen back to the headphones and making the TUI assignment blink. The live experiment showed that a correct `Spa:Id` serial plus the explicit sink-input move remains stable through the delayed restore window.
- **WirePlumber restart invalidated daemon graph state.** WirePlumber crashed in the Bluetooth LDAC encoder during testing. Its restart destroyed module-backed crossfader nodes while the daemon retained stale module IDs. The backend needs to detect missing void/gain nodes and rebuild rather than trust cached graph state.
- **The router page/control path was initially confused with routing failure.** The applications page must own strip 3 before knob events reach `crossfade`. Live instrumentation proved the knob and router eventually worked (gain B changed), but only after separating this from the stream-routing failure.
- **The TUI continuously blinked.** First it repainted at 20 Hz because the PipeWire watcher published full target snapshots every 50 ms. After removing that path, it still blinked at the two-second reconciliation cadence because unchanged target snapshots were republished and rule targets came from nondeterministic map iteration. Deterministic ordering and unchanged-snapshot suppression have been attempted, but require fresh live confirmation.
- **Track changes interrupt the crossfader.** On browser track/stream replacement, control can stop until reconciliation attaches the replacement stream. The reconciliation interval has been reduced from two seconds to 500 ms and multi-stream attachment logic added, but seamless track-change behavior has not passed live acceptance.
- **Daemon process hygiene complicated validation.** An orphaned `smc-mixerd` repeatedly held the singleton lock while systemd units exited successfully, causing installed fixes not to run. Every live gate must verify both `systemctl --user is-active smc-mixer` and exactly one managed `smc-mixerd` process.

### Current live acceptance still required

- No visible TUI blinking while the applications/router page is idle or while turning the knob.
- Audible full sweep: left only A, center both full, right only B, including the Ryzen speaker branch.
- Change tracks/tabs repeatedly and confirm the new audible stream stays in `smc_firefox_void`, retains the crossfade value, and never falls back to headphones.
- Restart `smc-mixer.service` and WirePlumber independently with active playback; confirm automatic graph rebuild and stable serial-based `target.object` metadata.
- Retarget branch B mid-playback and confirm uninterrupted audio.
- Re-run `make test-pipewire-integration` in an isolated live graph; the system daemon can otherwise contaminate its synthetic sinks through flat-volume behavior.

Do not close this issue again based only on Go tests, graph inventory, or a briefly successful manual move. The complete live sequence above must pass without recovery steps.
