# Kênh Báo Cáo Plugin: RozenBossHitbox (server2_01e721c5)

- **Mã kênh (Unit ID)**: `rozenbosshitbox`
- **Loại**: `jar_only` | **JAR**: `RozenBossHitbox-1.0.0.jar`
- **Nhóm chức năng**: Sửa lỗi hitbox Boss / Hỗ trợ chiến đấu (Plugin chỉ có file JAR, lỗi đọc descriptor)
- **Trạng thái**: Chỉ có file JAR trong snapshot (plugins/RozenBossHitbox-1.0.0.jar, 17395 bytes); không có thư mục cấu hình và không đọc được descriptor do lỗi unpack requires a buffer of 32 bytes.

## 1. Vai Trò & Tóm Tắt
`RozenBossHitbox` trên server `server2_01e721c5` là một mục `jar_only` (`plugins/RozenBossHitbox-1.0.0.jar`, dung lượng 17395 bytes) không kèm thư mục cấu hình `plugins/RozenBossHitbox`. Quá trình trích xuất `plugin.yml`/`paper-plugin.yml` từ file JAR thất bại với lỗi `unpack requires a buffer of 32 bytes`, nên toàn bộ thông tin về `name`, `version`, `main`, `authors`, `depend`, `commands` và `permissions` đều đang trống (`null`/rỗng).

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có cấu hình hay dữ liệu vận hành cụ thể trong snapshot để xác nhận cơ chế bên trong của `RozenBossHitbox`. Xét theo tên gọi `RozenBossHitbox` và ngữ cảnh server TuTien Skyblock có sử dụng `RozenDungeon`, `MythicMobsPremium` và `ModelEngine`, suy đoán hợp lý nhất là đây là plugin tiện ích nhỏ dùng để tinh chỉnh hoặc sửa lỗi hitbox cho boss (ví dụ giúp người chơi đánh trúng các boss dùng model tùy biến hoặc boss phụ bản dễ dàng hơn). Tuy nhiên, phạm vi áp dụng thực tế (áp dụng cho boss nào, sửa theo packet hay thuộc tính entity) chưa thể kiểm chứng vì thiếu nội dung bytecode và không có file config.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Không có dữ liệu cấu hình được thiết lập: `dir_report: null`, `sample_files: []`, `special_summary: {}`, `config_excerpts: {}`.
- Thông tin thực tế duy nhất ghi nhận được trong snapshot là sự tồn tại của file `plugins/RozenBossHitbox-1.0.0.jar` với kích thước `17395` bytes (khoảng 17 KB), thuộc dạng `kind: "jar_only"`.
- Với kích thước rất nhỏ (17395 bytes) và không sinh thư mục cấu hình trong snapshot, nhiều khả năng plugin hoạt động như một bản vá đơn nhiệm không dùng file config ngoài (hoặc chưa từng tạo thư mục dữ liệu khi chạy).

## 4. Lệnh & Quyền Chính
- Không trích xuất được lệnh và quyền hạn: `commands: {}`, `permissions_count: 0`, `descriptor_type: null` do trình phân tích gặp lỗi `unpack requires a buffer of 32 bytes` khi đọc `RozenBossHitbox-1.0.0.jar`.
- Không có thư mục `plugins/RozenBossHitbox` hay file cấu hình YAML nào trong snapshot `server2_01e721c5` để đối chiếu tên lệnh hoặc node quyền.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương/hòm, tỷ lệ rơi, menu, lệnh, thế giới, quái/boss cụ thể, cửa hàng: không có dữ liệu trong snapshot (`dir_report: null`, `config_excerpts: {}`, `sample_files: []`).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không đọc được `depend` và `softdepend` từ JAR do lỗi trích xuất descriptor (`depend: []`, `softdepend: []`). Kết quả tìm kiếm trên toàn bộ snapshot `server2_01e721c5` cũng không ghi nhận file cấu hình của plugin khác tham chiếu tới `RozenBossHitbox`.
- Trong danh sách JAR của `server2_01e721c5` (`snapshot_index.json`), `RozenBossHitbox-1.0.0.jar` nằm cùng nhóm plugin nội bộ họ `Rozen*` (`RozenDungeon-1.0.0-SNAPSHOT.jar`, `RozenMenu-1.0.0.jar`, `RozenBannerInventoryFix-1.0.0.jar`, `RozenPackGuard-1.0.0.jar`, thư mục `RozenCaptcha` và `RozenUI`) và hệ sinh thái boss/model gồm `MythicMobsPremium-5.13.0-SNAPSHOT.jar`, `ModelEngine-4.0.9.jar`, `LibsDisguises-11.0.16.jar`, `ProtocolLib.jar`.
- Cần lưu ý khả năng tương tác gián tiếp với hệ thống anticheat đang chạy trên server (`Matrix_7.24.5.jar` và `TurtleAC.jar`): nếu plugin chỉnh sửa vùng va chạm hoặc tầm đánh trúng (hitbox) của boss ở phía server, anticheat có thể bị ảnh hưởng nếu không có cấu hình ngoại lệ tương ứng.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi phân tích cấu trúc JAR (`unpack requires a buffer of 32 bytes`): bộ trích xuất không đọc được dữ liệu ZIP/JAR của `plugins/RozenBossHitbox-1.0.0.jar`. Điều này có thể do file JAR trên server bị lỗi, bị cắt cụt dung lượng, đóng gói sai chuẩn ZIP, hoặc bị obfuscate/làm xáo trộn header. Cần kiểm tra trực tiếp `logs/latest.log` trên server gốc để xem Purpur 1.21.11 có nạp được plugin này hay đang báo `InvalidPluginException` khi khởi động.
- Không có thư mục cấu hình (`dir_report: null`): nếu plugin này thực sự đang chạy ổn định mà không sinh thư mục `plugins/RozenBossHitbox`, toàn bộ tham số hitbox, tên boss hoặc khoảng cách đánh rất có thể bị hardcode trong code Java, gây khó khăn khi cần điều chỉnh cho từng boss hoặc tái sử dụng.
- Thiếu dữ liệu kiểm chứng tương thích và bảo mật: do file `.jar` thực tế không lưu trong snapshot local và descriptor bị lỗi, không thể kiểm tra tương thích API Purpur 1.21.11, độ an toàn đa luồng, hay khả năng xung đột với `ModelEngine-4.0.9.jar`, `MythicMobsPremium-5.13.0-SNAPSHOT.jar`, `Matrix_7.24.5.jar` và `TurtleAC.jar`.
- Thông tin nhạy cảm: không phát hiện mật khẩu, token hay khóa bí mật nào trong dữ liệu trích xuất hiện có. Tuy nhiên vẫn cần lấy và kiểm tra lại trực tiếp file `RozenBossHitbox-1.0.0.jar` trên server nguồn trước khi đánh giá hoặc giữ lại vận hành.
