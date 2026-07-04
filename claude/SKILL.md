---
name: lucid-rhythms
description: 'Skill for Lucid Rhythms — Web Audio node-graph synthesizer. Use when working on audio engine, node definitions, visual viewport, presets, or graph editing.'
---

# Lucid Rhythms — Node Graph v7

## Overview

Single-file HTML app: a generative music visualizer built as a node-graph editor.
Users connect nodes (Sources → Processors → Sinks) to create polyrhythmic sequences with synthesized audio and real-time Canvas 2D visuals.

**Stack:** Vanilla JS, Web Audio API, Canvas 2D, SVG, Pointer Events. No frameworks, no bundlers.

**File:** `node-graph-v7.html` (~1293 lines)

---

## Audio Engine (`bus` object, lines 146–311)

Sealed audio bus wrapping an `AudioContext`. 5 synthesis layers:

| Layer | Function | Type |
|-------|----------|------|
| Marimba | `bus.playMarimba(freq, vel, time, depth)` | FM synth (carrier + modulator 1:1, lowpass) |
| Bell | `bus.playBell(freq, vel, time)` | FM synth (modulator 1:7, inharmonic, long release) |
| Bass | `bus.playBass(freq, vel, time)` | Sine + waveshaper (tanh saturation) |
| Pad | `bus.startPad(rootFreq)` → `setPadIntensity(v)` → `stopPad()` | 3 detuned sines + LFO filter sweep |
| Noise | `bus.startNoise()` → `setNoiseIntensity(v)` → `stopNoise()` | Pink noise (Voss-McCartney algorithm) + bandpass + LFO |

### Key patterns

- **Lookahead scheduling:** `LOOKAHEAD = 0.12s`. Trigger events carry `.time` in audio clock seconds. All sinks use `AudioNode.start(time)` for sample-accurate timing.
- **Cleanup:** `bus.cleanup(nodes, stopAt)` schedules `.stop()` and deferred `.disconnect()` to prevent memory leaks.
- **Reverb send:** Procedural impulse via `makeIR(duration, decay)` — stereo white noise × exponential decay. Dry/wet via `reverbGain.gain`.
- **Activity:** `bus.activity()` returns 0..1 density based on note count in last 3 seconds. Used by `ACTIVITY` node.

### Pad & Noise lifecycle

Both are continuous: created once via `start*()`, intensity modulated via `set*Intensity()`, stopped via `stop*()`. Always call `bus.stopPad()` / `bus.stopNoise()` on preset change or graph clear.

---

## Node Graph Model (lines 343–593)

### Definitions (`DEFS` map)

Each node type is an entry in `DEFS`:

```js
DEFS = {
  typeName: {
    title, color,               // UI display
    ins: { portName: "notes"|"trig"|"value" },
    outs: { portName: "notes"|"trig"|"value" },
    params: [{ k, label, type, min, max, step, v, opts? }],
    eval(n, t, inp) → { outs },
    dispose(n)?,                // called on node removal
    meter?                      // show live value in UI
  }
}
```

**Categories:**

| Group | Nodes |
|-------|-------|
| Sources | `scale`, `drift`, `lfo`, `activity` |
| Processors | `remap`, `assign`, `humanize`, `prob`, `echo`, `ringfilter`, `transpose` |
| Audio Sinks | `marimba`, `bell`, `bass`, `pad`, `noise`, `master` |
| Visual Sinks | `glow`, `trail`, `hue`, `style`, `shape`, `links`, `particles` |

### Port types

- **`notes`** — array of frequencies (Hz). Produced by `scale`, consumed by `assign`.
- **`trig`** — array of trigger events: `{ ring, of, time, vel, freq }`. Produced by `drift` & processors, consumed by audio sinks.
- **`value`** — single float 0..1. CV-like modulation. Produced by `lfo`/`activity`/`remap`, consumed by visual sinks and some audio sinks (`bright`, `intensity`).

### DAG Evaluation (`evalGraph`, line 576)

Topological sort via memoization + cycle detection:
1. Find sink nodes (no outs).
2. Walk upstream recursively, caching results per node.
3. Skip cycles (return `{}`).
4. Always eval `drift` nodes even if not connected (needed for viewport).

### Drift node (clock, line 353)

The heart of polyrhythm generation:
- `rings`: number of orbiting balls (2..24).
- `lines`: trigger lines crossing the orbit (1..6).
- `period`: base orbital period (seconds).
- `drift %`: period multiplier per ring (0..20%).
- Each ring generates triggers when crossing phase = `j/lines`.
- Uses lookahead scanning from `lastScan` to `horizon`.

### Undo/Redo (line 622)

History stack of full JSON snapshots. `Ctrl+Z` undo, `Ctrl+Shift+Z` redo. Also serializable for save/load.

---

## Visual Viewport (`vp` object, lines 870–1009)

Canvas 2D rendering loop at 60fps.

**Modes:**
- `rings` (default) — concentric orbits, balls at phases
- `pendulum` — horizontal sinusoids in vertical column
- `dna` — vertical columns with mirrored y-axis

**Visual controls:**
- `glow` — halo radius + ring outline opacity
- `trail` — fade alpha for motion blur
- `hueShift` — base hue offset
- `links` — polyline connecting consecutive balls
- `particlesAmt` — particle burst on trigger
- `shape` — circle / triangle / square

**Drawing:** Radial gradient halos per ball + fill shape. Trigger lines overlay. Particles system with velocity decay.

---

## Presets (lines 646–852)

`PRESETS` map: `calm`, `hoatau`, `deep`, `musicbox`, `thien`, `default`, `rain`.

Each is a function that clears the graph and rebuilds nodes + connections programmatically. Preset switch via `<select>` menu calls `bus.stopPad()`, `bus.stopNoise()`, then `PRESETS[val]()`, `clockId++`.

---

## Coding Conventions

- `"use strict"` throughout
- camelCase identifiers
- No external dependencies
- Audio nodes always scheduled with explicit stop time + cleanup
- DOM built via `document.createElement` (no innerHTML except simple cases)
- Deterministic random via `hashInt` (mulberry32-style)
- All state in `nodes` Map, `edges` array, `view` object, `history` stack

---

## Error Handling

- AudioContext may be suspended (iOS, inactive tab) — `playBtn` toggle handles resume/suspend
- Invalid JSON on load → `alert("File JSON không hợp lệ")`
- Cycle detection in graph eval (returns `{}`)
- Edge cases: empty graph, disconnected nodes, missing port connections
