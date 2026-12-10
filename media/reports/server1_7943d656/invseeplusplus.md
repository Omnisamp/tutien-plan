# Kênh Báo Cáo Plugin: InvSeePlusPlus (server1_7943d656)

- **Mã kênh (Unit ID)**: `invseeplusplus`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Quản trị viên và kiểm soát túi đồ (Staff Moderation / Inventory Inspection)
- **Trạng thái**: Đang hoạt động với cấu hình mặc định (có 1 file config.yml 4265 bytes và 1 file .log khoảng 5196 bytes đã được ghi nhận trong plugins/InvSeePlusPlus, cùng file JAR plugins/InvSee++.jar 1681535 bytes).

## 1. Vai Trò & Tóm Tắt
Plugin quản trị hỗ trợ staff xem, chỉnh sửa và ghi nhật ký thay đổi túi đồ (inventory) cùng túi Ender (enderchest) của người chơi online và offline trên Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
InvSeePlusPlus không phải tính năng gameplay trực tiếp cho người chơi mà là công cụ quản trị và hậu kiểm dành cho đội ngũ vận hành (Admin, Mod) trên server Tu Tiên / MMORPG Purpur 1.21.11. Plugin giúp staff kiểm tra túi đồ chính, giáp, tay phụ, ô đang chế tạo/rèn/phù phép và túi Ender của người chơi cả khi online lẫn offline để xử lý nghi vấn gian lận, dup đồ, hỗ trợ khôi phục vật phẩm Tu Tiên bị mất hoặc đối soát giao dịch. Trong dữ liệu thực tế của plugin không định nghĩa vật phẩm, rương, tỷ lệ, thế giới, quái vật hay shop riêng nào.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- tabcomplete-offline-players: true (bật gợi ý tên người chơi offline bất đồng bộ qua Paper/Purpur API).
- enable-offline-player-support: true (cho phép xem và thao tác túi đồ người chơi đang offline).
- enable-unknown-player-support: true (cho phép mở túi đồ của tài khoản chưa từng đăng nhập server).
- titles.inventory: "<player>'s inventory" và titles.enderchest: "<player>'s enderchest" (để mặc định tiếng Anh, chưa Việt hóa).
- templates.inventory: bố cục 6 hàng (54 ô) gồm 36 ô túi đồ (i_00 đến i_35), 4 ô giáp (a_b, a_l, a_c, a_h), tay phụ (oh), ô body (b), yên cưỡi (s), con trỏ (c), 1 ô trống (_) và 9 ô cá nhân (p_00 đến p_08).
- templates.enderchest: bố cục 6 hàng (54 ô, e_00 đến e_53) được khai báo trong config.yml.
- logging.granularity: LOG_ON_CLOSE (chỉ ghi nhật ký sau khi staff đóng giao diện xem túi đồ) và logging.output: [PLUGIN_LOG_FILE] (ghi vào file .log trong thư mục plugin, đã có 1 file .log tồn tại với tổng dung lượng thư mục 9461 bytes, trong đó config.yml chiếm 4265 bytes).
- placeholder-palette: 'glass panes' (hiển thị tấm kính làm nền ô giữ chỗ cho giáp, chế tạo, bàn phù phép, đe, thương nhân, khung cửi, bàn bản đồ, bàn rèn, đá mài, máy cắt đá).

## 4. Lệnh & Quyền Chính
- Trong snapshot_index.json, file plugins/InvSee++.jar (1681535 bytes) gặp lỗi đọc descriptor ("unpack requires a buffer of 32 bytes") nên không trích xuất được danh sách lệnh và permission từ JAR.
- File plugins/InvSeePlusPlus/config.yml và thư mục plugins/LuckPerms trong snapshot không chứa khai báo cụ thể node quyền hay danh sách lệnh của InvSeePlusPlus.
- Trong plugins/Essentials/config.yml, mục disabled-commands chỉ tắt pay, balance, balancetop (không tắt invsee) và commands.yml không có alias chuyển hướng lệnh invsee, trong khi plugins/Essentials/messages/messages_vi.properties vẫn có các khóa invseeCommandDescription, invseeCommandUsage1Description, invseeNoSelf.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu Spectator Inventory (54 ô, tiêu đề "<player>'s inventory"): Hàng 1-4 là i_00 đến i_35 (túi đồ chính); Hàng 5 là a_b (giày), a_l (quần), a_c (áo), a_h (mũ), oh (offhand), b (body), s (saddle), c (cursor), _ (ô trống); Hàng 6 là p_00 đến p_08 (ô cá nhân trong bàn chế tạo, đe, bàn phù phép).
- Menu Spectator Enderchest (54 ô, tiêu đề "<player>'s enderchest"): Hàng 1-6 từ e_00 đến e_53.
- Placeholder giao diện: 'glass panes' (dùng tấm kính giữ chỗ cho các ô trang bị và ô cá nhân khi trống).
- Mẫu ghi log file riêng (format-plugin-log-file): ghi [<date> <time>] [<level>], Spectator UUID, Spectator Name, Taken (vật phẩm lấy ra), Given (vật phẩm đưa vào), Target (người chơi mục tiêu).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Purpur 1.21.11 (version_history.json: 1.21.11-2568-f57bd86): InvSeePlusPlus sử dụng API bất đồng bộ cho tabcomplete-offline-players và hỗ trợ mẫu template enderchest 54 ô của Purpur. Tuy nhiên trong purpur.yml, mục settings.blocks.ender_chest.six-rows và use-permissions-for-rows đều đang đặt false (chỉ mở 27 ô thực tế).
- EssentialsX (plugins/Essentials/config.yml): chưa vô hiệu hóa lệnh invsee trong disabled-commands và không có ghi đè trong commands.yml, dễ dẫn đến xung đột quyền ưu tiên lệnh giữa Essentials và InvSee++.
- LuckPerms (plugins/LuckPerms): trong snapshot không có file dữ liệu phân quyền chi tiết để kiểm chứng nhóm staff nào được cấp quyền xem/chỉnh sửa túi đồ.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Cấu hình đang giữ gần như nguyên mặc định: tiêu đề GUI ("<player>'s inventory", "<player>'s enderchest") vẫn để tiếng Anh trong khi server dùng ngôn ngữ chính tiếng Việt.
- Sai lệch kích thước Enderchest với purpur.yml: config.yml của InvSeePlusPlus chia template enderchest đủ 54 ô (e_00 đến e_53), trong khi purpur.yml đang tắt six-rows: false (chỉ 27 ô). Nếu staff bỏ đồ vào các ô từ e_27 đến e_53 có nguy cơ không đồng bộ đúng kích thước túi Ender 3 hàng của người chơi.
- Bật enable-unknown-player-support: true: cho phép mở túi đồ của tên tài khoản chưa từng vào server, dễ tạo dữ liệu rác hoặc nhầm lẫn nếu staff gõ sai tên người chơi khi tra cứu offline.
- Chế độ log LOG_ON_CLOSE chỉ ghi vào PLUGIN_LOG_FILE (không đẩy ra SERVER_LOG_FILE hay CONSOLE): nếu server gặp sự cố crash trước khi staff đóng GUI, thao tác lấy/thêm vật phẩm sẽ không được ghi lại; việc không ghi lên server log hoặc console cũng khiến chủ server khó theo dõi nếu có staff lạm dụng quyền chỉnh sửa túi đồ.
- Nguy cơ chồng chéo lệnh với Essentials: plugins/Essentials/config.yml chưa tắt invsee trong mục disabled-commands và commands.yml chưa ánh xạ ưu tiên lệnh cho InvSeePlusPlus.
- Giới hạn dữ liệu snapshot: file .log trong thư mục InvSeePlusPlus bị bỏ qua (non_text_.log) và descriptor của plugins/InvSee++.jar bị lỗi giải nén trong snapshot_index.json nên chưa thể xác minh phiên bản cụ thể của InvSee++ cũng như lịch sử staff đã tác động những vật phẩm nào.
