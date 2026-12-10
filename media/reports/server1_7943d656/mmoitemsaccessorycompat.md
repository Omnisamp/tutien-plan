# Kênh Báo Cáo Plugin: MMOItemsAccessoryCompat (server1_7943d656)

- **Mã kênh (Unit ID)**: `mmoitemsaccessorycompat`
- **Loại**: `jar_only` | **JAR**: `MMOItemsAccessoryCompat.jar`
- **Nhóm chức năng**: Plugin tương thích và sửa lỗi trang bị MMOItems (Micro-patch JAR-only)
- **Trạng thái**: Đã trích xuất dữ liệu snapshot (chỉ có JAR 1677 bytes, bị lỗi giải nén descriptor "unpack requires a buffer of 32 bytes" trong snapshot_index.json), đã đối chiếu được plugin.yml thực tế của cùng file JAR 1677 bytes trong hồ sơ lưu trữ cùng server và kiểm tra bối cảnh MMOItems/MMOInventory trên server1_7943d656.

## 1. Vai Trò & Tóm Tắt
MMOItemsAccessoryCompat (v1.0.0, main: com.turtle.mmoitemscompat.MMOItemsAccessoryCompatPlugin, 1677 bytes) là một plugin vá tương thích siêu nhẹ dạng JAR-only (không có thư mục cấu hình, không có lệnh hay quyền), phụ thuộc trực tiếp vào MMOItems để bảo toàn chỉ số sát thương cơ bản (base attack damage) khi người chơi khảm đá quý (gemstone) lên các trang bị nhóm ACCESSORY trên server1_7943d656.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong server Tu Tiên MMORPG Purpur 1.21.11, người chơi sử dụng nhiều trang bị phụ kiện của MMOItems (ngọc bội, nhẫn, phi kiếm, hồn hoàn, pháp bảo, ấn bí cảnh) có sẵn chỉ số công kích cơ bản (attack-damage) và khảm thêm đá quý/linh thạch (gemstone) để tăng sức mạnh. Theo mặc định của MMOItems, thao tác khảm ngọc lên phụ kiện có thể làm mất hoặc ghi đè chỉ số sát thương cơ bản gốc của phụ kiện. Plugin MMOItemsAccessoryCompat đóng vai trò bản vá nhỏ (hotfix/compat) chạy ngầm để giữ nguyên attack-damage gốc của phụ kiện sau khi khảm ngọc, tránh việc người chơi bị hụt chỉ số hoặc mất sát thương khi ép ngọc.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái snapshot server1_7943d656: chỉ có file plugins/MMOItemsAccessoryCompat.jar dung lượng 1677 bytes (kind: jar_only), không có thư mục cấu hình YAML đi kèm.
- Lỗi trích xuất trong snapshot_index.json: descriptor_type, name, version, main đều null kèm thông báo lỗi "unpack requires a buffer of 32 bytes" khi đọc trực tiếp JAR từ snapshot index.
- Thông tin descriptor xác minh từ hồ sơ đối chiếu cùng server (MMOItemsAccessoryCompat.yml, cùng kích thước 1677 bytes): tên plugin MMOItemsAccessoryCompat, phiên bản 1.0.0, main class com.turtle.mmoitemscompat.MMOItemsAccessoryCompatPlugin, api-version 1.21, depend MMOItems.
- Mô tả chức năng gốc trong plugin.yml: "Preserves base attack damage when applying gemstones to MMOItems accessories." - tự động giữ nguyên chỉ số sát thương cơ bản (base attack damage) khi người chơi khảm đá quý (gemstone) vào phụ kiện của MMOItems.
- Không có tính năng cấu hình bằng file YAML, không có menu GUI, không có shop, không có rương hay tỷ lệ rơi đồ riêng.

## 4. Lệnh & Quyền Chính
- Không khai báo lệnh nào (commands: {}).
- Không khai báo quyền nào (permissions: {}).
- Không có thư mục cấu hình hoặc lệnh reload riêng trong plugins/MMOItemsAccessoryCompat/.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, menu, shop, quái hay thế giới do plugin MMOItemsAccessoryCompat trực tiếp định nghĩa (tất cả đều nằm bên MMOItems, MMOInventory và EpicCraftCustom).
- Các loại phụ kiện MMOItems có parent là ACCESSORY trên server1_7943d656 (trong plugins/MMOItems/item-types.yml): ACCESSORY (Trang sức), FLY_SWORD (Phi Kiếm), DAN_DUOC (Đan dược trang bị), LUA_THAN (Lửa thần), DAN_DUOC_CONSUMABLE (Đan dược sử dụng), RING, AMULET, BRACELET, GLOVES, ARTIFACT, HONHOAN_I (Hồn Hoàn I), HONHOAN_II (Hồn Hoàn II), HONHOAN_III (Hồn Hoàn III), PHAPBAO (Pháp Bảo), DUNGEON_SEAL (Ấn Bí Cảnh).
- Ví dụ vật phẩm phụ kiện có attack-damage cơ bản chịu ảnh hưởng khi khảm ngọc (trong item/accessory.yml và item/ring.yml): NGOC_BOI_THANH_VAN_I (attack-damage 4.0), NGOC_BOI_THANH_VAN_II (7.6), NGOC_BOI_THANH_VAN_III (13.6), NGOC_BOI_THANH_VAN_IV (23.2), TU_LINH_NGOC_GIOI (10.0), CAN_KHON_HUYEN_GIOI (28.0).
- Ví dụ ngọc khảm liên quan (trong item/gem_stone.yml và config.yml): RUBY (Hồng Ngọc Lực Lượng, attack-damage base 1.5, critical-strike-power base 11.0), GEM_OF_ACCURACY (Linh Thạch Tinh Chuẩn), GEM_OF_LIFE (Sinh Mệnh Huyết Ngọc), NATURE_GIFT (Thảo Mộc Tặng Ngọc); socket không màu trong config đặt là "Trống" và có keep-gem-data.gems: true.
- Không có tỷ lệ cụ thể nào thuộc plugin này; plugin không khai báo tỷ lệ thành công hay menu riêng.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems (phụ thuộc bắt buộc trong depend): can thiệp vào quy trình khảm ngọc (gemstone) lên các vật phẩm thuộc nhóm phụ kiện (ACCESSORY và các loại con) của MMOItems 6.10.1-SNAPSHOT.
- MythicLib (1.7.1-SNAPSHOT, gián tiếp qua MMOItems): hệ thống chỉ số attack-damage và stat nền tảng được bảo toàn khi áp dụng gemstone.
- MMOInventory (2.0-SNAPSHOT): quản lý các ô trang bị phụ kiện trên server như HONHOAN_I (slot 20), HONHOAN_II (slot 21), HONHOAN_III (slot 22), PHAPBAO (slot 23) vốn sử dụng các loại vật phẩm có parent là ACCESSORY.
- EpicCraftCustom: sử dụng loại vật phẩm Type: ACCESSORY trong các công thức chế tạo nhẫn sự kiện (Event_trade_ring).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc descriptor trong snapshot: công cụ quét snapshot_index.json của server1_7943d656 gặp lỗi "unpack requires a buffer of 32 bytes" với file 1677 bytes này, nên dữ liệu trích xuất tự động bị null toàn bộ trường descriptor; cần kiểm tra trực tiếp file JAR vật lý nếu cần dịch ngược bytecode để xác minh logic chi tiết.
- Không có mã nguồn và không có cấu hình YAML: plugin thuộc tác giả nội bộ cũ (package com.turtle.mmoitemscompat), không nằm trong repo TuTienCore và không có file config.yml, khiến vận hành viên không thể cấu hình danh sách loại vật phẩm hay chỉ số được bảo toàn nếu muốn mở rộng hoặc tắt bớt.
- Rủi ro tương thích khi nâng cấp MMOItems: vì đây là bản vá phụ thuộc cứng vào MMOItems 6.10.1-SNAPSHOT và Purpur 1.21.11, bất kỳ thay đổi nào ở API sự kiện khảm gemstone hoặc ItemRevision của MMOItems/MythicLib có thể làm plugin ngừng hoạt động âm thầm mà không có cơ chế báo lỗi rõ ràng.
- Giới hạn phạm vi bảo toàn chỉ số: theo descriptor, plugin chỉ giữ nguyên base attack damage khi khảm gemstone lên phụ kiện, chưa có bằng chứng đảm bảo cho các chỉ số phụ kiện quan trọng khác như max-health, defense, skill-damage hay critical-strike-chance, và cũng không tự động chứng minh mọi phụ kiện được tính vào hệ thống chỉ số riêng của core Tu Tiên.
- Rủi ro thương hiệu và đóng gói: package com.turtle.mmoitemscompat mang dấu vết tác giả cũ (Turtle), cần rà soát, dịch ngược/tái cấu trúc hoặc tích hợp thẳng vào module chuẩn nếu đưa vào hệ thống đóng gói thương mại sạch.
