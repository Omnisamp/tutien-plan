# Kênh Báo Cáo Plugin: VoidGen (server1_7943d656)

- **Mã kênh (Unit ID)**: `voidgen`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `VoidGen-2.3.6.jar`
- **Nhóm chức năng**: World Generator / Infrastructure Utility
- **Trạng thái**: Đang hoạt động với cấu hình mặc định (settings.yml) và đã được tích hợp vào 3 thế giới trong Multiverse-Core, cần tinh chỉnh tắt chế độ debug verbose và kiểm tra lại tính toàn vẹn metadata JAR.

## 1. Vai Trò & Tóm Tắt
VoidGen (VoidGen-2.3.6.jar, 459644 bytes) là plugin hạ tầng tạo thế giới khoảng không (void chunk generator), đảm bảo các chunk mới mở rộng ở các map xây dựng sẵn (spawn, phó bản Dungeon, khu vực tutien_zones) không bị sinh địa hình vanilla chèn lấn và tiết kiệm tài nguyên CPU/RAM khi load chunk.

## 2. Dùng Cho Việc Gì Trong Gameplay
VoidGen giúp tạo ra các thế giới khoảng không hoàn toàn (void world) không có địa hình tự nhiên, giảm tải sinh chunk và giảm dung lượng lưu trữ cho server Tu Tiên / MMORPG. Trên thực tế server này, 3 không gian gameplay quan trọng được xây dựng trên nền VoidGen là: thế giới spawn (khu vực sảnh chính và khu đấu trường PvP tại tọa độ riêng), thế giới Dungeon (các khu phó bản dungeon1, dungeon2, dungeon3 kèm safezone cho người chơi săn boss/farm quái), và thế giới tutien_zones (khu vực tranh đoạt lãnh thổ capture_zone_01, capture_zone_02, capture_zone_03 với tình trạng tắt spawn quái tự nhiên và tắt thời tiết).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- File cấu hình duy nhất trong thư mục plugin là plugins/VoidGen/settings.yml (255 bytes), gồm 3 tùy chọn đang giữ mặc định: check_for_updates: 'yes' (kiểm tra cập nhật), enable_metrics: 'yes' (gửi thống kê bStats ID 26816), và enable_verbose: 'yes' (bật thông báo debug).
- Trong plugins/Multiverse-Core/worlds.yml, VoidGen được gán làm bộ tạo địa hình (generator) cho 3 thế giới: Dungeon (generator: VoidGen), spawn (generator: VoidGen:.), và tutien_zones (generator: VoidGen).
- Trong bukkit.yml không cấu hình mục worlds cho VoidGen, và server.properties dùng level-name=world với level-type=minecraft:normal, nghĩa là VoidGen chỉ áp dụng cho các thế giới phụ quản lý bởi Multiverse-Core.

## 4. Lệnh & Quyền Chính
- Trong dữ liệu trích xuất của VoidGen-2.3.6.jar (jar_descriptor), mục commands và permissions_count hiện đang rỗng ({} và 0) do trình đọc metadata JAR gặp lỗi: unpack requires a buffer of 32 bytes.
- Trong plugins/VoidGen/settings.yml không khai báo lệnh hay quyền hạn nào. VoidGen hoạt động chủ yếu như một ChunkGenerator thông qua tham số generator của Multiverse-Core thay vì lệnh người chơi.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có dữ liệu về vật phẩm, rương, tỷ lệ, menu GUI, cửa hàng (shop), hay danh sách quái riêng bên trong plugin VoidGen. Plugin này chỉ cung cấp bộ tạo chunk rỗng.
- Danh sách thế giới sử dụng VoidGen trong plugins/Multiverse-Core/worlds.yml: Dungeon (tọa độ spawn x -0.72, y 60.0, z 15.43, bật spawn monster và animal, pvp true), spawn (tọa độ spawn x -598.16, y 168.0, z -50.55, generator VoidGen:.), và tutien_zones (tọa độ spawn x 0.5, y 84.0, z 28.5, tắt weather, tắt adjust-spawn, tắt toàn bộ spawn monster/animal/water_animal).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Multiverse-Core: Gọi trình tạo chunk VoidGen trong plugins/Multiverse-Core/worlds.yml cho 3 thế giới Dungeon, spawn, và tutien_zones (các thế giới khác như world, world_nether, world_the_end, MMORPG, rozen_tower để trống generator).
- WorldGuard: Bảo vệ và chia khu vực gameplay xây dựng trên nền thế giới trống của VoidGen. Cụ thể, Dungeon có các region safezonebicanh, safe, safezone3, dungeon1, dungeon2, dungeon3. Thế giới spawn có region spawn (chống phá hủy, bất tử, tắt PvP, tắt spawn quái) và region pvp (bật PvP). Thế giới tutien_zones có __global__ (chặn đặt/phá block, chặn sát thương rơi, tắt PvP chung) và các region capture_zone_01, capture_zone_02, capture_zone_03 (bật PvP).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro spam log console: Trong plugins/VoidGen/settings.yml đang để enable_verbose: 'yes'. Khi chạy thực tế và sinh nhiều chunk, log debug có thể in liên tục gây đầy file log. Khuyến nghị đổi thành 'false' hoặc 'no' theo hướng dẫn trong file cấu hình để tắt debug trên server chính.
- Lỗi đọc metadata file JAR: Công cụ trích xuất ghi nhận lỗi unpack requires a buffer of 32 bytes khi phân tích VoidGen-2.3.6.jar (không đọc được plugin.yml, tên, phiên bản, lệnh). Cần kiểm tra lại file JAR trên máy chủ xem có bị hỏng/cắt file hay dùng nén đặc biệt không, đảm bảo server load plugin bình thường không lỗi.
- Đồng bộ cú pháp generator trong Multiverse-Core: Thế giới spawn đang cấu hình generator: VoidGen:. trong khi Dungeon và tutien_zones dùng generator: VoidGen. Nên kiểm tra xem tham số :. có thực sự cần thiết cho thế giới spawn hay không để tránh nhầm lẫn khi bảo trì.
- Phụ thuộc khởi động với Multiverse-Core: Nếu VoidGen bị tắt hoặc lỗi khi khởi động trước khi Multiverse-Core tải 3 thế giới Dungeon, spawn, tutien_zones, các chunk mới phát sinh ngoài vùng đã build sẽ sinh ra đất đá vanilla gây vỡ kiến trúc map.
- An toàn rơi xuống void và kiểm tra cập nhật: check_for_updates: 'yes' tạo kết nối mạng kiểm tra phiên bản mới khi khởi động, có thể tắt nếu muốn khởi động nhanh và ổn định. Ngoài ra, vì cả 3 map là void world, cần đảm bảo WorldGuard luôn bao phủ rào chắn hoặc xử lý dịch chuyển khi người chơi rơi xuống dưới mức Y thấp ở Dungeon và spawn (không như tutien_zones đã bật fall-damage: deny ở __global__).
