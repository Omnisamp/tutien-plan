# Kênh Báo Cáo Plugin: AxKoth (server1_7943d656)

- **Mã kênh (Unit ID)**: `axkoth`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: PvP Event / King of the Hill (KOTH)
- **Trạng thái**: Chỉ có thư mục cấu hình plugins/AxKoth (4 file YAML và ghi nhận 2 file .db không tải về trong snapshot), không có file JAR hay mô tả plugin.yml/paper-plugin.yml kèm theo. Hoạt động ổn định ở mức cơ bản với 1 đấu trường PvP, nhưng còn sai lệch lịch hiển thị, sót nội dung tiếng Anh và chưa tích hợp bang hội dù mang tên Tông Môn Đại Chiến.

## 1. Vai Trò & Tóm Tắt
AxKoth đóng vai trò plugin sự kiện PvP chiếm vùng (King of the Hill) mang tên hiển thị Tông Môn Đại Chiến trên server Tu Tiên, vận hành theo lịch tự động hàng ngày tại khu vực spawn và trả thưởng bằng điểm đua top cùng Points.

## 2. Dùng Cho Việc Gì Trong Gameplay
Tổ chức sự kiện PvP tranh đoạt lãnh địa theo khung giờ cố định (được định danh theo chủ đề Tông Môn Đại Chiến) tại thế giới spawn để người chơi giao tranh sinh tồn, cạnh tranh giữ vùng trong 60 giây nhằm nhận điểm đua top KOTH và điểm thưởng Points.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kho lưu trữ dữ liệu trong config.yml: database.type là h2 (snapshot dir_report thấy 6 file gồm 4 file .yml và 2 file .db bị bỏ qua khi tải về), phần cấu hình mysql/postgresql chỉ để tham số mẫu và mật khẩu đã ẩn.
- Hệ thống KOTH duy nhất đang cấu hình là koths/PvP.yml (display-name: PvP), chế độ CAPTURE: người chơi phải đứng giữ vùng liên tục 60 giây (capture-time-seconds: 60), bị đẩy ra hoặc dừng chiếm sẽ reset bộ đếm (capture-end-reset-time: true), thời gian tối đa mỗi trận là 7200 giây (2 giờ), hết giờ không trao thưởng cho người đang chiếm dở (end-reward-capturer: false), yêu cầu tối thiểu 0 người chơi online (minimum-players: 0).
- Tọa độ vùng chiến địa trong PvP.yml nằm tại thế giới spawn: location1 là spawn;10329.0;80.0;9675.0;0.0;0.0 và location2 là spawn;10315.0;92.0;9661.0;0.0;0.0 (khu vực rộng khoảng 15x13x15 block).
- Lịch tự động trong schedulers.yml (pvp-daily, timezone: server, random: false) mở KOTH PvP 4 lần mỗi ngày theo biểu thức CRON vào lúc 09:00, 12:00, 16:00 và 20:00.
- Hiển thị giao diện trong PvP.yml và config.yml: bật Hologram trên vùng KOTH (offset y: 1.5, nền trong suốt 00000000, căn giữa, billboard vertical, có đổ bóng), bật Bossbar màu RED kiểu NOTCHED_20 trong bán kính 64 block (chỉ hiện khi có người đang chiếm, cập nhật mỗi 10 ticks), tắt Scoreboard (enabled: false), tắt hiệu ứng phát sáng người chiếm (capturer-glow.enabled: false), thông báo chat mỗi 5 giây (capture-broadcast-every-seconds: 5), cập nhật bảng xếp hạng mỗi 180 giây, định dạng thời gian HH:MM:SS (timer-format: 1).
- Việt hóa chủ đề Tông Môn Đại Chiến trong config.yml (prefix), messages.yml (thông báo lệnh, trạng thái, broadcast toàn server, chặn chiếm khi không ở sinh tồn hoặc đang ẩn thân) và hologram của PvP.yml.
- Discord webhook trong PvP.yml để trống url (''), dù các sự kiện start, stop, capture-start, capture-end và captured đều đang bật enabled: true.

## 4. Lệnh & Quyền Chính
- Lệnh gốc và alias trong config.yml: /axkoth, /koth.
- Lệnh quản trị trong messages.yml: /axkoth wand (nhận pháp khí định giới), /axkoth create <KOTH> <CAPTURE/SCORE>, /axkoth delete <KOTH>, /axkoth start <KOTH>, /axkoth stop <KOTH>, /axkoth stopall, /axkoth editor <KOTH>, /axkoth schedulers, /axkoth tp <KOTH>, /axkoth list, /axkoth givestarter <KOTH> <player> [amount], /axkoth reload, /axkoth resetwins <player>.
- Quyền duy nhất được nhắc trong config.yml là quyền nhận thông báo cập nhật khi vào server: <plugin-name>.update-notify (không có file JAR hay plugin.yml trong snapshot để liệt kê thêm node quyền khác).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm công cụ chọn vùng (selection-wand trong messages.yml): Rìu vàng (GOLDEN_AXE), tên 'PHÁP KHÍ ĐỊNH GIỚI' (bản gốc có dấu tiếng Việt), chuột trái chọn ranh giới thứ nhất, chuột phải chọn ranh giới thứ hai.
- Vật phẩm kích hoạt KOTH (starter trong PvP.yml, enabled: true): Bột quỷ lửa (BLAZE_POWDER) có hiệu ứng phát sáng (glow: true), tên '%displayName% Koth Starter', chưa được Việt hóa (vẫn giữ lore tiếng Anh gồm Information, Location, Time, Max Time và dòng nhấn để mở).
- Phần thưởng vật phẩm (reward-items trong PvP.yml): đang bị khóa bằng dấu # (các vật phẩm mẫu là 1 diamond và 3 iron_ingot chưa được kích hoạt); chỉ trao thưởng qua lệnh turtletop và points.
- Menu chỉnh sửa in-game được truy cập qua lệnh /axkoth editor <KOTH> (kèm cảnh báo trong messages.yml phải chạy /axkoth reload sau khi đóng trình chỉnh sửa để áp dụng thay đổi).

## 6. Liên Kết Hệ Sinh Thái Plugin
- hooks.team-plugin: none. Dù AxKoth hỗ trợ BetterTeams, GangsPlus, Guilds, KingdomsX, FactionsUUID, SuperiorSkyblock2, UltimateClans, SaberFactions, Towny, SimpleClans, Parties, AxParties, ZelTeams, server hiện tại không liên kết plugin bang hội nào nên sự kiện chỉ tính theo cá nhân.
- hook-settings trong config.yml bật đăng ký tích hợp (register: true) cho 3 plugin: BattlePass, GSit và DeluxeCombat.
- Phần thưởng khi thắng trong PvP.yml (reward-commands) gọi lệnh của 2 hệ thống ngoài: 'turtletop add %player% koth 1' (cộng 1 điểm top KOTH, còn dấu vết tên thương hiệu cũ Turtle) và 'points give %player% 30' (thưởng 30 điểm Points, thường là PlayerPoints).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Sai lệch lịch mở giữa cấu hình thật và hologram: schedulers.yml hẹn giờ mở KOTH PvP lúc 09:00, 12:00, 16:00, 20:00, nhưng hologram trong koths/PvP.yml lại ghi giờ mở hàng ngày là 12:00 - 14:00 - 18:00 - 20:00, dễ gây hiểu nhầm cho người chơi.
- Tên sự kiện và thông báo mang danh Tông Môn Đại Chiến (nhắc đến tông môn trong messages.yml), nhưng config.yml lại đặt hooks.team-plugin: none, nghĩa là hệ thống tông môn/bang hội chưa được kết nối và tranh đoạt thực tế vẫn tính đơn lẻ theo từng người chơi.
- Việt hóa chưa đồng bộ: starter item (%displayName% Koth Starter và lore), scoreboard (đang tắt nhưng còn chữ play.yourserver.com), webhook embeds, và thông báo update-notifier vẫn để tiếng Anh hoặc tên gốc AxKoth.
- Tiềm ẩn xung đột hoặc lỗi vận hành: minimum-players đang để 0 nên vẫn chạy dù server ít người; max-time-seconds để 7200 giây (2 giờ) trong khi lịch cách nhau 3-4 giờ có thể gây kéo dài nếu không có người chiếm; webhook.url bỏ trống nhưng tất cả webhook sự kiện đều đang enabled: true; lệnh thưởng turtletop vẫn còn dấu vết thương hiệu cũ (Turtle) cần rà soát khi chuẩn hóa.
- Khoảng trống dữ liệu audit: snapshot không kèm file JAR của AxKoth (plugin_dir_only) và 2 file .db bị bỏ qua, nên không kiểm tra được phiên bản plugin thực tế, hỗ trợ Folia hay danh sách permission đầy đủ từ plugin.yml.
