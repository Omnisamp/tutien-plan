# Kênh Báo Cáo Plugin: MMOPower (server2_01e721c5)

- **Mã kênh (Unit ID)**: `mmopower`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `MMOPower.jar`
- **Nhóm chức năng**: Hệ thống chỉ số, tính lực chiến và xếp hạng (Combat Power / Leaderboard Bridge)
- **Trạng thái**: Hoạt động với vai trò tính toán và cập nhật điểm lực chiến sang TurtleTop; các tính năng trao thưởng nội bộ (milestones, top-rewards) chưa kích hoạt.

## 1. Vai Trò & Tóm Tắt
MMOPower (24,388 bytes) là plugin tính toán và đồng bộ chỉ số lực chiến tổng hợp từ MythicLib và PlaceholderAPI (%tutien_tuvi_int%), cung cấp placeholder %mmopower_power% cho TAB, hologram, menu Bí Cảnh, đột phá TuTienCore, TurtleIsland và TurtleTop. Hiện tại hệ thống thưởng mốc (milestones) và thưởng Top (top-rewards) đều đang tắt hoặc để trống.

## 2. Dùng Cho Việc Gì Trong Gameplay
MMOPower đóng vai trò là hệ thống tính toán chỉ số "Lực chiến" tổng hợp cho người chơi trên server TuTien Skyblock. Chỉ số này gộp sức mạnh trang bị/chỉ số chiến đấu từ MythicLib (sát thương, phòng ngự, máu tối đa) kết hợp với tiến trình tu luyện (Tu vi từ TuTienCore). Trong gameplay, lực chiến được hiển thị trực tiếp trên bảng điểm TAB, tablist, hologram TOP Lực Chiến tại spawn, menu Bí Cảnh, và được các plugin khác sử dụng làm ngưỡng kiểm tra thực lực (đột phá cảnh giới trong TuTienCore, tuyển thành viên trong TurtleIsland, hoặc giới hạn đầu vào bí cảnh trong RozenDungeon nếu bật).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Công thức tính lực chiến từ chỉ số MythicLib (multipliers): ATTACK_DAMAGE nhân 5.0, DEFENSE nhân 5.0, MAX_HEALTH nhân 2.
- Công thức cộng thêm lực chiến qua PlaceholderAPI (placeholder-divisors): lấy %tutien_tuvi_int% chia cho 100.0 để cộng vào tổng lực chiến. Các mục %aureliumskills_strength% (nhân 10.0) và %vault_eco_balance% (chia 1000.0) đang được comment và không hoạt động.
- Hệ thống mốc thưởng (milestones): để trống ([]), chưa thiết lập bất kỳ mốc lực chiến nào.
- Đồng bộ bảng xếp hạng TurtleTop (turtle-top): đang bật (enabled: true), đẩy điểm lên mã point-name "lucchien" mỗi 1200 ticks (60 giây).
- Hệ thống thưởng Top (top-rewards): đang tắt (enabled: false), cấu hình kiểm tra mỗi 200 ticks (10 giây) trên point-name "lucchien" cho Top 1, 2, 3. Top 1 cấp quyền mmopower.top.1, thêm group minhchuvolam, buff MythicLib ATTACK_DAMAGE +20.0 và DEFENSE +10.0. Top 2 cấp quyền mmopower.top.2, buff ATTACK_DAMAGE +15.0 và DEFENSE +7.0. Top 3 cấp quyền mmopower.top.3, buff ATTACK_DAMAGE +10.0 và DEFENSE +5.0. Mỗi hạng đều có danh hiệu (Minh Chủ Võ Lâm, Đệ Nhất Cao Thủ, Đệ Nhị Cao Thủ) và lệnh thu hồi/thông báo broadcast soán ngôi khi đổi chủ.

## 4. Lệnh & Quyền Chính
- Lệnh và quyền trong plugin.yml của MMOPower.jar chưa trích xuất được do lỗi đọc descriptor từ file JAR (unpack requires a buffer of 32 bytes, kích thước 24,388 bytes).
- Trong config.yml không khai báo lệnh nội bộ nào của MMOPower.
- Quyền LuckPerms được cấu hình trong mục top-rewards (hiện đang tắt enabled: false): mmopower.top.1 (kèm group minhchuvolam), mmopower.top.2, mmopower.top.3.
- Placeholders PlaceholderAPI được khai báo trong config.yml: %mmopower_power% (giá trị thô), %mmopower_power_formatted% (giá trị đã định dạng), %mmopower_top_title% (danh hiệu nếu đang giữ top), %mmopower_top_rank% (thứ hạng top, trả về 0 nếu không nằm trong top).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- MMOPower không chứa vật phẩm, rương (crates), quái vật, thế giới riêng hay menu GUI nội bộ; thư mục plugins/MMOPower chỉ có duy nhất file config.yml (3,263 bytes).
- Hiển thị qua plugin ngoài: TAB scoreboard/tablist và menu DeluxeMenus bicanh_menu.yml (slot 4, ENCHANTED_BOOK, dùng glyph lucchien_icon của Nexo).
- Hologram liên quan: TOP_LucChien tại world spawn (31.5, 62.2, -46.5) trong FancyHolograms/holograms.fixed.yml.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MythicLib: nguồn cung cấp 3 chỉ số gốc (ATTACK_DAMAGE, DEFENSE, MAX_HEALTH) để MMOPower tính lực chiến và nhận ngược buff chỉ số khi tính năng top-rewards được bật.
- PlaceholderAPI và TuTienCore: MMOPower đọc %tutien_tuvi_int% (chia 100) để quy đổi tu vi thành lực chiến; ngược lại TuTienCore (TuTienCore/config.yml) dùng breakthrough.thuc-luc-placeholder: '%mmopower_power%' cho điều kiện thực lực khi đột phá cảnh giới.
- TurtleTop: MMOPower đẩy dữ liệu điểm "lucchien" sang TurtleTop mỗi 60 giây. Tuy nhiên TurtleTop/config.yml chỉ ghi chú hỗ trợ hook tên "mmopower-power", còn TurtleTop/points.yml hiện không có định nghĩa cho "lucchien" lẫn "mmopower-power".
- FancyHolograms (holograms.fixed.yml): hologram TOP_LucChien tại world spawn (tọa độ 31.5, 62.2, -46.5) hiển thị %turtletop_top_name_1..5_lucchien%, %turtletop_top_point_1..5_lucchien% và %mmopower_power_formatted%, quảng cáo thưởng chu kỳ 1 tháng gồm Money (4M/3M/2M/1M/3M), Cổ Thạch (150/120/100/80/70) và tags 12d-20d.
- TAB (TAB/config.yml và TAB/groups.yml): hiển thị %mmopower_power_formatted% với icon <glyph:lucchien_icon> trên cả scoreboard skyblock và default, đồng thời hiện trên customtabname.
- DeluxeMenus (gui_menus/bicanh_menu.yml): slot 4 (item info ENCHANTED_BOOK) hiển thị dòng Lực chiến: %mmopower_power_formatted%.
- RozenDungeon (dungeons/1.yml, 2.yml, 3.yml): cả 3 bí cảnh đều khai báo power-entry-limit sử dụng %mmopower_power% với mức giới hạn max-exclusive lần lượt là 40000, 40000, 50000, nhưng cả 3 file đều đang để enabled: false.
- TurtleIsland (messages.yml): có thông báo failure-power-unavailable và failure-power-too-low để kiểm tra điều kiện lực chiến của MMOPower khi tuyển thành viên đảo.
- LeDatClone-Backend (config/integrations.yml): cấu hình placeholder-realism lấy mẫu %mmopower_power_formatted% với các giá trị fallback từ 1.2K đến 54.0K.
- LuckPerms: được gọi qua lệnh console trong top-rewards (set/unset permission và add/remove parent group minhchuvolam) khi tính năng này được bật.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất JAR descriptor: file MMOPower.jar báo lỗi "unpack requires a buffer of 32 bytes" khi kiểm tra plugin.yml, cần kiểm tra lại tính toàn vẹn của file JAR trên server hoặc mã nguồn gốc để xác minh danh sách lệnh/quyền/softdepend thực tế.
- Lệch cấu hình thưởng Top giữa Hologram và TurtleTop: hologram TOP_LucChien tại spawn quảng cáo quà tháng (Money, Cổ Thạch, Tags) cho point "lucchien", nhưng TurtleTop/points.yml lại không có mục "lucchien" để tự động reset chu kỳ hay phát quà, còn top-rewards trong MMOPower/config.yml lại đang tắt (enabled: false). Ngoài ra trên hologram TOP_LucChien, mức thưởng Money cho Top 5 đang ghi 3.000.000 cao hơn Top 3 (2.000.000) và Top 4 (1.000.000), và thời hạn tag Top 3, 4, 5 ghi 20d trong khi Top 2 ghi 12d (khả năng cao là lỗi nhập liệu).
- Rủi ro cộng hưởng ngược (snowball) nếu bật top-rewards: khi top-rewards hoạt động, Top 1 được cộng thêm 20 ATTACK_DAMAGE và 10 DEFENSE qua MythicLib. Theo công thức multipliers (x5 mỗi chỉ số), Top 1 tự động được cộng thêm 150 lực chiến ảo, khiến người chơi Top dưới khó vượt mặt hơn.
- Hiệu năng và đồng bộ PlaceholderAPI: MMOPower đọc %tutien_tuvi_int% và ghi sang TurtleTop theo chu kỳ 1200 ticks (60s), trong khi TAB, TuTienCore và RozenDungeon đọc trực tiếp %mmopower_power%. Nếu %tutien_tuvi_int% trả về định dạng có ký tự lạ hoặc rỗng khi người chơi chưa tải dữ liệu, cần đảm bảo plugin xử lý an toàn trước khi chia cho 100.0.
- Vẫn còn chuỗi mẫu/tên cũ trong cấu hình: phần top-rewards (đang tắt) vẫn chứa ký tự biểu tượng kiếm/cung/sét trong title và message; hologram TOP_LucChien vẫn ghi tên thương hiệu cũ "minerua".
