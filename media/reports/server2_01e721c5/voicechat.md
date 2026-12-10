# Kênh Báo Cáo Plugin: voicechat (server2_01e721c5)

- **Mã kênh (Unit ID)**: `voicechat`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `voicechat-bukkit-2.6.27.jar`
- **Nhóm chức năng**: Giao tiếp xã hội / Thoại gần theo vị trí (Proximity Voice Chat)
- **Trạng thái**: Đã cài đặt và chạy với cấu hình mặc định (chưa Việt hóa thông báo, chưa cấu hình voice_host cho môi trường proxy, chưa điền chuỗi hiển thị PlaceholderAPI).

## 1. Vai Trò & Tóm Tắt
Plugin voicechat (Simple Voice Chat bản Bukkit, file voicechat-bukkit-2.6.27.jar dung lượng 940342 byte) cung cấp hệ thống giao tiếp giọng nói theo khoảng cách thực tế (proximity voice chat) và trò chuyện theo nhóm (group voice chat) qua giao thức UDP cho máy chủ Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong server TuTien Skyblock, Simple Voice Chat đóng vai trò là kênh giao tiếp bằng giọng nói tùy chọn (không bắt buộc cài mod). Người chơi có cài mod Simple Voice Chat tương thích ở phía client có thể nói chuyện trực tiếp với người chơi khác đứng gần trong bán kính 48 block (hoặc thì thầm trong phạm vi 24 block) tại sảnh spawn, đảo Skyblock của SuperiorSkyblock2 hoặc khi đi phó bản/đánh boss, giúp phối hợp đội nhóm nhanh hơn so với gõ chat. Ngoài ra, tính năng nhóm thoại (enable_groups=true) cho phép thành viên cùng đảo hoặc tổ đội TuTien tạo phòng thoại riêng để nói chuyện dù đứng cách xa nhau hoặc ở khác thế giới.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kênh truyền tải âm thanh UDP tách biệt: port=24454, bind_address để trống (dùng theo server-ip=0.0.0.0 trong server.properties), voice_host để trống, allow_pings=true, keep_alive=1000 ms, mtu_size=1275 byte.
- Phạm vi nghe thoại theo khoảng cách: max_voice_distance=48.0 block (nói chuyện bình thường), whisper_distance=24.0 block (thì thầm), broadcast_range=-1.0 (tự lấy theo max_voice_distance là 48.0 block).
- Bộ mã hóa và giới hạn băng thông: codec=VOIP (Opus tối ưu giọng nói), tcp_rate_limit=16 gói tin/giây cho các gói điều khiển qua kênh TCP Minecraft (tạo/vào/rời nhóm, bật/tắt trạng thái voice).
- Nhóm thoại và ghi âm: enable_groups=true (cho phép người chơi tạo phòng thoại nhóm riêng biệt không phụ thuộc khoảng cách), allow_recording=true (cho phép client ghi âm cuộc hội thoại).
- Kiểm soát client và chế độ khán giả: force_voice_chat=false (không bắt buộc cài mod mới được vào server), login_timeout=10000 ms, spectator_interaction=false và spectator_player_possession=false (khán giả không nói chuyện được với người chơi đang sống hoặc người đang theo dõi).
- Tối ưu đa luồng: threaded_server_support=true (bật hỗ trợ kiến trúc máy chủ đa luồng kiểu Folia).
- Bản địa hóa và PlaceholderAPI trong translations.properties: 5 chuỗi thông báo hệ thống (kick thiếu mod, kick vượt rate limit, sai phiên bản, cần mod cho lệnh, lệnh chỉ dành cho người chơi) đang giữ nguyên tiếng Anh mặc định; 3 biến PlaceholderAPI (%voicechat_installed%, %voicechat_not_installed%, %voicechat_disabled%) đều đang để trống giá trị hiển thị.

## 4. Lệnh & Quyền Chính
- Trình trích xuất JAR gặp lỗi đọc descriptor từ file voicechat-bukkit-2.6.27.jar ("unpack requires a buffer of 32 bytes"), nên danh sách lệnh và permission trong plugin.yml chưa được trích xuất trực tiếp từ file JAR trên snapshot này.
- Quét toàn bộ thư mục plugins của server2_01e721c5 không ghi nhận file cấu hình plugin quyền hạn hay menu nào khai báo node permission dạng voicechat.* hoặc placeholder %voicechat_*%.
- Trong translations.properties có các thông báo liên quan đến thực thi lệnh: voicechat_needed_for_command_message (yêu cầu client cài mod voice chat mới dùng được lệnh của plugin) và player_command_message (chỉ người chơi trong game mới thực thi được lệnh).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương (crate), tỷ lệ rơi/mở, shop, quái vật, thế giới riêng và menu GUI tùy chỉnh: không có. Plugin voicechat chỉ xử lý hạ tầng truyền tải âm thanh và giao diện phía mod client, không quản lý vật phẩm, kinh tế hay menu chest trên server.
- Danh sách file thực tế trong plugins/voicechat (tổng 2 file, 4450 byte): plugins/voicechat/voicechat-server.properties (2848 byte) và plugins/voicechat/translations.properties (1602 byte).

## 6. Liên Kết Hệ Sinh Thái Plugin
- LibsDisguises (plugins/LibsDisguises/configs/libsdisguises.yml, dòng 82): đã bật Compatibility.VoiceChat: true. Khi người chơi biến hình/ngụy trang, LibsDisguises gửi kèm một thực thể Marker vô hình để client Simple Voice Chat xác định đúng tọa độ phát âm thanh của người đó.
- PlaceholderAPI: plugin voicechat có định nghĩa 3 khóa placeholder trong translations.properties (%voicechat_installed%, %voicechat_not_installed%, %voicechat_disabled%), nhưng cả 3 đều chưa được gán chuỗi hiển thị và chưa có plugin nào khác trên server2_01e721c5 tham chiếu tới chúng.
- Các plugin trụ cột TuTien Skyblock (SuperiorSkyblock2, TuTien, Turtle, Rozen): không ghi nhận cấu hình tích hợp trực tiếp nào với voicechat.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro kết nối qua Proxy / Firewall (Mức độ cao): trong server.properties ghi nhận online-mode=false và server-port=19021, cho thấy máy chủ nhiều khả năng nằm sau proxy (Velocity/BungeeCord) hoặc chạy cụm đa máy chủ. Hiện voice_host trong voicechat-server.properties đang để trống và port=24454. Nếu chưa cấu hình addon Simple Voice Chat trên proxy hoặc chưa mở port UDP 24454 đúng địa chỉ công khai và khai báo voice_host phù hợp, người chơi cài mod sẽ không kết nối được âm thanh dù vào game bình thường.
- Lỗi đọc thông tin JAR từ trình quét (Mức độ thấp): metadata jar_descriptor báo lỗi "unpack requires a buffer of 32 bytes" khiến descriptor_type, main, version và danh sách commands/permissions không trích xuất được. Cần kiểm tra lại file plugins/voicechat-bukkit-2.6.27.jar trực tiếp trên máy chủ nếu nghi ngờ file JAR tải lên bị lỗi hoặc thiếu byte, mặc dù thư mục cấu hình đã được sinh đầy đủ ở bản v2.6.27.
- Chưa đồng bộ ngôn ngữ tiếng Việt và PlaceholderAPI (Mức độ trung bình): toàn bộ 5 thông báo lỗi/kick trong translations.properties vẫn là tiếng Anh gốc; nếu máy chủ hướng tới người chơi Việt Nam, các thông báo sai phiên bản hoặc kick do vượt tcp_rate_limit sẽ gây khó hiểu. Ba placeholder (%voicechat_installed%, %voicechat_not_installed%, %voicechat_disabled%) bị bỏ trống nên không thể dùng để hiển thị biểu tượng/trạng thái voice chat trên bảng điểm (scoreboard) hoặc danh sách TAB.
- Cấu hình threaded_server_support=true trên Purpur (Mức độ thấp): tùy chọn này được thiết kế cho máy chủ đa luồng như Folia; trên Purpur đơn luồng, tài liệu cấu hình của plugin lưu ý việc bật tính năng này có thể làm giảm nhẹ hiệu năng xử lý so với tắt đi, dù đổi lại vẫn đảm bảo an toàn luồng.
- Quyền riêng tư khi bật ghi âm (Lưu ý vận hành): allow_recording=true cho phép mọi client cài mod tự do ghi âm giọng nói của người chơi khác trong phạm vi 48 block hoặc trong nhóm. Quản trị viên nên cân nhắc tắt hoặc quy định rõ trong nội quy nếu muốn hạn chế thu âm trái phép.
