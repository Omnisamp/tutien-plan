# Kênh Báo Cáo Plugin: TurtleCore (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtlecore`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleCore.jar`
- **Nhóm chức năng**: Core / Library / Anti-Dupe & UI Framework
- **Trạng thái**: Đã cài đặt trên server (TurtleCore.jar ~20 MB, 3 tệp cấu hình YAML và dữ liệu DB ~129,88 MB), nhưng tệp JAR không đọc được plugin.yml/paper-plugin.yml, còn DupeTrap và Security Link đều đang cấu hình tắt.

## 1. Vai Trò & Tóm Tắt
Plugin lõi (Core) dung lượng JAR 20.809.124 bytes (~20 MB) và thư mục dữ liệu ~129,88 MB, cung cấp nền tảng cơ sở dữ liệu SQLite, lớp hỗ trợ giao diện Dialog/tương tác cho hệ sinh thái Turtle và DeluxeMenus, cùng hai tính năng bảo mật nội bộ (DupeTrap và Security Link) hiện đang tắt.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleCore đóng vai trò là plugin lõi (core/framework) cho hệ sinh thái các plugin Turtle và các giao diện tùy biến trên server TuTien Skyblock. Dựa trên cấu hình tại chỗ và tham chiếu từ các plugin khác, nó đảm nhận hạ tầng dữ liệu dùng chung (SQLite), cơ chế render giao diện Native Dialog cho client Java (ví dụ menu Truyền tống của DeluxeMenus và giao diện kết hợp RozenMenu), hỗ trợ quản lý vật phẩm/tài nguyên nền cho các hệ thống như Linh thảo (TurtleGarden) và Giáp tùy biến (TurtleArmors), đồng thời tích hợp sẵn hai mô-đun bảo vệ là DupeTrap (chống dupe qua GUI) và Security Link (khóa phụ thuộc chéo khi khởi động). Tuy nhiên, tại thời điểm trích xuất, cả hai mô-đun bảo vệ trong cấu hình TurtleCore đều đang ở trạng thái tắt.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Lưu trữ dữ liệu (database.yml): Đang cấu hình kiểu sqlite với tệp database.db. Các trường MySQL (host localhost, port 3306, database turtle, username và password để trống) chưa sử dụng. Connection pool đặt maximum 5, minimum 1, timeout-ms 10000. Thư mục TurtleCore ghi nhận tổng cộng 10 tệp (khoảng 129,88 MB), gồm cả bộ tệp database.db (.db, .db-shm, .db-wal), một bộ tệp .sqlite (.sqlite, .sqlite-shm, .sqlite-wal), 1 tệp .gz và thư mục logs.
- Hệ thống chống dupe DupeTrap (dupetrap.yml): Hiện đang TẮT (dupetrap.enabled: false). Cơ chế là gắn thẻ NBT ẩn lên vật phẩm khi đi vào các ô GUI được bảo vệ; nếu vật phẩm mang thẻ lọt vào túi đồ người chơi sẽ bị đánh dấu là dupe. Cấu hình ghi nhận log-to-console: true, log-to-file: true (lưu tại logs/dupetrap.log), notify-admins-online: true với mẫu cảnh báo dùng mã màu dấu và (&). Dù công tắc tổng đang tắt, mục discord vẫn bật (discord.enabled: true) với tên bot "DupeTrap Guard", màu embed đỏ 16711680 và footer theo mẫu server.
- Liên kết bảo mật chéo Security Link (security-link.yml): Hiện đang TẮT (enabled: false). Khi bật sẽ kiểm tra sự tồn tại của plugin đối tác "TurtleSecurity" lúc khởi động; nếu thiếu sẽ tắt server và gửi cảnh báo tới TurtleSecurityBot tại http://127.0.0.1:8085 (server-id đang để "unknown", api-key đã ẩn). Thực tế kiểm tra thư mục plugins trên server không có plugin TurtleSecurity.

## 4. Lệnh & Quyền Chính
- Lệnh từ JAR: Không trích xuất được danh sách lệnh và quyền do trình đọc JAR gặp lỗi "unpack requires a buffer of 32 bytes" (descriptor_type, name, version, main, commands và permissions_count đều trống).
- Quyền bypass DupeTrap (trong dupetrap.yml): turtlecore.dupetrap.bypass - bỏ qua hình phạt khi phát hiện vật phẩm bị đánh dấu dupe, dùng cho admin kiểm thử nhưng vẫn ghi log.
- Quyền nhận cảnh báo DupeTrap (trong dupetrap.yml): turtlecore.dupetrap.notify - nhận thông báo trực tiếp trong game khi có người chơi bị phát hiện mang vật phẩm dupe.
- Lệnh hình phạt mặc định của DupeTrap (trong dupetrap.yml, đang tắt): ban %player% 3d [DupeTrap] Duped item from %source%.
- Lệnh mở menu có tích hợp render Dialog qua TurtleCore (trong DeluxeMenus/gui_menus/warp_menu.yml): /warps, /warp, /truyentong.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có danh sách vật phẩm, rương quà, tỷ lệ rơi, quái vật hay cửa hàng nào được khai báo trực tiếp trong 3 tệp cấu hình YAML của thư mục TurtleCore (database.yml, dupetrap.yml, security-link.yml).
- Menu có tham chiếu TurtleCore được ghi nhận: Menu Truyền tống trong DeluxeMenus (gui_menus/warp_menu.yml), tiêu đề "Truyền tống | /warp", kích thước fallback 36 ô, lệnh mở /warps, /warp, /truyentong, hiển thị dạng Dialog 3 cột qua TurtleCore cho người chơi Java.

## 6. Liên Kết Hệ Sinh Thái Plugin
- DeluxeMenus (warp_menu.yml): Sử dụng TurtleCore để render các mục bấm trong menu Truyền tống (/warps, /warp, /truyentong) thành native dialog 3 cột cho client Java (dialog.enabled: true, columns: 3, close-label: Đóng, item-width: 48, item-height: 48, description-width: 220, decorations: true, item-tooltip: true). Client Bedrock hoặc khi TurtleCore không sẵn sàng sẽ tự chuyển về menu rương 36 ô.
- TurtleGarden (config.yml): Thông báo lỗi unavailability liệt kê TurtleCore là một trong các thành phần phụ thuộc cùng ModelEngine, PacketEvents và FAWE để hệ thống Linh thảo hoạt động.
- TurtleArmors (config.yml): Ghi chú MMOItems và TurtleCore đảm nhận quản lý vật phẩm, còn TurtleArmors gắn asset giáp gốc khi người chơi mặc.
- TurtleBattlePass (config.yml và menus/tower-ui.yml): Có tùy chọn turtlecore-mining (đang đặt false) để đếm khối thô từ mỏ ảo của TurtleCore thay cho sự kiện MINING mặc định, và menu tower-ui.yml ghi chú dùng giao diện resource-pack qua TurtleCore kết hợp RozenMenu.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc mô tả JAR (Jar Descriptor): Trình phân tích gặp lỗi "unpack requires a buffer of 32 bytes" khi đọc TurtleCore.jar (~20,8 MB), dẫn đến không kiểm chứng được phiên bản plugin, class main, danh sách depend/softdepend, lệnh và quyền thực tế khai báo trong JAR. Cần kiểm tra trực tiếp file JAR trên môi trường chạy hoặc giải nén thủ công để xác nhận tính toàn vẹn và khả năng tương thích Purpur 1.21.11.
- Rủi ro rò rỉ Discord Webhook trong dupetrap.yml: Tệp dupetrap.yml đang lưu trực tiếp URL webhook Discord ở dạng văn bản thuần tại mục dupetrap.discord.webhook-url và đặt discord.enabled: true. Nếu tệp cấu hình bị lộ, người ngoài có thể lạm dụng webhook để spam kênh Discord quản trị; cần thu hồi (revoke) và thay webhook mới, không lưu công khai trong snapshot.
- Tính năng chống dupe (DupeTrap) đang TẮT: dupetrap.enabled đang là false dù đã cấu hình sẵn lệnh ban 3 ngày, log tệp và webhook Discord. Nếu các plugin GUI trên server chưa có lớp chống dupe thay thế tương đương, server có nguy cơ bị khai thác lỗi kẹt/nhân bản vật phẩm từ GUI. Nếu bật lại, cần thử nghiệm kỹ với quyền turtlecore.dupetrap.bypass và xác nhận các menu hợp lệ không bị gắn nhầm thẻ NBT.
- Phình dung lượng dữ liệu và trùng lặp tệp DB (~129,88 MB): Thư mục TurtleCore chứa đồng thời cặp tệp database.db (.db, .db-shm, .db-wal) và một bộ tệp .sqlite (.sqlite, .sqlite-shm, .sqlite-wal) cùng tệp .gz và thư mục logs. Cần rà soát xem tệp .sqlite là dữ liệu cũ còn sót hay do một mô-đun khác ghi ra để tránh lãng phí dung lượng và sao lưu thừa.
- Liên kết Security Link chưa hoạt động: security-link.yml đang đặt enabled: false, bot.server-id là "unknown", và plugin đối tác TurtleSecurity không có mặt trong danh sách plugins của server. Không nên bật tùy chọn này nếu chưa cài đặt TurtleSecurity và cấu hình đồng bộ API nội bộ, vì plugin sẽ chủ động tắt server khi khởi động nếu thiếu partner-plugin.
- Rủi ro chuỗi thông báo lẫn dấu màu và ký tự đặc biệt: Trong dupetrap.yml, admin-alert dùng mã màu & truyền thống trong khi Discord footer dùng chuỗi có ký tự dấu chấm đặc biệt; cần đảm bảo bộ phân tích thông báo hiển thị đúng trên Purpur 1.21.11 và kênh Discord.
