# Kênh Báo Cáo Plugin: TargetTracker (server2_01e721c5)

- **Mã kênh (Unit ID)**: `targettracker`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TargetTracker-2.0.jar`
- **Nhóm chức năng**: Hệ thống dẫn đường GPS, Waypoint và Display Entity HUD
- **Trạng thái**: Đang hoạt động với cấu hình mặc định chưa Việt hóa; đang được RozenDungeon tích hợp tạo waypoint loot boss trong thế giới Dungeon nhưng còn tồn đọng dữ liệu mẫu (point1, point2) và 17 waypoint loot cũ trong points.json.

## 1. Vai Trò & Tóm Tắt
TargetTracker (TargetTracker-2.0.jar, kích thước 389799 bytes) là plugin chỉ đường Waypoint/GPS 3D bằng Display Entity gắn trên đầu người chơi (head-mount), kết hợp cột tia sáng (beam) và mũi tên chỉ hướng Nexo 8 hướng, phục vụ chủ yếu cho hệ thống tìm rương loot Boss trong RozenDungeon và tính năng đánh dấu tọa độ cá nhân.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay của server TuTien Skyblock (Purpur 1.21.11), TargetTracker đóng vai trò là hệ thống chỉ đường 3D (GPS/Waypoint) trực quan trên màn hình và trong thế giới cho hoạt động săn Boss Phó Bản (RozenDungeon). Khi người chơi hạ gục Boss, các rương phần thưởng được bắn ra xung quanh khu vực chiến đấu và TargetTracker tự động gắn tia sáng vàng cùng mũi tên định hướng theo góc nhìn để người chơi tìm đúng vị trí rương loot (linh thạch, linh dược, phàm quặng, tinh thạch, chìa khóa pet, giao lễ) mà không bị bỏ sót trong thời gian tồn tại của rương. Ngoài ra, plugin cũng hỗ trợ sẵn tính năng GPS cá nhân qua Dialog để người chơi đánh dấu tọa độ và chia sẻ vị trí cho đồng đội nếu được cấp quyền.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- player-points.enabled: true - bật tính năng cho phép người chơi tạo, quản lý và chia sẻ điểm đánh dấu GPS cá nhân với max-range: -1 (không giới hạn khoảng cách) và max-lines: 2 dòng chữ tùy chỉnh.
- head-mount HUD: gắn marker chỉ dẫn trực tiếp trên đầu người chơi bằng Display Entity (Text, Block, Item), cơ chế tính hướng nhìn target-direction: true, chỉ báo ngoài tầm nhìn offscreen-indicator: true, lock-pitch: false, invert-x: true, forward-offset: -2.5, giới hạn khung hình screen-x-limit: 6 và screen-y-limit: 3, remount-interval: 40 tick, hỗ trợ near-scale thu nhỏ dần khi lại gần dưới 20 block (min-multiplier: 0.35).
- Hệ thống mũi tên 8 hướng (arrow): bật show-when-clamped: true và show-when-behind: true, định dạng "&e%arrow%", sử dụng 8 glyph của Nexo (<glyph:arrow_gps1> đến <glyph:arrow_gps8>) cho các hướng up, up-right, left, down-right, down, down-left, right, up-left.
- Cấu hình mặc định (defaults): hiển thị tên "Tracking point", target kiểu text scale 2 kèm cột tia sáng beam (length: 255, width: 1, spinspeed: 1, block: glass), mark kiểu text scale 1 cách 5 block hiển thị ký hiệu tâm ngắm và "%distance% blocks", trigger-distance: 4, fade-speed: 10, tự động hủy khi quit, death, attack, damaged, world_change, teleport.
- Giao diện Dialog (Mojang Dialog): được cấu hình qua các key dialog-* trong config.yml cho phép người chơi mở menu hành động, tạo điểm theo tọa độ x,y,z, chọn loại marker (Text, Block, Item), chọn block làm beam, xem danh sách điểm đang chạy, dừng theo dõi và chia sẻ tọa độ qua tin nhắn click tham gia (point-share-message).

## 4. Lệnh & Quyền Chính
- Lệnh quản trị / kích hoạt theo dõi được ghi nhận trong cấu hình: /<label> <player> <point ID> [trigger action] (theo message.usage trong config.yml), thực tế RozenDungeon gọi lệnh console/server là starttrack {player} {point} và stoptrack {player} {point} false.
- Quyền mở giao diện player points: targettracker.player.open.
- Quyền bắt đầu theo dõi điểm: targettracker.player.start.
- Quyền chia sẻ điểm cho người chơi khác: targettracker.player.share.
- Quyền dừng theo dõi (stop): để trống trong config.yml (không yêu cầu quyền).
- Quyền xem danh sách điểm đang theo dõi: targettracker.player.list.
- Quyền chọn loại hiển thị Text (text-display): để trống trong config.yml (không yêu cầu quyền).
- Quyền chọn loại hiển thị Block (block-display): targettracker.player.block.
- Quyền chọn loại hiển thị Item (item-display): targettracker.player.item.
- Quyền bật cột tia sáng (beam): targettracker.player.beam.
- Quyền nhập chữ tùy chỉnh (custom-text, tối đa max-lines: 2 dòng): targettracker.player.custom.text.
- Quyền chọn block tùy chỉnh (custom-block): targettracker.player.custom.block.
- Quyền chọn item tùy chỉnh (custom-item): targettracker.player.custom.item.
- Quyền dùng màu sắc trong chữ (text-color): targettracker.player.text.color.
- Quyền dùng định dạng chữ (text-format): targettracker.player.text.format.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- points.json - 2 điểm mẫu mặc định: "point1" (tại world,100,100,100, display "Point", beam red_stained_glass dài 255, mark block tnt, trigger-distance 4.0, actions test gồm command say a, op say b, console say c, message, title, actionbar, sound entity.player.death, lightning, firework, start point2) và "point2" (tại world,-3940,109,2540, display mặc định có chữ tiếng Trung, actions command say b).
- points.json - 8 điểm RozenDungeon tầng 3 ("rozen_loot_3_*") tại thế giới Dungeon: rozen_loot_3_linh_thach_vua_1789855134206_0 (Dungeon,-1053.50,104.00,-297.50), rozen_loot_3_linh_thach_nho_1789855134207_1 (Dungeon,-1177.50,98.00,-133.50), rozen_loot_3_linh_thach_nho_1789855134208_2 (Dungeon,-1293.50,95.00,-303.50), rozen_loot_3_phamquang_1789855134208_3 (Dungeon,-1229.50,102.00,-189.50), rozen_loot_3_tinh_thach_5_1789855134208_4 (Dungeon,-1094.50,92.00,-254.50), rozen_loot_3_pet_1789855134209_5 (Dungeon,-1238.50,101.00,-409.50), rozen_loot_3_linhduoc_1789855134209_6 (Dungeon,-1038.50,86.00,-168.50), rozen_loot_3_giao_le_1789855134209_7 (Dungeon,-1031.50,97.00,-226.50). Tất cả đều có display "&eLoot 3", show-in-list: false, target text "&6*" và "&eLoot Boss", beam gold_block dài 80.0 block rộng 0.35, mark hiển thị "%distance%m", trigger-distance 3.0.
- points.json - 9 điểm RozenDungeon tầng 2 ("rozen_loot_2_*") tại thế giới Dungeon: rozen_loot_2_linh_thach_nho_1793179493763_0 (193.50,80.50,-1061.50), rozen_loot_2_linh_thach_vua_1793179493764_1 (238.50,80.50,-1089.50), rozen_loot_2_linh_thach_nho_1793179493764_2 (238.50,80.50,-1099.50), rozen_loot_2_linh_thach_vua_1793179493765_3 (194.50,80.50,-1064.50), rozen_loot_2_phamquang_1793179493765_4 (238.50,80.50,-1066.50), rozen_loot_2_linh_thach_vua_1793179493765_5 (194.50,80.50,-1100.50), rozen_loot_2_phamquang_1793179493765_6 (192.50,80.50,-1078.50), rozen_loot_2_linh_thach_nho_1793179493766_7 (192.50,80.50,-1091.50), rozen_loot_2_linh_thach_vua_1793179493766_8 (239.50,80.50,-1068.50). Tất cả đều có display "&eLoot 2", show-in-list: false, beam gold_block dài 80.0 block.
- Giao diện Dialog trong config.yml: Gồm 4 màn hình dialog (dialog-title: "Please choose an action", dialog-start-title: "Please enter parameters", dialog-list-title: "Ongoing Tracking", dialog-stop-title: "Stop Tracking") và các trường nhập tọa độ, tên hiển thị, chữ/block/item tùy chỉnh, beam block, tên người chơi chia sẻ. Không có Chest GUI menu nào trong thư mục plugin.
- Thư mục plugins/TargetTracker/points/: chứa 18 file dữ liệu dạng nhị phân/không phải văn bản có phần mở rộng dạng số thập phân (ví dụ .6903439664749457, .853631063748855) bị bỏ qua khi trích xuất văn bản.

## 6. Liên Kết Hệ Sinh Thái Plugin
- RozenDungeon (1.yml, 2.yml, 3.yml, Dung1.yml, dailyboss.yml): tích hợp trực tiếp qua mục waypoint với point-prefix: rozen_loot. Khi boss chết và tung rương loot, RozenDungeon tự động tạo điểm và chạy lệnh starttrack {player} {point} cho người chơi trong bán kính 80 block (luôn bao gồm killer, chỉ tính cùng thế giới), tự động chạy stoptrack {player} {point} false sau 75 giây.
- Nexo (plugins/Nexo/glyphs/nexo_defaults/icon.yml): cung cấp 8 glyph mũi tên 8 hướng từ arrow_gps1 đến arrow_gps8 (texture minerua/icon/arrow_gps/line_1 đến line_8) để TargetTracker render mũi tên chỉ hướng trên HUD.
- TuTienCore (plugins/TuTienCore/thauthi.yml): không kết nối API trực tiếp nhưng tham khảo cơ chế head-mount TextDisplay của TargetTracker trong chú thích cấu hình tính năng Thấu Thị.
- LuckPerms và DeluxeMenus: không tìm thấy quyền targettracker.player.* hay menu nào trỏ tới TargetTracker trong snapshot LuckPerms và DeluxeMenus, cho thấy server hiện chỉ dùng TargetTracker chủ yếu qua tích hợp tự động với RozenDungeon.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc mô tả JAR (jar_descriptor error: unpack requires a buffer of 32 bytes): file TargetTracker-2.0.jar có cấu trúc ZIP/header không chuẩn hoặc đã bị bảo vệ/làm rối, không đọc được plugin.yml hay metadata bằng công cụ phân tích tiêu chuẩn. Cần xác minh nguồn gốc JAR và kiểm tra tính tương thích khi cập nhật Purpur.
- Tồn đọng điểm test mặc định nguy hiểm trong points.json: "point1" chứa chuỗi hành động thử nghiệm gồm "op: say b", "console: say c", "lightning: target;100;100;100", "firework", "start: point2", kèm mark tnt và beam red_stained_glass; "point2" vẫn còn chữ tiếng Trung mặc định và actions "command: say b". Cả hai cần được xóa bỏ khỏi môi trường production.
- Rác waypoint động trong points.json và thư mục points/: dù RozenDungeon đã bật delete-file-after-stop: true trong dungeon 1, 2, 3, Dung1, dailyboss, trong points.json vẫn còn sót 17 điểm rozen_loot_2_* và rozen_loot_3_* (có thể do server restart đột ngột trước khi hết 75 giây hoặc cơ chế xóa file không dọn khỏi points.json), đồng thời có 18 file đuôi số lạ trong thư mục points/. Cần định kỳ dọn dẹp để tránh phình file và tốn tài nguyên.
- Chưa bản địa hóa tiếng Việt: toàn bộ message và các nhãn giao diện dialog-* trong config.yml vẫn là tiếng Anh, không đồng bộ với giao diện tiếng Việt của TuTien Skyblock và RozenDungeon. Ngoài ra có dấu nháy cong trong chuỗi "You didn't enter coordinates" và dấu chấm than fullwidth trong point1.
- Rủi ro khi mở tính năng player-points cho người chơi: config.yml đang để max-range: -1 (không giới hạn khoảng cách), quyền stop và text-display để trống (ai cũng dùng được nếu biết lệnh), trong khi LuckPerms chưa cấp quyền targettracker.player.*. Nếu cấp quyền player-points mà không giới hạn max-range hoặc cooldown, người chơi có thể tạo waypoint ở khoảng cách cực xa hoặc spam chia sẻ điểm qua chat.
- Sai khác tên key cấu hình trong points.json: "point1" dùng key "spinspeed" (chữ thường) trong khi 17 điểm "rozen_loot_*" dùng "spinSpeed" (camelCase), có thể khiến một trong hai cách viết bị bỏ qua nếu parser JSON của plugin phân biệt chữ hoa và chữ thường.
