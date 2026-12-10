# Kênh Báo Cáo Plugin: TargetTracker (server1_7943d656)

- **Mã kênh (Unit ID)**: `targettracker`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TargetTracker-2.0.jar`
- **Nhóm chức năng**: Hệ thống dẫn đường 3D, GPS chỉ đường và hướng dẫn tân thủ (Waypoint & Guidance)
- **Trạng thái**: Đang cài đặt và cấu hình hoàn chỉnh trên server1_7943d656 (TargetTracker-2.0.jar, kích thước 534868 bytes, 3 file YAML trong plugins/TargetTracker gồm config.yml, points/tutien_onboarding.yml và points/example.yml, cùng 1 file dấu ẩn .lumi-placement-20261112T133237Z-e20072). Lưu ý phần đọc plugin.yml trong JAR bị lỗi unpack requires a buffer of 32 bytes nên thông tin metadata từ file JAR chưa đọc được đầy đủ.

## 1. Vai Trò & Tóm Tắt
TargetTracker (bản TargetTracker-2.0.jar) là plugin dẫn đường 3D trong không gian game bằng Display Entity (chữ, khối, vật phẩm), cột sáng xoay (Beam) và HUD chỉ hướng gắn trên tầm nhìn người chơi (head-mount, hỗ trợ robot dẫn đường Lumi). Trên server1_7943d656, plugin đảm nhiệm dẫn đường lộ trình tân thủ Tu Tiên qua 11 mốc trong tutien_onboarding.yml và cung cấp hệ thống tạo, quản lý, chia sẻ điểm dẫn đường cho người chơi qua Dialog.

## 2. Dùng Cho Việc Gì Trong Gameplay
TargetTracker đóng vai trò là la bàn GPS 3D và trợ lý dẫn đường tân thủ cho người chơi trong server Tu Tiên. Người chơi mới vào server được cột sáng và nhãn 3D (kèm robot Lumi nếu có resource pack) dẫn lần lượt từ khu vực spawn qua Cổng Tiên Môn sang bản đồ tu luyện Khu 1 và Khu 2, biết chính xác vị trí bãi quái, ổ boss, đài sen ngồi thiền, lò rèn và lôi đài độ kiếp mà không bị lạc trong map rộng. Ngoài ra, người chơi có thể tự tạo mốc tọa độ cá nhân, bật tắt hoặc chia sẻ vị trí cho đồng đội để hẹn nhau đi săn boss và hỗ trợ quá trình chơi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cọc tiêu mục tiêu và cột sáng xoay (target & beam): Cấu hình mặc định trong config.yml dùng kiểu text (scale 0.72), hiển thị tên điểm đến và khoảng cách (%distance%m), kèm cột sáng xoay (beam) cao 120 block, rộng 0.18, tốc độ xoay 1.4, vật liệu khối sea_lantern.
- HUD dẫn đường gắn đầu người chơi (head-mount): Luôn bám theo góc nhìn người chơi với target-direction: true, offscreen-indicator: true, lock-pitch: true (pitch-compensation-scale 0.42), invert-x: true, giới hạn khung hình screen-x-limit 0.35 và screen-y-limit 0.18, thu nhỏ khi lại gần trong phạm vi 10 block (near-scale min-multiplier 0.30). Hỗ trợ mũi tên chỉ 8 hướng (lên, xuống, trái, phải, 4 hướng chéo) với định dạng màu vàng %arrow% kể cả khi bị kẹp mép màn hình hoặc mục tiêu ở phía sau.
- Robot dẫn đường Lumi (guidance-robot): Bật (enabled: true) với text-scale 0.6, sử dụng vật phẩm custom waypoint_lumi_idle (item-id và verified-pack-item-id đều là waypoint_lumi_idle), áp dụng cho các điểm có tiền tố tutien_owned_ và tutien_step_, tự động chuyển về hiển thị chữ nếu người chơi thiếu resource pack (text-fallback-when-pack-missing: true).
- Hệ thống điểm cá nhân và phiên động (player-points & dynamic-tracking): Cho phép tạo tối đa 200 phiên dẫn đường động (max-sessions: 200), không giới hạn khoảng cách (max-range: -1), tối đa 2 dòng chữ (max-lines: 2), ngưỡng kích hoạt hoàn thành mặc định 5.5 block (trigger-distance: 5.5), tốc độ mờ dần 14 (fade-speed: 14), tự động dừng khi thoát game, chết hoặc đổi thế giới (stop-triggers: quit, death, world_change).
- Bản địa hóa và giao diện Dialog tiếng Việt: Toàn bộ thông báo chat và tiêu đề Dialog trong config.yml đã được Việt hóa theo chủ đề Tu Tiên (xưng hô Đạo hữu, người tạo mặc định Hệ thống Tu Tiên), hỗ trợ chia sẻ tọa độ có nút nhấn để đi theo.

## 4. Lệnh & Quyền Chính
- Lệnh trong config.yml: /targettracker reload (tải lại cấu hình TargetTracker), /targettracker create <ID> [bán kính] (tạo mốc dẫn lộ mới), và mẫu lệnh người chơi /%label% <nguoi_choi> <ID_diem> (không trích xuất được đầy đủ commands từ plugin.yml vì jar_descriptor báo lỗi unpack requires a buffer of 32 bytes).
- Lệnh Tu Tiên liên quan được nhắc trong actionbar của các mốc: /huongdan, /thiendinh, /dokiep batdau, /trangbi, /linhthu, /luathan.
- Quyền open: targettracker.player.open - Mở giao diện/thao tác dẫn lộ của người chơi.
- Quyền start: targettracker.player.start - Bật dẫn đường tới một điểm.
- Quyền share: targettracker.player.share - Chia sẻ tọa độ điểm dẫn đường cho người chơi khác.
- Quyền stop: để trống ("" - không yêu cầu quyền, mọi người chơi đều tắt được dẫn đường).
- Quyền list: targettracker.player.list - Xem danh sách các điểm đang dẫn đường.
- Quyền text-display: để trống ("" - cho phép dùng kiểu hiển thị chữ mặc định).
- Quyền block-display: targettracker.player.block - Dùng kiểu hiển thị khối (Block Display).
- Quyền item-display: targettracker.player.item - Dùng kiểu hiển thị vật phẩm (Item Display).
- Quyền beam: targettracker.player.beam - Bật cột sáng xoay tại điểm đích.
- Quyền custom-text: targettracker.player.custom.text - Tùy chỉnh nội dung chữ trên cọc tiêu.
- Quyền custom-block: targettracker.player.custom.block - Tùy chỉnh ID khối hiển thị.
- Quyền custom-item: targettracker.player.custom.item - Tùy chỉnh ID vật phẩm hiển thị.
- Quyền text-color: targettracker.player.text.color - Tùy chỉnh màu chữ hiển thị.
- Quyền text-format: targettracker.player.text.format - Tùy chỉnh định dạng chữ hiển thị.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm tích hợp Nexo: waypoint_lumi_idle (PAPER, tên Lumi, item_model solarskies:lumi/idle) dùng cho guidance-robot. Không có rương (crate), shop hay tỷ lệ rơi đồ (drop rate) trong cấu hình TargetTracker.
- Giao diện Dialog người chơi (config.yml mục message): Màn hình chính "Chọn thao tác dẫn lộ" gồm các nút "Tạo điểm dẫn lộ", "Tắt dẫn lộ", "Xem danh sách dẫn lộ". Màn hình nhập liệu "Nhập thông số điểm đến" gồm chọn kiểu hiển thị ("Chữ (Text)", "Khối (Block)", "Vật phẩm (Item)"), nhập tọa độ x,y,z, tên hiển thị, nội dung chữ trên cọc tiêu, ID khối (ví dụ sea_lantern), ID vật phẩm (ví dụ compass), khối cột sáng, và chia sẻ cho người chơi (cách nhau dấu phẩy). Màn hình danh sách "Các điểm đang dẫn lộ" và màn hình "Dừng dẫn lộ".
- Mốc 1 - tutien_step_portal (Cổng Tiên Môn Khu 1): show-in-list true, thế giới spawn, tọa độ 0.5, 61.0, -33.5, beam khối sea_lantern, âm thanh block.beacon.activate (1.0, 1.2), actionbar nhắc bước vào cổng để sang Khu 1.
- Mốc 2 - tutien_step_1 (Tiếp Dẫn Sứ Giả): show-in-list false, thế giới spawn, tọa độ -592.5, 168.0, -50.5, beam khối sea_lantern, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc gõ /huongdan để chọn Đạo.
- Mốc 3 - tutien_step_2 (Sân Tập Mộc Nhân): show-in-list false, thế giới spawn, tọa độ -592.5, 168.0, -50.5, beam khối sea_lantern, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc mở /huongdan chọn Vào Bãi Tập để đánh Mộc Nhân.
- Mốc 4 - tutien_step_3 (Đài Khiêu Chiến Nhập Môn): show-in-list false, thế giới spawn, tọa độ -592.5, 168.0, -50.5, beam khối gold_block, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc mở /huongdan chọn Đấu Thủ Lĩnh Nhập Môn.
- Mốc 5 - tutien_step_4 (Bãi Quái Khu 1): show-in-list true, thế giới tutien_zones, tọa độ 1135.5, 77.0, 1077.5, beam khối emerald_block, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc hạ 3 yêu thú để tích lũy Tu Vi.
- Mốc 6 - tutien_step_5 (Ổ Boss Khu 1): show-in-list true, thế giới tutien_zones, tọa độ 1088.5, 80.0, 1048.5, beam khối redstone_block, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc hạ gục Thủ Lĩnh Khu 1.
- Mốc 7 - tutien_step_6 (Đài Sen Khu 1 - Đài Sen Tụ Linh): show-in-list true, thế giới tutien_zones, tọa độ 1044.5, 76.0, 1128.5, beam khối diamond_block, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc gõ /thiendinh để tĩnh tọa tu luyện.
- Mốc 8 - tutien_step_7 (Lôi Đài Khu 1 - Lôi Đài Độ Kiếp): show-in-list true, thế giới tutien_zones, tọa độ 1117.5, 75.0, 1127.5, beam khối amethyst_block, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc đủ 100% Linh Khí gõ /dokiep batdau.
- Mốc 9 - tutien_step_8 (Lò Rèn Khu 2 - Trung Tâm Khu 2): show-in-list false, thế giới tutien_zones, tọa độ 2112.5, 73.0, 1096.5, beam khối emerald_block, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc gõ /trangbi để mở Lò Rèn cường hóa.
- Mốc 10 - tutien_step_9 (Khu 2 Linh Thú và Dị Hỏa): show-in-list false, thế giới tutien_zones, tọa độ 2112.5, 73.0, 1096.5, beam khối gold_block, âm thanh block.note_block.chime (1.0, 1.5), actionbar nhắc mở /linhthu hoặc /luathan để trang bị trợ chiến.
- Mốc 11 - tutien_step_10 (Lôi Đài Khu 2): show-in-list true, thế giới tutien_zones, tọa độ 2152.5, 75.0, 1137.5, beam khối beacon, âm thanh ui.toast.challenge_complete (1.0, 1.2), actionbar nhắc gõ /dokiep batdau để độ kiếp.
- Mốc mẫu trong points/example.yml (2 điểm): point1 (thế giới world, tọa độ 100, 100, 100, beam tnt[unstable=true], action chạy command say a, op say b, console say c, lightning, firework, start point2) và point2 (thế giới world, tọa độ 200, 100, 200, action command say b).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Nexo (plugins/Nexo/items/waypoint-lumi.yml): Định nghĩa vật phẩm waypoint_lumi_idle (vật liệu PAPER, tên Lumi, item_model solarskies:lumi/idle) cùng các trạng thái waypoint_lumi_blink, waypoint_lumi_happy, waypoint_lumi_look, waypoint_lumi_talk để làm model 3D cho robot dẫn đường guidance-robot trong TargetTracker.
- TuTienCore và hệ thống gameplay Tu Tiên: 11 mốc trong tutien_onboarding.yml dẫn trực tiếp qua hai thế giới spawn và tutien_zones, nhắc người chơi sử dụng các lệnh của hệ thống Tu Tiên gồm /huongdan, /thiendinh, /dokiep batdau, /trangbi, /linhthu, /luathan. Quy ước tiền tố tutien_step_ và tutien_owned_ được khai báo trong guidance-robot.point-prefixes.
- LeDatAxKoth (plugins/LeDatAxKoth/farm-zones/zones/example-undead-mine.yml): File cấu hình mẫu bãi quái có khai báo khối target-tracker (enabled: true, only-once: true, activation-radius: 80.0, trigger-distance: 5.0) cho thấy có cơ chế tích hợp GPS dẫn đường tới bãi farm quái.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro cao từ file mẫu points/example.yml chưa được xóa: File này vẫn tồn tại với chữ tiếng Trung, trỏ về thế giới world, point1 để show-in-list: true và chứa các action nguy hiểm như op: say b, console: say c, lightning, firework, và beam block tnt[unstable=true]. Cần xóa bỏ points/example.yml khỏi server production để tránh người chơi thấy hoặc kích hoạt nhầm.
- Trùng lặp tọa độ nhiều mốc trong points/tutien_onboarding.yml: Ba mốc tutien_step_1, tutien_step_2, tutien_step_3 đều trỏ về cùng tọa độ spawn,-592.5,168.0,-50.5. Hai mốc tutien_step_8 và tutien_step_9 đều trỏ về cùng tọa độ tutien_zones,2112.5,73.0,1096.5. Nếu các NPC hoặc khu vực chức năng này thực tế đặt ở vị trí khác nhau, cần cập nhật lại tọa độ riêng từng mốc thay vì dùng chung tọa độ trung tâm.
- Dư thừa khóa spinSpeed và spinspeed trong tutien_onboarding.yml: Tất cả 11 mốc đều khai báo cả hai dòng spinSpeed: 1.5 và spinspeed: 1.5 dưới target.beam, trong khi config.yml và example.yml chỉ dùng spinspeed. Nên xóa dòng spinSpeed bị trùng để cấu hình sạch và tránh hiểu nhầm khi bảo trì.
- Lỗi chính tả trong config.yml và ký tự đặc biệt: Dòng message.reload đang viết là '&aĐã tải lại cấu hình. dẫn lộ TargetTracker.' (dư dấu chấm giữa câu và chữ dẫn viết thường). Ngoài ra, một số chuỗi actionbar và point-share-message có dùng ký tự dấu gạch dài hoặc icon đặc biệt, cần đảm bảo font resource pack của Nexo hỗ trợ đầy đủ để không bị lỗi ô vuông với người chơi không cài pack.
- Tải packet và entity khi đông người chơi: head-mount cập nhật vị trí theo góc nhìn với interpolation-duration: 2, teleport-duration: 2, remount-interval: 20, kết hợp dynamic-tracking.max-sessions: 200 và max-range: -1. Cần theo dõi TPS và băng thông packet trên Purpur 1.21.11 khi nhiều người chơi cùng lúc bật dẫn đường hoặc cột sáng beam cao 120 block.
- Thiếu thông tin plugin.yml từ TargetTracker-2.0.jar và liên kết gọi lệnh TuTienCore: Do jar_descriptor gặp lỗi unpack requires a buffer of 32 bytes và trong config TuTienCore không thấy cấu hình gọi trực tiếp tên lệnh TargetTracker, cần kiểm tra lại bên trong file JAR nếu muốn xác minh toàn bộ alias lệnh và phụ thuộc (depend/softdepend).
