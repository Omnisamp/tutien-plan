# Kênh Báo Cáo Plugin: RozenPackGuard (server2_01e721c5)

- **Mã kênh (Unit ID)**: `rozenpackguard`
- **Loại**: `jar_only` | **JAR**: `RozenPackGuard-1.0.0.jar`
- **Nhóm chức năng**: Plugin nội bộ - Bảo vệ hoặc kiểm tra Resource Pack (chỉ có file JAR, chưa trích xuất được dữ liệu cấu hình)
- **Trạng thái**: Chỉ có file JAR trong snapshot (jar_only), lỗi đọc JAR descriptor ('unpack requires a buffer of 32 bytes'), không tồn tại thư mục cấu hình plugins/RozenPackGuard.

## 1. Vai Trò & Tóm Tắt
RozenPackGuard là một plugin nội bộ rất nhẹ (file plugins/RozenPackGuard-1.0.0.jar nặng 8,385 bytes, phiên bản 1.0.0 theo tên file) nằm trong bộ plugin họ Rozen của server2_01e721c5. Trong bản chụp audit hiện tại, plugin ở trạng thái jar_only (không có thư mục cấu hình đi kèm) và việc đọc metadata bên trong JAR bị lỗi ('unpack requires a buffer of 32 bytes'), do đó mọi thông tin về tác giả, class chính, lệnh, quyền và danh sách plugin phụ thuộc đều chưa đọc được. Suy luận theo tên gọi, đây là plugin phụ trách bảo vệ hoặc kiểm soát Resource Pack phía client, nhưng hiện chưa có dữ liệu cấu hình hay mã nguồn giải dịch để khẳng định chi tiết tính năng.

## 2. Dùng Cho Việc Gì Trong Gameplay
Từ dữ liệu trích xuất thực tế, không có cấu hình, menu, vật phẩm, rương, tỷ lệ, lệnh, thế giới, quái hay shop nào được ghi nhận cho RozenPackGuard nên không thể xác nhận hành vi gameplay cụ thể từ file cấu hình. Xét theo tên gọi RozenPackGuard và bối cảnh server Purpur 1.21.11 đang dùng Nexo để hiển thị giao diện, icon và trang bị Tu Tiên tùy biến, khả năng cao (suy luận từ tên plugin, chưa kiểm chứng trong JAR) plugin này được viết ra để kiểm tra trạng thái tải Resource Pack của người chơi hoặc chặn người chơi từ chối/bypass pack khi tham gia server. Tuy nhiên vai trò chính xác cần được xác minh lại bằng cách kiểm tra trực tiếp bytecode của file JAR.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Không ghi nhận tính năng nào được cấu hình qua file ngoài vì loại dữ liệu là jar_only, dir_report là null và config_excerpts hoàn toàn rỗng.
- Chỉ phát hiện duy nhất file plugins/RozenPackGuard-1.0.0.jar với dung lượng 8,385 bytes (khoảng 8.2 KB), không có thư mục plugins/RozenPackGuard đi kèm trong snapshot.
- Toàn bộ thông tin descriptor (descriptor_type, name, version, main, description, authors, depend, softdepend) đều trả về null hoặc rỗng do lỗi giải nén cấu trúc JAR ('unpack requires a buffer of 32 bytes').
- Không có file mẫu (sample_files: []) và không có tóm tắt chuyên biệt (special_summary: {}).

## 4. Lệnh & Quyền Chính
- Không trích xuất được lệnh nào (commands: {}) và số quyền ghi nhận là 0 (permissions_count: 0) do bộ phân tích gặp lỗi 'unpack requires a buffer of 32 bytes' khi đọc descriptor của file plugins/RozenPackGuard-1.0.0.jar.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có dữ liệu vật phẩm, rương, tỷ lệ, menu, lệnh, thế giới, quái hay shop nào thuộc RozenPackGuard trong dữ liệu audit (thư mục plugins/RozenPackGuard không tồn tại trên snapshot và config_excerpts rỗng).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Trong jar_descriptor, cả hai trường depend và softdepend đều rỗng vì không đọc được plugin.yml hoặc paper-plugin.yml từ file JAR.
- Trong cùng hệ thống plugin trên server2_01e721c5, server đang cài Nexo (nexo-1.27 (1).jar với 61 file .yml chứa custom items và glyphs Tu Tiên như tutien_gui.yml, tutien_escape_menu.yml, dong_phu.yml), packetevents-spigot-2.12.0.jar và các plugin nội bộ họ Rozen (RozenCaptcha, RozenDungeon, RozenMenu, RozenUI, RozenBannerInventoryFix, RozenBossHitbox).
- Trong server.properties, cấu hình resource pack mặc định của vanilla đang tắt (require-resource-pack=false, resource-pack để trống). Chưa có bằng chứng trực tiếp xác nhận RozenPackGuard có hook vào Nexo hay PacketEvents hay không vì chưa đọc được bytecode bên trong JAR.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Mù thông tin khi audit do lỗi trích xuất JAR: Lỗi 'unpack requires a buffer of 32 bytes' khiến toàn bộ metadata (main class, API version, commands, permissions, dependencies) đều bị khuyết, không thể đánh giá độ an toàn luồng (như tương thích Folia hay async) hoặc các listener đang lắng nghe sự kiện gì.
- Nguy cơ hardcode toàn bộ cấu hình: Do không có thư mục plugins/RozenPackGuard và bất kỳ file .yml nào đi kèm, rất có khả năng thông báo, điều kiện kiểm tra pack, thời gian chờ hoặc lệnh thực thi đang bị viết cứng trực tiếp trong code Java (hoặc plugin này đang không được server load thành công).
- Rủi ro toàn vẹn file JAR: Cần kiểm tra trực tiếp file plugins/RozenPackGuard-1.0.0.jar trên server gốc để chắc chắn file JAR không bị hỏng/cắt cụt (lỗi 32 bytes thường xảy ra khi đọc header ZIP thất bại hoặc file không đầy đủ) và xem console lúc khởi động Purpur 1.21.11 có báo lỗi load plugin này hay không.
- Rủi ro tương thích Resource Pack trên 1.21.11: Nếu plugin can thiệp vào sự kiện tải Resource Pack mà không đồng bộ với cơ chế gửi multi-pack của Nexo hoặc người chơi Bedrock/Geyser (nếu có), người chơi có thể bị kẹt hoặc bị kick oan khi vào server.
- Khuyến nghị xử lý: Tải trực tiếp và kiểm tra tính toàn vẹn của plugins/RozenPackGuard-1.0.0.jar, đối chiếu log khởi động server, dịch ngược file JAR nhỏ (8,385 bytes) để xác định chính xác hành vi rồi quyết định giữ lại, viết lại theo hướng cấu hình YAML rõ ràng hoặc loại bỏ nếu Nexo đã đảm nhiệm đủ việc ép tải pack.
