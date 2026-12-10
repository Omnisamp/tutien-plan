# Kênh Báo Cáo Plugin: InvSee++ (server1_7943d656)

- **Mã kênh (Unit ID)**: `invsee`
- **Loại**: `jar_only` | **JAR**: `InvSee++.jar`
- **Nhóm chức năng**: Admin Moderation / Inventory & EnderChest Inspection (Hỗ trợ quản trị và kiểm tra túi đồ)
- **Trạng thái**: Đang hoạt động với cấu hình gần như mặc định trong plugins/InvSeePlusPlus/config.yml (có 1 file .log phát sinh). File JAR (InvSee++.jar) bị lỗi đọc descriptor khi snapshot nên chưa kiểm tra được metadata bên trong JAR, và thư mục config có tên khác tên JAR nên bộ quét tự động ban đầu bỏ sót.

## 1. Vai Trò & Tóm Tắt
Plugin quản trị cho phép Staff xem và chỉnh sửa túi đồ, trang bị, ô thao tác cá nhân và rương Ender của người chơi (bao gồm người chơi offline và chưa từng vào server), kết hợp ghi log thao tác lấy/đưa vật phẩm vào file log riêng của plugin.

## 2. Dùng Cho Việc Gì Trong Gameplay
InvSee++ (InvSeePlusPlus) là plugin hỗ trợ Staff/Admin, không phải tính năng gameplay trực tiếp cho người chơi Tu Tiên. Trên server Purpur 1.21.11, plugin phục vụ kiểm tra, theo dõi, tịch thu hoặc hoàn trả vật phẩm trong túi đồ chính, trang bị giáp, ô chế tạo cá nhân và rương Ender của người chơi cả khi đang online lẫn offline, đồng thời ghi vết thao tác chỉnh sửa của Staff để chống lạm quyền.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Lưu ý quan trọng về dữ liệu snapshot: do tên thư mục thực tế là plugins/InvSeePlusPlus/ (khác với tên file InvSee++.jar), bộ trích xuất ban đầu gắn nhãn jar_only với dir_report: null. Kiểm tra trực tiếp snapshot cho thấy thư mục plugins/InvSeePlusPlus/ có 2 file (tổng 9461 bytes): config.yml (4265 bytes) và 1 file .log (~5196 bytes bị bỏ qua khi tải text).
- Hỗ trợ người chơi offline và chưa từng vào server (config.yml): tabcomplete-offline-players: true (gợi ý tên người chơi offline bất đồng bộ trên Paper/Purpur để tránh lag main thread), enable-offline-player-support: true (cho phép xem túi đồ người chơi đang offline), enable-unknown-player-support: true (cho phép mở túi đồ cả với tài khoản chưa từng đăng nhập server).
- Tiêu đề giao diện xem túi đồ (titles): giữ nguyên mặc định tiếng Anh gồm inventory: "<player>'s inventory" và enderchest: "<player>'s enderchest".
- Cấu hình ghi log kiểm soát Staff (logging): granularity: LOG_ON_CLOSE (chỉ ghi log khi Staff đóng giao diện, không dùng LOG_EVERY_CHANGE hay LOG_NEVER), output: [PLUGIN_LOG_FILE] (chỉ ghi ra file log riêng trong thư mục plugins/InvSeePlusPlus/, không đẩy ra console hay server log). Mẫu format-plugin-log-file ghi lại thời gian [<date> <time>] [<level>], Spectator UUID, Spectator Name, Taken (vật phẩm lấy ra), Given (vật phẩm đưa vào) và Target.
- Giao diện ô giữ chỗ (placeholder-palette): đặt giá trị 'glass panes' (dùng tấm kính làm ô giữ chỗ cho giáp, khung chế tạo, đe, bàn phù phép thay vì 'icons' hoặc 'empty').

## 4. Lệnh & Quyền Chính
- Trong dữ liệu trích xuất JAR (jar_descriptor của InvSee++.jar, dung lượng 1681535 bytes), phần đọc descriptor gặp lỗi "unpack requires a buffer of 32 bytes" nên commands: {}, permissions_count: 0 và chưa xác định được version/main class từ file JAR.
- Trong snapshot không có file permissions.yml có dữ liệu (0 bytes) và cũng không có file lưu quyền người chơi đã xuất của LuckPerms để đối chiếu danh sách permission thực tế.
- Trong plugins/Essentials/config.yml, mục disabled-commands hiện chỉ tắt pay, balance, balancetop, sell, worth và chưa tắt invsee hay endersee. Trong commands.yml cũng chưa khai báo alias điều hướng cho lệnh xem túi đồ của InvSee++ (chỉ có alias warp, warps, icanhasbukkit).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu xem túi đồ (templates.inventory - rương đôi 6 hàng x 9 cột, tổng 54 ô): Hàng 1 đến hàng 4 (i_00 đến i_35) hiển thị 36 ô túi đồ chính gồm hotbar và kho chính. Hàng 5 gồm a_b (giày), a_l (quần), a_c (áo), a_h (mũ), oh (tay phụ offhand), b (ô body/giáp thú cưỡi), s (ô saddle/yên cưỡi), c (ô cursor đang cầm trên con trỏ chuột) và _ (1 ô trống chưa dùng). Hàng 6 (p_00 đến p_08) hiển thị 9 ô personal chứa vật phẩm đang đặt trong khung chế tạo cá nhân, đe (anvil), bàn phù phép (enchanting table) hoặc các giao diện tương tác cá nhân khác.
- Menu xem rương Ender (templates.enderchest - 6 hàng x 9 cột, tổng 54 ô): Khai báo từ e_00 đến e_53. Do purpur.yml chưa bật ender_chest.six-rows (đang là false), thực tế người chơi chỉ sử dụng 27 ô đầu (3 hàng), 27 ô sau chỉ có giá trị dự phòng nếu sau này bật rương Ender 6 hàng.
- Vật phẩm, hòm báu, quái, thế giới, shop: không có cấu hình vật phẩm tùy chỉnh, rương thưởng, tỷ lệ rơi, shop, quái hay thế giới trong config của InvSeePlusPlus. Toàn bộ cấu hình chỉ xoay quanh hai giao diện spectator inventory và enderchest, bộ lọc log và hiển thị ô giữ chỗ 'glass panes'.

## 6. Liên Kết Hệ Sinh Thái Plugin
- EssentialsX (EssentialsX-2.21.2.jar): Essentials không tắt lệnh invsee trong disabled-commands và commands.yml không có alias phân tách. Khi vận hành song song, Staff cần lưu ý nguy cơ trùng lệnh /invsee giữa EssentialsX và InvSee++.
- Purpur 1.21.11 (purpur.yml): mục world-settings -> blocks -> ender_chest đang cấu hình six-rows: false và use-permissions-for-rows: false, tức người chơi chỉ có rương Ender 27 ô (3 hàng), dù template enderchest trong InvSeePlusPlus khai báo đủ 54 ô (6 hàng).
- Hệ sinh thái RPG / Tu Tiên (MMOInventory, MMOItems, TuTienCore, AxVaults, AxTrade, LeDatLookUP): InvSee++ chỉ kiểm tra và chỉnh sửa Vanilla Inventory và Vanilla EnderChest. Plugin không xem được các ô phụ kiện/trang bị mở rộng do MMOInventory quản lý, không xem được kho chứa của AxVaults và không tác động vào dữ liệu kho riêng của các plugin Tu Tiên.
- Quản trị và chống gian lận (LuckPerms, LiteBans, IllegalStack, SynapseAiAnticheat): đóng vai trò công cụ xác minh vật phẩm thực tế trong túi đồ/rương Ender của người chơi nghi vấn dupe đồ hoặc giữ item lỗi trước khi xử phạt.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc JAR descriptor ("unpack requires a buffer of 32 bytes" trên InvSee++.jar 1681535 bytes): không đọc được plugin.yml/paper-plugin.yml, version, commands và permissions từ JAR. Cần kiểm tra lại tính toàn vẹn của file InvSee++.jar trên máy chủ gốc (xem file có bị hỏng khi tải hoặc đóng gói đặc biệt không) để đảm bảo tương thích ổn định với Purpur 1.21.11.
- Lệch tên giữa JAR (InvSee++.jar) và thư mục dữ liệu (InvSeePlusPlus/): khiến quy trình audit tự động gắn nhãn jar_only và bỏ sót config.yml nếu không đối chiếu thủ công. Nên ánh xạ alias thư mục trong bộ công cụ audit để tránh bỏ sót tương tự.
- Bật enable-unknown-player-support: true và tabcomplete-offline-players: true: tiện cho việc kiểm tra dữ liệu theo UUID/tên, nhưng nếu dữ liệu người chơi lớn hoặc dùng sai tên người chơi chưa từng tồn tại có thể gây thao tác tra cứu I/O không cần thiết. Cần đảm bảo quyền truy cập lệnh xem/chỉnh túi đồ trong LuckPerms chỉ cấp cho cấp quản trị tin cậy.
- Log chỉ ghi khi đóng menu (granularity: LOG_ON_CLOSE) và chỉ xuất ra PLUGIN_LOG_FILE: nếu server crash đột ngột trong lúc Staff đang mở và lấy đồ từ túi đồ người chơi, thao tác đó có thể không kịp ghi log đóng menu. Với server MMORPG có vật phẩm giá trị cao, nên cân nhắc bật LOG_EVERY_CHANGE hoặc ghi thêm ra SERVER_LOG_FILE/CONSOLE nếu cần đối soát thời gian thực.
- Xung đột lệnh tiềm ẩn với EssentialsX: do Essentials không tắt lệnh invsee và commands.yml không ép namespace, cần kiểm tra thực tế khi gõ /invsee trên server xem plugin nào đang giữ quyền ưu tiên lệnh chính.
- Khoảng mù đối soát trang bị RPG: vì server chạy MMOInventory, MMOItems và AxVaults, Staff dùng InvSee++ sẽ không thấy đồ đeo trong slot phụ kiện MMOInventory hoặc đồ cất trong AxVaults, dễ dẫn đến kết luận thiếu chính xác khi kiểm tra tài sản người chơi.
- Đồng bộ ngôn ngữ: titles.inventory và titles.enderchest đang để tiếng Anh ("<player>'s inventory", "<player>'s enderchest") trong khi hệ thống thông báo server (như Essentials messages_vi.properties) dùng tiếng Việt, tuy không ảnh hưởng vận hành nội bộ Staff nhưng có thể tùy biến đồng bộ nếu muốn.
