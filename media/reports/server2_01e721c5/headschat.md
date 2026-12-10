# Kênh Báo Cáo Plugin: HeadsChat (server2_01e721c5)

- **Mã kênh (Unit ID)**: `headschat`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Giao diện chat và định dạng thông báo người chơi (Chat Formatting - Player Head Display)
- **Trạng thái**: Không hoạt động - thư mục mồ côi (chỉ có plugins/HeadsChat/config.yml mặc định, jar_name là null).

## 1. Vai Trò & Tóm Tắt
Thư mục cấu hình sót lại (plugin_dir_only) của plugin định dạng chat và thông báo kèm biểu tượng đầu người chơi, hiện không có file JAR cài đặt trên server.

## 2. Dùng Cho Việc Gì Trong Gameplay
HeadsChat là plugin trang trí giao tiếp xã hội, dùng để hiển thị biểu tượng đầu nhân vật (player head) ngay cạnh tên người chơi trong khung chat, tin nhắn riêng (DM), thông báo vào hoặc thoát server, thông điệp MOTD khi đăng nhập và hộp thoại đổi tên hiển thị (Display Name Dialog). Trong gameplay Tu Tiên Skyblock, nếu vận hành đầy đủ thì plugin giúp người chơi dễ nhận diện nhân vật khi giao lưu, nhắn tin riêng hoặc thông báo đăng nhập trên kênh chung. Tuy nhiên trên server2_01e721c5 hiện tại plugin không hoạt động và không đóng góp vào gameplay vì chỉ còn sót lại thư mục cấu hình mặc định, không có file JAR thực thi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- config-version: 4 (file cấu hình mặc định tiếng Anh gốc, tổng 57 dòng, dung lượng 2507 bytes, có link Discord hỗ trợ trong chú thích là https://dsc.gg/drmcld).
- chat: đang tắt (enabled: false, logging: false, cooldown: 0). Định dạng thiết lập sẵn là "<white>{head} {prefix} {player} {suffix}: <gray>{message}", thông báo chống spam là "<red>You are sending messages too quickly! Please wait {time} seconds.", quyền miễn chờ là "headschat.bypass.cooldown".
- name-format: đang tắt (enabled: false). Chứa cấu hình hộp thoại (dialog) cho phép đổi tên hiển thị gồm tiêu đề, nút xác nhận, nút hủy và dòng nhắc nhập tên.
- dm: đang bật trong cấu hình (enabled: true), định dạng "[<white>{head} {player} -> {target_head} {target}]: <gray>{message}".
- join: đang bật trong cấu hình (enabled: true), định dạng "<yellow>{head} {player} joined the server".
- leave: đang bật trong cấu hình (enabled: true), định dạng "<yellow>{head} {player} has left the server".
- motd: đang tắt (enabled: false), gồm 2 dòng chào mừng mặc định bằng tiếng Anh có chèn placeholder {head} và {player}.

## 4. Lệnh & Quyền Chính
- Không có file plugin.yml hoặc paper-plugin.yml do thiếu file JAR (jar_descriptor là null), vì vậy không trích xuất được danh sách lệnh chính thức của plugin.
- Quyền duy nhất được cấu hình trong plugins/HeadsChat/config.yml là headschat.bypass.cooldown (bỏ qua thời gian chờ giữa các lần gửi tin nhắn chat).
- Kiểm tra toàn bộ thư mục plugins của server2_01e721c5 không thấy cấu hình hay quyền nào khác tham chiếu đến headschat.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương quà, tỷ lệ rơi đồ, thế giới, quái vật hay shop nào trong dữ liệu của HeadsChat.
- Hộp thoại đổi tên (name-format.dialog): đang tắt (enabled: false). Các trường chi tiết gồm name là "Change your Display Name", confirm là "<green>Confirm", confirm-tooltip là "Click to confirm your new display name", cancel là "<red>Cancel", cancel-tooltip là "Click to cancel changing your display name", prompt là "Please enter your new display name:".
- Không có cấu hình menu dạng rương (Chest GUI) hay danh mục vật phẩm nào khác.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Hỗ trợ PlaceholderAPI theo chú thích trong config.yml, cho phép chèn các placeholder mở rộng bên cạnh các biến tích hợp sẵn như {head}, {player}, {message}, {prefix}, {suffix}, {target}, {target_head}, {time}.
- Định dạng chat có {prefix} và {suffix}, thiết kế để lấy tiền tố và hậu tố từ plugin phân quyền hoặc danh hiệu (như LuckPerms) nếu tính năng chat được bật.
- Trùng lặp chức năng với ChatHeadFont và InteractiveChat đang có mặt trong server2_01e721c5. Hiện tại ChatHeadFont/config.yml đang bật enable-join-messages: true, enable-leave-messages: true, enable-death-messages: true và tắt enable-chat-messages: false.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thư mục rác còn sót lại (orphaned directory): Server chỉ có 1 file plugins/HeadsChat/config.yml (2507 bytes) và thiếu hoàn toàn file JAR. Đây là dấu hiệu plugin đã bị gỡ bỏ hoặc từng cài thử rồi chuyển sang dùng ChatHeadFont kết hợp InteractiveChat. Nên dọn sạch thư mục này nếu không dùng nữa.
- Chưa Việt hóa và chưa tùy biến theo server: 100 phần trăm nội dung trong config.yml vẫn là mẫu tiếng Anh mặc định của tác giả, chưa có định dạng Tu Tiên hay liên kết placeholder cảnh giới, cấp đảo.
- Rủi ro đụng độ thông báo nếu cài lại JAR: Dù chat và motd đang false, ba mục dm.enabled, join.enabled và leave.enabled đang là true. Nếu cài lại file JAR HeadsChat mà không chỉnh sửa, server sẽ gửi trùng hai lần thông báo vào và thoát server cùng lúc với ChatHeadFont (đang bật enable-join-messages: true và enable-leave-messages: true).
- Mâu thuẫn giữa chú thích hướng dẫn và cú pháp đang dùng: Chú thích dòng 18 ghi hỗ trợ mã màu cũ dạng section sign, nhưng toàn bộ giá trị cấu hình thực tế lại sử dụng thẻ MiniMessage (<white>, <gray>, <red>, <green>, <yellow>). Nếu sửa theo mã màu cũ có thể gây lỗi hiển thị ký tự thô trong chat.
- Thiếu kiểm soát chống spam và lọc tên hiển thị nếu kích hoạt: chat.cooldown đang bằng 0 và chat.logging là false; mục name-format không có tùy chọn giới hạn độ dài, ký tự hợp lệ hoặc bộ lọc từ cấm trong config.yml, dễ phát sinh tình trạng giả mạo tên hoặc chèn mã màu khi bật Dialog đổi tên.
