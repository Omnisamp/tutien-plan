# Kênh Báo Cáo Plugin: PrefiX (server2_01e721c5)

- **Mã kênh (Unit ID)**: `prefix`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `PrefiX-7.6.jar`
- **Nhóm chức năng**: Chat, Prefix, Suffix và Đặc quyền Rank Cosmetic
- **Trạng thái**: Đang bật như đặc quyền VIP 10 nhưng còn nguyên cấu hình mặc định v7.6, chưa Việt hóa, tắt HEX và chặn tiếng Việt có dấu

## 1. Vai Trò & Tóm Tắt
PrefiX (v7.6, tác giả martijnpu) là plugin cho phép người chơi và quản trị viên tùy chỉnh prefix, suffix, màu chữ danh hiệu và màu tên thông qua các lệnh /prefix và /suffix, đồng bộ hiển thị qua LuckPerms/Vault.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trên server TuTien Skyblock server2_01e721c5, plugin PrefiX đóng vai trò là đặc quyền trang trí danh hiệu cao cấp (cosmetic) dành cho người chơi đạt rank VIP 10 trong menu /rank (DeluxeMenus). Người chơi sở hữu VIP 10 được mở khóa lệnh /prefix để tự đặt nội dung, đổi màu prefix (cùng suffix hoặc màu tên nếu được cấp quyền), hiển thị trực tiếp trên khung chat LPC, bảng TAB và các menu thông tin nhân vật.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình tổng thể tại plugins/PrefiX/config.yml đang giữ nguyên mặc định của PrefiX v7.6 (auto-update: false, general.language: "en_US", hide-warnings: false, keep-context: false).
- Cấu hình Prefix: giới hạn độ dài prefix.max-length: 64 ký tự (không tính mã màu), ký tự bọc start-character: "[" và end-character: "]", tắt đổi màu ngoặc riêng (bracket.enable: false, change-color: "").
- Cấu hình Suffix: giới hạn độ dài suffix.max-length: 8 ký tự (không tính mã màu), ký tự bọc start-character: "<" và end-character: ">".
- Hệ thống màu sắc: đang tắt toàn bộ hỗ trợ HEX và gradient (hexadecimal.enabled: false, format: "&#rrggbb", gradient: false, hex-names: false), người chơi chỉ dùng được mã màu & cơ bản nếu có quyền.
- Bộ lọc ký tự cho phép (whitelist): chỉ gồm "\\w", "\\p{Punct}" và khoảng trắng " "; các dòng mở rộng hỗ trợ chữ cái Unicode/CJK/Nga ("\\p{inCJKUnifiedIdeographs}", "\\p{IsAlphabetic}") đều đang bị vô hiệu hóa bằng dấu #.
- Danh sách từ cấm (blacklist, không phân biệt hoa thường): "fuck", admin, owner, ower, staff, helper, mod, moderator, manager, founder, youtube, youtuber, tiktok, developer, dev và chuỗi rỗng "".
- Hệ thống mẫu sẵn (templates): đang tắt (templates.enabled: false), chỉ có duy nhất mẫu mặc định list.example: "&a[&bTemplateExample&a] ".
- Ngôn ngữ: có 7 file trong plugins/PrefiX/languages/ (en_US.yml, es_ES.yml, nl_NL.yml, pl_PL.yml, ru.yml, uk_UA.yml, zh_CN.yml), hiện đang chọn en_US.yml tiếng Anh nguyên bản, chưa được Việt hóa.

## 4. Lệnh & Quyền Chính
- Lệnh người chơi (trích từ plugins/PrefiX/languages/en_US.yml): /prefix [text], /prefix color [color], /prefix name [color], /prefix list, /prefix reset, /prefix bracket [color], /suffix [text], /suffix color [color], /suffix reset.
- Lệnh quản trị cho người chơi khác (trích từ help-others trong en_US.yml): /prefix [text] <name>, /prefix color [color] <name>, /prefix name [color] <name>, /prefix reset <name>, /prefix bracket [color], /prefix version, /suffix [text] <name>, /suffix color [color] <name>, /suffix reset <name>, cùng các lệnh reload và update được tham chiếu qua khóa messages.command.reload và messages.updater.
- Quyền hạn ghi nhận trong plugins/PrefiX/config.yml: prefix.admin (luôn nhận thông báo cảnh báo dù bật hide-warnings) và prefix.template.<name> (quyền sử dụng mẫu prefix khi templates.enabled được bật). Lưu ý: danh sách lệnh và quyền đầy đủ trong plugin.yml chưa đọc được do jar_descriptor của PrefiX-7.6.jar báo lỗi "unpack requires a buffer of 32 bytes".

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- PrefiX không tự tạo vật phẩm, rương quà, quái vật, shop hay thế giới riêng nào. Plugin chỉ thao tác trên chuỗi văn bản danh hiệu (prefix, suffix, màu tên) trong cấu hình và dữ liệu meta.
- Menu liên quan trực tiếp trong dữ liệu thực tế: plugins/DeluxeMenus/gui_menus/rank_menu.yml - mục "v10" và "v10_claimed" (VIP 10, slot 31, vật phẩm DRAGON_EGG, giá 25,000 Cổ Thạch qua PlayerPoints, yêu cầu có VIP 9 qua group.vip9/rank.vip9/tutiencore.vip.9, kèm Hộp Quà Vip10 gồm x2 Skin Pet LIMITED, 1000 Cổ Thạch và lệnh cratereloaded:crate give to %player_name% Vip10 1, trong mô tả lệnh đặc biệt có ghi "- /prefix (Mới)").

## 6. Liên Kết Hệ Sinh Thái Plugin
- DeluxeMenus (plugins/DeluxeMenus/gui_menus/rank_menu.yml): Gói VIP 10 (mục v10 và v10_claimed, slot 31) liệt kê "- /prefix (Mới)" trong danh sách lệnh đặc biệt khi nâng cấp từ VIP 9 với giá 25,000 Cổ Thạch.
- LPC (plugins/LPC/config.yml): Định dạng chat mặc định và group-formats (vip8, vip9, vip10) sử dụng {prefix} và {suffix} để hiển thị danh hiệu trước {displayname} và trước {message}.
- TAB (plugins/TAB/config.yml, TAB/groups.yml) và DeluxeMenus (main_menu, rank_menu, info_menu, huongdan_menu, linhthach_menu): Hiển thị %luckperms_prefix%, %luckperms-prefix% hoặc %vault_prefix% trên TAB, scoreboard và giao diện menu.
- LuckPerms (plugins/LuckPerms/config.yml): PrefiX tích hợp lưu trữ prefix/suffix qua LuckPerms/Vault với tùy chọn keep-context (hiện là false). LuckPerms đang đặt meta-formatting.prefix.format và suffix.format là "highest".
- DeluxeTags (plugins/DeluxeTags/config.yml): Chạy song song ở vị trí %deluxetags_tag% trong chat-format của LPC, tách biệt với phần {prefix}/{suffix} do PrefiX chỉnh sửa.
- CommandHider (plugins/CommandHider/config.yml): Đang bật TabCompletionFilter.enabled: true nhưng default_whitelist không có lệnh "prefix" hoặc "suffix", làm ẩn gợi ý lệnh khi gõ Tab đối với người chơi không có OP.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chưa Việt hóa thông báo người dùng: general.language đang đặt "en_US" và toàn bộ 7 file ngôn ngữ đều là bản gốc. Người chơi VIP 10 dùng /prefix hoặc nhập sai cú pháp sẽ nhận toàn bộ thông báo bằng tiếng Anh.
- Chặn tiếng Việt có dấu trong danh hiệu: general.whitelist chỉ cho phép "\\w", "\\p{Punct}" và dấu cách " ". Trong biểu thức chính quy Java mặc định, "\\w" chỉ khớp ký tự ASCII không dấu, không bật "\\p{IsAlphabetic}" hay "\\p{L}". Do đó người chơi không thể đặt prefix tiếng Việt có dấu theo chủ đề Tu Tiên và sẽ bị lỗi nhập liệu.
- Tắt mã màu HEX và Gradient: general.hexadecimal.enabled và gradient đều là false, trong khi format chat của nhóm vip8, vip9, vip10 trong LPC đang dùng màu HEX (như &#87b5ff, &#ffde26). Điều này làm giảm giá trị thẩm mỹ của đặc quyền VIP 10 trị giá 25,000 Cổ Thạch.
- Nguy cơ xung đột trọng số hoặc mất context LuckPerms: general.keep-context đang là false. Khi người chơi đổi prefix bằng /prefix, dữ liệu meta mới có thể không giữ context của LuckPerms hoặc ghi đè/bị đè bởi prefix mặc định của các group rank tùy theo priority trong cơ sở dữ liệu LuckPerms (snapshot không có file DB của LuckPerms nên cần kiểm tra thực tế).
- Danh sách từ cấm blacklist chưa bản địa hóa: mới chỉ chặn các từ tiếng Anh mặc định (fuck, admin, owner, staff, mod, youtuber, tiktok, dev...), chưa bổ sung các từ giả mạo chức vụ hoặc từ nhạy cảm tiếng Việt.
- Bị ẩn gợi ý lệnh bởi CommandHider: TabCompletionFilter đang bật nhưng chưa thêm "prefix" và "suffix" vào default_whitelist, khiến người chơi VIP 10 không thấy gợi ý lệnh khi nhấn Tab.
- Lỗi trích xuất descriptor của tệp JAR: jar_descriptor cho plugins/PrefiX-7.6.jar báo lỗi "unpack requires a buffer of 32 bytes" (không đọc được plugin.yml, commands, permissions). Cần kiểm tra lại tệp PrefiX-7.6.jar trực tiếp trên máy chủ để loại trừ khả năng file JAR bị lỗi header hoặc thiếu dữ liệu.
- Tính năng template chưa được sử dụng: templates.enabled là false và vẫn giữ nguyên mẫu thử "example" mặc định, chưa tận dụng để tạo các mẫu danh hiệu Tu Tiên bán hoặc tặng kèm cho người chơi.
