---
id: 03-pages-scrolling
status: done
priority: P1
owner: codex
tags: [architecture, router-refactor, phase-3]
created_at: 2026-07-11
owner_type: agent
agent_id: codex
closed_at: 2026-07-11
---

# Phase 3 — Pages and scrolling in the router

**Read `tasks/issues/router-refactor/00-overview.md` first. Requires `02-state-feedback-pickup-ipc` (Phase 2) complete.**

## Context

The router currently has one implicit page of assignments keyed by physical strip. The end-state model is: a **Page** is an ordered list of assignments of *any* length, windowed onto the surface's strips with a scroll **Offset**. Building this now — before the audio migration — means Phase 4 becomes "make pages of pipewire assignments" instead of inventing paging mid-migration.

Existing page machinery to be aware of (NOT migrated in this phase — it keeps running for audio):
- `config.PageConfig` (`config/types.go`): legacy audio pages with `Button` + `Faders/Knobs/Channels map[int]*string`.
- `dispatcher.activePage` + `OnGlobal` + `pageChangeCallback` (`dispatcher/types.go`, `dispatcher/global.go` or similar — locate at implementation time), and page application in `cmd/smc-mixerd` (`applyBindings`, `clearPageAssignments` — locate via grep).
- Global/transport buttons: `midi.GlobalAction` in `midi/classify.go` already emits `ActionUp/Down/Left/Right` (currently used for TUI navigation) plus Play/Pause/Record/Previous/Next with LEDs (`globalLEDActions` in `dispatcher/types.go`).

## Objective

Router pages from config: named pages, activated by a global button, holding arbitrarily many assignments; Up/Down (or Left/Right) scrolls the window when a router page is active; page switch and scroll correctly re-seed pickup and redraw LEDs; the TUI shows the active router page, its window position, and off-window assignments.

## Design

**`router/page.go`**:
- `Page{Name, Button surface.Role, Assignments []Assignment, Offset int}` (from overview).
- Window mapping: physical strip `s` (0..Strips-1) ↔ assignment index `Offset + s`. Scroll clamps to `max(0, len(Assignments) - Strips)`.
- On page activation or scroll: for every assignment entering the window — reset pickup (`synced = false`), seed remote value via `Get` (async, don't block the event loop), write Toggle LEDs; for assignments leaving the window — clear that strip's LEDs (only router-owned strips!).
- Page state (active page, offset) is router-owned and included in the strips broadcast (extend `stripWire` batch with a small header: `{page, offset, total}` — additive).

**Button arbitration — the ugliest coexistence point. Contain it entirely in `routeMIDI` (`cmd/smc-mixerd/main.go`):**
- A `GlobalMsg` press goes to the router **iff** its action names a router page's `Button` or is a scroll action while a router page is active. Otherwise it goes to `disp.OnGlobal` exactly as today.
- Never let both the router and `dispatcher.OnGlobal` see the same press.
- Router page LEDs: the router lights its page button via `FeedbackWriter.SetGlobalLED`; the dispatcher continues to own LEDs for its pages. Since a given button belongs to exactly one world (validated at config load — a button may not appear in both `pages:` and `router.pages:`), there is no LED contention.
- Scroll buttons: reuse Up/Down while a router page is active; when a dispatcher page is active they keep their current meaning. Route the decision on "is a router page active" through a single router method (`rt.ActivePage() bool`) checked in `routeMIDI`.

**Config** (`config/types.go`, additive):

```yaml
router:
  pages:
    - name: lights
      button: play          # global button role; must not collide with legacy pages
      assignments:
        - { target: "exec:desk-lamp",  params: { fader: "brightness", mute: "power" } }
        - { target: "exec:shelf-lamp", params: { fader: "brightness", mute: "power" } }
        # ... any number
```

Phase 1's flat `router.assignments` map becomes the implicit "main" router overlay; keep it working (it's additive config from one phase ago, cheap to preserve until Phase 6 unifies).

**TUI**: show active router page name + `offset/total` indicator; render the windowed assignments on their strips; optionally a dim list of off-window assignment labels. Scroll state arrives via the strips broadcast header.

## Implementation checklist

- [ ] `router/page.go` — Page model, window math, activation/scroll transitions with pickup re-seed + LED redraw
- [ ] `router/router.go` — active-page tracking, `ActivePage()`, scroll handling for Up/Down events
- [ ] `cmd/smc-mixerd/main.go` — `routeMIDI` arbitration (router page buttons + scroll vs `disp.OnGlobal`); keep the decision logic in one small function with a unit test
- [ ] `config/types.go` + validation — `router.pages`; reject button collisions with legacy `pages:`; reject unknown targets
- [ ] `daemon/proto.go` — strips broadcast header `{page, offset, total}` (additive)
- [ ] `ui/` — page indicator + windowed rendering + off-window hint
- [ ] Tests: window math (offset clamping, strips>assignments, assignments>strips), transition pickup-reset, arbitration function (router page button / dispatcher page button / scroll in each mode)

## Constraints & risks

- **Two page systems share five transport buttons.** All arbitration lives in `routeMIDI`; no arbitration logic in dispatcher or router. Config validation guarantees button disjointness.
- Page switches must not leak LED state: entering a router page redraws all router-owned strip LEDs; leaving it must restore/clear only what the router touched. The dispatcher already redraws its own LEDs on its page changes — verify, don't assume (grep for the page-change LED path).
- Scroll + pickup interaction: a fader that was synced to assignment A must NOT keep writing to assignment B after a scroll. Pickup state is per-assignment (Phase 2 design); the strip→assignment remap on scroll is the reason.
- TUI `ActivePage` display must understand both namespaces (legacy string page vs router page) without conflating them.
- Audio path behavior byte-identical; old configs load unchanged.

## Acceptance criteria

- [ ] `make build && make test` green; `gofmt -l .` clean
- [ ] A router page with more assignments than strips (e.g. 12 exec targets on 8 strips): activation shows first 8; Up/Down scrolls; TUI indicator correct
- [ ] After scrolling, moving a fader controls the newly-windowed assignment only, and only after pickup (for readable params)
- [ ] Legacy audio pages still switch via their buttons, unaffected
- [ ] Pressing a router page button never reaches `dispatcher.OnGlobal` and vice versa (add a debug log to prove during verification, may remove after)

## Verification

1. Standing verification from the overview.
2. Config with 12 fake exec targets (logging scripts writing to distinct files); walk the whole page via scroll, touch each fader, confirm each log file receives only its own strip's values.
3. Rapid page flapping (router page ↔ audio page ↔ router page): LEDs end in a consistent state; no stale blink goroutines or orphan LED writes.
4. Regression sweep on audio incl. legacy page switching.
