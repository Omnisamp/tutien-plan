# Kênh Báo Cáo Plugin: TurtleDamageIndicator (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtledamageindicator`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleDamageIndicator.jar`
- **Nhóm chức năng**: Hiển thị sát thương và chiến đấu RPG (Damage Indicator)
- **Trạng thái**: Đang bật (enabled: true, elemental.enabled: true) với cấu hình gọn trong 1 file config.yml, nhưng file JAR chưa đọc được metadata descriptor và còn một số rủi ro hiển thị cần kiểm tra thực tế.

## 1. Vai Trò & Tóm Tắt
TurtleDamageIndicator (phiên bản ghi chú trong config là 1.0.0, kích thước JAR 38.167 bytes) là plugin hiển thị số sát thương dạng chữ nổi (Text Display có đổ bóng, phóng to, trôi lên) và chỉ số khắc hệ nguyên tố cho server Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
Hiển thị trực quan con số sát thương trôi nổi trên đầu mục tiêu khi người chơi chiến đấu trong chế độ TuTien Skyblock, giúp phân biệt nhanh đòn đánh thường, đòn chí mạng (MMOItems hoặc vanilla) và đòn sát thương cao trên 50.0. Đồng thời thể hiện quan hệ tương khắc giữa 9 hệ nguyên tố (Hoả, Băng, Thổ, Phong, Mộc, Lôi, Thuỷ, Âm, Kim) với quái MythicMobs mang biến MME_ của MythicMobsElement qua màu sắc (vàng gold khi khắc hệ, đỏ red khi bị khắc) và biểu tượng glyph tăng giảm sát thương, kết hợp chế độ ATTACKER_ONLY để giảm rối mắt khi nhiều người chơi cùng farm quái.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Bật hệ thống toàn cục (damage-indicator.enabled: true), tắt hiển thị xuyên tường (see-through: false), chỉ người tấn công nhìn thấy số sát thương (visibility: ATTACKER_ONLY), phạm vi dự phòng cho chế độ ALL_PLAYERS là 30 block (visible-range: 30).
- Gộp sát thương trong 1 tick (combine-ticks: 1), hiển thị cao hơn tầm mắt mục tiêu 0.5 block (y-offset: 0.5), tồn tại 25 ticks (duration-ticks: 25), trôi lên cao 5.0 block (float-height: 5.0) trong 30 ticks (float-speed-ticks: 30), nền trong suốt (background: 0) và bật bóng chữ (shadow: true).
- Phân loại 3 cấp hiển thị sát thương cơ bản: normal (ký tự kiếm Unicode kèm {damage}, màu red, không in đậm, scale 3.0), critical cho chí mạng MMOItems hoặc vanilla (ký tự vụ nổ Unicode kèm {damage}, màu red, in đậm, scale 4.5), high-damage khi vượt ngưỡng threshold 50.0 (ký tự ngọn lửa Unicode kèm {damage}, màu red, in đậm, scale 7.0).
- Hệ thống sát thương nguyên tố (elemental.enabled: true) dùng color-mode: ELEMENT, màu khắc hệ counter-color: gold, màu bị khắc countered-by-color: red, cộng thêm kích thước scale-bonus: 0.3, định dạng "{element_icon} {damage} " kèm mã màu trắng legacy trước "{counter_icon}", icon khắc hệ "<glyph:damage_boost>", icon bị khắc "<glyph:damage_low>", chuỗi khắc hệ "+{counter_bonus}%".
- Khai báo đủ 9 hệ nguyên tố trong damage-indicator.elemental.elements gồm: FIRE (tên "Hoả", màu red, biến MME_FIRE), ICE (tên "Băng", màu aqua, biến MME_ICE), EARTH (tên "Thổ", màu dark_green, biến MME_EARTH), WIND (tên "Phong", màu gray, biến MME_WIND), LEAF (tên "Mộc", màu green, biến MME_LEAF), THUNDER (tên "Lôi", màu yellow, biến MME_THUNDER), WATER (tên "Thuỷ", màu dark_aqua, biến MME_WATER), AM (tên "Âm", màu dark_gray, biến MME_AM), KIM (tên "Kim", màu white, biến MME_KIM).

## 4. Lệnh & Quyền Chính
- Chưa xác định được danh sách lệnh và permission từ file JAR do trình trích xuất báo lỗi "unpack requires a buffer of 32 bytes" đối với TurtleDamageIndicator.jar (commands: {}, permissions_count: 0).
- Thư mục plugins/TurtleDamageIndicator chỉ có duy nhất 1 file cấu hình là config.yml, không có file cấu hình lệnh hay thông báo người chơi riêng biệt.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, menu, shop, thế giới hay danh sách quái riêng trong dữ liệu của TurtleDamageIndicator. Thư mục plugin chỉ chứa 1 file config.yml cấu hình hiệu ứng chữ nổi và bảng 9 hệ nguyên tố (MME_FIRE, MME_ICE, MME_EARTH, MME_WIND, MME_LEAF, MME_THUNDER, MME_WATER, MME_AM, MME_KIM).

## 6. Liên Kết Hệ Sinh Thái Plugin
- MythicMobsElement và MythicMobs: Plugin đọc hệ nguyên tố của mục tiêu thông qua tiền tố biến "MME_" (mythicmobs-variable-prefix: "MME_"). Đối chiếu plugins/MythicMobsElement/config.yml xác nhận có đúng 9 hệ FIRE, ICE, EARTH, WIND, LEAF, THUNDER, WATER, AM, KIM ánh xạ sang 9 biến MME_FIRE đến MME_KIM khớp hoàn toàn với TurtleDamageIndicator/config.yml.
- MMOItems: Ghi chú trong config.yml cho biết plugin nhận diện đòn chí mạng từ MMOItems (bên cạnh vanilla crit) để chuyển sang kiểu hiển thị critical, đồng thời liệt kê các placeholder {class}, {class_element_icon}, {attack_element_icon}, {target_element_icon} phục vụ liên kết với hệ thống class và nguyên tố tấn công trên server.
- Hệ thống glyph và resource pack: Trường counter-icon và countered-by-icon sử dụng thẻ "<glyph:damage_boost>" và "<glyph:damage_low>". Tuy nhiên, tìm kiếm trên các thư mục config trong snapshot plugins/ không thấy hai tên glyph này xuất hiện ở plugin khác.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất JAR descriptor: plugins/TurtleDamageIndicator.jar (38.167 bytes) gặp lỗi "unpack requires a buffer of 32 bytes" khiến chưa xác minh được main class, phiên bản thực tế trong JAR, depend/softdepend, lệnh và permission. Cần kiểm tra trực tiếp file JAR xem có bị hỏng, tải thiếu hay đóng gói khác chuẩn không.
- Ngưỡng high-damage thấp và kích thước chữ quá lớn so với chỉ số RPG: high-damage đặt threshold ở mức 50.0 với scale 7.0 (cộng thêm 0.3 khi khắc hệ) và float-height tới 5.0 block. Trên server có MMOItems và TuTien, sát thương thường vượt xa 50.0, dễ dẫn đến tình trạng liên tục hiện chữ phóng đại 7.0 bay cao 5 block gây choáng màn hình khi farm nhiều quái hoặc đánh boss, nhất là khi combine-ticks chỉ là 1 tick.
- Trùng lặp biểu tượng nguyên tố: Trong danh sách elements, cả WIND (Phong) và WATER (Thuỷ) đều dùng chung một ký tự Unicode sóng nước, làm người chơi khó phân biệt hai hệ này bằng mắt thường.
- Trộn lẫn mã màu legacy với thẻ glyph trong elemental.format: Chuỗi format dùng mã màu trắng legacy đặt ngay trước {counter_icon} kết hợp cùng thẻ "<glyph:damage_boost>". Nếu plugin xử lý định dạng bằng MiniMessage thuần, mã màu legacy có thể không được chuyển đổi hoặc hiển thị ký tự lỗi.
- Nguy cơ thiếu định nghĩa glyph: Hai thẻ "<glyph:damage_boost>" và "<glyph:damage_low>" chưa được tìm thấy trong các file cấu hình plugin khác thuộc snapshot. Cần kiểm tra trực tiếp trong resource pack đang dùng trên server để đảm bảo không bị hiển thị thành chuỗi thô trong game.
- Thiếu tùy biến lệnh và thông báo cá nhân trong config: File config.yml không có phần cấu hình tin nhắn lệnh hoặc quyền tắt mở hiển thị cho từng người chơi (toggle), chưa rõ người chơi có thể tự tắt hiệu ứng nếu thấy rối mắt hay không.
