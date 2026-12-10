# Kênh Báo Cáo Plugin: MiningSystem (server2_01e721c5)

- **Mã kênh (Unit ID)**: `miningsystem`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `MiningSystem.jar`
- **Nhóm chức năng**: Khai thác tài nguyên và Sự kiện (Custom Mining)
- **Trạng thái**: Đang hoạt động (30 điểm Linh Quặng Vạn Cổ tại thế giới Dungeon; không thể đọc descriptor của MiningSystem.jar)

## 1. Vai Trò & Tóm Tắt
MiningSystem là plugin khai thác quặng và nông sản tùy biến (custom mining) tích hợp trực tiếp với chỉ số cúp và vật phẩm của MMOItems. Plugin quản lý các điểm khai thác theo tọa độ (site), giới hạn số lần đào (capacity), hiển thị tiến trình bằng hologram và hỗ trợ hồi trữ lượng thông qua plugin boss RozenDungeon.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay TuTien Skyblock, MiningSystem vận hành cơ chế khai thác quặng có trữ lượng giới hạn (node mining) gắn với hoạt động Event và Dungeon. Thực tế trên server hiện tại, plugin chỉ triển khai 30 mỏ Linh Quặng Vạn Cổ (gold) tại thế giới Dungeon, không tự hồi phục theo thời gian (regen-delay-seconds: 0) mà phụ thuộc vào việc người chơi đánh bại boss sự kiện Lôi Đình Thánh Long (qua RozenDungeon) để làm đầy lại trữ lượng. Người chơi dùng cúp MMOItems có chỉ số đào để khai thác các nguyên liệu sự kiện (Linh Tinh Khoáng, Huyền Tinh Khoáng, Linh Ưng Tinh) phục vụ chế tạo trang bị và vé boss trong EpicCraftCustom.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cơ chế khai thác theo tiến độ và chỉ số MMOItems: Tốc độ đào mỗi 0.1 giây tính bằng (5.0 + Efficiency) / Hardness; Fortune áp dụng cho vật phẩm không gắn rare: true theo công thức 1 + (Fortune / 100) cộng tỉ lệ phần dư Fortune % 100; Lucky cộng thẳng vào tỉ lệ gốc cho vật phẩm có rare: true.
- Cài đặt chung (settings): debug tắt (false), khoảng cách tối đa khi đào là 2.0 block (max-distance: 2.0), âm thanh hoàn tất là BLOCK_NOTE_BLOCK_PLING (volume 1.0, pitch 1.0), chu kỳ phát âm thanh đào là 5 (mining-sound-interval: 5). Tự động hủy đào nếu nhìn đi chỗ khác, di chuyển quá xa, đổi thế giới, đầy túi đồ hoặc có người khác đang đào khối đó.
- Hiển thị Hologram trên khối quặng: Cao hơn khối 1.5 block (y-offset: 1.5), chế độ billboard CENTER, nền trong suốt (0,0,0,0), phóng đại 2.0, có đổ bóng (shadow: true). Thanh tiến trình dài 10 ô vuông xanh/đỏ (smooth: false), kèm 4 dòng hiển thị tên quặng, thanh tiến trình, trữ lượng {current}/{max} và dòng nhắc đánh bại Lôi Đình Thánh Long để hồi Linh Quặng Vạn Cổ.
- Cấu hình hệ thống Boost và Tổng kết: Hỗ trợ trạng thái x2 phần thưởng theo thời gian (phút) và in bảng tổng kết số lượng vật phẩm thu thập được sau khi kết thúc phiên đào (summary-header, summary-item, summary-footer). File playerdata.yml hiện trống (0 bytes).
- Phân bố điểm khai thác thực tế (data.yml): Hiện có đúng 30 điểm khai thác (sites), toàn bộ đặt tại thế giới Dungeon (tọa độ x từ -1179 đến -1054, y từ 59 đến 66, z từ -1077 đến -954) và đều gán loại gold (Linh Quặng Vạn Cổ). Không có điểm nào được đặt cho coal, iron hoặc wheat.

## 4. Lệnh & Quyền Chính
- Lệnh admin được khai báo trong messages.yml: /mining set <loại> (thiết lập khối đang nhìn thành điểm khai thác, tự quét theo auto-radius), /mining remove (xóa điểm khai thác đang nhìn), /mining list (xem danh sách các loại quặng), /mining reload (tải lại config.yml và messages.yml).
- Cơ chế boost và phản hồi lệnh: messages.yml có các thông báo boost-received, boost-status, boost-none, boost-given (tặng x2 phần thưởng theo phút cho người chơi) nhưng không thấy cú pháp lệnh boost cụ thể trong help-header.
- Quyền hạn (Permissions): Không trích xuất được từ MiningSystem.jar do lỗi giải nén descriptor (unpack requires a buffer of 32 bytes); messages.yml chỉ ghi nhận thông báo thiếu quyền no-permission và giới hạn người chơi only-player.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Quặng gold (Linh Quặng Vạn Cổ - đang hoạt động với 30 điểm tại Dungeon): Khối GOLD_ORE, DEEPSLATE_GOLD_ORE; auto-radius: 1; hardness: 10.0; max-capacity: 50; regen-delay-seconds: 0; regen-amount: 0. Phần thưởng NGUYENLIEUEVENT: LINH_TINH_KHOANG_HA (Linh Tinh Khoáng, 60.0%), HUYEN_TINH_KHOANG_TRUNG (Huyền Tinh Khoáng, 25.0%), LINH_UNG_TINH_THUONG (Linh Ưng Tinh, 15.0%).
- Quặng coal (Quặng Than - cấu hình mẫu, chưa đặt site): Khối COAL_ORE, DEEPSLATE_COAL_ORE; auto-radius: 5; hardness: 5.0; max-capacity: 1000; regen-delay-seconds: 10; regen-amount: 1; âm thanh BLOCK_STONE_HIT. Phần thưởng: MMOItem MATERIAL.DENTHOSAMAC_VANG_CO (1-3 cái, 100%), MMOItem MATERIAL.DENTHOSAMAC_NGOC_PHARAON (10%, rare: true), EXP (3-8, 100%), lệnh say thông báo toàn server (10%).
- Quặng iron (Quặng Sắt - cấu hình mẫu, chưa đặt site): Khối IRON_ORE, DEEPSLATE_IRON_ORE; auto-radius: 5; hardness: 10.0; max-capacity: 5; regen-delay-seconds: 0; regen-amount: 0. Phần thưởng: MMOItem MATERIAL.IRON_INGOT (1-2 cái, 100%), Vanilla DIAMOND (1 cái, 5%, rare: true), EXP (5-15, 100%), lệnh give emerald 1 (5%).
- Nông sản wheat (Lúa Mì - cấu hình mẫu, chưa đặt site): Khối WHEAT; auto-radius: 3; hardness: 2.0; max-capacity: 50; regen-delay-seconds: 5; regen-amount: 1; âm thanh BLOCK_CROP_BREAK. Phần thưởng: MMOItem MATERIAL.WHEAT (100%), EXP (1-5, 100%).
- Menu và Shop: Plugin không có file menu GUI hay shop riêng trong plugins/MiningSystem/. Toàn bộ tương tác người chơi diễn ra trực tiếp trên khối quặng kết hợp hologram, tin nhắn chat và bảng tổng kết.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems: Lấy trực tiếp chỉ số mining-efficiency (trên các cúp như Phàm Linh Cúp, Hạ Mạch Cúp, Trung Ngọc Cúp, Thượng Huyền Cúp, Cực Tinh Cúp, Tiên Vân Cúp, Thần Mạch Cúp trong item/tool.yml) và trao vật phẩm sự kiện thuộc loại NGUYENLIEUEVENT (LINH_TINH_KHOANG_HA, HUYEN_TINH_KHOANG_TRUNG, LINH_UNG_TINH_THUONG định nghĩa tại item/nguyenlieuevent.yml).
- EpicCraftCustom: Ba nguyên liệu sự kiện rơi từ Linh Quặng Vạn Cổ là nguyên liệu đầu vào cho hàng loạt công thức chế tạo trang bị, ngọc, nhẫn và vé boss dưới thư mục plugins/EpicCraftCustom/craft/ (Event_trade_ring, event_giap, event_ticketboss, thudanggiap).
- RozenDungeon và MythicMobs: File plugins/RozenDungeon/dungeons/Event.yml cấu hình boss LoiDinhThanhLong (xuất hiện 2 giờ một lần vào các mốc giờ chẵn hằng ngày) có bật mining-refill: enabled: true với ore-types: [gold], khớp với dòng hướng dẫn trên hologram của MiningSystem. Ngoài ra bicanh6.yml (boss BiCanh6_LoiDinhThanhLong) có mục mining-refill cho ore-types: [boss_mine] nhưng đang tắt (enabled: false).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc JAR descriptor: MiningSystem.jar (61,942 bytes) báo lỗi unpack requires a buffer of 32 bytes nên không thể xác minh plugin.yml, phiên bản, tác giả, depend hay danh sách permission gốc từ file JAR.
- Lệch tên thế giới và tọa độ refill với RozenDungeon: data.yml lưu toàn bộ 30 điểm gold ở thế giới Dungeon (chữ D viết hoa, vùng tọa độ x quanh -1100, z quanh -1000), trong khi RozenDungeon/dungeons/Event.yml khai báo spawn ở thế giới dungeon (chữ d viết thường, tọa độ x -1499, z -1499). Cần kiểm tra trực tiếp trên server xem hook mining-refill có đối chiếu đúng tên thế giới hay đang bị lệch chữ hoa/thường khiến quặng không hồi sau khi hạ boss.
- Hologram cấu hình cứng toàn cục: Mục hologram.lines trong config.yml dùng chung cho mọi loại quặng và ghi cố định câu nhắc đánh bại Lôi Đình Thánh Long để hồi Linh Quặng Vạn Cổ. Nếu đặt thêm điểm coal, iron hoặc wheat trong tương lai, người chơi vẫn thấy thông báo này trên hologram.
- Dữ liệu mẫu chưa dọn dẹp và thiếu item tham chiếu: Các mục coal, iron, wheat trong config.yml vẫn giữ ID MMOItems từ cấu hình mẫu/server khác (DENTHOSAMAC_VANG_CO, DENTHOSAMAC_NGOC_PHARAON, IRON_INGOT, WHEAT không tồn tại trong thư mục plugins/MMOItems/item/ của server hiện tại). Ngoài ra coal có lệnh say broadcast 10% dễ gây spam chat, còn bicanh6.yml của RozenDungeon tham chiếu ore-types boss_mine chưa được định nghĩa trong config.yml.
- Thiếu đồng nhất định dạng tin nhắn và dữ liệu boost trống: messages.yml sử dụng mã màu truyền thống và chữ small-caps ở hầu hết thông báo, nhưng hai dòng not-a-site và removed-site cùng help-remove lại dùng chữ thường. File playerdata.yml đang trống hoàn toàn (0 bytes).
