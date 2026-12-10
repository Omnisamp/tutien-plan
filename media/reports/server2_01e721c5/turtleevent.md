# Kênh Báo Cáo Plugin: TurtleEvent (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtleevent`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleEvent.jar`
- **Nhóm chức năng**: Sự kiện PvP/PvE theo lượt và Hệ thống Động Phủ Tu Tiên
- **Trạng thái**: Cảnh báo cao: sự kiện chưa setup tọa độ thực tế, Bang Chiến đang bật lịch tự động nhưng thiếu spawn và capture-point, TurtleEvent.jar lỗi đọc descriptor, module Động Phủ đang tắt.

## 1. Vai Trò & Tóm Tắt
TurtleEvent đóng vai trò plugin sự kiện PvP đấu trường và quản lý hệ thống Động Phủ (hiện đang tắt) trên server2_01e721c5. Hiện tại cả 4 sự kiện PvP đều đang bật nhưng chưa hoàn tất cấu hình tọa độ thực địa, trong đó Bang Chiến đang chạy lịch tự động hằng ngày dù thiếu spawn và tâm chiếm giữ.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleEvent là plugin tổ chức các hoạt động PvP cạnh tranh theo đợt (Bang Chiến, Công Thành, Lôi Đài, Sinh Tồn) nhằm tạo sân chơi giao tranh đội nhóm và cá nhân cho máy chủ TuTien Skyblock, đồng thời chứa module Động Phủ (đảo tu luyện riêng có đột kích cướp linh khí, trận pháp phòng thủ offline, hộ vệ và hoạt động PvE) nhưng module Động Phủ hiện đang tắt để hoàn thiện.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Vòng đời sự kiện 5 giai đoạn (tick mỗi 20 ticks): IDLE, PREPARATION, RUNNING, ENDING, CLOSED, có Bossbar hiển thị giai đoạn và thời gian còn lại.
- Sự kiện Bang Chiến (events/bang-chien.yml, handler bang-chien, enabled true): chiếm cứ King of the Hill theo đội, lịch tự mở DAILY lúc 14:00, 16:00, 18:00, 20:00. Thời gian chuẩn bị 120s (nhốt trong lồng barrier 5x5x5), thi đấu tối đa 600s, kết thúc 60s. Chế độ đội PICK, tối đa 5 người/đội, tối thiểu 2 người, mục tiêu 25 điểm (1 điểm/giây đứng trong bán kính 5.0 ô, tính điểm chia sẻ). Hook TuTienClass đang tắt (class-limit.enabled false).
- Sự kiện Công Thành (events/cong-thanh.yml, handler siege, enabled true): chia ngẫu nhiên 50/50 hai phe Công và Thủ theo mode SOLO (lẻ thì phe Thủ nhiều hơn 1 người), lịch MANUAL. Thời gian chuẩn bị 120s, thi đấu 600s, kết thúc 30s, tối thiểu 2 người. Phe Công thắng nếu giữ tâm bán kính 6.0 ô đủ 30 giây không có phe Thủ hoặc tiêu diệt hết phe Thủ, phe Thủ thắng nếu cầm cự hết 600s hoặc xóa sổ phe Công.
- Sự kiện Lôi Đài Tỉ Thí (events/loi-dai.yml, handler bracket, enabled true): giải đấu loại trực tiếp (single-elimination) đấu tuần tự từng cặp, lịch MANUAL. Thời gian chuẩn bị 120s, tổng thời gian giải 1200s, kết thúc 30s. Mode PICK với max-size 1 (1v1, có thể đổi thành 3 cho 3v3), tối đa 8 đội (team-slots: 8), tối thiểu 2 người. Mỗi trận tối đa 120s (hết giờ đội còn nhiều người sống hơn đi tiếp), nghỉ giữa 2 trận 5s.
- Sự kiện Sinh Tồn (events/sinh-ton.yml, handler survival, enabled true): Battle Royale solo, lịch MANUAL, chuẩn bị 120s, thi đấu 600s, kết thúc 30s, tối thiểu 2 người. WorldBorder co dần từ đường kính 200.0 ô về 16.0 ô trong 600s, sát thương ngoài bo 1.0 mỗi 0.5s với khoảng đệm 1.0 ô.
- Hệ thống Động Phủ (dong-phu.yml, dong-phu-ui.yml, hiện đang tắt enabled false): chạy ở world dongphu, múi giờ Asia/Bangkok, thông báo hiện tại là Động Phủ đang hoàn thiện, chưa mở trên máy chủ này. Bao gồm Đột kích (cảnh báo 30s, trận 300s, chiếm 30s, khung giờ 4h, chênh lệch cảnh giới subrealm-distance 1, phí 100 linh khí, tối đa 3 lượt/ngày), Bảo hộ tân thủ 72h, nghỉ sau bị đánh 90 phút, Khiên bảo hộ offline (attack-mode REDUCE, 4 gói: quick 20/2h/cd 4h, short 100/24h/cd 96h, medium 150/48h/cd 168h, long 500/168h/cd 840h), Hoạt động ủy thác 180s, thăm mạch 900s, tuần phủ 600s (hạn mức chủ động 800 linh khí/ngày), trận pháp phòng thủ tối đa 2 trận pháp cùng lúc, bỏ qua xây dựng 2/phút, định vị tầm 1024 ô.

## 4. Lệnh & Quyền Chính
- Lệnh người chơi: /event (mở menu danh sách sự kiện), /event join <id> (tham gia sự kiện), /event leave (rời sự kiện), /event list (xem danh sách và trạng thái sự kiện).
- Lệnh quản trị (quyền turtleevent.admin): /event start <id>, /event stop <id>, /event reload, /event setspawn <id> <số>, /event setcenter <id>, /event spawns <id> [clear].
- Quyền tham gia từng sự kiện (join-permission): hiện đang để trống ở cả 4 file sự kiện (bang-chien, cong-thanh, loi-dai, sinh-ton), nghĩa là mọi người chơi đều được vào.
- Lưu ý descriptor JAR: không đọc được danh sách lệnh và quyền khai báo trong plugin.yml của TurtleEvent.jar do lỗi giải nén header (unpack requires a buffer of 32 bytes), danh sách trên được ghi nhận từ file config.yml và messages.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu sự kiện (/event): tiêu đề Danh Sách Sự Kiện, hiển thị thông tin người chơi (tên, nghề, bang hội, trạng thái tham gia) và 4 sự kiện với icon DIAMOND_SWORD (Bang Chiến), REINFORCED_DEEPSLATE (Công Thành), NETHERITE_SWORD (Lôi Đài Tỉ Thí), TOTEM_OF_UNDYING (Sinh Tồn). Chế độ PICK có thêm menu Chọn Đội Tham Gia. Không có cấu hình rương (crate) hay bảng phần thưởng (rewards/loot) trong các file YAML của TurtleEvent.
- Menu Động Phủ (dong-phu-ui.yml): gồm các nút tạo/tổng quan/về nhà (nexo:tiendao_icon), hoạt động (nexo:directory_icon), đột kích (nexo:icon_teleport_strike), phòng thủ/trận pháp (nexo:icon_mana_barrier), hộ vệ và trạng thái sở hữu (nexo:icon_guardian_aegis_guard), nâng cấp/linh khí/xây dựng (nexo:gem_5, nexo:gem_1), cài đặt/định vị (nexo:menu_settings), khóa (nexo:menu_lock_closed), chuyển trang (nexo:previous_page_icon, nexo:next_page_icon), cùng các nút khiên bảo hộ (shield-entry, shield-status, shield-quick, shield-short, shield-medium, shield-long, shield-remove).
- Cửa hàng Động Phủ (dong-phu.yml, tiền tệ PLAYERPOINTS): charm-price 29 (nexo:gem_1), steward-price 199 (nexo:icon_guardian_aegis_guard), jade-skin-price 299 (nexo:gem_5), thunder-skin-price 499 (nexo:icon_teleport_strike), booster-price 299 (nexo:gem_1), architect-price 499 (nexo:gem_5), tracker-price 199 (nexo:menu_settings), storage-plus-price 299 (nexo:gem_5).
- Vật phẩm nhặt trong Động Phủ (pickups): AMETHYST_SHARD, số lượng 10 mỗi lần, hồi sau 60s, giới hạn 200/ngày, bán kính nhặt 1.25 ô.
- Quái tuần phủ trong Động Phủ (patrol-mobs): tốc độ di chuyển 3.8, hồi chiêu kỹ năng 4s, thời gian gồng chiêu 0.65s, sát thương kỹ năng 12%, sát thương cận chiến 5%, hồi chiêu cận chiến 2s, tầm đánh xa 20 ô, tốc độ đạn 14.

## 6. Liên Kết Hệ Sinh Thái Plugin
- WorldGuard: events/bang-chien.yml khai báo region id bangchien_arena tại world world để xử lý stranded guard đưa người chơi bị kẹt ra ngoài khi login lại lúc sự kiện đã kết thúc.
- Hệ thống Tu Tiên (TuTienClass và cảnh giới/bang hội): bang-chien.yml có cấu hình class-limit hook vào TuTienClass (hiện tắt); messages.yml dùng placeholder {class} và {guild}; dong-phu.yml và dong-phu-ui.yml gắn kết cảnh giới (subrealm-distance), linh khí, mạch linh khí, trận pháp và glyph tt_gui_click.
- Nexo: dong-phu-ui.yml sử dụng item-model nexo:* cho toàn bộ nút giao diện Động Phủ và thẻ glyph <glyph:tt_gui_click> định dạng MiniMessage.
- PlayerPoints: dong-phu.yml sử dụng shop.currency là PLAYERPOINTS cho cửa hàng Động Phủ.
- Bukkit WorldBorder API: events/sinh-ton.yml lưu và thay đổi trực tiếp WorldBorder của world chứa arena-spawn trong suốt giai đoạn RUNNING, sau đó khôi phục khi đóng sự kiện.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi file JAR trên snapshot: TurtleEvent.jar (499705 bytes) báo lỗi unpack requires a buffer of 32 bytes khi đọc descriptor, không trích xuất được plugin.yml, phiên bản, tác giả hay depend. Cần kiểm tra lại file JAR gốc trên máy chủ để xác nhận không bị hỏng hoặc cắt file.
- Sự kiện chưa setup xong nhưng vẫn bật (enabled: true): cả bang-chien.yml, cong-thanh.yml, loi-dai.yml đều đang để team-spawns rỗng ([]), bang-chien.yml và cong-thanh.yml có capture-point.enabled: false và location rỗng, toàn bộ 4 file sự kiện vẫn giữ tọa độ mặc định ở world (waiting-room world,0.5,100,0.5, return world,0.5,64,0.5).
- Rủi ro lịch tự động của Bang Chiến: bang-chien.yml đang đặt lịch DAILY lúc 14:00, 16:00, 18:00, 20:00 trong khi team-spawns rỗng và capture-point chưa bật. Người chơi mở /event chọn Bang Chiến sẽ gặp lỗi chưa thiết lập vị trí đội hoặc bị dịch chuyển sai sang tọa độ mặc định ở world.
- Rủi ro WorldBorder ở Sinh Tồn: sinh-ton.yml đặt arena-spawn ở world,0.5,80,0.5. Nếu admin chạy /event start sinh-ton mà chưa chuyển sang world đấu trường riêng, WorldBorder của world chính sẽ bị thu hẹp về 200 -> 16 ô trong 10 phút, gây sát thương ngoài bo cho người chơi khác trong cùng world.
- Không có cấu hình phần thưởng sự kiện trong YAML: cả 4 file trong thư mục events/ và config.yml không có mục rewards, items hay lệnh thưởng khi thắng. Nếu phần thưởng được hardcode trong JAR thì không thể kiểm soát hoặc tùy chỉnh qua config.
- Động Phủ phụ thuộc Nexo và thiếu khai báo tiền tệ cho khiên/skip: dong-phu.yml đang tắt (enabled: false), nếu bật lên cần đảm bảo world dongphu tồn tại, các model nexo:* và glyph tt_gui_click đã có trong Nexo, đồng thời làm rõ loại tiền tệ của 4 gói offline-shield.packs (giá 20, 100, 150, 500) và construction.skip-cost-per-minute (2).
- Cờ debug: false trong config.yml hiện chưa được plugin sử dụng theo ghi chú chính thức trong file.
