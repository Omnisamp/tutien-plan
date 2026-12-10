# Kênh Báo Cáo Plugin: nightcore (server1_7943d656)

- **Mã kênh (Unit ID)**: `nightcore`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `nightcore-2.13.2.jar`
- **Nhóm chức năng**: Core Library / Framework (Thư viện nền tảng và Cầu nối Kinh tế)
- **Trạng thái**: Đang cài đặt nhưng có dấu hiệu dư thừa / chưa có plugin con sử dụng (Orphaned / Unused Core Library)

## 1. Vai Trò & Tóm Tắt
Plugin nightcore (tệp nightcore-2.13.2.jar, dung lượng 1.427.430 bytes) là thư viện nền tảng (core library) của hệ sinh thái NightExpress, đảm nhiệm các API dùng chung về GUI, bảng màu ColorSchemes, định dạng số/thời gian, cache profile Mojang, hệ thống lệnh/ngôn ngữ và cầu nối tiền tệ EconomyBridge. Tuy nhiên, trên server server1_7943d656 không có bất kỳ plugin con nào của NightExpress được cài đặt và cũng không có tệp cấu hình nào tham chiếu tới nightcore, ncore hay EconomyBridge.

## 2. Dùng Cho Việc Gì Trong Gameplay
Bản thân nightcore không tạo ra tính năng gameplay trực tiếp cho người chơi như quái vật, phụ bản, rương báu hay cửa hàng. Nó đóng vai trò chạy nền để cung cấp giao diện xác nhận dùng chung (Confirmation GUI), cầu nối quy đổi nhiều loại tiền tệ (Money từ Vault, Points từ PlayerPoints, cấp độ XP và tiền tệ dạng vật phẩm), rút gọn con số lớn (k, m, b, t, q) và đồng bộ cache đầu người chơi cho các plugin phụ thuộc. Trên server Tu Tiên server1_7943d656, người chơi hiện không tương tác trực tiếp với tính năng gameplay nào do nightcore sinh ra, trừ trường hợp có plugin tùy chỉnh gọi API ngầm trong mã Java (nhưng không có dấu vết trong các tệp cấu hình).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình cốt lõi (engine.yml): Tên plugin là nightcore, ngôn ngữ đang chọn là en (dùng lang/lang_en.yml và lang/assets_en.yml; trong thư mục lang còn có sẵn lang_cn.yml, lang_ru.yml, lang_tw.yml), prefix tin nhắn dùng tag <lyellow><b>nightcore</b></lyellow>.
- Bảng màu giao diện (color_schemes.yml): Đang kích hoạt bộ màu custom (Selected: custom) bên cạnh bộ default, định nghĩa các thẻ màu hex như #000000 (black), #ffffff (white), #e63232 (red), #32e632 (green), #e6aa32 (gold), #31eace (cyan), #91f251 (lgreen), #ffeea2 (lyellow), #fd5e5e (lred), #5e9dfd (lblue), #e39fff (lpurple), #fd8ddb (lpink).
- Cơ chế Menu và Hiển thị (config.yml): Thời gian chờ giữa hai lần bấm trong GUI (Menu.Click_Cooldown) là 150 ms; bật hỗ trợ mã màu cũ (Engine.Legacy_Color_Support: true); định dạng ngày giờ dd/MM/yyyy HH:mm theo múi giờ UTC.
- Định dạng và rút gọn số (config.yml): Mẫu định dạng #,###.###, làm tròn HALF_EVEN, locale en-US, bước nhảy rút gọn Shortcut_Step là 1000 với 5 bậc gồm thousand (1 - k), million (2 - m), billion (3 - b), trillion (4 - t), quadrillion (5 - q).
- Bộ nhớ đệm Profile và Skin (config.yml): Cache profile người chơi cập nhật sau 360 phút (6 giờ) và xóa khỏi bộ nhớ sau 1440 phút (24 giờ); chu kỳ quét xóa mỗi 600 giây; hàng đợi cập nhật chạy mỗi 1 giây xử lý 1 profile; bật cập nhật khi người chơi vào server (UpdateOnJoin: true); tắt gọi Mojang API cho custom head (FetchCustom: false).
- DataFixer và mục cũ (config.yml): DataFixer.MissingVersion là 4189, UnknownVersion là 10000; vẫn còn mục UserData.Cache.LifeTime: 300 đã lỗi thời (có chú thích đã chuyển sang engine.yml của từng plugin con).

## 4. Lệnh & Quyền Chính
- Lệnh chính và alias (engine.yml): /nightcore, /ncore (Command_Aliases: nightcore,ncore).
- /nightcore help: Liệt kê toàn bộ lệnh con của plugin (lang/lang_en.yml).
- /nightcore reload: Tải lại toàn bộ cấu hình của plugin (lang/lang_en.yml).
- /nightcore checkperm <player>: In thông tin quyền hạn (permissions) của người chơi chỉ định (lang/lang_en.yml).
- /nightcore dumpitem: In thông tin NBT của vật phẩm đang cầm trên tay (lang/lang_en.yml).
- /nightcore economybridge fromitem: Tạo một loại tiền tệ dạng vật phẩm từ vật phẩm người chơi đang cầm trên tay (lang/lang_en.yml).
- Permission nodes: Dữ liệu snapshot không trích xuất được plugin.yml/paper-plugin.yml từ file nightcore-2.13.2.jar (gặp lỗi unpack requires a buffer of 32 bytes), đồng thời tệp permissions.yml ở gốc server đang trống (0 byte) nên chưa có danh sách node quyền chi tiết từ JAR.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Tiền tệ ảo trong currencies.yml: xp_level (tên XP Levels, định dạng %amount% %name%, icon minecraft:experience_bottle), playerpoints (tên Points, định dạng %amount% %name%, icon minecraft:sunflower), vault (tên Money, định dạng $%amount%, icon minecraft:gold_nugget).
- Tiền tệ dạng vật phẩm trong currencies.yml (DataVersion 4189): gold (minecraft:gold_ingot, định dạng %amount%x %name%), emerald (minecraft:emerald, định dạng %amount%x %name%), custom_diamond (minecraft:diamond với tên tùy chỉnh màu #32e6e6 là Custom Diamond, định dạng %amount%x %name%).
- Menu xác nhận trong ui/confirmation.yml: Loại menu minecraft:hopper (5 ô), tiêu đề <black>Are you sure?</black>, Auto_Refresh: -1 (tắt), PlaceholderAPI.Enabled: false, IconSlot: 2 (ô giữa hiển thị vật phẩm ngữ cảnh). Nút từ chối (decline) đặt tại slot 0 dùng minecraft:player_head tên <lred><b>Cancel</b></lred> (SkinURL: 27548362a24c0fa8453e4d93e68c5969ddbde57bf6666c0319c1ed1e84d89065); nút đồng ý (accept) đặt tại slot 4 dùng minecraft:player_head tên <lgreen><b>Accept</b></lgreen> (SkinURL: a79a5c95ee17abfef45c8dc224189964944d560f19a44f19f8a46aef3fee4756).
- Cấu phần không có trong dữ liệu nightcore: Không có cấu hình rương quà (crates), tỷ lệ rơi/mở đồ, cửa hàng (shop), thế giới (worlds) hay quái vật (mobs) bên trong plugin này.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Tích hợp Kinh tế (currencies.yml và config.yml): Khai báo kết nối với Vault (tiền tệ vault - Money) và PlayerPoints (tiền tệ playerpoints - Points), cả hai plugin này đều đang cài trên server (Vault.jar, PlayerPoints-3.3.6.jar). Bật PlaceholderAPI_In_Format: true để chèn placeholder của PlaceholderAPI-2.12.2.jar vào chuỗi định dạng tiền tệ.
- Bộ lọc nhà cung cấp bị vô hiệu hóa (config.yml): Danh sách DisabledProviders vẫn giữ các tên mẫu mặc định gồm custom_economy, example_currency (kinh tế) và CustomSuperItems, UltimateItemsPlugin (vật phẩm tùy chỉnh).
- Tình trạng liên kết với các plugin khác trên server1_7943d656: Qua rà soát toàn bộ danh sách JAR và các tệp cấu hình trong plugins, không phát hiện plugin con nào của NightExpress (như ExcellentCrates, ExcellentShop, ExcellentEnchants, ExcellentChallenges, CoinsEngine, SunLight) và không có tệp cấu hình nào tham chiếu tới nightcore, ncore hoặc EconomyBridge. Các hệ thống GUI, hòm quà và nâng cấp của server đang dùng bộ plugin khác như HexoCrates, zMenu, GameUI, LeDat*, TuTienCore, MMOItems, Nexo.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Nguy cơ dư thừa tài nguyên (Orphaned plugin): Không có plugin con NightExpress nào trên server và không có tệp cấu hình nào tham chiếu tới nightcore. Nếu không có plugin nội bộ nào (như nhóm LeDat* hoặc TuTienCore) depend/softdepend vào nightcore trong mã nguồn, việc chạy plugin này chỉ tiêu tốn thêm RAM cho cache profile (lưu 1440 phút) và tác vụ nền (quét 600 giây, xử lý hàng đợi cập nhật mỗi 1 giây). Cần kiểm tra log khởi động hoặc plugin.yml của các plugin custom trước khi gỡ bỏ.
- Cấu hình hoàn toàn ở trạng thái mặc định: Toàn bộ currencies.yml (còn nguyên vật phẩm mẫu Custom Diamond), ui/confirmation.yml (tiêu đề và nút bấm tiếng Anh như Are you sure?, Cancel, Accept), engine.yml (Language: en) và config.yml (TimeZone: UTC thay vì múi giờ Việt Nam, DisabledProviders giữ tên plugin mẫu CustomSuperItems, UltimateItemsPlugin) chưa hề được Việt hóa hay tùy biến cho server Tu Tiên.
- Tồn đọng tệp sao lưu và cảnh báo tương thích: Thư mục plugins/nightcore chứa 3 tệp .backup không rõ mục đích còn sót lại sau cập nhật. Ngoài ra, Legacy_Color_Support: true trong config.yml được tác giả cảnh báo chỉ hỗ trợ tạm thời và có thể bị loại bỏ ở các bản cập nhật sau.
- Lỗi đọc descriptor JAR khi thu thập snapshot: snapshot_index.json báo lỗi unpack requires a buffer of 32 bytes đối với nightcore-2.13.2.jar, khiến không trích xuất được plugin.yml/paper-plugin.yml tự động; cần đọc trực tiếp bên trong file JAR nếu muốn kiểm chứng danh sách permission gốc.
