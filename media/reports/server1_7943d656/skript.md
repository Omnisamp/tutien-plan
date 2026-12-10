# Kênh Báo Cáo Plugin: Skript (server1_7943d656)

- **Mã kênh (Unit ID)**: `skript`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `Skript-2.12.2.jar`
- **Nhóm chức năng**: Scripting và Cầu nối Gameplay (Skript Engine)
- **Trạng thái**: Đang hoạt động với 7 script tùy chỉnh được nạp, 2 script tân thủ đã tắt bằng tiền tố dấu gạch ngang (-), dữ liệu biến đang lưu bằng CSV. Jar Skript-2.12.2.jar (4,297,435 bytes) báo lỗi đọc descriptor zip khi trích xuất tự động.

## 1. Vai Trò & Tóm Tắt
Plugin Skript phiên bản 2.12.2 đang chạy 7 file script tùy chỉnh (trong tổng số 23 file .sk, bao gồm 12 file ví dụ và 2 file nhiệm vụ tân thủ đang tắt bằng dấu gạch ngang) cùng file lưu biến variables.csv gồm 2546 dòng. Skript xử lý các logic cầu nối gameplay nhanh mà không cần viết plugin Java riêng, nổi bật nhất là cổng dịch chuyển phân luồng theo cảnh giới TuTienCore, hub đổi chiến lợi phẩm MMOItems, kiểm tra chỗ trống túi đồ, dọn vật phẩm cũ và các lệnh tắt cho người chơi.

## 2. Dùng Cho Việc Gì Trong Gameplay
Skript đóng vai trò lớp keo dán gameplay (glue scripting) cho server Tu Tiên MMORPG: cung cấp cổng dịch chuyển tái sanh dựa theo cảnh giới tu tiên (Cổng Tiên Môn phân luồng người mới vào Thanh Vân Cốc và người chơi cũ vào Tiên Môn), giao diện trung gian đổi chiến lợi phẩm hầm ngục sang trạm rèn/khảm ngọc MMOItems, dọn dẹp vật phẩm ô trống cũ trong túi đồ người chơi, các lệnh tắt tiện ích (/K1-/K5, /thungrac, /sdb), cùng một số lệnh hỗ trợ hệ thống cũ như tẩy điểm MMOCore, chọn vũ khí theo môn phái và hội thoại tân thủ.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình chung (config.sk): ngôn ngữ english, tắt kiểm tra phiên bản mới, tắt effect commands, bật use player UUIDs in variable names và player variable fix, lưu biến dạng CSV tại plugins/Skript/variables.csv (backup mỗi 2 giờ, giữ vô hạn), tải script đơn luồng (thread size 0), lưu mỗi 1000 lần đổi biến, mở hook Vault/WorldGuard/GriefPrevention/PreciousStones/Residence, regex tên người chơi [a-zA-Z0-9_]{1,16}.
- Bộ lọc tính năng (features.sk, Version V8): giữ nguyên mặc định, không vô hiệu hóa hay sửa cú pháp Skript nào.
- Hệ thống lệnh tắt và khởi động (core.sk): cung cấp lệnh tắt /thungrac, /K1-/K5, /shopdacbiet (/sdb), hiệu ứng title /blackflash, chọn vũ khí theo môn phái MMOCore (/chonvukhi), và tự động reload MMOItems (/mi reload) cùng HexoCrates (/hexo-crates reload) sau 40 ticks khi Skript khởi động.
- Hội thoại tân thủ cũ (dialogue.sk): kịch bản hội thoại có âm thanh sfx.dialogue và dịch chuyển người chơi trong world tutorial (-25.3, 68, 41.5; -34.25, 68, 78.5; 146, 136, -87.5), tặng 2000 tiền tại mốc CanhGioi và TutorialDone, giới thiệu /tuluyen và /is (/is panel).
- Tẩy điểm thuộc tính (mmocore_taythuoctinh.sk): kiểm tra số dư vault_eco_balance_fixed >= 200 Linh thạch để chạy mmocore admin reset attributes -reallocate.
- Cổng Tiên Môn tái sanh (tutien-cong-tien-mon.sk): quét mỗi 2 ticks trong world spawn tại vùng tọa độ x -1.5..2.5, y 59..63, z -35..-32 (cooldown 6 giây, gần khung FancyHolograms Tutien_portal_*). Đọc tutien_realm: nếu = 0 thì nhắc gặp Tiếp Dẫn Sứ Giả (/tt), nếu = 1 thì chạy /tt khuvuc 1 (Thanh Vân Cốc), nếu >= 2 thì chạy /tt khuvuc tienmon (Tiên Môn).
- Dọn ô trống cũ khi vào server (tutien-don-o-trong-cu.sk): đợi 2 giây sau on join để xóa các vật phẩm gray dye có tên chứa "Trống" (di tích ô trống Hồn Hoàn / Pháp Bảo của MMOInventory/MMOCore cũ).
- Trung tâm đổi chiến lợi phẩm và kiểm tra chỗ trống (tutien-forge-exchange-hub.sk và tutien-forge-exchange-space.sk): mở GUI 3 hàng tên "Đổi Chiến Lợi Phẩm" nối sang station MMOItems, đồng thời cung cấp placeholder %tutienforgeexchange_space% kiểm tra 36 ô túi đồ chính xem còn ô air hay không.
- Hai chuỗi nhiệm vụ tân thủ đang bị tắt bằng dấu gạch ngang (-tutien-nhap-mon.sk 4 bước và -tutien-nhiem-vu-tan-thu.sk 13 bước): hiện không nạp khi server chạy, trong đó bản 13 bước tích hợp GPS OmniWaypoint (tt_tiepdan, tt_cong, tt_bai, tt_daisen), bãi luyện farm-3 tại (262.5, 91, 362.5) bán kính 14 block trong world tutien_simulator, boss bar/sidebar placeholder %tutienquest_*% và phần thưởng tiền tệ nganluong/linhthach/thiencolenh.
- Kho biến lưu trữ (variables.csv - 2546 dòng): chứa 2456 bản ghi nhanlinhthu.claimed::<uuid>, 53 bản ghi ttq::* (tiến độ nhiệm vụ tân thủ 13 bước) và 31 bản ghi tutien_onboard::* (chuỗi nhập môn 4 bước).

## 4. Lệnh & Quyền Chính
- /blackflash <player> (permission: console) - Hiển thị 2 khung hình title ký tự font đặc biệt cách nhau 1 tick (core.sk)
- /thungrac (không yêu cầu quyền riêng) - Chuyển tiếp sang lệnh /trash (core.sk)
- /K1, /K2, /K3, /K4, /K5 (không yêu cầu quyền riêng) - Chuyển tiếp sang /warp K1 đến /warp K5 (core.sk)
- /shopdacbiet, /sdb (không yêu cầu quyền riêng) - Chuyển tiếp sang lệnh /tienngoc (core.sk)
- /chonvukhi [<player>] (permission: admin) - Kiểm tra quyền dachonvukhi và mmocore_class_id để mở DeluxeMenus vukhi_vanphep, vukhi_kiemton, vukhi_satthu, vukhi_duoctien, vukhi_bathe (core.sk)
- /tutorialdialogue [<text>] [<player>] (permission: admin) - Phát hội thoại và teleport trong world tutorial theo các mốc ChonMonPhai, ChonVuKhi, DummyTutorial, CanhGioi, TutorialDone, NedaHirofumi (dialogue.sk)
- /taydiem [<player>] (permission: admin) - Trừ 200 Linh thạch qua Vault/eco và reset điểm thuộc tính MMOCore (mmocore_taythuoctinh.sk)
- /ttforgeexchange <player> (executable by: console) - Mở Chest GUI 27 ô "Đổi Chiến Lợi Phẩm" dẫn tới 2 trạm chế tác MMOItems (tutien-forge-exchange-hub.sk)
- [ĐÃ TẮT] /nhapmon (-tutien-nhap-mon.sk) - Nhắc lại bước nhập môn trong chuỗi 4 bước cũ
- [ĐÃ TẮT] /nhiemvu (aliases: /nv, /tanthu, /nhapmon; tham số: boqua, lamlai) và /ttqadmin reset|xong|buoc <tên> [số bước] (permission: tutiencore.admin.command) (-tutien-nhiem-vu-tan-thu.sk)

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu Chest GUI "Đổi Chiến Lợi Phẩm" (27 ô / 3 hàng, metadata tag tt-dungeon-forge-hub trong tutien-forge-exchange-hub.sk): Slot 11 là Amethyst Shard tên "Ngọc Rèn" (lore: "Dùng để rèn trang bị."), bấm vào mở station MMOItems "tt-dungeon-forge-stones". Slot 15 là Emerald tên "Đá Khảm" (lore: "Dùng để khảm vào ô ngọc."), bấm vào mở station MMOItems "tt-dungeon-gemstones".
- Menu DeluxeMenus được gọi từ /chonvukhi (core.sk): vukhi_vanphep (môn phái VANPHAP), vukhi_kiemton (KIEMTON), vukhi_satthu (ANHSAT), vukhi_duoctien (DUOCTIEN), vukhi_bathe (BATHE).
- Vật phẩm bị dọn dẹp (tutien-don-o-trong-cu.sk): xóa mọi Gray Dye có tên chứa chữ "Trống" trong túi đồ khi người chơi đăng nhập (tránh sót placeholder "Ô Trống Hồn Hoàn / Pháp Bảo").
- Thế giới và khu vực: world "spawn" (tọa độ cổng x -1.5..2.5, y 59..63, z -35..-32), world "tutorial" (các tọa độ (-25.3, 68, 41.5), (-34.25, 68, 78.5), (146, 136, -87.5)), các warp K1 đến K5, khu Thanh Vân Cốc (/tt khuvuc 1) và Tiên Môn (/tt khuvuc tienmon). Trong script đã tắt còn có world "tutien_simulator" và bãi luyện farm-3 tại (262.5, 91, 362.5).
- Chi phí và phần thưởng được đề cập trong script đang bật: tẩy điểm thuộc tính tốn 200 Linh thạch (/taydiem); các mốc CanhGioi và TutorialDone trong /tutorialdialogue tặng 2000 tiền tệ. Trong script tân thủ 13 bước đã tắt: mỗi bước thưởng 100 nganluong, bước 13 thưởng 3 thiencolenh, 300 linhthach, 500 nganluong.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore: đọc placeholder tutien_realm (cổng Tiên Môn và các script tân thủ đã tắt), gọi các lệnh /tt, /tt khuvuc 1, /tt khuvuc tienmon, và trong script đã tắt có /tt hoso, /tt trangbi, /tt kynang, /tt thiendinh, /tt dokiep, /tt gacha, /tt admin nguoichoi tiente.
- MMOItems: tự động chạy mi reload khi khởi động (core.sk), mở trạm chế tác tt-dungeon-forge-stones và tt-dungeon-gemstones từ GUI Đổi Chiến Lợi Phẩm, và cung cấp placeholder %tutienforgeexchange_space% để MMOItems kiểm tra ô trống túi đồ.
- MMOCore và DeluxeMenus: /chonvukhi đọc placeholder mmocore_class_id (VANPHAP, KIEMTON, ANHSAT, DUOCTIEN, BATHE, HUMAN) để mở menu vukhi_vanphep, vukhi_kiemton, vukhi_satthu, vukhi_duoctien, vukhi_bathe; /taydiem gọi lệnh reset attributes của MMOCore.
- Vault / Economy plugin: đọc vault_eco_balance_fixed và gọi lệnh eco take / eco give trong /taydiem và /tutorialdialogue.
- PlaceholderAPI và skript-placeholders (1.7.0): cầu nối bắt buộc để Skript đọc placeholder từ plugin khác và đăng ký placeholder %tutienforgeexchange_space% (và %tutienquest_*% trong script đã tắt).
- HexoCrates: tự động chạy hexo-crates reload sau khi Skript khởi động 40 ticks.
- FancyHolograms: khung cổng vật lý tái sanh sử dụng block display Tutien_portal_* kết hợp vùng kích hoạt tọa độ trong tutien-cong-tien-mon.sk.
- Essentials / plugin warp và trash: /thungrac gọi /trash, /K1-/K5 gọi /warp K1-K5, /shopdacbiet và /sdb gọi /tienngoc.
- OmniWaypoint và TAB (chỉ trong script -tutien-nhiem-vu-tan-thu.sk đang tắt): gọi owp reassign và xuất placeholder cho TAB/bossbar.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi quyền thực thi trong dialogue.sk (dòng 78): ở nhánh "TutorialDone", script dùng "execute player command \"eco give %{_p}% 2000\"" thay vì "execute console command" như nhánh "CanhGioi" (dòng 62). Nếu admin hoặc người chơi chạy lệnh không có quyền eco.give (hoặc lệnh được gọi từ console không có player), việc tặng 2000 tiền sẽ thất bại hoặc gây lỗi runtime.
- Nguy cơ lệch kiến trúc cũ và mới (legacy drift): core.sk, dialogue.sk và mmocore_taythuoctinh.sk vẫn gọi MMOCore (mmocore_class_id, mmocore admin reset attributes), DeluxeMenus (vukhi_*), world "tutorial" và lệnh /is, /is panel. Trong khi đó, tutien-cong-tien-mon.sk, tutien-don-o-trong-cu.sk và các script nhiệm vụ tân thủ cho thấy server đã chuyển sang hệ thống TuTienCore (/tt, /menu, world spawn và tutien_simulator). Cần kiểm tra xem các lệnh cũ trong core.sk, dialogue.sk, mmocore_taythuoctinh.sk còn được dùng thật hay nên dọn bỏ.
- Polling tần suất cao trong tutien-cong-tien-mon.sk: sự kiện "every 2 ticks" (10 lần/giây) duyệt toàn bộ người chơi đang ở world spawn và kiểm tra vùng tọa độ; dù có cooldown 6 giây cho mỗi UUID, nếu lượng người chơi ở sảnh đông, vòng lặp này vẫn tạo tải định kỳ trên main thread và phụ thuộc vào tốc độ trả về của placeholder tutien_realm.
- Xung đột tiềm tàng với người chơi Bedrock (Geyser/Floodgate): trong variables.csv có rất nhiều UUID Bedrock dạng 00000000-0000-0000-0009-..., nhưng config.sk vẫn để "player name regex pattern: [a-zA-Z0-9_]{1,16}". Nếu tên Bedrock có ký tự tiền tố đặc biệt (ví dụ dấu chấm), các lệnh nhận tham số <player> như /chonvukhi, /taydiem, /ttforgeexchange có thể không khớp hoặc báo lỗi tham số.
- Dữ liệu rác và biến mồ côi trong variables.csv (2546 dòng): có tới 2456 bản ghi nhanlinhthu.claimed::<uuid> không còn được bất kỳ script nào tham chiếu, cộng thêm 53 bản ghi ttq::* và 31 bản ghi tutien_onboard::* từ 2 script nhiệm vụ tân thủ đang bị tắt. Ngoài ra config.sk đang để "backups to keep: -1" (giữ vĩnh viễn tất cả bản sao lưu mỗi 2 giờ), dễ gây phình thư mục backups theo thời gian.
- Tự động reload plugin lúc khởi động (core.sk dòng 59-62): "on skript start" đợi 40 ticks rồi ép chạy "mi reload" và "hexo-crates reload". Việc reload toàn bộ MMOItems và HexoCrates ngay khi server vừa bật có thể gây giật lag lúc khởi động hoặc phát sinh lỗi trạng thái nếu hai plugin kia đang nạp dữ liệu bất đồng bộ.
- Phụ thuộc cứng vào addon skript-placeholders và tên lệnh plugin ngoài: nếu skript-placeholders gặp sự cố, các tính năng quan trọng như Cổng Tiên Môn (tutien_realm), Kiểm tra túi đồ MMOItems (tutienforgeexchange_space), Chọn vũ khí (mmocore_class_id) và Tẩy điểm (vault_eco_balance_fixed) đều sẽ ngừng hoạt động hoặc trả về giá trị rỗng.
- Cảnh báo bảo toàn file JAR: công cụ đọc descriptor của Skript-2.12.2.jar báo lỗi "unpack requires a buffer of 32 bytes", nên kiểm tra SHA256 hoặc thử tải lại jar trên môi trường staging để đảm bảo file jar không bị cắt cụt/hỏng header trước khi vận hành hoặc nâng cấp.
