# Kênh Báo Cáo Plugin: SkBee (server1_7943d656)

- **Mã kênh (Unit ID)**: `skbee`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `SkBee-3.19.0.jar`
- **Nhóm chức năng**: Addon hỗ trợ Skript / Tiện ích lập trình kịch bản
- **Trạng thái**: Đang cài đặt với cấu hình mặc định, chưa có script sử dụng trực tiếp (cần kiểm tra thêm metadata JAR do lỗi đọc descriptor)

## 1. Vai Trò & Tóm Tắt
SkBee (SkBee-3.19.0.jar) là addon mở rộng cú pháp cho plugin Skript, hiện được cài đặt trên server Tu Tiên Purpur 1.21.11 (server1_7943d656) với cấu hình mặc định trong plugins/SkBee/config.yml nhưng chưa ghi nhận sử dụng trực tiếp trong các kịch bản Skript hiện hành.

## 2. Dùng Cho Việc Gì Trong Gameplay
SkBee là plugin mở rộng (addon) cho Skript, cung cấp các cú pháp nâng cao để kịch bản hóa NBT, Item Component, bảng điểm packet Fastboard, BossBar, vùng Bound tương tự WorldGuard, Dialog, công thức chế tạo tùy chỉnh, Raytrace, Structure, Villager và World Creator. Tuy nhiên, theo dữ liệu cấu hình và kịch bản thực tế trên server Tu Tiên server1_7943d656, SkBee hiện chỉ được cài đặt ở trạng thái mặc định như một thư viện dự phòng và chưa trực tiếp vận hành tính năng gameplay nào. Toàn bộ kịch bản Skript đang hoạt động (như cổng vào Thanh Vân Cốc và Tiên Môn từ sảnh spawn sang tutien_simulator, menu Đổi Chiến Lợi Phẩm gồm Ngọc Rèn và Đá Khảm, lệnh chọn vũ khí môn phái, tẩy thuộc tính tốn 200 Linh thạch) đều sử dụng cú pháp Skript cơ bản kết hợp skript-placeholders.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tệp cấu hình duy nhất trong thư mục dữ liệu là plugins/SkBee/config.yml (5,019 bytes), giữ gần như nguyên bản cấu hình mặc định của SkBee 3.19.0.
- Nhóm settings: debug = false, update-checker (enabled = false, async = false), use-paper-schedulers = false, fastboard-reverse-lines = false (dòng 1 ở trên, dòng 15 ở dưới), allow-nbt-force-load-unknown-version = false, allow-unsafe-nbt-operations = false.
- Nhóm elements: bật 21 nhóm cú pháp gồm advancement, boss-bar, bound, chunk-generator, damage-source, dialog, fastboard, fishing, game-event, item-component, nbt, property, raytrace, recipe, scoreboard, statistic, structure, switch-case, tick-manager, villager, world-creator (kèm auto-load-custom-worlds = true). Duy nhất tính năng thử nghiệm virtual-furnace đang tắt (false).
- Nhóm nbt-events: bật toàn bộ 5 sự kiện xóa NBT khỏi block khi có tác động gồm block-break, piston-extend, entity-change-block, block-explode, entity-explode (đều đặt true).
- Nhóm bound-events: bật đủ 11 sự kiện kiểm tra vùng bound gồm player-move, player-teleport, player-respawn, player-bed-enter, player-bed-leave, entity-mount, entity-dismount, vehicle-enter, vehicle-exit, vehicle-move, vehicle-destroy (đều đặt true).
- Nhóm runtime và special: disable-errors = false, disable-warnings = false (giữ hiển thị lỗi và cảnh báo), special.on-the-flip-side = true.

## 4. Lệnh & Quyền Chính
- Dữ liệu trích xuất jar_descriptor từ tệp SkBee-3.19.0.jar gặp lỗi "unpack requires a buffer of 32 bytes" nên các trường commands và permissions_count trả về rỗng (0). Không có lệnh hay quyền tùy chỉnh nào được cấu hình bên trong thư mục plugins/SkBee/.
- Trong các tệp kịch bản Skript đang hoạt động tại plugins/Skript/scripts/, không có lệnh nào gọi trực tiếp cú pháp của SkBee. Các lệnh hiện có như /ttforgeexchange, /blackflash, /thungrac, /K1 đến /K5, /shopdacbiet, /sdb, /chonvukhi, /tutorialdialogue, /taydiem đều dùng cú pháp Skript gốc hoặc skript-placeholders.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crate), tỷ lệ rơi, menu, cửa hàng (shop), quái vật hay thế giới tùy chỉnh nào được khai báo bên trong thư mục plugins/SkBee/ (chỉ có duy nhất 1 tệp config.yml).
- Đối chiếu các thành phần liên quan trong plugins/Skript/scripts/ để xác nhận không dùng SkBee: menu chest "Đổi Chiến Lợi Phẩm" (lệnh /ttforgeexchange) mở trạm MMOItems "tt-dungeon-forge-stones" (Ngọc Rèn) và "tt-dungeon-gemstones" (Đá Khảm); các thế giới "spawn", "tutien_simulator", "tutorial"; các môn phái "VANPHAP", "KIEMTON", "ANHSAT", "DUOCTIEN", "BATHE"; cùng cơ chế xóa vật phẩm cũ "gray dye" có tên chứa "Trống" khi người chơi vào server. Toàn bộ đều không gọi cú pháp SkBee.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Skript (phụ thuộc chính): SkBee là addon mở rộng cú pháp cho Skript, nhưng qua rà soát toàn bộ thư mục plugins/Skript/scripts/ trên snapshot (cả các tệp đang bật và các tệp tạm tắt có dấu gạch ngang ở đầu), chưa có kịch bản nào gọi trực tiếp cú pháp đặc thù của SkBee.
- NBTAPI (có mặt trong danh sách plugin của server): cấu hình SkBee chứa các tùy chọn tương thích NBT-API (allow-nbt-force-load-unknown-version = false, allow-unsafe-nbt-operations = false) và listener nbt-events cho block.
- Các hệ thống khác trên server như WorldGuard, Multiverse-Core, VoidGen, TAB, MMOItems, MMOCore và zMenu đã đảm nhận phần lớn mảng bảo vệ vùng, thế giới, bảng điểm, vật phẩm và giao diện, nên các nhóm tính năng tương ứng của SkBee (bound, world-creator, fastboard, recipe) không có dấu hiệu đang được sử dụng.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất descriptor của tệp JAR: SkBee-3.19.0.jar (2,371,115 bytes) báo lỗi "unpack requires a buffer of 32 bytes" khi công cụ audit đọc metadata. Cần kiểm tra tính toàn vẹn tệp JAR và nhật ký khởi động thực tế để xác nhận SkBee 3.19.0 nạp thành công trên Purpur 1.21.11 cùng phiên bản Skript đang dùng.
- Lãng phí tài nguyên do giữ bật toàn bộ listener mặc định: nhóm bound-events đang bật cả 11 sự kiện nặng (đáng chú ý là player-move và vehicle-move) và nbt-events bật 5 sự kiện block, trong khi server đã có WorldGuard và không có kịch bản nào dùng bound hay block NBT của SkBee. Việc bật sẵn player-move trên server MMORPG đông người chơi tạo chi phí kiểm tra sự kiện không cần thiết.
- Rủi ro chồng chéo tính năng: 21 nhóm trong elements gần như đều bật (kể cả fastboard, scoreboard, world-creator với auto-load-custom-worlds = true, chunk-generator, bound), dễ gây xung đột hoặc trùng lặp nếu quản trị viên viết thêm script dùng các phần tử này song song với TAB, WorldGuard và Multiverse-Core.
- Điểm tốt về an toàn cấu hình: allow-nbt-force-load-unknown-version = false và allow-unsafe-nbt-operations = false giúp tránh lỗi xung đột luồng và giảm nguy cơ sập server khi chạy trên Purpur 1.21.11; disable-errors và disable-warnings đều đặt false nên lỗi runtime vẫn được báo rõ trên console.
- Khuyến nghị xử lý: rà soát nhu cầu giữ SkBee với đội ngũ vận hành. Nếu chưa có kịch bản nào dùng SkBee, nên gỡ bỏ plugin để gọn máy chủ; nếu giữ lại dự phòng, hãy tắt bound, toàn bộ nbt-events, world-creator, chunk-generator, fastboard và các element chưa dùng trong plugins/SkBee/config.yml.
