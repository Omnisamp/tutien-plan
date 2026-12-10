# Kênh Báo Cáo Plugin: UUIDView (server2_01e721c5)

- **Mã kênh (Unit ID)**: `uuidview`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `UUIDView.jar`
- **Nhóm chức năng**: Tiện ích quản trị và tra cứu UUID (Admin Utility)
- **Trạng thái**: Đã cài đặt tệp config.yml mặc định bằng tiếng Anh, nhưng phần đọc metadata từ file JAR thất bại với lỗi giải nén 32 bytes nên chưa xác nhận được phiên bản, tác giả và permission node chính xác.

## 1. Vai Trò & Tóm Tắt
UUIDView là plugin tiện ích siêu nhẹ (tệp UUIDView.jar nặng 9210 bytes, thư mục cấu hình chỉ chứa duy nhất tệp config.yml nặng 304 bytes) dùng để tra cứu mã UUID từ tên người chơi và tải lại cấu hình thông qua lệnh /uuidview.

## 2. Dùng Cho Việc Gì Trong Gameplay
Plugin không tham gia trực tiếp vào vòng lặp gameplay sinh tồn, TuTien hay Skyblock của server. Công dụng thực tế là hỗ trợ quản trị viên hoặc nhân sự vận hành tra cứu nhanh mã UUID của tài khoản người chơi ngay trong game, phục vụ việc đối chiếu hồ sơ dữ liệu đảo, kiểm tra tài khoản đổi tên hoặc xử lý khiếu nại và vi phạm.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình hiện tại chỉ gồm duy nhất 1 tệp plugins/UUIDView/config.yml (304 bytes, 6 dòng) với toàn bộ nội dung đang giữ nguyên tiếng Anh mặc định.
- message-no-permission: thông báo từ chối khi người dùng không đủ quyền hạn (You do not have permission to do this.).
- message-uuid: mẫu hiển thị kết quả tra cứu UUID bằng 2 placeholder %nickname% và %uuid% (định dạng %nickname% UUID: %uuid%).
- message-not-player: thông báo lỗi khi không tìm thấy người chơi theo tên được nhập (Player not found.).
- specify-player: thông báo nhắc người dùng nhập tên người chơi còn thiếu (Please specify a player name.).
- config-reloaded: thông báo xác nhận sau khi tải lại tệp cấu hình thành công (Config successfully reloaded.).
- command-usage: hướng dẫn cú pháp chuẩn khi nhập sai lệnh (Usage: /uuidview <command> <arg>).

## 4. Lệnh & Quyền Chính
- Lệnh ghi nhận trong config.yml (mục command-usage): /uuidview <command> <arg>.
- Các phản hồi trong config.yml cho thấy plugin có nhánh tải lại cấu hình (config-reloaded) và nhánh tra cứu UUID theo tên người chơi (specify-player, message-not-player, message-uuid).
- Danh sách lệnh con cụ thể, alias và permission node chưa thể trích xuất từ UUIDView.jar vì jar_descriptor báo lỗi: unpack requires a buffer of 32 bytes (commands trả về rỗng và permissions_count bằng 0).
- Plugin có cơ chế kiểm tra quyền hạn khi thực thi lệnh thông qua khóa cấu hình message-no-permission trong config.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm tùy chỉnh, rương phần thưởng (crates), bảng tỷ lệ rơi, menu giao diện GUI, thế giới riêng, quái vật tùy chỉnh hay cửa hàng (shop) nào trong dữ liệu của UUIDView. Toàn bộ cấu hình chỉ chứa 6 dòng thông báo dạng chat text.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không thể xác định danh sách depend hoặc softdepend của plugin do jar_descriptor của UUIDView.jar bị lỗi unpack requires a buffer of 32 bytes.
- Tìm kiếm toàn bộ thư mục plugins trong snapshot server2_01e721c5 không ghi nhận bất kỳ tệp cấu hình, menu hay kịch bản nào khác nhắc tới từ khóa uuidview.
- Về mặt vận hành gián tiếp, kết quả UUID lấy từ plugin này hỗ trợ quản trị viên đối chiếu dữ liệu người chơi trên các plugin lưu trữ theo UUID như SuperiorSkyblock2 hoặc hệ thống TuTien khi xử lý sự cố.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi jar_descriptor (unpack requires a buffer of 32 bytes) trên tệp plugins/UUIDView.jar (9210 bytes) cảnh báo tệp JAR có thể bị hỏng phần header ZIP, tải chưa trọn vẹn trong quá trình sao lưu hoặc đóng gói bất thường. Cần kiểm tra trực tiếp khả năng nạp plugin trên Purpur 1.21.11.
- Tệp config.yml đang sử dụng ký tự định dạng màu legacy trực tiếp trong file YAML thay vì ký hiệu ampersand (&) hay định dạng MiniMessage hiện đại, dễ gây lỗi hiển thị hoặc khó chỉnh sửa nếu mở bằng trình soạn thảo không đúng encoding.
- Chưa Việt hóa: toàn bộ 6 chuỗi thông báo trong config.yml vẫn ở tiếng Anh gốc, chưa đồng bộ ngôn ngữ với môi trường server TuTien Skyblock nếu dự định mở lệnh cho người chơi sử dụng.
- Không ghi nhận cấu hình giới hạn tần suất (cooldown) hay lưu trữ cache trong config.yml, đồng thời chưa kiểm chứng được permission node thực tế bên trong JAR và không thấy cấu hình cấp quyền riêng cho uuidview trong snapshot. Nếu lệnh tra cứu thực hiện truy vấn Mojang API đồng bộ khi tra tên người chơi offline, việc lạm dụng lệnh có thể gây giật lag luồng chính.
