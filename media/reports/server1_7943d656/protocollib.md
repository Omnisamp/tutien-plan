# Kênh Báo Cáo Plugin: ProtocolLib (server1_7943d656)

- **Mã kênh (Unit ID)**: `protocollib`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ProtocolLib.jar`
- **Nhóm chức năng**: Thư viện gói tin mạng (Packet Library / Protocol API)
- **Trạng thái**: Đã cài đặt và hoạt động với cấu hình mặc định trong plugins/ProtocolLib/config.yml (ProtocolLib.jar dung lượng 10580699 bytes), tuy nhiên metadata bên trong JAR chưa trích xuất được trong snapshot.

## 1. Vai Trò & Tóm Tắt
Plugin thư viện trung gian xử lý gói tin (packet API) cho server Purpur 1.21.11, đang chạy với cấu hình mặc định an toàn và hỗ trợ một số plugin gameplay/quản trị trên server song song với PacketEvents.

## 2. Dùng Cho Việc Gì Trong Gameplay
ProtocolLib là plugin thư viện hạ tầng xử lý gói tin mạng (packet) giữa server Purpur 1.21.11 và client người chơi. Trong server Tu Tiên / MMORPG này, plugin không tạo nội dung chơi trực tiếp mà đóng vai trò lớp trung gian để các plugin gameplay khác (như hiển thị sát thương LeDatDMGIndicator, tương thích quái MythicMobs, và xử phạt LiteBans) đọc, sửa hoặc chặn gói tin mà không cần can thiệp trực tiếp vào mã nguồn NMS của server.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- plugins/ProtocolLib/config.yml - global.auto updater.notify: true, download: false, delay: 43200 (kiểm tra thông báo bản mới mỗi 12 giờ, không tự động tải về).
- plugins/ProtocolLib/config.yml - global.metrics: true (bật gửi thống kê sử dụng ẩn danh).
- plugins/ProtocolLib/config.yml - global.chat warnings: true (gửi thông báo cảnh báo trong chat cho người chơi có quyền protocol.info).
- plugins/ProtocolLib/config.yml - global.background compiler: true (tự động biên dịch structure modifiers ở nền để tối ưu hiệu năng đọc/ghi gói tin).
- plugins/ProtocolLib/config.yml - global.ignore version check: để trống (không bỏ qua kiểm tra phiên bản Minecraft, đảm bảo kiểm tra tương thích an toàn).
- plugins/ProtocolLib/config.yml - global.debug: false và global.detailed error: false (tắt chế độ gỡ lỗi và lệnh filter, không in đầy đủ stack trace cho mỗi cảnh báo).
- plugins/ProtocolLib/config.yml - global.script engine: JavaScript và global.suppressed reports: để trống (không chặn báo cáo cảnh báo nào).

## 4. Lệnh & Quyền Chính
- Dữ liệu snapshot không trích xuất được bảng commands và permissions từ ProtocolLib.jar do lỗi đọc file JAR (unpack requires a buffer of 32 bytes, permissions_count: 0).
- Quyền protocol.info (ghi nhận trong plugins/ProtocolLib/config.yml): quyền nhận cảnh báo chat từ ProtocolLib khi chat warnings đặt là true.
- Lệnh filter (ghi nhận trong plugins/ProtocolLib/config.yml): đang tắt vì debug được đặt là false, cấu hình script engine mặc định là JavaScript.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương quay (crates), tỷ lệ (rates), menu giao diện (GUI), thế giới (worlds), quái vật (mobs) hay cửa hàng (shop) nào được cấu hình trong ProtocolLib vì đây là plugin thư viện kỹ thuật.
- Thư mục plugins/ProtocolLib chỉ chứa 2 tệp với tổng dung lượng 771 bytes trong báo cáo snapshot: plugins/ProtocolLib/config.yml (761 bytes trên ổ đĩa) và 1 tệp không có phần mở rộng bị bỏ qua khi tải snapshot.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MythicMobs (plugins/MythicMobs/config/config-general.yml): bật Compatibility.ProtocolLib.Enabled: true để hỗ trợ tương thích xử lý quái và hiệu ứng với ProtocolLib.
- LiteBans (plugins/LiteBans/config.yml): đặt use_protocollib: true để sử dụng ProtocolLib hỗ trợ xử lý gói tin và kiểm tra kết nối xử phạt.
- LeDatDMGIndicator (plugins/LeDatDMGIndicator/messages.yml): giao diện thông báo trạng thái hiển thị tham số ProtocolLib: {protocol}, sử dụng ProtocolLib trong quy trình hiển thị sát thương.
- ViaVersion (plugins/ViaVersion/config.yml): ghi nhận ràng buộc khi chạy chung với ProtocolLib sẽ không thể reload mà không kick người chơi (reload-disconnect-msg: Server reload, please rejoin!).
- Chạy song song với packetevents-spigot-2.14.0.jar: các plugin khác như VietHUD, LeDatHideName, LeDatCosmetics, LagFixer, TAB, LibsDisguises, zMenu, LeDatClone-Backend, LeDatAxKoth và hệ thống BossBar Tu Tiên trong MythicMobs sử dụng PacketEvents, trong khi nhóm plugin cần ProtocolLib vẫn dùng ProtocolLib.jar riêng.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không xác định được phiên bản cụ thể của ProtocolLib.jar do lỗi đọc descriptor trong snapshot (unpack requires a buffer of 32 bytes). Cần kiểm tra trực tiếp bản build của ProtocolLib.jar có hỗ trợ chuẩn Purpur 1.21.11 (version_history.json: 1.21.11-2568-f57bd86) hay không để tránh lỗi phản xạ hoặc mất gói tin.
- Chạy đồng thời cả ProtocolLib.jar và packetevents-spigot-2.14.0.jar trên cùng server 1.21.11 làm tăng chi phí xử lý trên Netty pipeline và bộ nhớ JVM. Tuy nhiên không thể gỡ bỏ ProtocolLib nếu MythicMobs, LiteBans và LeDatDMGIndicator vẫn đang bật cấu hình sử dụng nó.
- ViaVersion cảnh báo không được reload nóng khi có ProtocolLib vì sẽ buộc kick toàn bộ người chơi. Cần tuân thủ quy trình khởi động lại server thay vì dùng lệnh reload plugin.
- Thông số global.detailed error đang đặt false và suppressed reports để trống là hợp lý cho môi trường vận hành thật, nhưng nếu xuất hiện cảnh báo chat với quyền protocol.info thì cần bật detailed error: true tạm thời trên server thử nghiệm để truy vết nguyên nhân.
- Cấu hình script engine: JavaScript cho lệnh filter (hiện tắt do debug: false). Trên môi trường Java hiện đại của MC 1.21.11 không còn sẵn Nashorn JS engine trong JDK, nên nếu bật debug: true để dùng lệnh filter bằng JavaScript có thể gặp lỗi thiếu script engine.
- Mục auto updater.download: false và ignore version check để trống là thiết lập an toàn, giúp tránh tự động cập nhật bản chưa kiểm thử hoặc ép chạy sai phiên bản Minecraft.
