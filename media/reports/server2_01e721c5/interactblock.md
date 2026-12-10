# Kênh Báo Cáo Plugin: InteractBlock (server2_01e721c5)

- **Mã kênh (Unit ID)**: `interactblock`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `InteractBlock-1.0.0.jar`
- **Nhóm chức năng**: Tiện ích tương tác block và kích hoạt lệnh tại spawn
- **Trạng thái**: Đang hoạt động với 1 điểm tương tác duy nhất (ID '2') trong config.yml, nhưng file JAR không đọc được descriptor plugin.yml/paper-plugin.yml khi kiểm tra tự động.

## 1. Vai Trò & Tóm Tắt
InteractBlock (bản 1.0.0) là plugin nhẹ gán lệnh lên block cố định theo tọa độ. Trên server2_01e721c5, plugin này đóng vai trò điểm chạm vật lý tại spawn để người chơi bấm mở nhanh menu Vote Shop (/shopvote).

## 2. Dùng Cho Việc Gì Trong Gameplay
Dùng để biến một block vật lý tại khu vực spawn (tọa độ -27, 60, -64) thành nút bấm mở nhanh giao diện Vote Shop (/shopvote). Thay vì bắt người chơi phải gõ lệnh, người chơi chỉ cần bấm trực tiếp vào block bên dưới hologram 'Vote Shop' để mở menu đổi điểm Vote lấy Chìa Vote và mở Rương Vote.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Công cụ thiết lập (wand): vật phẩm BLAZE_ROD, tên hiển thị '&eInteract Wand'.
- Điểm tương tác ID '2': đặt tại thế giới spawn, tọa độ x: -27, y: 60, z: -64.
- Chế độ thực thi: executor: player, gọi lệnh shopvote khi người chơi tương tác với block.
- Hiệu ứng âm thanh phản hồi: sound: BLOCK_NOTE_BLOCK_PLING.
- Chống spam thao tác: cooldown-ms: 500 (500 mili-giây giữa các lần kích hoạt).

## 4. Lệnh & Quyền Chính
- Lệnh kích hoạt trong config.yml: shopvote (chạy dưới quyền player khi bấm vào block tại spawn, tọa độ -27, 60, -64).
- Vật phẩm công cụ quản trị (wand): BLAZE_ROD với tên '&eInteract Wand' dùng để chọn block và thiết lập điểm tương tác.
- Lệnh và quyền khai báo trong plugin.yml / paper-plugin.yml: không trích xuất được (commands: {}, permissions_count: 0) do lỗi đọc buffer 32 bytes từ file InteractBlock-1.0.0.jar.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm quản trị trong InteractBlock/config.yml: BLAZE_ROD tên '&eInteract Wand'.
- Menu liên kết từ lệnh shopvote (DeluxeMenus/gui_menus/shopvote.yml, 54 ô): gồm mục thông tin 'Điểm Vote' (ô 4, đầu người chơi), 'Chìa Vote' (ô 22, TRIPWIRE_HOOK, giá 1 điểm Vote), 'Rương Vote' (ô 40, CHEST, mở bằng 1 chìa Vote), nút 'Quay Lại' (ô 48, ARROW về main_menu), nút 'Đóng Menu' (ô 50, BARRIER).
- Hologram liên kết (FancyHolograms): 'voteshop' đặt tại spawn (-26.70, 62.13, -63.64) ngay trên block tương tác (-27, 60, -64).

## 6. Liên Kết Hệ Sinh Thái Plugin
- FancyHolograms (holograms.yml): hologram 'voteshop' đặt ngay phía trên block tại spawn (-26.70, 62.13, -63.64) với nội dung 'Vote Shop', 'Chọn loại chìa và số lượng.' và 'NHẤN ĐỂ MỞ - /shopvote'.
- DeluxeMenus (gui_menus/shopvote.yml): lệnh /shopvote mở giao diện 54 ô 'Shop Vote', cho phép đổi điểm lấy Chìa Vote hoặc mở Rương Vote.
- TurtleTop và Skript (shopvote_key.sk, votepoints_bridge.sk): lưu trữ điểm shopvote (%turtletop_player_point_shopvote%) và thực thi lệnh console shopvotekeyexchange khi người chơi mua chìa trong menu.
- ExcellentCrates: liên kết số lượng chìa qua placeholder %excellentcrates_keys_vote% tại nút mở Rương Vote trong menu /shopvote.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi kiểm tra file JAR: InteractBlock-1.0.0.jar (1,752,626 bytes) bị lỗi 'unpack requires a buffer of 32 bytes' khiến descriptor_type, main, authors, depend, commands và permissions đều rỗng. Cần kiểm tra lại tính toàn vẹn của file JAR hoặc xem plugin có bị đóng gói bất thường không.
- Dung lượng JAR bất thường so với chức năng: file JAR nặng hơn 1.75 MB trong khi chức năng cấu hình chỉ có 14 dòng config.yml (229 bytes). Nhiều khả năng plugin đã shade thêm thư viện ngoài (ví dụ Kotlin stdlib hoặc thư viện phụ trợ), cần xác minh nguồn gốc mã nguồn và tác giả.
- Mức độ tùy biến hạn chế trong config: chỉ có cấu hình wand và danh sách interactions theo tọa độ; không có file messages.yml hoặc các tùy chọn thông báo khi đang trong thời gian cooldown-ms: 500 hay thông báo thiếu quyền.
- Phụ thuộc cứng vào tọa độ spawn và lệnh /shopvote: nếu thay đổi kiến trúc spawn, đổi tên thế giới 'spawn', hoặc thay đổi lệnh mở của DeluxeMenus shopvote.yml, điểm tương tác tại (-27, 60, -64) sẽ không hoạt động đúng.
- Chỉ số ID trong config.yml bắt đầu từ '2' thay vì '1', cho thấy từng có điểm tương tác khác đã bị xóa bỏ trước đó. Cần kiểm tra xem còn sót hologram hay khu vực nào ở spawn từng gắn với ID '1' hay không.
