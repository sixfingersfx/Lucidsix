# Lucid Rhythms — Plan

## Current status (v7, single HTML file)

| Phase | Feature | Status |
|-------|---------|--------|
| 1 | Web Audio engine — 5-layer synthesis (marimba, bell, bass, pad, noise) | ✅ |
| 2 | Node graph model — DAG evaluation, ports (notes/trig/value) | ✅ |
| 3 | Node editor — DOM nodes, SVG wires, drag, pan, zoom | ✅ |
| 4 | Undo/Redo — full-state JSON snapshot history | ✅ |
| 5 | Save/Load JSON — serialize/deserialize graph | ✅ |
| 6 | Presets — 7 presets (calm, hoatau, deep, musicbox, thien, default, rain) | ✅ |
| 7 | Visual viewport — 3 modes (rings, pendulum, dna), particles, glow, trail | ✅ |
| 8 | Polyphonic drift — lookahead scheduling, multi-ring, multi-line | ✅ |

## Known Issues

| # | Issue | Details |
|---|-------|---------|
| 1 | Pad/Noise không restart cleanly khi đổi preset | `stopPad()` / `stopNoise()` được gọi, nhưng có race nếu gọi liên tiếp |
| 2 | Palette không đóng khi click ra ngoài trên mobile | `pointerdown` handler không hoạt động với touch devices |
| 3 | AudioContext suspend trên iOS | Browser policy — cần resume từ user gesture, nhưng hiện tại đã xử lý tạm qua playBtn |
| 4 | Không có hiệu chuẩn drift phase khi load JSON | `clockId++` reset scan, nhưng phase bắt đầu từ 0 thay vì đồng bộ time |
| 5 | `history.restore()` không restore view state | Pan/zoom bị reset về mặc định sau undo |
| 6 | Không responsive | Chưa có mobile layout, palette overflow trên màn hình nhỏ |
| 7 | Noise node không có params | Không có control để thay đổi filter frequency/Q |

## Backlog (ưu tiên giảm dần)

- [ ] Cải thiện error handling hiển thị UI thay vì `alert()`
- [ ] Restore view state (pan/zoom/scroll) trong undo/redo
- [ ] Thêm chế độ mobile responsive (palette bottom sheet, node scale)
- [ ] Hiển thị FPS counter cho performance debug
- [ ] Analyser / waveform visualization node
- [ ] Export audio WAV (offline AudioContext)
- [ ] Multi-select nodes (shift-click lasso)
- [ ] Copy/paste nodes
- [ ] Audio export (offline rendering)
- [ ] MIDI export từ drift events
- [ ] User-defined scales (custom scale notes)
- [ ] Node comment/label
