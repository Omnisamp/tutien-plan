# Kênh Báo Cáo Plugin: ViaBackwards (server1_7943d656)

- **Mã kênh (Unit ID)**: `viabackwards`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ViaBackwards-5.12.3-SNAPSHOT.jar`
- **Nhóm chức năng**: Protocol & Compatibility (Chuyển dịch giao thức đa phiên bản)
- **Trạng thái**: Đã cài đặt và bật đầy đủ qua plugins/ViaBackwards/config.yml (cấu hình mặc định kết hợp bật dịch Dialog sang Chest cho client 1.21.5). Lưu ý tệp JAR không giải nén được descriptor tự động do lỗi unpack buffer 32 bytes khi quét metadata.

## 1. Vai Trò & Tóm Tắt
Plugin ViaBackwards (phiên bản tệp JAR: ViaBackwards-5.12.3-SNAPSHOT.jar, dung lượng 1,439,656 bytes) đóng vai trò cầu nối dịch ngược giao thức mạng (protocol translation), giúp server Purpur 1.21.11 tiếp nhận các client Minecraft Java có phiên bản cũ hơn mà không gây lỗi hiển thị hay ngắt kết nối. Thư mục cấu hình plugins/ViaBackwards hiện chỉ có duy nhất 1 tệp là config.yml (3,787 bytes, 74 dòng).

## 2. Dùng Cho Việc Gì Trong Gameplay
Cho phép người chơi dùng client Minecraft phiên bản thấp hơn Purpur 1.21.11 (cụ thể theo chính sách chặn hiện tại của ViaVersion là các bản 1.21.5 đến 1.21.10) kết nối và trải nghiệm bình thường trên server Tu Tiên / MMORPG mà không bị lỗi gói tin, sai lệch vật phẩm custom, mất tên quái hoặc không mở được các giao diện Native Dialog mới của 1.21.6+. Plugin hạ tầng này không trực tiếp tạo vật phẩm, rương thưởng, tỷ lệ rơi đồ, thế giới, quái vật hay cửa hàng trong gameplay.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- pass-original-item-name-to-resource-packs: true - Truyền custom model data và tên item gốc Vanilla 1.21.4+ vào chuỗi custom_model_data để resource pack ở client cũ vẫn hiển thị đúng ngoại hình vật phẩm mới.
- always-show-original-mob-name: true - Luôn hiển thị tên gốc của mob đã ánh xạ trên thế giới thay vì chỉ hiện khi đưa tâm chuột vào.
- add-custom-enchants-into-lore: true - Tự động ghi tên và cấp độ custom enchantment vào lore vật phẩm cho client cũ.
- add-teamcolor-to-prefix: true - Nối màu scoreboard team vào sau prefix cho client 1.12 trên server 1.13+.
- fix-1_13-face-player: false - Tắt chuyển đổi gói tin face look-at 1.13 cho client 1.12 trở xuống để giảm chi phí cache.
- fix-formatted-inventory-titles: true - Chuyển tiêu đề GUI/rương có màu hoặc định dạng về legacy text cho client 1.13 trở xuống.
- handle-pings-as-inv-acknowledgements: true - Thay ping packet bằng inventory acknowledgement packet cho client dưới 1.17 (chỉ áp dụng id trong phạm vi short) để tương thích anticheat.
- bedrock-at-y-0: false - Tắt việc gửi khối bedrock giả ở tọa độ y=0 cho client dưới 1.17 nhằm tránh tương tác bất thường từ fake block.
- sculk-shriekers-to-crying-obsidian: true - Ánh xạ sculk shrieker thành crying obsidian cho client 1.18.2 (thay vì end portal frame) để sửa lỗi va chạm và phá khối.
- scaffolding-to-water: false - Tắt chuyển scaffolding thành nước cho client 1.13.2 (giữ mặc định hiển thị thành hay block).
- map-darkness-effect: true - Ánh xạ hiệu ứng darkness thành blindness cho client 1.18.2.
- map-custom-model-data: true - Chuyển giá trị float đầu tiên của custom model data 1.21.4+ thành int cho client 1.21.3.
- map-display-entities: true - Giả lập display entities thành armor stands có custom entity data cho client 1.19.3.
- suppress-emulation-warnings: false - Giữ nguyên cảnh báo khi có tính năng không thể giả lập trên client cũ (như giới hạn chiều cao thế giới).
- dialogs-via-chests: true - Chuyển Native Dialog của server 1.21.6+ (Purpur 1.21.11) thành menu rương (chest inventory) cho client 1.21.5 trở xuống.
- dialog-style (13 chuỗi mặc định tiếng Anh dùng mã màu &): page-navigation-title ('&9&lPage navigation'), page-navigation-next ('&9Left click: &6Go to next page'), page-navigation-previous ('&9Right click: &6Go to previous page'), toggle-value ('&9Left click: &6Toggle value'), increase-value ('&9Left click: &6Increase value by %s'), decrease-value ('&9Right click: &6Decrease value by %s'), value-range ('&7(Value between &a%s &7and &a%s&7)'), current-value ('&7Current value: &a%s'), edit-value ('&9Left click: &6Edit text'), next-option ('&9Left click: &6Go to next option'), previous-option ('&9Right click: &6Go to previous option'), set-text ('&9Left click/close: &6Set text'), close ('&9Left click: &6Close').
- code-of-conduct-as-dialog: true - Hiển thị Code of Conduct dưới dạng dialog cho client 1.21.7 trên server 1.21.9+.

## 4. Lệnh & Quyền Chính
- Dữ liệu JAR descriptor của ViaBackwards-5.12.3-SNAPSHOT.jar bị lỗi giải nén (unpack requires a buffer of 32 bytes) nên không trích xuất được danh sách lệnh và permission từ plugin.yml/paper-plugin.yml.
- Trong plugins/ViaBackwards/config.yml không khai báo lệnh hay node quyền nào; quản trị viên thao tác qua hệ thống lệnh của ViaVersion nếu cần kiểm tra giao thức kết nối.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương thưởng (crates), tỷ lệ (rates), thế giới (worlds), quái (mobs) hay cửa hàng (shops) được định nghĩa trong plugins/ViaBackwards/config.yml.
- Menu mô phỏng duy nhất được cấu hình trong file là hệ thống chest inventory thay thế Native Dialog khi bật dialogs-via-chests: true, sử dụng 13 nhãn nút bấm tiếng Anh dưới khóa dialog-style (điều hướng trang Page navigation, bật/tắt Toggle value, tăng/giảm số Increase/Decrease value by %s, nhập chữ Edit text/Set text, chuyển lựa chọn Go to next/previous option, và nút Close).

## 6. Liên Kết Hệ Sinh Thái Plugin
- ViaVersion: Trong plugins/ViaVersion/config.yml đang cấu hình block-versions: ["1.20.5", "1.21", "1.21.2", "1.21.4"] và thông báo block-disconnect-msg yêu cầu dùng Minecraft 1.21.5 trở lên. ViaBackwards đóng vai trò dịch ngược gói tin từ Purpur 1.21.11 xuống các client 1.21.5 - 1.21.10 được phép kết nối.
- Nexo: Các cờ pass-original-item-name-to-resource-packs: true và map-custom-model-data: true phối hợp với hệ thống resource pack và custom item của Nexo để client cũ hơn 1.21.11 vẫn nhận diện được model/texture vật phẩm Tu Tiên.
- LeDatPrettyEnchants, MMOItems và MythicMobs: Bật add-custom-enchants-into-lore: true trong khi server có LeDatPrettyEnchants (plugin tự format và ẩn vanilla enchant tooltip trong packet copy) có thể ảnh hưởng cách hiển thị dòng enchant nếu có client cũ hơn mức server.
- GrimAC, Matrix và SynapseAiAnticheat: Cờ handle-pings-as-inv-acknowledgements: true được bật sẵn để đảm bảo tính đồng bộ gói tin kiểm tra độ trễ/giao dịch với anticheat (nhất là nếu sau này mở hỗ trợ client dưới 1.17).
- FancyHolograms, ModelEngine và MythicMobs: Cờ map-display-entities: true và always-show-original-mob-name: true hỗ trợ giữ hiển thị thực thể trình diễn và tên quái khi dịch ngược giao thức.
- ProtocolLib và floodgate: Hoạt động cùng lớp mạng (ViaVersion có lưu ý khi dùng ProtocolLib thì reload sẽ kick người chơi theo reload-disconnect-msg; floodgate hỗ trợ song song người chơi Bedrock).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chưa Việt hóa giao diện dialog-style: Toàn bộ 13 chuỗi nút bấm trong dialog-style vẫn để tiếng Anh mặc định ('Page navigation', 'Toggle value', 'Close', ...). Nếu người chơi dùng Minecraft 1.21.5 kết nối vào server 1.21.11 (phiên bản hợp lệ theo ViaVersion hiện tại vì server chỉ chặn từ 1.21.4 trở xuống), các Dialog mới của 1.21.6+ sẽ biến thành Chest GUI toàn tiếng Anh, gây lệch ngôn ngữ so với hệ thống tiếng Việt của server Tu Tiên.
- Cấu hình dư thừa cho các bản dưới 1.21.5: ViaVersion đang chặn 1.20.5, 1.21, 1.21.2, 1.21.4 và thông báo yêu cầu 1.21.5 trở lên, nhưng config.yml của ViaBackwards vẫn giữ nguyên các cấu hình dành cho bản cũ (1.12, 1.13, 1.17, 1.18.2, 1.19.3, 1.21.3). Điều này không gây lỗi vận hành, nhưng nếu admin hiểu nhầm rằng các bản cũ đó đang hoạt động thì sẽ đánh giá sai phạm vi hỗ trợ thực tế (thực tế đang bị ViaVersion chặn ở 1.21.4 trở xuống, chỉ trừ các bản chưa nằm trong danh sách block-versions nếu không dùng ký hiệu '<1.21.5').
- Chú ý phạm vi block-versions trong ViaVersion/config.yml: Hiện ViaVersion dùng danh sách liệt kê rời rạc ["1.20.5", "1.21", "1.21.2", "1.21.4"] chứ không dùng "<1.21.5". Điều này có nghĩa các bản 1.20.4 trở xuống (nếu ViaBackwards có mapping) hoặc bản lẻ như 1.21.1, 1.21.3 chưa bị liệt kê trong block-versions vẫn có thể lọt qua kiểm tra phiên bản, dẫn đến việc các tùy chọn ánh xạ bản cũ của ViaBackwards như map-custom-model-data hay map-display-entities thực sự bị kích hoạt ngoài ý muốn. Nên kiểm tra lại block-versions thành ["<1.21.5"] nếu mục tiêu đúng như thông báo chặn.
- Nguy cơ nhân đôi dòng enchant nếu mở bản cũ: add-custom-enchants-into-lore đang là true trong khi server sử dụng LeDatPrettyEnchants (plugin tự ghi lore enchant vào packet). Cần kiểm tra thực tế trên client cũ hơn server nếu có ý định hạ ngưỡng phiên bản cho phép, nếu thấy trùng dòng enchant thì đặt add-custom-enchants-into-lore: false.
- Lỗi trích xuất JAR descriptor: Tệp ViaBackwards-5.12.3-SNAPSHOT.jar báo lỗi "unpack requires a buffer of 32 bytes" trong quá trình đọc metadata tĩnh, cần kiểm tra trực tiếp trên server hoặc tải lại file JAR sạch nếu nghi ngờ tệp snapshot bị hỏng hoặc đóng gói khác chuẩn zip thông thường.
