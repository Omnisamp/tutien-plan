# Kênh Báo Cáo Plugin: voicechat (server1_7943d656)

- **Mã kênh (Unit ID)**: `voicechat`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `voicechat-bukkit-2.6.27.jar`
- **Nhóm chức năng**: Giao tiếp giọng nói gần vị trí (Proximity Voice Chat) - Hạ tầng xã hội và tổ đội
- **Trạng thái**: Đã cài đặt và hoạt động với cấu hình mặc định, nhưng chưa được tối ưu cổng mạng UDP/proxy, chưa Việt hóa thông báo và bị lỗi quét metadata file JAR.

## 1. Vai Trò & Tóm Tắt
Plugin Simple Voice Chat (voicechat-bukkit-2.6.27.jar) đóng vai trò bổ sung giao tiếp giọng nói theo khoảng cách 3D và chat nhóm cho người chơi có cài mod client, hiện đang để cấu hình mặc định tiếng Anh và chưa tùy biến cho môi trường proxy hoặc Việt hóa.

## 2. Dùng Cho Việc Gì Trong Gameplay
Simple Voice Chat cung cấp kênh giao tiếp giọng nói trực tiếp theo khoảng cách 3D (proximity voice chat) và kênh nhóm (group voice chat) cho người chơi có cài mod client tương thích. Trong gameplay server Tu Tiên MMORPG, tính năng này phục vụ giao tiếp nhập vai tông môn, hỗ trợ phối hợp săn boss, phó bản, PK theo nhóm Bang Hội qua kênh nhóm (enable_groups=true), hoặc nói chuyện gần với tầm nghe 48 block và thì thầm trong phạm vi 24 block mà không cần gõ chat. Tuy nhiên, đây là tính năng tùy chọn (force_voice_chat=false), chỉ hoạt động với người chơi cài mod Simple Voice Chat trên client và các cấu hình hiện tại vẫn đang ở trạng thái mặc định tiếng Anh.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- File voicechat-bukkit-2.6.27.jar (940342 bytes) đi kèm 2 file cấu hình trong plugins/voicechat/: voicechat-server.properties (2845 bytes) và translations.properties (1602 bytes).
- Phạm vi nghe và truyền âm thanh trong voicechat-server.properties: max_voice_distance=48.0 block, whisper_distance=24.0 block, broadcast_range=-1.0 (giá trị âm tức là dùng theo max_voice_distance = 48.0).
- Cấu hình mạng và codec: codec=VOIP (Opus), mtu_size=1275 bytes, tcp_rate_limit=16 gói/giây cho các gói điều khiển qua mạng Minecraft (mở/vào/rời nhóm hoặc bật/tắt voice chat), keep_alive=1000 ms, allow_pings=true.
- Cổng kết nối và địa chỉ: port=-1 (dùng chung số cổng với server Minecraft), bind_address= (để trống, lấy theo server-ip trong server.properties), voice_host= (để trống).
- Tính năng nhóm và ghi âm: enable_groups=true (cho phép tạo nhóm voice chat riêng), allow_recording=true (cho phép người chơi ghi âm giọng nói).
- Chế độ khán giả và kiểm tra client: spectator_interaction=false (khán giả không được nói chuyện với người chơi khác), spectator_player_possession=false (khán giả không nói được với người đang theo dõi), force_voice_chat=false (không bắt buộc cài mod voice chat để vào server), login_timeout=10000 ms (chỉ có tác dụng khi force_voice_chat=true).
- Hỗ trợ đa luồng: threaded_server_support=true (bật chế độ hỗ trợ server đa luồng kiểu Folia).
- Bản dịch và thông báo trong translations.properties vẫn giữ nguyên tiếng Anh mặc định: force_voicechat_kick_message, rate_limit_kick_message, voicechat_not_compatible_message, voicechat_needed_for_command_message, player_command_message.
- Giá trị PlaceholderAPI trong translations.properties đang để trống: placeholder_api_voicechat_installed=, placeholder_api_voicechat_not_installed=, placeholder_api_voicechat_disabled=.

## 4. Lệnh & Quyền Chính
- Không đọc được danh sách lệnh và quyền từ descriptor của file voicechat-bukkit-2.6.27.jar do lỗi quét metadata (unpack requires a buffer of 32 bytes), đồng thời thư mục plugins/LuckPerms không chứa file cấu hình quyền khai báo node voicechat.
- Trong plugins/voicechat/translations.properties có nhắc tới cơ chế kiểm tra lệnh yêu cầu mod phía client qua thông báo voicechat_needed_for_command_message và giới hạn lệnh chỉ dành cho người chơi qua player_command_message.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm tùy chỉnh, rương phần thưởng (crate), tỷ lệ rơi đồ, shop, quái vật, thế giới riêng hay menu Chest GUI nào được định nghĩa trong plugin voicechat. Đây là plugin âm thanh mạng thủ công nghĩa hạ tầng, giao diện cấu hình phía người chơi nằm ở mod client.
- Các thông số gameplay và giao diện duy nhất có trong dữ liệu là: tầm nghe thường 48.0 block (max_voice_distance), tầm thì thầm 24.0 block (whisper_distance), 5 chuỗi thông báo tiếng Anh trong translations.properties và 3 placeholder trạng thái trong PlaceholderAPI.

## 6. Liên Kết Hệ Sinh Thái Plugin
- LibsDisguises: trong plugins/LibsDisguises/configs/libsdisguises.yml (dòng 78-82), mục Compatibility.VoiceChat đang đặt là true, giúp gửi thực thể Marker vô hình (trên 1.17+) để client Simple Voice Chat xác định đúng vị trí âm thanh khi người chơi đang cải trang.
- PlaceholderAPI: plugin voicechat khai báo 3 placeholder trong translations.properties là %voicechat_installed%, %voicechat_not_installed%, %voicechat_disabled%, nhưng giá trị hiện tại đều để trống và không tìm thấy plugin nào khác trong server sử dụng các placeholder này.
- Môi trường Proxy và đa nền tảng: server có cài BungeeGuard, floodgate, ViaVersion, ViaBackwards và server.properties đặt server-port=30021, server-ip=0.0.0.0, enable-query=false, query.port=30021. Việc để force_voice_chat=false giúp người chơi Bedrock qua floodgate hoặc người chơi Java không cài mod vẫn vào chơi bình thường.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro cấu hình cổng UDP (port=-1): file voicechat-server.properties đặt port=-1 tức là dùng chung cổng với server Minecraft (server-port=30021 trong server.properties). Chính chú thích trong config cảnh báo mạnh không nên đặt -1 vì trùng cổng UDP với server query (query.port=30021) có thể gây treo hoặc crash server, đồng thời gây khó khăn khi mở port UDP riêng (thường là 24454) trên firewall/Docker/Pterodactyl. Cần đặt một cổng UDP riêng biệt thay cho -1.
- Thiếu cấu hình voice_host khi dùng sau proxy: server có cài BungeeGuard và server-ip=0.0.0.0 trong server.properties, nhưng voice_host= đang bị bỏ trống. Nếu người chơi kết nối qua proxy (Velocity/BungeeCord) hoặc qua port forwarding/SRV, client sẽ không biết địa chỉ IP:Port UDP thực tế để kết nối voice chat nếu không khai báo voice_host hoặc cài Simple Voice Chat trên proxy.
- Lỗi đọc metadata JAR: trình quét JAR báo lỗi unpack requires a buffer of 32 bytes đối với plugins/voicechat-bukkit-2.6.27.jar (940342 bytes). Cần kiểm tra lại tính toàn vẹn của file JAR trên server thực tế xem file có bị hỏng, tải thiếu byte hay dùng định dạng zip đặc biệt khiến công cụ audit không đọc được plugin.yml/paper-plugin.yml.
- Chưa Việt hóa và bỏ trống PlaceholderAPI: toàn bộ 5 thông báo trong translations.properties vẫn là tiếng Anh (ví dụ thông báo kick rate limit hoặc sai phiên bản mod), trong khi đây là server Tu Tiên Việt Nam. Ngoài ra 3 key placeholder_api_voicechat_installed, placeholder_api_voicechat_not_installed và placeholder_api_voicechat_disabled đang để rỗng, nếu đưa vào TAB/VietHUD/scoreboard sẽ không hiển thị gì.
- Bật threaded_server_support=true trên Purpur: server đang chạy Purpur 1.21.11 (không phải Folia), việc bật threaded_server_support=true an toàn về mặt tương thích nhưng theo ghi chú cấu hình có thể giảm nhẹ hiệu năng so với tắt đi trên server đơn luồng.
- Quyền riêng tư và bảo mật âm thanh: allow_recording=true cho phép người chơi ghi âm giọng nói của người chơi khác; allow_pings=true cho phép phản hồi ping từ bên ngoài tới cổng voice chat. Cần cân nhắc tắt allow_recording nếu server ưu tiên quyền riêng tư cho cộng đồng.
