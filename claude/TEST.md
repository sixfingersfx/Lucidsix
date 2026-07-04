# Lucid Rhythms — Test Guide

## Cách test

Project là single HTML file, mở trực tiếp trong browser:

```bash
open node-graph-v7.html
# hoặc
python3 -m http.server && open http://localhost:8000
```

**Trình duyệt hỗ trợ:** Chrome / Edge (tốt nhất), Firefox, Safari (có thể lỗi Web Audio).

---

## Test Checklist

### 1. Audio

- [ ] Click **"Âm thanh"** → Audio phát ra, nút chuyển thành **"■ Đang phát"**
- [ ] Click lại **"■ Đang phát"** → Audio tạm dừng (AudioContext suspend)
- [ ] Click lại lần nữa → Audio phát tiếp
- [ ] Thay đổi **MASTER → reverb** → Âm thanh vang thay đổi rõ
- [ ] Thay đổi **MASTER → volume** → Âm thanh to/nhỏ
- [ ] Thay đổi **MASTER → size s** → Reverb tail dài/ngắn (cần chờ rebuild)

### 2. Presets

- [ ] Chọn từng preset trong dropdown (7 cái) → graph thay đổi, âm thanh khác biệt
- [ ] **Êm dịu** → marimba chính + pad nhẹ
- [ ] **Hoà tấu** → 5 layer đầy đủ (marimba + bell echo + bass -1 oct + pad + noise)
- [ ] **Đêm sâu** → minor scale, bass foundation, dark
- [ ] **Hộp nhạc** → bell lead, major scale, sparkly
- [ ] **Thiền** → sparse, pad-dominant, noise background
- [ ] **Dreamscape** — default complex
- [ ] **Rain** — japanese scale, rain texture

### 3. Node Editing

- [ ] **Thêm node:** Tab → palette hiện → click 1 node type (ví dụ LFO) → node xuất hiện
- [ ] **Tìm node:** Tab → gõ tên vào ô search → filter đúng
- [ ] **Đóng palette:** Tab lại / click ra ngoài / Escape
- [ ] **Di chuyển node:** Kéo header → node di chuyển, wires follow
- [ ] **Xóa node:** Click **×** → node biến mất, wires connected cũng biến mất
- [ ] **Connect:** Kéo từ port out (phải) → port in (trái) cùng type → wire xuất hiện
- [ ] **Wire color:** notes=orange, trig=teal, value=purple — đúng với port type
- [ ] **Disconnect:** Click vào wire → wire biến mất
- [ ] **Connect sai type:** Thử kéo notes → trig → không cho connect (implicitly fail)
- [ ] **Self-connect:** Kéo out port vào in port của cùng node → không connect
- [ ] **Auto-replace:** Kết nối vào port đã có wire → wire cũ bị thay thế

### 4. Undo/Redo

- [ ] **Ctrl+Z** → undo hành động cuối (thêm/xóa/di chuyển/connect)
- [ ] **Ctrl+Shift+Z** → redo
- [ ] Undo nhiều lần → back to initial state
- [ ] Redo sau undo → state phục hồi
- [ ] Có thể undo/redo được lịch sử ~60 bước

### 5. Parameters

- [ ] **Kéo slider** → giá trị thay đổi realtime, âm thanh/visual đáp ứng
- [ ] **Select dropdown** → chọn option → effect thay đổi
- [ ] **Slider không gây drag node** (pointerdown stopPropagation)
- [ ] **Thay đổi parameter → Ctrl+Z** undo được

### 6. Pan & Zoom

- [ ] **Kéo nền** (vùng trống) → pane di chuyển
- [ ] **Scroll chuột** → zoom in/out (0.35× → 1.8×)
- [ ] Pan + zoom hoạt động cùng nhau
- [ ] Node vẫn drag được đúng vị trí sau pan/zoom

### 7. Save & Load

- [ ] **Lưu JSON** → click nút → download file `lucid-graph.json`
- [ ] **Mở JSON** → click nút → chọn file → graph restored
- [ ] **File sai format** → alert "File JSON không hợp lệ"
- [ ] Load JSON xong → audio test vẫn hoạt động
- [ ] Load JSON xong → undo/redo vẫn hoạt động

### 8. Visual Viewport

- [ ] Các vòng tròn (rings) hiển thị và dao động theo polyrhythm
- [ ] **Glow node** → glow tăng/giảm (halo + ring outline)
- [ ] **Trail node** → trail dài/ngắn (fade alpha)
- [ ] **Hue node** → màu sắc thay đổi (base hue shift)
- [ ] **Style mode:** rings / pendulum / dna → layout thay đổi
- [ ] **Shape:** circle / triangle / square → hình dạng balls thay đổi
- [ ] **Links node** → đường nối giữa các balls
- [ ] **Particles node** → hạt bắn ra khi trigger

### 9. Continuous Nodes (Pad & Noise)

- [ ] Pad bắt đầu khi có kết nối đến, intensity thay đổi theo value
- [ ] Noise bắt đầu khi có kết nối đến
- [ ] Đổi preset → pad và noise stop (không còn âm thanh treo)
- [ ] Giá trị meter hiển thị đúng trên node

### 10. Edge Cases

- [ ] **Mở file lần đầu** → không cần click "Âm thanh" cũng thấy visual chạy
- [ ] **Xóa tất cả nodes** → viewport vẫn chạy (chỉ không có balls)
- [ ] **Tab liên tục** → palette mở/đóng không lỗi
- [ ] **Resize browser** → wires redraw (gọi resize → drawWires)
- [ ] **Cửa sổ nhỏ** → responsive breakpoint 800px (viewport xuống dưới)
