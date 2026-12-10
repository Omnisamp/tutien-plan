# Kênh Báo Cáo Plugin: SkBee (server2_01e721c5)

- **Mã kênh (Unit ID)**: `skbee`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `SkBee-3.19.0.jar`
- **Nhóm chức năng**: Skript Addon / Scripting API Extension
- **Trạng thái**: Installed - Default Stock Config, Unused in Active Scripts

## 1. Vai Trò & Tóm Tắt
SkBee (SkBee-3.19.0.jar) là plugin addon mở rộng cú pháp cho Skript trên server2_01e721c5 (Purpur 1.21.11). Hiện tại plugin chỉ có duy nhất file cấu hình mặc định plugins/SkBee/config.yml, bật sẵn 21/22 module tính năng và toàn bộ listener NBT/Bound nhưng chưa ghi nhận script hay plugin nào trên server sử dụng trực tiếp.

## 2. Dùng Cho Việc Gì Trong Gameplay
SkBee là plugin addon hỗ trợ cho Skript, bổ sung các cú pháp nâng cao của Minecraft hiện đại (1.20.4 - 1.21+) như Item Components, NBT, Dialog, Fastboard, BossBar, Bound (vùng chọn), RayTrace, Recipe, Villager/Merchant, Structure, Tick Manager và World Creator. Trên server2_01e721c5 (Purpur 1.21.11, hệ thống TuTien Skyblock), SkBee hiện đang ở trạng thái cài đặt mặc định để làm thư viện mở rộng dự phòng cho Skript, chưa tham gia trực tiếp vào luồng gameplay chính (các tính năng gameplay trong Skript như dialogue hướng dẫn tân thủ, đổi key vote, bridge votepoints, tẩy thuộc tính MMOCore, nhận linh thú và lệnh tắt của server hiện đều chạy bằng cú pháp Skript gốc kết hợp PlaceholderAPI và lệnh console sang plugin khác).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Thông tin chung: SkBee-3.19.0.jar (2,366,712 bytes), chỉ có 1 file cấu hình plugins/SkBee/config.yml (5,018 bytes, 166 dòng), không có file dữ liệu con nào khác.
- settings: debug tắt (false), update-checker bật (enabled: true, async: false), use-paper-schedulers tắt (false), fastboard-reverse-lines tắt (false), allow-nbt-force-load-unknown-version tắt (false), allow-unsafe-nbt-operations tắt (false).
- elements đang bật (21/22 module): advancement, boss-bar, bound, chunk-generator, damage-source, dialog, fastboard, fishing, game-event, item-component, nbt, property, raytrace, recipe, scoreboard, statistic, structure, switch-case, tick-manager, villager, world-creator (kèm auto-load-custom-worlds: true).
- elements đang tắt (1/22 module): virtual-furnace (false).
- nbt-events đang bật toàn bộ 5 listener: block-break, piston-extend, entity-change-block, block-explode, entity-explode đều để true.
- bound-events đang bật toàn bộ 11 listener: player-move, player-teleport, player-respawn, player-bed-enter, player-bed-leave, entity-mount, entity-dismount, vehicle-enter, vehicle-exit, vehicle-move, vehicle-destroy đều để true.
- runtime và special: disable-errors: false, disable-warnings: false, special.on-the-flip-side: true.

## 4. Lệnh & Quyền Chính
- Dữ liệu jar_descriptor gặp lỗi unpack requires a buffer of 32 bytes nên danh sách lệnh và quyền trong file plugin.yml/paper-plugin.yml của SkBee-3.19.0.jar không được trích xuất tự động.
- Trong plugins/SkBee/config.yml không khai báo lệnh hay node quyền riêng nào. Các lệnh trong Skript trên server hiện được định nghĩa tại plugins/Skript/scripts/ nhưng không sử dụng cú pháp lệnh hay hiệu ứng đặc thù của SkBee.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ rơi, menu GUI, shop, quái vật hay thế giới tùy chỉnh nào được khai báo trong plugins/SkBee/config.yml vì SkBee chỉ là thư viện addon cung cấp cú pháp cho Skript, không chứa dữ liệu gameplay độc lập.
- Trong thư mục plugins/SkBee/ không có file lưu trữ vùng Bound, công thức hay thế giới tùy chỉnh nào được tạo ra.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Skript: SkBee là addon mở rộng cú pháp cho plugin Skript. Tuy nhiên qua kiểm tra 6 file script đang hoạt động trong plugins/Skript/scripts/ (core.sk, dialogue.sk, shopvote_key.sk, votepoints_bridge.sk, mmocore_taythuoctinh.sk, nhanlinhthu.sk) và quét toàn bộ thư mục plugins/, hiện chưa có script hoặc cấu hình nào gọi trực tiếp cú pháp hay tính năng của SkBee.
- Các tính năng mà SkBee sẵn sàng cung cấp cho hệ sinh thái TuTien Skyblock nếu được gọi qua Skript gồm: thao tác Item Component và NBT (gắn dữ liệu tùy chỉnh cho vật phẩm, khối), tạo Dialog (Minecraft 1.21+), Fastboard/Scoreboard/BossBar theo gói tin, Bound (vùng không gian tương tự WorldGuard), Recipe tùy chỉnh, Structure và World Creator.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lãng phí tài nguyên listener do để cấu hình mặc định: toàn bộ 11 sự kiện trong bound-events (bao gồm player-move, vehicle-move, player-teleport) và 5 sự kiện trong nbt-events (block-break, piston-extend, entity-change-block, block-explode, entity-explode) đều đang bật true trong khi không có script nào sử dụng Bound hay Block NBT. Nên tắt các elements và listener không dùng tới để giảm tải cho main thread.
- update-checker chạy đồng bộ: settings.update-checker.enabled đang là true và async đang là false, có nguy cơ làm chậm quá trình khởi động server nếu kết nối mạng kiểm tra phiên bản bị trễ. Nên đặt async: true hoặc tắt update-checker trên môi trường production.
- Chưa bật use-paper-schedulers: settings.use-paper-schedulers đang để false trên server Purpur 1.21.11 (nhánh Paper). Cần kiểm tra nhu cầu tương thích nếu sau này có script dùng tính năng scheduler của SkBee.
- Lỗi đọc descriptor JAR trong báo cáo trích xuất: jar_descriptor báo lỗi unpack requires a buffer of 32 bytes nên thông tin metadata trong file JAR chưa được xác minh tự động, tuy nhiên file SkBee-3.19.0.jar vẫn có kích thước hợp lệ (2,366,712 bytes) và config.yml đã được sinh đầy đủ.
- Bảo mật và dữ liệu nhạy cảm: không phát hiện mật khẩu, token API hay thông tin bí mật trong plugins/SkBee/config.yml. Các tùy chọn nguy hiểm như allow-nbt-force-load-unknown-version và allow-unsafe-nbt-operations đều đang được tắt (false) an toàn.
