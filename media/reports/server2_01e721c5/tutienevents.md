# Kênh Báo Cáo Plugin: TuTienEvents (server2_01e721c5)

- **Mã kênh (Unit ID)**: `tutienevents`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TuTienEvents-1.0.0.jar`
- **Nhóm chức năng**: Sự kiện theo khung giờ và Cổng điều phối Hoạt động (Event Scheduler & Hub Menu)
- **Trạng thái**: Đang hoạt động một phần: tính năng Leo Tháp đang bật theo khung giờ tối, còn nhánh sự kiện Halloween đã đóng (halloween.closed: true).

## 1. Vai Trò & Tóm Tắt
Plugin tùy chỉnh (TuTienEvents-1.0.0.jar, dung lượng 31246 bytes) quản lý lịch mở cửa, thông báo định kỳ và giao diện menu chọn sự kiện giữa Leo Tháp và sự kiện theo mùa Halloween. Dữ liệu thực tế chỉ có 1 tệp cấu hình duy nhất là plugins/TuTienEvents/config.yml (995 bytes).

## 2. Dùng Cho Việc Gì Trong Gameplay
TuTienEvents đóng vai trò cổng điều phối thời gian, kiểm tra điều kiện tham gia và cung cấp menu tổng hợp (/event) cho các sự kiện theo mùa hoặc khung giờ trên server TuTien Skyblock. Hiện tại sự kiện Halloween đã đóng (chỉ giữ chức năng chặn/đẩy người chơi từ HalloweenMap về spawn và thông báo bảo lưu vật phẩm, số dư, bảo hiểm), trong khi hoạt động chính đang chạy là Leo Tháp mở từ 19:00 đến 22:00 giờ Việt Nam cho người chơi đã mở khóa Bí Cảnh 6.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình Halloween (mục halloween trong TuTienEvents/config.yml): trạng thái closed: true (đã đóng), thế giới sự kiện world: HalloweenMap, thế giới thoát exit-world: spawn, thông báo khi đóng closed-message: "Halloween đã kết thúc. Vật phẩm, số dư và bảo hiểm đã tích lũy được giữ lại." (có mã màu legacy ở đầu).
- Lịch mở sự kiện Leo Tháp (mục tower trong TuTienEvents/config.yml): múi giờ timezone: Asia/Ho_Chi_Minh, khung giờ mở cố định từ start: '19:00' đến end: '22:00' hằng ngày, yêu cầu quyền unlock-permission: unlock.bicanh6.
- Cơ chế mở cưỡng bức và nhắc nhở Leo Tháp (mục tower): nhắc nhở định kỳ mỗi 10 phút (reminder-interval-minutes: 10), thời lượng mở cưỡng bức mặc định 120 phút (force-duration-minutes: 120) và mốc thời gian force-open-until: 0 (hiện tại không kích hoạt mở ngoài giờ).
- Menu Sự kiện (mục menu trong TuTienEvents/config.yml): tiêu đề title: "Sự kiện" (mã màu legacy xám đậm), hai nút sự kiện gồm tower-name: "Leo Tháp" (mã màu legacy vàng) và halloween-name: "Halloween" (mã màu legacy hồng). Không có cấu hình slot, material, lore hay số lượng vật phẩm/rương/tỷ lệ rơi trong config.yml.
- Thông báo hệ thống (mục messages trong TuTienEvents/config.yml): tower-reminder dùng định dạng MiniMessage gồm 2 dòng thông báo "LEO THÁP - Đang mở - Tham gia ngay", nêu rõ điều kiện "Cần mở khóa Bí Cảnh 6" kèm nút bấm "[ Tham gia ]" chạy lệnh /event. Thông báo closed-after-floor dùng mã màu legacy thông báo hết giờ Leo Tháp, cho phép hoàn thành tầng hiện tại rồi kết thúc lượt và giữ lại thưởng đã nhận.

## 4. Lệnh & Quyền Chính
- Lệnh /event: được tham chiếu trong TuTienEvents/config.yml (mục messages.tower-reminder sử dụng click:run_command:"/event" với hover "Mở menu Sự kiện") và trong DeluxeMenus/gui_menus/bicanh_menu.yml ("Leo Tháp: /event - 19:00 - 22:00"). Không xác minh được danh sách lệnh/quyền khai báo trong plugin.yml do jar_descriptor của TuTienEvents-1.0.0.jar bị lỗi đọc ("unpack requires a buffer of 32 bytes").
- Quyền unlock.bicanh6 (tower.unlock-permission): điều kiện bắt buộc để tham gia sự kiện Leo Tháp, được cấp thông qua DeluxeMenus/gui_menus/bicanh_menu.yml ([givepermission] unlock.bicanh6) khi người chơi mở khóa Bí Cảnh 6.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu trong TuTienEvents/config.yml: chỉ định nghĩa chuỗi tên hiển thị cho menu "Sự kiện" (title), mục "Leo Tháp" (tower-name) và mục "Halloween" (halloween-name). Không có khai báo vật phẩm, rương, tỷ lệ, quái vật hay cửa hàng nào bên trong TuTienEvents/config.yml.
- Thế giới tham chiếu trong TuTienEvents/config.yml: HalloweenMap (halloween.world) và spawn (halloween.exit-world).

## 6. Liên Kết Hệ Sinh Thái Plugin
- RozenDungeon: đảm nhận toàn bộ gameplay thực tế của Leo Tháp (thế giới rozen_tower, menu /leothap trong RozenDungeon/menus/tower.yml, hệ thống rương/chìa khóa/ngọc/VIP/tuần trong tower-chests.yml, tower-keys.yml, tower-jade.yml, tower-vip.yml, tower-weekly.yml) và có thông điệp tower-event-closed trong RozenDungeon/config.yml đồng bộ nội dung với messages.closed-after-floor của TuTienEvents. Ngoài ra RozenDungeon cũng quản lý dungeon id bicanh6.
- DeluxeMenus: tệp bicanh_menu.yml hiển thị ghi chú "Leo Tháp: /event - 19:00 - 22:00" và cấp quyền unlock.bicanh6 khi người chơi mở khóa Bí Cảnh 6. Các menu Halloween (halloween_menu.yml, shophalloween_menu.yml, bicanhhalloween_menu.yml, halloween_forge.yml, halloween_bulk_keys.yml) đều đang khóa ở trạng thái "Halloween - Đã kết thúc", khớp với halloween.closed: true của TuTienEvents.
- TuTienTowerGear: cung cấp 5 bộ trang bị riêng cho hoạt động tháp (Hộ Tháp, Phá Quân, Trấn Thiên, Thái Hư, Vô Cực) với chỉ số giảm sát thương, sát thương kiếm, sát thương boss và hồi máu khi hạ quái trong TuTienTowerGear/config.yml.
- TurtleEvent: cũng sử dụng lệnh /event để mở menu danh sách sự kiện PvP/PvE theo lượt (cong-thanh, sinh-ton, bang-chien) theo ghi chú trong TurtleEvent/config.yml, tạo nguy cơ trùng lệnh /event với TuTienEvents.
- Multiverse-Core: trong Multiverse-Core/worlds.yml có khai báo thế giới spawn (khớp exit-world) và rozen_tower, nhưng không có thế giới HalloweenMap do sự kiện Halloween đã đóng.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata JAR: trình trích xuất jar_descriptor cho TuTienEvents-1.0.0.jar báo lỗi "unpack requires a buffer of 32 bytes" khiến descriptor_type, name, version, main, commands và permissions_count đều null/rỗng. Cần kiểm tra lại cấu trúc tệp JAR hoặc plugin.yml/paper-plugin.yml để xác minh tính toàn vẹn và danh sách lệnh/quyền thực tế.
- Nguy cơ xung đột lệnh /event: cả TuTienEvents (click:run_command:"/event" trong tower-reminder và bicanh_menu.yml) lẫn TurtleEvent (TurtleEvent/config.yml ghi rõ /event mở menu danh sách sự kiện của TurtleEvent) đều dùng lệnh /event. Nếu cả hai plugin cùng đăng ký /event trên Purpur 1.21.11, một trong hai plugin sẽ bị ghi đè lệnh nếu không cấu hình alias/commands.yml hoặc phân tách lệnh rõ ràng.
- Thế giới HalloweenMap không có trong Multiverse-Core/worlds.yml: nếu admin bật lại halloween.closed: false mà chưa nạp lại thế giới HalloweenMap, người chơi có thể gặp lỗi dịch chuyển hoặc kẹt thế giới. Ngược lại, nếu vẫn giữ closed: true, nút "Halloween" vẫn được khai báo trong mục menu (halloween-name) gây dư thừa giao diện nếu plugin không tự ẩn mục đã đóng.
- Không đồng nhất định dạng mã màu trong cùng config.yml: các mục closed-message, menu.title, tower-name, halloween-name và closed-after-floor dùng mã màu legacy, trong khi messages.tower-reminder dùng MiniMessage (dark_gray, gold, bold, click, hover). Dễ gây lỗi hiển thị ký tự thừa nếu code không parse tách biệt đúng chuẩn cho từng key.
- Hardcode trong code: config.yml chỉ cho sửa tên menu và vài chuỗi thông báo, không cấu hình được kích thước GUI, vị trí slot, vật phẩm icon, lore hoặc lệnh thực thi khi bấm vào "Leo Tháp" và "Halloween", cho thấy phần bố cục menu nhiều khả năng bị hardcode trong mã nguồn Java.
