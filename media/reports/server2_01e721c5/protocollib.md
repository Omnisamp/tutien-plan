# Kênh Báo Cáo Plugin: ProtocolLib (server2_01e721c5)

- **Mã kênh (Unit ID)**: `protocollib`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ProtocolLib.jar`
- **Nhóm chức năng**: Thư viện tầng packet và API mạng (Core Dependency)
- **Trạng thái**: Đang hoạt động với cấu hình chuẩn, chưa xác định được phiên bản cụ thể bên trong ProtocolLib.jar từ dữ liệu snapshot

## 1. Vai Trò & Tóm Tắt
ProtocolLib (plugins/ProtocolLib.jar, dung lượng 5,684,212 bytes) là plugin thư viện xử lý packet cốt lõi trên server Purpur 1.21.11 (build 1.21.11-170-4ca6916), chạy với cấu hình mặc định an toàn cho môi trường vận hành trong plugins/ProtocolLib/config.yml.

## 2. Dùng Cho Việc Gì Trong Gameplay
ProtocolLib là thư viện nền tảng cho phép các plugin khác trên server chặn, đọc, sửa đổi và gửi các gói tin mạng (packet) giữa Purpur 1.21.11 và client người chơi. Trong gameplay của server TuTien Skyblock, plugin này không trực tiếp tạo tính năng cho người chơi mà đóng vai trò hạ tầng cho việc chặn chat của người bị mute (LiteBans), hỗ trợ tính năng packet cho hệ thống boss/quái tùy chỉnh (MythicMobs), và làm nền tảng tùy chọn cho hologram rương (ExcellentCrates) cùng các cơ chế hiển thị/chống gian lận/tương thích client khác.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- plugins/ProtocolLib/config.yml - global.auto updater.notify: true (bật thông báo khi có bản cập nhật ProtocolLib mới).
- plugins/ProtocolLib/config.yml - global.auto updater.download: false (không tự động tải về bản cập nhật mới).
- plugins/ProtocolLib/config.yml - global.auto updater.delay: 43200 (chu kỳ kiểm tra cập nhật là 43200 giây, tương đương 12 giờ).
- plugins/ProtocolLib/config.yml - global.metrics: true (bật gửi dữ liệu thống kê hoạt động).
- plugins/ProtocolLib/config.yml - global.chat warnings: true (in cảnh báo lỗi/lưu ý vào chat cho người chơi có quyền protocol.info).
- plugins/ProtocolLib/config.yml - global.background compiler: true (tự động biên dịch nền các structure modifier để tăng tốc độ đọc và ghi packet).
- plugins/ProtocolLib/config.yml - global.ignore version check: để trống (không bỏ qua kiểm tra phiên bản Minecraft, giữ kiểm tra tương thích nghiêm ngặt với Purpur 1.21.11).
- plugins/ProtocolLib/config.yml - global.debug: false (tắt chế độ gỡ lỗi và vô hiệu hóa lệnh filter trên server vận hành).
- plugins/ProtocolLib/config.yml - global.detailed error: false (không in đầy đủ stack trace cho mỗi cảnh báo để tránh tràn log console).
- plugins/ProtocolLib/config.yml - global.script engine: JavaScript (chọn JavaScript làm engine cho lệnh filter nếu debug được bật).
- plugins/ProtocolLib/config.yml - global.suppressed reports: để trống (không ẩn bất kỳ báo cáo lỗi nào).
- Thư mục plugins/ProtocolLib có tổng cộng 2 tệp (771 bytes): 1 tệp cấu hình config.yml (761 bytes) và 1 tệp không có phần mở rộng bị bỏ qua khi trích xuất (non_text_(none), 10 bytes).

## 4. Lệnh & Quyền Chính
- Không trích xuất được danh sách lệnh và quyền từ ProtocolLib.jar do lỗi đọc JAR trong snapshot (unpack requires a buffer of 32 bytes).
- Trong plugins/ProtocolLib/config.yml ghi nhận quyền protocol.info: dùng để nhận cảnh báo chat khi chat warnings đang bật (true).
- Lệnh nội bộ liên quan trong config.yml: lệnh filter (chỉ hoạt động khi bật debug: true, hiện đang tắt với debug: false).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ rơi, menu GUI, thế giới, quái vật hay shop nào được định nghĩa bên trong plugins/ProtocolLib/config.yml vì ProtocolLib là plugin thư viện tầng packet, không phải plugin nội dung gameplay.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MythicMobs (plugins/MythicMobs/config/config-general.yml): bật Compatibility.ProtocolLib.Enabled: true để hỗ trợ các tính năng tương thích packet cho quái và kỹ năng MythicMobs.
- LiteBans (plugins/LiteBans/config.yml): bật use_protocollib: true để chặn gói tin chat ở tầng packet trước khi các plugin khác xử lý, ngăn người chơi đang bị mute có thể chat qua plugin khác.
- ExcellentCrates (plugins/ExcellentCrates/config.yml): đang bật Holograms.Enabled: true, tài liệu cấu hình của plugin yêu cầu packetevents hoặc ProtocolLib để hiển thị hologram cho rương (server có cả ProtocolLib.jar và packetevents-spigot-2.12.0.jar).
- PlugManX (plugins/PlugManX/config.yml): liệt kê ProtocolLib trong danh sách ignored-plugins để ngăn lệnh enable, disable, restart, load, reload, unload nóng gây hỏng hook packet.
- ViaVersion (plugins/ViaVersion/config.yml): cấu hình ghi nhận nếu dùng ProtocolLib thì không thể reload mà không kick người chơi (reload-disconnect-msg: Server reload, please rejoin!).
- Hiện diện song song trên server cùng các plugin liên quan đến packet, hiển thị và đa phiên bản gồm packetevents-spigot-2.12.0.jar, LibsDisguises-11.0.16.jar, InteractiveChat-2026.1.0.0.jar, Matrix_7.24.5.jar, ExploitFixer.jar, HamsterAPI.jar, TurtlePacketDisplays.jar, ViaVersion-5.12.3-SNAPSHOT.jar, ViaBackwards-5.12.3-SNAPSHOT.jar, floodgate-spigot.jar.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không xác minh được phiên bản ProtocolLib và plugin.yml trong JAR: jar_descriptor báo lỗi unpack requires a buffer of 32 bytes, nên cần kiểm tra trực tiếp trên server xem ProtocolLib.jar (5,684,212 bytes) có đúng bản build hỗ trợ chính xác Purpur 1.21.11 (1.21.11-170-4ca6916) hay không.
- Rủi ro tương thích phiên bản khi nâng cấp: global.ignore version check đang để trống là tốt để phát hiện sớm sai lệch NMS/packet, không nên điền bỏ qua check nếu chưa test kỹ vì có thể gây crash hoặc mất packet cho người chơi.
- Nguy cơ spam cảnh báo cho admin: auto updater.notify: true và chat warnings: true sẽ gửi thông báo cập nhật và cảnh báo packet qua chat cho người có quyền protocol.info. Nếu có plugin phụ gửi packet lỗi nhẹ lặp lại, chat của admin/OP có thể bị nhiễu; nếu cần giảm nhiễu có thể tắt chat warnings hoặc thêm báo cáo cụ thể vào suppressed reports sau khi đã xử lý gốc rễ.
- Lưu ý về debug và JavaScript engine: debug: false đang tắt an toàn, nhưng script engine: JavaScript có thể không hoạt động trên các phiên bản Java mới (ví dụ Java 17/21 không còn Nashorn mặc định) nếu quản trị viên bật debug: true để dùng lệnh filter.
- Vận hành song song nhiều thư viện packet: server cài đồng thời ProtocolLib.jar và packetevents-spigot-2.12.0.jar cùng ViaVersion, ViaBackwards, Floodgate, LibsDisguises, Matrix, ExploitFixer. Cần theo dõi xung đột thứ tự xử lý Netty pipeline khi cập nhật server hoặc plugin, và giữ nguyên việc cấm reload nóng (như PlugManX đã chặn ProtocolLib trong ignored-plugins).
- Bảo mật thông tin: plugins/ProtocolLib/config.yml không chứa mật khẩu, API key hay token bí mật nào.
