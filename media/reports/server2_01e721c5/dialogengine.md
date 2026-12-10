# Kênh Báo Cáo Plugin: DialogEngine (server2_01e721c5)

- **Mã kênh (Unit ID)**: `dialogengine`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `DialogEngine-0.5.0.jar`
- **Nhóm chức năng**: UI Engine, Native Dialog Framework (Minecraft 1.21.6+)
- **Trạng thái**: Đang hoạt động như thư viện và engine giao diện dùng chung (samples, update-check, telemetry và HTTP pack server nội bộ đều tắt; phát pack giao cho Nexo; chưa ghi nhận lỗi cấu hình trong config.yml).

## 1. Vai Trò & Tóm Tắt
DialogEngine (DialogEngine-0.5.0.jar) là plugin engine giao diện Native Dialog (Minecraft 1.21.6+) chạy trên Purpur 1.21.11 của server2_01e721c5. Plugin này chuyển đổi cấu hình YAML hoặc dữ liệu từ các plugin khác thành màn hình dialog gốc của Minecraft (có chữ, vật phẩm minh họa, ô nhập liệu text/slider/toggle/options, nút bấm, phân trang danh sách) và hỗ trợ giao diện vẽ đồ họa (drawn dialog) bằng resource pack. Trên server hiện tại, DialogEngine hoạt động như hạ tầng UI dùng chung cho RozenMenu, TurtleGarden và RozenDungeon, đồng thời nhường việc phát resource pack đã gộp cho Nexo.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay server TuTien Skyblock (Purpur 1.21.11), DialogEngine đóng vai trò tầng giao diện người dùng nền tảng thay thế hoặc bổ trợ cho Chest GUI truyền thống. Plugin không trực tiếp tạo vật phẩm, rương quay thưởng, tỷ lệ rơi đồ, quái vật, thế giới hay cửa hàng riêng, mà phục vụ các hệ thống tính năng khác hiển thị menu tương tác mượt mà: menu điều hướng chính, hồ sơ cá nhân, hướng dẫn và cài đặt giao diện của RozenMenu; bảng cài đặt quyền truy cập và hiển thị cây trong khu vườn của TurtleGarden (Mở cửa vườn, Chữ trên cây, Model cây); và màn hình chọn 3 thẻ bài Wave tháp phụ bản của RozenDungeon. Nhờ hỗ trợ cả giao diện chữ native của Minecraft lẫn giao diện vẽ đồ họa (drawn) kết hợp pack của Nexo, người chơi có thể bấm nút, xem thông tin và thiết lập cài đặt mà không cần đóng mở rương liên tục.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- samples: false - tắt tự động sinh các dialog mẫu trong dialogs/samples/.
- update-check: false - tắt thông báo kiểm tra phiên bản mới khi khởi động server và khi người chơi vào server.
- telemetry: false - tắt gửi dữ liệu thống kê ẩn danh định kỳ.
- click-lifetime-minutes: 30 - giữ hiệu lực nút bấm trên dialog trong 30 phút kể từ lúc vẽ hoặc làm mới dialog.
- default-after: seamless - khi bấm nút sẽ giữ nguyên màn hình hiện tại cho đến khi dialog tiếp theo thay thế hoặc tự đóng ở tick kế tiếp, tránh màn hình chờ và nhấp nháy. Các nút [url], [copy], [suggest] xử lý phía client luôn hoạt động theo chế độ close.
- close-delay-ticks: 10 - thời gian giữ màn hình chờ dưới chế độ wait là 10 ticks (0.5 giây) trước khi đóng nếu chưa có phản hồi.
- click-sound: "ui.button.click" - âm thanh phát ra khi người chơi bấm trên drawn dialog.
- validation-format: định dạng MiniMessage màu đỏ kèm ký hiệu cảnh báo và {error} khi input nhập liệu không đạt yêu cầu kiểm tra.
- messages: giữ nguyên 12 chuỗi thông báo mặc định bằng tiếng Anh (no-permission, unknown-dialog, broken, required, too-short, invalid, unsafe-value, command-failed, link, pack-loading, pack-declined, pack-failed) theo cú pháp MiniMessage.
- edit.url: "https://studio.resourcepack.ai" - liên kết trình thiết kế drawn dialog ngoài trình duyệt.
- pack.send: false, pack.required: false, pack.port: 8165, pack.bind: "", pack.public-host: "", pack.url: "" - tắt HTTP server gửi pack riêng của DialogEngine vì Nexo đang đảm nhiệm phát resource pack đã gộp.
- shaders.merge: true, shaders.notify-players: true - bật chế độ gộp text shader (phục vụ hiển thị đầu người chơi trên drawn dialog) với resource pack của plugin HUD khác và thông báo cho quản trị viên có quyền dialogengine.shaders.
- config-version: 3 - phiên bản cấu hình hiện hành.

## 4. Lệnh & Quyền Chính
- /de reload: đọc lại toàn bộ cấu hình config.yml và nạp lại các file dialog YAML.
- /de list: liệt kê tất cả dialog đã được nạp vào engine.
- /de info <namespace:id>: xem thông tin cấu tạo chi tiết của một dialog.
- /de open <namespace:id> [player] [key=value ...]: mở trực tiếp một dialog kèm giá trị tham số truyền vào.
- /de edit <id>: mở trình chỉnh sửa giao diện drawn dialog trên trình duyệt qua studio.resourcepack.ai và đồng bộ về thư mục drawn/<namespace>/<id>/.
- /de pack: xuất gói resource pack của các drawn dialog ra file để tự lưu trữ hoặc gộp pack.
- /dialog-samples: mở menu các dialog mẫu (hiện đang tắt do samples: false trong config.yml).
- Các lệnh tùy biến khai báo theo từng file YAML qua khóa command và aliases (không có file YAML riêng trong thư mục DialogEngine).
- Quyền dialogengine.samples (mặc định cho op): cho phép mở /dialog-samples.
- Quyền dialogengine.shaders (mặc định cho op): nhận thông báo trong chat khi gộp shader với resource pack của plugin khác.
- Quyền động theo từng dialog hoặc nút bấm qua khóa permission trong YAML của các plugin tích hợp (ví dụ: rozenmenu.use, rozenmenu.admin, rozendungeon.player).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Thư mục plugins/DialogEngine không chứa file YAML menu riêng trong dialogs/ (special_summary.menus rỗng, samples: false), chỉ chứa AI-GUIDE.md, config.yml, thư mục drawn/ (1 thư mục con bị bỏ qua khi trích xuất text), 1 file .zip và 1 file không đuôi (tổng cộng 4 mục, 252.292 bytes).
- Không có vật phẩm thưởng, rương quay thưởng, tỷ lệ rơi đồ, cửa hàng, thế giới hay quái vật nào được khai báo trực tiếp bên trong DialogEngine.
- Các dialog thực tế vận hành qua DialogEngine được đặt trong thư mục của các plugin đối tác: RozenMenu (rozenmenu:fallback - Menu Chính với các nút Hồ Sơ, Hướng Dẫn, Giao Diện, Đóng; rozenmenu:profile - Hồ Sơ Cá Nhân kèm biểu tượng vật phẩm knowledge_book hiển thị người chơi, thế giới, cấp kinh nghiệm, máu, số người online; rozenmenu:help - Hướng Dẫn lệnh /rm và /rm open fallback; rozenmenu:settings - Giao Diện gồm Menu Chữ, Quay Lại, Trạng Thái Pack).
- TurtleGarden qua DialogEngine (turtlegarden:garden_settings dạng drawn và turtlegarden:garden_settings_text dạng chữ): gồm 5 nút gs_0 (Mở cửa vườn), gs_1 (Chữ trên cây), gs_2 (Model cây), gs_3 (Về khu vườn), close (Đóng).
- RozenDungeon qua DialogEngine (tower_cards): hiển thị tối đa 3 thẻ Wave trong tháp phụ bản (card_0, card_1, card_2) sử dụng vật phẩm và custom model động từ placeholder {rdcard_0..2_material} và {rdcard_0..2_model}, chỉ mang tính minh họa chọn hiệu ứng trong lượt tháp, không phải vật phẩm rơi vào túi đồ.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Nexo: trong plugins/Nexo/settings.yml đã bật formatting.dialog: true và external_packs: true; đồng thời DialogEngine/config.yml tắt pack.send: false với ghi chú xác nhận Nexo là plugin phát gói resource pack đã gộp.
- RozenMenu: sử dụng DialogEngine làm lõi hiển thị giao diện qua plugins/RozenMenu/dialogs/ (menus.yml, zz-native-navigation-access.yml, zz-rozenmenu-vanilla.generated.yml) và đồng bộ reload menu cùng DialogEngine.
- TurtleGarden: sử dụng DialogEngine cho giao diện cài đặt khu vườn (turtlegarden:garden_settings dạng drawn và turtlegarden:garden_settings_text dạng chữ dự phòng trong plugins/TurtleGarden/dialogs/garden-settings.yml) kèm custom action [turtlegarden:settings].
- RozenDungeon: sử dụng DialogEngine qua plugins/RozenDungeon/dialogs/tower-cards.yml (dialog tower_cards) để hiển thị giao diện chọn 3 thẻ bài theo Wave trong tháp phụ bản.
- PlaceholderAPI và Vault: được hỗ trợ tích hợp thông qua cú pháp %placeholder% và điều kiện [if] trong YAML của DialogEngine.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất jar_descriptor: công cụ quét snapshot báo lỗi "unpack requires a buffer of 32 bytes" đối với DialogEngine-0.5.0.jar (1.596.029 bytes) nên descriptor_type, depend, softdepend, commands và permissions từ JAR không đọc được tự động; cần kiểm tra trực tiếp lại file JAR trên server nếu cần audit chữ ký hoặc plugin.yml/paper-plugin.yml.
- Toàn bộ 12 chuỗi thông báo trong config.yml (messages.*) và validation-format đang để tiếng Anh mặc định; nếu người chơi gặp lỗi hết hạn nút bấm, thiếu quyền, nhập liệu không hợp lệ hoặc từ chối resource pack, hệ thống sẽ in tiếng Anh thay vì tiếng Việt đồng bộ với RozenMenu và TurtleGarden.
- Cơ chế bảo mật đầu vào: AI-GUIDE.md và config.yml áp dụng kiểm tra ký tự an toàn (chỉ cho phép chữ cái, số, _, ., - cho placeholder truyền vào lệnh nếu không dùng filter |raw, |json, |snbt) và xác thực server-side; tuy nhiên các plugin gọi DialogEngine như RozenDungeon và TurtleGarden cần duy trì token phiên (như {gs_token}) và giới hạn thời gian click-lifetime-minutes: 30 để ngăn gửi payload giả mạo.
- Phụ thuộc gói pack với Nexo: do pack.send đang đặt false và pack.url để trống, nếu Nexo gặp sự cố build hoặc gửi pack, các drawn dialog (như turtlegarden:garden_settings hoặc menu vẽ của RozenMenu) sẽ không hiển thị đúng font/ảnh và phải dựa vào chế độ text fallback. Ngoài ra, shaders.merge: true cần được kiểm tra log khởi động nếu server có thêm plugin HUD thứ ba khác ngoài Nexo để tránh xung đột core text shader.
- Thư mục DialogEngine/drawn và 2 file nhị phân (.zip và file không đuôi) chưa được kiểm tra nội dung chi tiết trong snapshot text; cần rà soát kích thước và tính sạch sẽ của shader/texture bên trong drawn/ nếu server cập nhật phiên bản Minecraft mới.
