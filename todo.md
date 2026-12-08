# DANH SÁCH CÔNG VIỆC — CỜ CÁ NGỰA KỸ NĂNG

Quy ước trạng thái:
- `[ ]` Chưa làm
- `[/]` Đang làm
- `[x]` Đã hoàn thành

---

## Mốc 0: Khởi tạo môi trường & khung dự án
- [x] Cài đặt Node.js (LTS), Git và trình soạn thảo có AI ( VS Code).
- [ ] Tạo repository GitHub (Private), project Supabase và project Google Cloud Console.
- [ ] Lưu bản đặc tả luật chơi vào `GAME_SPEC.md` và danh sách việc vào `TODO.md`.
- [ ] Khởi tạo dự án web (React + TypeScript + Tailwind CSS) với cấu trúc tách biệt `src/game/`, `src/components/`, `src/audio/` và `public/assets/`.
- [ ] Kiểm tra file `.gitignore` (chặn `node_modules/`, `dist/`, `.env*`) và thực hiện Git commit đầu tiên làm mốc nền tảng.

---

## Mốc 1: Bản chơi thử cục bộ (Local Prototype) + 2 Phase + Animation + Audio + Anti-Snipe + Watch Delay
### 1.1. Game Engine (`src/game/`) — Luật cốt lõi
- [ ] Định nghĩa kiểu dữ liệu bàn cờ, quân cờ (4 quân/người), người chơi, đội (Solo 2–4 người / 2vs2) và nhật ký sự kiện (`eventLog` kèm `timestamp`).
- [ ] Cài đặt bộ đếm thời gian 2 phase:
  - Phase 1 (10s): chọn kỹ năng / Điểm May Mắn, bấm **Quay ngay** hoặc tự động quay khi hết giờ rồi chuyển sang Phase 2.
  - Phase 2 (10s): chọn quân có nước đi khả dụng; không có nước đi thì chuyển lượt; hết 10s thì hệ thống tự chọn ngẫu nhiên 1 quân hợp lệ.
- [ ] Cài đặt tung 2 xúc xắc, điều kiện xuất quân (1-6 hoặc đôi), thưởng lượt tối đa 2 lần liên tiếp (tối đa 3 lần quay/chuỗi), và không thưởng thêm lượt khi chỉ đá quân.
- [ ] Cài đặt di chuyển ngược chiều kim đồng hồ, cộng tổng 1 quân (trừ Đôi 1 chọn đi 1 hoặc 2 ô), bắt buộc đi nếu có nước hợp lệ.
- [ ] Cài đặt chặn đường (không đi xuyên quân khác), đá quân về bãi chờ, vào chuồng 1–6 từ ngoài đường, nhích chuồng bằng đôi (+1 ô/lần).
- [ ] Cài đặt điều kiện về đích (4 quân ở các ô chuồng `{3, 4, 5, 6}`) và tính điểm 2vs2 (`3 - 2 - 1 - 0`, cao điểm thắng, bằng điểm Hòa).

### 1.2. Điểm May Mắn & Khung Kỹ năng (`src/game/`)
- [ ] Tích +1 Điểm May Mắn khi tung không phải đôi và không phải (1-6), tối đa 10 điểm (dừng ở 10 nếu không dùng), công khai cho mọi người chơi.
- [ ] Cài đặt kích hoạt 10 điểm ở Phase 1 cho 5 đặc quyền: tổng chẵn, tổng lẻ, tổng <= 6, tổng > 6, hoặc xuất quân ngay lập tức.
- [ ] Cài đặt khung 3 slot kỹ năng cho mỗi quân (Dạng 1 Tấn công, Dạng 2 Đặt bẫy, Dạng 3 Bị động), nhận random khi qua cửa chuồng người khác hoặc đá quân (không trùng dạng đã có, tối đa 3).
- [ ] Cài đặt quy tắc hiển thị thông tin (mình & đồng đội xem chi tiết; đối thủ chỉ xem dạng kỹ năng) và luồng kích hoạt Phase 1 (tiêu hao kỹ năng tấn công nếu không đi quân đó; bẫy kích hoạt sau khi rời ô, mất nếu bị đá trước khi rời ô).

### 1.3. Giao diện (Responsive), Animation, Audio, Anti-Snipe & Watch Game
- [ ] Vẽ bàn cờ Cờ Cá Ngựa Việt Nam bằng vector SVG sắc nét kèm bộ icon chuẩn (`lucide-react`), hỗ trợ giao diện Responsive trên cả màn hình ngang PC và màn hình dọc Mobile.
- [ ] Thêm animation cho tung xúc xắc, di chuyển từng bước, đá quân, đặt/kích hoạt bẫy và khóa thao tác tạm thời khi đang chạy animation.
- [ ] Xây dựng Audio Manager (`src/audio/`): gắn SFX cho xúc xắc, di chuyển, đá quân, nhận/dùng kỹ năng, sập bẫy, đếm ngược 3s cuối, chiến thắng + BGM + nút Mute & thanh chỉnh âm lượng riêng cho BGM/SFX (tự mở khóa AudioContext sau click đầu tiên).
- [ ] Thêm chế độ **Anti-Snipe** (ẩn chi tiết kỹ năng trên màn hình, chỉ hiển thị khi hover chuột).
- [ ] Thêm chế độ **Watch Game (Spectator)** hiển thị toàn bộ thông tin trận đấu nhưng bị trễ **180 giây (3 phút)** so với diễn biến thực tế.
- [ ] Test kỹ các tình huống biên ở Mốc 1 và commit Git.

---

## Mốc 2: Hoàn thiện Pool Kỹ năng đặc biệt & Nâng cấp Đồ họa/Âm thanh
- [ ] Chốt danh sách & thông số cân bằng cho **Dạng 1 (Tấn công)**.
- [ ] Chốt danh sách & thông số cân bằng cho **Dạng 2 (Đặt bẫy)**.
- [ ] Chốt danh sách & thông số cân bằng cho **Dạng 3 (Bị động)**.
- [ ] Cập nhật `GAME_SPEC.md` phần Pool kỹ năng.
- [ ] Code từng kỹ năng vào `src/game/`, kiểm tra tương tác/xung đột giữa các kỹ năng và viết test case kiểm thử.
- [ ] Nâng cấp bộ hình ảnh bàn cờ, quân cờ, icon kỹ năng riêng và file âm thanh thật vào `public/assets/`.
- [ ] Commit Git sau khi hoàn thiện bộ kỹ năng.

---

## Mốc 3: Phòng chờ ghép đội & Chơi Online Realtime
- [ ] Thiết kế cấu trúc phòng chơi (Room): mã phòng, chế độ (Solo 2–4 / 2vs2), chọn phe/đội, trạng thái Sẵn sàng.
- [ ] Kết nối Realtime (Supabase Realtime hoặc Socket.io server) để đồng bộ trạng thái ván đấu, 2 phase và animation giữa các người chơi.
- [ ] Đưa logic quan trọng (tung xúc xắc, kiểm tra nước đi, kích hoạt kỹ năng/bẫy, tính thắng thua) về phía server/edge để chống gian lận.
- [ ] Xử lý tình huống người chơi mất kết nối / rớt mạng giữa trận (tạm thay thế hoặc cho phép vào lại phòng).
- [ ] Kết nối luồng Watch Game trễ 3 phút với dữ liệu trận đấu realtime thực tế.
- [ ] Test thực tế nhiều trình duyệt / nhiều máy và commit Git.

---

## Mốc 4: Đăng nhập Google, Lưu hồ sơ & Đấu Rank
- [ ] Cấu hình Google OAuth trên Google Cloud Console và bật Google Provider trên Supabase Auth.
- [ ] Làm màn hình đăng nhập Google cho chế độ Đấu Rank (giữ chế độ phòng thường/guest cho chơi giải trí nếu cần).
- [ ] Tạo bảng dữ liệu trong Database: `profiles` (tên, avatar, rank/MMR, số trận thắng/thua) và `match_history` (lịch sử trận đấu).
- [ ] Xây dựng hàng chờ ghép trận Đấu Rank (Matchmaking) và công thức cộng/trừ điểm rank sau mỗi trận.
- [ ] Làm trang Hồ sơ cá nhân & Bảng xếp hạng (Leaderboard).
- [ ] Kiểm thử toàn bộ luồng từ đăng nhập -> ghép rank -> đánh ván có kỹ năng -> tính điểm rank -> xem lại lịch sử, rồi deploy bản hoàn chỉnh.