# Kênh Báo Cáo Plugin: ThienMenhBoards (server2_01e721c5)

- **Mã kênh (Unit ID)**: `thienmenhboards`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ThienMenhBoards.jar`
- **Nhóm chức năng**: Plugin tùy chỉnh - Quản lý bảng nhiệm vụ Bí Cảnh (Quest Board / Furniture & Hologram Manager)
- **Trạng thái**: Đang hoạt động với 11 bảng từ Bí Cảnh 1 đến Bí Cảnh 5 đã đồng bộ giữa boards.yml và state.yml, nhưng không đọc được metadata từ file JAR và đang thiếu đồng bộ với Bí Cảnh 6.

## 1. Vai Trò & Tóm Tắt
Plugin nội bộ dung lượng nhỏ (ThienMenhBoards.jar kích thước 14,087 bytes) dùng để quản lý và đồng bộ các bảng nhiệm vụ Bí Cảnh ("Thiên Mệnh Bảng") trong thế giới Dungeon, làm cầu nối giữa đồ nội thất của Nexo, hologram của FancyHolograms và hệ thống nhiệm vụ của TurtleTutorial.

## 2. Dùng Cho Việc Gì Trong Gameplay
ThienMenhBoards dùng để quản lý vị trí, định danh thực thể (entity-uuid, npc-id), đồ nội thất Nexo (furniture-id), và hologram hướng dẫn của các "Thiên Mệnh Bảng" đặt tại các bãi quái và cổng vào trong thế giới Dungeon (Bí Cảnh 1 đến Bí Cảnh 5). Trong gameplay, người chơi đi farm Bí Cảnh có thể chuột phải trực tiếp vào các bảng này để mở nhanh giao diện nhận/trả nhiệm vụ của Bí Cảnh tương ứng qua lệnh /nhiemvu Dungeon<X>, đồng thời đây là mục tiêu tương tác của nhiệm vụ hướng dẫn tân thủ HuongDan_Quest trong TurtleTutorial.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Quản lý tổng cộng 11 điểm đặt Thiên Mệnh Bảng trong plugins/ThienMenhBoards/boards.yml và đồng bộ 1-1 trong plugins/ThienMenhBoards/state.yml, tất cả đều nằm tại thế giới Dungeon.
- Bí Cảnh 1 có 7 bảng dùng chung furniture-id thien_menh_board_dungeon1: Dungeon1_Quests (x: -12.17, y: 78.0, z: -95.28, hologram: Dungeon1_Quests), Dungeon1_Quests2 (x: 4.11, y: 60.94, z: -2.95, hologram: thien_menh_dungeon1_quests2), Dungeon1_Quests3 (x: 108.08, y: 63.0, z: -30.60, hologram: thien_menh_dungeon1_quests3), Dungeon1_Quests4 (x: 65.23, y: 71.0, z: 87.63, hologram: thien_menh_dungeon1_quests4), Dungeon1_Quests5 (x: -54.11, y: 71.0, z: 34.38, hologram: thien_menh_dungeon1_quests5), Dungeon1_Quests6 (x: 1.72, y: 62.0, z: 152.60, hologram: thien_menh_dungeon1_quests6), và Dungeon1_Quests7 (x: -112.74, y: 64.0, z: 187.30, hologram: thien_menh_dungeon1_quests7).
- Bí Cảnh 2 có 1 bảng Dungeon2_Quests (furniture-id: thien_menh_board_dungeon2, x: 228.91, y: 81.0, z: -830.83, hologram: thien_menh_dungeon2_quests).
- Bí Cảnh 3 có 1 bảng Dungeon3_Quests (furniture-id: thien_menh_board_dungeon3, x: -1158.50, y: 84.0, z: -111.22, hologram: thien_menh_dungeon3_quests).
- Bí Cảnh 4 có 1 bảng Dungeon4_Quest (furniture-id: thien_menh_board_dungeon4, x: 3995.65, y: 64.0, z: 4004.37, hologram: thien_menh_dungeon4_quest).
- Bí Cảnh 5 có 1 bảng Dungeon5_Quest (furniture-id: thien_menh_board_dungeon5, x: 5006.39, y: 64.0, z: 4995.61, hologram: thien_menh_dungeon5_quest).
- Mỗi bảng trong boards.yml lưu trữ: npc-id (UUID), furniture-id, tọa độ world/x/y/z/yaw/pitch, tên hologram, hologram-height (đều đặt là 3.45), và 3 dòng văn bản định dạng MiniMessage gồm tiêu đề "Thiên Mệnh Bảng" (màu #FFD166), phụ đề "Nhiệm vụ Bí Cảnh 1..5", và dòng nhắc "CHUỘT PHẢI ĐỂ MỞ" kèm ký tự biểu tượng từ font tùy chỉnh tt_gui:icons.
- Tệp state.yml lưu trạng thái thực thể đang hoạt động của từng bảng gồm entity-uuid, npc-id, và furniture-id để plugin theo dõi và quản lý vòng đời thực thể.

## 4. Lệnh & Quyền Chính
- Lệnh người chơi kích hoạt gián tiếp qua đồ nội thất Nexo (trong plugins/Nexo/items/thien_menh_dungeons.yml): khi chuột phải vào bảng sẽ chạy lệnh [player] nhiemvu Dungeon1, [player] nhiemvu Dungeon2, [player] nhiemvu Dungeon3, [player] nhiemvu Dungeon4, [player] nhiemvu Dungeon5, và [player] nhiemvu Dungeon6 (lệnh /nhiemvu mở giao diện nhiệm vụ của TurtleTutorial, đồng thời được liệt kê trong danh sách ẩn gợi ý tại plugins/CommandHider/config.yml).
- Lệnh mở bảng hướng dẫn gốc: vật phẩm nội thất thien_menh_board trong plugins/Nexo/items/thien_menh.yml chạy lệnh [player] tutorial khi chuột phải.
- Lệnh và quyền riêng của ThienMenhBoards.jar: không xác định được từ dữ liệu trích xuất do bộ đọc jar_descriptor báo lỗi "unpack requires a buffer of 32 bytes" (descriptor_type, commands, permissions_count đều trống hoặc null). Trong thư mục plugins/ThienMenhBoards chỉ có boards.yml và state.yml, không có config.yml hay tệp ngôn ngữ riêng.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Nội thất Nexo thien_menh_board: tên hiển thị Thiên Mệnh Bảng, vật liệu PAPER, model tutien:furniture/thien_menh, chuột phải chạy [player] tutorial.
- Nội thất Nexo thien_menh_board_dungeon1 đến thien_menh_board_dungeon5: tên hiển thị Thiên Mệnh Bảng | Bí Cảnh 1..5, vật liệu PAPER, model tutien:furniture/thien_menh, scale 2,2,2, hitbox interaction 0,0,0 3.05,2.05, chuột phải chạy [player] nhiemvu Dungeon1..Dungeon5.
- Nội thất Nexo thien_menh_board_dungeon6: tên hiển thị Thiên Mệnh Bảng | Bí Cảnh 6, tạm mượn item_model nexo:thien_menh_board_dungeon5 do resource pack chưa có item model riêng cho dungeon6, chuột phải chạy [player] nhiemvu Dungeon6.
- Thế giới và phân bố: chỉ sử dụng duy nhất thế giới Dungeon trong boards.yml (7 bảng ở Bí Cảnh 1, mỗi Bí Cảnh 2, 3, 4, 5 có 1 bảng). Plugin này không tự cấu hình rương (crate), cửa hàng (shop), menu riêng hay tỷ lệ rơi vật phẩm nào.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Nexo: định nghĩa các mẫu đồ nội thất thien_menh_board (trong plugins/Nexo/items/thien_menh.yml) và thien_menh_board_dungeon1 đến thien_menh_board_dungeon6 (trong plugins/Nexo/items/thien_menh_dungeons.yml), sử dụng model tutien:furniture/thien_menh với vật liệu nền PAPER và hitbox tương tác 3.05x2.05 (scale 2,2,2).
- FancyHolograms: lưu trữ và hiển thị các hologram văn bản tương ứng trong plugins/FancyHolograms/holograms.yml cho toàn bộ 11 bảng (Dungeon1_Quests, thien_menh_dungeon1_quests2 đến quests7, thien_menh_dungeon2_quests, thien_menh_dungeon3_quests, thien_menh_dungeon4_quest, thien_menh_dungeon5_quest), và có thêm thien_menh_dungeon6_quest.
- TurtleTutorial: đảm nhiệm hệ thống nhiệm vụ thực tế phía sau lệnh /nhiemvu Dungeon1..6 với các chuỗi nhiệm vụ săn quái theo từng Bí Cảnh (như Sói Hoang, Rắn Độc, Nhện Khổng Lồ, Hồ Tinh, Gấu Rừng, Boss Sói Vương ở Bí Cảnh 1; Âm Hồn, Bạch Cốt, Cương Thi, Quỷ Lửa, Kiếm Ma Tu, Hắc Quỷ Tướng ở Bí Cảnh 2; quái Hỏa/Nham Thạch/Viêm ở Bí Cảnh 3; Băng/Tuyết ở Bí Cảnh 4; Huyết Tộc ở Bí Cảnh 5; Lôi Linh/Lôi Đế Tướng/Lôi Đình Thanh Long ở Bí Cảnh 6). Nhiệm vụ tân thủ 22_HuongDan_Quest.yml dùng task loại NEXO_FURNITURE_INTERACT trỏ thẳng tới target thien_menh_board_dungeon1 tại tọa độ Dungeon:-12.1:78:-95.
- CommandHider: ẩn lệnh nhiemvu khỏi gợi ý lệnh người chơi theo plugins/CommandHider/config.yml.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata file JAR: công cụ audit báo lỗi "unpack requires a buffer of 32 bytes" đối với ThienMenhBoards.jar (14,087 bytes), dẫn đến không xác định được phiên bản, lớp main, danh sách phụ thuộc, lệnh và quyền hạn. Cần kiểm tra trực tiếp file JAR trên máy chủ để xác nhận cấu trúc zip và khả năng tương thích Purpur 1.21.11 / Folia.
- Thiếu cấu hình Bí Cảnh 6 trong ThienMenhBoards: trong Nexo/items/thien_menh_dungeons.yml đã khai báo thien_menh_board_dungeon6, trong FancyHolograms/holograms.yml đã có thien_menh_dungeon6_quest (tại Dungeon x: 5995.53, y: 66.95, z: 6005.56), và trong TurtleTutorial đã có 6 nhiệm vụ Dungeon6_Quest_*. Tuy nhiên cả boards.yml lẫn state.yml của ThienMenhBoards đều chưa có mục Dungeon6_Quest, khiến bảng ở Bí Cảnh 6 không nằm dưới sự quản lý tự động của plugin này.
- Sai lệch độ cao và tỷ lệ hologram với FancyHolograms: boards.yml khai báo hologram-height là 3.45 cho toàn bộ 11 bảng, nhưng tọa độ y thực tế trong FancyHolograms/holograms.yml đang cao hơn tọa độ y trong boards.yml đúng 3.95 block (chênh 0.5 block so với thông số 3.45). Ngoài ra, Dungeon1_Quests và thien_menh_dungeon1_quests2 trong FancyHolograms đang dùng scale 1.0 trong khi 9 bảng còn lại dùng scale 2.0, gây thiếu đồng nhất hiển thị.
- Thiếu config chung và trùng lặp cấu hình chữ: không có config.yml để cấu hình tập trung nội dung hiển thị hoặc chu kỳ kiểm tra thực thể, toàn bộ 3 dòng text MiniMessage kèm ký tự font tùy chỉnh tt_gui:icons bị lặp lại ở cả 11 mục trong boards.yml. Các UUID trong trường npc-id cũng không xuất hiện trong FancyNpcs/npcs.yml, cho thấy plugin nhiều khả năng tự quản lý thực thể tương tác nội bộ thay vì liên kết qua FancyNpcs.
