# Kênh Báo Cáo Plugin: InvSeePlusPlus (server2_01e721c5)

- **Mã kênh (Unit ID)**: `invseeplusplus`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Quản trị và kiểm tra người chơi (Staff Moderation / Inventory Inspection)
- **Trạng thái**: Đã kích hoạt và từng hoạt động thực tế (tìm thấy plugins/InvSeePlusPlus/config.yml dung lượng 5220 bytes và 1 file .log trong thư mục plugin; không có file JAR trong snapshot).

## 1. Vai Trò & Tóm Tắt
Plugin kiểm tra và chỉnh sửa túi đồ, trang bị, ô chế tạo cá nhân và Ender Chest của người chơi (hỗ trợ cả online, offline và người chơi chưa từng vào server) dành cho đội ngũ quản trị trên server TuTien Skyblock Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
InvSeePlusPlus là công cụ hỗ trợ đội ngũ quản trị (Admin/Moderator) kiểm tra, giám sát và chỉnh sửa trực tiếp túi đồ (inventory) cũng như rương Ender (enderchest) của người chơi cả khi đang online lẫn khi đã offline. Trên server TuTien Skyblock, plugin này phục vụ việc xử lý báo cáo gian lận hoặc dupe đồ, kiểm tra vật phẩm TuTien/nhiệm vụ bị kẹt hoặc mất, hỗ trợ hoàn trả/thu hồi vật phẩm trực tiếp vào túi đồ người chơi mà không cần họ phải đang trực tuyến, đồng thời theo dõi các vật phẩm nằm trong ô chế tạo cá nhân, bàn đe, bàn phù phép hoặc con trỏ chuột (cursor) mà lệnh /invsee cơ bản của Essentials không xem được.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Hỗ trợ người chơi offline và chưa từng vào server: tabcomplete-offline-players: true (gợi ý tên người chơi offline bất đồng bộ trên Paper/Purpur để tránh lag luồng chính), enable-offline-player-support: true (xem và chỉnh sửa túi đồ/enderchest người chơi đang offline), enable-unknown-player-support: true (cho phép mở túi đồ của người chơi chưa từng đăng nhập vào server).
- Tiêu đề giao diện mặc định (titles): inventory hiển thị "<player>'s inventory", enderchest hiển thị "<player>'s enderchest" (đang giữ nguyên tiếng Anh mặc định).
- Bố cục template túi đồ (templates.inventory - 6 hàng, 54 ô): Hàng 1 đến 4 là 36 ô túi đồ chính và hotbar (i_00 đến i_35); Hàng 5 gồm giày (a_b), quần (a_l), áo giáp (a_c), mũ (a_h), tay phụ offhand (oh), ô body cho giáp thú (b), yên ngựa saddle (s), ô con trỏ chuột cursor (c) và 1 ô trống (_); Hàng 6 gồm 9 ô cá nhân (p_00 đến p_08) chứa vật phẩm đang nằm trong lưới chế tạo cá nhân, bàn đe, bàn phù phép hoặc các khung tương tác cá nhân khác.
- Bố cục template Ender Chest (templates.enderchest - 6 hàng, 54 ô): Khai báo đủ từ e_00 đến e_53 để hỗ trợ Ender Chest mở rộng 6 hàng trên Purpur.
- Kiểu hiển thị ô giữ chỗ (placeholder-palette): Đặt là 'glass panes' (dùng tấm kính làm ô giữ chỗ cho các vị trí giáp, công cụ, ô phụ chưa có vật phẩm, thay cho 'icons' hoặc 'empty').
- Cơ chế ghi nhật ký thay đổi (logging): granularity đặt là LOG_ON_CLOSE (chỉ ghi nhật ký khi người xem đóng giao diện) và output đặt là [PLUGIN_LOG_FILE] (ghi vào file log riêng trong thư mục plugins/InvSeePlusPlus/, hiện snapshot ghi nhận có 1 file .log tổng cộng 2 file dung lượng 7254 bytes). Định dạng log ghi lại thời gian, mức log, Spectator UUID, Spectator Name, danh sách vật phẩm lấy ra (Taken), vật phẩm đưa vào (Given) và người chơi bị xem (Target).
- Chiến lược phân giải UUID và Username (uuid-resolve-strategies, username-resolve-strategies): Đang để chú thích (#), tức là sử dụng thứ tự mặc định của plugin (cache người chơi online, cache người chơi vừa thoát, cache offline của Paper, plugin quyền, proxy, Mojang REST API và file dữ liệu người chơi).

## 4. Lệnh & Quyền Chính
- Snapshot hiện tại thuộc loại plugin_dir_only (chỉ có thư mục plugins/InvSeePlusPlus/, không có file JAR và plugin.yml/paper-plugin.yml), nên không thể trích xuất danh sách lệnh và node quyền nội bộ trực tiếp từ JAR.
- Gợi ý tham chiếu từ cấu hình liên quan trên server: plugins/KaMenu/menus/example/inspect_player.yml có nút thao tác mẫu gọi lệnh "invsee {meta:player}" (nằm trong thư mục example, chưa phải menu chính).
- Trong plugins/Essentials/messages/messages_vi.properties có khai báo lệnh /invsee <player> của Essentials, và plugins/Essentials/config.yml không liệt kê invsee trong disabled-commands hay overridden-commands.
- Không tìm thấy node quyền chứa từ khóa InvSee trong các file cấu hình dạng văn bản tại plugins/LuckPerms/.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm tùy chỉnh, rương báu, tỷ lệ rơi đồ, thế giới, quái vật hay shop trong cấu hình của InvSeePlusPlus; plugin chỉ thao tác trên 2 giao diện GUI chuẩn hóa theo template: Inventory GUI (54 ô: i_00..i_35, a_b, a_l, a_c, a_h, oh, b, s, c, _, p_00..p_08) với tiêu đề "<player>'s inventory" và Enderchest GUI (54 ô: e_00..e_53) với tiêu đề "<player>'s enderchest".

## 6. Liên Kết Hệ Sinh Thái Plugin
- Purpur (purpur.yml): Trong purpur.yml tại mục settings.blocks.ender_chest, cả six-rows và use-permissions-for-rows đều đang là false (người chơi bình thường chỉ có 27 ô enderchest), trong khi InvSeePlusPlus đang dùng template 54 ô (e_00 đến e_53). Nếu staff đặt vật phẩm vào các ô từ e_27 đến e_53, người chơi thường có thể không nhìn thấy hoặc không lấy ra được trong giao diện enderchest 27 ô thông thường.
- Essentials (plugins/Essentials/config.yml và messages_vi.properties): Essentials có sẵn lệnh /invsee riêng (đã Việt hóa thông báo thành "Xem túi trữ vật của đạo hữu khác") và chưa được tắt trong disabled-commands. Cần xác nhận trên server thực tế plugin nào đang nắm quyền lệnh /invsee gốc.
- AxInventoryRestore (plugins/AxInventoryRestore/config.yml): Đang bật sao lưu ender-chest: true để khôi phục lịch sử túi đồ khi gặp sự cố, bổ trợ cho InvSeePlusPlus vốn dùng để kiểm tra và chỉnh sửa trực tiếp trạng thái túi đồ hiện tại.
- KaMenu (plugins/KaMenu/menus/example/inspect_player.yml): File menu mẫu có nút "[ View Inventory ]" chạy lệnh "invsee {meta:player}" khi bấm vào người chơi, nhưng đây mới chỉ là file ví dụ.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu file JAR trong snapshot (plugin_dir_only): Không kiểm chứng được phiên bản chính xác của InvSeePlusPlus và mức độ tương thích NMS/API với Purpur 1.21.11 chỉ qua thư mục cấu hình. Cần kiểm tra phiên bản JAR thực tế trên máy chủ chạy thật.
- Nguy cơ trùng lệnh /invsee với Essentials: Essentials không tắt lệnh invsee trong disabled-commands. Nếu Essentials chiếm lệnh /invsee hoặc staff gõ nhầm, staff sẽ mất các tính năng mở rộng của InvSeePlusPlus (xem offline, xem ô p_00..p_08, tay phụ, cursor, ghi log Taken/Given). Khuyến nghị tắt invsee trong Essentials/config.yml hoặc gán alias rõ ràng trong commands.yml.
- Lệch kích thước Ender Chest với Purpur: templates.enderchest khai báo 6 hàng (54 ô) nhưng purpur.yml đang tắt six-rows (false). Cần lưu ý staff không đặt đồ vào nửa dưới (e_27..e_53) khi hỗ trợ người chơi, hoặc sửa template enderchest xuống 3 hàng (e_00..e_26) nếu server không dùng enderchest 6 hàng.
- Rủi ro từ enable-unknown-player-support: true: Việc cho phép tra cứu hoặc mở túi đồ của tài khoản chưa từng vào server kết hợp tabcomplete-offline-players: true có thể phát sinh truy vấn Mojang API hoặc tạo dữ liệu rác nếu nhân viên nhập sai tên người chơi. Nếu không có nhu cầu tạo túi đồ trước khi người chơi vào server, nên cân nhắc đặt enable-unknown-player-support: false.
- Độ chi tiết ghi log (LOG_ON_CLOSE): Chỉ ghi log khi đóng giao diện. Nếu server tắt đột ngột hoặc crash trong lúc staff đang chỉnh sửa túi đồ, các thay đổi vừa thực hiện có thể chưa kịp ghi vào PLUGIN_LOG_FILE. Nếu cần kiểm soát chặt chẽ chống lạm quyền staff, có thể cân nhắc LOG_EVERY_CHANGE hoặc bật thêm output SERVER_LOG_FILE.
- Đồng bộ ngôn ngữ: Tiêu đề giao diện vẫn đang để tiếng Anh mặc định ("<player>'s inventory", "<player>'s enderchest"), không quá ảnh hưởng vì chủ yếu staff dùng nhưng có thể Việt hóa nếu muốn đồng bộ toàn bộ giao diện server.
