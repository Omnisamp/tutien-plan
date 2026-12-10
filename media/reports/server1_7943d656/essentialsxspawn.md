# Kênh Báo Cáo Plugin: EssentialsXSpawn (server1_7943d656)

- **Mã kênh (Unit ID)**: `essentialsxspawn`
- **Loại**: `jar_only` | **JAR**: `EssentialsXSpawn-2.21.2.jar`
- **Nhóm chức năng**: Quản lý điểm xuất hiện, tân thủ và hồi sinh (Module mở rộng của EssentialsX)
- **Trạng thái**: Đã cài đặt dưới dạng module của Essentials (plugins/EssentialsXSpawn-2.21.2.jar) và có cấu hình hoạt động trong plugins/Essentials/spawn.yml cùng plugins/Essentials/config.yml; tuy nhiên file JAR trong dữ liệu trích xuất bị lỗi khi đọc descriptor ("unpack requires a buffer of 32 bytes").

## 1. Vai Trò & Tóm Tắt
EssentialsXSpawn (phiên bản 2.21.2) là module mở rộng chính thức của EssentialsX, chịu trách nhiệm định nghĩa điểm xuất hiện (spawnpoint), xử lý vị trí đăng nhập (spawn-on-join), luồng tân thủ lần đầu vào server (newbies) và quy tắc hồi sinh sau khi chết (respawn) trên server Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay server Tu Tiên / MMORPG, EssentialsXSpawn đóng vai trò cổng tiếp nhận trung tâm: mọi người chơi khi đăng nhập (kể cả tân thủ lần đầu hay người chơi cũ quay lại) đều được đưa về khu vực sảnh chính tại tọa độ trên cao (y: 183.0) của thế giới spawn. Từ đây họ sử dụng /spawn để quay về sảnh khi đang đi farm ở các thế giới khác (như MMORPG, tutien_zones, Dungeon, rozen_tower, world) hoặc khi chưa đặt /home. Tích hợp với cài đặt an toàn dịch chuyển (bất tử 4 giây, chờ 3 giây trước khi dịch chuyển) giúp hạn chế việc người chơi dùng /spawn để thoát giao tranh tức thì và chống bị đánh trong lúc vừa load map sảnh.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Điểm spawn mặc định (plugins/Essentials/spawn.yml): nhóm default đặt tại thế giới spawn (UUID 7697c688-f55e-43cf-84fb-60befc957b81), tọa độ x: -598.6239991898523, y: 183.0, z: -111.52814678437052, yaw: 2.7214248180389404, pitch: 3.8999805450439453.
- Đưa người chơi về spawn khi đăng nhập (plugins/Essentials/config.yml): spawn-on-join: true với spawn-join-listener-priority: high, ép toàn bộ người chơi về điểm default tại world spawn mỗi lần vào server.
- Cấu hình tân thủ (newbies trong plugins/Essentials/config.yml): newbies.spawnpoint: default, newbies.announce-format: '' (tắt thông báo toàn server khi có tân thủ vào lần đầu), newbies.kit: '' (không phát kit tân thủ tự động khi mới vào).
- Cấu hình hồi sinh (plugins/Essentials/config.yml): respawn-listener-priority: lowest, respawn-at-home: false, respawn-at-home-bed: true (vô hiệu vì respawn-at-home đang tắt), respawn-at-anchor: false, random-spawn-location: "none", random-respawn-location: "none".
- Tham số dịch chuyển kế thừa từ Essentials: teleport-delay: 3 giây, teleport-cooldown: 3 giây, teleport-invulnerability: 4 giây bất tử sau khi dịch chuyển, teleport-safety: true, teleport-to-center: true, is-water-safe: false, spawn-if-no-home: true (gõ /home khi chưa đặt nhà sẽ đưa về spawn), teleport-when-freed: back.
- Ngôn ngữ thông báo: locale: vi trong Essentials/config.yml, sử dụng file messages_vi.properties (ví dụ thông báo spawnSet đã Việt hóa thành "Đã đặt điểm nhập thế cho nhóm {0}").

## 4. Lệnh & Quyền Chính
- Lệnh người chơi: /spawn (được bật trong mục player-commands của plugins/Essentials/config.yml dòng 338, cho phép người chơi quay về điểm spawn default).
- Lệnh quản trị (module EssentialsXSpawn): /setspawn [nhóm] để đặt tọa độ xuất hiện theo nhóm người chơi (lưu vào plugins/Essentials/spawn.yml). Hiện tại chỉ có nhóm default.
- Quyền cơ bản của module: essentials.spawn (đã mở trong player-commands), essentials.spawn.others, essentials.setspawn (dành cho quản trị viên), essentials.spawn-on-join.exempt (miễn đưa về spawn khi đăng nhập nếu được cấp qua LuckPerms).
- Lưu ý về file JAR trích xuất: trong dữ liệu jar_descriptor của EssentialsXSpawn-2.21.2.jar (21057 bytes) đang báo lỗi đọc descriptor "unpack requires a buffer of 32 bytes", nên danh sách lệnh/quyền từ plugin.yml bên trong JAR không được tool trích xuất trực tiếp mà đối chiếu từ cấu hình thực tế trong thư mục Essentials.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- EssentialsXSpawn không tạo menu GUI, rương (crate), shop hay quái vật riêng. Vật phẩm tân thủ (newbies.kit) hiện đang để rỗng (''), tức không phát đồ khởi đầu qua plugin này (các kit mẫu trong Essentials/kits.yml như tools, dtools, notch, color chỉ là kit mặc định của Essentials).
- Thế giới liên quan trực tiếp trong dữ liệu: thế giới "spawn" (generator VoidGen:., pvp: true, difficulty: easy, keep-spawn-in-memory: false) nơi đặt điểm xuất hiện default tại (-598.62, 183.0, -111.53).
- Các thế giới khác tồn tại song song trên server trong Multiverse-Core/worlds.yml: Dungeon, MMORPG, rozen_tower, tutien_zones, world (level-name mặc định trong server.properties), world_nether, world_the_end.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Essentials (bắt buộc): EssentialsXSpawn không có thư mục cấu hình riêng mà đọc trực tiếp từ plugins/Essentials/spawn.yml và phần "EssentialsX Spawn + New Players" trong plugins/Essentials/config.yml.
- Multiverse-Core: đang quản lý 8 thế giới (Dungeon, MMORPG, rozen_tower, spawn, tutien_zones, world, world_nether, world_the_end). Trong Multiverse-Core/config.yml, first-spawn-override: false và enable-join-destination: false nên EssentialsXSpawn nắm quyền đưa người chơi về world spawn khi join. Tuy nhiên, Multiverse-Core đặt player-respawn: low, default-respawn-in-overworld: true, default-respawn-within-same-world: true, enforce-respawn-at-world-spawn: true, trong khi Essentials đặt respawn-listener-priority: lowest.
- VoidGen: thế giới spawn sử dụng generator "VoidGen:." trong Multiverse-Core/worlds.yml, tạo thành khu vực hub lơ lửng trên không cho spawn và các warp dịch vụ.
- TuTienCore và hệ thống warp: trong commands.yml có alias /warp và /warps trỏ về tutiencore:khu, đồng thời thư mục Essentials/warps/ vẫn có nhiều điểm warp nằm trong world spawn (như crate, dotpha, tiendao, luyendan, luyenkhi, tuluyen, dungeon, pvp, wordboss) kết nối người chơi từ khu spawn chính sang các hoạt động tu tiên.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc JAR descriptor: jar_descriptor của EssentialsXSpawn-2.21.2.jar báo lỗi "unpack requires a buffer of 32 bytes". Cần kiểm tra lại tính toàn vẹn của file JAR trên máy chủ thật (xem có bị hỏng file khi tải/đóng gói hay không) bằng cách chạy thử hoặc kiểm tra zip header.
- Xung đột ưu tiên hồi sinh giữa EssentialsXSpawn và Multiverse-Core: Essentials/config.yml đang để respawn-listener-priority: lowest, còn Multiverse-Core/config.yml đang để player-respawn: low và default-respawn-within-same-world: true, enforce-respawn-at-world-spawn: true. Theo thứ tự sự kiện Bukkit, Multiverse-Core (LOW) sẽ ghi đè lên EssentialsXSpawn (LOWEST). Ngoài ra, tọa độ spawn của Multiverse trong world spawn là (-598.16, 168.0, -50.55), lệch 15 block chiều cao và hơn 60 block theo trục Z so với tọa độ Essentials/spawn.yml (-598.62, 183.0, -111.53). Nếu chết tại world spawn hoặc dùng Multiverse để hồi sinh, người chơi có thể bị đưa về tọa độ thấp hơn (y: 168) thay vì sảnh chính (y: 183).
- Bật PvP ngay tại thế giới spawn: trong Multiverse-Core/worlds.yml, world spawn đang để pvp: true, trong khi Essentials/config.yml cũng không tắt PvP toàn cục (protect.disable.pvp: false). Cần xác nhận WorldGuard region tại khu vực (-598, 183, -111) đã chặn PvP hay chưa để tránh người chơi đánh nhau ngay tại điểm spawn-on-join.
- keep-spawn-in-memory đang là false ở world spawn: mỗi lần nhiều người chơi đăng nhập đồng loạt (vì spawn-on-join: true) hoặc gõ /spawn, server phải nạp lại chunk khu vực spawn nếu không có ai đứng ở đó. Nên cân nhắc bật keep-spawn-in-memory: true cho world spawn nếu lượng người chơi ra vào thường xuyên.
- respawn-at-home: false nhưng respawn-at-home-bed: true: cấu hình này không gây lỗi nhưng dễ gây hiểu nhầm cho quản trị viên (tính năng hồi sinh tại giường không hoạt động vì respawn-at-home đang tắt). Nếu muốn người chơi khi chết luôn về sảnh chính tại world spawn, cần đặt respawn-listener-priority: high và kiểm tra lại quy tắc hồi sinh của Multiverse-Core.
