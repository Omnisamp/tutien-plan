# Kênh Báo Cáo Plugin: floodgate (server1_7943d656)

- **Mã kênh (Unit ID)**: `floodgate`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `floodgate-spigot (1).jar`
- **Nhóm chức năng**: Hạ tầng kết nối đa nền tảng (Bedrock - Java Bridge / Authentication)
- **Trạng thái**: Đã cài đặt và cấu hình cơ bản (hoạt động ở tầng backend phía sau proxy, sử dụng Global Linking, tắt liên kết cục bộ). Cần kiểm tra thêm tính toàn vẹn file JAR do gặp lỗi đọc descriptor trong snapshot.

## 1. Vai Trò & Tóm Tắt
Floodgate là plugin hạ tầng cầu nối xác thực và nhận diện người chơi Minecraft Bedrock Edition (thông qua Geyser) trên backend Purpur 1.21.11 của server1_7943d656. Plugin hiện sử dụng file floodgate-spigot (1).jar và thư mục cấu hình plugins/floodgate gồm 2 tệp: config.yml và key.pem.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay của server Tu Tiên / MMORPG, Floodgate không trực tiếp tạo ra tính năng cày cuốc hay vật phẩm, mà đóng vai trò lớp cầu nối xác thực và nhận diện người chơi Minecraft Bedrock Edition (điện thoại, tablet, console, Windows Bedrock) khi họ kết nối thông qua Geyser. Nhờ có Floodgate, người chơi Bedrock được cấp UUID hợp lệ trên backend Purpur ở chế độ offline/proxy (online-mode=false trong server.properties, bungeecord: true trong spigot.yml) mà không cần tài khoản Java trả phí. Đồng thời, các plugin giao diện và chống gian lận trong hệ sinh thái Tu Tiên như LeDatPlatform, LeDatGarden, GameUI, InteractiveChat, SynapseAiAnticheat và Matrix sử dụng API của Floodgate để nhận diện người chơi Bedrock, từ đó chuyển menu Chest/Dialog sang Bedrock Form thân thiện trên màn hình cảm ứng và miễn trừ các kiểm tra góc nhìn đặc thù để người chơi PE không bị kích nhầm khi đánh quái hoặc PvP.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- File cấu hình chính: plugins/floodgate/config.yml (tổng 3098 bytes, config-version: 3) và file khóa mã hóa key.pem trong thư mục plugins/floodgate.
- Mã hóa dữ liệu Geyser - Floodgate: key-file-name: key.pem (sử dụng private key ở Floodgate và public key ở Geyser để xác thực dữ liệu người chơi Bedrock).
- Quy tắc đặt tên người chơi Bedrock: username-prefix: '.' (thêm dấu chấm phía trước tên người chơi Bedrock để tránh trùng tên với tài khoản Java) và replace-spaces: true (tự động đổi khoảng trắng trong Xbox Gamertag thành dấu gạch dưới '_').
- Ngôn ngữ mặc định: dòng default-locale đang bị chú thích hóa (# default-locale: en_US), nên plugin đang dùng locale mặc định của hệ thống máy chủ.
- Thông báo ngắt kết nối khi lỗi xác thực: disconnect.invalid-key giữ mặc định 'Please connect through the official Geyser' và disconnect.invalid-arguments-length giữ mặc định 'Expected {} arguments, got {}. Is Geyser up-to-date?'.
- Liên kết tài khoản (player-link): enabled: true, require-link: false (không bắt buộc liên kết tài khoản Java vẫn vào chơi được), enable-global-linking: true (sử dụng Global Linking qua internet), enable-own-linking: false (không dùng database liên kết cục bộ). Các tham số allowed: true, link-code-timeout: 300 giây, type: sqlite được khai báo sẵn trong file nhưng tạm thời chưa kích hoạt vì enable-own-linking đang là false.
- Thống kê hệ thống: metrics.enabled: true (bật gửi thống kê ẩn danh bStats).

## 4. Lệnh & Quyền Chính
- Lệnh ghi nhận trong plugins/floodgate/config.yml: /linkaccount (liên kết tài khoản Java và Bedrock) và /unlinkaccount (hủy liên kết tài khoản). Lưu ý hai lệnh này chỉ có hiệu lực cục bộ khi bật enable-own-linking: true, hiện tại đang đặt là false.
- Quyền hạn ghi nhận trong plugins/floodgate/config.yml: floodgate.command.linkaccount (cho phép dùng /linkaccount) và floodgate.command.unlinkaccount (cho phép dùng /unlinkaccount).
- Trạng thái descriptor JAR: Trong snapshot_index.json, file plugins/floodgate-spigot (1).jar (11560958 bytes) gặp lỗi đọc descriptor 'unpack requires a buffer of 32 bytes' nên các trường commands, permissions_count, version và main không trích xuất được từ plugin.yml bên trong JAR.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương quà (crates), tỷ lệ rơi/mở (rates), thế giới (worlds), quái vật (mobs) hay cửa hàng (shops) trong dữ liệu của plugin floodgate vì đây là plugin hạ tầng kết nối hệ thống.
- Về mặt giao diện (menus/forms): floodgate không tự định nghĩa menu riêng trong thư mục plugins/floodgate/, mà cung cấp nền tảng nhận diện Bedrock và Cumulus form bridge cho các plugin khác trên server như LeDatPlatform, LeDatGarden, GameUI, InteractiveChat (BedrockEventsMenu) và zMenu (zMenu/bedrock/simple-form.yml).

## 6. Liên Kết Hệ Sinh Thái Plugin
- PlaceholderAPI (plugins/PlaceholderAPI/config.yml): Đã cấu hình nhóm expansion 'floodgate' gồm các biến nhận diện thiết bị 'device' (osx, ps4, uwp, ios, win32, unknown, gearvr, nx, google, dedicated, generic: Bedrock, java: Java, amazon, xbox, hololens), kiểm tra nền tảng 'is-bedrock' (trả về 'true' hoặc 'false'), 'xbox-xuid' (%xuid%), 'xbox-username' (%username%) và 'locale' (%locale%).
- Matrix (plugins/Matrix/config.yml): Đã bật 'bungee_geysermc_support: true', cho thấy server chạy mô hình Geyser trên tầng proxy (BungeeCord) kết hợp với Floodgate ở backend Purpur.
- SynapseAiAnticheat (plugins/SynapseAiAnticheat/config.yml): Đã bật 'exempt-bedrock: true' nhằm miễn trừ kiểm tra góc nhìn cho người chơi Bedrock (Geyser/Floodgate) vì cơ chế xoay camera khác Java.
- LeDatPlatform (plugins/LeDatPlatform/config.yml): Cấu hình nhóm 'forms' với enabled: true, require-floodgate: false, prefer-for-bedrock: true và dialog-routing.bedrock-prefer-form: true, tự động ưu tiên chuyển giao diện sang dạng Bedrock Form thông qua Floodgate/Cumulus khi người chơi là Bedrock.
- LeDatGarden (plugins/LeDatGarden/integrations.yml): Bật 'bedrock-forms: true' để hỗ trợ hiển thị form cho người chơi Bedrock.
- GameUI (plugins/GameUI/config.yml): Bật 'bedrock.enabled: true' (menuSize: FOLLOW_GUI_SCALE, fadeHud: false, fontCheckOnJoin: false) để phân phát phiên bản giao diện phù hợp cho người chơi Bedrock qua Geyser.
- InteractiveChat (plugins/InteractiveChat/config.yml): Cấu hình mục 'BedrockEventsMenu' ('Title: Recent Chat Messages', 'Content: Select Message', 'RunSuggested: Run Suggested Command') phục vụ menu sự kiện chat cho người chơi Floodgate khi gõ '/ic events'.
- zMenu (plugins/zMenu/bedrock/simple-form.yml): Có mẫu giao diện Bedrock dạng 'simple' ('Simple Form' với 3 nút mẫu).
- Scaffolding (plugins/Scaffolding/output/furniture_mappings/scaffolding.yml và geyser_mappings/): Xuất các tệp mapping item và furniture Tu Tiên (ví dụ: scf:forest_trident_0du1yt, các an trí bí cảnh, huyết mạch, linh căn, ô trang bị, hồn phiên) dành cho Geyser extension để người chơi Bedrock nhìn thấy model tương thích.
- LeDatFunnel (plugins/LeDatFunnel/languages/vi_VN.yml và en_US.yml): Có nhãn phân loại client 'Bedrock (PE/Geyser)' phục vụ theo dõi nguồn người chơi.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc descriptor JAR và tên file bất thường: File JAR mang tên 'floodgate-spigot (1).jar' (dấu hiệu tải trùng từ trình duyệt) và snapshot_index.json ghi nhận lỗi 'unpack requires a buffer of 32 bytes' khi đọc thông tin plugin.yml. Cần kiểm tra lại tính toàn vẹn của file JAR trên máy chủ thật, xóa hậu tố '(1)' khi bảo trì và đảm bảo phiên bản Floodgate tương thích hoàn toàn với Purpur 1.21.11 cũng như phiên bản Geyser trên proxy.
- Đồng bộ khóa mã hóa key.pem với tầng proxy: Backend đang chạy bungeecord: true (trong spigot.yml) và online-mode=false (trong server.properties), không cài Geyser-Spigot trực tiếp trên server1_7943d656, trong khi Matrix bật bungee_geysermc_support: true. Do đó, Geyser trên proxy bắt buộc phải giữ đúng public key tương ứng với private key trong plugins/floodgate/key.pem của backend (hoặc chia sẻ chung key giữa Floodgate proxy và Floodgate backend). Nếu lệch key, toàn bộ người chơi Bedrock sẽ bị ngắt kết nối với lỗi invalid-key.
- Cấu hình player-link nửa vời: enable-own-linking đang đặt là false, nhưng các dòng con bên dưới như allowed: true, link-code-timeout: 300 và type: sqlite lại để trạng thái bật/mặc định. Dù Floodgate bỏ qua chúng khi enable-own-linking tắt, vận hành viên có thể hiểu nhầm rằng hệ thống liên kết SQLite cục bộ đang hoạt động. Ngoài ra, vì require-link: false và enable-global-linking: true, nếu muốn người chơi đồng bộ dữ liệu Tu Tiên giữa PC và Mobile ngay tại máy chủ mà không phụ thuộc Global Linking bên ngoài, cần cân nhắc bật enable-own-linking (hoặc xử lý đồng bộ ở tầng proxy).
- Chưa Việt hóa thông báo và locale: Hai thông báo disconnect (invalid-key và invalid-arguments-length) vẫn để tiếng Anh mặc định, và default-locale đang bị comment. Điều này tạo trải nghiệm thiếu đồng nhất khi server đang sử dụng hệ thống ngôn ngữ tiếng Việt.
- Rủi ro tiền tố dấu chấm '.' và bảo mật miễn trừ anticheat: username-prefix: '.' và replace-spaces: true giúp tránh trùng tên Java, nhưng cần đảm bảo các lệnh quản trị, hệ thống guild/bang hội và plugin custom Tu Tiên xử lý tốt tên bắt đầu bằng dấu chấm (tránh lỗi cú pháp lệnh hoặc nhầm lẫn selector). Đồng thời, do SynapseAiAnticheat đang bật exempt-bedrock: true dựa trên nhận diện Bedrock, cần giữ an toàn tuyệt đối cho cặp khóa key.pem và tầng bảo vệ proxy (BungeeGuard) để tránh kẻ gian giả mạo client Bedrock nhằm vượt qua kiểm tra góc nhìn của anticheat.
