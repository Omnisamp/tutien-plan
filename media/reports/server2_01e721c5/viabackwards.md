# Kênh Báo Cáo Plugin: ViaBackwards (server2_01e721c5)

- **Mã kênh (Unit ID)**: `viabackwards`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ViaBackwards-5.12.3-SNAPSHOT.jar`
- **Nhóm chức năng**: Hạ tầng mạng, tương thích phiên bản client (Protocol Translation)
- **Trạng thái**: Hoạt động theo cấu hình mặc định với đầy đủ tính năng tương thích, nhưng descriptor của file JAR trong dữ liệu snapshot bị lỗi đọc và bộ nhãn giao diện dialog-style vẫn đang để tiếng Anh.

## 1. Vai Trò & Tóm Tắt
Plugin dịch ngược giao thức mạng (protocol backward compatibility) cho phép các client Minecraft Java phiên bản cũ kết nối vào server TuTien Skyblock chạy Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
Cho phép người chơi sử dụng Minecraft Java phiên bản cũ hơn phiên bản gốc của server (Purpur 1.21.11) vẫn có thể kết nối và tham gia đầy đủ các hoạt động gameplay Tu Tiên Skyblock như đánh quái, xem lore trang bị, mở menu chest, xem dialog hướng dẫn hoặc tương tác bang hội mà không bị disconnect hay vỡ giao diện.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- pass-original-item-name-to-resource-packs: true - Truyền custom_model_data và tên vật phẩm gốc 1.21.4+ vào chuỗi custom_model_data để resource pack trên client cũ khôi phục đúng hình ảnh vật phẩm mới.
- map-custom-model-data: true - Chuyển đổi giá trị float đầu tiên của custom_model_data từ 1.21.4+ sang dạng int cho client 1.21.3.
- always-show-original-mob-name: true - Luôn hiển thị tên gốc của mob đã được map mà không cần đưa con trỏ chuột vào.
- add-custom-enchants-into-lore: true - Tự động ghi tên và cấp độ phù phép tùy chỉnh (custom enchant) vào lore của vật phẩm cho client đời cũ.
- add-teamcolor-to-prefix: true - Chèn màu của scoreboard team vào sau prefix đối với client 1.12 khi chơi trên server 1.13+.
- fix-1_13-face-player: false - Tắt tính năng chuyển đổi gói tin face look-at 1.13 cho client 1.12- nhằm tránh tốn thêm bộ nhớ cache.
- fix-formatted-inventory-titles: true - Chuyển tiêu đề túi đồ sang dạng legacy text để client 1.13 trở xuống hiển thị được màu sắc và định dạng.
- handle-pings-as-inv-acknowledgements: true - Gửi gói tin inventory acknowledgement thay cho ping packet đối với client dưới 1.17 (áp dụng cho ID trong dải short) để tương thích với anticheat.
- bedrock-at-y-0: false - Không đặt khối bedrock giả tại tầng y=0 cho client dưới 1.17 nhằm tránh lỗi tương tác khối giả.
- sculk-shriekers-to-crying-obsidian: true - Hiển thị sculk shrieker thành crying obsidian cho client 1.18.2 (thay vì end portal frame) để sửa lỗi va chạm và phá khối.
- scaffolding-to-water: false - Giữ mặc định không biến scaffolding thành nước cho client 1.13.2 (client sẽ thấy thành hay block).
- map-darkness-effect: true - Chuyển đổi hiệu ứng darkness thành blindness cho client 1.18.2 trên server 1.19+.
- map-display-entities: true - Chuyển display entity (từ 1.19.4+) thành armor stand kèm dữ liệu entity tùy chỉnh cho client 1.19.3 trở xuống.
- suppress-emulation-warnings: false - Giữ nguyên việc ghi nhận cảnh báo các tính năng không thể giả lập hoàn toàn trên client cũ (ví dụ chiều cao thế giới từ 1.17+).
- dialogs-via-chests: true - Hiển thị giao diện Dialog của phiên bản 1.21.6+ dưới dạng menu rương (chest inventory) cho client 1.21.5 trở xuống.
- code-of-conduct-as-dialog: true - Hiển thị quy định server (code of conduct) dưới dạng dialog cho client 1.21.7 trên server 1.21.9+.

## 4. Lệnh & Quyền Chính
- Dữ liệu trích xuất từ ViaBackwards-5.12.3-SNAPSHOT.jar bị lỗi đọc descriptor (error: unpack requires a buffer of 32 bytes), do đó commands và permissions_count trong jar_descriptor đang để trống (commands: {}, permissions_count: 0).
- File cấu hình plugins/ViaBackwards/config.yml không định nghĩa lệnh hay node phân quyền riêng, việc quản lý quyền và lệnh được xử lý thông qua bộ lệnh chung của ViaVersion và ViaBackwards khi server vận hành.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- ViaBackwards là plugin dịch giao thức mạng nên không tạo ra vật phẩm, rương quà (crate), tỷ lệ rơi đồ, cửa hàng (shop), quái vật hay thế giới riêng trong gameplay.
- Giao diện Chest GUI giả lập Dialog (khi dialogs-via-chests: true) sử dụng bộ nhãn văn bản trong mục dialog-style của plugins/ViaBackwards/config.yml, toàn bộ đang giữ nguyên tiếng Anh mặc định với mã màu dấu và (&): page-navigation-title ('&9&lPage navigation'), page-navigation-next ('&9Left click: &6Go to next page'), page-navigation-previous ('&9Right click: &6Go to previous page'), toggle-value ('&9Left click: &6Toggle value'), increase-value ('&9Left click: &6Increase value by %s'), decrease-value ('&9Right click: &6Decrease value by %s'), value-range ('&7(Value between &a%s &7and &a%s&7)'), current-value ('&7Current value: &a%s'), edit-value ('&9Left click: &6Edit text'), next-option ('&9Left click: &6Go to next option'), previous-option ('&9Right click: &6Go to previous option'), set-text ('&9Left click/close: &6Set text'), close ('&9Left click: &6Close').
- Ánh xạ khối và hiệu ứng đặc biệt trong thế giới cho client cũ: sculk shrieker hiển thị thành crying obsidian cho client 1.18.2, hiệu ứng darkness hiển thị thành blindness cho client 1.18.2, display entity hiển thị thành armor stand cho client 1.19.3 trở xuống, giữ nguyên hay block cho scaffolding ở client 1.13.2.

## 6. Liên Kết Hệ Sinh Thái Plugin
- ViaVersion: plugin nền tảng đi kèm trong thư mục plugins/, cung cấp lớp dịch gói tin để ViaBackwards hoạt động cho client phiên bản thấp hơn Purpur 1.21.11.
- Nexo: plugin vật phẩm và resource pack tùy chỉnh trong server, hưởng lợi trực tiếp từ pass-original-item-name-to-resource-packs: true và map-custom-model-data: true để client cũ vẫn hiển thị được vật phẩm Tu Tiên và trang bị mới.
- DialogEngine: hệ thống giao diện Dialog trên server được hỗ trợ hiển thị ngược thành chest GUI cho client 1.21.5 trở xuống nhờ dialogs-via-chests: true.
- FancyHolograms, FancyNpcs, UnlimitedNameTags, TurtleDamageIndicator, SunshineHealthBars: các plugin hiển thị chữ nổi, thanh máu và tên mob sử dụng Display Entity (1.19.4+) sẽ được map-display-entities: true và always-show-original-mob-name: true chuyển về armor stand và tên mob cho client cũ.
- Matrix, TurtleAC, LPX, ExploitFixer: hệ thống chống gian lận và lọc gói tin phối hợp với handle-pings-as-inv-acknowledgements: true để giữ đồng bộ gói tin ping và xác nhận cửa sổ túi đồ cho client dưới 1.17.
- Geyser-Spigot và floodgate: vận hành song song cho người chơi Bedrock trong khi ViaBackwards phục vụ người chơi Java phiên bản thấp hơn 1.21.11.
- MMOItems, TuTienLoreFix, TuTienForge, TuTienTowerGear: cần lưu ý tùy chọn add-custom-enchants-into-lore: true nếu các plugin này đã tự ghi tên phù phép vào lore vật phẩm.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata JAR: File ViaBackwards-5.12.3-SNAPSHOT.jar (1,441,395 bytes) trong dữ liệu trích xuất gặp lỗi 'unpack requires a buffer of 32 bytes' khiến descriptor_type, version, depend và commands đều null/rỗng. Cần kiểm tra lại tính toàn vẹn của file JAR trên server thật hoặc script quét zip khi audit.
- Nguy cơ trùng lặp dòng lore phù phép: add-custom-enchants-into-lore đang bật (true). Trên server Tu Tiên có nhiều plugin xử lý vật phẩm và lore như MMOItems, TuTienLoreFix, TuTienForge, nếu hệ thống đã tự ghi custom enchant vào lore thì client đời cũ sẽ bị nhân đôi dòng enchant trong mô tả vật phẩm. Cần test trực tiếp bằng client 1.20.x hoặc cũ hơn và tắt tùy chọn này nếu bị lặp dòng.
- Thiếu bản dịch tiếng Việt cho dialog-style: Các nút điều hướng và hướng dẫn trong dialog-style (13 dòng) vẫn để nguyên tiếng Anh mặc định ('Page navigation', 'Left click: Go to next page', ...). Khi người chơi dùng client 1.21.5 trở xuống mở Dialog của DialogEngine qua chest fallback, giao diện sẽ hiển thị tiếng Anh lạc tông với hệ thống menu tiếng Việt của server.
- Hiệu năng display entity cho client 1.19.3 trở xuống: map-display-entities: true biến mọi display entity thành armor stand. Trên server Skyblock có FancyHolograms, FancyNpcs, DamageIndicator và nhiều đảo cùng lúc, việc client 1.19.3 trở xuống vào khu vực đông hologram/indicator có thể gây giảm FPS client hoặc tăng lượng gói tin entity. Khuyến nghị giới hạn phiên bản client tối thiểu trong ViaVersion (ví dụ từ 1.20.4+ hoặc 1.21+) nếu không cần hỗ trợ client quá cũ.
- Giữ nguyên suppress-emulation-warnings: false là tốt để quản trị viên theo dõi được lỗi giả lập trong console, tuy nhiên nếu server cho phép client dưới 1.17 vào nhiều thì console có thể phát sinh nhiều cảnh báo giới hạn chiều cao thế giới.
