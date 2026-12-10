# Kênh Báo Cáo Plugin: BungeeGuard (server2_01e721c5)

- **Mã kênh (Unit ID)**: `bungeeguard`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Bảo mật kết nối và chống giả mạo Proxy (Proxy Security)
- **Trạng thái**: Chỉ có thư mục cấu hình trong snapshot (plugin_dir_only, gồm 1 file config.yml dung lượng 1095 bytes), không có file JAR hay jar_descriptor trong dữ liệu kiểm tra.

## 1. Vai Trò & Tóm Tắt
Plugin bảo mật tầng mạng (nhánh BungeeGuard+) hoạt động trên server backend Purpur 1.21.11, chuyên kiểm tra token bí mật trong dữ liệu bắt tay (handshake) do proxy gửi kèm để chặn kết nối trực tiếp bỏ qua proxy và ngăn chặn khai thác giả mạo UUID.

## 2. Dùng Cho Việc Gì Trong Gameplay
BungeeGuard không tạo ra vật phẩm, kỹ năng hay tính năng chơi trực tiếp, mà đóng vai trò lá chắn bảo vệ toàn bộ dữ liệu gameplay của server TuTien Skyblock. Vì backend chạy ở chế độ offline nội bộ (online-mode là false, bungeecord là true), nếu không có token xác thực từ proxy, kẻ xấu có thể kết nối thẳng vào cổng backend để giả mạo UUID và tên nhân vật của admin hoặc người chơi khác, từ đó chiếm quyền điều hành, phá đảo SuperiorSkyblock2, đánh cắp tiến trình TuTien, vật phẩm và tiền tệ.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- allowed-tokens: Đã cấu hình 1 chuỗi token xác thực duy nhất để đối chiếu khi proxy chuyển tiếp kết nối vào server backend (giá trị token được ẩn theo quy tắc bảo mật).
- no-data-kick-message: Cấu hình thông báo ngắt kết nối gồm 7 dòng khi client kết nối trực tiếp vào cổng backend mà không có dữ liệu chuyển tiếp từ proxy (mặc định tiếng Anh, tiêu đề [BungeeGuard], nhắc cài đặt BungeeGuard+ trên toàn bộ server và trỏ tới docs.nickuc.com/bungeeguard).
- invalid-token-kick-message: Cấu hình thông báo ngắt kết nối gồm 7 dòng khi kết nối có dữ liệu chuyển tiếp nhưng không kèm token hợp lệ trong gói tin handshake (mặc định tiếng Anh, cảnh báo token từ proxy không được backend chấp nhận).
- verbose: Đặt giá trị false, tắt việc in chi tiết lỗi xác thực ra console trong quá trình vận hành bình thường.

## 4. Lệnh & Quyền Chính
- Trong dữ liệu trích xuất và file plugins/BungeeGuard/config.yml không khai báo danh sách lệnh hay quyền hạn nào.
- Do jar_name và jar_descriptor đều là null trong snapshot, không đọc được plugin.yml của BungeeGuard+ để xác nhận các lệnh quản trị (nếu có) như lệnh reload cấu hình hoặc quyền tương ứng.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương quà, tỷ lệ rơi đồ, menu giao diện, thế giới, quái vật hay cửa hàng nào được cấu hình trong plugins/BungeeGuard/config.yml vì đây là plugin bảo mật tầng kết nối.
- Màn hình thông báo ngắt kết nối no-data-kick-message gồm 7 dòng: dòng 1 là '&4[BungeeGuard]', dòng 2 trống, dòng 3 là '&fPlease install &aBungeeGuard+ &fon all servers', dòng 4 là '&fto finish securing your proxy setup.', dòng 5 trống, dòng 6 chứa chữ 'More information:' dùng mã màu cũ loại 7 thay vì '&7', dòng 7 là '&bdocs.nickuc.com/bungeeguard'.
- Màn hình thông báo ngắt kết nối invalid-token-kick-message gồm 7 dòng: dòng 1 là '&4[BungeeGuard]', dòng 2 trống, dòng 3 là '&cThe token sent by proxy server is not allowed by this backend server.', dòng 4 trống, dòng 5 chứa chữ 'More information:' dùng mã màu cũ loại 7 thay vì '&7', dòng 6 là '&bdocs.nickuc.com/bungeeguard' (được định nghĩa theo danh sách dòng từ khóa này trong config.yml).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Tích hợp trực tiếp với cấu hình mạng backend: spigot.yml đang bật settings.bungeecord là true, server.properties đặt online-mode là false, và config/paper-global.yml đặt proxies.bungee-cord.online-mode là true trong khi proxies.velocity.enabled là false.
- Trong thư mục plugins của snapshot có sự hiện diện của thư mục ProtocolLib, thường là thư viện phụ thuộc hoặc thành phần hỗ trợ xử lý gói tin handshake cho BungeeGuard+ trên các server nhánh Spigot/Paper.
- Phụ thuộc bắt buộc vào proxy tuyến đầu (BungeeCord hoặc Velocity dùng lớp tương thích BungeeCord) phải cài đặt BungeeGuard+ cùng bộ token khớp với allowed-tokens thì người chơi mới vào được cụm TuTien Skyblock (SuperiorSkyblock2, TuTien, Turtle, Rozen).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu file JAR trong dữ liệu kiểm tra (jar_name và jar_descriptor đều là null): Cần kiểm tra lại trên máy chủ thực tế xem file JAR của BungeeGuard+ có đang tồn tại và được nạp thành công khi Purpur 1.21.11 khởi động hay không. Nếu server bật bungeecord là true và online-mode là false mà thiếu plugin này hoặc thiếu tường lửa chặn cổng backend, toàn bộ cụm server sẽ mở toang lỗ hổng giả mạo tài khoản.
- Độ dài token trong allowed-tokens hiện tại chỉ có 12 ký tự: Độ dài này khá ngắn so với mức khuyến nghị an toàn cho khóa bí mật giao tiếp giữa proxy và backend (nên dùng chuỗi ngẫu nhiên từ 32 đến 64 ký tự). Ngoài ra cần thay mới token định kỳ nếu file cấu hình từng được sao lưu hoặc chia sẻ cho nhiều người.
- Thông báo kick vẫn giữ nguyên bản tiếng Anh mặc định và làm lộ thông tin hạ tầng: Dòng nhắc cài đặt BungeeGuard+ và đường dẫn tài liệu docs.nickuc.com/bungeeguard vô tình tiết lộ cơ chế bảo vệ cho người lạ hoặc kẻ tấn công. Đồng thời phong cách chưa đồng bộ với các thông báo tiếng Việt theo chủ đề tu tiên trong spigot.yml, và trong config.yml đang dùng lẫn lộn mã màu '&' với ký tự mã màu cũ ở dòng More information.
- Kiến trúc chuyển tiếp cũ (BungeeCord legacy forwarding): config/paper-global.yml cho thấy Velocity modern forwarding đang tắt (proxies.velocity.enabled là false) và dùng bungee-cord forwarding. Nếu cụm đang chạy proxy Velocity, nên cân nhắc chuyển sang Velocity modern forwarding (dùng secret gốc của Paper/Velocity) để giảm phụ thuộc vào plugin trung gian trên backend, còn nếu giữ BungeeCord thì bắt buộc phải kết hợp thêm quy tắc tường lửa (iptables/UFW) chỉ cho phép IP của proxy kết nối tới cổng server backend.
- Cấu hình verbose đang tắt (false): Phù hợp để tránh rác log console khi vận hành ổn định, tuy nhiên cần tạm thời chuyển sang true nếu phát hiện người chơi hợp lệ bị kick nhầm hoặc cần điều tra các đợt dò quét token từ bên ngoài.
