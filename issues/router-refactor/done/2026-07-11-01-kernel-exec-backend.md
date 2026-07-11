---
id: 01-kernel-exec-backend
status: done
priority: P1
owner: codex
tags: [architecture, router-refactor, phase-1]
created_at: 2026-07-11
owner_type: agent
agent_id: codex
closed_at: 2026-07-11
---

# Phase 1 — Kernel skeleton + exec backend end-to-end (Milestone 1)

**Read `tasks/issues/router-refactor/00-overview.md` first** for vocabulary, interface sketches, decisions, and coexistence rules.

## Context

First vertical slice of the router refactor. Introduces the kernel packages (`surface/`, `backend/`, `router/`) and proves them with the trivial backend: a fader or knob assigned to an exec target runs a shell command with the value substituted (canonical example: `ddcutil setvcp 10 {{value}}` for monitor brightness). The existing audio path (dispatcher → pipewire) is **completely untouched** — additive code only.

Key prior findings you should verify but not rediscover:
- `midi/` is already target-agnostic: `midi.Msg` sum type (`FaderMsg{Channel, Value}`, `KnobMsg{Channel, Delta}`, `ButtonMsg{Channel, Kind}`, `GlobalMsg{Action}`) in `midi/msg.go`; SMC46 layout knowledge lives only in `midi/classify.go`; LED writing in `midi/writer.go`.
- The natural tee point is `routeMIDI` in `cmd/smc-mixerd/main.go`, which already fans out `GlobalMsg` vs. channel messages.
- **Do NOT build on `dispatcher/advanced.go` / `config.AdvancedConfig` / `ControlConfig`.** They are log-only stubs with the wrong shape. Leave them alone in this phase (deleted in Phase 4).

## Objective

A strip on the SMC46 can be assigned (via config) to an exec target. Moving that strip's fader (or turning its knob) executes the configured command with the normalized value. Audio strips are unaffected. `make build && make test` green; existing configs load unchanged.

## Design

New packages (interface shapes in the overview — keep them, adjust details pragmatically):

- **`surface/`** — types only this phase: `Descriptor`, `ControlSpec`, `ControlKind`, `Role`, `Event`, `FeedbackWriter`, `Surface`. No midi imports.
- **`surface/smc46/`** — adapter implementing `surface.Surface` over the existing `midi` package:
  - `Descriptor()`: Name "SMC46", Strips 8 (this is now the ONLY place 8 appears as surface data), per-strip controls: fader (Absolute, 14-bit), knob (Relative), rec/solo/mute/stop (Momentary); globals from `midi.GlobalAction`.
  - Translation function `EventFromMsg(midi.Msg) (surface.Event, bool)`: `FaderMsg` → `{Strip, Role: "fader", Value: float64(v)/16383}`; `KnobMsg` → `{Strip, Role: "knob", Delta}`; `ButtonMsg` → `{Strip, Role: <kind>, Pressed: true}`; `GlobalMsg` → `{Strip: -1, Role: <action>}`.
  - This phase the adapter does NOT own the device loop; `cmd/smc-mixerd` keeps its existing MIDI wiring and just converts messages at the tee. A full `Surface.Run` implementation can be stubbed or minimal. Wrap `midi.Writer` as `FeedbackWriter` but leave it unused.
- **`backend/`** — the `Backend`/`TargetInfo`/`ParamSpec`/`Value` types and `Watcher`/`Viewer` optional interfaces.
- **`backend/shellexec/`** (named to avoid `os/exec` clash) — targets from config. `Set` runs the command with the value substituted (`{{value}}` placeholder and/or `SMC_VALUE` env var; scale via optional min/max in target config, format as integer when `scale` is integral). **Must** use a latest-wins single-inflight worker per (target,param): a fader sweep emits hundreds of events and `ddcutil` takes ~200 ms. Copy the pattern from `dispatcher/faders.go` (`runVolWorker` and the size-1 channel buffers in `dispatcher/types.go`) — do not import dispatcher, reimplement the ~20-line pattern.
  - `Get`: optional per-target `read-command`; if absent, params are `Readable: false` (fire-and-forget). Fine to leave `Get` unimplemented (`return Value{}, false, nil`) this phase if no read-command configured.
- **`router/`** — minimal: holds `map[string]backend.Backend`, one implicit page of `Assignment`s keyed by physical strip index, `HandleEvent(surface.Event)` that looks up the assignment, maps `Role` → param via `Assignment.Params`, converts the event (Absolute → `Value{F}`, Relative → accumulate 0–127 like `dispatcher.clampKnob` then normalize, Momentary → toggle later; this phase Continuous params only), and calls `backend.Set`. No feedback, no pickup, no state broadcast yet.

Config (additive — old YAML must load unchanged), in `config/types.go` + `config/load.go`/`validate.go`:

```yaml
exec:
  brightness:
    label: "Monitor brightness"
    command: "ddcutil setvcp 10 {{value}}"
    scale: [0, 100]        # optional; default 0..1 float
    # read-command: "..."  # optional; enables Readable later

router:
  assignments:
    "3": { target: "exec:brightness", params: { fader: "value" } }
```

## Implementation checklist

- [ ] `surface/surface.go` — vocabulary types (no deps beyond stdlib)
- [ ] `surface/smc46/smc46.go` — Descriptor + `EventFromMsg` translation + FeedbackWriter wrapper over `*midi.Writer`
- [ ] `backend/backend.go` — Backend/TargetInfo/ParamSpec/Value/Watcher/Viewer
- [ ] `backend/shellexec/shellexec.go` — config-driven targets, latest-wins worker per param, `{{value}}`/env substitution via `os/exec`
- [ ] `router/router.go` — assignment lookup + event conversion + Set dispatch; knob accumulator
- [ ] `config/types.go` — `Exec map[string]ExecTargetConfig`, `Router RouterConfig{Assignments map[string]AssignmentConfig}`; validation (assignment target must reference an existing exec key; strip index within 0..7 for now — validated against the surface descriptor, not a literal)
- [ ] `cmd/smc-mixerd/main.go` — construct `shellexec` backend + router from config; in `routeMIDI`, convert each `midi.Msg` via `smc46.EventFromMsg` and tee to `router.HandleEvent` (non-blocking; router must never stall the dispatcher path)
- [ ] Unit tests: event translation (fader 0/8191/16383 → 0/0.5/1.0), knob accumulation, shellexec substitution + latest-wins coalescing (use a fake command / script), router assignment lookup
- [ ] `CONTEXT.md` (repo root, new): Surface/Backend/Target/Parameter/Assignment/Page vocabulary definitions
- [ ] `docs/adr/0001-router-beside-dispatcher.md` (new): records "router built beside dispatcher, not on advancedSpec" and "`[8]` dies by deletion, not conversion" with rationale
- [ ] `config-example.yaml` — document the new `exec:`/`router:` sections

## Constraints & risks

- A strip that is both audio-configured and router-assigned is user error: document in `config-example.yaml`; a validation warning (not error) is acceptable.
- Exec commands come from the user's own config — no injection concern (personal tool), but never interpolate live stream names or other runtime strings into commands.
- The router tee must not block or slow the dispatcher hot path (fader latency is user-perceptible). Hand events to the router via a buffered channel or direct non-blocking call into per-param workers.
- Do not touch: `dispatcher/`, `daemon/proto.go`, `ui/`, `pipewire/`, `streams/`.

## Acceptance criteria

- [ ] `make build && make test` green; `gofmt -l .` clean
- [ ] Existing config (no `exec:`/`router:` sections) loads and daemon behaves exactly as before
- [ ] With the example config: sweeping strip 3's fader runs the command with scaled values; commands are coalesced (latest-wins), never queued unboundedly
- [ ] Audio strips (all others) unaffected: pickup, mute/solo, crossfader all work
- [ ] Exec strips are invisible in the TUI this phase — expected and acceptable
- [ ] CONTEXT.md and ADR 0001 exist

## Verification

1. Standing verification from the overview (build/test/restart/singleton check).
2. Add an exec target pointing at a logging script (e.g. `sh -c 'echo "$(date +%s%N) {{value}}" >> /tmp/smc-exec-test.log'`), assign strip 7, sweep the fader fast; inspect the log: values monotonic-ish, count far below MIDI event count (coalescing works), last value matches final fader position.
3. If a DDC-capable monitor is available: `command: "ddcutil setvcp 10 {{value}}"`, `scale: [0, 100]` — brightness follows the fader.
4. Regression: bind an audio stream to another strip via the TUI, verify volume control + LEDs unchanged.
