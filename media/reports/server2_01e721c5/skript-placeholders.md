# Kênh Báo Cáo Plugin: skript-placeholders (server2_01e721c5)

- **Mã kênh (Unit ID)**: `skript-placeholders`
- **Loại**: `jar_only` | **JAR**: `skript-placeholders-1.7.0.jar`
- **Nhóm chức năng**: Skript Addon - Cầu nối PlaceholderAPI
- **Trạng thái**: Đang hoạt động dạng JAR (không có thư mục cấu hình riêng, được gọi trực tiếp trong 3 tệp script của Skript)

## 1. Vai Trò & Tóm Tắt
Addon cầu nối giúp Skript (Skript-2.12.2.jar) truy vấn trực tiếp các placeholder của PlaceholderAPI trên server TuTien Skyblock Purpur 1.21.11. Tệp plugins/skript-placeholders-1.7.0.jar hoạt động ở chế độ jar_only không cần thư mục cấu hình riêng và đang gánh phần kiểm tra điều kiện dữ liệu cho 3 script quan trọng: đổi chìa Vote, tẩy thuộc tính Linh thạch và chọn vũ khí theo môn phái.

## 2. Dùng Cho Việc Gì Trong Gameplay
Làm cầu nối đọc dữ liệu thời gian thực từ PlaceholderAPI trực tiếp bên trong các kịch bản Skript trên server TuTien Skyblock Purpur 1.21.11. Cụ thể, plugin phục vụ 3 luồng gameplay cốt lõi: đối soát đổi điểm Vote lấy chìa mở Rương Vote trong ShopVote, kiểm tra số dư Linh thạch khi người chơi bấm tẩy điểm thuộc tính trong giao diện MMOCore, và kiểm tra môn phái MMOCore để mở đúng giao diện chọn vũ khí tân thủ theo từng phái.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Dạng gói jar_only: chỉ tồn tại tệp plugins/skript-placeholders-1.7.0.jar (38,027 bytes), không có thư mục cấu hình plugins/skript-placeholders/ và không dùng tệp config riêng.
- Cung cấp biểu thức placeholder "<ten_placeholder>" for/from <player> trong Skript-2.12.2.jar, đang được gọi tại 4 vị trí trong 3 script thuộc plugins/Skript/scripts/.
- Trong plugins/Skript/scripts/shopvote_key.sk: đọc placeholder "turtletop_player_point_shopvote" và "excellentcrates_keys_vote" trước và sau 1 tick để đối soát giao dịch đổi điểm Vote lấy chìa khóa.
- Trong plugins/Skript/scripts/mmocore_taythuoctinh.sk: đọc placeholder "vault_eco_balance_fixed" rồi ép kiểu integer để kiểm tra số dư Linh thạch trước khi tẩy điểm thuộc tính MMOCore.
- Trong plugins/Skript/scripts/core.sk: đọc placeholder "mmocore_class_id" để xác định môn phái hiện tại và mở đúng menu chọn vũ khí tương ứng.
- Không phát hiện placeholder chiều ngược lại dạng %skript_...% trong các tệp cấu hình thuộc thư mục plugins/.

## 4. Lệnh & Quyền Chính
- Tệp skript-placeholders-1.7.0.jar không khai báo lệnh hay permission người chơi riêng trong snapshot (jar_descriptor lỗi "unpack requires a buffer of 32 bytes" nên chưa đọc được plugin.yml bên trong JAR).
- Lệnh Skript sử dụng cú pháp của skript-placeholders: /shopvotekeyexchange <player> (executable by: console, trong plugins/Skript/scripts/shopvote_key.sk).
- Lệnh Skript sử dụng cú pháp của skript-placeholders: /taydiem [<player>] (permission: admin, trong plugins/Skript/scripts/mmocore_taythuoctinh.sk).
- Lệnh Skript sử dụng cú pháp của skript-placeholders: /chonvukhi [<player>] (permission: admin, kiểm tra thêm permission dachonvukhi của người chơi mục tiêu, trong plugins/Skript/scripts/core.sk).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- ShopVote và Rương Vote (plugins/DeluxeMenus/gui_menus/shopvote.yml + plugins/Skript/scripts/shopvote_key.sk): vật phẩm Chìa Vote (TRIPWIRE_HOOK, slot 22) có giá 1 điểm Vote (turtletop_player_point_shopvote), khi bấm trái sẽ chạy /shopvotekeyexchange %player_name% để trừ 1 điểm shopvote và trao 1 chìa key_vote dùng cho Rương Vote (CHEST, slot 40, hiển thị số chìa qua excellentcrates_keys_vote). Có khóa metadata shopvote_key_checkout trong 5 giây và kiểm tra lại số điểm, số chìa sau 1 tick.
- Tẩy điểm thuộc tính MMOCore (plugins/MMOCore/gui/attribute-view.yml + plugins/Skript/scripts/mmocore_taythuoctinh.sk): trong menu "Thuộc tính | MineRua.com" (27 slot), nút "Tẩy thuộc tính" (taydiem, vật phẩm CAULDRON, slot 4) gọi /taydiem %player_name%. Kịch bản kiểm tra vault_eco_balance_fixed >= 200 Linh thạch, nếu đủ sẽ reset toàn bộ điểm thuộc tính MMOCore và trừ 200 Linh thạch.
- Chọn vũ khí theo môn phái (plugins/Skript/scripts/core.sk + plugins/DeluxeMenus/gui_menus/vukhi_*.yml): lệnh /chonvukhi đọc mmocore_class_id để điều hướng mở menu DeluxeMenus tương ứng gồm VANPHAP -> vukhi_vanphep, KIEMTON -> vukhi_kiemton, ANHSAT -> vukhi_satthu, DUOCTIEN -> vukhi_duoctien, BATHE -> vukhi_bathe; nếu là HUMAN thì nhắc người chơi chọn môn phái trước, và chặn nếu đã có quyền dachonvukhi.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Skript (Skript-2.12.2.jar): nền tảng thực thi các tệp .sk sử dụng biểu thức placeholder "..." for/from của skript-placeholders.
- PlaceholderAPI: cung cấp dữ liệu placeholder thực tế cho 4 biến được Skript truy vấn.
- TurtleTop: cung cấp placeholder turtletop_player_point_shopvote và xử lý lệnh turtletop remove <player> shopvote 1 trong shopvote_key.sk.
- ExcellentCrates: cung cấp placeholder excellentcrates_keys_vote và xử lý lệnh excellentcrates key give <player> key_vote 1 trong shopvote_key.sk.
- Vault: cung cấp placeholder vault_eco_balance_fixed và lệnh eco take <player> 200 trong mmocore_taythuoctinh.sk.
- MMOCore: cung cấp placeholder mmocore_class_id trong core.sk, tích hợp nút taydiem tại plugins/MMOCore/gui/attribute-view.yml và lệnh mmocore admin reset attributes <player> -reallocate.
- DeluxeMenus: menu plugins/DeluxeMenus/gui_menus/shopvote.yml gọi /shopvotekeyexchange %player_name%; các menu vukhi_vanphep.yml, vukhi_kiemton.yml, vukhi_satthu.yml, vukhi_duoctien.yml, vukhi_bathe.yml được mở từ /chonvukhi và cấp quyền dachonvukhi khi chọn.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Tình trạng không có thư mục plugins/skript-placeholders/ là bình thường đối với skript-placeholders, tuy nhiên bộ trích xuất snapshot gặp lỗi "unpack requires a buffer of 32 bytes" khi đọc header ZIP của skript-placeholders-1.7.0.jar nên chưa kiểm chứng được plugin.yml bên trong JAR. Cần kiểm tra startup log trên Purpur 1.21.11 để chắc chắn skript-placeholders 1.7.0 tương thích hoàn toàn với Skript 2.12.2 và PlaceholderAPI.
- Rủi ro phụ thuộc chuỗi placeholder: nếu PlaceholderAPI hoặc các expansion TurtleTop, ExcellentCrates, Vault, MMOCore chưa tải xong hoặc lỗi trả về chuỗi rỗng, các lệnh /shopvotekeyexchange, /taydiem và /chonvukhi sẽ không lấy được giá trị, dẫn đến từ chối giao dịch hoặc không mở được menu vũ khí.
- Lỗi tiềm ẩn ép kiểu và tham số tùy chọn: trong mmocore_taythuoctinh.sk, biểu thức placeholder "vault_eco_balance_fixed" from {_p} parsed as integer sẽ trả về rỗng nếu Vault expansion trả về chuỗi có dấu phân cách hàng nghìn; đồng thời /taydiem [<player>] và /chonvukhi [<player>] để tham số người chơi là tùy chọn nên nếu admin gọi thiếu tên người chơi thì {_p} sẽ rỗng.
- Rủi ro đồng bộ 1 tick trong shopvote_key.sk: script chỉ chờ 1 tick sau khi chạy lệnh turtletop remove và excellentcrates key give để kiểm tra đối soát lại qua placeholder; nếu plugin đích cập nhật dữ liệu bất đồng bộ chậm hơn 1 tick, người chơi sẽ nhận thông báo cần đối soát và console ghi log cảnh báo dù lệnh trừ điểm hoặc trao chìa có thể đã thực thi.
