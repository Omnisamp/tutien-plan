# Kênh Báo Cáo Plugin: PlugManX (server2_01e721c5)

- **Mã kênh (Unit ID)**: `plugmanx`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `PlugManX-3.0.4.jar`
- **Nhóm chức năng**: Quản trị hệ thống và quản lý vòng đời plugin (System Administration / Plugin Management)
- **Trạng thái**: Hoạt động với cấu hình gần như mặc định (auto-load/auto-unload/auto-reload đang tắt), nhưng tồn tại rủi ro vận hành cao nếu dùng hot-reload/unload trên môi trường Purpur 1.21.11 và các plugin Skyblock/TuTien lưu trạng thái phức tạp.

## 1. Vai Trò & Tóm Tắt
PlugManX (PlugManX-3.0.4.jar) là plugin quản trị kỹ thuật dùng để quản lý trạng thái hoạt động, tra cứu lệnh và kiểm tra phiên bản của các plugin khác trên máy chủ Purpur 1.21.11, không phục vụ tính năng gameplay cho người chơi.

## 2. Dùng Cho Việc Gì Trong Gameplay
PlugManX không tham gia vào gameplay của người chơi trên cụm TuTien Skyblock. Đây là plugin tiện ích dành riêng cho quản trị viên (Admin/Dev/Operator) để quản lý vòng đời plugin ngay khi server đang chạy (hot-load, unload, reload, restart, bật/tắt plugin), tra cứu thông tin plugin, kiểm tra phiên bản qua Spigot và tìm xung đột lệnh giữa các plugin mà không cần khởi động lại toàn bộ máy chủ Purpur 1.21.11.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản jar cài đặt: PlugManX-3.0.4.jar (kích thước 265,383 bytes) kèm thư mục cấu hình plugins/PlugManX gồm 8 tệp .yml (tổng 33,666 bytes), version cấu hình số 3.
- Danh sách bỏ qua (ignored-plugins): PlugMan, PlugManX, PlugManBungee, ViaVersion, ViaBackwards, ViaRewind, ProtocolSupport, ProtocolLib. Các plugin này bị chặn khỏi thao tác enable, disable, restart, load, reload và unload để tránh sập mạng gói tin hoặc mất quyền điều khiển chính PlugManX.
- Cảnh báo xóa lệnh lỗi (notify-on-broken-command-removal: true): Bật thông báo khi quá trình gỡ lệnh khỏi command map gặp vấn đề.
- Cảnh báo Paper plugin (showPaperWarning: true): Bật cảnh báo khi gặp plugin định dạng Paper, kèm thông báo lỗi error.paper-plugin trong messages.yml xác nhận PlugManX không hỗ trợ nạp hoặc gỡ Paper plugin.
- Tự động theo dõi thư mục (auto-load, auto-unload, auto-reload): Cả ba tính năng đều đang tắt (enabled: false), chu kỳ kiểm tra mặc định nếu bật là check-every-seconds: 10.
- Ngôn ngữ và thông báo: messages.yml dùng tiếng Anh mặc định với prefix '&7[&aPlugMan&7] ', đồng thời tồn tại 6 tệp bản dịch sẵn trong thư mục messages/ gồm tiếng Trung giản thể (messages_cn.yml), Đức (messages_de.yml), Tây Ban Nha (messages_es.yml), Nhật (messages_jp.yml), Nga (messages_ru.yml) và Trung phồn thể (messages_tw.yml). Không có bản dịch tiếng Việt.

## 4. Lệnh & Quyền Chính
- Lưu ý kỹ thuật: tệp plugin.yml bên trong PlugManX-3.0.4.jar bị lỗi giải nén khi trích xuất ("unpack requires a buffer of 32 bytes"), do đó danh sách permission node chính xác trong jar chưa được xác nhận từ dữ liệu thô. Dưới đây là danh sách lệnh được ghi nhận thực tế trong tệp plugins/PlugManX/messages.yml (placeholder {0} đại diện cho tên lệnh chính, mặc định là /plugman):
- /plugman help: Hiển thị bảng hướng dẫn các lệnh của plugin.
- /plugman list [-v]: Liệt kê toàn bộ plugin đang cài đặt trên server, tùy chọn -v để hiển thị kèm phiên bản.
- /plugman dump: Xuất danh sách tên và phiên bản các plugin ra tệp (theo messages_cn.yml là tệp versions.txt).
- /plugman info <plugin>: Xem thông tin chi tiết của một plugin gồm phiên bản, tác giả, trạng thái, depends và softdepends.
- /plugman usage <plugin>: Liệt kê các lệnh mà một plugin đã đăng ký với server.
- /plugman lookup <command>: Tra cứu xem một lệnh cụ thể đang được đăng ký bởi plugin nào.
- /plugman enable <plugin|all>: Bật một plugin hoặc toàn bộ plugin.
- /plugman disable <plugin|all>: Tắt một plugin hoặc toàn bộ plugin (ngoại trừ PlugMan và các plugin nằm trong danh sách ignored-plugins).
- /plugman restart <plugin|all>: Khởi động lại một plugin hoặc toàn bộ plugin.
- /plugman load <plugin>: Nạp và bật một tệp plugin mới từ thư mục plugins mà không cần khởi động lại server.
- /plugman reload <plugin|all>: Tải lại một plugin hoặc toàn bộ plugin.
- /plugman unload <plugin>: Gỡ nạp một plugin khỏi bộ nhớ runtime của server.
- /plugman check <plugin|all> [-f]: Kiểm tra phiên bản plugin so với dữ liệu Spigot Resource xem có bản cập nhật mới hay không, tùy chọn -f để xuất kết quả ra tệp khi kiểm tra all.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương quà/crates, tỷ lệ rơi (drop rates), menu giao diện (GUI), thế giới (worlds), quái vật (mobs) hay cửa hàng (shops) trong dữ liệu cấu hình của PlugManX. Toàn bộ 8 tệp .yml chỉ phục vụ cấu hình quy tắc bỏ qua plugin, cơ chế auto-load/unload/reload và bản dịch thông báo dạng chat/console.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Kết nối trực tiếp trong config.yml: Khai báo danh sách ignored-plugins gồm ViaVersion, ViaBackwards, ViaRewind, ProtocolSupport, ProtocolLib và các biến thể PlugMan/PlugManX/PlugManBungee để ngăn thao tác hot-reload/unload làm hỏng tầng giao thức mạng.
- Kiểm tra chéo trong snapshot plugins của server2_01e721c5: Không tìm thấy plugin nào khác tham chiếu tới "plugman" trong các tệp cấu hình thuộc /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins.
- Phạm vi tác động lên cụm TuTien Skyblock (SuperiorSkyblock2, TuTien, Turtle, Rozen): PlugManX có thể gọi API quản lý plugin của Bukkit/Spigot đối với các plugin kể trên vì chúng không nằm trong ignored-plugins, tuy nhiên không có tích hợp gameplay hay API chuyên biệt nào giữa PlugManX với các plugin này.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro trích xuất jar_descriptor: Khi đọc PlugManX-3.0.4.jar, công cụ phân tích gặp lỗi "unpack requires a buffer of 32 bytes", khiến plugin.yml/paper-plugin.yml, danh sách lệnh gốc và permission node không đọc được từ file jar. Cần kiểm tra toàn vẹn tệp jar hoặc trích xuất lại plugin.yml trước khi đánh giá phân quyền chi tiết.
- Rủi ro ClassLoader và rò rỉ bộ nhớ khi hot-reload/unload trên Purpur 1.21.11: Các plugin lớn của cụm như SuperiorSkyblock2, TuTien, Turtle, Rozen thường giữ tham chiếu luồng async, kết nối database (SQLite/MySQL), listener và cache đảo/người chơi. Dùng /plugman reload hoặc /plugman unload trên server đang có người chơi rất dễ gây rò rỉ ClassLoader, lỗi đồng bộ dữ liệu người chơi hoặc treo thread.
- Hạn chế với Paper Plugin: Thông báo trong messages.yml và cơ chế showPaperWarning: true xác nhận PlugManX không hỗ trợ nạp/gỡ các plugin sử dụng paper-plugin.yml trên Purpur 1.21.11.
- Thiếu danh sách bảo vệ cho plugin lõi của cụm: Trong ignored-plugins hiện chỉ có các plugin protocol (ViaVersion, ProtocolLib...) mà chưa bổ sung các plugin quan trọng không nên reload nóng như SuperiorSkyblock2, TuTien, LuckPerms, Vault hoặc các plugin kết nối cơ sở dữ liệu. Nếu admin gõ nhầm /plugman reload all hoặc /plugman disable all, server có thể gặp sự cố nghiêm trọng.
- Rủi ro bảo mật nếu phân quyền sai: Vì PlugManX cho phép load tệp .jar mới từ thư mục plugins và tắt/bật plugin khác, nếu tài khoản hoặc nhóm quyền bị rò rỉ quyền plugman.load/reload/disable/unload, kẻ xấu có thể vô hiệu hóa plugin bảo vệ hoặc nạp mã độc. Cần xác minh chặt chẽ trong LuckPerms rằng chỉ Console/Owner mới có quyền dùng các lệnh này.
- Lỗi nhỏ trong messages.yml: Dòng 39 trong messages.yml dùng dấu nháy kép kèm văn bản mặc định của plugin, còn config.yml để nguyên mặc định không tùy biến thêm ngoài giá trị chuẩn. Các tính năng auto-load, auto-unload, auto-reload đang tắt là an toàn, nên tiếp tục giữ false trên môi trường production.
