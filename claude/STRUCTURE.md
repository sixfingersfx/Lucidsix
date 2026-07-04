# Lucid Rhythms — Project Structure

```
node-graph-v7.html          # Single-file app (~1293 lines)
├── HTML (~50 lines)
│   ├── <head>              # CSS variables, dark theme, port/panel styling
│   ├── <header>            # Controls: play, preset, save/load, add node
│   ├── #main
│   │   ├── #viewport       # Canvas 2D rendering (visual output)
│   │   └── #paneWrap       # Node editor (DOM nodes + SVG wires)
│   └── #palette            # Node palette (search + category list)
│
├── CSS (~80 lines)
│   ├── :root               # CSS vars: bg, panel, accent, wire colors
│   ├── header              # Button, select, group layout
│   ├── #viewport           # Canvas sizing
│   ├── #paneWrap           # Grid background, pan cursor
│   ├── .node               # Node cards: head, body, row, port, params
│   ├── .wire               # SVG wire styles
│   └── #palette            # Floating palette: search, list, items
│
└── JavaScript (<script>, inline, ~1150 lines)
    ├── Utilities (2 lines)
    │   ├── clamp(v, a, b)
    │   └── hashInt(i)
    │
    ├── Audio Bus (lines 146–311)
    │   ├── bus.init()              # AudioContext, compressor, master, reverb
    │   ├── bus.makeIR()            # Procedural reverb impulse
    │   ├── bus.cleanup()           # Schedule stop + disconnect
    │   ├── bus.markNote()/activity() # Density tracking
    │   ├── bus.setReverbWet/size/master()
    │   ├── bus.playMarimba()       # Layer 1: FM synth
    │   ├── bus.playBell()          # Layer 2: Inharmonic FM
    │   ├── bus.playBass()          # Layer 3: Saturated sine
    │   ├── bus.start/stopPad()     # Layer 4: Detuned pad
    │   └── bus.start/stopNoise()   # Layer 5: Pink noise
    │
    ├── Scales & Pitch (lines 313–335)
    │   ├── SCALES                  # pentatonic, minor, major, japanese
    │   ├── ROOTS                   # C D E F G A = 261.63..440
    │   ├── buildScaleFreqs()       # Generate scale frequency array
    │   └── pickFreq()              # Consonance rules: slow=5th, fast=triad
    │
    ├── Audio Clock (lines 337–340)
    │   ├── clockId                 # Incremented on preset/time reset
    │   ├── now()                   # audioCtx.currentTime || performance fallback
    │   └── LOOKAHEAD = 0.12s
    │
    ├── Node Definitions — DEFS (lines 343–549, ~210 lines)
    │   ├── SOURCES: scale, drift, lfo, activity
    │   ├── PROCESSORS: assign, humanize, prob, echo, ringfilter, transpose, remap
    │   ├── AUDIO SINKS: marimba, bell, bass, pad, noise, master
    │   └── VISUAL SINKS: glow, trail, hue, style, shape, links, particles
    │
    ├── Graph Model (lines 551–619)
    │   ├── nodes Map + edges []
    │   ├── addNode / removeNode / connect
    │   ├── clearGraph
    │   ├── evalGraph (DAG topological eval)
    │   ├── serialize / deserialize (JSON)
    │   └── history (undo/redo)
    │
    ├── Presets (lines 646–852)
    │   ├── buildDefault / buildRain / buildCalm
    │   ├── buildDeep / buildMusicBox / buildThien / buildHoaTau
    │   ├── PRESETS map
    │   └── C() helper for connect
    │
    ├── Viewport — vp (lines 870–1009)
    │   ├── Canvas resize & DPR
    │   ├── draw(t) main loop
    │   ├── Modes: rings, pendulum, dna
    │   ├── Draw rings, links, trails, halos
    │   ├── Particle system (spawn, physics, draw)
    │   └── Trigger lines overlay
    │
    └── Editor DOM (lines 1011–1290)
        ├── buildNodeEl()           # Create DOM node with ports + params
        ├── portPos()               # Get port screen position for wires
        ├── wirePath()              # Cubic bezier wire path
        ├── drawWires()             # Render SVG wires + hit areas
        ├── Wire dragging (pointer events)
        ├── Pan (pointer events on background)
        ├── Zoom (wheel, .35–1.8×)
        ├── Palette (Tab key, search, categories)
        ├── Toolbar (preset, save, load, play, add)
        ├── Main loop (rAF: evalGraph → update meters → vp.draw)
        └── Init: buildCalm → applyView → history.push → loop
```

## Data Flow

```
                          ┌─────────────┐
                    ┌────→│  SCALE      │──── notes ──┐
                    │     └─────────────┘              │
                    │     ┌─────────────┐              ▼
  ┌──────────┐      │     │  DRIFT      │─── trig ─→┌──────────┐
  │ LFO      │─value│     │ (polyrhythm)│           │ ASSIGN   │── trig ──┐
  └──────────┘      │     └─────────────┘           │(pitch    │          │
  ┌──────────┐      │                               │ mapping) │          │
  │ ACTIVITY │─value│                               └──────────┘          │
  └──────────┘      │                                     │               │
                    │                                     ▼               ▼
                    │                              ┌────────────┐   ┌──────────┐
                    │                              │ HUMANIZE   │──→│ PROB     │──→ ECHO
                    │                              │ (timing +  │   │ (chance)  │
                    │                              │  velocity) │   └──────────┘
                    │                              └────────────┘
                    │                                    │
                    │                              ┌─────┴─────────┬──────────┐
                    │                              ▼               ▼          ▼
                    │                         ┌────────┐   ┌────────┐   ┌────────┐
                    │                         │MARIMBA │   │ BELL   │   │ BASS   │
                    │                         │(FM)    │   │(FM 1:7)│   │(sine + │
                    │                         └────────┘   └────────┘   │ sat)   │
                    │                                                   └────────┘
                    │                         ┌──────────────────────────┐
                    ├─ value ──→ REMAP ──────→│ PAD / NOISE             │
                    │                         │ (continuous, intensity) │
                    │                         └──────────────────────────┘
                    │
                    ├─ value ──→ REMAP ──────→ GLOW / TRAIL / HUE
                    │
                    └─ value ──→ REMAP ──────→ LINKS / PARTICLES
```

## Port Type Legend

| Type | Meaning | Examples |
|------|---------|---------|
| `notes` | Array of frequencies (Hz) | scale → assign |
| `trig` | Array of trigger events `{ring, of, time, vel, freq}` | drift → assign → humanize → audio sinks |
| `value` | Single float 0..1 (CV-like) | lfo/activity → remap → visual sinks |
