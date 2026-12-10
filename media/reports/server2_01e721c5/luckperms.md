# Kênh Báo Cáo Plugin: LuckPerms (server2_01e721c5)

- **Mã kênh (Unit ID)**: `luckperms`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LuckPerms-Bukkit-5.5.17.jar`
- **Nhóm chức năng**: Phân quyền, Rank và Meta người chơi
- **Trạng thái**: Hoạt động ổn định ở chế độ đơn server (H2 local), cấu hình chuẩn mặc định nhưng có một số điểm cần rà soát về cơ chế settemp, lệnh set group giữa các plugin và thiếu dữ liệu .db trong snapshot.

## 1. Vai Trò & Tóm Tắt
Plugin quản lý phân quyền, nhóm rank, track thăng cấp và prefix/suffix meta trung tâm cho toàn bộ hệ sinh thái Skyblock TuTien trên Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
LuckPerms là hạ tầng phân quyền, quản lý bậc VIP và hiển thị danh hiệu trung tâm của server TuTien Skyblock (Purpur 1.21.11). Mọi hệ thống tiến trình gameplay như thăng bậc VIP bằng Cổ thạch (TuTienCore và /rank), thuê gói Tu Luyện Offline x2 thời hạn 30 ngày (/tuluyen_offline), mở khóa ô trang bị Linh Thú và Lửa Thần (/shoplt), ghi nhận mốc nạp thẻ và quà tân thủ, trao danh hiệu đua top KOTH hoặc Top tháng, đồng bộ gói membership từ hệ thống ngoài, hiển thị tiền tố rank trong chat, tablist, nametag, sàn đấu giá /ah và kiểm tra quyền máy tạo quặng Skyblock (Oregen3) đều dựa trên nhóm, track và permission node do LuckPerms lưu trữ và phân giải qua Vault hoặc PlaceholderAPI.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản và JAR: LuckPerms-Bukkit-5.5.17.jar (1,484,184 bytes); dữ liệu snapshot gồm 42 file (16,635,237 bytes) trong plugins/LuckPerms.
- Lưu trữ cục bộ H2 (storage-method: h2, split-storage.enabled: false), tương ứng với 2 file .db và 2 file .gz ghi nhận ở thư mục gốc nhưng bị bỏ qua khi trích xuất văn bản.
- Ngữ cảnh máy chủ toàn cục (server: global, use-server-uuid-cache: false), contexts.json rỗng ở cả static-contexts và default-contexts.
- Cấu hình đồng bộ liên server chưa bật thực tế: sync-minutes: -1, watch-files: true, messaging-service: auto, redis/nats/rabbitmq đều enabled: false, các thông số MySQL/MongoDB giữ mặc định không dùng.
- Tính nhóm chính theo weight trực tiếp cao nhất (primary-group-calculation: parents-by-weight), prefix và suffix không gộp chuỗi mà lấy giá trị weight cao nhất (format: highest, duplicates: first-only).
- Xử lý kế thừa theo depth-first-pre-order, post-traversal-inheritance-sort: false, context-satisfy-mode: at-least-one-value-per-key, bật include-global, include-global-world, apply-global-groups, apply-global-world-groups.
- Cơ chế temporary-add-behaviour: deny (từ chối cộng dồn hoặc ghi đè nếu cấp trùng node tạm thời).
- Tích hợp Vault: vault-unsafe-lookups: false, vault-group-use-displaynames: true, vault-npc-group: default, vault-npc-op-status: false, vault-include-global: true, vault-ignore-world: false.
- Bảo mật và vận hành: enable-ops: true, auto-op: false, commands-allow-op: true, disable-bulkupdate: false, skip-bulkupdate-confirmation: false, prevent-primary-group-removal: false, auto-install-translations: true (có 34 file ngôn ngữ gồm vi_VN.properties trong translations/repository/).
- Web Editor: editor-keystore.json ghi nhận 3 khóa công khai (consoleKeys) đã cấp phép kết nối trình chỉnh sửa web.

## 4. Lệnh & Quyền Chính
- Lệnh quản trị LuckPerms: /lp (cho phép dùng từ cả console và người chơi, commands-read-only-mode: false, disable-luckperms-commands: false, commands-allow-op: true).
- Lệnh LuckPerms được các plugin và menu khác gọi qua console: lp user <player> parent settrack tutien_vip vip1..vip10 (DeluxeMenus/rank_menu.yml), lp user {player} parent set {group} (TuTienCore/rankup.yml).
- Lệnh cấp quyền vĩnh viễn qua LuckPerms: lp user <player> permission set <node> true cho mocnap.claimed.1..11 (mocnapthe_menu.yml), naplandau.true (naplandau.yml), tutien.nhanlinhthu.claimed (nhanlinhthu_menu.yml, nhanlinhthu.sk), turtlepet.equipslots.2 và tutiencore.trangbi.luathan.2 (shoplt.yml), tutiencore.vip.1..10, rank.vip1..10, tutiencore.tuvi.bonus.*, tutienforge.luck.vip*, tutiencore.mythicmoney.bonus.* (TuTienCore/rankup.yml).
- Lệnh cấp quyền tạm thời (settemp): lp user <player> permission settemp tutiencore.tuluyen.offline.x2 true 30d (tuluyen_offline_menu.yml), deluxetags.tag.koth true 7d và deluxetags.tag.nguyethoi true 14d (TurtleTop/points.yml), deluxetags.tag.monthly_tiendao, monthly_tuvi, monthly_tuluyen với thời hạn 12d và 20d (TurtleMonthlyTop/config.yml).
- Quyền đặc biệt LuckPerms trong config: luckperms.autoop (chưa kích hoạt vì auto-op: false), cùng hỗ trợ wildcard (apply-wildcards: true), regex r= (apply-regex: true) và shorthand (apply-shorthand: true).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu /rank hoặc /ranks (DeluxeMenus/gui_menus/rank_menu.yml, 54 ô, tiêu đề Rank | MineRua.com): cho phép nâng bậc từ VIP 0 (default, 0 Cổ thạch) qua VIP 1 (50), VIP 2 (50), VIP 3 (100), VIP 4 (300), VIP 5 (500), VIP 6 (1000), VIP 7 (3000), VIP 8 (5000), VIP 9 (15000) đến VIP 10 (25000 Cổ thạch) qua lệnh lp user %player_name% parent settrack tutien_vip vip1..vip10. Từ VIP 5 đến VIP 10 trao thêm rương CrateReloaded Vip5 đến Vip10 (riêng VIP 10 ghi nhận phần thưởng x2 Skin Pet LIMITED và 1000 Cổ Thạch).
- Menu /tuluyen_offline (DeluxeMenus/gui_menus/tuluyen_offline_menu.yml, 27 ô, tiêu đề Thuê Tu Luyện OFFLINE x2): bán gói 30 ngày giá 150 Cổ thạch bằng quyền tạm thời tutiencore.tuluyen.offline.x2.
- Menu mốc nạp, nạp lần đầu, nhận linh thú và shop linh thạch (mocnapthe_menu.yml, naplandau.yml, nhanlinhthu_menu.yml, shoplt.yml): dùng node quyền LuckPerms làm cờ trạng thái đã nhận quà và mở khóa giới hạn trang bị.
- Nhóm và track quan sát từ tích hợp: group default, vip1 đến vip10, membershiptop1 và track tutien_vip. Lưu ý dữ liệu thực tế trong 2 file .db H2 không có trong snapshot văn bản nên danh sách chi tiết toàn bộ group, track, user và weight trong database chưa trích xuất được trực tiếp.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore (rankup.yml): yêu cầu bắt buộc LuckPerms (enabled: true, required: true) để gán group và cấp quyền VIP từ vip0 đến vip10 khi nâng rank bằng Cổ thạch.
- DeluxeMenus (rank_menu.yml, tuluyen_offline_menu.yml, mocnapthe_menu.yml, shoplt.yml, naplandau.yml, nhanlinhthu_menu.yml, main_menu.yml, info_menu.yml, huongdan_menu.yml, linhthach_menu.yml): dùng lệnh lp để nâng track tutien_vip, cấp quyền vĩnh viễn hoặc tạm thời 30 ngày, và hiển thị %luckperms_prefix% cùng %luckperms_expiry_time_tutiencore.tuluyen.offline.x2%.
- TAB (groups.yml, config.yml), LPC (config.yml) và UnlimitedNameTags (settings.yml): lấy %luckperms_prefix%, %luckperms_suffix%, {prefix}, {suffix} để hiển thị rank trên tablist, bảng tên trên đầu nhân vật và khung chat (LPC có group-formats riêng cho vip8, vip9, vip10).
- TurtleAuction (config.yml): hiển thị seller-prefix qua %luckperms_prefix% (mặc định dự phòng VIP 0), đọc quyền turtleauction.priority.10/50/100, turtleauction.sell.duration.X, turtleauction.sell.limit.X và hỗ trợ tra cứu offline bất đồng bộ.
- TurtleTop (points.yml) và TurtleMonthlyTop (config.yml): dùng lp user permission settemp để thưởng danh hiệu DeluxeTags tạm thời 7d, 12d, 14d, 20d.
- LeDatSignLink (membership.yml): đọc gói membership từ MySQL và đồng bộ nhóm/quyền LuckPerms (essentials.back cho vip/mvp/elite, group.membershiptop1 cho king/membership_top1).
- Oregen3 (config.yml): liệt kê LuckPerms trong hooks.Vault.pluginAsyncList để kiểm tra quyền máy tạo quặng Skyblock theo chủ đảo.
- LeDatClone-Backend (integrations.yml), LeDatFunnel (config.yml) và TurtleQuest (general.yml): bật hook LuckPerms phục vụ lấy meta/rank người chơi và điều kiện nhiệm vụ.
- BetterTeams (config.yml): chủ động tắt context LuckPerms (luckperms.enabled: false) để tránh ảnh hưởng hiệu năng.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro lệch cơ chế gán rank giữa TuTienCore và DeluxeMenus: TuTienCore/rankup.yml dùng lp user {player} parent set {group} (ghi đè toàn bộ parent trực tiếp, dễ làm mất nhóm phụ như group.membershiptop1 từ LeDatSignLink hoặc nhóm staff nếu người chơi nâng cấp qua lệnh của TuTienCore), trong khi DeluxeMenus/rank_menu.yml dùng lp user %player_name% parent settrack tutien_vip vip1..vip10. Cần thống nhất dùng settrack trên cả hai nơi. Ngoài ra ở rank_menu.yml mục v1 cần kiểm tra lại điều kiện !has permissions với minimum: 30 trên danh sách 30 quyền để bảo đảm không bị sai logic chặn hoặc cho mua lặp.
- Rủi ro từ temporary-add-behaviour: deny: Server sử dụng nhiều lệnh permission settemp như gói Tu Luyện Offline x2 30 ngày và thưởng danh hiệu Top tuần/tháng (7d, 12d, 14d, 20d). Với thiết lập deny, người chơi nhận thưởng hoặc mua gia hạn khi quyền cũ chưa hết hạn sẽ bị LuckPerms từ chối thay vì cộng dồn (accumulate) hoặc gia hạn (replace).
- Giới hạn đồng bộ đa cụm: storage-method đang là h2 nội bộ, server đặt global và redis/nats/rabbitmq đều tắt. Nếu mở rộng nhiều backend server dùng chung dữ liệu VIP hoặc membership sẽ không tự đồng bộ nếu chưa chuyển sang MySQL/MariaDB kèm messaging-service phù hợp.
- Kiểm soát quyền quản trị và Web Editor: enable-ops: true và commands-allow-op: true cho phép tài khoản có OP chạy mọi lệnh LuckPerms, đồng thời disable-bulkupdate: false cho phép thao tác hàng loạt từ console. Cần kiểm tra định kỳ 3 khóa công khai trong editor-keystore.json để thu hồi khóa Web Editor không còn sử dụng.
- Giới hạn phạm vi dữ liệu audit: Quá trình trích xuất JAR LuckPerms-Bukkit-5.5.17.jar gặp lỗi unpack requires a buffer of 32 bytes và 2 file .db cùng 2 file .gz bị bỏ qua khi tạo snapshot, vì vậy chưa thể kiểm tra trực tiếp cấu trúc bảng quyền, weight từng group và danh sách user/staff thực tế lưu trong H2 database.
