# Kênh Báo Cáo Plugin: nightcore (server2_01e721c5)

- **Mã kênh (Unit ID)**: `nightcore`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `nightcore-2.13.2.jar`
- **Nhóm chức năng**: Thư viện lõi và hạ tầng plugin (Core Library / Framework)
- **Trạng thái**: Đang hoạt động với cấu hình gần như mặc định của nhà phát triển (chưa Việt hóa, còn giữ các mục mẫu trong currencies.yml và config.yml).

## 1. Vai Trò & Tóm Tắt
nightcore (phiên bản JAR nightcore-2.13.2.jar) là plugin thư viện lõi của hệ sinh thái NightExpress trên server server2_01e721c5 (Purpur 1.21.11). Plugin cung cấp hạ tầng dùng chung gồm hệ thống bảng màu, định dạng số và thời gian, quản lý bộ đệm profile đầu người chơi, cầu nối tiền tệ (EconomyBridge), hệ thống ngôn ngữ và giao diện xác nhận GUI cho các plugin con.

## 2. Dùng Cho Việc Gì Trong Gameplay
Plugin này không tạo tính năng gameplay độc lập cho người chơi mà đóng vai trò tầng nền tảng cho các plugin thuộc hệ sinh thái NightExpress trên server (cụ thể là ExcellentCrates): quản lý bảng màu chữ, định dạng số tiền rút gọn (k, m, b, t, q), chống spam click trong menu GUI (150ms), bộ đệm texture đầu người chơi (player_head), cầu nối tiền tệ (EconomyBridge) hỗ trợ tiền ảo lẫn tiền vật phẩm, và cung cấp menu xác nhận dùng chung khi người chơi thực hiện thao tác quan trọng.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- engine.yml: Tên plugin là nightcore, bí danh lệnh nightcore và ncore, ngôn ngữ đang dùng là en (file lang_en.yml).
- config.yml - DataFixer và Thời gian: MissingVersion 4189, UnknownVersion 10000, DateTimeFormat là dd/MM/yyyy HH:mm, TimeZone đang để UTC.
- config.yml - Menu và Định dạng chữ: Menu.Click_Cooldown đặt 150ms để chống spam click trong GUI. Engine.Legacy_Color_Support đặt true cho phép dùng mã màu cũ dạng &7, &l.
- config.yml - Định dạng số: Format '#,###.###', Rounding HALF_EVEN, Locale en-US, Shortcut_Step 1000 với 5 bậc rút gọn: thousand (k, Magnitude 1), million (m, Magnitude 2), billion (b, Magnitude 3), trillion (t, Magnitude 4), quadrillion (q, Magnitude 5).
- config.yml - Bộ nhớ đệm Profile người chơi: UpdateTime 360 phút (6 giờ), PurgeTime 1440 phút (24 giờ), PurgeInterval 600 giây, UpdateInterval 1 giây, UpdateAmount 1, UpdateOnJoin true, FetchCustom false.
- config.yml - Bộ lọc tích hợp: Economy.DisabledProviders chặn custom_economy và example_currency, bật PlaceholderAPI_In_Format: true. Items.DisabledProviders chặn CustomSuperItems và UltimateItemsPlugin.
- color_schemes.yml: Đang chọn bảng màu custom (Selected: custom) thay vì default, bổ sung các tên màu mở rộng như cyan, dgray, lgray, lgreen, lyellow, lorange, lred, lblue, lcyan, lpurple, lpink.
- currencies.yml: Cấu hình 3 tiền tệ hệ thống (vault, xp_level, playerpoints) và 3 tiền tệ vật phẩm (gold, emerald, custom_diamond).
- ui/confirmation.yml: Cấu hình giao diện xác nhận dùng chung dạng hopper 5 ô, cho phép tùy biến nút Accept, Cancel và ô biểu tượng trung tâm.
- lang/: Gồm 5 file ngôn ngữ và từ điển tài nguyên Minecraft gồm assets_en.yml (1843 dòng cho EntityType, PotionEffectType, Material, Enchantment, DamageType), lang_en.yml (120 dòng), lang_cn.yml (111 dòng), lang_ru.yml (155 dòng), lang_tw.yml (110 dòng). Trong lang_en.yml cũng có cấu hình nút Dialog (OK, Cancel, Back chiều rộng 150) và MenuItem (Exit, Back, NextPage, PreviousPage).

## 4. Lệnh & Quyền Chính
- Lệnh chính khai báo trong plugins/nightcore/engine.yml: /nightcore và bí danh /ncore.
- Các lệnh con ghi nhận trong plugins/nightcore/lang/lang_en.yml: help (liệt kê lệnh con), reload (tải lại cấu hình plugin), checkperm (in thông tin quyền của người chơi), dumpitem (in thông tin NBT của vật phẩm đang cầm), economybridge fromitem (tạo tiền tệ dạng vật phẩm từ vật phẩm đang cầm trên tay).
- Danh sách permission chi tiết trong file mô tả JAR chưa đọc được do trình trích xuất jar_descriptor gặp lỗi unpack requires a buffer of 32 bytes khi đọc nightcore-2.13.2.jar.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Tiền tệ ảo trong currencies.yml: vault (Tên: Money, Định dạng: $%amount%, Icon: minecraft:gold_nugget), xp_level (Tên: XP Levels, Định dạng: %amount% %name%, Icon: minecraft:experience_bottle), playerpoints (Tên: Points, Định dạng: %amount% %name%, Icon: minecraft:sunflower).
- Tiền tệ vật phẩm (Items) trong currencies.yml (DataVersion 4671): gold (minecraft:gold_ingot, định dạng %amount%x %name%), emerald (minecraft:emerald, định dạng %amount%x %name%), custom_diamond (minecraft:diamond có tên tùy chỉnh màu #32E6E6 là Custom Diamond, định dạng %amount%x %name%).
- Menu xác nhận ui/confirmation.yml: Loại menu minecraft:hopper (5 slot), Tiêu đề 'Are you sure?', Auto_Refresh: -1, PlaceholderAPI.Enabled: false, IconSlot: 2. Nút decline ở slot 0 (Priority 10, minecraft:player_head, tên Cancel màu lred, có SkinURL). Nút accept ở slot 4 (Priority 10, minecraft:player_head, tên Accept màu lgreen, có SkinURL).
- Không có rương, tỷ lệ rơi đồ, thế giới, quái vật hay shop riêng được định nghĩa bên trong plugin nightcore vì đây là plugin thư viện lõi.

## 6. Liên Kết Hệ Sinh Thái Plugin
- ExcellentCrates: Plugin mở rương có mặt trong thư mục plugins của server2_01e721c5 và dùng chung kiến trúc engine.yml của hệ sinh thái NightExpress, phụ thuộc trực tiếp vào thư viện nightcore để chạy GUI, tiền tệ, bảng màu và tiện ích profile.
- Vault và PlayerPoints: Cả hai plugin đều có mặt trong server2_01e721c5 và được ánh xạ trực tiếp thành 2 loại tiền tệ vault (Money) và playerpoints (Points) trong currencies.yml.
- PlaceholderAPI: Có mặt trên server và được bật hỗ trợ xử lý placeholder bên trong định dạng hiển thị tiền tệ qua tùy chọn Integrations.Economy.PlaceholderAPI_In_Format: true.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata JAR: File nightcore-2.13.2.jar (kích thước 1,425,350 bytes) không trích xuất được plugin.yml hoặc paper-plugin.yml do lỗi 'unpack requires a buffer of 32 bytes' từ trình đọc. Cần kiểm tra lại tính toàn vẹn của file JAR trên server hoặc kiểm tra lại trình đọc zip của hệ thống audit.
- Múi giờ bị lệch cho server Việt Nam: config.yml đang đặt Time.TimeZone: UTC. Các mốc thời gian hoặc lịch sử hiển thị qua nightcore sẽ lệch 7 giờ so với giờ Việt Nam (UTC+7).
- Chưa Việt hóa giao diện dùng chung: engine.yml đang đặt Language: en. Các thông báo lỗi chung, trang trợ giúp và giao diện xác nhận ui/confirmation.yml ('Are you sure?', 'Accept', 'Cancel') vẫn hiển thị tiếng Anh cho người chơi.
- Cấu hình mẫu và khóa cũ còn tồn đọng: currencies.yml vẫn để nguyên 3 vật phẩm mẫu (gold, emerald, custom_diamond), chưa thấy cấu hình riêng cho đơn vị tiền tệ đặc thù của cụm Tu Tiên nếu cần dùng qua EconomyBridge. config.yml vẫn giữ UserData.Cache.LifeTime: 300 (đã lỗi thời theo chú thích) và DisabledProviders vẫn chứa tên plugin ví dụ (custom_economy, example_currency, CustomSuperItems, UltimateItemsPlugin).
- Hỗ trợ mã màu cũ: Engine.Legacy_Color_Support đang bật true, nhà phát triển cảnh báo tùy chọn này không được đảm bảo giữ lại trong các bản cập nhật tương lai, nên có kế hoạch chuyển sang thẻ định dạng text mới.
- Tồn tại file rác backup: Trong thư mục plugins/nightcore có 13 file nhưng chỉ có 10 file .yml hoạt động và 3 file .backup (tổng dung lượng thư mục 102,349 bytes). Nên dọn dẹp các file .backup nếu không còn nhu cầu khôi phục.
