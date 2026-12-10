# Kênh Báo Cáo Plugin: MMOPower (server1_7943d656)

- **Mã kênh (Unit ID)**: `mmopower`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `MMOPower.jar`
- **Nhóm chức năng**: Chỉ số Lực chiến và Xếp hạng (Combat Power & Ranking)
- **Trạng thái**: Đang dùng cấu hình cơ bản (config-version: 3) để tính và hiển thị chỉ số Lực chiến qua PlaceholderAPI và FancyHolograms. Tuy nhiên, file MMOPower.jar (77,243 bytes) gặp lỗi đọc descriptor khi audit (unpack requires a buffer of 32 bytes), tính năng thưởng top (top-rewards) đang tắt (enabled: false) và mốc thưởng (milestones) đang để trống ([]). Thư mục plugins/MMOPower/players đã bị bỏ qua khi trích xuất dữ liệu.

## 1. Vai Trò & Tóm Tắt
MMOPower là plugin tính toán và tổng hợp chỉ số Lực chiến (Combat Power) cho người chơi trên server Tu Tiên Purpur 1.21.11, kết hợp dữ liệu từ chỉ số MythicLib, chỉ số Tu vi (%tutien_tuvi_int%) và sức mạnh Pet (ledat-hpet), đồng thời cung cấp các placeholder hiển thị lực chiến và khung hệ thống xếp hạng top.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong mô hình server Tu Tiên MMORPG, MMOPower đóng vai trò thước đo sức mạnh tổng hợp ('Lực chiến') giúp người chơi đánh giá trực quan tiến trình phát triển nhân vật. Điểm Lực chiến được tổng hợp từ 3 nguồn: chỉ số chiến đấu thực tế từ trang bị/nhân vật qua MythicLib (Sát thương tấn công nhân 5, Máu tối đa nhân 5, Phòng thủ nhân 5), lượng Tu vi tích lũy của hệ thống Tu Tiên (%tutien_tuvi_int% chia 100), và sức mạnh Linh Thú/Pet (theo cấp độ nhân 5.0 và hệ số độ hiếm từ 1.0 đến 2.0). Chỉ số này hiện được hiển thị trực tiếp trên các hologram tại spawn và bảng xếp hạng Cảnh giới để người chơi so sánh thực lực và có động lực cày cuốc trang bị, tu vi, linh thú. Ngoài ra, plugin còn có sẵn khung tính năng đua Top Lực chiến (Minh Chủ Võ Lâm, Đệ Nhất Cao Thủ, Đệ Nhị Cao Thủ) kèm buff và thông báo soán ngôi, nhưng hiện đang tắt.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tính chỉ số lực chiến từ chỉ số MythicLib qua mục multipliers với công thức combat_power = tổng(stat_value * multiplier): ATTACK_DAMAGE hệ số 5.0, MAX_HEALTH hệ số 5.0, DEFENSE hệ số 5.0 (dòng %aureliumskills_strength%: 10.0 đang bị comment).
- Cộng thêm lực chiến từ placeholder ngoài qua mục placeholder-divisors (power += placeholder_value / divisor): đang bật '%tutien_tuvi_int%' chia cho 100.0 (dòng %vault_eco_balance%: 1000.0 đang bị comment).
- Hệ thống cột mốc lực chiến (milestones): đang cấu hình mảng rỗng ([]), chưa có mốc thưởng nào được thiết lập.
- Đồng bộ bảng xếp hạng TurtleTop (turtle-top): đang bật (enabled: true), tên điểm point-name là lucchien, chu kỳ cập nhật update-interval là 1200 ticks (60 giây).
- Hệ thống thưởng Top Lực chiến (top-rewards): đang tắt (enabled: false), cấu hình point-name là lucchien, chu kỳ kiểm tra check-interval là 200 ticks (10 giây), gồm 3 hạng (Top 1, Top 2, Top 3) kèm danh hiệu, lệnh LuckPerms, buff chỉ số MythicLib và thông báo broadcast toàn server khi soán ngôi.
- Buff chỉ số MythicLib khi giữ top trong top-rewards (đang tắt): Top 1 cộng ATTACK_DAMAGE 20.0 và DEFENSE 10.0; Top 2 cộng ATTACK_DAMAGE 15.0 và DEFENSE 7.0; Top 3 cộng ATTACK_DAMAGE 10.0 và DEFENSE 5.0.
- Tính lực chiến cộng thêm từ Pet qua mục ledat-hpet.pet-power: đang bật (enabled: true), level-weight là 5.0, hệ số độ hiếm (rarity-multiplier) gồm common: 1.0, rare: 1.3, epic: 1.6, legendary: 2.0.
- Mẫu thông báo hiển thị lực chiến từ Pet (messages): pet-power-line và check-pet-power-line dùng định dạng MiniMessage (<dark_gray>, <white>, <light_purple>, biến <value>) để hiển thị dòng 'Power từ Pet: +<value>' và 'Power từ Pet: <value>'.
- Các PlaceholderAPI hỗ trợ được ghi chú trong config.yml: %mmopower_power% (giá trị thô), %mmopower_power_formatted% (giá trị đã định dạng), %mmopower_top_title% (danh hiệu top nếu người chơi nằm trong top), %mmopower_top_rank% (thứ hạng top, trả về 0 nếu không nằm trong top).

## 4. Lệnh & Quyền Chính
- Không đọc được danh sách lệnh và quyền nội bộ trong plugin.yml do lỗi phân tích file MMOPower.jar (lỗi: unpack requires a buffer of 32 bytes).
- Trong config.yml mục top-rewards (đang tắt, enabled: false) có cấu hình cấp và thu hồi quyền LuckPerms tự động theo thứ hạng top 1 đến top 3:
- Quyền gán qua LuckPerms: mmopower.top.1 (Top 1), mmopower.top.2 (Top 2), mmopower.top.3 (Top 3).
- Nhóm LuckPerms gán qua lệnh: minhchuvolam (chỉ áp dụng cho Top 1).
- Lệnh thực thi khi lên top (grant-commands): lp user %player% permission set mmopower.top.1, lp user %player% parent add minhchuvolam (Top 1); lp user %player% permission set mmopower.top.2 (Top 2); lp user %player% permission set mmopower.top.3 (Top 3).
- Lệnh thực thi khi mất top (revoke-commands): lp user %player% permission unset mmopower.top.1, lp user %player% parent remove minhchuvolam (Top 1); lp user %player% permission unset mmopower.top.2 (Top 2); lp user %player% permission unset mmopower.top.3 (Top 3).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có cấu hình vật phẩm, rương (crates), menu GUI, thế giới, quái vật hay shop riêng bên trong thư mục plugins/MMOPower (chỉ có duy nhất file config.yml dài 107 dòng, dung lượng 3,403 bytes).
- Hệ thống mốc thưởng (milestones) hiện để trống ([]), chưa định nghĩa phần thưởng vật phẩm hay tiền tệ nào theo ngưỡng lực chiến.
- Danh hiệu bảng xếp hạng được cấu hình trong top-rewards.ranks (hiện đang tắt): Hạng 1 tên 'Minh Chủ Võ Lâm' (mã màu &c&l kèm ký hiệu trang trí trong file gốc), Hạng 2 tên 'Đệ Nhất Cao Thủ' (mã màu &6&l kèm ký hiệu trang trí trong file gốc), Hạng 3 tên 'Đệ Nhị Cao Thủ' (mã màu &e&l kèm ký hiệu trang trí trong file gốc).
- Thông báo soán ngôi (takeover-message) khi có người vượt top dùng các biến %new_player% và %old_player% để phát broadcast toàn server cho hạng 1, 2 và 3.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MythicLib: nguồn lấy 3 chỉ số nhân vật gốc (ATTACK_DAMAGE, MAX_HEALTH, DEFENSE) để tính lực chiến cơ bản và là nơi áp dụng buff chỉ số cho người giữ Top 1-3 khi bật top-rewards.
- TuTienCore / PlaceholderAPI: đọc trực tiếp placeholder '%tutien_tuvi_int%' chia cho 100.0 để quy đổi Tu vi thành điểm Lực chiến, gắn liền tiến trình tu luyện với sức mạnh tổng thể.
- FancyHolograms: trong plugins/FancyHolograms/holograms.yml (dòng 15758 và 18248) đang dùng %mmopower_power_formatted% để hiển thị chỉ số Lực chiến tại bảng xếp hạng Cảnh giới và bảng chào mừng ở khu vực spawn.
- TurtleTop: được khai báo trong turtle-top.enabled: true với point-name là lucchien, nhưng trong danh sách thư mục plugins/ của snapshot server1_7943d656 không thấy thư mục TurtleTop (chỉ có TurtleBattlePass và TurtleGiftCode).
- LuckPerms: được gọi trực tiếp qua grant-commands và revoke-commands trong top-rewards để cấp/thu hồi quyền mmopower.top.1-3 và nhóm minhchuvolam.
- ledat-hpet: được bật trong cấu hình (ledat-hpet.pet-power.enabled: true) để cộng lực chiến từ Linh Thú/Pet theo cấp và độ hiếm, nhưng trong danh sách thư mục plugins/ của snapshot không thấy thư mục HPet hay LeDat-HPet riêng.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc thông tin JAR: jar_descriptor của MMOPower.jar (77,243 bytes) báo lỗi 'unpack requires a buffer of 32 bytes', khiến quá trình audit không đọc được plugin.yml/paper-plugin.yml, phiên bản, danh sách depend/softdepend, lệnh và quyền nội bộ. Cần kiểm tra lại file MMOPower.jar thực tế trên server để chắc chắn file không bị hỏng hoặc bị đóng gói bất thường.
- Nguy cơ thiếu plugin phụ thuộc TurtleTop: config.yml đang bật turtle-top.enabled: true (point-name: lucchien, update-interval: 1200 ticks), nhưng trong thư mục plugins/ của snapshot server1_7943d656 không tồn tại thư mục TurtleTop (chỉ có TurtleBattlePass và TurtleGiftCode). Nếu TurtleTop đã bị gỡ, tác vụ cập nhật mỗi 60 giây có thể gây lỗi console hoặc chạy vô ích.
- Nguy cơ thiếu plugin Pet tương ứng cho mục ledat-hpet: ledat-hpet.pet-power.enabled đang bật (true), nhưng không tìm thấy thư mục HPet hay LeDat-HPet trong danh sách plugins/ của snapshot. Cần xác minh xem tính năng Pet Power có đang đọc đúng dữ liệu hay bị bỏ qua.
- Tính năng Top Rewards và Milestones chưa hoàn thiện/chưa bật: milestones là mảng rỗng ([]) và top-rewards.enabled đang là false. Nếu quản trị viên bật lại top-rewards (chu kỳ kiểm tra 200 ticks = 10 giây), cần kiểm tra trước trên LuckPerms vì tìm kiếm trong plugins/LuckPerms/ hiện không thấy nhóm minhchuvolam, nếu thiếu nhóm này lệnh lp user %player% parent add minhchuvolam sẽ báo lỗi.
- Không đồng nhất định dạng văn bản và còn sót thương hiệu cũ: mục messages dùng thẻ MiniMessage (<dark_gray>, <light_purple>) trong khi top-rewards dùng mã màu legacy (&c&l, &6&l, &e&l) kèm ký hiệu Unicode trang trí. Ngoài ra, khóa cấu hình vẫn mang tên 'ledat-hpet' (dòng 95) và cần rà soát nếu chuyển đổi chuẩn hóa thương hiệu hoặc nâng cấp lên hệ thống đồng bộ.
- Giới hạn phạm vi dữ liệu audit: thư mục plugins/MMOPower/players (1 thư mục) đã bị bỏ qua trong quá trình tải snapshot nên chưa đánh giá được dung lượng lưu trữ hoặc định dạng dữ liệu người chơi.
