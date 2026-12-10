# Kênh Báo Cáo Plugin: ConsoleSpamFixReborn (server2_01e721c5)

- **Mã kênh (Unit ID)**: `consolespamfixreborn`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ConsoleSpamFixReborn-1.12.0.jar`
- **Nhóm chức năng**: Quản trị hệ thống và lọc log console (Utility / Console Log Filter)
- **Trạng thái**: Đang hoạt động với cấu hình lọc log tùy chỉnh cho server TuTien Skyblock (có dấu hiệu từng bị lỗi đọc descriptor JAR khi trích xuất metadata).

## 1. Vai Trò & Tóm Tắt
Plugin tiện ích lọc và ẩn các dòng thông báo gây nhiễu trên console và file log server (bản ConsoleSpamFixReborn-1.12.0.jar, dung lượng 798801 bytes, thư mục cấu hình chỉ có 1 file là config.yml với tổng dung lượng 1539 bytes).

## 2. Dùng Cho Việc Gì Trong Gameplay
ConsoleSpamFixReborn không tạo ra tính năng gameplay trực tiếp cho người chơi. Trong server TuTien Skyblock, plugin này đóng vai trò công cụ hậu trường giúp admin làm sạch màn hình console và giảm dung lượng file log bằng cách chặn các dòng cảnh báo hoặc lỗi lặp lại từ những plugin khác (cụ thể là spam lệnh NotQuests từ TuTienCore và cảnh báo trùng UUID hitbox của demon_knight trong ModelEngine).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Lọc ẩn thông báo console và file log theo chuỗi con (Messages-To-Hide-Filter.contains) với 3 bộ lọc đang hoạt động: 'java.lang.ClassCastException', 'Failed to dispatch NotQuests trigger command', và 'Entity uuid already exists'.
- Lọc ẩn thông báo theo biểu thức chính quy (Messages-To-Hide-Filter.regex) hiện đang giữ 2 mẫu mặc định của plugin là '^Third example message$' và '^\\[.*\\] Fourth example message$'.
- Cấu hình thông báo phản hồi trong chat khi thực thi lệnh (ChatMessages): NoPermission ('[System] You don''t have permission!'), CmdHelp ('[System] &cAvailable commands:&6 /csf reload'), và CmdReload ('[System] Config reload complete!').
- Phiên bản cấu hình đang sử dụng trong config.yml là _config-version: 2 (hỗ trợ Bukkit/Folia và các fork như Purpur).

## 4. Lệnh & Quyền Chính
- Lệnh quan sát được trong config.yml (mục ChatMessages.CmdHelp): /csf reload (dùng để tải lại cấu hình config.yml mà không cần khởi động lại server).
- Thông tin lệnh chi tiết và danh sách permission trong JAR không đọc được do trình trích xuất báo lỗi khi đọc jar_descriptor (error: unpack requires a buffer of 32 bytes, permissions_count: 0, commands: {}). Cần kiểm tra trực tiếp file plugin.yml bên trong ConsoleSpamFixReborn-1.12.0.jar nếu muốn xác minh node quyền cụ thể.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Plugin này là công cụ lọc log console, dữ liệu thực tế (config.yml) không chứa vật phẩm, rương, tỷ lệ rơi, menu GUI, thế giới, hay shop nào.
- Thực thể/quái duy nhất được nhắc tới trong chú thích của admin là 'demon_knight' (model hitbox trong ModelEngine gây cảnh báo trùng UUID).

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore: Ẩn thông báo lỗi 'Failed to dispatch NotQuests trigger command' phát sinh do TuTienCore gọi cứng lệnh trigger của NotQuests trong khi server không cài plugin NotQuests.
- ModelEngine (và Moonrise trên Purpur 1.21.11): Ẩn cảnh báo 'Entity uuid already exists' phát sinh từ hitbox của quái hoặc model 'demon_knight' bị trùng UUID.
- Không có kết nối API trực tiếp hay hook Gameplay nào được khai báo trong jar_descriptor (depend và softdepend rỗng do lỗi đọc JAR). Plugin hoạt động độc lập ở tầng log/console của server.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro che giấu lỗi nghiêm trọng: Bộ lọc contains đang chặn toàn bộ chuỗi 'java.lang.ClassCastException'. Đây là một ngoại lệ Java phổ biến khi ép kiểu sai hoặc xung đột phiên bản API/plugin. Chặn chung như vậy sẽ khiến admin không phát hiện được stacktrace lỗi thực sự của các plugin khác trên Purpur 1.21.11. Nên thu hẹp bộ lọc thành tên class hoặc thông điệp lỗi cụ thể thay vì chặn toàn bộ ClassCastException.
- Còn sót mẫu mặc định: Phần Messages-To-Hide-Filter.regex vẫn để nguyên 2 dòng ví dụ mặc định ('^Third example message$' và '^\\[.*\\] Fourth example message$'). Tuy không gây hại lớn nhưng nên xóa bỏ để gọn config và tránh chạy regex thừa trên mỗi dòng log.
- Rủi ro tương thích và thiếu dữ liệu descriptor: File ConsoleSpamFixReborn-1.12.0.jar gặp lỗi 'unpack requires a buffer of 32 bytes' khi trích xuất thông tin JAR, nên không xác minh được plugin.yml, phiên bản Java/API mục tiêu hay quyền mặc định từ JAR. Ngoài ra, việc dùng bộ lọc ẩn lỗi 'Failed to dispatch NotQuests trigger command' và 'Entity uuid already exists' chỉ là giải pháp tạm thời che giấu triệu chứng, không xử lý tận gốc nguyên nhân trong TuTienCore và ModelEngine (demon_knight).
- Thông báo lệnh CmdHelp dùng mã màu '&c' và '&6', còn NoPermission và CmdReload để chữ trắng mặc định với tiền tố '[System]' bằng tiếng Anh. Cần kiểm tra kỹ quyền sử dụng lệnh /csf reload để đảm bảo chỉ admin mới chạy được.
