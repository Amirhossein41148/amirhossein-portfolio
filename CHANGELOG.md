# Changelog

## v1.1 — functional fixes & deployment portability

A maintenance release: no content, visual or layout changes. Everything below
is a behaviour fix backported from the Professional Edition's audit, plus
deployment portability hardening.

### Mobile
- **Minimap no longer covers the top nav buttons.** The radar sat at a fixed
  `top: 92px` under the top bar, but the wrapped mobile bar is ~230px tall, so
  the map landed on the SKILLS / EXPERIENCE / CONTACT buttons. It now lives in
  the free bottom-right corner on phones (joystick owns bottom-left), in both
  portrait and landscape, and the top bar stacks above it.
- **Panel close (✕) works again on phones.** The panel started at 104px while
  the wrapped top bar is up to ~200px tall, so the ✕ sat under the bar and taps
  hit the bar instead. While a panel is open at ≤900px the bar now collapses to
  its logo row, and the phone panel top offset is 64px.

### Navigation & panels
- **A nav click / number key no longer closes the panel it just opened.**
  Teleports claim their destination and proximity stays hands-off until the
  player walks >2 units from the landing spot (`navHold`).
- **Zone enter/leave hysteresis** (enter at `radius`, leave at `radius + 1.5`)
  stops panel flicker when standing on a zone edge.
- **A panel closed by hand (✕) stays closed** while you remain in its zone;
  it can reopen only after you have fully left the zone.

### Audio
- **Android unlock fixed.** The music button painted from a sticky flag set by
  the first touch of any kind; a context created on `touchstart` is routinely
  born suspended, so the music stayed silent. Unlock now listens only to valid
  activations (`touchend`, `pointerup`, `click`, `keydown`), keeps listening
  until the context is really `running`, and the button paints from the real
  context state. iOS `interrupted` recovers via `statechange` /
  `visibilitychange`. The synth engine and the music itself are unchanged.

### Graphics robustness
- **Context loss after the first frame is no longer fatal-looking.** It shows
  a non-fatal toast ("Graphics paused — reconnecting…"), hides on restore, and
  offers a reload button if the context is still gone after 5s. Boot-time
  failures keep the existing error path.
- **Init listeners are registered once** (`_bound` guard): the low-tier retry
  no longer stacks duplicate resize / context handlers.

### Fonts
- **Zone labels and card art no longer bake in a fallback font.** Boot waits
  (max 2.5s) for Orbitron/Rajdhani before the first paint, and zone label
  textures re-render on `document.fonts.ready`.

### Deployment portability
- Added `.nojekyll`.
- Every local `href`/`src` in `index.html` is now explicitly `./`-relative, so
  the same build runs at a domain root and under any subpath.
