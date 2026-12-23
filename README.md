# Eleven Sound

Trình sinh **nhạc & hình ảnh polyrhythm** chạy hoàn toàn trong trình duyệt (Web Audio API, một file HTML duy nhất, không cần cài đặt). Lấy cảm hứng từ kênh *Lucid Rhythms*: các vòng quay lệch pha, mỗi khi "bóng" chạm vạch sẽ phát một nốt — tạo giai điệu thư giãn kèm hoạt hình êm dịu.

## Cách mở

Mở `eleven-sound.html` bằng **trình duyệt thật** (Chrome / Edge / Firefox), rồi bấm **▶ Âm thanh**.

> Nên mở bằng trình duyệt thật, **không** dùng preview nhúng trong VS Code — vì IDE có thể nuốt phím **Tab**.

## Tính năng

- **Node editor**: nhấn **Tab** mở menu thêm node; kéo từ cổng này sang cổng khác để nối dây (thả gần là tự dính); click vào dây để ngắt.
- **Presets**: Lucid (ref), Êm dịu, Hoà tấu, Đêm sâu, Hộp nhạc, Thiền, Dreamscape, Rain.
- **🎲 Ngẫu nhiên**: sinh một bản nhạc mới theo rule (luôn thuận tai). **🎲 Visual**: đổi hình mà giữ nguyên nhạc.
- **AUDIO OUT / VISUAL OUT**: node gom cuối, đèn nhấp nháy theo tín hiệu.
- **Hover node** → **ⓘ Info** (mô tả/hướng dẫn node) và **⊘ Bypass** (tắt/bật nhanh để nghe khác biệt).
- **⤢ Sắp xếp**: tự dàn node gọn gàng. Canvas kéo/zoom vô tận.
- **Lưu / Mở JSON**, **Undo/Redo** (Ctrl+Z / Ctrl+Shift+Z).

## Kiến trúc (tóm tắt)

Một file `eleven-sound.html` gồm:
- **Audio bus**: 5 lớp synth thô (marimba/pluck/bell FM, bass sine, pad, pink noise) + reverb + high-shelf làm ấm tiếng.
- **Node graph**: `DEFS` định nghĩa node (sources / processors / sinks); `evalGraph` chạy mỗi frame với lookahead lập lịch theo audio-clock.
- **Viewport**: canvas vẽ các vòng polyrhythm (rings / pendulum / dna) đồng bộ với âm thanh.

Thư mục `claude/` chứa tài liệu chi tiết (STRUCTURE, PLAN, SKILL, TEST).

## License

[Apache License 2.0](LICENSE)
