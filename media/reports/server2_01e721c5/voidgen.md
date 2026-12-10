# Kênh Báo Cáo Plugin: VoidGen (server2_01e721c5)

- **Mã kênh (Unit ID)**: `voidgen`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `VoidGen-2.3.6.jar`
- **Nhóm chức năng**: World Generator / Hạ tầng tạo thế giới rỗng (Void World)
- **Trạng thái**: Đang hoạt động với cấu hình mặc định, có 1 thư mục dư thừa đặt nhầm và một số điểm cần tối ưu trong vận hành.

## 1. Vai Trò & Tóm Tắt
VoidGen-2.3.6.jar (457352 bytes) là plugin tạo thế giới trống (void chunk generator) trên server Purpur 1.21.11. Dữ liệu cấu hình riêng của plugin rất tối giản, chỉ gồm 1 file plugins/VoidGen/settings.yml với 3 tùy chọn cơ bản và một thư mục ViaVersion bị đặt nhầm bên trong. Vai trò thực tế của plugin thể hiện qua file plugins/Multiverse-Core/worlds.yml với 4 thế giới đang gán generator VoidGen.

## 2. Dùng Cho Việc Gì Trong Gameplay
VoidGen là plugin bộ tạo chunk (ChunkGenerator) tạo các thế giới trống hoàn toàn (void world) không có địa hình tự nhiên. Trên server2_01e721c5, plugin này đóng vai trò nền hạ tầng để tạo không gian trống cho các khu vực được build thủ công hoặc khu vực sự kiện/phó bản gồm: thế giới chính spawn (level-name trong server.properties), khu vực phó bản Dungeon, khu vực đánh Boss thế giới WordBoss (môi trường the_end), và khu vực hướng dẫn người chơi mới tutorial. Việc dùng thế giới void giúp giảm tải sinh chunk vanila không cần thiết và ngăn địa hình tự nhiên lấn vào các công trình xây dựng.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- plugins/VoidGen/settings.yml cấu hình check_for_updates: 'yes' để kiểm tra cập nhật tự động khi khởi động.
- plugins/VoidGen/settings.yml cấu hình enable_metrics: 'yes' để thu thập và gửi số liệu bStats (ID 26816).
- plugins/VoidGen/settings.yml cấu hình enable_verbose: 'yes' để bật toàn bộ thông điệp debug log của plugin.
- plugins/VoidGen/ViaVersion/ chứa một thư mục đặt nhầm gồm plugins/VoidGen/ViaVersion/config.yml (cấu hình ViaVersion bị chép nhầm vào trong thư mục VoidGen) và plugins/VoidGen/ViaVersion/VoidGen/settings.yml (bản sao trùng lặp với plugins/VoidGen/settings.yml).
- Trong Multiverse-Core (plugins/Multiverse-Core/worlds.yml), có 4 thế giới đang gán bộ tạo địa hình VoidGen gồm: Dungeon (environment: normal, difficulty: hard, pvp: true, generator: VoidGen, spawn x -0.72, y 60.0, z 15.43), WordBoss (environment: the_end, difficulty: easy, pvp: true, generator: VoidGen, spawn x 0.5, y 65.0, z 0.5), spawn (environment: normal, difficulty: easy, pvp: true, generator: VoidGen:., spawn x 0.64, y 65.0, z 0.55), và tutorial (environment: normal, difficulty: easy, pvp: true, generator: VoidGen, spawn x -21.74, y 68.0, z 8.76).

## 4. Lệnh & Quyền Chính
- Metadata trích xuất từ VoidGen-2.3.6.jar không đọc được danh sách lệnh và quyền do lỗi giải nén descriptor (unpack requires a buffer of 32 bytes), trong dữ liệu cấu hình cũng không khai báo lệnh hay quyền riêng.
- Các thao tác tạo, nạp và gán generator VoidGen cho thế giới trên server thực tế đang được quản lý thông qua Multiverse-Core (plugins/Multiverse-Core/worlds.yml).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ rơi, menu, cửa hàng hay quái vật nào thuộc phạm vi cấu hình của VoidGen vì đây chỉ là plugin tạo chunk thế giới trống.
- Danh sách thế giới sử dụng VoidGen trong dữ liệu thực tế gồm 4 thế giới: spawn (generator: VoidGen:.), Dungeon (generator: VoidGen), WordBoss (generator: VoidGen), và tutorial (generator: VoidGen). Cả 4 thế giới đều không truyền tham số tùy biến biome hay lớp block qua chuỗi generator.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Multiverse-Core: sử dụng VoidGen và VoidGen:. làm chunk generator trong plugins/Multiverse-Core/worlds.yml cho 4 thế giới spawn, Dungeon, WordBoss và tutorial.
- SuperiorSkyblock2: trong plugins/SuperiorSkyblock2/config.yml sử dụng world-name: SuperiorWorld, nhưng trong plugins/Multiverse-Core/worlds.yml thì SuperiorWorld có generator: '' (để trống, do SuperiorSkyblock2 tự quản lý generator riêng). Tuy nhiên trong tài liệu plugins/TuTienCore/gameplay.md vẫn ghi nhận VoidGen là plugin hỗ trợ cho hệ thống Skyblock.
- bukkit.yml và server.properties: server.properties đặt level-name=spawn nhưng bukkit.yml không có mục worlds khai báo generator: VoidGen cho spawn, mà phụ thuộc vào Multiverse-Core.
- ViaVersion: có thư mục plugins/VoidGen/ViaVersion/config.yml nằm nhầm bên trong thư mục plugins/VoidGen, nội dung khác với plugins/ViaVersion/config.yml đang hoạt động ở bên ngoài.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata JAR: quá trình quét VoidGen-2.3.6.jar báo lỗi unpack requires a buffer of 32 bytes khiến descriptor_type, name, version, main, commands và permissions_count đều bị null. Cần kiểm tra lại tính toàn vẹn của file JAR trực tiếp trên server xem có bị hỏng cấu trúc zip hay không.
- Bật debug log trên production: plugins/VoidGen/settings.yml đang đặt enable_verbose: 'yes'. Việc bật verbose log liên tục sẽ làm tăng rác console và file log khi chunk được tạo hoặc nạp. Nên đổi thành enable_verbose: 'no'.
- Thư mục đặt nhầm gây nhiễu: plugins/VoidGen/ViaVersion/ chứa config.yml của ViaVersion (nội dung khác với plugins/ViaVersion/config.yml) và bản sao lồng plugins/VoidGen/ViaVersion/VoidGen/settings.yml. Đây là thư mục dư thừa do thao tác copy nhầm, không được plugin nào sử dụng, nên kiểm tra đối chiếu rồi xóa để tránh nhầm lẫn khi bảo trì.
- Thiếu khai báo dự phòng trong bukkit.yml cho thế giới spawn: server.properties đặt level-name=spawn nhưng bukkit.yml không khai báo worlds.spawn.generator: VoidGen, mà chỉ gán generator: VoidGen:. trong Multiverse-Core. Nếu Multiverse-Core gặp sự cố hoặc tải sau khi chunk spawn mới được mở rộng, Bukkit có thể sinh ra địa hình vanila thường thay vì void.
- Kiểm tra cập nhật và gửi dữ liệu ngoài: check_for_updates: 'yes' và enable_metrics: 'yes' vẫn đang bật mặc định, có thể tắt nếu muốn giảm kết nối ngoài và lưu lượng khởi động server.
- Không đồng bộ với tài liệu thiết kế: plugins/TuTienCore/gameplay.md ghi nhận VoidGen hỗ trợ cho SuperiorSkyblock2, nhưng thực tế SuperiorWorld trong Multiverse-Core để generator: '' (trống), cho thấy SuperiorSkyblock2 tự sinh đảo mà không đi qua VoidGen.
