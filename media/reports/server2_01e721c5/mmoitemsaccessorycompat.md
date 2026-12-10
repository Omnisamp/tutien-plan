# Kênh Báo Cáo Plugin: MMOItemsAccessoryCompat (server2_01e721c5)

- **Mã kênh (Unit ID)**: `mmoitemsaccessorycompat`
- **Loại**: `jar_only` | **JAR**: `MMOItemsAccessoryCompat.jar`
- **Nhóm chức năng**: Plugin tương thích / Bridge JAR (jar_only, chưa đọc được descriptor)
- **Trạng thái**: Chưa thể kiểm chứng đầy đủ (jar_only, không có thư mục cấu hình và lỗi đọc JAR descriptor)

## 1. Vai Trò & Tóm Tắt
MMOItemsAccessoryCompat (plugins/MMOItemsAccessoryCompat.jar, kích thước 1677 bytes) được ghi nhận ở dạng jar_only trên server2_01e721c5 nhưng không có thư mục dữ liệu plugin và gặp lỗi đọc metadata (unpack requires a buffer of 32 bytes), nên hiện không đủ dữ liệu để kết luận chính xác hành vi runtime.

## 2. Dùng Cho Việc Gì Trong Gameplay
Chưa thể xác minh tính năng gameplay thực tế của MMOItemsAccessoryCompat từ dữ liệu hiện có vì plugin ở trạng thái jar_only, không có thư mục cấu hình và không đọc được plugin descriptor. Theo tên gọi, tệp này nhiều khả năng là một plugin cầu nối hoặc bản vá tương thích cho hệ thống trang sức (Accessory) của MMOItems. Trong bối cảnh dữ liệu thực tế của server tại plugins/MMOItems/item-types.yml, server đang định nghĩa loại trang bị ACCESSORY (Trang sức) cùng các loại con kế thừa trực tiếp từ ACCESSORY như FLY_SWORD (Phi Kiếm, lore ghi dùng trong /trangbi), DAN_DUOC (Đan dược trang bị), LUA_THAN (Lửa thần), DAN_DUOC_CONSUMABLE (Đan dược sử dụng), RING, AMULET, BRACELET, GLOVES, ARTIFACT, PET và DUNGEON_SEAL (Ấn). Tuy nhiên, cần kiểm tra trực tiếp mã bytecode trong tệp JAR hoặc log khởi động server để xác nhận công dụng chính xác.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Không có tệp cấu hình nào được trích xuất: dir_report là null, sample_files rỗng, special_summary rỗng và config_excerpts rỗng.
- Trong thư mục snapshot /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/ không tồn tại thư mục MMOItemsAccessoryCompat.
- Tệp được ghi nhận trong dữ liệu chỉ là plugins/MMOItemsAccessoryCompat.jar với kích thước 1677 bytes và trạng thái kind là jar_only.
- Toàn bộ thông tin descriptor (descriptor_type, name, version, main, description, authors, depend, softdepend, commands) đều chưa đọc được do lỗi: unpack requires a buffer of 32 bytes.

## 4. Lệnh & Quyền Chính
- Trong dữ liệu trích xuất: commands là {} và permissions_count là 0.
- Do descriptor_type, name, version và main đều là null vì lỗi đọc tệp JAR, không thể xác định plugin có đăng ký lệnh hoặc quyền hạn nào trong plugin.yml hay paper-plugin.yml hay không.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Dữ liệu riêng của MMOItemsAccessoryCompat: không có bất kỳ vật phẩm, rương, tỷ lệ, menu, lệnh, thế giới, quái hay shop nào được ghi nhận (dir_report là null, config_excerpts rỗng).
- Ngữ cảnh từ MMOItems trên cùng server (plugins/MMOItems/item-types.yml) có các loại vật phẩm thuộc nhóm ACCESSORY gồm: ACCESSORY (Trang sức), FLY_SWORD (Phi Kiếm), DAN_DUOC (Đan dược trang bị), LUA_THAN (Lửa thần), DAN_DUOC_CONSUMABLE (Đan dược sử dụng), RING, AMULET, BRACELET, GLOVES, ARTIFACT, PET và DUNGEON_SEAL (Ấn). Chưa xác định được MMOItemsAccessoryCompat có tác động tới các loại vật phẩm này hay không.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Trong jar_descriptor trích xuất: depend là [] và softdepend là [] do bộ phân tích JAR không giải nén được descriptor.
- Tìm kiếm chuỗi MMOItemsAccessoryCompat trong toàn bộ tệp cấu hình của thư mục plugins trên snapshot server2_01e721c5 không ghi nhận tham chiếu nào.
- Trên server2_01e721c5 có cài đặt nhóm plugin liên quan gồm MMOItems, MMOItemsExpansion, MMOCore, MMOPower, MythicLib, TuTienPhiKiem và TurtleArmors, nhưng chưa có bằng chứng cấu hình hay mã nguồn để khẳng định MMOItemsAccessoryCompat kết nối trực tiếp với plugin nào trong số này.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu kiểm toán: bộ trích xuất snapshot trả về lỗi unpack requires a buffer of 32 bytes cho jar_descriptor và không tải tệp JAR về máy cục bộ, đồng thời thư mục plugins/MMOItemsAccessoryCompat không tồn tại nên không có YAML hay log để đối chiếu.
- Kích thước tệp bất thường: plugins/MMOItemsAccessoryCompat.jar chỉ nặng 1677 bytes (khoảng 1.64 KB). Một plugin Java hoàn chỉnh thường nặng hơn mức này, dù một bridge siêu nhỏ gồm 1 class và plugin.yml vẫn có thể xấp xỉ kích thước đó hoặc tệp trên server bị lỗi tải lên, rỗng hoặc hỏng định dạng ZIP/JAR. Cần kiểm tra trực tiếp bằng unzip -t hoặc jar tf trên host thật.
- Không có tệp cấu hình ngoài: không có dir_report hay config.yml khiến việc tùy biến, kiểm tra tương thích với Purpur 1.21.11 hoặc xử lý sự cố không thể thực hiện nếu chỉ dựa vào snapshot cấu hình.
- Khuyến nghị kiểm tra bổ sung: tải trực tiếp tệp plugins/MMOItemsAccessoryCompat.jar để đọc plugin.yml/paper-plugin.yml và dịch ngược bytecode, đồng thời kiểm tra logs/latest.log trên server2_01e721c5 xem plugin có được Paper/Purpur nạp thành công hay báo lỗi InvalidPluginException khi khởi động.
