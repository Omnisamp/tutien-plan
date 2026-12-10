# Kênh Báo Cáo Plugin: Matrix (server2_01e721c5)

- **Mã kênh (Unit ID)**: `matrix`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `Matrix_7.24.5.jar`
- **Nhóm chức năng**: Bảo mật và Chống gian lận (Anti-Cheat)
- **Trạng thái**: Đang hoạt động trên server với 12 nhóm kiểm tra được bật và 4 nhóm đang tắt. File JAR Matrix_7.24.5.jar không đọc được descriptor tự động do lỗi giải nén header (unpack requires a buffer of 32 bytes), còn thư mục plugins/Matrix chỉ có 3 file cấu hình config.yml, checks.yml, language.yml với ngôn ngữ tiếng Anh mặc định.

## 1. Vai Trò & Tóm Tắt
Plugin anti-cheat thương mại Matrix phiên bản 7.24.5 (file JAR 13.26 MB) chuyên trách phát hiện và ngăn chặn gian lận chiến đấu, di chuyển, tương tác vật phẩm và spam chat trên server Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
Matrix đóng vai trò hệ thống phòng thủ chống gian lận trung tâm cho toàn bộ server TuTien Skyblock. Trong gameplay thực tế, plugin giám sát hành vi chiến đấu PvP và PvE (KillAura, Aimbot, Reach, HitBox, Critical bất thường, chống đẩy lùi Velocity), kiểm soát di chuyển trên đảo và khu vực công cộng (Speed, NoSlow, NoFall, InventoryMove, Jesus đi trên nước, Scaffold bắt cầu nhanh, ElytraFlight, VehicleSpeed và cấm cưỡi Lạc đà LLAMA), chặn thao tác vật phẩm quá tốc độ (ăn uống, hồi máu, bắn cung, ném thuốc, tự động thay Totem) và hạn chế spam chat. Mục tiêu là giữ công bằng khi người chơi săn boss, tranh top đảo hoặc giao tranh mà không cản trở quyền bay Skyblock.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Hệ thống chung (config.yml): Tắt kiểm tra cập nhật tự động (check_update: false), làm mới cache quyền mỗi 60 giây (mặc định 15 giây), bật hỗ trợ GeyserMC qua BungeeCord (bungee_geysermc_support: true), tắt sét đánh khi kick (kick_strike_lightning: false), tắt gửi cảnh báo qua Discord Webhook (discord_webhook.enable: false), tắt ghi log vi phạm ra file (log_file: false, delete_time: 30 ngày), tắt ẩn máu người chơi (anti-health-indicator: false), tắt khóa đăng nhập lại sau kick (relog_time: -1), tắt làm nhiễu ping (ping-obfuscation: false).
- Bảo vệ chống lag server (tps_protection): Đang bật (enable: true), tự động tạm ngừng một số bộ kiểm tra khi TPS xuống dưới 17.0 hoặc server bị treo quá 1000 ms (lag_threshold: 1000) để giảm báo nhầm.
- Tùy chỉnh trọng số VL (custom_vl_weight): Cấu hình riêng 18 thành phần gồm move.noslow:50, move.stf:25, move.web:25, ka.consume:20, ely.ace:10, ka.abt.snp:10, blk.nuker:5, delay.inv:5, blk.delay:3, block.fastplace:3, ely.re:3, hb.reach:2, interact.attack:2, ka.critical.hop:2, ka.flaw.b:2, move.vert:1, move.hor:1 và đặt bp.timer:0 để không cộng VL cho timer packet.
- KillAura (bật): Bật đủ 5 loại flaw (type_a VL 3, type_b/c/d VL 10, type_e VL 5), 2 loại rotation (type_a/b VL 2), aimbot (vl_weight: 7, cancel_hit: true, bật đủ 6 bộ lọc sync, shake, snap, sensitivity, acceleration, bad_rotation), critical (vl_weight: 5, cancel_attack: true), strafe (vl_weight: 3, cancel_move: true), combine aimbot_with_reach (trong 5000 ms nếu dính ka.abt.magic và 2 lần hb.reach cộng thêm 5 VL). Module NPC kiểm tra KillAura bật (vl_weight: 5, async: true, real_entity_id: true, spawn_on_attack_player: true, only_command_trigger: true, visible: true). Giảm 5 VL mỗi 15 giây. Ngưỡng lệnh: VL 11 gọi NPC 100 ticks, VL 22 và 39 báo staff, VL 50 trễ 5 ticks rồi kick.
- HitBox và Reach (bật): max_reach: 3.15, trace_back_length: 8 ticks, strict_mode: true, raycast: false, cancel_way: cancel (hủy đòn đánh khi đạt cancel_vl: 6). Bật dynamic_vl (expander: 10, min_vl: 3, max_vl: 8), giới hạn max_burst_vl: 15 trong 5 giây. Giảm 5 VL mỗi 15 giây. Ngưỡng lệnh: VL 11 và 17 báo staff, VL 14 gọi NPC 120 ticks, VL 27 kick với lý do Reach/HitBox Hacks.
- Move (bật): Bật check_noslow, check_nofall, check_inventory_move, apply_damage: true, allow_setback_to_void: true, allow_bpe_bridge: false, tắt check_flying_players: false để không cản trở người chơi có quyền bay. Kéo người chơi về vị trí cũ ở cancel_vl: 46, giảm 45 VL mỗi 10 giây. Ngưỡng lệnh: VL 72 và 117 báo staff, VL 416 kick.
- BadPackets (bật): Bật check_air_place: true để chặn đặt block trên không, cancel_vl: 3, giảm 25 VL mỗi 15 giây. Ngưỡng lệnh: VL 100 và 150 báo staff, VL 240 kick.
- Delay (bật): Bật cancel_action: true với 7 loại hành động nhanh: check_healing (1), check_using_items (1), check_using_bow (1), check_auto_splash (2), check_inventory_action (1), check_auto_totem (1), check_fast_throw (1). Giảm 2 VL mỗi 15 giây. Ngưỡng lệnh khá gắt: VL 3 và 5 báo staff, VL 10 kick ngay.
- Scaffold (bật): cancel_vl: 20, bật 4 module gồm place (vl_weight: 5, check_jump: true), delay (vl_weight: 4, cancel_place: true, min_delay: 4, min_delay_diagonal: 2), right_cps (vl_weight: 4, max_cps: 38), tower (vl_weight: 2). Giảm 6 VL mỗi 15 giây. Ngưỡng lệnh: VL 13 và 20 báo staff, VL 32 kick.
- Jesus (bật): Chặn đi trên nước hoặc bơi bất thường, cancel_vl: 20, ignore_swim_pose: false, giảm 10 VL mỗi 10 giây. Ngưỡng lệnh: VL 26 và 52 báo staff, VL 65 kick.
- Velocity (bật): Chặn chống đẩy lùi (anti-knockback), wait_time: 20 ticks, ignore_lag: true, gồm respond (5), analyser (3), vertical (1). Giảm 3 VL mỗi 15 giây. Ngưỡng lệnh: VL 11 và 17 báo staff, VL 22 kick.
- Chat (bật): Chặn spam chat với khoảng cách tối thiểu 3 giây mỗi tin nhắn, cancel_vl: 3, giảm 5 VL mỗi 30 giây. Ngưỡng lệnh: VL 4 báo staff, VL 10 kick.
- AutoBot (bật): Phát hiện bot tự động như Baritone (ghi chú trong config chỉ chạy cho bản Premium). Giảm 2 VL mỗi 15 giây. Ngưỡng lệnh: VL 5, 10 và 15 chỉ gửi notify cho staff, không kick tự động ở VL 15 để tương thích với mod hỗ trợ đặt block.
- Elytra (bật): force_setback: true, setback_vl: 7, tự động tháo hoặc ngừng lượn ở unequip_vl: 26, giảm 7 VL mỗi 15 giây. Ngưỡng lệnh: VL 13 và 26 báo staff, VL 52 kick.
- Vehicle (bật): Cấm cưỡi thực thể loại LLAMA (deny_entity_types_as_vehicle), bật kiểm tra tốc độ xe hoặc thú cưỡi (setback_vl: 3) và bay bằng thuyền hoặc thú cưỡi (setback_vl: 6, ép xuống xe ở leave_vehicle: 13). Giảm 5 VL mỗi 15 giây. Ngưỡng lệnh: VL 7 và 13 báo staff, VL 23 kick.
- Các module đang TẮT (4 nhóm): click (mặc định max_cps: 15), block (fastbreak, fastplace max 12 block/giây, noswing, abort), interact (mode v1), phase (freeze_time: 400 ms). Ngoài ra language.yml vẫn giữ 100 phần trăm tiếng Anh mặc định, bật kick-broadcast: true công khai toàn server và để trống global_placeholder cũng như component_alias.

## 4. Lệnh & Quyền Chính
- /matrix gui: Mở bảng điều khiển quản trị Control Panel (khai báo trong language.yml mục gui.main).
- /matrix violations: Mở giao diện GUI xem danh sách vi phạm của người chơi.
- /matrix verbose: Bật hoặc tắt thông báo chi tiết từng lần bắt lỗi cho nhân sự.
- /matrix notify: Gửi cảnh báo vi phạm đến toàn bộ nhân sự đang online, được gọi tự động trong checks.yml.
- /matrix toggle-notify: Bật hoặc tắt chế độ nhận thông báo notify cá nhân.
- /matrix npc <player> <ticks>: Triệu hồi NPC giả sau lưng người chơi để kiểm tra KillAura, đang được gọi tự động ở mức VL 11 của KillAura (100 ticks) và VL 14 của HitBox (120 ticks).
- /matrix kick <player> <reason>: Kick người chơi vi phạm, kết hợp lệnh trễ matrix delay 5 matrix kick trong module KillAura.
- /matrix msg <player> <message>: Gửi tin nhắn cảnh báo trực tiếp tới người chơi.
- /matrix ping: Kiểm tra độ trễ kết nối của người chơi.
- /matrix cps: Theo dõi chỉ số tốc độ bấm chuột CPS của người chơi theo giây.
- /matrix reload: Tải lại cấu hình plugin.
- /matrix lang: Chuyển đổi ngôn ngữ hiển thị của plugin.
- Quyền matrix.bypass: Không nằm trong file cấu hình của Matrix nhưng được tham chiếu trong plugins/LeDatClone-Backend/config/integrations.yml mục external-awareness để miễn trừ check cho tài khoản hoặc thực thể hệ thống. Ngoài ra disable_bypass_permission trong config.yml đang để false nên người chơi có OP hoặc quyền bypass vẫn được bỏ qua kiểm tra.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu quản trị Matrix Control Panel (/matrix gui, khai báo trong language.yml mục gui.main): gồm 8 nút chức năng gồm Toggle Checks (mở menu bật/tắt từng check), Show Violations (mở giao diện xem vi phạm), Toggle Verbose (bật/tắt thông báo chi tiết), Reload Matrix (tải lại plugin), Server Status (xem TPS server), Support Links, Premium User và Close GUI.
- Giao diện Violations GUI (/matrix violations): Hiển thị danh sách người chơi có mức vi phạm VL tích lũy để staff kiểm tra và xử lý.
- Vật phẩm, rương, shop, thế giới và quái: Plugin anti-cheat không định nghĩa vật phẩm, rương quay hay cửa hàng riêng. Riêng module vehicle trong checks.yml có cấu hình danh sách chặn thực thể cưỡi cụ thể là LLAMA (deny_entity_types_as_vehicle). Không có tên thế giới hay shop nào được khai báo trong 3 file cấu hình của Matrix.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Geyser-Spigot và floodgate: Server có cài đặt Geyser-Spigot và floodgate trên backend Purpur, đồng thời spigot.yml bật bungeecord: true. Trong config.yml của Matrix đang bật bungee_geysermc_support: true. Cần xác minh GeyserMC thực tế chạy ở tầng BungeeCord hay tầng Spigot, vì tài liệu trong config.yml cảnh báo rõ không được bật tùy chọn này nếu GeyserMC không cài trên BungeeCord.
- TurtleAC: Server chạy song song Matrix và TurtleAC (chuyên bắt packet nuker và legit-pattern đào block). Việc Matrix tắt module block (enable: false) giúp tránh trùng lặp kiểm tra đào và đặt block với TurtleAC.
- LeDatClone-Backend: Trong file plugins/LeDatClone-Backend/config/integrations.yml mục external-awareness, plugin này chủ động gán quyền matrix.bypass cho các đối tượng hoặc trạng thái tương thích của hệ thống.
- Hệ sinh thái TuTien Skyblock (SuperiorSkyblock2, TuTienPhiKiem, MMOCore, MMOItems, MythicMobs): Tùy chọn move.check_flying_players: false cho phép người chơi sử dụng tính năng bay của Skyblock hoặc TuTienPhiKiem mà không bị Matrix giật về. Tuy nhiên các kỹ năng lướt nhanh, tăng tốc, gây knockback đặc biệt từ MMOItems hoặc MythicMobs vẫn có nguy cơ chạm ngưỡng move, hitbox hoặc velocity.
- AntiSpam, ExploitFixer, LPX và AxiomPaper: Matrix bật module chat (3 giây/tin nhắn, kick ở VL 10) song song với AntiSpam, và bật badpackets.check_air_place: true trong khi server có AxiomPaper và cấu hình autobot đã bỏ lệnh kick để tương thích mod đặt block.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chưa nhập access_token trong config.yml: Dòng access_token vẫn đang bị comment ẩn, trong khi checks.yml ghi chú rõ module autobot chỉ hoạt động với Premium Users. Cần xác minh giấy phép sử dụng và điền token nếu muốn kích hoạt đầy đủ tính năng bản quyền, tuyệt đối không chia sẻ token ra ngoài.
- Rủi ro cấu hình bungee_geysermc_support: true: Backend có thư mục Geyser-Spigot và floodgate. Nếu server đang chạy Geyser ở chế độ Spigot thay vì BungeeCord, việc bật bungee_geysermc_support: true trái với khuyến cáo của nhà phát triển có thể làm sai lệch nhận diện người chơi Bedrock hoặc gây lỗi giám sát Bedrock.
- Ngưỡng kick của module delay quá gắt (VL 10): Trong checks.yml, mỗi lần ăn nhanh, hồi máu, dùng vật phẩm, bắn cung hoặc đổi totem chỉ cộng 1 đến 2 VL nhưng chỉ cần đạt 10 VL là bị kick ngay. Khi người chơi PVP hoặc dùng kỹ năng, vật phẩm có tốc độ cao trong TuTien/MMOItems, cộng thêm độ trễ mạng, ngưỡng này dễ dẫn đến kick nhầm.
- Mất dấu vết khi sự cố xảy ra do log_file: false và discord_webhook.enable: false: Server bật kick-broadcast: true nhưng lại tắt hoàn toàn việc ghi log ra file và không đẩy cảnh báo về Discord. Khi người chơi bị kick nhầm, quản trị viên sẽ không có dữ liệu chi tiết (ping, TPS, component, VL) để đối chiếu và điều chỉnh check.
- Mâu thuẫn giữa badpackets.check_air_place và autobot: Module autobot đã bỏ lệnh kick ở VL 15 để hỗ trợ người chơi dùng mod đặt block tự động, nhưng badpackets.check_air_place lại đang bật true và server có cài AxiomPaper. Nếu cho phép người chơi dùng schematic hoặc mod xây dựng đảo Skyblock, tùy chọn này sẽ chặn thao tác đặt block trên không.
- Vô hiệu hóa component bp.timer:0 trong custom_vl_weight: Việc đặt trọng số VL của timer về 0 làm giảm khả năng phát hiện hack tăng tốc nhịp game (Timer/Blink) ở tầng BadPackets.
- Thiếu Việt hóa và chồng chéo chống spam: language.yml vẫn giữ thông báo tiếng Anh mặc định (kick-format, spam-warning, relog-message), trong khi module chat của Matrix hoạt động song song với plugin AntiSpam có thể gây phạt trùng hoặc hiển thị thông báo thiếu đồng nhất với giao diện tiếng Việt của server TuTien.
- Lỗi đọc metadata JAR (unpack requires a buffer of 32 bytes): Cần kiểm tra lại tính toàn vẹn của file Matrix_7.24.5.jar khi bảo trì hoặc nâng cấp phiên bản để đảm bảo tương thích ổn định với Purpur 1.21.11.
