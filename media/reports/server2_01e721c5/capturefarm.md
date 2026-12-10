# Kênh Báo Cáo Plugin: CaptureFarm (server2_01e721c5)

- **Mã kênh (Unit ID)**: `capturefarm`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `CaptureFarm.jar`
- **Nhóm chức năng**: Kiểm soát địa bàn và buff farm theo khu vực (Capture / King of the Hill)
- **Trạng thái**: Đang hoạt động trên cấu hình 5 cứ điểm tại thế giới Dungeon (1 file config.yml, 1 file .db, 2 file backup ngày 2026-09-08); file JAR không đọc được descriptor nên chưa kiểm chứng được metadata và phiên bản.

## 1. Vai Trò & Tóm Tắt
CaptureFarm (CaptureFarm.jar, dung lượng 16,072,814 bytes) là plugin phụ trách cơ chế chiếm cứ điểm (capture point) gắn với các region WorldGuard tại thế giới Dungeon, lưu trạng thái vào file .db nội bộ và cấp buff phần trăm thưởng Linh Thạch (Vault), EXP cùng tỉ lệ rơi đồ cho người chơi đang giữ quyền sở hữu, đồng thời xuất placeholder cho hologram hiển thị trạng thái.

## 2. Dùng Cho Việc Gì Trong Gameplay
Tạo cơ chế tranh đoạt 5 cứ điểm tại các khu vực Boss Bí Cảnh trong thế giới Dungeon. Người chơi đứng trong vùng WorldGuard tương ứng suốt 30 giây mà không rời khỏi vùng và không bị chủ sở hữu hiện tại cản trở (capture-contested) sẽ giành quyền làm chủ cứ điểm đó trong 30 phút (1800 giây). Trong thời gian sở hữu, người chiếm nhận thêm +20% Linh Thạch (Vault), +30% EXP và +20% tỉ lệ rơi vật phẩm (không bị phạt drop) khi farm hoặc đánh boss, trong khi các người chơi khác vẫn có thể vào đánh boss bình thường như mô tả trên hologram.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình 5 khu vực chiếm đóng (farms) tại thế giới Dungeon trong plugins/CaptureFarm/config.yml, toàn bộ cùng sử dụng thời gian chiếm capture-seconds: 30 (30 giây), thời gian sở hữu ownership-seconds: 1800 (30 phút), buff vault-bonus-percent: 20.0, exp-bonus-percent: 30.0, drop-bonus-percent: 20.0 và drop-penalty-percent: 0.0.
- boss_bicanh_1 (hiển thị: Boss Bí Cảnh 1): liên kết region cudiem_bicanh1, legacy-ids: map1_randoc, tọa độ hologram trong config tại Dungeon (x: 13.803, y: 72.318, z: 153.354).
- boss_bicanh_2 (hiển thị: Boss Bí Cảnh 2): liên kết region cudiem_bicanh2, legacy-ids: mine_2, tọa độ hologram trong config tại Dungeon (x: 214.486, y: 95.067, z: -1064.663).
- boss_bicanh_3 (hiển thị: Boss Bí Cảnh 3): liên kết region cudiem_bicanh3, legacy-ids: mine_3, tọa độ hologram trong config tại Dungeon (x: -1175.836, y: 105.556, z: -318.184).
- boss_bicanh_4 (hiển thị: Boss Bí Cảnh 4): liên kết region cudiem_bicanh4, legacy-ids: mine_4, tọa độ hologram trong config tại Dungeon (x: 4080.5, y: 71.7, z: 4108.5).
- boss_bicanh_5 (hiển thị: Boss Bí Cảnh 5): liên kết region cudiem_bicanh5, legacy-ids: mine_5, tọa độ hologram trong config tại Dungeon (x: 4997.5, y: 77.7, z: 4890.5).
- Hologram tích hợp sẵn cho từng cứ điểm (hologram.enabled: true): billboard VERTICAL, shadow: true, see-through: false, unowned-owner: <red>Chưa có người chiếm</red>, hiển thị 6 dòng định dạng MiniMessage dùng biến %farm_name%, %owner%, %remaining%, %vault_bonus%, %exp_bonus% cùng font tùy chỉnh font:tt_gui:icons và font:nexo:default.
- Hệ thống thông báo tiếng Việt (messages) định dạng MiniMessage: capture-started, capture-progress (%percent%%), capture-complete (%duration%), capture-abandoned, capture-contested, ownership-expired, vault-bonus (hiển thị Linh Thạch) và exp-bonus (hiển thị EXP).
- Nhóm placeholders mặc định: unowned-owner (Chưa có người chiếm), unowned-remaining (--), unowned-status (Chưa có người chiếm), owned-status (Đang bị chiếm).
- Hiệu ứng khi chiếm xong (capture-effects.complete.enabled: true): hiển thị Title <gold><bold>BẠN ĐÃ CHIẾM %farm%!</bold></gold> và Subtitle +%vault_bonus%% Linh Thạch | +%exp_bonus%% EXP (fade-in-ticks: 5, stay-ticks: 50, fade-out-ticks: 10), kèm âm thanh UI_TOAST_CHALLENGE_COMPLETE (volume: 1.0, pitch: 1.1).
- Dữ liệu lưu trữ trong thư mục plugins/CaptureFarm gồm 1 file cơ sở dữ liệu .db, 1 file config.yml (6,761 bytes) và 2 file sao lưu (.backup-capture30-20260908t081417z và .backup-no-drop-penalty-20260908t084528z) phản ánh các lần chỉnh sửa gần nhất vào ngày 2026-09-08.

## 4. Lệnh & Quyền Chính
- Không trích xuất được plugin.yml hoặc paper-plugin.yml từ CaptureFarm.jar do lỗi đọc zip header (unpack requires a buffer of 32 bytes), nên chưa xác định được danh sách lệnh và permission node khai báo bên trong JAR.
- Trong snapshot của LuckPerms và DeluxeMenus không ghi nhận lệnh hay permission node nào gắn với CaptureFarm.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có cấu hình menu GUI, rương (crate), shop hay vật phẩm tùy chỉnh nào trong plugins/CaptureFarm/config.yml. Phần thưởng chỉ là buff cộng phần trăm (+20.0% Linh Thạch, +30.0% EXP, +20.0% tỉ lệ drop, 0.0% drop penalty) kèm Title, âm thanh UI_TOAST_CHALLENGE_COMPLETE và hologram trạng thái.

## 6. Liên Kết Hệ Sinh Thái Plugin
- WorldGuard (plugins/WorldGuard/worlds/Dungeon/regions.yml): plugin dựa vào 5 region cuboid là cudiem_bicanh1, cudiem_bicanh2, cudiem_bicanh3, cudiem_bicanh4, cudiem_bicanh5 ở thế giới Dungeon để xác định phạm vi đứng chiếm; trong file regions.yml còn tồn tại region map1_randoc (trùng legacy-ids của boss_bicanh_1) và cudiem_bicanh6.
- Vault (kinh tế Linh Thạch): cộng thưởng thêm 20.0% giá trị tiền tệ Linh Thạch qua thông báo vault-bonus khi chủ sở hữu đánh boss hoặc farm trong khu vực.
- FancyHolograms và PlaceholderAPI (plugins/FancyHolograms/holograms.yml): khai báo 5 hologram TEXT riêng là CaptureFarm_BossBiCanh1 đến CaptureFarm_BossBiCanh5 (scale 3.0, visibility_distance: 100, update_text_interval: 20), gọi các placeholder %capturefarm_boss_bicanh_<1-5>_farm_name%, %capturefarm_boss_bicanh_<1-5>_owner%, %capturefarm_boss_bicanh_<1-5>_remaining%, %capturefarm_boss_bicanh_<1-5>_vault_bonus% và %capturefarm_boss_bicanh_<1-5>_exp_bonus%.
- Nexo và resource pack tt_gui: các dòng hologram sử dụng thẻ <font:tt_gui:icons> và <font:nexo:default> để hiển thị biểu tượng giao diện và biểu tượng Linh Thạch.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không đọc được metadata của CaptureFarm.jar: lỗi unpack requires a buffer of 32 bytes khiến toàn bộ tên plugin, phiên bản, main class, tác giả, depend/softdepend, lệnh và permission không đọc được tự động (kích thước JAR lên tới 16.07 MB bất thường với một plugin cấu hình đơn giản, có thể do shade thư viện lớn hoặc đóng gói tùy chỉnh). Cần kiểm tra log khởi động server thực tế để xác nhận nguồn gốc và lệnh quản trị.
- Vùng WorldGuard cudiem_bicanh1 đến cudiem_bicanh5 có chiều cao trục Y quá mỏng: cudiem_bicanh2 (y: 81..81), cudiem_bicanh3 (y: 84..84), cudiem_bicanh4 (y: 64..64) và cudiem_bicanh5 (y: 68..68) chỉ cao đúng 1 block, còn cudiem_bicanh1 (y: 57..58) chỉ cao 2 block. Người chơi nhảy lên, bị hất tung bởi boss hoặc bước lên slab/bậc cao hơn 1 block khi đang đếm 30 giây có thể bị tính là rời khỏi vùng và hủy quá trình chiếm (capture-abandoned). Cần nới rộng trục Y của cả 5 region này thêm ít nhất 5 đến 10 block.
- Nguy cơ trùng lặp và lệch vị trí hologram giữa CaptureFarm và FancyHolograms: tất cả 5 farm trong CaptureFarm/config.yml đều bật hologram.enabled: true nhưng đặt ở tọa độ lệch với cứ điểm (ví dụ boss_bicanh_1 đặt tại x: 13.803, y: 72.318, z: 153.354, nằm ngoài vùng cudiem_bicanh1 có z từ 182 đến 208), trong khi FancyHolograms/holograms.yml lại khai báo thêm 5 hologram CaptureFarm_BossBiCanh1..5 tại tọa độ chính giữa cứ điểm (ví dụ x: 10.397, y: 63.494, z: 195.359). Nếu cả hai đều hiển thị cùng lúc sẽ gây chồng chéo hoặc dư thừa hologram; nên tắt hologram nội bộ nếu đã dùng FancyHolograms hoặc đồng bộ về một nguồn duy nhất.
- Thiếu cấu hình cho cudiem_bicanh6 và còn sót dữ liệu cũ: WorldGuard/worlds/Dungeon/regions.yml có region cudiem_bicanh6 (x: 5942..5960, y: 60..66, z: 5993..6011) nhưng CaptureFarm/config.yml mới cấu hình tới boss_bicanh_5. Ngoài ra, trong config vẫn còn legacy-ids (map1_randoc, mine_2 đến mine_5) và thư mục plugin còn 2 file backup cũ chưa dọn.
- Thiếu cân bằng phần thưởng giữa các tầng Bí Cảnh: cả 5 khu vực từ Boss Bí Cảnh 1 đến Boss Bí Cảnh 5 đều có chỉ số buff giống hệt nhau (+20% Linh Thạch, +30% EXP, +20% Drop, 30 giây chiếm, 1800 giây giữ), chưa tạo khác biệt cho các khu vực bí cảnh cấp cao hơn.
- Hỗ trợ song ngữ/tùy biến: toàn bộ văn bản trong config.yml đều đã Việt hóa sạch sẽ bằng MiniMessage, tuy nhiên do phụ thuộc icon font từ tt_gui và nexo, cần đảm bảo resource pack tải đầy đủ nếu không sẽ hiện ký tự ô vuông trên hologram.
