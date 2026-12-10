# Kênh Báo Cáo Plugin: MMOInventory (server1_7943d656)

- **Mã kênh (Unit ID)**: `mmoinventory`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `MMOInventory-2.0-20260823.180844-37.jar`
- **Nhóm chức năng**: Trang bị mở rộng và túi đồ RPG (MMOInventory)
- **Trạng thái**: Tồn dư / Không hoạt động trong gameplay (cả 2 inventory đều enabled: false, đang được Skript dọn ô cũ)

## 1. Vai Trò & Tóm Tắt
MMOInventory (MMOInventory-2.0-20260823.180844-37.jar) là plugin tạo ô trang bị mở rộng cho người chơi (Hồn Hoàn, Pháp Bảo, giáp và phụ kiện MMOItems). Trên thực tế hiện tại của server1_7943d656, plugin này vẫn còn JAR và thư mục cấu hình nhưng cả hai túi trang bị đều đang bị tắt (enabled: false) vì tính năng trang bị Tu Tiên đã được chuyển sang hệ thống /tt trangbi.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong thiết kế ban đầu của server Tu Tiên, MMOInventory được dùng để mở rộng các ô trang bị RPG ngoài bộ giáp mặc định, cụ thể là 3 ô Hồn Hoàn (HONHOAN_I, HONHOAN_II, HONHOAN_III), 1 ô Pháp Bảo (PHAPBAO) và 5 ô giáp/tay phụ (Mũ, Giáp, Quần, Giày, Tay phải) nhằm giúp người chơi lắp Hồn Hoàn và Pháp Bảo để nhận chỉ số từ MMOItems theo mốc cấp độ MMOCore. Tuy nhiên, theo dữ liệu hiện tại, cả hai inventory đều đã tắt và script tutien-don-o-trong-cu.sk xác nhận server đã ngừng dùng các ô trang bị này để chuyển sang hệ thống /tt trangbi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái hoạt động: Cả hai cấu hình túi đồ là mmoinventory1_legacy (default_mmoinventory.yml) và vanilla_inventory (vanilla_inventory.yml) đều đang đặt enabled: false, nghĩa là không có giao diện trang bị nào của MMOInventory đang được mở cho người chơi.
- Cấu hình hệ thống trong config.yml: auto-save bật với chu kỳ 1800 giây (30 phút) và ghi log; disable-equiping-stacked-items: true để chống nhân bản vật phẩm xếp chồng; generate-oraxen-files: false; update-notify: true; resource-pack.enabled: false (vẫn giữ URL mẫu resource_pack_url); mysql.enabled: false (lưu dữ liệu cục bộ trong thư mục userdata, bảng dự kiến khi bật là mmoinventory_inventories).
- Cơ chế bung Cánh cứng (Elytra deployment) trong config.yml: skip_if_slow_falling: true và fall_distance_threshold: 4 block, kèm thông báo action-bar và âm thanh trong language.yml.
- Túi đồ tùy biến trong default_mmoinventory.yml: dạng custom 6 hàng (54 ô), tiêu đề self dùng <shift:-48><glyph:is7mc_row6>, drop_on_death: false, mở/đóng phát âm thanh BLOCK_CHEST_OPEN và BLOCK_CHEST_CLOSE, nút mở nhanh trong túi đồ (inventory_button) đang tắt.
- Túi đồ trong túi vanilla trong vanilla_inventory.yml: dạng vanilla đặt 4 ô phụ kiện trực tiếp vào ô 9 đến 12 của túi người chơi (hiện đang tắt).

## 4. Lệnh & Quyền Chính
- /custominv (aliases: /mmoinv, /rpginv, /rpginventory) - Mở túi trang bị tùy biến trong default_mmoinventory.yml, quyền: custom_inv.open.mmoinventory_default (hiện không khả dụng cho người chơi vì inventory này đang đặt enabled: false).
- Các thông báo lệnh quản trị trong language.yml cho thấy plugin có lệnh reload và lệnh inspect túi đồ người chơi khác (không đọc được danh sách lệnh/quyền gốc trong JAR do jar_descriptor báo lỗi unpack requires a buffer of 32 bytes).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu custominv (default_mmoinventory.yml, 6 hàng, đang tắt): tiêu đề &f<shift:-48><glyph:is7mc_row6>, nền FILL ở slot -1 dùng GRAY_DYE (custom_model_data: 10000, hide_tooltip: true).
- Các ô trang bị trong default_mmoinventory.yml: HELMET (slot 11, GRAY_DYE, CMD 10001, tên "&fÔ trống Mũ"), CHESTPLATE (slot 12, GRAY_DYE, CMD 10002, tên "&fÔ trống Giáp"), LEGGINGS (slot 13, GRAY_DYE, CMD 10003, tên "&fÔ trống Quần"), BOOTS (slot 14, GRAY_DYE, CMD 10004, tên "&fÔ trống Giày"), OFF_HAND (slot 15, GRAY_DYE, CMD 10005, tên "&fÔ trống Tay phải"), ELYTRA (đang bị comment ở slot 14, GOLD_NUGGET, custom_model_data_string: "elytra").
- Các ô Tu Tiên trong default_mmoinventory.yml: HONHOAN_I (slot 20, GRAY_DYE, CMD 10006, tên "&fÔ Trống Hồn Hoàn I", mitype HONHOAN, level min 1), HONHOAN_II (slot 21, GRAY_DYE, CMD 10006, tên "&fÔ Trống Hồn Hoàn II", mitype HONHOAN, level min 15), HONHOAN_III (slot 22, GRAY_DYE, CMD 10006, tên "&fÔ Trống Hồn Hoàn III", mitype HONHOAN, level min 30), PHAPBAO (slot 23, GRAY_DYE, CMD 10007, tên "&fÔ Trống Pháp Bảo", mitype PHAPBAO, level min 35).
- Nút tĩnh trong default_mmoinventory.yml: INFO (slot 4, SPRUCE_HANGING_SIGN, tên "&fBảng Trạng Thái", hiện Level, Class, Gold, Health, Defense, Attack, click chạy lệnh người chơi /p) và CLOSE (slot 49, khai báo item: BARRIER, tên "&cClose", click đóng giao diện).
- Các ô trong túi vanilla (vanilla_inventory.yml, đang tắt): HONHOAN_I (slot 9, GRAY_DYE, CMD 10006, mitype HONHOAN, level min 1), HONHOAN_II (slot 10, GRAY_DYE, CMD 10006, mitype HONHOAN_II, level min 30), HONHOAN_III (slot 11, GRAY_DYE, CMD 10006, mitype HONHOAN_III, level min 50), PHAPBAO (slot 12, GRAY_DYE, CMD 10007, mitype PHAPBAO, level min 35).

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems: Ràng buộc loại vật phẩm mitype{type=HONHOAN}, HONHOAN_II, HONHOAN_III và PHAPBAO khớp với các loại trang bị phụ kiện đã khai báo trong plugins/MMOItems/item-types.yml (đều kế thừa từ ACCESSORY).
- MMOCore: Kiểm tra điều kiện cấp độ trang bị thông qua level{min=...} và hiển thị chỉ số %mmocore_level%, %mmocore_class% trên nút Bảng Trạng Thái.
- MythicLib: Hiển thị chỉ số %mythiclib_stat_max_health%, %mythiclib_stat_defense%, %mythiclib_stat_attack_damage% và dùng %mythiclib_space_1% trong lore Bảng Trạng Thái; MythicLib config.yml cũng cấu hình max-sync-tries: 5 phục vụ đồng bộ dữ liệu cho MMOInventory và MMOCore.
- Vault: Hiển thị số dư tiền tệ %vault_eco_balance% trên nút Bảng Trạng Thái.
- Nexo: Sử dụng glyph <glyph:is7mc_row6> trong tiêu đề GUI của default_mmoinventory.yml (khai báo trong plugins/Nexo/glyphs/nexo_defaults/icon.yml với texture is7mc/is7gui/khorow6).
- Skript: Script tutien-don-o-trong-cu.sk tự động chạy sau 2 giây khi người chơi vào server để xóa các vật phẩm GRAY_DYE có tên chứa "Trống" còn sót lại trong túi vanilla từ hệ thống MMOInventory cũ, do trang bị Tu Tiên nay đã chuyển sang /tt trangbi.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Plugin tồn dư chiếm tài nguyên nền: JAR MMOInventory-2.0-20260823.180844-37.jar vẫn tồn tại cùng tác vụ auto-save mỗi 30 phút trong khi cả default_mmoinventory.yml và vanilla_inventory.yml đều đặt enabled: false. Cần kiểm tra xem có còn plugin nào khác phụ thuộc hay không, nếu không thì nên sao lưu thư mục userdata và gỡ bỏ plugin để giảm tải cho server.
- Sai lệch cấu hình nghiêm trọng giữa hai file inventory: default_mmoinventory.yml gán cả 3 ô HONHOAN_I, HONHOAN_II, HONHOAN_III cùng dùng mitype{type=HONHOAN} với mốc cấp 1, 15, 30, trong khi vanilla_inventory.yml và MMOItems/item-types.yml lại phân tách thành 3 loại riêng là HONHOAN, HONHOAN_II, HONHOAN_III với mốc cấp 1, 30, 50. Nếu bật lại default_mmoinventory.yml, người chơi sẽ không lắp được Hồn Hoàn bậc II và III.
- Tàn dư vật phẩm trong túi người chơi cũ: Việc từng bật vanilla_inventory.yml để lại các placeholder GRAY_DYE "Ô Trống Hồn Hoàn / Pháp Bảo" trong túi người chơi, buộc phải dùng script tutien-don-o-trong-cu.sk xóa mỗi khi đăng nhập. Ngoài ra, nếu người chơi từng cất đồ trong túi MMOInventory cũ thì dữ liệu vẫn nằm trong thư mục userdata.
- Lỗi cấu hình và chưa Việt hóa đồng bộ: Nút CLOSE trong default_mmoinventory.yml dùng khóa "item: BARRIER" thay vì "material:" như các slot khác, tiêu đề ui_layout.name.other để rỗng làm mất texture khi admin inspect, và toàn bộ language.yml cùng nút Close vẫn để tiếng Anh gốc.
- Lưu ý bảo mật và cơ sở dữ liệu: MySQL đang tắt và vẫn giữ cấu hình mẫu mặc định của plugin trong config.yml (cần đổi toàn bộ thông tin kết nối trước khi bật nếu sử dụng). Resource pack của plugin cũng đang tắt và để URL giả lập.
- Hạn chế dữ liệu trích xuất: File JAR không đọc được metadata descriptor do lỗi "unpack requires a buffer of 32 bytes" và thư mục userdata nằm trong danh sách skipped_summary nên không kiểm tra được số lượng tài khoản còn lưu vật phẩm bên trong.
