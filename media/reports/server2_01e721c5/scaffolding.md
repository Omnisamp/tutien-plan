# Kênh Báo Cáo Plugin: Scaffolding (server2_01e721c5)

- **Mã kênh (Unit ID)**: `scaffolding`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `Scaffolding-0.4 (1).jar`
- **Nhóm chức năng**: Cấu hình chuyển đổi Resource Pack và Giao diện Bedrock (Geyser - Nexo Bridge)
- **Trạng thái**: Đã cài đặt và cấu hình cơ bản (autoConvert: true), có 1 nền GUI tự động nhận diện đang hoạt động (menu_items_search), nhưng 13 nền GUI candidate quan trọng của server (TuTien, TienDao, impact_frame, brewing_stand_recipe_builder, menu_items) chưa được kích hoạt thủ công và phần tinh chỉnh glyph theo font đang bỏ trống.

## 1. Vai Trò & Tóm Tắt
Scaffolding (file JAR Scaffolding-0.4 (1).jar, dung lượng 2,888,400 bytes) đóng vai trò là plugin tự động chuyển đổi resource pack Java (đặc biệt là tài nguyên và nền GUI từ Nexo) sang gói tài nguyên tương thích cho client Minecraft Bedrock Edition kết nối qua Geyser-Spigot.

## 2. Dùng Cho Việc Gì Trong Gameplay
Giúp người chơi Minecraft Bedrock Edition (vào server Purpur 1.21.11 qua Geyser và Floodgate) có thể nhìn thấy và nghe đúng các tài nguyên tùy chỉnh của server TuTien Skyblock (từ Nexo) mà vốn chỉ hoạt động trên Java Edition, bao gồm icon vật phẩm, hoạt ảnh, âm thanh, glyph giao diện và nền menu chest. Trong gameplay, plugin đảm bảo người chơi Bedrock mở các menu hệ thống (như tìm kiếm vật phẩm, giao diện Tu Tiên, Tiên Đạo, công thức) không bị vỡ khung hình hay mất hình ảnh trang trí.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tự động chuyển đổi resource pack Java sang định dạng Bedrock với autoConvert: true, kênh chuyển đổi converter.channel: STABLE, giới hạn thời gian converter.timeout: 10m, bộ nhớ đệm cacheSize: 10, không chia nhỏ gói (splitPacks: false).
- Cấu hình chất lượng tài nguyên đầu ra trong config.yml: bộ lọc glyph sắc nét (glyphFilter: SHARP), giữ nguyên chất lượng âm thanh gốc (soundQuality: original), kích thước icon x64 (iconSize: x64), mức nén cân bằng (compression: BALANCED), giữ đầy đủ hoạt ảnh vật phẩm (animatedItems: FULL).
- Xử lý hiển thị khối và vật phẩm 3D trên Bedrock: bật invertedCubeHalo: true, tắt weaponUsePoses: false, ẩn nền khung vanilla và chuyển đổi override qua vanillaBackground.convertOverrides: true và vanillaBackground.hideBackground: true.
- Đồng bộ gói tài nguyên theo kiểu sync.type: PLUGIN_MESSAGE với sync.folder và sync.serverId đang để trống (''), chế độ debug đang tắt (debug: false).
- Tinh chỉnh độ phân giải glyph theo font hoặc id trong glyphs.yml: hỗ trợ scale, height, supersample cho từng mục fonts: và glyphs:, nhưng hiện tại cả hai mục đều để trống (chỉ có ví dụ đang bị comment).
- Tái tạo lớp phủ nền GUI tùy chỉnh cho Bedrock trong gui.yml: bật autoBackgrounds: true để tự động nhận diện nền tiêu đề GUI từ Nexo, đặt ngưỡng chiều cao tối thiểu minHeight: 32 px để liệt kê candidate, và đặt background: full (giữ toàn bộ khung nền cửa sổ Bedrock phía sau hình ảnh GUI).

## 4. Lệnh & Quyền Chính
- Lệnh duy nhất được ghi nhận trong file gui.yml là /scaffold reload -f (dùng để tải lại cấu hình và ép tạo lại sau khi sửa gui.yml, người chơi Bedrock cần kết nối lại để nhận thay đổi).
- Không trích xuất được danh sách lệnh đầy đủ và quyền hạn (permissions) từ file JAR Scaffolding-0.4 (1).jar vì trình đọc descriptor báo lỗi unpack requires a buffer of 32 bytes (descriptor_type là null, commands rỗng, permissions_count là 0).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crate), tỷ lệ rơi, thế giới, quái vật hay shop giao dịch nào được định nghĩa trực tiếp trong thư mục Scaffolding, vì đây là plugin hạ tầng chuyển đổi resource pack và GUI cho Bedrock.
- 1 nền GUI đã được tự động phát hiện và đang hoạt động trong gui.yml (comment mẫu để override): menu_items_search (glyph: menu_items_search, shift: -37, screen: container).
- 13 nền GUI đang ở trạng thái candidate (chưa kích hoạt, bị comment và chưa bật match_literal) trong gui.yml, tất cả đều gán screen: container: cinematic_blacktile, menu_items, impact_frame_2, brewing_stand_recipe_builder, impact_frame_1, tutien_1_tab, tutien_2, tutien_2_tab, tutien_1, tiendao_2_tab, tiendao_1_tab, tiendao_2, tiendao_1.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Nexo: gui.yml ghi chú rõ plugin tự động tái tạo nền tiêu đề GUI từ Nexo; các glyph trong gui.yml (như menu_items_search, tutien_1, tiendao_1, impact_frame_1, ...) tương ứng với bộ tài nguyên Nexo đang nạp trên server (bao gồm các gói được import trong Nexo/settings.yml như dotpha-lossless-textures.zip, dotpha-screen-impact.zip, tutien-hologram-icons.zip, honphien-skins.zip, tutien-aurion-chest.zip, vote-skins.zip).
- Geyser-Spigot và Floodgate: cùng tồn tại trên server2_01e721c5; Geyser đang bật enable-custom-content: true, force-resource-packs: true, enable-integrated-pack: true, nhận tài nguyên chuyển đổi từ Scaffolding cho người chơi Bedrock.
- TuTien / TienDao / hệ thống menu của server: các glyph candidate trong gui.yml phản ánh trực tiếp các giao diện gameplay như hệ thống Tu Tiên (tutien_1, tutien_2), Tiên Đạo (tiendao_1, tiendao_2), menu tìm vật phẩm (menu_items, menu_items_search), công thức nấu thuốc (brewing_stand_recipe_builder) và hiệu ứng màn hình đột phá (impact_frame_1, impact_frame_2, cinematic_blacktile).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc descriptor JAR và tên file bất thường: file có tên Scaffolding-0.4 (1).jar (dấu hiệu trùng file khi tải về) và trình audit gặp lỗi unpack requires a buffer of 32 bytes khi đọc plugin.yml/paper-plugin.yml, cần kiểm tra tính toàn vẹn của file JAR trên server thật.
- 13 giao diện candidate trong gui.yml đang bị vô hiệu hóa: các glyph giao diện đặc thù của server như tutien_1, tutien_1_tab, tutien_2, tutien_2_tab, tiendao_1, tiendao_1_tab, tiendao_2, tiendao_2_tab, menu_items, brewing_stand_recipe_builder, impact_frame_1, impact_frame_2, cinematic_blacktile đang nằm ở mục candidate (bị comment). Nếu menu server dùng các glyph này không nằm trong cơ chế Nexo GUI-title tự động nhận diện, client Bedrock sẽ không hiện nền GUI tương ứng cho đến khi bỏ comment và khai báo match_literal.
- glyphs.yml chưa được cấu hình: toàn bộ mục fonts: và glyphs: đang bỏ trống, nên các glyph đặc thù có kích thước nhỏ hoặc biểu tượng giao diện lớn trên Bedrock có thể bị mờ hoặc lệch kích thước nếu không tinh chỉnh scale, height hoặc supersample.
- Rủi ro đồng bộ và dung lượng pack cho Bedrock: config.yml đang đặt sync.type: PLUGIN_MESSAGE với folder và serverId rỗng (nếu chạy Geyser qua proxy hoặc tách riêng có thể cần cấu hình đồng bộ thư mục); đồng thời animatedItems: FULL, iconSize: x64 và soundQuality: original kết hợp với nhiều gói pack import trong Nexo có thể khiến gói Bedrock trong thư mục output nặng, gây chậm tải hoặc giảm hiệu năng trên thiết bị di động.
- Thiếu dữ liệu kiểm chứng đầu ra trong snapshot: hai thư mục plugins/Scaffolding/cache và plugins/Scaffolding/output bị bỏ qua khi trích xuất snapshot, nên chưa thể xác minh kích thước pack Bedrock đã biên dịch cũng như nhật ký chuyển đổi thực tế.
