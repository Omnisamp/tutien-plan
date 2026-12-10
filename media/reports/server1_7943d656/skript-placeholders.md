# Kênh Báo Cáo Plugin: skript-placeholders (server1_7943d656)

- **Mã kênh (Unit ID)**: `skript-placeholders`
- **Loại**: `jar_only` | **JAR**: `skript-placeholders-1.7.0.jar`
- **Nhóm chức năng**: Skript Addon / Cầu nối PlaceholderAPI
- **Trạng thái**: Đã cài đặt tệp JAR (plugins/skript-placeholders-1.7.0.jar, 40389 bytes), có tham chiếu sử dụng thực tế trong 4 script Skript đang bật, 2 script Skript đã tắt và 2 tệp crafting station của MMOItems; tuy nhiên dữ liệu trích xuất JAR bị lỗi đọc metadata.

## 1. Vai Trò & Tóm Tắt
Addon cầu nối giữa Skript (2.12.2) và PlaceholderAPI, không có thư mục cấu hình riêng, được dùng trực tiếp trong các script Skript để đọc placeholder từ TuTienCore, MMOCore, Vault và xuất placeholder %tutienforgeexchange_space% cho trạm chế tạo MMOItems.

## 2. Dùng Cho Việc Gì Trong Gameplay
Đóng vai trò cầu nối hai chiều giữa Skript và hệ sinh thái PlaceholderAPI trên máy chủ Tu Tiên (Purpur 1.21.11). Trong vận hành thực tế, plugin này phục vụ 3 luồng gameplay chính: kiểm tra ô túi trống trước khi đổi vật phẩm hầm ngục MMOItems để tránh rơi vật phẩm ra đất, phân luồng người chơi bước qua Cổng Tiên Môn ở sảnh spawn dựa theo cảnh giới TuTienCore, và hỗ trợ các lệnh Skript kiểm tra môn phái MMOCore (chọn vũ khí) cũng như số dư Linh thạch (tẩy điểm thuộc tính).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Không có thư mục cấu hình riêng plugins/skript-placeholders/ trên máy chủ; plugin hoạt động như thư viện mở rộng cú pháp cho Skript và PlaceholderAPI.
- Tính năng 1 - Đăng ký PlaceholderAPI từ Skript (placeholderapi placeholder with the prefix "..."): tệp tutien-forge-exchange-space.sk đăng ký prefix "tutienforgeexchange" với identifier "space" (%tutienforgeexchange_space%), quét 36 ô túi chính (slot 0 đến 35) của người chơi để trả về "1" nếu còn ít nhất 1 ô air trống, ngược lại trả về "0".
- Tính năng 2 - Đọc placeholder từ plugin khác trong Skript (placeholder "..." from ...): tutien-cong-tien-mon.sk đọc "tutien_realm" mỗi 2 ticks (có cooldown 6 giây mỗi người chơi) trong hộp tọa độ x -1.5..2.5, y 59..63, z -35..-32 tại thế giới spawn để phân luồng qua cổng Tiên Môn.
- Tính năng 3 - Đọc môn phái và số dư trong lệnh quản trị Skript: core.sk đọc "mmocore_class_id" trong lệnh /chonvukhi; mmocore_taythuoctinh.sk đọc "vault_eco_balance_fixed" trong lệnh /taydiem để kiểm tra ngưỡng 200 Linh thạch.
- Hệ thống cũ đã tắt (-tutien-nhiem-vu-tan-thu.sk, -tutien-nhap-mon.sk): từng đăng ký prefix "tutienquest" (active, step, short, bar, progress) và đọc "tutien_realm", "tutien_objective" từ TuTienCore.

## 4. Lệnh & Quyền Chính
- Bản thân skript-placeholders-1.7.0.jar không ghi nhận lệnh hay quyền trong jar_descriptor do lỗi đọc metadata ("unpack requires a buffer of 32 bytes", commands: {}, permissions_count: 0).
- Các lệnh Skript đang hoạt động có sử dụng cú pháp placeholder của addon này: /chonvukhi [<player>] (permission: admin, trong core.sk) và /taydiem [<player>] (permission: admin, trong mmocore_taythuoctinh.sk).
- Các lệnh Skript đã vô hiệu hóa bằng dấu trừ đầu tên tệp (Skript không nạp): /nhapmon (-tutien-nhap-mon.sk) và /nhiemvu, /nv, /tanthu, /nhapmon, /ttqadmin (-tutien-nhiem-vu-tan-thu.sk).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu đổi chiến lợi phẩm: /ttforgeexchange <player> (tutien-forge-exchange-hub.sk) mở rương 3 hàng tên "Đổi Chiến Lợi Phẩm", slot 11 là "Ngọc Rèn" (amethyst shard) mở trạm MMOItems tt-dungeon-forge-stones, slot 15 là "Đá Khảm" (emerald) mở trạm MMOItems tt-dungeon-gemstones.
- Trạm Đổi Đá Khảm (tt-dungeon-gemstones.yml, 27 slot, max-queue-size: 1, crafting-time: 0) đều kiểm tra %tutienforgeexchange_space%~>~0: ruby (4 TT_FORGE_ORE_PHONG_VAN đổi 1 GEM_STONE:RUBY), gem-of-life (4 TT_FORGE_ORE_PHONG_VAN đổi 1 GEM_STONE:GEM_OF_LIFE), nature-gift (4 TT_FORGE_ORE_LOI_MACH đổi 1 GEM_STONE:NATURE_GIFT), gem-of-accuracy (4 TT_FORGE_ORE_NGUYET_ANH đổi 1 GEM_STONE:GEM_OF_ACCURACY), blaze-soul (5 TT_FORGE_ORE_TINH_HA đổi 1 GEM_STONE:BLAZE_SOUL), golden-relic (5 TT_FORGE_ORE_HU_KHONG đổi 1 GEM_STONE:GOLDEN_RELIC).
- Trạm Đổi Ngọc Rèn (tt-dungeon-forge-stones.yml, 27 slot, max-queue-size: 1, crafting-time: 0) đều kiểm tra %tutienforgeexchange_space%~>~0: thiet-tam (2 TT_FORGE_ORE_PHONG_VAN đổi 3 TT_FORGE_ORE_THIET_TAM), moc-sinh (3 TT_FORGE_ORE_PHONG_VAN đổi 3 TT_FORGE_ORE_MOC_SINH), thuy-ngan (3 TT_FORGE_ORE_PHONG_VAN đổi 2 TT_FORGE_ORE_THUY_NGAN), hoa-tuy (3 TT_FORGE_ORE_LOI_MACH đổi 2 TT_FORGE_ORE_HOA_TUY), bang-phach (4 TT_FORGE_ORE_LOI_MACH đổi 2 TT_FORGE_ORE_BANG_PHACH), dia-tam (3 TT_FORGE_ORE_NGUYET_ANH đổi 1 TT_FORGE_ORE_DIA_TAM), quang-tinh (3 TT_FORGE_ORE_TINH_HA đổi 1 TT_FORGE_ORE_QUANG_TINH).
- Menu chọn vũ khí (core.sk /chonvukhi): ánh xạ mmocore_class_id sang menu DeluxeMenus vukhi_vanphep (VANPHAP), vukhi_kiemton (KIEMTON), vukhi_satthu (ANHSAT), vukhi_duoctien (DUOCTIEN), vukhi_bathe (BATHE); lớp HUMAN bị chặn và nhắc chọn môn phái trước.
- Cổng Tiên Môn (tutien-cong-tien-mon.sk): vùng kích hoạt tại thế giới spawn (x -1.5..2.5, y 59..63, z -35..-32), đọc tutien_realm để xử lý 3 mức: 0 (chưa nhập môn, nhắc gặp Tiếp Dẫn Sứ Giả hoặc gõ /tt), 1 (vừa nhập môn, chạy "tt khuvuc 1" vào Thanh Vân Cốc), >= 2 (chạy "tt khuvuc tienmon" vào Tiên Môn).
- Tẩy điểm thuộc tính (mmocore_taythuoctinh.sk /taydiem): yêu cầu 200 Linh thạch qua placeholder vault_eco_balance_fixed.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Skript (2.12.2): cung cấp biểu thức và sự kiện placeholder để các tệp .sk giao tiếp với PlaceholderAPI.
- PlaceholderAPI: tiếp nhận placeholder từ Skript (prefix tutienforgeexchange) và cung cấp dữ liệu cho Skript đọc về (tutien_realm, mmocore_class_id, vault_eco_balance_fixed).
- MMOItems: 2 trạm chế tạo tt-dungeon-gemstones.yml (Đổi Đá Khảm) và tt-dungeon-forge-stones.yml (Đổi Ngọc Rèn) sử dụng điều kiện placeholder{placeholder="%tutienforgeexchange_space%~>~0";display="Cần 1 ô túi trống"} trên toàn bộ 13 công thức đổi đồ.
- TuTienCore: Skript tutien-cong-tien-mon.sk đọc %tutien_realm% để quyết định lệnh chuyển khu vực "tt khuvuc 1" (Thanh Vân Cốc) hoặc "tt khuvuc tienmon" (Tiên Môn).
- MMOCore và DeluxeMenus: core.sk đọc %mmocore_class_id% và kiểm tra quyền dachonvukhi để mở menu chọn vũ khí tương ứng qua "dm open ...".
- Vault / Economy: mmocore_taythuoctinh.sk đọc %vault_eco_balance_fixed% trước khi chạy "mmocore admin reset attributes ... -reallocate" và "eco take ... 200".
- TAB: plugins/TAB/config.yml vẫn còn 2 condition (tt_task_head, tt_task) và 4 mục placeholder-refresh-intervals (500ms) cho %tutienquest_active%, %tutienquest_bar%, %tutienquest_short%, %tutienquest_progress% từ hệ thống nhiệm vụ Skript cũ, dù bossbar TanThu và scoreboard onboarding hiện đã đổi sang dùng %tutien_sb_*% của TuTienCore.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata JAR trong snapshot: jar_descriptor của skript-placeholders-1.7.0.jar báo "unpack requires a buffer of 32 bytes" (descriptor_type, name, version, main đều null). Cần kiểm tra tính toàn vẹn tệp JAR và nhật ký khởi động Purpur 1.21.11 xem addon có nạp thành công không.
- Điểm nghẽn hệ thống đổi đồ MMOItems: nếu skript-placeholders không nạp hoặc script tutien-forge-exchange-space.sk lỗi, %tutienforgeexchange_space% không được giải mã và toàn bộ 13 công thức tại tt-dungeon-gemstones.yml cùng tt-dungeon-forge-stones.yml sẽ bị chặn cứng với thông báo "Cần 1 ô túi trống".
- Rủi ro ép kiểu số dư trong mmocore_taythuoctinh.sk: lệnh /taydiem đọc vault_eco_balance_fixed rồi "parsed as integer". Nếu vault_eco_balance_fixed có dấu phẩy ngăn cách hàng nghìn hoặc ký tự định dạng, phép ép kiểu trả về rỗng và người chơi đủ 200 Linh thạch vẫn bị từ chối; ngoài ra script không kiểm tra arg-1 có hợp lệ hay đang trực tuyến trước khi chạy lệnh console.
- Rủi ro thiếu kiểm tra null trong core.sk: lệnh /chonvukhi không kiểm tra arg-1 có rỗng hay không và không có nhánh else cho các class ID khác ngoài 5 môn phái và HUMAN.
- Cấu hình dư thừa trong TAB/config.yml: các mục tt_task_head, tt_task và 4 dòng refresh interval 500ms cho %tutienquest_*% vẫn tồn tại dù -tutien-nhiem-vu-tan-thu.sk đã bị tắt (có dấu - đầu tệp) và bossbar/scoreboard đã chuyển sang %tutien_sb_*%. Nên dọn dẹp để tránh TAB tham chiếu placeholder không tồn tại.
- Gợi ý vận hành: tutien-cong-tien-mon.sk quét tất cả người chơi trong thế giới spawn mỗi 2 ticks; hiện đã có cooldown 6 giây trước khi gọi placeholder tutien_realm, nhưng vẫn nên theo dõi hiệu năng tick nếu lượng người chơi ở sảnh đông.
