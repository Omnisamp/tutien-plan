# Kênh Báo Cáo Plugin: floodgate (server2_01e721c5)

- **Mã kênh (Unit ID)**: `floodgate`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `floodgate-spigot.jar`
- **Nhóm chức năng**: Kết nối đa nền tảng (Cross-Platform Bridge - Bedrock Authentication & Form API)
- **Trạng thái**: Đã cài đặt và cấu hình cơ bản (có cảnh báo lệch cấu hình xác thực với Geyser-Spigot và Matrix trong mô hình proxy)

## 1. Vai Trò & Tóm Tắt
Floodgate (floodgate-spigot.jar) là plugin xác thực và cung cấp API nhận diện/form cho người chơi Minecraft Bedrock Edition trên server Purpur 1.21.11, phối hợp cùng Geyser-Spigot để cấp UUID/tên người chơi hợp lệ và hỗ trợ giao diện Form cho các plugin hệ thống TuTien, nhiệm vụ và bảo mật.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong hệ thống TuTien Skyblock (Purpur 1.21.11), Floodgate đóng vai trò cầu nối xác thực và API giao diện cho người chơi Minecraft Bedrock Edition thông qua Geyser: cho phép người chơi điện thoại/console vào server Java mà không cần tài khoản Java bản quyền, đồng thời cung cấp API Cumulus Form để các plugin gameplay như TuTienCore (menu Tôn Hồn Phiên), LeDatPlatform, KaMenu, InteractiveChat hiển thị form giao diện thân thiện cho Bedrock thay cho chest GUI truyền thống, và giúp Matrix/ExploitFixer/PlaceholderAPI nhận diện đúng client Bedrock để tránh block nhầm gói tin hoặc sai chống gian lận.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Mã hóa dữ liệu kết nối Bedrock: key-file-name trỏ tới key.pem để giải mã thông tin người chơi Bedrock gửi từ Geyser.
- Định danh tên người chơi Bedrock: username-prefix đặt là "." (dấu chấm) và replace-spaces đặt là true (đổi khoảng trắng trong Xbox Gamertag thành dấu gạch dưới "_").
- Thông báo ngắt kết nối: disconnect.invalid-key là "Please connect through the official Geyser" và disconnect.invalid-arguments-length là "Expected {} arguments, got {}. Is Geyser up-to-date?".
- Ngôn ngữ mặc định: default-locale đang bị comment out (# default-locale: en_US), sử dụng locale mặc định của hệ thống.
- Liên kết tài khoản Java - Bedrock (player-link): enabled: true, require-link: false (không ép buộc liên kết mới được vào server), enable-global-linking: true (dùng hệ thống Global Linking chung của GeyserMC).
- Tự host CSDL liên kết (enable-own-linking: false): Đang tắt. Các tham số dự phòng gồm allowed: true, link-code-timeout: 300 giây, type: sqlite (chỉ có tác dụng khi bật enable-own-linking: true).
- Thống kê hệ thống: metrics.enabled đặt là true (config-version: 3).

## 4. Lệnh & Quyền Chính
- /linkaccount (quyền floodgate.command.linkaccount): Được nhắc trong config.yml để liên kết tài khoản Java và Bedrock. Tuy nhiên tùy chọn enable-own-linking đang tắt (false), nên tính năng tự host CSDL liên kết cục bộ không hoạt động mà phụ thuộc vào Global Linking.
- /unlinkaccount (quyền floodgate.command.unlinkaccount): Được nhắc trong config.yml để hủy liên kết tài khoản Java và Bedrock khi bật cơ chế liên kết riêng.
- Lưu ý trích xuất JAR: File floodgate-spigot.jar (11,561,386 bytes) gặp lỗi đọc descriptor (unpack requires a buffer of 32 bytes) nên không trích xuất được phiên bản cụ thể và danh sách đầy đủ lệnh/quyền từ plugin.yml bên trong JAR.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Floodgate không định nghĩa vật phẩm, rương quay, quái vật, thế giới hay cửa hàng riêng trong plugins/floodgate/config.yml.
- Menu/Form Bedrock tích hợp qua Floodgate API được khai báo ở các plugin khác: Menu Tôn Hồn Phiên trong TuTienCore (plugins/TuTienCore/equipment-menu.yml) có các nút "Trang bị", "Tôn Hồn Phiên", "Mở Tôn Hồn Phiên" (gắn với điều kiện quyền bicanh3.unlock cho soul-banner); và BedrockEventsMenu của lệnh /ic events trong InteractiveChat.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Geyser-Spigot (plugins/Geyser-Spigot/config.yml): Trỏ floodgate-key-file tới key.pem, nhưng mục java.auth-type lại đang đặt là "online" thay vì "floodgate". Đây là điểm lệch cấu hình quan trọng cần kiểm tra kỹ theo mô hình proxy/backend.
- ExploitFixer (plugins/ExploitFixer/config.yml và modules/packet-funnel.yml): Khai báo geyser-prefixes gồm "*" và "." khớp với tiền tố "." của Floodgate. Trong packet-funnel.yml, mục floodgate.compensations giảm điểm vi phạm (chia cho 10.0) cho 4 gói tin PacketPlayInWindowClick, ServerboundContainerClickPacket, PacketPlayInAutoRecipe, ServerboundAutoRecipePacket.
- Matrix AntiCheat (plugins/Matrix/config.yml): Đang bật bungee_geysermc_support: true để xử lý người chơi Geyser/Floodgate qua BungeeCord, trong khi file cấu hình Matrix cảnh báo không bật tùy chọn này nếu GeyserMC không cài trên BungeeCord.
- PlaceholderAPI (plugins/PlaceholderAPI/config.yml): Cấu hình nhánh expansions.floodgate với placeholder device (osx, ps4, uwp, ios, win32, unknown, gearvr, nx, google, dedicated, generic là Bedrock, java là Java, amazon, xbox, hololens) và is-bedrock (found: true, none: false).
- TuTienCore (plugins/TuTienCore/equipment-menu.yml): Tích hợp floodgate-form (Cumulus Form cho Bedrock) cho menu Tôn Hồn Phiên (enabled: true, tiêu đề "Tôn Hồn Phiên", nội dung "Chọn thao tác với Tôn Hồn Phiên.", nút "Trang bị", "Tôn Hồn Phiên", và mục soul-banner với nút "Mở Tôn Hồn Phiên").
- LeDatPlatform (plugins/LeDatPlatform/config.yml): Tích hợp hệ thống forms (enabled: true, require-floodgate: false, prefer-for-bedrock: true, bedrock-prefer-form: true, unsupported-input-action: INVENTORY_FALLBACK, session-ttl-seconds: 180).
- KaMenu (plugins/KaMenu/lang/en_US.yml và zh_CN.yml): Hỗ trợ gửi Bedrock form qua Floodgate và tự động chuyển về native Dialog nếu Floodgate từ chối hoặc lỗi biên dịch form.
- TurtleQuest (plugins/TurtleQuest/general.yml): Bật hook floodgate (hooks.floodgate.enabled: true).
- InteractiveChat (plugins/InteractiveChat/config.yml): Cấu hình BedrockEventsMenu (Recent Chat Messages / Select Message / Run Suggested Command) cho người chơi Floodgate khi dùng lệnh /ic events.
- EconomyShopGUI (plugins/EconomyShopGUI/config.yml): Có ghi chú yêu cầu bật send-floodgate-data ở Floodgate trên proxy nếu chạy mô hình mạng proxy để nhận diện đúng người chơi Bedrock.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Xung đột cấu hình Geyser auth-type và mô hình BungeeCord: Server đang bật online-mode=false (server.properties), bungeecord: true (spigot.yml) và proxies.bungee-cord.online-mode: true (paper-global.yml). Tuy nhiên Geyser-Spigot cài ngay trên backend lại để java.auth-type: online thay vì floodgate. Nếu người chơi Bedrock kết nối vào Geyser-Spigot cục bộ này, họ sẽ bị yêu cầu đăng nhập tài khoản Java bản quyền và không sử dụng được cơ chế xác thực Floodgate. Ngược lại, nếu Geyser và Floodgate được chạy ở tầng BungeeCord proxy, cần đảm bảo proxy bật send-floodgate-data: true, đồng bộ đúng cặp khóa key.pem giữa proxy và backend, và xem xét gỡ bỏ hoặc tắt Geyser-Spigot dư thừa trên backend.
- Cảnh báo cấu hình Matrix bungee_geysermc_support: Matrix đang đặt bungee_geysermc_support: true. Theo chính ghi chú của Matrix, tùy chọn này chỉ được bật khi GeyserMC cài trên BungeeCord; nếu GeyserMC thực tế chạy trên Spigot/Purpur backend, anti-cheat có thể xử lý sai luồng dữ liệu Bedrock.
- Lỗi đọc metadata file JAR: floodgate-spigot.jar bị lỗi "unpack requires a buffer of 32 bytes" khi trích xuất descriptor trong snapshot, nên chưa xác minh được phiên bản build cụ thể có tương thích hoàn toàn với Purpur 1.21.11 và Cumulus Form API của TuTienCore, LeDatPlatform, KaMenu hay không. Cần kiểm tra log khởi động thực tế để xác nhận phiên bản.
- File khóa key.pem không nằm trong phần text trích xuất: Cần sao lưu và kiểm tra quyền đọc cũng như sự trùng khớp khóa công khai/bí mật giữa Geyser và Floodgate. Nếu sai khóa hoặc thiếu khóa, toàn bộ người chơi Bedrock sẽ bị ngắt kết nối với thông báo "Please connect through the official Geyser".
- Rủi ro tiền tố tên "." và không bắt buộc liên kết (require-link: false): Người chơi Bedrock có tên dạng ".TenNguoiChoi" và khoảng trắng đổi thành "_". Cần kiểm tra tính tương thích của SuperiorSkyblock2, TuTienCore và các plugin lưu dữ liệu/kinh tế khi xử lý tên bắt đầu bằng dấu chấm ".", tránh lỗi cú pháp lệnh hoặc nhầm lẫn selector.
- Ngôn ngữ thông báo chưa đồng bộ tiếng Việt: default-locale đang để mặc định và các thông báo disconnect trong config.yml vẫn là tiếng Anh, chưa được Việt hóa phù hợp với server TuTien Skyblock.
