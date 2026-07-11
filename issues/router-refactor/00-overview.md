---
id: 00-overview
status: ready-for-agent
priority: P1
owner: claude
tags: [architecture, router-refactor, epic]
created_at: 2026-07-11
---

# Epic: Generalize smc-mixer into a control-surface router

**This is the overview/PRD for the `router-refactor` epic. Read this file FIRST before executing any phase issue (`01-kernel-exec-backend` … `06-delete-dispatcher-config-break`). Execute phases strictly in order; each phase leaves the daemon fully working.**

## Why

The project began as "SMC46 controls PipeWire" and grew around two hardcoded assumptions:

1. **8 channel strips** — `[8]Channel` and friends are value types threaded through `dispatcher/`, `daemon/` (proto, server, client), `ui/`, and both `cmd/` trees.
2. **Audio semantics** — a fader *means* `SetVolume`, a mute button *means* `SetMute` (hardcoded in dispatcher method bodies); the `dispatcher.Channel` struct *is* the audio domain model; IPC payloads are audio DTOs.

The goal: a generic control-surface router. Heterogeneous targets (audio streams, DDC monitor brightness, Home Assistant lamps, arbitrary exec commands) assignable to strips on the same surface. Pages holding arbitrarily many assignments, windowed/scrolled onto the physical strips. The surface itself generalized: SMC46 is the first surface descriptor; a custom board with many LEDs is planned, so strip count and control layout are data, not type structure.

## Decisions already made (do not relitigate)

- **Strangler, in-place.** Kernel built inside this repo. The daemon keeps working at every step; audio migrates incrementally.
- **Opaque extension payloads.** IPC carries a generic strip/target model plus backend-namespaced opaque JSON blobs (`Ext`); the TUI has compiled-in backend-specific views (the routing inspector becomes the PipeWire backend's view). The kernel and protocol stay audio-free.
- **Milestone 1 = exec backend end-to-end** (Phase 1), proving surface→router→backend with audio untouched.
- **The crossfader survives** as a backend-owned composite parameter with its full module-graph lifecycle and its own TUI view. It must not be flattened to a scalar.
- **Per-target feedback capabilities**: params declare `Readable` / `Push`; fire-and-forget is legitimate. Pickup mode generalizes to "absolute control vs remote state".
- **The `[8]` dies by deletion, not conversion.** The dispatcher IS the 8. The router is slice-native from day one; a parallel generic IPC message family runs beside the legacy snapshot; the legacy path is deleted in Phase 6 when nothing uses it. Never convert dispatcher internals to slices.
- **Do NOT build on the `advancedSpec` seam.** `config.AdvancedConfig`/`ControlConfig` and `dispatcher/advanced.go` stubs are log-only and encode the wrong shape (a *mode* per audio device, not an *assignment* per strip). They get deleted in Phase 4.
- **One explicit config break, at the very end** (Phase 6), with a MIGRATION.md. Phases 1–5 are config-additive; existing `config.yaml` files must keep loading unchanged.
- Daemon and TUI always ship from the same commit; `versionMismatch` detection already exists in `ui/model.go`. Adding/removing IPC message kinds between phases is therefore safe. Config compatibility (until Phase 6) and PipeWire module-graph behavior (always) are the compatibility surfaces that matter.

## Target vocabulary & package layout

Flat top-level packages, matching repo convention (no `core/` umbrella):

```
surface/            Descriptor, ControlSpec, Event, FeedbackWriter, Surface   (no midi imports)
surface/smc46/      adapter wrapping midi.Listener/Writer/classify into a Surface
backend/            Backend, TargetID, TargetInfo, ParamSpec, Value; optional Watcher/Viewer
backend/shellexec/  exec backend (Phase 1)
backend/pwbackend/  PipeWire backend (Phases 4–5), wraps pipewire/ + streams/
router/             Assignment, Page, Router, per-assignment pickup state
```

`midi/`, `pipewire/`, `streams/` survive unchanged as driver libraries *under* the new packages. `audio/` (NodeKind) eventually becomes internal to `backend/pwbackend`.

Core interface sketches (refine as needed during implementation, but keep the shape):

```go
// surface/surface.go
type ControlKind uint8 // Absolute (fader), Relative (encoder), Momentary (button)
type Role string       // "fader", "knob", "rec", "solo", "mute", "stop", plus globals

type ControlSpec struct{ Role Role; Kind ControlKind; Bits int }
type Descriptor struct {
    Name     string
    Strips   int          // replaces the hardcoded 8 downstream
    Controls []ControlSpec // per-strip
    Globals  []ControlSpec // transport/page/nav buttons
}
type Event struct {
    Strip   int     // -1 for globals
    Role    Role
    Value   float64 // 0..1 for Absolute
    Delta   int     // for Relative
    Pressed bool    // for Momentary
}
type FeedbackWriter interface {
    SetLED(strip int, role Role, on bool)
    SetPosition(strip int, role Role, v float64) // motorized faders — see LEDWriter caution
    SetGlobalLED(role Role, on bool)
}
type Surface interface {
    Descriptor() Descriptor
    Run(ctx context.Context, events chan<- Event) error
    Feedback() FeedbackWriter // nil-safe when disconnected
}

// backend/backend.go
type TargetID string // namespaced: "pipewire:stream/firefox", "exec:brightness"
type ParamKind uint8 // Continuous, Toggle, Trigger, Composite
type ParamSpec struct{ ID string; Kind ParamKind; Readable, Push bool }
type TargetInfo struct {
    ID     TargetID
    Label  string
    Params []ParamSpec
    Ext    json.RawMessage // opaque, backend-namespaced; TUI backend views decode it
}
type Value struct{ F float64; B bool }
type Backend interface {
    Name() string
    Targets(ctx context.Context) ([]TargetInfo, error)
    Set(ctx context.Context, t TargetID, param string, v Value) error
    Get(ctx context.Context, t TargetID, param string) (Value, bool, error)
}
// optional, via type assertion:
type Watcher interface{ Watch(ctx context.Context, ch chan<- []TargetInfo) }
type Viewer interface{ View(ctx context.Context, view string, req json.RawMessage) (json.RawMessage, error) }

// router/router.go
type Assignment struct {
    Label  string
    Target backend.TargetID
    Params map[surface.Role]string // fader→"volume", knob→"crossfade", mute→"mute"
}
type Page struct {
    Name        string
    Button      surface.Role
    Assignments []Assignment // any length; windowed onto Descriptor.Strips
    Offset      int          // scroll position
}
```

## Phase sequence

| Issue | Phase | One-liner |
|---|---|---|
| `01-kernel-exec-backend` | Kernel skeleton + exec backend | Fader runs `ddcutil setvcp 10 <n>`; audio untouched |
| `02-state-feedback-pickup-ipc` | State, feedback, pickup, generic IPC | Router strips get LEDs, pickup, TUI visibility |
| `03-pages-scrolling` | Pages & scrolling | More assignments than strips; windowing |
| `04-pipewire-backend` | PipeWire backend; simple pages migrate | Audio streams become Targets (highest risk) |
| `05-crossfader-composite-param` | Crossfader + routing inspector move | Composite param + backend view |
| `06-delete-dispatcher-config-break` | Delete dispatcher; kill `[8]`; config break | One deletion PR + MIGRATION.md |

## Coexistence rules (apply throughout Phases 1–5)

- **A strip belongs to one world**: either audio-bound via the dispatcher or router-assigned. Never both. Documented constraint, not runtime arbitration (until Phase 3 page arbitration, which is only about global buttons).
- The tee point is `routeMIDI` in `cmd/smc-mixerd/main.go` — the router receives a copy of all events but acts only on strips with assignments under the active page.
- Keep the crossfader/WirePlumber machinery byte-identical until Phase 5, and even there only ownership moves: module names (`smc_<tag>_void`, `smc_<tag>_gain_a/b`), startup `CleanupCrossfaderTag`, and the `extras/wireplumber/51-smc-mixer.conf` interaction must not change behavior.

## Standing verification (every phase)

```bash
make build && make test
gofmt -l .            # must be empty on touched files
systemctl --user restart smc-mixer && pgrep -c smc-mixerd   # must print 1
```

Then manually confirm existing audio strips behave identically: fader pickup, mute/solo LEDs, crossfader knob, TUI rendering. Read `docs/DAEMON_AND_AUDIO.md` before touching anything near the crossfader or daemon lifecycle.

## Documentation duties

- Phase 1 creates `CONTEXT.md` at the repo root with the Surface/Backend/Target/Parameter/Assignment/Page vocabulary, and `docs/adr/0001-router-beside-dispatcher.md` recording: router built beside dispatcher (not on advancedSpec); `[8]` dies by deletion not conversion.
- Phase 4 extends `CONTEXT.md` with target-resolution/solo-group vocabulary.
- Phase 6 ships `MIGRATION.md` for the config break and updates `CLAUDE.md` architecture section.

## Commit conventions

Conventional prefixes (`feat:`, `refactor:`, `chore:`), small reviewable commits, `gofmt` on all touched files. One branch per phase (`feat/router-phase-N`) is sensible but not mandated.
