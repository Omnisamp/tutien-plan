# Kênh Báo Cáo Plugin: TuTienLoreFix (server2_01e721c5)

- **Mã kênh (Unit ID)**: `tutienlorefix`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Plugin tiện ích: Đồng bộ Lore, Icon và Tên trang bị RPG (MMOItems)
- **Trạng thái**: Chỉ có thư mục cấu hình (plugin_dir_only), không có file JAR hoặc plugin.yml trong snapshot

## 1. Vai Trò & Tóm Tắt
TuTienLoreFix là plugin bổ trợ chuyên chuẩn hóa và làm mới hiển thị (lore, icon, tên theo mẫu) cũng như thay thế vật phẩm cũ cho 35 nhóm trang bị RPG thuộc hệ sinh thái MMOItems và TuTien trên server server2_01e721c5. Trong dữ liệu snapshot hiện tại, plugin chỉ tồn tại dưới dạng thư mục cấu hình (plugin_dir_only) với duy nhất 1 tệp plugins/TuTienLoreFix/config.yml (521 bytes trên đĩa, 529 bytes trong chỉ mục snapshot) và không có file JAR đi kèm.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay Skyblock kết hợp Tu Tiên (MMOItems + hệ thống TuTien), người chơi sử dụng nhiều loại vũ khí, giáp, phụ kiện, phi kiếm và đan dược có thông số và lore phức tạp. Dựa trên cấu hình thực tế trong plugins/TuTienLoreFix/config.yml, plugin này đóng vai trò: (1) Quét và cập nhật định kỳ các trang bị thuộc 35 nhóm equipment-types mỗi 100 ticks (5 giây) nhằm đồng bộ lại hiển thị vật phẩm cũ trong túi đồ người chơi; (2) Bật chèn biểu tượng (icons.enabled: true) vào hiển thị vật phẩm; (3) Hỗ trợ danh sách TYPE:ID để áp dụng mẫu tên chuẩn (name-template-items) và chuyển đổi vật phẩm đã loại bỏ sang vật phẩm thay thế (retired-item-replacements), giúp người chơi không bị giữ lại item lỗi thời hoặc sai lore sau các đợt cập nhật server.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Danh sách equipment-types gồm 35 loại vật phẩm được áp dụng quét và chuẩn hóa: ACCESSORY, ARMOR, AXE, BOW, CATALYST, CROSSBOW, DAGGER, DAN_DUOC, FLY_SWORD, GAUNTLET, GREATAXE, GREATHAMMER, GREATSTAFF, GREATSWORD, HALBERD, HAMMER, KATANA, LANCE, LONG_SWORD, LUA_THAN, MUSKET, OFF_CATALYST, ORNAMENT, RING, SHIELD, SPEAR, STAFF, STAVE, SWORD, TALISMAN, THRUSTING_SWORD, TOME, TOOL, WAND, WHIP.
- Chu kỳ làm mới định kỳ: refresh-period-ticks: 100 (tương đương 5 giây một lần ở mức 20 TPS).
- Chế độ biểu tượng (icons): enabled: true (bật hiển thị icon cho trang bị; chi tiết glyph hoặc định dạng nằm trong file JAR không có trong snapshot).
- Danh sách cho phép ghi đè tên vật phẩm theo mẫu: name-template-items: [] (đang rỗng; theo chú thích trong config.yml, các trang bị nằm ngoài danh sách TYPE:ID này sẽ giữ nguyên tên gốc).
- Bảng thay thế vật phẩm ngừng sử dụng: retired-item-replacements: {} (đang rỗng, chưa khai báo cặp vật phẩm cũ sang vật phẩm mới nào).

## 4. Lệnh & Quyền Chính
- Không xác định được lệnh và quyền hạn vì không có file JAR hay plugin.yml/paper-plugin.yml (jar_name: null, jar_descriptor: null) trong snapshot.
- Không tìm thấy tệp ngôn ngữ, menu hay cấu hình lệnh nào khác trong plugins/TuTienLoreFix/ ngoài config.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có menu, rương (crate), shop, quái hay thế giới nào được khai báo trong plugins/TuTienLoreFix/config.yml.
- Không có mã vật phẩm cụ thể (dạng TYPE:ID) nào được liệt kê trong name-template-items ([]) hay retired-item-replacements ({}).
- Danh sách 35 nhóm equipment-types được cấu hình gồm: ACCESSORY, ARMOR, AXE, BOW, CATALYST, CROSSBOW, DAGGER, DAN_DUOC, FLY_SWORD, GAUNTLET, GREATAXE, GREATHAMMER, GREATSTAFF, GREATSWORD, HALBERD, HAMMER, KATANA, LANCE, LONG_SWORD, LUA_THAN, MUSKET, OFF_CATALYST, ORNAMENT, RING, SHIELD, SPEAR, STAFF, STAVE, SWORD, TALISMAN, THRUSTING_SWORD, TOME, TOOL, WAND, WHIP.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems: 35 giá trị trong equipment-types tương ứng với các nhóm item của MMOItems và các loại tùy chỉnh có trong plugins/MMOItems/item/ như dan_duoc.yml (DAN_DUOC), fly_sword.yml (FLY_SWORD), lua_than.yml (LUA_THAN), armor.yml (ARMOR), sword, catalyst, ring, talisman.
- Hệ sinh thái TuTien và Resource Pack: Việc bật icons.enabled: true và hỗ trợ các nhóm item đặc thù (DAN_DUOC, FLY_SWORD, LUA_THAN) cho thấy plugin phục vụ đồng bộ giao diện cho vật phẩm TuTien, nhiều khả năng phối hợp với glyph/resource pack của server (không thể xác minh chi tiết do thiếu file JAR).
- Không ghi nhận tham chiếu trực tiếp tới chuỗi TuTienLoreFix trong cấu hình của các plugin khác trong snapshot.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu file JAR trong snapshot: kind được ghi nhận là plugin_dir_only và jar_name là null. Cần kiểm tra trên server thực tế xem plugin TuTienLoreFix có còn được cài đặt và chạy hay chỉ là thư mục cấu hình sót lại sau khi gỡ plugin.
- Rủi ro hiệu năng ở chu kỳ 100 ticks (5 giây): Nếu tác vụ làm mới quét toàn bộ inventory của tất cả người chơi trên main thread và tái tạo lore/NBT của MMOItems, khi server đông người hoặc kho đồ chứa nhiều trang bị có thể gây tăng tick time. Không thể xác minh cơ chế bất đồng bộ do thiếu mã nguồn JAR.
- Hai tính năng quan trọng đang để trống: name-template-items: [] và retired-item-replacements: {} đều chưa có dữ liệu. Nếu mục tiêu vận hành là sửa tên trang bị theo mẫu hoặc thu hồi/đổi item cũ thì hiện tại chúng chưa có tác dụng thực tế trên bất kỳ item nào.
- Nguy cơ ảnh hưởng nhầm loại vật phẩm và xung đột với MMOItems: Danh sách equipment-types bao gồm cả DAN_DUOC (thường là vật phẩm tiêu hao) và chứa cả STAFF lẫn STAVE. Cần đảm bảo logic của TuTienLoreFix không ghi đè sai lore tác dụng của đan dược và không xung đột với hệ thống cập nhật lore/stat gốc của MMOItems trên Purpur 1.21.11.
- Thiếu tùy chọn kiểm soát chi tiết trong config.yml: Không thấy cấu hình bật/tắt toàn cục, giới hạn theo thế giới, bỏ qua trang bị theo quyền/tag hoặc định dạng mẫu tên/lore trong YAML, cho thấy phần lớn logic xử lý có thể nằm cứng trong file JAR.
