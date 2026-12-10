# Kênh Báo Cáo Plugin: Skript (server2_01e721c5)

- **Mã kênh (Unit ID)**: `skript`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `Skript-2.12.2.jar`
- **Nhóm chức năng**: Scripting Engine and Cross-Plugin Glue (Skript)
- **Trạng thái**: Đang hoạt động với 6 file script tùy chỉnh, lưu trữ biến trên CSV với hơn 9.800 bản ghi người chơi; metadata jar_descriptor trong snapshot bị lỗi đọc header (unpack requires a buffer of 32 bytes) nhưng toàn bộ cấu hình và mã nguồn .sk trong thư mục plugin vẫn đầy đủ.

## 1. Vai Trò & Tóm Tắt
Skript 2.12.2 hoạt động như bộ điều phối lệnh viết tắt, kịch bản tân thủ, cầu nối shop vote và tính năng phụ trợ cho hệ sinh thái TuTien, MMOCore, DeluxeMenus, TurtleTop và ExcellentCrates.

## 2. Dùng Cho Việc Gì Trong Gameplay
Đóng vai trò lớp keo dán (glue layer) trung tâm kết nối các plugin tu tiên, kinh tế, nhiệm vụ tân thủ, hộp quà và menu trên server TuTien Skyblock. Skript đảm nhiệm 5 nhiệm vụ chính: tạo các lệnh viết tắt thân thiện bằng tiếng Việt cho người chơi, dẫn truyện và dịch chuyển trong chuỗi hướng dẫn tân thủ (world tutorial), phân loại môn phái để mở giao diện chọn vũ khí bản mệnh và quà Linh Thú khởi đầu, cung cấp tính năng tẩy điểm thuộc tính bằng Linh Thạch, và làm cầu nối giao dịch đối soát an toàn giữa hệ thống điểm Vote (TurtleTop) với chìa khóa rương báu (ExcellentCrates).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Sử dụng Skript-2.12.2.jar với 6 script đang hoạt động trong plugins/Skript/scripts/ và 12 script ví dụ đang tắt bằng tiền tố dấu gạch ngang trong -examples/.
- config.sk giữ cấu hình ngôn ngữ english, bật check for new version (chu kỳ 12 giờ, kênh stable), tắt effect commands (enable effect commands: false, allow ops to use effect commands: false).
- Lưu trữ biến toàn cục bằng file CSV (plugins/Skript/variables.csv) với cơ chế UUID (use player UUIDs in variable names: true, player variable fix: true), ngưỡng lưu mỗi 1000 thay đổi, tự động sao lưu mỗi 2 giờ và không giới hạn số bản sao lưu (backups to keep: -1). Các kết nối MySQL và SQLite đều đang để disabled.
- features.sk để mặc định (DEBUG: false), không tắt hay sửa cú pháp Skript nào.
- variables.csv hiện chứa 9.811 dòng với 9.805 bản ghi trạng thái nhận quà linh thú (nhanlinhthu.claimed::<uuid>).

## 4. Lệnh & Quyền Chính
- /blackflash <player> (permission: console) - trong core.sk: gửi title hiệu ứng glyph impact_frame_1 (0.5s) và impact_frame_2 (0.1s).
- /chonvukhi [<player>] (permission: admin) - trong core.sk: kiểm tra permission dachonvukhi và class MMOCore để mở menu chọn vũ khí khởi đầu.
- /skill, /class, /dokiep, /thungrac, /K1 đến /K5, /cg, /dt, /tuyendung, /ruongbau, /wb, /shopdacbiet, /sdb, /bangthongtin (không yêu cầu permission trong Skript, ủy quyền kiểm tra quyền cho lệnh đích) - trong core.sk.
- /tutorialdialogue [<text>] [<player>] (permission: admin) - trong dialogue.sk: kích hoạt 6 nhánh hội thoại tân thủ (ChonMonPhai, ChonVuKhi, DummyTutorial, CanhGioi, TutorialDone, NedaHirofumi).
- /taydiem [<player>] (permission: admin) - trong mmocore_taythuoctinh.sk: reset điểm thuộc tính MMOCore với giá 200 Linh thạch qua Vault.
- /nhanlinhthu_npc <player> (permission: console) - trong nhanlinhthu.sk: phát quà khởi đầu Linh Thú 1 lần, kiểm tra và gán permission tutien.nhanlinhthu.claimed qua LuckPerms.
- /shopvotekeyexchange <player> (executable by: console) - trong shopvote_key.sk: đổi 1 điểm TurtleTop shopvote lấy 1 chìa khóa key_vote trong ExcellentCrates có đối soát 2 chiều.
- /votepoints <text> <player> <integer> (executable by: console) - trong votepoints_bridge.sk: nhận cú pháp /votepoints give <player> <amount> và cộng điểm shopvote vào TurtleTop.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu DeluxeMenus được mở qua Skript: worldboss_menu (qua /wb), vukhi_vanphep (môn phái VANPHAP), vukhi_kiemton (KIEMTON), vukhi_satthu (ANHSAT), vukhi_duoctien (DUOCTIEN), vukhi_bathe (BATHE).
- Rương báu và chìa khóa: Chìa khóa key_vote (placeholder excellentcrates_keys_vote) giá 1 điểm shopvote trong TurtleTop; khu vực rương báu /warp crate (qua lệnh tắt /ruongbau).
- Khu vực và thế giới (world): World tutorial với 3 điểm dịch chuyển trong dialogue.sk gồm (-25.3, 68, 41.5 yaw 90) sau ChonMonPhai, (-34.25, 68, 78.5 yaw 90) sau CanhGioi, và (146, 136, -87.5 yaw -180) khi TutorialDone; các bãi/khu vực warp K1, K2, K3, K4, K5 (qua /K1 đến /K5).
- Vật phẩm, thú cưng và tiền tệ liên quan: Gói quà khởi đầu chạy lệnh pet give <player> 0 max 6 (thông báo trong game ghi 4 hoặc 5 Linh Thú cấp E tối đa Lv.Max); phí tẩy điểm thuộc tính là 200 Linh thạch; thưởng hoàn thành CanhGioi và TutorialDone mỗi mốc 2000 đơn vị tiền tệ; hiệu ứng hình ảnh <glyph:impact_frame_1>, <glyph:impact_frame_2> và âm thanh sfx.dialogue.

## 6. Liên Kết Hệ Sinh Thái Plugin
- DeluxeMenus: Mở các GUI menu worldboss_menu, vukhi_vanphep, vukhi_kiemton, vukhi_satthu, vukhi_duoctien, vukhi_bathe qua lệnh console dm open.
- MMOCore và MMOItems: Đọc placeholder mmocore_class_id để phân loại môn phái (VANPHAP, KIEMTON, ANHSAT, DUOCTIEN, BATHE, HUMAN), gọi mmocore admin reset attributes <player> -reallocate để tẩy điểm, và tự động chạy mi reload sau 40 ticks khi Skript khởi động.
- Vault và Economy: Đọc số dư qua placeholder vault_eco_balance_fixed, thu 200 Linh thạch khi tẩy điểm (/taydiem) và tặng 2000 Linh thạch trong các bước tutorial (CanhGioi, TutorialDone).
- LuckPerms: Gán quyền tutien.nhanlinhthu.claimed qua lệnh lp user <player> permission set khi nhận linh thú khởi đầu.
- TurtleTop và ExcellentCrates: Đọc và trừ điểm qua placeholder turtletop_player_point_shopvote / lệnh turtletop remove, cộng điểm qua turtletop add, kiểm tra và trao chìa khóa vote qua excellentcrates_keys_vote và lệnh excellentcrates key give <name> key_vote 1.
- SuperiorSkyblock2, Pet, Resource Pack và các plugin tiện ích khác: Nhắc lệnh đảo /is, /is panel; trao linh thú khởi đầu qua pet give <player> 0 max 6 và mở kho /pet; sử dụng âm thanh tùy chỉnh sfx.dialogue và glyph impact_frame_1, impact_frame_2; chuyển hướng đến /thanthong, /monphai, /rebirth, /trash, /canhgioi, /daothong, /ti tuyen, /premiumshop, /sb, /warp K1-K5 và /warp crate.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi logic nghiêm trọng trong dialogue.sk dòng 78: Nhánh TutorialDone dùng "execute player command \"eco give %{_p}% 2000\"" thay vì "execute console command". Nếu người chơi không có quyền eco give thì không nhận được 2000 tiền thưởng, còn nếu cấu hình quyền bị hở thì dễ lộ quyền eco give. Cần đổi lại thành execute console command như dòng 62.
- Tồn tại nhánh thoại thô tục/thử nghiệm chưa dọn trong dialogue.sk (dòng 87-89): Nhánh "NedaHirofumi" gửi tin nhắn thô tục với âm thanh sfx.dialogue volume 10. Nên xóa bỏ trước khi vận hành hoặc đóng gói thương mại.
- Thông báo không nhất quán trong nhanlinhthu.sk: Lệnh thực thi là "pet give %{_p}% 0 max 6", nhưng dòng 13 và 27 báo "4 Linh Thú cấp E tối đa", dòng 32 lại báo "5 Linh Thú cấp E tối đa". Đồng thời script vừa lưu biến CSV {nhanlinhthu.claimed::%{_id}%} (9.805 dòng trong variables.csv) vừa check permission tutien.nhanlinhthu.claimed qua LuckPerms, gây dư thừa dữ liệu trên file CSV.
- Rủi ro tự động reload trong core.sk: Sự kiện "on skript start" chờ 40 ticks rồi chạy "mi reload". Việc reload MMOItems sau khi server vừa khởi động có thể gây lag spike hoặc xung đột dữ liệu nếu các plugin phụ thuộc đang tải dang dở; ngoài ra việc ép chạy /skript reload thủ công cũng sẽ kích hoạt lại lệnh này.
- Rủi ro hiệu năng và vận hành lưu trữ: variables.csv đã dài 9.811 dòng và config.sk đặt backups to keep: -1 (không bao giờ xóa backup mỗi 2 giờ), lâu dài sẽ làm phình thư mục plugins/Skript/backups và chậm khi đọc/ghi file CSV. Cần cân nhắc giới hạn backups to keep hoặc chuyển sang SQLite, đồng thời kiểm tra player name regex pattern ([a-zA-Z0-9_]{1,16}) nếu server hỗ trợ người chơi Bedrock qua Geyser có tiền tố dấu chấm.
- Kiểm tra lại điều kiện fallback và tên lệnh trong một số script: core.sk kiểm tra /chonvukhi khi mmocore_class_id là VANPHAP, KIEMTON, ANHSAT, DUOCTIEN, BATHE, HUMAN nhưng không có nhánh else mặc định cho trường hợp class khác hoặc placeholder lỗi; shopvote_key.sk đặt metadata tag shopvote_key_checkout nhưng nếu bước trừ điểm thất bại (dòng 34-37) hoặc phát chìa cần đối soát (dòng 47), tag này không bị xóa ngay mà chỉ hết tác dụng sau 5 giây (vì check difference < 5 seconds), tuy an toàn chống spam nhưng cần hướng dẫn admin xử lý log "[ShopVote] Key delivery needs review".
- Vi phạm quy tắc clean-room / bản địa hóa nếu tái sử dụng: Toàn bộ 6 script đều sử dụng tiếng Việt và tham chiếu trực tiếp đến tên thương hiệu/plugin cũ như TurtleTop (turtletop_player_point_shopvote) và TuTienCore trong chú thích votepoints_bridge.sk.
