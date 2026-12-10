# Kênh Báo Cáo Plugin: RozenCaptcha (server2_01e721c5)

- **Mã kênh (Unit ID)**: `rozencaptcha`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Chat Anti-Spam / Captcha Verification Plugin (Custom Rozen Suite)
- **Trạng thái**: active_configured_dir_only

## 1. Vai Trò & Tóm Tắt
Plugin chat captcha nội bộ của bộ Rozen trên server server2_01e721c5 (Purpur 1.21.11), chuyên dùng để xác minh người chơi bằng phép cộng số học đơn giản trước khi cho phép nhắn tin trên kênh chat công khai. Snapshot chỉ ghi nhận 1 file cấu hình plugins/RozenCaptcha/config.yml (1568 bytes, trạng thái plugin_dir_only, không có file JAR hay descriptor).

## 2. Dùng Cho Việc Gì Trong Gameplay
RozenCaptcha đóng vai trò là lớp bảo vệ kênh chat cho server TuTien Skyblock, giúp hạn chế bot spam chat, tài khoản clone quảng cáo hoặc auto-chat bằng cách bắt buộc người chơi giải một phép cộng đơn giản ngay trong khung chat trước khi tin nhắn được gửi đi, đồng thời tạo đặc quyền tiện lợi cho người chơi nạp/đạt cấp VIP 2 trở lên (được bỏ qua bước xác minh).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Bật/tắt plugin qua khóa enabled: true trong plugins/RozenCaptcha/config.yml.
- Chu kỳ xác minh lại khi chat: interval-seconds: 300 (300 giây, tương đương 5 phút tính từ lần trả lời đúng gần nhất). Hết thời gian này, lần chat tiếp theo sẽ yêu cầu giải lại và không gửi thông báo nhắc những người đang AFK.
- Dạng bài toán xác minh: phép cộng hai số nguyên ngẫu nhiên trong khoảng từ min-number: 1 đến max-number: 20 (bao gồm cả hai đầu mút, kết quả nằm trong khoảng 2 đến 40), hiển thị theo mẫu <left> + <right> = ? và người chơi gửi đáp án trực tiếp vào kênh chat.
- Cơ chế phân quyền miễn captcha cho 10 node quyền gồm rozencaptcha.bypass và tutiencore.vip.2 đến tutiencore.vip.10 (người chơi chưa có VIP hoặc mới đạt VIP 1 vẫn phải giải captcha).
- Bộ 8 thông điệp cấu hình theo định dạng MiniMessage trong mục messages: prefix (<dark_gray>[<#65D8FF>RozenCaptcha<dark_gray>]<reset> ), question, wrong, solved (kèm biến <duration>), reloaded, reload-failed, usage, no-permission.
- Hỗ trợ nạp lại cấu hình nóng qua /rozencaptcha reload kèm cơ chế giữ cấu hình cũ nếu file mới không hợp lệ (thông báo reload-failed).

## 4. Lệnh & Quyền Chính
- Lệnh quản trị được nhắc trong config.yml: /rozencaptcha reload (nạp lại cấu hình; tên permission node thực thi lệnh này không nằm trong config.yml do thiếu file JAR và plugin.yml trong snapshot).
- Quyền miễn captcha chat (bypass-permissions trong config.yml): rozencaptcha.bypass, tutiencore.vip.2, tutiencore.vip.3, tutiencore.vip.4, tutiencore.vip.5, tutiencore.vip.6, tutiencore.vip.7, tutiencore.vip.8, tutiencore.vip.9, tutiencore.vip.10.
- Theo chú thích trong config.yml, hệ thống chỉ kiểm tra quyền được cấp thực tế, trạng thái OP đơn thuần không tự động có quyền bypass.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Plugin không cấu hình vật phẩm tùy chỉnh, rương phần thưởng (crate), menu GUI, cửa hàng (shop), thế giới (world) hay quái vật (mob) nào trong config.yml. Toàn bộ tương tác diễn ra qua tin nhắn chat sử dụng MiniMessage với 4 placeholder được khai báo trong messages: <prefix>, <left>, <right>, <duration>.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore: liên kết trực tiếp qua nhóm permission tutiencore.vip.2 đến tutiencore.vip.10 để miễn xác minh captcha chat cho người chơi từ cấp VIP 2 trở lên.
- Hệ thống phân quyền (như LuckPerms) và nền tảng Purpur 1.21.11: sử dụng cơ chế kiểm tra quyền thực tế (không auto-bypass theo OP) và định dạng màu MiniMessage cho tin nhắn chat.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu JAR và descriptor (jar_name: null, jar_descriptor: null): không thể kiểm tra trực tiếp mã nguồn xử lý AsyncChatEvent, quyền mặc định của lệnh /rozencaptcha reload, hay cơ chế chống spam đáp án ở tầng code.
- Độ khó xác minh thấp đối với bot hiện đại: phép cộng hai số trong khoảng 1 đến 20 có phạm vi đáp án nhỏ (từ 2 đến 40), dễ bị giải tự động bằng script chat hoặc thử sai nhiều lần nếu mã nguồn không giới hạn số lần nhập sai mỗi phiên.
- Trải nghiệm người chơi thường và VIP 1: thời gian hiệu lực 300 giây (5 phút) tương đối ngắn đối với người chơi giao tiếp thường xuyên. Khi hết hạn, tin nhắn họ vừa gõ bị chặn và phải gõ lại sau khi giải xong (theo nội dung thông báo solved: Gửi lại tin nhắn vừa rồi), có thể gây gián đoạn nhẹ khi đang thảo luận hoặc giao dịch.
- Ảnh hưởng khi reload cấu hình: theo thông báo reloaded, sau khi chạy /rozencaptcha reload, toàn bộ người chơi thuộc diện xác minh sẽ phải giải lại captcha ở lần chat tiếp theo. Điểm tốt là plugin có fallback giữ lại cấu hình trước đó nếu file mới bị lỗi cú pháp (reload-failed).
- Phân tách thương hiệu và ngôn ngữ: chuỗi tiếng Việt, prefix RozenCaptcha, lệnh /rozencaptcha và permission tutiencore.vip.* đang gắn cứng trong config.yml; nếu tái sử dụng hoặc chuẩn hóa sang thương hiệu khác cần thay đổi toàn bộ các chuỗi và node này.
